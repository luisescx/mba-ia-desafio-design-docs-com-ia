# RFC — Webhooks de mudança de status de pedidos

| Campo | Valor |
| --- | --- |
| Autor | luisescx |
| Status | Em revisão |
| Data | 19/12/2026 |
| Revisores | Larissa (Tech Lead), Marcos (Produto), Bruno (Pedidos), Diego (Plataforma) e Sofia (Segurança) |

## Resumo executivo (TL;DR)

Propomos registrar cada mudança de status de interesse do cliente na mesma transação MySQL que atualiza o pedido. Um processo separado consultará esses eventos a cada dois segundos e enviará webhooks assinados. Assim, o OMS poderá confirmar a mudança de status mesmo quando o destino estiver indisponível. A contrapartida é operar uma fila no banco e exigir que os consumidores reconheçam entregas duplicadas.

Pedimos à equipe que valide o fluxo de entrega e esclareça a ordem de entrega durante retentativas, a contagem de tentativas, a assinatura durante a rotação de credenciais e a identidade do evento no reprocessamento.

## Contexto e problema

Atlas Comercial, MaxDistribuição e Nova Cargo consultam periodicamente `GET /orders` para descobrir mudanças de status. Consultas frequentes encarecem a integração e consultas espaçadas atrasam a atualização. A Atlas sinalizou risco de migração para um concorrente. Os três clientes consideram aceitável receber a mudança em **menos de dez segundos** ([reunião técnica](../TRANSCRICAO.md), 09:00–09:03).

Hoje, [OrderService.changeStatus](../src/modules/orders/order.service.ts#L126) valida a transição, ajusta o estoque quando necessário e grava o status e o histórico em uma transação Prisma. O desafio é preservar essa consistência e impedir que a disponibilidade de um serviço externo determine o resultado da mudança de status.

## Proposta técnica

### Configuração e seleção dos eventos

A primeira versão enviará notificações do OMS para os clientes. Pela API autenticada, o usuário poderá cadastrar, listar, editar e remover endpoints e consultar o histórico de entregas. O JWT identifica o operador. A requisição informará o cliente associado ao cadastro (09:31–09:35). O módulo de webhooks seguirá a estrutura dos demais domínios e reutilizará Zod para validação, `AppError` e o middleware central para erros e Pino para logs (09:30).

Cada endpoint selecionará os status de destino que deseja receber. Por exemplo, se o único endpoint do cliente assinar apenas `SHIPPED` e `DELIVERED`, a passagem para `SHIPPED` gerará uma notificação. Uma mudança para um status fora dessa lista dispensará a escrita na fila.

### Da mudança de status à entrega

1. **Registrar a mudança.** Havendo interesse, o serviço gravará um evento na outbox, uma tabela de saída no MySQL, dentro da transação do pedido. O evento terá um UUID e o conteúdo da notificação já preparado com os dados daquele instante. Se o pedido avançar para `DELIVERED` antes do envio de `SHIPPED`, a primeira mensagem ainda descreverá a transição original (09:40–09:41 e 09:51–09:52).
2. **Enviar após a confirmação.** Um único worker, executado separadamente da API, consultará a outbox a cada dois segundos e processará pequenos lotes de pendências, começando pelas mais antigas. O worker assinará o corpo de cada requisição HTTPS com HMAC-SHA256 usando uma chave secreta compartilhada com o cliente e exclusiva de cada endpoint. O destinatário poderá verificar a assinatura em `X-Signature` e deduplicar as entregas pelo UUID em `X-Event-Id` (09:08–09:13, 09:19–09:26 e 09:44).
3. **Tratar falhas.** O worker registrará o resultado do envio. Sem resposta em dez segundos, a tentativa falha. A reunião definiu o backoff como exponencial e declarou cinco tentativas no total (09:48). Esgotado esse limite, o evento seguirá para uma fila persistente de falhas (DLQ) separada, com os dados necessários ao diagnóstico. Apenas um operador com papel `ADMIN` poderá recolocá-lo manualmente na outbox como pendente, com registro de autoria para auditoria (09:14–09:19, 09:34, 09:36 e 09:42).

## Alternativas consideradas

| Alternativa discutida | Benefício inferido e motivo do descarte |
| --- | --- |
| Enviar HTTP dentro da transação (09:03–09:04) | Permitiria iniciar o envio imediatamente, mas um destino lento prolongaria a transação e uma falha externa poderia impedir a atualização do pedido. |
| Usar Redis Streams (09:07) | Desacoplaria o envio com um fluxo de eventos dedicado. A equipe pequena teria de operar mais um serviço quando o MySQL existente já atende ao fluxo proposto. |
| Manter falhas definitivas na outbox (09:17–09:18) | Economizaria uma tabela. Separar a DLQ simplifica a consulta de pendências e mantém os dados para investigação e reprocessamento. |

## Questões em aberto

### Pontos adiados na reunião

- **Limite de envios por cliente (09:38–09:39).** Rajadas de mudanças sobrecarregam os destinos? A equipe observará o tráfego antes de decidir se deve limitar os envios.
- **Avisos por e-mail (09:37–09:38).** Falhas consecutivas justificam avisar o cliente por outro canal? A equipe reavaliará a necessidade em fase posterior, após medir o impacto.

### Dúvidas identificadas na revisão dos ADRs

- **Ordenação (ADR-002).** Durante o backoff, eventos posteriores do mesmo pedido podem ser entregues antes do evento que falhou?
- **Tentativas (ADR-003).** A reunião registrou cinco envios no total e esperas de 1 min, 5 min, 30 min, 2 h e 12 h. Cinco envios comportam quatro esperas. Quais intervalos aplicar ou qual total revisar?
- **Rotação (ADR-004).** As chaves antiga e nova serão válidas por 24 horas após a troca. Como assinar as entregas para que clientes em diferentes momentos da migração consigam validá-las?
- **Reprocessamento (ADR-005).** O replay manual preservará o `X-Event-Id` original ou receberá outro UUID? A escolha afeta a deduplicação de eventos já processados pelo cliente.

### Questão derivada da análise do fluxo

- **Vários destinos.** Se dois endpoints assinam o mesmo status e só um confirma o recebimento, como registrar os resultados e decidir quais envios repetir?

## Impacto e riscos

- **Pedidos e banco.** A escrita adicional garante que pedido e evento sejam confirmados juntos. Se a gravação do evento falhar, a mudança também será desfeita. Índices e leituras em lotes pequenos ajudarão a controlar o custo das consultas. O arquivamento de eventos entregues ficou para outra fase (09:07–09:08).
- **Latência.** Os clientes esperam receber a notificação em menos de dez segundos. O timeout de dez segundos vale para cada tentativa HTTP. A espera pelo próximo ciclo de consulta, o acúmulo de pendências e a lentidão do destino podem levar o tempo total além do esperado.
- **Ordenação.** Com um único worker lendo pendências por ordem de criação, a equipe pressupõe ordem por pedido, sem garantia global. Retentativas podem atrasar eventos anteriores, e a equipe precisará rever a ordenação se ampliar o número de workers (09:12–09:13).
- **Consumidores.** Se o destino processar a mensagem e a resposta se perder, o worker poderá repetir o envio. A semântica *at-least-once* exige deduplicação no cliente. Da identidade única por evento decorre o uso do mesmo UUID nas retentativas automáticas. Falhas persistentes podem exigir intervenção manual.
- **Operação e segurança.** A equipe precisará operar o worker e acompanhar falhas pela API e pelos logs. O painel visual fica fora desta fase. A estimativa de três sprints inclui pelo menos dois dias úteis para Sofia revisar a assinatura e a geração de chaves antes da implantação (09:39–09:40 e 09:46–09:49).

## Decisões relacionadas

- [ADR-001 — Outbox transacional no MySQL](adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002 — Worker separado com polling no MySQL](adrs/ADR-002-worker-separado-com-polling-no-mysql.md)
- [ADR-003 — Backoff e DLQ separada](adrs/ADR-003-backoff-e-dlq-separada.md)
- [ADR-004 — HMAC-SHA256 e rotação por endpoint](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md)
- [ADR-005 — Entrega at-least-once e deduplicação](adrs/ADR-005-at-least-once-com-x-event-id.md)
- [ADR-006 — Reuso dos padrões do projeto](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)
