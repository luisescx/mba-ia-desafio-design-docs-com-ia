# ADR-002 — Worker separado com polling no MySQL

## Status

Aceito na reunião técnica para a feature de webhooks de pedidos ([09:10] Larissa, [09:48] Larissa). O worker será implementado como parte da feature.

## Contexto

Os clientes B2B consideram aceitável receber a notificação em menos de 10 segundos ([09:02] Marcos). O [ADR-001](ADR-001-outbox-no-mysql.md) define a outbox transacional. A escolha deste ADR é como buscar os eventos pendentes e onde executar o envio HTTP ([09:06] Diego, [09:08] Larissa).

O ponto de entrada atual da API é [`src/server.ts`](../../src/server.ts), que inicializa o servidor HTTP com o cliente Prisma de [`src/config/database.ts`](../../src/config/database.ts). O [schema Prisma](../../prisma/schema.prisma) configura o datasource MySQL por meio de `DATABASE_URL`.

## Decisão

Executar um único worker em processo Node separado da API. A cada dois segundos, ele consulta a outbox no MySQL, seleciona os pendentes mais antigos por `created_at` em lotes pequenos, faz os envios HTTP e registra seus resultados ([09:06] Diego, [09:08] Diego, [09:09] Diego, [09:11] Diego, [09:12] Diego, [09:48] Larissa).

A integração proposta seguirá o padrão de inicialização de `src/server.ts`, com um novo ponto de entrada dedicado ao worker e um script próprio de inicialização. O worker usará uma instância própria de `PrismaClient` conectada ao mesmo MySQL pela mesma `DATABASE_URL` ([09:11] Larissa, [09:11] Diego, [09:30] Bruno).

## Alternativas Consideradas

- **Trigger MySQL para disparar o processamento.** Bruno sugeriu uma trigger para reagir mais rápido à inserção. Diego apontou que ela executa SQL e precisaria de um mecanismo adicional de sinalização para acordar o worker. A equipe aceitou a espera do polling de dois segundos como adequada à expectativa dos clientes ([09:09] Bruno, [09:09] Diego, [09:10] Marcos).
- **Worker no mesmo processo da API.** Manter um único processo simplificaria a operação, uma vantagem inferida. Diego apontou que reiniciar a API nesse cenário interromperia também o processamento dos webhooks ([09:11] Diego).

## Consequências

- **Positivas.** O processamento pode continuar durante uma reinicialização da API e reaproveita o MySQL existente, com consultas aos pendentes em lotes pequenos ([09:08] Diego, [09:11] Diego).
- **Negativas.** O desenho implica operar um processo adicional e consultar a outbox mesmo quando estiver vazia. Em condições normais, um evento gravado logo após uma consulta pode esperar até o próximo ciclo. A latência de entrega inclui essa espera, o processamento e o envio HTTP ([09:06] Diego, [09:09] Diego, [09:10] Larissa, [09:11] Diego).
- **Ordenação.** A equipe assumiu ordenação implícita restrita a cada `order_id` enquanto um único worker processar os pendentes por `created_at`. Particionamento por `order_id` e locking ficaram para uma eventual expansão para múltiplos workers ([09:12] Diego, [09:13] Diego, [09:13] Larissa).

**Questão derivada para o RFC.** Se eventos posteriores puderem avançar enquanto um envio falho aguarda o backoff do [ADR-003](ADR-003-backoff-e-dlq-separada.md), o consumidor poderá receber `PROCESSING` antes de `PAID` para o mesmo pedido. A ordem de entrega durante retentativas permanece em aberto ([09:12] Larissa, [09:12] Diego, [09:13] Larissa, [09:15] Diego).
