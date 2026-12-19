# ADR-004 — HMAC-SHA256 com secret por endpoint e rotação

## Status

Aceito na reunião técnica para a feature de webhooks de pedidos ([09:22] Sofia, [09:48] Larissa).

## Contexto

Os webhooks enviam dados de pedidos a destinos externos. O cliente precisa verificar a origem da requisição e a integridade do corpo recebido ([09:19] Sofia). A verificação ocorrerá no destino, enquanto a autenticação das requisições à API do OMS já usa JWT no [middleware de autenticação](../../src/middlewares/auth.middleware.ts).

## Decisão

O worker definido no [ADR-002](ADR-002-worker-separado-com-polling-no-mysql.md) calculará um HMAC-SHA256 sobre o corpo de cada requisição de entrega e enviará o resultado no header `X-Signature`. Cada endpoint terá uma secret própria, compartilhada entre o OMS e o cliente, que a usará para verificar a assinatura ([09:20] Sofia, [09:21] Sofia, [09:22] Sofia, [09:44] Diego).

A API permitirá solicitar uma nova secret para o endpoint. Durante as primeiras 24 horas após a rotação, a secret anterior continuará válida em paralelo à nova, dando ao cliente tempo para migrar. Ao fim da janela, a anterior perderá a validade ([09:21] Sofia, [09:22] Sofia, [09:48] Larissa).

**Questão derivada para o RFC/FDD.** O comportamento das entregas enquanto as duas credenciais estiverem válidas precisa ser detalhado, inclusive qual credencial o worker usa para assinar os envios durante a janela ([09:21] Sofia, [09:22] Sofia).

## Alternativas Consideradas

- **Secret global da plataforma.** A gestão de uma credencial única seria mais simples, uma vantagem inferida. Sofia descartou essa opção porque o vazamento de uma única secret comprometeria todos os endpoints. Uma secret por endpoint limita o impacto ao cadastro associado à credencial exposta ([09:21] Sofia).
- **Troca imediata da secret.** Alternativa plausível derivada da janela de rotação. Expiraria a credencial anterior de imediato e exigiria sincronizar a troca com a atualização do verificador do cliente. A janela de 24 horas acomoda essa migração ([09:21] Sofia).

## Consequências

- **Positivas.** O consumidor pode verificar a origem e a integridade do corpo recebido, e a exposição de uma secret afeta o endpoint associado. A sobreposição de 24 horas permite que o cliente migre sua integração durante a rotação ([09:19] Sofia, [09:20] Sofia, [09:21] Sofia).
- **Negativas.** O OMS precisa gerir credenciais por endpoint e controlar a expiração da versão anterior. Durante a janela de transição, a secret anterior ainda é válida. O consumidor precisa implementar a verificação e atualizar a credencial ao rotacioná-la ([09:20] Sofia, [09:21] Sofia).
