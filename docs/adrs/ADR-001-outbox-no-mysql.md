# ADR-001 — Outbox transacional no MySQL

## Status

Aceito na reunião técnica para a feature de webhooks de pedidos ([09:08] Larissa, [09:48] Larissa). A integração descrita abaixo será implementada como parte da feature.

## Contexto

Clientes B2B precisam receber notificações de mudança de status dos pedidos. Hoje, consultam periodicamente o OMS para detectar essas mudanças ([09:00] Marcos).

Em [`src/modules/orders/order.service.ts`](../../src/modules/orders/order.service.ts#L126), `OrderService.changeStatus` executa uma transação Prisma. Dentro dela, o método valida a transição, ajusta o estoque quando aplicável, atualiza o status do pedido e grava o histórico. O [schema Prisma](../../prisma/schema.prisma) usa MySQL e mapeia `Order` e `OrderStatusHistory` para `orders` e `order_status_history`, respectivamente.

A feature precisa registrar o evento de uma mudança elegível junto com a própria mudança, mantendo a latência e as falhas do endpoint do cliente fora da transação de pedidos ([09:04] Bruno, [09:06] Diego, [09:40] Bruno).

## Decisão

Usar o MySQL existente para persistir os eventos em uma nova tabela `webhook_outbox`. A feature estenderá `OrderService.changeStatus` para gravar o evento com o mesmo cliente transacional `tx` que atualiza o pedido, o histórico e o estoque. Bruno propôs encapsular a gravação em `publishWebhookEvent`, recebendo esse cliente. O commit confirma a mudança e o registro do evento juntos. Se a inserção falhar, a mudança sofre rollback. O [worker separado](ADR-002-worker-separado-com-polling-no-mysql.md) lê os eventos confirmados e realiza o envio HTTP ([09:06] Diego, [09:08] Larissa, [09:40] Bruno, [09:41] Bruno, [09:41] Diego).

A inserção ocorre quando houver webhook do cliente interessado no novo status. O evento recebe um UUID, usado para [deduplicação pelo consumidor](ADR-005-at-least-once-com-x-event-id.md), e guarda o payload renderizado no momento da inserção para refletir o pedido naquele instante ([09:34] Bruno, [09:25] Diego, [09:51] Larissa, [09:52] Larissa).

## Alternativas Consideradas

- **Envio HTTP síncrono no serviço de pedidos.** A vantagem inferida é poder tentar o envio imediatamente, sem uma tabela intermediária. Segundo Bruno, a latência do endpoint prolongaria a transação de mudança de status e a indisponibilidade do destino exporia a operação de pedidos à falha do envio ([09:03] Larissa, [09:04] Bruno).
- **Redis Streams.** Oferece um canal assíncrono para o worker consumir eventos, mas acrescentaria infraestrutura Redis para um time pequeno. A equipe considerou suficiente reutilizar o MySQL existente ([09:07] Larissa, [09:07] Diego).
- **Outbox com apenas o identificador do pedido e renderização no envio.** Bruno levantou essa alternativa. Guardar só o ID reduziria os dados persistidos, uma vantagem inferida. Larissa preferiu guardar o payload renderizado para preservar o estado que motivou a notificação ([09:51] Bruno, [09:52] Larissa).

## Consequências

- **Positivas.** A mudança elegível e seu evento têm o mesmo resultado transacional. O envio é desacoplado da requisição de mudança de status, e o sistema reaproveita a infraestrutura MySQL ([09:06] Diego, [09:07] Diego).
- **Negativas.** A operação de pedidos passa a incluir uma escrita adicional para mudanças elegíveis e depende do sucesso dessa escrita. A outbox também acumula registros. Para limitar o custo das leituras, a reunião previu índices por status e por data de criação e leitura dos pendentes em lotes pequenos. O arquivamento dos entregues ficou fora do escopo desta fase ([09:40] Bruno, [09:07] Bruno, [09:08] Diego).
