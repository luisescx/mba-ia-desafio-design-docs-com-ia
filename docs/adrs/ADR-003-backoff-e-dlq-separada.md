# ADR-003 — Backoff e DLQ separada para falhas de entrega

## Status

Aceito na reunião técnica para a feature de webhooks de pedidos ([09:17] Larissa, [09:48] Larissa). A aplicação da sequência de backoff ao total declarado fica em aberto para o RFC.

## Contexto

O worker do [ADR-002](ADR-002-worker-separado-com-polling-no-mysql.md) envia notificações a endpoints de clientes que podem ficar indisponíveis temporariamente. A política precisa dar tempo para o destino se recuperar e estabelecer um limite para as retentativas automáticas ([09:14] Larissa, [09:15] Diego, [09:16] Diego).

## Decisão

Adotar retentativas automáticas com backoff exponencial, com limite declarado de **cinco tentativas no total**. A sequência registrada na reunião foi `1m/5m/30m/2h/12h` ([09:15] Diego, [09:17] Diego, [09:17] Larissa, [09:48] Larissa). Quando o limite for atingido sem sucesso, encaminhar a falha para uma DLQ persistida na tabela separada `webhook_dead_letter`, com payload, motivo e timestamp da falha ([09:18] Diego, [09:48] Larissa).

Permitir replay manual por administrador, recolocando o evento como pendente na outbox. A integração reutilizará o middleware [`requireRole`](../../src/middlewares/auth.middleware.ts#L49) para exigir o papel `ADMIN`. O endpoint deve registrar quem realizou o replay para fins de auditoria ([09:18] Diego, [09:19] Larissa, [09:36] Larissa, [09:36] Sofia).

**Questão derivada para o RFC.** Cinco envios comportam quatro esperas entre tentativas. Aplicar os cinco intervalos citados após o envio inicial produziria seis envios. A conciliação entre o total declarado e a sequência efetiva de esperas fica em aberto para o RFC ([09:17] Diego, [09:17] Larissa, [09:48] Larissa).

## Alternativas Consideradas

- **Retentativas indefinidas com backoff.** Ampliariam a chance de recuperação após indisponibilidades longas, mas manteriam eventos pendentes indefinidamente se o destino deixasse de existir ([09:15] Diego).
- **Limite de três tentativas.** Encerraria mais cedo o processamento de falhas, mas a janela discutida poderia terminar durante uma manutenção temporária do cliente ([09:16] Bruno, [09:16] Diego).
- **Manter as falhas como `failed` na própria outbox.** A alternativa levantada por Larissa evitaria uma tabela separada e manteria no mesmo lugar os registros de processamento e as falhas esgotadas. Diego defendeu que a DLQ separada simplifica a leitura da outbox e preserva dados para diagnóstico e replay ([09:17] Larissa, [09:18] Diego).

## Consequências

- **Positivas.** O backoff dá tempo para o destino se recuperar e o limite encerra a retentativa automática de falhas persistentes. A DLQ preserva as informações necessárias para investigar a falha e solicitar replay ([09:15] Diego, [09:16] Diego, [09:18] Diego).
- **Negativas.** O backoff posterga novos envios. Após o esgotamento, a operação precisa manter os registros em uma tabela adicional e acionar o replay manual para voltar a tentar a entrega ([09:17] Diego, [09:18] Diego, [09:19] Larissa).
