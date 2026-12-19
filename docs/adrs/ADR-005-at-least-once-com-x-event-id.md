# ADR-005 — Entrega at-least-once com deduplicação por X-Event-Id

## Status

Aceito na reunião técnica para a feature de webhooks de pedidos ([09:26] Larissa).

## Contexto

O worker pode entregar o mesmo evento mais de uma vez. O consumidor precisa reconhecer essas duplicatas para evitar repetir os efeitos do processamento ([09:24] Diego, [09:25] Diego).

## Decisão

Adotar a semântica de entrega **at-least-once**, na qual o mesmo evento pode ser entregue mais de uma vez. A política de envio automático tem um limite de tentativas e encaminha as falhas esgotadas à DLQ, conforme o [ADR-003](ADR-003-backoff-e-dlq-separada.md) ([09:24] Diego, [09:26] Larissa, [09:48] Larissa).

Gerar um UUID por evento na inserção na [outbox](ADR-001-outbox-no-mysql.md) e enviá-lo no header `X-Event-Id`. Cabe ao consumidor usar esse valor para deduplicar as entregas. Disso decorre o uso do mesmo UUID no envio inicial e nas retentativas automáticas do evento ([09:25] Diego, [09:26] Larissa).

**Questão derivada para o RFC.** Diego descreveu o retorno à outbox no replay manual ([09:18] Diego) e o UUID único por evento atribuído na inserção ([09:25] Diego). Permanece em aberto se esse retorno preserva o `X-Event-Id` original ou gera outro.

## Alternativas Consideradas

- **Exactly-once.** A garantia de processar cada evento uma única vez exigiria coordenação adicional entre o OMS e o consumidor. A equipe preferiu evitar essa complexidade e atribuir ao consumidor a deduplicação pelo identificador do evento ([09:25] Diego, [09:26] Larissa).

## Consequências

- **Positivas.** Um identificador estável permite correlacionar envios do mesmo evento sem a coordenação exigida por exactly-once ([09:25] Diego).
- **Negativas.** O consumidor precisa registrar os identificadores já processados e tratar repetições de forma idempotente para evitar efeitos duplicados ([09:24] Diego, [09:25] Diego, [09:26] Larissa).
- **Esgotamento das tentativas.** Uma falha persistente pode consumir todas as tentativas sem entrega bem-sucedida. Se for necessário voltar a tentar após o envio à DLQ, a operação depende de replay manual conforme o ADR-003 ([09:18] Diego, [09:19] Larissa, [09:48] Larissa).
