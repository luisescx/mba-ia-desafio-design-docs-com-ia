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
| ADR-002-08 | docs/adrs/ADR-002-worker-separado-com-polling-no-mysql.md | Integração proposta | Criar um ponto de entrada independente e um script de inicialização dedicado ao worker | TRANSCRICAO | [09:11] Larissa |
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
| ADR-006-07 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Criar o módulo de webhooks em `src/modules/` seguindo as camadas e os schemas Zod dos demais módulos | TRANSCRICAO | [09:27] Bruno, [09:30] Larissa |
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
| FDD-01 | docs/FDD.md | Contexto | Clientes consultam pedidos periodicamente | TRANSCRICAO | [09:00] Marcos |
| FDD-02 | docs/FDD.md | Meta | Recebimento em menos de dez segundos | TRANSCRICAO | [09:02] Marcos |
| FDD-03 | docs/FDD.md | Decisão | Confirmar pedido e evento juntos, com HTTP externo desacoplado | TRANSCRICAO | [09:06] Diego, [09:40] Bruno |
| FDD-04 | docs/FDD.md | Decisão | Entrega pelo menos uma vez com deduplicação | TRANSCRICAO | [09:26] Larissa |
| FDD-05 | docs/FDD.md | Escopo ou restrição | Saída de notificações de status do OMS | TRANSCRICAO | [09:02] Marcos |
| FDD-06 | docs/FDD.md | Escopo ou restrição | Painel e arquivamento ficam fora da fase | TRANSCRICAO | [09:48] Larissa, [09:08] Diego |
| FDD-07 | docs/FDD.md | Proposta técnica | Publicar com tx entre histórico e releitura, usando o novo status explícito | CODIGO | src/modules/orders/order.service.ts |
| FDD-08 | docs/FDD.md | Integração | Preservar regras de estoque e transição | CODIGO | src/modules/orders/order.status.ts |
| FDD-09 | docs/FDD.md | Proposta técnica | Aproveitar UUIDs de Order e Customer e enum OrderStatus sem depender de joins no envio | CODIGO | prisma/schema.prisma |
| FDD-10 | docs/FDD.md | Integração | Montar controller e rotas versionadas | CODIGO | src/app.ts |
| FDD-11 | docs/FDD.md | Integração | Estender Controllers e buildApiRouter | CODIGO | src/routes/index.ts |
| FDD-12 | docs/FDD.md | Integração | JWT identifica operador e papel | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-13 | docs/FDD.md | Integração | Erros específicos derivados de AppError | CODIGO | src/shared/errors/app-error.ts |
| FDD-14 | docs/FDD.md | Integração | Reusar serialização central de erros | CODIGO | src/middlewares/error.middleware.ts |
| FDD-15 | docs/FDD.md | Decisão | Organizar em camadas com schemas Zod e processador no módulo | TRANSCRICAO | [09:27] Bruno, [09:28] Bruno, [09:30] Larissa |
| FDD-16 | docs/FDD.md | Proposta | Configuração com índice por cliente e atividade, filtros únicos por status | TRANSCRICAO | [09:21] Bruno, [09:33] Marcos |
| FDD-17 | docs/FDD.md | Proposta técnica | Uma linha por evento e endpoint com UUID do evento compartilhado e par único | TRANSCRICAO | [09:33] Marcos, [09:44] Sofia, [09:25] Diego |
| FDD-18 | docs/FDD.md | Proposta técnica | Tentativa única por linha, ciclo e número, com endpoint da linha e índice cronológico por destino | TRANSCRICAO | [09:34] Marcos |
| FDD-19 | docs/FDD.md | Proposta técnica | Uma evidência por linha e ciclo com payload, motivo, data e campos de auditoria do replay | TRANSCRICAO | [09:18] Diego, [09:36] Sofia |
| FDD-20 | docs/FDD.md | Decisão | Filtrar no mesmo cliente transacional | TRANSCRICAO | [09:34] Bruno, [09:41] Bruno |
| FDD-21 | docs/FDD.md | Decisão | UUID e snapshot na inserção | TRANSCRICAO | [09:51] Larissa, [09:52] Larissa |
| FDD-22 | docs/FDD.md | Proposta | Medir bytes antes da gravação e rejeitar excesso | TRANSCRICAO | [09:24] Larissa, [09:40] Bruno |
| FDD-23 | docs/FDD.md | Proposta | Inicializar pendências por destino e propagar falhas | TRANSCRICAO | [09:40] Bruno, [09:08] Diego |
| FDD-24 | docs/FDD.md | Decisão | Worker único e separado consulta pequenos lotes por criação a cada 2 s com ordem implícita por pedido | TRANSCRICAO | [09:08] Diego, [09:09] Diego, [09:11] Diego, [09:12] Diego |
| FDD-25 | docs/FDD.md | Proposta técnica | Reservar PROCESSING por token único com vencimento além do timeout, sem transação durante HTTP | TRANSCRICAO | [09:08] Diego, [09:42] Diego |
| FDD-26 | docs/FDD.md | Restrição | Timeout de dez segundos por envio | TRANSCRICAO | [09:42] Diego |
| FDD-27 | docs/FDD.md | Questão aberta | RFC-QA-03 — conciliar cinco envios com cinco intervalos. Usar provisoriamente as quatro primeiras esperas | TRANSCRICAO | [09:17] Larissa, [09:48] Larissa |
| FDD-28 | docs/FDD.md | Proposta técnica | Persistir última tentativa, FAILED e DLQ aberta juntos ao esgotar o ciclo | TRANSCRICAO | [09:18] Diego, [09:48] Larissa |
| FDD-29 | docs/FDD.md | Proposta técnica | Reabrir a linha pendente em novo ciclo imediato com contador zerado e autoria na DLQ anterior | TRANSCRICAO | [09:18] Diego, [09:36] Sofia |
| FDD-30 | docs/FDD.md | Decisão | JWT de operador para CRUD e cliente explícito na requisição, sem vínculo implícito | TRANSCRICAO | [09:32] Bruno, [09:32] Larissa, [09:36] Marcos, [09:37] Sofia |
| FDD-31 | docs/FDD.md | Proposta técnica | POST 201 com cliente, HTTPS e status distintos. Emitir chave exclusiva gerada pelo OMS | TRANSCRICAO | [09:31] Marcos, [09:23] Sofia, [09:33] Marcos |
| FDD-32 | docs/FDD.md | Proposta técnica | GET 200 por cliente exclui removidos e segredos, com lista vazia se necessário | TRANSCRICAO | [09:33] Bruno, [09:22] Diego |
| FDD-33 | docs/FDD.md | Proposta técnica | PATCH 200 parcial mantém cliente e campos omitidos. Filtros valem para novas mudanças | TRANSCRICAO | [09:33] Bruno, [09:34] Bruno |
| FDD-34 | docs/FDD.md | Proposta técnica | DELETE 204 lógico e definitivo preserva histórico e impede edição, reativação e rotação | TRANSCRICAO | [09:33] Bruno, [09:34] Marcos |
| FDD-35 | docs/FDD.md | Proposta técnica | Rotação por POST 200 com nova chave e validade anterior de 24 h | TRANSCRICAO | [09:21] Sofia, [09:22] Sofia |
| FDD-36 | docs/FDD.md | Proposta técnica | GET 200 das últimas 1 a 100 tentativas por destino, com payload, resposta nula e erro em timeout, duração e referência à DLQ quando criada | TRANSCRICAO | [09:34] Marcos |
| FDD-37 | docs/FDD.md | Proposta técnica | Replay ADMIN auditado retorna 202 ao reenfileirar, antes da confirmação externa | TRANSCRICAO | [09:35] Diego, [09:36] Larissa, [09:36] Sofia |
| FDD-38 | docs/FDD.md | Contrato | JSON enxuto e quatro headers de identificação, tempo e assinatura | TRANSCRICAO | [09:43] Diego, [09:44] Diego, [09:44] Sofia |
| FDD-39 | docs/FDD.md | Proposta técnica | HMAC-SHA256 nos bytes originais, chave UTF-8 e saída hexadecimal. Header de tempo fora da assinatura | TRANSCRICAO | [09:20] Sofia, [09:22] Sofia |
| FDD-40 | docs/FDD.md | Proposta técnica | Conferir UUID do corpo e header, deduplicar o efeito por endpoint e evento e confirmar duplicatas | TRANSCRICAO | [09:25] Diego, [09:26] Larissa |
| FDD-41 | docs/FDD.md | Decisão | Usar prefixo WEBHOOK_ nos erros específicos do módulo | TRANSCRICAO | [09:29] Larissa, [09:30] Larissa |
| FDD-42 | docs/FDD.md | Compatibilidade | Envelope central e erros genéricos preservados, incluindo 401 e 403 | CODIGO | src/middlewares/error.middleware.ts, src/shared/errors/http-errors.ts |
| FDD-43 | docs/FDD.md | Proposta técnica | Se o banco falhar, suspender reservas até o próximo polling, sem substituir a fila por HTTP síncrono | TRANSCRICAO | [09:06] Diego, [09:09] Diego |
| FDD-44 | docs/FDD.md | Proposta técnica | Medir mudança até primeiro 2xx como aproximação, duração HTTP e chegada real no teste | TRANSCRICAO | [09:02] Marcos, [09:42] Diego |
| FDD-45 | docs/FDD.md | Proposta técnica | Logs Pino por resultado com evento, destino, ciclo, tentativa, duração, status e erro | TRANSCRICAO | [09:29] Bruno, [09:36] Sofia, [09:22] Diego |
| FDD-46 | docs/FDD.md | Proposta técnica | Persistir req.id original na outbox e o de cada replay aceito na DLQ anterior, correlacionando logs por linha, ciclo e tentativa | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-47 | docs/FDD.md | Decisão | PrismaClient próprio por processo na mesma DATABASE_URL | TRANSCRICAO | [09:30] Bruno |
| FDD-48 | docs/FDD.md | Teste proposto | Rollback de estoque, pedido, histórico e evento | TRANSCRICAO | [09:40] Bruno |
| FDD-49 | docs/FDD.md | Teste proposto | Sem assinantes não publicar. Verificar snapshot de SHIPPED após avanço do pedido | TRANSCRICAO | [09:34] Bruno, [09:52] Larissa |
| FDD-50 | docs/FDD.md | Teste proposto | Simular timeout e 503, verificar vencimentos, UUID estável e DLQ única ao esgotar | TRANSCRICAO | [09:42] Diego, [09:48] Larissa |
| FDD-51 | docs/FDD.md | Teste proposto | Exercitar CRUD, conferir histórico ordenado e ausência de chaves na listagem | TRANSCRICAO | [09:33] Bruno, [09:34] Marcos, [09:36] Larissa |
| FDD-52 | docs/FDD.md | Teste proposto | Recusar HTTP e rejeitar alteração do corpo assinado | TRANSCRICAO | [09:23] Sofia, [09:20] Sofia |
| FDD-53 | docs/FDD.md | Risco inferido | Acompanhar volume e idade da fila e testar consultas indexadas | TRANSCRICAO | [09:07] Bruno, [09:08] Diego |
| FDD-54 | docs/FDD.md | Risco inferido | JWT sem vínculo de cliente exige revisão de acesso | TRANSCRICAO | [09:32] Bruno, [09:32] Larissa, [09:37] Sofia |
| FDD-55 | docs/FDD.md | Proposta técnica | Avaliar bloqueio de destinos internos no cadastro e na conexão HTTPS | TRANSCRICAO | [09:19] Sofia, [09:23] Sofia |
| FDD-56 | docs/FDD.md | Questão aberta | RFC-QA-06 — bloquear eventos posteriores do mesmo pedido e destino durante backoff? | TRANSCRICAO | [09:12] Diego, [09:15] Diego |
| FDD-57 | docs/FDD.md | Inferência | Criação registra null para PENDING fora de changeStatus. Propõe-se excluí-la do gatilho | CODIGO | src/modules/orders/order.service.ts |
| FDD-58 | docs/FDD.md | Adiamento | RFC-QA-01 — observar rajadas antes de limitar envios por cliente | TRANSCRICAO | [09:38] Diego, [09:39] Larissa |
| FDD-59 | docs/FDD.md | Adiamento | RFC-QA-02 — reavaliar e-mail após medir impacto | TRANSCRICAO | [09:37] Larissa |
| FDD-60 | docs/FDD.md | Proposta técnica | Estender chamada de changeStatus para propagar req.id até a publicação | CODIGO | src/modules/orders/order.controller.ts |
| FDD-61 | docs/FDD.md | Proposta técnica | Preservar exclusão permitida de pedidos e histórico das entregas usando referência lógica e snapshot | CODIGO | src/modules/orders/order.service.ts |
| FDD-62 | docs/FDD.md | Proposta técnica | Indexar estado, criação e vencimento e desempatar por sequência crescente | TRANSCRICAO | [09:08] Diego, [09:12] Diego |
| FDD-63 | docs/FDD.md | Proposta técnica | Persistir token e prazo juntos apenas em PROCESSING | TRANSCRICAO | [09:08] Diego, [09:42] Diego |
| FDD-64 | docs/FDD.md | Proposta técnica | Distinguir DLQ aberta, reprocessada e fechada por remoção, preservando ciclos | TRANSCRICAO | [09:18] Diego, [09:36] Sofia |
| FDD-65 | docs/FDD.md | Proposta técnica | Aplicar vencimento, atividade, ausência de reserva e ordem por par antes do limite do lote | TRANSCRICAO | [09:09] Diego, [09:12] Diego, [09:15] Diego |
| FDD-66 | docs/FDD.md | Proposta técnica | Gravar resultado só com ciclo e token vigentes, liberar reserva e descartar conclusões obsoletas | TRANSCRICAO | [09:08] Diego, [09:34] Marcos |
| FDD-67 | docs/FDD.md | Proposta técnica | Recuperar reserva expirada limpando token e prazo, com reenvio imediato se elegível ou cancelamento se removido | TRANSCRICAO | [09:08] Diego, [09:24] Diego |
| FDD-68 | docs/FDD.md | Questão aberta | Contar inícios ou resultados após queda? Contar provisoriamente resultados, admitindo chamadas extras | TRANSCRICAO | [09:17] Larissa, [09:24] Diego |
| FDD-69 | docs/FDD.md | Proposta técnica | Aceitar um replay por entrada mediante atualização condicional da DLQ aberta e destino ativo | TRANSCRICAO | [09:18] Diego, [09:36] Sofia |
| FDD-70 | docs/FDD.md | Proposta técnica | Serializar alterações do destino com seleção final na publicação, reserva, conclusão e replay | TRANSCRICAO | [09:33] Bruno, [09:34] Bruno |
| FDD-71 | docs/FDD.md | Inferência | Usar UUID estável no envio inicial e nas retentativas automáticas | TRANSCRICAO | [09:25] Diego, [09:26] Larissa |
| FDD-72 | docs/FDD.md | Proposta técnica | Bloquear troca de URL com pendências, reservas ou DLQ aberta para evitar redirecionar eventos | TRANSCRICAO | [09:33] Bruno, [09:34] Bruno |
| FDD-73 | docs/FDD.md | Proposta técnica | Suspender publicação, reservas e replay quando inativo, mantendo prazos e chamadas iniciadas até conclusão | TRANSCRICAO | [09:21] Bruno, [09:33] Bruno |
| FDD-74 | docs/FDD.md | Proposta técnica | Remoção cancela pendências. Conservar sucessos iniciados e cancelar falhas ou expirações sem reagendar | TRANSCRICAO | [09:33] Bruno, [09:34] Marcos |
| FDD-75 | docs/FDD.md | Proposta técnica | Fechar DLQ aberta sem replay após remoção definitiva, mantendo evidências | TRANSCRICAO | [09:33] Bruno, [09:18] Diego |
| FDD-76 | docs/FDD.md | Proposta técnica | Recusar nova rotação durante a sobreposição de 24 h | TRANSCRICAO | [09:21] Sofia |
| FDD-77 | docs/FDD.md | Proposta técnica | Confirmar só 2xx, sem seguir redirecionamentos. Tratar demais respostas como falhas | TRANSCRICAO | [09:42] Diego, [09:24] Diego |
| FDD-78 | docs/FDD.md | Proposta técnica | WEBHOOK_INVALID_URL (400) — URL inválida ou sem HTTPS. Recusar gravação. | TRANSCRICAO | [09:23] Sofia |
| FDD-79 | docs/FDD.md | Proposta técnica | WEBHOOK_CUSTOMER_NOT_FOUND (404) — Cliente inexistente no cadastro. | TRANSCRICAO | [09:32] Larissa |
| FDD-80 | docs/FDD.md | Proposta técnica | WEBHOOK_NOT_FOUND (404) — Endpoint inexistente para a operação. | TRANSCRICAO | [09:28] Bruno |
| FDD-81 | docs/FDD.md | Proposta técnica | WEBHOOK_CONFLICT (409) — Rotação em curso, destino inativo ou entrada fechada por remoção ou troca de URL com pendências. | TRANSCRICAO | [09:21] Sofia, [09:33] Bruno, [09:18] Diego |
| FDD-82 | docs/FDD.md | Proposta técnica | WEBHOOK_DEAD_LETTER_NOT_FOUND (404) — Entrada de DLQ inexistente. | TRANSCRICAO | [09:18] Diego |
| FDD-83 | docs/FDD.md | Proposta técnica | WEBHOOK_ALREADY_REPLAYED (409) — Replay já aceito. Não enfileirar novamente. | TRANSCRICAO | [09:18] Diego, [09:36] Sofia |
| FDD-84 | docs/FDD.md | Proposta técnica | WEBHOOK_PAYLOAD_TOO_LARGE (500) — Snapshot interno excede o limite. Desfazer a mudança. | TRANSCRICAO | [09:24] Larissa, [09:40] Bruno |
| FDD-85 | docs/FDD.md | Proposta técnica | WEBHOOK_OUTBOX_WRITE_FAILED (500) — Falha na persistência. Propagar erro e reverter a transação. | TRANSCRICAO | [09:40] Bruno |
| FDD-86 | docs/FDD.md | Proposta técnica | WEBHOOK_TIMEOUT (Worker) — Tempo esgotado. Registrar falha e aplicar backoff ou DLQ. | TRANSCRICAO | [09:42] Diego |
| FDD-87 | docs/FDD.md | Proposta técnica | WEBHOOK_DELIVERY_FAILED (Worker) — Erro de transporte ou HTTP fora de 2xx. Aplicar a mesma política. | TRANSCRICAO | [09:15] Diego, [09:42] Diego |
| FDD-88 | docs/FDD.md | Proposta técnica | WEBHOOK_SECRET_REQUIRED (Worker) — Sem chave utilizável. Não enviar sem assinatura. Registrar falha e aplicar a política. | TRANSCRICAO | [09:28] Bruno, [09:20] Sofia |
| FDD-89 | docs/FDD.md | Proposta técnica | Medir idade e tamanho da fila, resultados, entradas na DLQ e replays sem rótulos por UUID | TRANSCRICAO | [09:07] Bruno, [09:34] Marcos, [09:36] Sofia |
| FDD-90 | docs/FDD.md | Teste proposto | Pausar, negar replay e retomar sem antecipar a próxima tentativa | TRANSCRICAO | [09:21] Bruno, [09:33] Bruno, [09:15] Diego |
| FDD-91 | docs/FDD.md | Teste proposto | Remover com pendências e reservas, verificar cancelamentos, histórico e fechamento da DLQ | TRANSCRICAO | [09:33] Bruno, [09:34] Marcos, [09:18] Diego |
| FDD-92 | docs/FDD.md | Teste proposto | Verificar que PROCESSING do pedido aguarda PAID em backoff para o mesmo destino | TRANSCRICAO | [09:12] Larissa, [09:15] Diego |
| FDD-93 | docs/FDD.md | Teste proposto | Verificar avanço de pedido independente diante de mais de um lote bloqueado | TRANSCRICAO | [09:08] Diego, [09:12] Diego |
| FDD-94 | docs/FDD.md | Teste proposto | Expirar A e reservar B. Resultado tardio de A não altera B nem consome tentativa | TRANSCRICAO | [09:24] Diego, [09:42] Diego |
| FDD-95 | docs/FDD.md | Teste proposto | Seguir requisição original e dois replays por três ciclos sem sobrescrever a origem | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-96 | docs/FDD.md | Teste proposto | Após definir autorização por cliente, testar escopo permitido e tentativa cruzada sem efeitos | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-97 | docs/FDD.md | Questão aberta | RFC-QA-04 — usar duas assinaturas no mesmo header durante as 24 h? | TRANSCRICAO | [09:21] Sofia, [09:22] Sofia |
| FDD-98 | docs/FDD.md | Questão aberta | RFC-QA-05 — preservar UUID e snapshot no replay para evitar efeitos repetidos? | TRANSCRICAO | [09:18] Diego, [09:25] Diego |
| FDD-99 | docs/FDD.md | Questão aberta | RFC-QA-07 — separar resultados por destino e reenviar só falhas? | TRANSCRICAO | [09:33] Marcos, [09:44] Sofia, [09:15] Diego |
| FDD-100 | docs/FDD.md | Questão aberta | Como comprovar autorização por cliente e negar acesso cruzado antes da exposição externa? | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-101 | docs/FDD.md | Proposta técnica | Ponto de entrada e script próprios para o worker | TRANSCRICAO | [09:11] Larissa |
| FDD-102 | docs/FDD.md | Proposta técnica | Aplicar migração aditiva antes da publicação e preservar contratos de pedidos | CODIGO | prisma/schema.prisma |
| FDD-103 | docs/FDD.md | Teste proposto | Testar o corte proposto em 65.536 e 65.537 bytes | TRANSCRICAO | [09:24] Larissa |
| FDD-104 | docs/FDD.md | Teste proposto | Simular dois destinos e repetir apenas o que falhou | TRANSCRICAO | [09:33] Marcos, [09:44] Sofia |
| FDD-105 | docs/FDD.md | Teste proposto | Medir chegada abaixo de dez segundos com fila vazia e destino saudável | TRANSCRICAO | [09:02] Marcos |
| FDD-106 | docs/FDD.md | Teste proposto | Concorrer dois replays ADMIN e verificar um aceite, um conflito e uma autoria | TRANSCRICAO | [09:36] Sofia, [09:18] Diego |
| FDD-107 | docs/FDD.md | Teste proposto | Verificar ambas as chaves antes de 24 h e somente a nova após expiração | TRANSCRICAO | [09:21] Sofia |
| FDD-108 | docs/FDD.md | Teste proposto | Perder a confirmação e observar efeito único no receptor | TRANSCRICAO | [09:24] Diego, [09:25] Diego |
| FDD-109 | docs/FDD.md | Risco inferido | Rever ordenação antes de escalar o worker | TRANSCRICAO | [09:12] Diego, [09:13] Larissa |
| FDD-110 | docs/FDD.md | Proposta técnica | Avaliar proteção reversível das chaves e sanitização das respostas persistidas | TRANSCRICAO | [09:22] Diego, [09:34] Marcos |
| FDD-111 | docs/FDD.md | Escopo ou restrição | Reservar dois dias úteis no mínimo para revisão de HMAC e geração de chaves | TRANSCRICAO | [09:46] Sofia, [09:49] Sofia |
| FDD-112 | docs/FDD.md | Proposta técnica | Validar URL localmente antes da conversão genérica de falhas Zod | CODIGO | src/middlewares/validate.middleware.ts |
| FDD-113 | docs/FDD.md | Proposta técnica | Propor autenticação de histórico pelos mesmos papéis do CRUD, sujeita ao escopo aprovado | TRANSCRICAO | [09:34] Marcos, [09:36] Marcos, [09:37] Sofia |
| FDD-114 | docs/FDD.md | Proposta técnica | Aceitar apenas segredo emitido pelo OMS e exibi-lo somente na emissão | TRANSCRICAO | [09:31] Marcos, [09:22] Diego |
| FDD-115 | docs/FDD.md | Decisão | Secret compartilhada exclusiva de cada endpoint | TRANSCRICAO | [09:21] Sofia |
| FDD-116 | docs/FDD.md | Decisão | Exigir HTTPS e rejeitar payload acima de 64 KB sem truncar | TRANSCRICAO | [09:23] Sofia, [09:24] Larissa |
| FDD-117 | docs/FDD.md | Proposta técnica | Omitir chaves, assinaturas, tokens e corpos dos logs | TRANSCRICAO | [09:29] Bruno, [09:22] Diego |
| FDD-118 | docs/FDD.md | Decisão | Registrar autor de cada replay administrativo para auditoria | TRANSCRICAO | [09:36] Sofia |
| FDD-119 | docs/FDD.md | Risco inferido | Verificar capacidade de conexões do banco para dois processos com clientes próprios | TRANSCRICAO | [09:29] Diego, [09:30] Bruno |
| FDD-120 | docs/FDD.md | Teste proposto | Verificar 401 sem JWT e 403 no replay por OPERATOR | CODIGO | src/middlewares/auth.middleware.ts, src/shared/errors/http-errors.ts |
| PRD-CTX-01 | docs/PRD.md | Contexto | Clientes B2B solicitaram notificações de saída; configuração sem painel | TRANSCRICAO | [09:00] Marcos, [09:02] Marcos, [09:40] Larissa |
| PRD-PROB-01 | docs/PRD.md | Problema e estimativa | Consultas lentas e caras; risco até fim do trimestre, expectativa para novembro, estimativa de três sprints e confirmação pendente | TRANSCRICAO | [09:00] Marcos, [09:45] Marcos, [09:46] Larissa, [09:47] Marcos |
| PRD-PUB-01 | docs/PRD.md | Público e cenário | Clientes configuram status de interesse por destino | TRANSCRICAO | [09:00] Marcos, [09:33] Marcos |
| PRD-PUB-02 | docs/PRD.md | Público e proposta | Histórico para usuários autorizados é proposta; replay exige ADMIN; vínculo por cliente está pendente | TRANSCRICAO | [09:32] Bruno, [09:34] Marcos, [09:36] Sofia, [09:36] Larissa, [09:37] Sofia |
| PRD-MET-01 | docs/PRD.md | Objetivo e validação proposta | Expectativa inferior a dez segundos; medição controlada proposta sem percentual acordado | TRANSCRICAO | [09:02] Marcos |
| PRD-MET-02 | docs/PRD.md | Objetivo e medição proposta | Reduzir consultas; comparar consultas por pedido em períodos equivalentes sem meta definida | TRANSCRICAO | [09:00] Marcos |
| PRD-ESC-01 | docs/PRD.md | Escopo | Notificações de saída, configuração, histórico, segurança, recuperação e documentação no portal | TRANSCRICAO | [09:02] Marcos, [09:31] Marcos, [09:34] Marcos, [09:48] Larissa, [09:26] Marcos, [09:40] Marcos |
| PRD-OUT-01 | docs/PRD.md | Exclusão | Não receber webhooks dos clientes | TRANSCRICAO | [09:02] Marcos |
| PRD-OUT-02 | docs/PRD.md | Exclusão | Avisos por e-mail adiados | TRANSCRICAO | [09:37] Larissa |
| PRD-OUT-03 | docs/PRD.md | Exclusão | Dashboard visual fora desta fase | TRANSCRICAO | [09:40] Larissa |
| PRD-OUT-04 | docs/PRD.md | Exclusão | Limite de saída fica para decisão posterior | TRANSCRICAO | [09:39] Diego, [09:39] Larissa |
| PRD-OUT-05 | docs/PRD.md | Exclusão | Arquivamento de eventos entregues fica para outra fase | TRANSCRICAO | [09:08] Diego |
| PRD-FR-01 | docs/PRD.md | Requisito funcional | Cadastro autenticado com cliente na requisição, filtros e chave gerada | TRANSCRICAO | [09:31] Marcos, [09:32] Larissa |
| PRD-FR-02 | docs/PRD.md | Requisito funcional | Listar, editar e remover destinos | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-03 | docs/PRD.md | Requisito funcional | Filtrar status por destino antes da inserção | TRANSCRICAO | [09:33] Marcos, [09:34] Bruno |
| PRD-FR-04 | docs/PRD.md | Requisito funcional | Registrar evento atomicamente e preservar snapshot | TRANSCRICAO | [09:40] Bruno, [09:52] Larissa |
| PRD-FR-05 | docs/PRD.md | Requisito funcional | Enviar dados básicos sem itens de forma assíncrona | TRANSCRICAO | [09:06] Diego, [09:43] Diego |
| PRD-FR-06 | docs/PRD.md | Requisito funcional | Assinar corpo com HMAC-SHA256 e chave por destino | TRANSCRICAO | [09:20] Sofia, [09:21] Sofia, [09:22] Sofia |
| PRD-FR-07 | docs/PRD.md | Requisito funcional | Rotação de chave com janela de 24 horas | TRANSCRICAO | [09:21] Sofia, [09:22] Sofia |
| PRD-FR-08 | docs/PRD.md | Requisito funcional | Identificar evento para deduplicação e destino de entrega | TRANSCRICAO | [09:25] Diego, [09:44] Sofia, [09:45] Diego |
| PRD-FR-09 | docs/PRD.md | Requisito funcional | Consultar histórico com resultado, payload, resposta e tempo | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-10 | docs/PRD.md | Requisito funcional | Retentativas com backoff e DLQ para falhas | TRANSCRICAO | [09:15] Diego, [09:18] Diego |
| PRD-FR-11 | docs/PRD.md | Requisito funcional | Replay manual restrito a ADMIN com auditoria | TRANSCRICAO | [09:18] Diego, [09:36] Sofia, [09:36] Larissa |
| PRD-NFR-01 | docs/PRD.md | Requisito não funcional | Meta inferior a dez segundos e polling a cada dois segundos | TRANSCRICAO | [09:02] Marcos, [09:09] Diego |
| PRD-NFR-02 | docs/PRD.md | Requisito não funcional | Exigir HTTPS e limitar payload a 64 KB | TRANSCRICAO | [09:23] Sofia, [09:24] Larissa |
| PRD-NFR-03 | docs/PRD.md | Requisito e questão derivada | Timeout de dez segundos; conciliação das cinco tentativas e cinco intervalos em aberto | TRANSCRICAO | [09:42] Diego, [09:17] Diego, [09:48] Larissa |
| PRD-NFR-04 | docs/PRD.md | Requisito e questão derivada | At-least-once e ordem pressuposta por pedido com um worker; ordem durante backoff em aberto | TRANSCRICAO | [09:12] Diego, [09:13] Larissa, [09:15] Diego, [09:26] Larissa |
| PRD-NFR-05 | docs/PRD.md | Requisito não funcional | Destino indisponível não bloqueia pedido; falha de outbox reverte transação | TRANSCRICAO | [09:04] Bruno, [09:40] Bruno |
| PRD-DEC-01 | docs/PRD.md | Decisão e trade-off | Outbox MySQL e worker desacoplado evitam Redis com custo operacional | TRANSCRICAO | [09:06] Diego, [09:07] Diego, [09:11] Diego |
| PRD-DEC-02 | docs/PRD.md | Decisão e trade-off | Backoff e DLQ limitam tentativas; deduplicação cabe ao cliente | TRANSCRICAO | [09:15] Diego, [09:18] Diego, [09:25] Diego |
| PRD-DEC-03 | docs/PRD.md | Decisão e trade-off | Chaves por destino, rotação e gestão de credenciais pelos clientes | TRANSCRICAO | [09:20] Sofia, [09:21] Sofia, [09:22] Sofia |
| PRD-DEP-01 | docs/PRD.md | Dependência | Transação, MySQL, worker separado e reuso dos padrões existentes | TRANSCRICAO | [09:06] Diego, [09:07] Diego, [09:11] Diego, [09:30] Larissa, [09:40] Bruno |
| PRD-DEP-02 | docs/PRD.md | Dependência | Revisão de segurança de ao menos dois dias úteis incluída na estimativa | TRANSCRICAO | [09:46] Sofia, [09:47] Larissa |
| PRD-RSK-01 | docs/PRD.md | Risco e mitigação proposta | Destino lento afeta latência; timeout, retry e DLQ | TRANSCRICAO | [09:02] Marcos, [09:15] Diego, [09:18] Diego, [09:42] Diego |
| PRD-RSK-02 | docs/PRD.md | Risco e mitigação proposta | Duplicatas exigem deduplicação no cliente | TRANSCRICAO | [09:24] Diego, [09:25] Diego, [09:26] Marcos |
| PRD-RSK-03 | docs/PRD.md | Risco e mitigação proposta | Exposição de credenciais; HTTPS, assinatura e revisão de segurança | TRANSCRICAO | [09:19] Sofia, [09:21] Sofia, [09:23] Sofia, [09:46] Sofia |
| PRD-RSK-04 | docs/PRD.md | Risco e mitigação proposta | Crescimento da outbox; índices, lotes e arquivamento futuro | TRANSCRICAO | [09:07] Bruno, [09:08] Diego |
| PRD-AC-01 | docs/PRD.md | Aceite proposto | Validar cadastro, manutenção e seleção de status | TRANSCRICAO | [09:31] Marcos, [09:33] Bruno |
| PRD-AC-02 | docs/PRD.md | Aceite proposto | Validar filtro, snapshot e rollback | TRANSCRICAO | [09:34] Bruno, [09:40] Bruno, [09:52] Larissa |
| PRD-AC-03 | docs/PRD.md | Aceite proposto | Medir latência com receptor saudável e testar indisponibilidade | TRANSCRICAO | [09:02] Marcos, [09:04] Bruno |
| PRD-AC-04 | docs/PRD.md | Aceite proposto | Validar assinatura, identificação, HTTPS, tamanho e rotação | TRANSCRICAO | [09:20] Sofia, [09:21] Sofia, [09:23] Sofia, [09:24] Larissa, [09:44] Diego, [09:44] Sofia, [09:45] Diego |
| PRD-AC-05 | docs/PRD.md | Aceite proposto | Validar timeout, falhas, DLQ, replay ADMIN e auditoria | TRANSCRICAO | [09:15] Diego, [09:18] Diego, [09:36] Sofia, [09:42] Diego, [09:48] Larissa |
| PRD-AC-06 | docs/PRD.md | Aceite proposto | Validar deduplicação de retentativas pelo UUID | TRANSCRICAO | [09:25] Diego, [09:26] Larissa |
| PRD-VAL-01 | docs/PRD.md | Teste proposto | Testar API, autenticação, permissões, atomicidade e filtros | TRANSCRICAO | [09:32] Larissa, [09:34] Bruno, [09:36] Sofia, [09:40] Bruno |
| PRD-QA-01 | docs/PRD.md | Questões derivadas | Assinatura na rotação, identidade no replay, ordem em backoff e confirmação por destino; RFC-QA-04 a 07 | TRANSCRICAO | [09:21] Sofia, [09:18] Diego, [09:25] Diego, [09:12] Diego, [09:15] Diego, [09:33] Marcos, [09:44] Sofia |
| PRD-DEP-03 | docs/PRD.md | Dependência | Consumidor expõe HTTPS, valida assinatura e deduplica | TRANSCRICAO | [09:20] Sofia, [09:23] Sofia, [09:25] Diego |
| PRD-DEP-04 | docs/PRD.md | Dependência | Marcos documentará a integração no portal | TRANSCRICAO | [09:26] Marcos, [09:40] Marcos |
| PRD-RSK-05 | docs/PRD.md | Risco e mitigação proposta | Acesso entre clientes; definir política por vínculo antes da exposição | CODIGO | src/middlewares/auth.middleware.ts |
| PRD-AC-07 | docs/PRD.md | Aceite proposto | Verificar envio assíncrono, dados básicos sem itens e consulta de detalhes | TRANSCRICAO | [09:06] Diego, [09:43] Diego |
| PRD-AC-08 | docs/PRD.md | Aceite proposto | Verificar histórico com resultado, payload, resposta disponível e duração | TRANSCRICAO | [09:34] Marcos |
| PRD-AC-09 | docs/PRD.md | Aceite condicionado | Após aprovação da política, impedir acesso cruzado indevido sem exposição ou efeitos | CODIGO | src/middlewares/auth.middleware.ts |
| PRD-VAL-02 | docs/PRD.md | Teste proposto | Validar ponta a ponta os comportamentos e testar questões condicionadas após definição | TRANSCRICAO | [09:02] Marcos, [09:20] Sofia, [09:21] Sofia, [09:25] Diego, [09:34] Marcos, [09:36] Sofia, [09:43] Diego |
| PRD-VAL-03 | docs/PRD.md | Validação proposta e decisão | Validar documentação com integradores; revisão de segurança antes do deploy | TRANSCRICAO | [09:26] Marcos, [09:40] Marcos, [09:46] Sofia |
| PRD-AC-10 | docs/PRD.md | Aceite proposto e condicionado | Verificar polling e, após decisão, ordem por pedido durante backoff | TRANSCRICAO | [09:09] Diego, [09:12] Diego, [09:13] Larissa, [09:15] Diego |
