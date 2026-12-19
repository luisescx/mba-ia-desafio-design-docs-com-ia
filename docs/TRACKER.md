# Tracker

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| ADR-001-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Contexto | Clientes B2B consultam periodicamente o OMS e pedem notificações de mudança de status | TRANSCRICAO | [09:00] Marcos |
| ADR-001-02 | docs/adrs/ADR-001-outbox-no-mysql.md | Integração atual | `OrderService.changeStatus` inicia uma transação Prisma e valida a transição | CODIGO | src/modules/orders/order.service.ts |
| ADR-001-03 | docs/adrs/ADR-001-outbox-no-mysql.md | Integração atual | A transação atual ajusta o estoque quando aplicável | CODIGO | src/modules/orders/order.service.ts |
| ADR-001-04 | docs/adrs/ADR-001-outbox-no-mysql.md | Integração atual | A atualização do status e a gravação do histórico usam a mesma transação | CODIGO | src/modules/orders/order.service.ts |
| ADR-001-05 | docs/adrs/ADR-001-outbox-no-mysql.md | Integração atual | O datasource do Prisma usa MySQL | CODIGO | prisma/schema.prisma |
| ADR-001-06 | docs/adrs/ADR-001-outbox-no-mysql.md | Integração atual | `Order` e `OrderStatusHistory` são mapeados para `orders` e `order_status_history` | CODIGO | prisma/schema.prisma |
| ADR-001-07 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | A reunião aprovou a outbox no MySQL existente | TRANSCRICAO | [09:08] Larissa |
| ADR-001-08 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Gravar em `webhook_outbox` na mesma transação da mudança e enviar por worker separado | TRANSCRICAO | [09:06] Diego |
| ADR-001-09 | docs/adrs/ADR-001-outbox-no-mysql.md | Consequência | A escrita adicional da outbox integra a transação e, se falhar, provoca rollback da mudança | TRANSCRICAO | [09:40] Bruno |
| ADR-001-10 | docs/adrs/ADR-001-outbox-no-mysql.md | Integração proposta | `publishWebhookEvent` recebe o cliente transacional atual de `changeStatus` | TRANSCRICAO | [09:41] Bruno |
| ADR-001-11 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Filtrar pelo novo status na inserção, gravando apenas se houver webhook interessado | TRANSCRICAO | [09:34] Bruno |
| ADR-001-12 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Gerar um UUID na entrada do evento na outbox para uso na deduplicação do consumidor, conforme o ADR-005 | TRANSCRICAO | [09:25] Diego, [09:26] Larissa |
| ADR-001-13 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Persistir o payload renderizado para preservar o estado do pedido na mudança | TRANSCRICAO | [09:52] Larissa |
| ADR-001-14 | docs/adrs/ADR-001-outbox-no-mysql.md | Trade-off | A vantagem inferida do HTTP síncrono é o envio imediato sem tabela intermediária. Bruno apontou o impacto de um destino lento ou indisponível na transação | TRANSCRICAO | [09:03] Larissa, [09:04] Bruno |
| ADR-001-15 | docs/adrs/ADR-001-outbox-no-mysql.md | Trade-off | Redis Streams permitiria consumo assíncrono com custo de infraestrutura adicional para um time pequeno | TRANSCRICAO | [09:07] Larissa, [09:07] Diego |
| ADR-001-16 | docs/adrs/ADR-001-outbox-no-mysql.md | Trade-off | Bruno levantou guardar só o ID. A economia de armazenamento é inferida. Larissa preferiu o snapshot para preservar o estado do pedido no momento da mudança | TRANSCRICAO | [09:51] Bruno, [09:52] Larissa |
| ADR-001-17 | docs/adrs/ADR-001-outbox-no-mysql.md | Consequência | O commit ou rollback vale para a mudança e o evento, e o worker desacopla o envio HTTP | TRANSCRICAO | [09:06] Diego |
| ADR-001-18 | docs/adrs/ADR-001-outbox-no-mysql.md | Consequência | Reaproveitar o MySQL evita adicionar infraestrutura Redis | TRANSCRICAO | [09:07] Diego |
| ADR-001-19 | docs/adrs/ADR-001-outbox-no-mysql.md | Consequência | A outbox acumula registros e terá índices por status e data de criação e leitura de pendentes em lotes pequenos | TRANSCRICAO | [09:07] Bruno, [09:08] Diego |
| ADR-001-20 | docs/adrs/ADR-001-outbox-no-mysql.md | Restrição | Arquivar eventos entregues está fora do escopo desta fase | TRANSCRICAO | [09:08] Diego |
| ADR-002-01 | docs/adrs/ADR-002-worker-separado-com-polling-no-mysql.md | Contexto | Clientes B2B consideram aceitável receber a notificação em menos de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| ADR-002-02 | docs/adrs/ADR-002-worker-separado-com-polling-no-mysql.md | Contexto | A outbox é transacional e será consumida para envio HTTP assíncrono | TRANSCRICAO | [09:06] Diego, [09:08] Larissa |
| ADR-002-03 | docs/adrs/ADR-002-worker-separado-com-polling-no-mysql.md | Integração atual | O ponto de entrada da API inicia o servidor HTTP com Prisma | CODIGO | src/server.ts |
| ADR-002-04 | docs/adrs/ADR-002-worker-separado-com-polling-no-mysql.md | Integração atual | O módulo de banco cria e exporta o cliente Prisma usado pela API | CODIGO | src/config/database.ts |
| ADR-002-05 | docs/adrs/ADR-002-worker-separado-com-polling-no-mysql.md | Integração atual | O datasource MySQL do Prisma usa `DATABASE_URL` | CODIGO | prisma/schema.prisma |
| ADR-002-06 | docs/adrs/ADR-002-worker-separado-com-polling-no-mysql.md | Decisão | Executar um único worker, em processo separado da API, com polling a cada dois segundos | TRANSCRICAO | [09:10] Larissa, [09:11] Diego, [09:12] Diego, [09:48] Larissa |
| ADR-002-07 | docs/adrs/ADR-002-worker-separado-com-polling-no-mysql.md | Decisão | Buscar os pendentes mais antigos por `created_at` em lotes pequenos | TRANSCRICAO | [09:08] Diego, [09:09] Diego, [09:12] Diego |
| ADR-002-08 | docs/adrs/ADR-002-worker-separado-com-polling-no-mysql.md | Integração proposta | Usar um novo ponto de entrada `src/worker.ts` e um script `npm run worker` | TRANSCRICAO | [09:11] Larissa |
| ADR-002-09 | docs/adrs/ADR-002-worker-separado-com-polling-no-mysql.md | Decisão | Cada processo usa sua instância de `PrismaClient` com a mesma `DATABASE_URL` | TRANSCRICAO | [09:30] Bruno |
| ADR-002-10 | docs/adrs/ADR-002-worker-separado-com-polling-no-mysql.md | Trade-off | Bruno sugeriu trigger para reagir mais rápido. Diego apontou a necessidade de sinalização externa, e a equipe aceitou o polling de dois segundos | TRANSCRICAO | [09:09] Bruno, [09:09] Diego, [09:10] Marcos |
| ADR-002-11 | docs/adrs/ADR-002-worker-separado-com-polling-no-mysql.md | Trade-off | Operar um único processo seria mais simples, uma vantagem inferida. Diego apontou que reiniciar a API também interromperia o worker no mesmo processo | TRANSCRICAO | [09:11] Diego |
| ADR-002-12 | docs/adrs/ADR-002-worker-separado-com-polling-no-mysql.md | Consequência | O processo separado permite continuar o envio durante o reinício da API e reutiliza o mesmo MySQL | TRANSCRICAO | [09:11] Diego |
| ADR-002-13 | docs/adrs/ADR-002-worker-separado-com-polling-no-mysql.md | Consequência inferida | Há um processo adicional e consultas mesmo sem pendências. A latência inclui a espera pelo ciclo de polling, o processamento e o envio | TRANSCRICAO | [09:06] Diego, [09:09] Diego, [09:10] Larissa, [09:11] Diego |
| ADR-002-14 | docs/adrs/ADR-002-worker-separado-com-polling-no-mysql.md | Premissa da reunião | Ordenação implícita de pendentes por pedido com um único worker processando por `created_at`, sem garantia de ordem global | TRANSCRICAO | [09:12] Diego, [09:13] Larissa |
| ADR-002-15 | docs/adrs/ADR-002-worker-separado-com-polling-no-mysql.md | Restrição | Particionamento por pedido e locking foram adiados para uma eventual expansão | TRANSCRICAO | [09:13] Diego |
| ADR-002-16 | docs/adrs/ADR-002-worker-separado-com-polling-no-mysql.md | Decisão | O worker envia por HTTP e registra o resultado do processamento | TRANSCRICAO | [09:06] Diego, [09:08] Diego, [09:09] Diego |
| ADR-002-17 | docs/adrs/ADR-002-worker-separado-com-polling-no-mysql.md | Questão derivada | Se eventos posteriores avançarem durante o backoff, `PROCESSING` pode chegar antes de `PAID`. A ordem de entrega durante retentativas fica em aberto | TRANSCRICAO | [09:12] Larissa, [09:12] Diego, [09:13] Larissa, [09:15] Diego |
| ADR-003-01 | docs/adrs/ADR-003-backoff-e-dlq-separada.md | Contexto | Indisponibilidades temporárias do cliente motivam uma política de retentativas | TRANSCRICAO | [09:14] Larissa, [09:16] Diego |
| ADR-003-02 | docs/adrs/ADR-003-backoff-e-dlq-separada.md | Decisão | Adotar backoff exponencial. A reunião registrou cinco tentativas no total e a sequência `1m/5m/30m/2h/12h` | TRANSCRICAO | [09:15] Diego, [09:17] Diego, [09:17] Larissa, [09:48] Larissa |
| ADR-003-03 | docs/adrs/ADR-003-backoff-e-dlq-separada.md | Decisão | Encaminhar falhas esgotadas para a tabela separada `webhook_dead_letter`, com payload, motivo e timestamp | TRANSCRICAO | [09:18] Diego, [09:48] Larissa |
| ADR-003-04 | docs/adrs/ADR-003-backoff-e-dlq-separada.md | Decisão | Replay manual recoloca o evento como pendente na outbox | TRANSCRICAO | [09:18] Diego, [09:19] Larissa |
| ADR-003-05 | docs/adrs/ADR-003-backoff-e-dlq-separada.md | Decisão | Exigir papel `ADMIN` no replay por meio de `requireRole` | TRANSCRICAO | [09:36] Larissa |
| ADR-003-06 | docs/adrs/ADR-003-backoff-e-dlq-separada.md | Integração atual | O middleware de autenticação exporta `requireRole` | CODIGO | src/middlewares/auth.middleware.ts |
| ADR-003-07 | docs/adrs/ADR-003-backoff-e-dlq-separada.md | Questão derivada | Cinco envios comportam quatro esperas. Aplicar os cinco intervalos citados após o envio inicial produziria seis envios. A conciliação fica em aberto para o RFC | TRANSCRICAO | [09:17] Diego, [09:17] Larissa, [09:48] Larissa |
| ADR-003-08 | docs/adrs/ADR-003-backoff-e-dlq-separada.md | Trade-off | Retry indefinido amplia a janela de recuperação, mas pode deixar eventos pendentes indefinidamente | TRANSCRICAO | [09:15] Diego |
| ADR-003-09 | docs/adrs/ADR-003-backoff-e-dlq-separada.md | Trade-off | Limitar a três tentativas encerra falhas mais cedo e pode esgotar a janela durante manutenção do cliente | TRANSCRICAO | [09:16] Bruno, [09:16] Diego |
| ADR-003-10 | docs/adrs/ADR-003-backoff-e-dlq-separada.md | Trade-off | Marcar a própria outbox como `failed` evita outra tabela, enquanto uma DLQ separada simplifica a leitura e facilita diagnóstico e replay | TRANSCRICAO | [09:17] Larissa, [09:18] Diego |
| ADR-003-11 | docs/adrs/ADR-003-backoff-e-dlq-separada.md | Consequência | O backoff posterga envios, mas dá tempo para recuperação do destino antes do esgotamento | TRANSCRICAO | [09:15] Diego, [09:16] Diego, [09:17] Diego |
| ADR-003-12 | docs/adrs/ADR-003-backoff-e-dlq-separada.md | Consequência | A DLQ exige manter uma tabela adicional. Se a operação precisar retomar a entrega após o esgotamento, deve acionar o replay manual | TRANSCRICAO | [09:18] Diego, [09:19] Larissa, [09:48] Larissa |
| ADR-003-13 | docs/adrs/ADR-003-backoff-e-dlq-separada.md | Requisito Funcional | Registrar quem realizou o replay para fins de auditoria | TRANSCRICAO | [09:36] Sofia |
| ADR-004-01 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Contexto | O consumidor precisa verificar a origem da requisição e a integridade do corpo recebido | TRANSCRICAO | [09:19] Sofia |
| ADR-004-02 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Integração atual | O middleware de autenticação da API verifica JWT | CODIGO | src/middlewares/auth.middleware.ts |
| ADR-004-03 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Decisão | Usar HMAC-SHA256 sobre o corpo da requisição de entrega e enviar o resultado em `X-Signature` | TRANSCRICAO | [09:20] Sofia, [09:22] Sofia, [09:44] Diego |
| ADR-004-04 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Decisão | Usar uma secret compartilhada distinta para cada endpoint | TRANSCRICAO | [09:20] Sofia, [09:21] Sofia |
| ADR-004-05 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Decisão | Permitir que o cliente solicite nova secret do endpoint pela API | TRANSCRICAO | [09:21] Sofia |
| ADR-004-06 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Decisão | Manter a secret anterior válida em paralelo por 24 horas após a rotação e expirar sua validade ao fim da janela | TRANSCRICAO | [09:21] Sofia, [09:48] Larissa |
| ADR-004-07 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Trade-off | Uma secret global simplificaria a gestão, uma vantagem inferida. Sofia descartou essa opção pelo impacto de um vazamento em todos os endpoints | TRANSCRICAO | [09:21] Sofia |
| ADR-004-08 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Alternativa plausível | A troca imediata é uma alternativa derivada da janela de rotação. Expiraria a secret anterior de imediato e exigiria uma migração sincronizada com o consumidor | TRANSCRICAO | [09:21] Sofia |
| ADR-004-09 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Consequência | O consumidor verifica a assinatura e atualiza sua credencial na rotação | TRANSCRICAO | [09:20] Sofia, [09:21] Sofia |
| ADR-004-10 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Consequência | O OMS gere credenciais por endpoint e controla a expiração da versão anterior | TRANSCRICAO | [09:21] Sofia |
| ADR-004-11 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Questão derivada | Detalhar no RFC/FDD o comportamento das entregas durante a coexistência das credenciais, incluindo a escolha da credencial usada no envio | TRANSCRICAO | [09:21] Sofia, [09:22] Sofia |
| ADR-005-01 | docs/adrs/ADR-005-at-least-once-com-x-event-id.md | Decisão | Adotar entrega at-least-once, aceitando que o mesmo evento possa chegar mais de uma vez | TRANSCRICAO | [09:24] Diego, [09:26] Larissa |
| ADR-005-02 | docs/adrs/ADR-005-at-least-once-com-x-event-id.md | Restrição | A política automática tem limite de tentativas e encaminha falhas esgotadas à DLQ, conforme o ADR-003 | TRANSCRICAO | [09:48] Larissa |
| ADR-005-03 | docs/adrs/ADR-005-at-least-once-com-x-event-id.md | Decisão | Gerar um UUID por evento na inserção na outbox e enviá-lo em `X-Event-Id` | TRANSCRICAO | [09:25] Diego, [09:26] Larissa |
| ADR-005-04 | docs/adrs/ADR-005-at-least-once-com-x-event-id.md | Decisão | O consumidor usa `X-Event-Id` para deduplicar entregas | TRANSCRICAO | [09:25] Diego, [09:26] Larissa |
| ADR-005-05 | docs/adrs/ADR-005-at-least-once-com-x-event-id.md | Trade-off | Exactly-once exigiria coordenação entre as duas partes. A política escolhida evita essa coordenação e atribui a deduplicação ao consumidor | TRANSCRICAO | [09:25] Diego, [09:26] Larissa |
| ADR-005-06 | docs/adrs/ADR-005-at-least-once-com-x-event-id.md | Consequência | O consumidor precisa reconhecer identificadores já processados e tratar repetições de forma idempotente | TRANSCRICAO | [09:24] Diego, [09:25] Diego, [09:26] Larissa |
| ADR-005-07 | docs/adrs/ADR-005-at-least-once-com-x-event-id.md | Questão derivada | Do retorno à outbox no replay e do UUID único por evento na inserção surge a questão de preservar ou gerar outro UUID no replay | TRANSCRICAO | [09:18] Diego, [09:25] Diego |
| ADR-005-08 | docs/adrs/ADR-005-at-least-once-com-x-event-id.md | Consequência inferida | Usar o mesmo UUID no envio inicial e nas retentativas automáticas decorre da identidade única por evento e permite correlacionar os envios por `X-Event-Id` | TRANSCRICAO | [09:25] Diego, [09:26] Larissa |
| ADR-005-09 | docs/adrs/ADR-005-at-least-once-com-x-event-id.md | Consequência | Uma falha persistente pode esgotar as tentativas sem entrega bem-sucedida. Uma nova tentativa após a DLQ depende de replay manual | TRANSCRICAO | [09:18] Diego, [09:19] Larissa, [09:48] Larissa |
| ADR-006-01 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Contexto | O OMS organiza os domínios em módulos com rotas, controller, service, repository e schemas | TRANSCRICAO | [09:27] Bruno |
| ADR-006-02 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Integração atual | O módulo de pedidos usa schemas Zod | CODIGO | src/modules/orders/order.schemas.ts |
| ADR-006-03 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Integração atual | O middleware centralizado trata AppError, erros do Zod e erros do Prisma | CODIGO | src/middlewares/error.middleware.ts |
| ADR-006-04 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Integração atual | O projeto oferece um logger compartilhado baseado em Pino | CODIGO | src/shared/logger/index.ts |
| ADR-006-05 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Integração atual | AppError é a classe base de erros da aplicação | CODIGO | src/shared/errors/app-error.ts, src/shared/errors/http-errors.ts |
| ADR-006-06 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Integração atual | O middleware de autenticação exporta requireRole | CODIGO | src/middlewares/auth.middleware.ts |
| ADR-006-07 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Criar o módulo proposto em `src/modules/webhooks` seguindo as camadas e os schemas Zod dos demais módulos | TRANSCRICAO | [09:27] Bruno, [09:30] Larissa |
| ADR-006-08 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Integração proposta | Manter a lógica do worker dentro do módulo e executá-la em processo separado | TRANSCRICAO | [09:28] Bruno, [09:48] Larissa |
| ADR-006-09 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Reutilizar AppError e o middleware centralizado, com códigos próprios prefixados por WEBHOOK_ | TRANSCRICAO | [09:28] Bruno, [09:29] Larissa, [09:29] Bruno, [09:30] Larissa |
| ADR-006-10 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Reutilizar o logger Pino no módulo, inclusive no worker | TRANSCRICAO | [09:29] Bruno, [09:30] Larissa |
| ADR-006-11 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Reutilizar requireRole para exigir ADMIN no replay manual | TRANSCRICAO | [09:36] Larissa |
| ADR-006-12 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Alternativa plausível | Convenções próprias dariam autonomia ao módulo ao custo de manter padrões paralelos de validação, erros e logs | TRANSCRICAO | [09:28] Bruno, [09:29] Larissa, [09:29] Bruno, [09:30] Larissa |
| ADR-006-13 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Consequência inferida | O reuso acopla o módulo aos contratos compartilhados, incluindo os formatos de falha aceitos pelo middleware central | TRANSCRICAO | [09:29] Bruno, [09:30] Larissa |
| ADR-006-14 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Consequência | O worker trata as falhas de entrega fora do processo HTTP, pelo fluxo de retentativas e DLQ | TRANSCRICAO | [09:11] Diego, [09:48] Larissa |
| ADR-006-15 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Consequência | A API de webhooks mantém as convenções existentes de validação, erros, logs e autorização, com prefixo `WEBHOOK_` para identificar seus erros | TRANSCRICAO | [09:29] Larissa, [09:29] Bruno, [09:30] Larissa, [09:36] Larissa |
| RFC-CTX-01 | docs/RFC.md | Contexto | Atlas Comercial, MaxDistribuição e Nova Cargo consultam GET /orders periodicamente, com custo e atraso na integração | TRANSCRICAO | [09:00] Marcos |
| RFC-CTX-02 | docs/RFC.md | Risco comercial | A Atlas sinalizou que pode migrar para um concorrente | TRANSCRICAO | [09:00] Marcos |
| RFC-CTX-03 | docs/RFC.md | Contexto | Clientes B2B consideram aceitável receber a notificação em menos de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| RFC-CTX-04 | docs/RFC.md | Integração atual | `OrderService.changeStatus` inicia uma transação Prisma e valida a transição | CODIGO | src/modules/orders/order.service.ts |
| RFC-CTX-05 | docs/RFC.md | Integração atual | A transação atual ajusta o estoque quando aplicável | CODIGO | src/modules/orders/order.service.ts |
| RFC-CTX-06 | docs/RFC.md | Integração atual | A atualização do status e a gravação do histórico usam a mesma transação | CODIGO | src/modules/orders/order.service.ts |
| RFC-PROP-01 | docs/RFC.md | Restrição | O OMS envia notificações de saída para os clientes | TRANSCRICAO | [09:02] Marcos, [09:03] Sofia |
| RFC-PROP-02 | docs/RFC.md | Requisito Funcional | Cadastrar, listar, editar e remover endpoints pela API autenticada | TRANSCRICAO | [09:31] Marcos, [09:32] Larissa, [09:33] Bruno |
| RFC-PROP-03 | docs/RFC.md | Decisão | O JWT identifica o operador e a requisição informa o cliente associado ao cadastro | TRANSCRICAO | [09:32] Bruno, [09:32] Larissa |
| RFC-PROP-04 | docs/RFC.md | Requisito Funcional | Consultar o histórico de entregas de cada webhook pela API | TRANSCRICAO | [09:34] Marcos |
| RFC-PROP-05 | docs/RFC.md | Decisão | Seguir a estrutura modular e reutilizar Zod, `AppError`, o middleware central de erros e Pino | TRANSCRICAO | [09:28] Bruno, [09:29] Bruno, [09:30] Larissa |
| RFC-PROP-06 | docs/RFC.md | Requisito Funcional | Selecionar os status de destino por endpoint, como SHIPPED e DELIVERED | TRANSCRICAO | [09:33] Marcos |
| RFC-PROP-07 | docs/RFC.md | Decisão | Filtrar pelo novo status na inserção, gravando apenas se houver webhook interessado | TRANSCRICAO | [09:34] Bruno |
| RFC-PROP-08 | docs/RFC.md | Decisão | Gravar o evento na outbox na mesma transação MySQL da mudança de status e enviar por worker separado | TRANSCRICAO | [09:06] Diego, [09:08] Larissa |
| RFC-PROP-09 | docs/RFC.md | Decisão | Persistir o payload renderizado para preservar o estado do pedido na mudança | TRANSCRICAO | [09:52] Larissa |
| RFC-PROP-10 | docs/RFC.md | Decisão | Gerar um UUID por evento na inserção na outbox e enviá-lo em `X-Event-Id` | TRANSCRICAO | [09:25] Diego, [09:26] Larissa |
| RFC-PROP-11 | docs/RFC.md | Decisão | Executar um único worker, em processo separado da API, com polling a cada dois segundos | TRANSCRICAO | [09:10] Larissa, [09:11] Diego, [09:12] Diego, [09:48] Larissa |
| RFC-PROP-12 | docs/RFC.md | Decisão | Processar pequenos lotes de pendências, começando pelas mais antigas | TRANSCRICAO | [09:08] Diego, [09:09] Diego, [09:12] Diego |
| RFC-PROP-13 | docs/RFC.md | Decisão | O worker envia por HTTPS e registra o resultado do envio | TRANSCRICAO | [09:06] Diego, [09:08] Diego, [09:23] Sofia, [09:34] Marcos, [09:42] Diego |
| RFC-PROP-14 | docs/RFC.md | Decisão | Usar HMAC-SHA256 sobre o corpo da requisição de entrega e enviar o resultado em `X-Signature` | TRANSCRICAO | [09:20] Sofia, [09:22] Sofia, [09:44] Diego |
| RFC-PROP-15 | docs/RFC.md | Decisão | Usar uma secret compartilhada distinta para cada endpoint | TRANSCRICAO | [09:20] Sofia, [09:21] Sofia |
| RFC-PROP-16 | docs/RFC.md | Decisão | Adotar entrega at-least-once, aceitando que o mesmo evento possa chegar mais de uma vez | TRANSCRICAO | [09:24] Diego, [09:26] Larissa |
| RFC-PROP-17 | docs/RFC.md | Decisão | O consumidor usa `X-Event-Id` para deduplicar entregas | TRANSCRICAO | [09:25] Diego, [09:26] Larissa |
| RFC-PROP-18 | docs/RFC.md | Restrição | Considerar falha a ausência de resposta do destino em dez segundos | TRANSCRICAO | [09:42] Diego |
| RFC-PROP-19 | docs/RFC.md | Decisão | Adotar backoff exponencial. A reunião registrou cinco tentativas no total e a sequência `1m/5m/30m/2h/12h` | TRANSCRICAO | [09:15] Diego, [09:17] Diego, [09:17] Larissa, [09:48] Larissa |
| RFC-PROP-20 | docs/RFC.md | Decisão | Encaminhar falhas esgotadas para uma DLQ persistente e separada, com dados para diagnóstico | TRANSCRICAO | [09:18] Diego, [09:48] Larissa |
| RFC-PROP-21 | docs/RFC.md | Decisão | Replay manual recoloca o evento como pendente na outbox | TRANSCRICAO | [09:18] Diego, [09:19] Larissa |
| RFC-PROP-22 | docs/RFC.md | Restrição | Restringir o replay manual ao papel ADMIN | TRANSCRICAO | [09:36] Larissa |
| RFC-PROP-23 | docs/RFC.md | Requisito Funcional | Registrar quem realizou o replay para fins de auditoria | TRANSCRICAO | [09:36] Sofia |
| RFC-PROP-24 | docs/RFC.md | Decisão | Manter as chaves antiga e nova válidas em paralelo por 24 horas após a rotação | TRANSCRICAO | [09:21] Sofia, [09:48] Larissa |
| RFC-ALT-01 | docs/RFC.md | Trade-off | O HTTP síncrono permitiria envio imediato, mas um destino lento ou indisponível poderia atrasar ou impedir a atualização do pedido | TRANSCRICAO | [09:03] Larissa, [09:04] Bruno |
| RFC-ALT-02 | docs/RFC.md | Trade-off | Redis Streams permitiria consumo assíncrono com custo de infraestrutura adicional para um time pequeno | TRANSCRICAO | [09:07] Larissa, [09:07] Diego |
| RFC-ALT-03 | docs/RFC.md | Trade-off | Manter falhas definitivas na outbox pouparia uma tabela, mas separar a DLQ facilita a consulta de pendências, o diagnóstico e o replay | TRANSCRICAO | [09:17] Larissa, [09:18] Diego |
| RFC-QA-01 | docs/RFC.md | Questão em aberto | Observar rajadas de envios antes de decidir se haverá limite por cliente | TRANSCRICAO | [09:38] Diego, [09:39] Diego, [09:39] Larissa |
| RFC-QA-02 | docs/RFC.md | Questão em aberto | Reavaliar avisos por e-mail após falhas consecutivas em fase posterior, conforme o impacto | TRANSCRICAO | [09:37] Marcos, [09:37] Larissa |
| RFC-QA-03 | docs/RFC.md | Questão derivada | Conciliar os cinco envios declarados, que comportam quatro esperas, com os cinco intervalos de backoff citados | TRANSCRICAO | [09:17] Diego, [09:17] Larissa, [09:48] Larissa |
| RFC-QA-04 | docs/RFC.md | Questão derivada | Definir como assinar entregas durante as 24 horas de coexistência das chaves para atender clientes em migração | TRANSCRICAO | [09:21] Sofia, [09:22] Sofia |
| RFC-QA-05 | docs/RFC.md | Questão derivada | Do retorno à outbox no replay e do UUID único por evento na inserção surge a questão de preservar ou gerar outro UUID no replay | TRANSCRICAO | [09:18] Diego, [09:25] Diego |
| RFC-QA-06 | docs/RFC.md | Questão derivada | Definir se eventos posteriores do mesmo pedido podem ser entregues antes de um evento em backoff | TRANSCRICAO | [09:12] Diego, [09:13] Larissa, [09:15] Diego |
| RFC-QA-07 | docs/RFC.md | Questão derivada | Como registrar resultados e decidir quais envios repetir quando apenas parte dos endpoints interessados confirma o recebimento? | TRANSCRICAO | [09:33] Marcos, [09:44] Sofia, [09:34] Marcos, [09:15] Diego, [09:42] Diego |
| RFC-RISK-01 | docs/RFC.md | Consequência | O commit ou rollback vale para a mudança e o evento, e o worker desacopla o envio HTTP | TRANSCRICAO | [09:06] Diego |
| RFC-RISK-02 | docs/RFC.md | Consequência | A escrita adicional da outbox integra a transação e, se falhar, provoca rollback da mudança | TRANSCRICAO | [09:40] Bruno |
| RFC-RISK-03 | docs/RFC.md | Consequência | Usar índices e lotes pequenos para controlar o custo das consultas à outbox | TRANSCRICAO | [09:07] Bruno, [09:08] Diego |
| RFC-RISK-04 | docs/RFC.md | Restrição | Arquivar eventos entregues está fora do escopo desta fase | TRANSCRICAO | [09:08] Diego |
| RFC-RISK-05 | docs/RFC.md | Risco inferido | A espera pelo polling, o acúmulo de pendências e a lentidão do destino podem frustrar a expectativa de recebimento em menos de dez segundos, mesmo com timeout de dez segundos por tentativa HTTP | TRANSCRICAO | [09:02] Marcos, [09:07] Bruno, [09:09] Diego, [09:42] Diego |
| RFC-RISK-06 | docs/RFC.md | Premissa da reunião | Com um único worker lendo pendências por ordem de criação, a equipe pressupõe ordem por pedido, sem garantia global | TRANSCRICAO | [09:12] Diego, [09:13] Larissa |
| RFC-RISK-07 | docs/RFC.md | Risco inferido | O backoff pode atrasar eventos anteriores e a expansão para vários workers exige rever a ordem por pedido | TRANSCRICAO | [09:12] Diego, [09:13] Larissa, [09:15] Diego |
| RFC-RISK-08 | docs/RFC.md | Risco inferido | Se a resposta se perder após o processamento no destino, uma nova tentativa poderá duplicar a entrega | TRANSCRICAO | [09:24] Diego, [09:25] Diego, [09:42] Diego |
| RFC-RISK-09 | docs/RFC.md | Consequência inferida | A identidade única por evento implica manter o UUID nas retentativas automáticas | TRANSCRICAO | [09:25] Diego, [09:26] Larissa |
| RFC-RISK-10 | docs/RFC.md | Consequência | Uma falha persistente pode esgotar as tentativas sem entrega bem-sucedida. Uma nova tentativa após a DLQ depende de replay manual | TRANSCRICAO | [09:18] Diego, [09:19] Larissa, [09:48] Larissa |
| RFC-RISK-11 | docs/RFC.md | Consequência inferida | Operar o worker separado e acompanhar falhas pelo histórico da API e pelos logs | TRANSCRICAO | [09:11] Diego, [09:29] Bruno, [09:34] Marcos |
| RFC-RISK-12 | docs/RFC.md | Restrição | O painel visual fica fora desta fase | TRANSCRICAO | [09:39] Marcos, [09:40] Larissa |
| RFC-RISK-13 | docs/RFC.md | Estimativa | A estimativa de três sprints inclui a revisão de segurança | TRANSCRICAO | [09:46] Larissa, [09:47] Larissa |
| RFC-RISK-14 | docs/RFC.md | Restrição | Reservar pelo menos dois dias úteis para Sofia revisar a assinatura e a geração de chaves antes da implantação | TRANSCRICAO | [09:46] Sofia, [09:49] Sofia |
