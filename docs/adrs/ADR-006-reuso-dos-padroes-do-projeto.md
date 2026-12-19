# ADR-006 — Reuso dos padrões existentes do projeto

## Status

Aceito na reunião técnica para a feature de webhooks de pedidos ([09:30] Larissa, [09:48] Larissa).

## Contexto

O OMS organiza os domínios em módulos com rotas, controller, service, repository e schemas. O módulo de pedidos exemplifica essa divisão e usa [schemas Zod](../../src/modules/orders/order.schemas.ts). A API usa `AppError` como classe base dos [erros de aplicação](../../src/shared/errors/http-errors.ts) e centraliza o tratamento desses erros, dos erros de validação e dos erros do Prisma no [middleware de erros](../../src/middlewares/error.middleware.ts). O projeto também já oferece um [logger compartilhado com Pino](../../src/shared/logger/index.ts) ([09:27] Bruno, [09:29] Bruno).

## Decisão

- **Estrutura e validação.** Criar o módulo proposto em `src/modules/webhooks`, seguindo a divisão entre rotas, controller, service, repository e schemas Zod. A lógica de processamento ficará no módulo, com execução pelo processo separado definido no [ADR-002](ADR-002-worker-separado-com-polling-no-mysql.md) ([09:27] Bruno, [09:28] Bruno, [09:30] Larissa).
- **Erros e logs.** Reutilizar [`AppError`](../../src/shared/errors/app-error.ts) e o middleware centralizado nas rotas, com códigos de erro do novo módulo prefixados por `WEBHOOK_`. Reutilizar o logger Pino no módulo, inclusive no processamento do worker ([09:28] Bruno, [09:29] Larissa, [09:29] Bruno, [09:30] Larissa).
- **Autorização.** Reutilizar [`requireRole`](../../src/middlewares/auth.middleware.ts#L49) para exigir o papel `ADMIN` no replay manual, conforme o [ADR-003](ADR-003-backoff-e-dlq-separada.md) ([09:36] Larissa).

## Alternativas Consideradas

- **Convenções próprias para o módulo de webhooks.** Alternativa plausível derivada da decisão de reuso. Uma estrutura e componentes próprios dariam liberdade para adaptar os contratos e a organização ao domínio, com o custo de manter convenções paralelas para validação, erros e logs. A reunião optou pelos componentes já disponíveis e distinguiu os erros do módulo pelo prefixo `WEBHOOK_` ([09:28] Bruno, [09:29] Larissa, [09:29] Bruno, [09:30] Larissa).

## Consequências

- **Positivas.** A API de webhooks segue as mesmas convenções de validação, erros e autorização dos demais módulos. O prefixo permite identificar erros de webhooks dentro do padrão compartilhado, e os logs usam o logger existente ([09:29] Larissa, [09:29] Bruno, [09:30] Larissa, [09:36] Larissa).
- **Negativas.** Uma consequência inferida do reuso é o acoplamento aos contratos compartilhados. As rotas do módulo precisam expressar as falhas nos formatos aceitos pelo middleware central. O worker, por executar em outro processo, tratará as falhas de entrega no fluxo de retentativas e DLQ do ADR-003 ([09:11] Diego, [09:29] Bruno, [09:30] Larissa, [09:48] Larissa).
