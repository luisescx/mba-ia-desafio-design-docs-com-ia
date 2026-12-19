# FDD — Webhooks de mudança de status de pedidos

**Em revisão · 19/12/2026** · [RFC](RFC.md) · [ADRs](adrs/README.md) · [Tracker](TRACKER.md)

Este desenho especifica a implementação futura. As referências do [tracker](TRACKER.md) apontam para a [reunião](../TRANSCRICAO.md) ou para o código atual. Nos itens propostos, a fonte sustenta a necessidade. Os detalhes de implementação ainda dependem de revisão.

## Contexto e motivação técnica

*Tracker · FDD-01–06, FDD-57–59*

Atlas Comercial, MaxDistribuição e Nova Cargo consultam pedidos para descobrir mudanças. Esse intervalo aumenta o custo ou atrasa a integração. O OMS já conhece a transição quando grava o histórico e pode registrar a notificação nesse mesmo instante.

## Objetivos técnicos

- Medir o tempo entre a mudança e o recebimento pelo cliente. A meta é ficar abaixo de 10 segundos em operação normal.
- Confirmar pedido e evento juntos. Manter o HTTP externo fora da transação para que uma indisponibilidade do destinatário não impeça a venda.
- Usar entrega *at-least-once*. O consumidor deve reconhecer duplicatas. Falhas persistentes exigem intervenção após o limite de tentativas.

## Escopo e exclusões

A primeira versão cobre mudanças de status do OMS para destinos cadastrados, filtros por cliente e status, gestão de endpoints, rotação, histórico e replay manual.

**Inferência de escopo.** A reunião indicou `changeStatus` como ponto de publicação. Como `OrderService.create` registra `null → PENDING` por outro fluxo, propõe-se excluir essa criação inicial.

Não haverá recebimento de eventos externos, painel, fallback por e-mail ou arquivamento automático nesta entrega. Medir rajadas antes de definir limites de envio por cliente.

## Integração com o sistema existente

*Tracker · FDD-07–15, FDD-60–61*

- Em `src/modules/orders/order.service.ts`, dentro de `OrderService.changeStatus`, chamar `await publishWebhookEvent(tx, order, from, to, requestId)` após `tx.orderStatusHistory.create` e antes da leitura de `refreshed`. Usar `to` explicitamente, pois o objeto carregado ainda contém o status anterior. Preservar o retorno. O parâmetro extra é uma proposta para tracing. Em `src/modules/orders/order.controller.ts`, repassar `req.id` ao service junto dos argumentos atuais.
- Manter `canTransition`, `shouldDebitStock` e `shouldReplenishStock` de `src/modules/orders/order.status.ts`. Nenhuma publicação deve ocorrer antes dessas validações e ajustes.
- Em `prisma/schema.prisma`, guardar referências lógicas a `Customer` e `Order` por UUID e reutilizar `OrderStatus` nos filtros. Evitar cascata ou restrição adicional sobre pedidos. `OrderService.delete` admite exclusão em PENDING ou CANCELLED. O snapshot deve continuar consultável sem o pedido original.
- Em `src/app.ts`, instanciar o módulo e passar o controller ao roteador já montado em `/api/v1`.
- Em `src/routes/index.ts`, estender `Controllers` e registrar os grupos `/webhooks` e `/admin/webhooks` em `buildApiRouter`.
- Aplicar `authenticate` de `src/middlewares/auth.middleware.ts` antes da validação e `requireRole('ADMIN')` no replay. Ler o autor de `req.user.id`. O JWT não informa o cliente.
- Criar erros de domínio com `AppError(message, statusCode, errorCode, details)` de `src/shared/errors/app-error.ts`.
- Encaminhar exceções da API ao `errorMiddleware` de `src/middlewares/error.middleware.ts`. No worker, persistir o resultado diretamente, pois não existe resposta Express.

O novo módulo de webhooks seguirá a divisão em rotas, schemas Zod, controller HTTP, service de domínio e repository. O processador de entregas ficará no módulo, com inicialização em processo separado.

## Modelo de dados proposto

*Tracker · FDD-16–19, FDD-62–64, FDD-46*

- **Endpoint** — UUID, `customer_id`, URL HTTPS, ativo, data de remoção, chave atual protegida, chave anterior protegida e validade da anterior. Guardar os status em relação com unicidade por endpoint e status. Indexar cliente e ativo.
- **webhook_outbox** — uma linha por evento e endpoint, UUID próprio, `event_id` compartilhado pela transição, `order_id`, `webhook_id`, corpo serializado, estado, contador, ciclo, `created_at`, `next_attempt_at`, `reservation_id`, `reserved_until` e `original_request_id`. Os dois campos de reserva são nulos fora de `PROCESSING`. O identificador da requisição de mudança permanece inalterado em todos os ciclos. Unicidade em `(event_id, webhook_id)`. Indexar estado e criação, além de estado e próxima tentativa. Guardar `sequence` crescente para desempatar criações simultâneas.
- **Tentativa** — chave única por linha da outbox, ciclo e número. Usar UUID como `id` da tentativa. Registrar início, duração, resultado, status HTTP, resposta sanitizada ou erro. Obter o payload pela referência à outbox. Persistir também `webhook_id`, garantindo que o par (linha, endpoint) referencie o mesmo par na outbox. Consultar por `webhook_id` com índice `(webhook_id, started_at, id)`, ordenando início e ID decrescentes.
- **webhook_dead_letter** — UUID, referência à linha e ao ciclo, payload, motivo final, instante da falha, estado (`OPEN`, `REPLAYED` ou `CLOSED_REMOVED`), autor, instante e `replay_request_id` preenchidos somente no replay aceito. Restringir a uma entrada por linha e ciclo. Preservar a evidência após o replay.

## Fluxos detalhados

*Tracker · FDD-20–29, FDD-65–71, FDD-98–99*

### 1. Criação do evento na outbox · ADR-001

1. Usar apenas o `tx` recebido para consultar endpoints ativos do `order.customerId` inscritos em `to`. Com zero resultados, retornar sem inserir.
2. Gerar o UUID do evento e serializar o corpo do contrato de saída uma vez. Registrar a hora da mudança em UTC. Não reconstruir o corpo consultando o pedido no envio.
3. Validar o limite de 64 KB sem truncar. Propõe-se contar até 65.536 bytes UTF-8 inclusive. Em excesso, lançar erro e desfazer a transação.
4. Inserir todas as linhas como `PENDING`, ciclo 1, contador zero e vencimento imediato. Propagar qualquer falha para desfazer também estoque, histórico e status. O worker só lê dados confirmados. Na proposta, serializar a verificação final de cada cadastro e a inserção com alterações do mesmo endpoint, em ordem de UUID. Assim, uma edição ou remoção concorrente não deixa uma linha publicada para uma configuração já substituída.

### 2. Processamento pelo worker · ADR-002

Um único processo consulta pendências a cada 2 s, em ordem crescente de criação. A ordem esperada é por pedido, sem garantia global.

**Proposta de processamento.** As regras de ordenação no backoff e de independência entre destinos aguardam validação.

1. Recuperar reservas vencidas pelo relógio do banco. Condicionar a recuperação ao estado `PROCESSING`, ao mesmo token e ao vencimento. Limpar os dois campos da reserva e devolver a linha a `PENDING` com vencimento imediato. Se o destino foi removido, encerrar como `CANCELLED` na outbox.
2. **Antes de limitar o lote**, exigir `PENDING`, ausência de reserva, `next_attempt_at` já atingido e destino ativo sem remoção. Excluir candidatos com linha anterior do mesmo par pedido e endpoint em `PENDING` ou `PROCESSING`, mesmo que a anterior ainda aguarde backoff. Comparar por `(created_at, sequence)`. Ordenar os elegíveis por essa chave e só então aplicar o limite. Uma fila de pares bloqueados não ocupa as vagas dos demais.
3. Imediatamente antes de iniciar cada envio, revalidar a elegibilidade e a configuração em transação curta, coordenada com alterações do endpoint. Se ainda elegível, trocar para `PROCESSING`, gerar um novo `reservation_id` exclusivo e fixar `reserved_until` além dos 10 s de HTTP, com margem para gravar o resultado. Sem atualização, pular a linha. A confirmação da reserva marca o início lógico da chamada. Assinar e enviar fora da transação.
4. Ao concluir, exigir a mesma linha, ciclo, estado `PROCESSING`, token e prazo ainda válido. Em uma transação, atualizar condicionalmente a linha, limpar a reserva, incrementar o contador e gravar a tentativa e eventual DLQ. Se a condição falhar, descartar o resultado obsoleto sem alterar histórico, contador ou fila. Só uma nova aquisição atribui outro token.
5. Sucesso leva a `DELIVERED`. Para falha, seguir a política abaixo, observando a exceção de remoção. Estados terminais não bloqueiam o próximo evento.

**Contagem provisória.** O contador mede resultados persistidos por ciclo. Uma queda após o envio e antes da gravação deixa o resultado desconhecido. A recuperação pode repetir a chamada com o mesmo UUID e superar cinco chamadas físicas. A reserva evita sobrescrita local, sem impedir efeitos duplicados no destino. A equipe precisa decidir se contabiliza inícios ou resultados, separadamente da escolha dos intervalos.

### 3. Retry, DLQ e replay · ADR-003 e ADR-005

Manter o UUID e o corpo originais nas retentativas automáticas. Interromper a chamada após 10 s. Essa duração limita uma tentativa individual e não inclui a espera na fila.

A reunião registrou cinco tentativas totais e backoff exponencial de 1 min, 5 min, 30 min, 2 h e 12 h. **Validar antes de fechar os testes de retry.** A tabela prioriza provisoriamente o teto de cinco envios com resultado registrado no cenário sem interrupções. Usar também a espera de 12 h implicaria aprovar um sexto envio.

| Falha registrada no ciclo | Ação proposta |
| --- | --- |
| 1ª | Voltar a `PENDING` para 1 min após a falha |
| 2ª | Reagendar em 5 min |
| 3ª | Reagendar em 30 min |
| 4ª | Reagendar em 2 h |
| 5ª | Encerrar o ciclo e gravar a DLQ |

Na última falha, registrar tentativa, marcar a linha como `FAILED` e inserir a evidência `OPEN` na DLQ em uma transação. O polling ignora linhas encerradas. A DLQ é o fallback operacional.

No replay, verificar se a entrada ainda está aberta e o destino ativo. Em uma transação, alterar `OPEN` para `REPLAYED` com autor, data e ID da requisição administrativa, incrementar o ciclo, zerar o contador e voltar a `PENDING` imediatamente, sem reserva. Revalidar o destino na mesma transação. Uma chamada já reservada de evento posterior pode concluir antes do replay. Exigir atualização condicional para que só um replay concorrente vença. Propõe-se manter o UUID e o snapshot para evitar repetir efeitos já aplicados. O replay pode chegar depois de mudanças posteriores.

## Contratos públicos

*Tracker · FDD-30–40, FDD-72–77, FDD-113–116, FDD-97, FDD-100*

As sete rotas do OMS são relativas a `/api/v1`. Enviar `Authorization: Bearer <JWT>` em todas e `Content-Type: application/json` quando houver corpo. O CRUD admite ADMIN e OPERATOR. Propõe-se o mesmo controle de papéis para o histórico. O replay exige ADMIN. Os exemplos usam UUIDs fictícios e segredos mascarados. Caminhos complementares, formatos, políticas de ciclo de vida e códigos HTTP são propostas de contrato. Os blocos ilustram método, alvo e resposta, omitindo headers comuns e detalhes de transporte. Exemplos de operações são independentes.

**Autorização pendente.** Antes da exposição externa, definir como autorizar o cliente informado no cadastro e na listagem e o cliente do recurso nas demais rotas, inclusive histórico e replay. Resolver o dono pelo registro persistido quando a rota recebe um ID. O JWT atual só estabelece usuário e papel. `customer_id` não comprova acesso.

### Criar endpoint

Validar cliente existente, URL HTTPS e lista não vazia de status distintos do enum. Gerar uma chave aleatória exclusiva e devolvê-la somente na emissão. Recusar chave fornecida pelo solicitante.

```http
POST /webhooks
Content-Type: application/json

{"customer_id":"11111111-1111-4111-8111-111111111111","url":"https://cliente.example/oms","statuses":["SHIPPED","DELIVERED"]}

HTTP/1.1 201 Created

{"id":"22222222-2222-4222-8222-222222222222","active":true,"secret":"<chave-gerada>"}
```

### Listar por cliente

Exigir `customer_id`. Retornar apenas cadastros não removidos. Sem resultados, devolver `[]`.

```http
GET /webhooks?customer_id=11111111-1111-4111-8111-111111111111

HTTP/1.1 200 OK

[{"id":"22222222-2222-4222-8222-222222222222","url":"https://cliente.example/oms","statuses":["SHIPPED","DELIVERED"],"active":true}]
```

### Editar endpoint

Aceitar URL, lista completa de status ou `active`. Preservar campos omitidos e impedir troca de cliente. Novos filtros valem para mudanças futuras. Para evitar redirecionar eventos antigos, recusar troca de URL enquanto houver `PENDING`, `PROCESSING` ou DLQ aberta, inclusive durante a suspensão.

```http
PATCH /webhooks/22222222-2222-4222-8222-222222222222
Content-Type: application/json

{"statuses":["DELIVERED"]}

HTTP/1.1 200 OK

{"id":"22222222-2222-4222-8222-222222222222","url":"https://cliente.example/oms","statuses":["DELIVERED"],"active":true}
```

### Remover endpoint

**Proposta de ciclo de vida.** Coordenar PATCH, DELETE, reserva, conclusão e replay pela mesma linha de configuração. Preservar tentativas e acesso autorizado ao histórico em ambos os casos.

| Operação | Pendências e chamadas iniciadas | DLQ |
| --- | --- | --- |
| PATCH com `active: false` | Suspender seleção e novas publicações. Manter pendências e prazos. Finalizar chamadas reservadas normalmente, inclusive retry ou DLQ. Reativar com `active: true` libera linhas vencidas e preserva esperas futuras. | Manter abertas, sem replay enquanto inativo (409). |
| DELETE | Registrar remoção definitiva e inativar. Cancelar pendências em transação, sem apagar o snapshot. Reservas válidas podem concluir com sucesso ou registrar falha e encerrar como `CANCELLED`, sem retry ou nova DLQ. Recuperar reservas expiradas como canceladas. | Fechar entradas abertas como `CLOSED_REMOVED`, sem apagar evidências. Replay fechado retorna 409. Preservar replays anteriores. |

`CANCELLED` aqui pertence à entrega. Não altera o pedido nem representa falha por esgotamento. O cadastro removido não admite reativação, edição ou rotação (404). DELETE não recebe corpo e o sucesso não devolve conteúdo.

```http
DELETE /webhooks/22222222-2222-4222-8222-222222222222

HTTP/1.1 204 No Content
```

### Rotacionar chave · ADR-004

Emitir nova chave e definir a expiração da anterior em 24 h. Propõe-se rejeitar uma segunda rotação durante a janela para não invalidar uma chave antecipadamente.

```http
POST /webhooks/22222222-2222-4222-8222-222222222222/rotate-secret
Content-Type: application/json

{}

HTTP/1.1 200 OK

{"secret":"<nova-chave>","previous_valid_until":"2026-12-20T13:00:00Z"}
```

### Consultar entregas

Consultar inclusive cadastros removidos pelo ID. Ordenar da mais recente para a mais antiga. Proposta de limite de 1 a 100, padrão 100. Em timeout, devolver `response: null` e o código de erro. Se o ciclo gerou DLQ, incluir `dead_letter_id` na tentativa final. Somente entradas abertas de destinos ativos admitem replay.

```http
GET /webhooks/22222222-2222-4222-8222-222222222222/deliveries?limit=1

HTTP/1.1 200 OK

[{"attempt":5,"success":false,"duration_ms":82,"response":{"status":503,"body":"Unavailable"},"dead_letter_id":"44444444-4444-4444-8444-444444444444","payload":{"event_id":"33333333-3333-4333-8333-333333333333","event_type":"order.status_changed","timestamp":"2026-12-19T12:00:00Z","order_id":"55555555-5555-4555-8555-555555555555","order_number":"ORD-000042","from_status":"PROCESSING","to_status":"SHIPPED","customer_id":"11111111-1111-4111-8111-111111111111","total_cents":15990}}]
```

### Reprocessar falha

Exigir ADMIN. Uma entrada já reprocessada retorna 409 mesmo após remoção. O aceite confirma a recolocação na fila. O histórico mostrará o resultado quando a tentativa for concluída.

```http
POST /admin/webhooks/dead-letter/44444444-4444-4444-8444-444444444444/replay
Content-Type: application/json

{}

HTTP/1.1 202 Accepted

{"event_id":"33333333-3333-4333-8333-333333333333","status":"PENDING","cycle":2}
```

### Entrega ao cliente

Enviar POST HTTPS à URL cadastrada, sem o JWT do operador. O corpo contém a hora da mudança em ISO 8601 e exclui itens. O consumidor pode consultar `GET /api/v1/orders/:id` para detalhes atuais. Atualizar `X-Timestamp` a cada envio.

```http
POST /oms
Host: cliente.example
Content-Type: application/json
X-Event-Id: 33333333-3333-4333-8333-333333333333
X-Webhook-Id: 22222222-2222-4222-8222-222222222222
X-Timestamp: 2026-12-19T12:00:02Z
X-Signature: sha256=<hmac-hex>

{"event_id":"33333333-3333-4333-8333-333333333333","event_type":"order.status_changed","timestamp":"2026-12-19T12:00:00Z","order_id":"55555555-5555-4555-8555-555555555555","order_number":"ORD-000042","from_status":"PROCESSING","to_status":"SHIPPED","customer_id":"11111111-1111-4111-8111-111111111111","total_cents":15990}

HTTP/1.1 204 No Content
```

Calcular HMAC-SHA256 sobre os bytes exatos do corpo enviado. Propõe-se usar a chave como texto UTF-8 e representar o resultado em hexadecimal. Durante as 24 h, validar com os integradores o formato `X-Signature: sha256=<nova>, sha256=<anterior>`, com aceitação de qualquer assinatura válida. Ao expirar, enviar só a nova. O timestamp do header fica fora do corpo assinado.

O consumidor verifica a assinatura antes de processar, confere o UUID do header contra o corpo e registra o par endpoint e evento junto com o efeito de negócio. Responde 2xx também para duplicatas válidas. Propõe-se considerar qualquer outro status uma falha e não seguir redirecionamentos.

## Matriz de erros previstos

*Tracker · FDD-41–42, FDD-78–88, FDD-112*

Os códigos e tratamentos abaixo são propostas de implementação do padrão `WEBHOOK_`. Para falhas do worker, aplicar a exceção de cancelamento se o destino foi removido.

| Código | HTTP ou origem | Condição e ação |
| --- | --- | --- |
| `WEBHOOK_INVALID_URL` | 400 | URL inválida ou sem HTTPS. Recusar gravação. |
| `WEBHOOK_CUSTOMER_NOT_FOUND` | 404 | Cliente inexistente no cadastro. |
| `WEBHOOK_NOT_FOUND` | 404 | Endpoint inexistente para a operação. |
| `WEBHOOK_CONFLICT` | 409 | Rotação em curso, destino inativo ou entrada fechada por remoção ou troca de URL com pendências. |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | Entrada de DLQ inexistente. |
| `WEBHOOK_ALREADY_REPLAYED` | 409 | Replay já aceito. Não enfileirar novamente. |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | 500 | Snapshot interno excede o limite. Desfazer a mudança. |
| `WEBHOOK_OUTBOX_WRITE_FAILED` | 500 | Falha na persistência. Propagar erro e reverter a transação. |
| `WEBHOOK_TIMEOUT` | Worker | Tempo esgotado. Registrar falha e aplicar backoff ou DLQ. |
| `WEBHOOK_DELIVERY_FAILED` | Worker | Erro de transporte ou HTTP fora de 2xx. Aplicar a mesma política. |
| `WEBHOOK_SECRET_REQUIRED` | Worker | Sem chave utilizável. Não enviar sem assinatura. Registrar falha e aplicar a política. |

Exemplo de resposta de domínio para uma URL HTTP, com status 400.

```json
{"error":{"code":"WEBHOOK_INVALID_URL","message":"A URL deve usar HTTPS."}}
```

Em `src/middlewares/validate.middleware.ts`, `validate` converte falhas Zod em `ValidationError`. Para o campo URL, propor validação Zod local à rota antes dessa conversão, encaminhando `WEBHOOK_INVALID_URL` ao middleware central. Preservar o tratamento compartilhado para demais erros de schema (400), ausência de autenticação (401), papel insuficiente (403) e exceções inesperadas (500).

## Estratégias de resiliência

*Tracker · FDD-43, FDD-25*

**Proposta para falhas locais.** Se o banco ficar indisponível, o worker interrompe novas reservas e volta a consultar no próximo ciclo. Se perder a gravação do resultado, aplicar a recuperação de reservas vencidas, respeitando remoções e suspensões. O timeout, o backoff persistido e a DLQ limitam o impacto de destinos indisponíveis. Não usar envio síncrono como fallback.

## Observabilidade

*Tracker · FDD-44–46, FDD-89, FDD-117–118*

Propõe-se a seguinte instrumentação sobre o Pino e a identificação de requisições existentes.

- **Métricas** — medir pendências, idade da mais antiga, duração HTTP, tempo da mudança até o primeiro 2xx, tentativas por resultado, entradas na DLQ e replays. Usar o primeiro 2xx como aproximação operacional. No teste de latência, medir a chegada diretamente no receptor. Evitar UUIDs como rótulos.
- **Logs** — emitir com Pino uma linha por tentativa com evento, destino, ciclo, número, duração, status e código de erro. Registrar autor, entrada da DLQ e horário no replay. Omitir chaves, assinaturas, tokens e corpos.
- **Tracing** — em `src/middlewares/request-logger.middleware.ts`, o pedido recebe `req.id`. Guardar esse valor como `original_request_id` na outbox. Associar a tentativa à origem pela linha e ao envio por ciclo e número. Para ciclo N > 1, buscar `replay_request_id` na DLQ da mesma linha e ciclo N−1 marcada `REPLAYED`. Emitir apenas o ID da linha da outbox e os dois IDs nos logs do novo ciclo, junto com `event_id` e `webhook_id`. No primeiro ciclo não há ID administrativo. Correlacionar por chaves internas mesmo se o cliente repetir `X-Request-Id`.

## Dependências e compatibilidade

*Tracker · FDD-47, FDD-101–102, FDD-119*

Aplicar a migração aditiva antes de ativar o produtor. Propor um ponto de entrada independente com script próprio de inicialização, seguindo o ADR-002, e iniciar uma instância com PrismaClient próprio e a mesma `DATABASE_URL`. Verificar a capacidade de conexões dos dois processos. Manter os contratos atuais de pedidos. Sem cadastros, a consulta de assinaturas é o único trabalho adicional no fluxo normal.

## Critérios de aceite técnicos

*Tracker · FDD-48–52, FDD-90–96, FDD-103–108, FDD-120*

Executar com banco de teste, receptor HTTPS controlado e relógio controlável para as esperas. Todos os cenários são propostas de teste. Os resultados que dependem de escolhas em aberto são condicionais à aprovação das respectivas políticas.

1. Forçar erro de outbox em `PENDING → PAID` com assinatura ativa. Conferir que saldo, pedido e histórico permanecem iguais e nenhuma linha nova sobrevive.
2. Sem assinantes, esperar zero linhas. Com dois assinantes de SHIPPED, avançar até DELIVERED antes do polling. Verificar dois envios do snapshot de SHIPPED e repetir somente o destino que falhou. Aceitar 65.536 bytes e rejeitar 65.537 sem envio.
3. Com fila vazia e receptor saudável, verificar chegada em menos de 10 s. Simular timeout, 503 e reinício. Conferir que nenhuma retentativa começa antes do vencimento, que o UUID se mantém e que o ciclo esgotado cria uma única entrada de DLQ.
4. Executar os contratos de criação, listagem, edição, histórico e remoção. Verificar ordem do histórico por destino e ausência de chaves na listagem. Conferir 401 sem JWT e 403 para replay por OPERATOR. Disparar dois replays ADMIN simultâneos da mesma entrada. Esperar um 202, um 409 e um único ciclo novo com autoria registrada.
5. Recusar HTTP. Verificar assinatura com o corpo original e rejeitar corpo alterado. Testar ambas as chaves antes de 24 h e só a nova a partir do vencimento. Simular perda da confirmação e conferir um único efeito no receptor.

### Cenários condicionados às propostas

| ID | Pré-condição e ação | Resultado observável se a proposta for aceita |
| --- | --- | --- |
| FDD-90 | Desativar um destino com uma espera futura, outra vencida, uma chamada reservada e DLQ aberta. Tentar replay e reativar. | Durante a pausa não há novas reservas, o replay retorna 409 e a chamada termina normalmente. Ao retomar, processar a vencida sem antecipar a futura. |
| FDD-91 | Remover um destino com pendência, DLQ aberta e reservas distintas. Simular sucesso, falha e expiração dessas reservas. | Preservar sucesso, cancelar pendência, falha e reserva expirada sem novo envio. Manter histórico, fechar DLQ, recusar replay (409) e reativação (404). |
| FDD-92 | Para o mesmo pedido e destino, colocar PAID em backoff e publicar PROCESSING. | Não reservar PROCESSING até PAID ser entregue ou esgotar o ciclo. |
| FDD-93 | Preencher mais de um lote com linhas bloqueadas e incluir um pedido independente vencido. | O pedido independente participa do primeiro lote elegível mesmo sendo mais recente. |
| FDD-94 | Expirar a reserva A após envio, reservar B e devolver o resultado de A antes de concluir B. | A não altera B nem cria tentativa ou DLQ. Só B conta, embora o receptor possa observar duas chamadas com o mesmo UUID. |
| FDD-95 | Publicar com ID R e esgotar dois ciclos. Fazer replays com IDs S e T, respectivamente. | Consultar tentativas dos ciclos 1, 2 e 3. Todas apontam para R. Só o segundo associa S e só o terceiro associa T, com autoria nas respectivas entradas. |
| FDD-96 | Após definir a política, preparar dois clientes e um operador autorizado só para o primeiro. Exercitar cadastro, listagem e operações por ID com ambos. Repetir com ADMIN de escopo limitado se a política o admitir. | Permitir operações autorizadas pelo papel e escopo. Impedir leitura, alteração, emissão de chave e replay indevidos sem expor dados ou produzir efeitos. O status de recusa por escopo depende da política. |

## Riscos e mitigação

*Tracker · FDD-53–56, FDD-27, FDD-97–100, FDD-109–111*

- **Atraso e crescimento do banco.** Acompanhar idade da fila e volume armazenado. Testar o plano de consulta com os índices. Rever ordenação antes de aumentar o número de workers.
- **Acesso entre clientes.** O identificador informado não prova vínculo com o operador. Antes de expor a API a clientes externos, validar com Produto e Segurança como restringir cadastro e histórico ao cliente autorizado. O modelo atual só distingue papéis.
- **Destinos e credenciais.** Propor bloqueio de destinos internos no cadastro e na conexão, proteção reversível das chaves em repouso e revisão da sanitização de respostas. Reservar pelo menos dois dias úteis para Sofia revisar geração de chaves e HMAC antes do deploy.

### Pontos a validar com a equipe

**Adiamentos da reunião.** Observar rajadas antes de decidir sobre limites de saída (RFC-QA-01). Reavaliar avisos por e-mail em fase posterior (RFC-QA-02).

**Cinco questões técnicas da RFC.** As opções abaixo orientam o desenho provisório e precisam de confirmação.

| Tracker | Questão | Opção em avaliação |
| --- | --- | --- |
| FDD-56 · RFC-QA-06 | Eventos posteriores podem ultrapassar o backoff? | Bloquear apenas o mesmo pedido e destino. |
| FDD-27 · RFC-QA-03 | Quais esperas cabem no teto de cinco envios? | Aplicar as quatro primeiras até revisão. |
| FDD-97 · RFC-QA-04 | Como assinar durante a janela de 24 h? | Enviar ambas as assinaturas. |
| FDD-98 · RFC-QA-05 | Qual UUID usar no replay? | Manter o original. |
| FDD-99 · RFC-QA-07 | Como tratar confirmações parciais? | Controlar ciclos por destino e repetir só falhas. |

**Dúvidas adicionais do FDD.** Definir se o limite conta chamadas iniciadas ou resultados persistidos após interrupção (FDD-68). Antes da exposição externa, definir qual fonte autoriza o operador a agir por um cliente e como negar acesso cruzado (FDD-100). A política de suspensão, cancelamento e fechamento da DLQ também depende de aprovação (FDD-73–75).
