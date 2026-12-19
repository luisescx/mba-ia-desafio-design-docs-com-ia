# PRD — Notificações de mudança de status de pedidos

**Status:** em revisão · **Responsável por produto:** Marcos · [RFC](RFC.md) · [FDD](FDD.md) · [ADRs](adrs/README.md) · [Tracker](TRACKER.md)

Os identificadores deste documento são rastreados no tracker. Propostas de validação e avaliações de risco abaixo são identificadas como tal; não representam decisões adicionais da reunião.

## Resumo e contexto

**PRD-CTX-01.** O OMS receberá uma funcionalidade de webhooks de saída para notificar clientes B2B sobre mudanças de status dos próprios pedidos. Atlas Comercial, MaxDistribuição e Nova Cargo solicitaram a capacidade. A primeira versão disponibilizará a configuração e o acompanhamento pela API, sem interface visual.

## Problema e motivação

**PRD-PROB-01.** Hoje os clientes consultam periodicamente os pedidos para descobrir mudanças. Consultas frequentes tornam a integração custosa; consultas espaçadas atrasam a atualização. A Atlas indicou risco de migração para um concorrente sem a entrega até o fim do trimestre e manifestou expectativa para o fim de novembro. A equipe estimou três sprints, incluindo revisão de segurança; Marcos ficou de confirmar o prazo com a Atlas. Não foi registrado compromisso definitivo nem ano para novembro.

## Público-alvo e cenários de uso

**PRD-PUB-01.** Equipes de integração dos clientes B2B configuram destinos para receber apenas os status relevantes e atualizam seus próprios sistemas quando recebem uma notificação. Um cliente interessado em `SHIPPED` e `DELIVERED`, por exemplo, pode selecionar esses status por destino.

**PRD-PUB-02.** Usuários autenticados e autorizados poderão consultar o histórico para investigar entregas. Estender ao histórico os papéis do CRUD é uma proposta do [FDD](FDD.md); a autorização por vínculo entre usuário e cliente ainda precisa ser definida antes da exposição externa. Para replay, a reunião confirmou o papel ADMIN e o registro de autoria.

## Objetivos e métricas de sucesso

| ID | Objetivo e meta | Medição e limite |
| --- | --- | --- |
| PRD-MET-01 | Notificar em **menos de 10 segundos** após a mudança de status, expectativa informada pelos clientes. | Proposta: medir da mudança confirmada à chegada ao receptor HTTPS controlado, com fila vazia e receptor saudável. Não foi acordado percentual, volume ou SLO; indisponibilidade, fila e retentativas podem elevar a latência. |
| PRD-MET-02 | Reduzir a dependência de consultas periódicas para acompanhar mudanças de status. | Proposta: comparar consultas periódicas por pedido de clientes integrados em períodos equivalentes antes e depois da adoção. A reunião não definiu linha de base nem meta numérica. |

## Escopo

### Incluído

**PRD-ESC-01.** Notificações de saída sobre mudanças de status de pedidos, configuração de destinos e filtros, consulta de entregas, segurança, recuperação de falhas e documentação de integração para os clientes. O fluxo é assíncrono e preserva a consistência da mudança de status.

### Fora de escopo

- **PRD-OUT-01.** Receber webhooks enviados pelos clientes ao OMS.
- **PRD-OUT-02.** Avisos por e-mail em caso de falha, adiados para possível fase posterior.
- **PRD-OUT-03.** Dashboard visual; nesta fase haverá somente endpoints.
- **PRD-OUT-04.** Rate limiting de saída nesta fase; observar o tráfego antes de decidir.
- **PRD-OUT-05.** Arquivamento de eventos entregues, reservado para outra fase.

## Requisitos funcionais

| ID | Requisito |
| --- | --- |
| PRD-FR-01 | Permitir a usuário autenticado cadastrar um destino associado a um cliente, informando URL e status de interesse; gerar e devolver a chave secreta na criação. O identificador do cliente é informado na requisição, não extraído do JWT atual. |
| PRD-FR-02 | Permitir listar os destinos de um cliente, editar e remover um destino por meio da API autenticada. |
| PRD-FR-03 | Permitir selecionar, por destino, os status de pedido que geram notificações; não registrar evento na outbox quando nenhum destino do cliente tiver interesse no novo status. |
| PRD-FR-04 | Registrar o evento interessado junto com a mudança de status, de forma atômica, preservando os dados da mudança no momento em que ocorreu. |
| PRD-FR-05 | Enviar assincronamente ao destino uma notificação com os dados básicos do pedido e da transição, sem itens; o cliente pode consultar o pedido para obter detalhes. |
| PRD-FR-06 | Assinar o corpo da notificação com HMAC-SHA256 e chave exclusiva por destino, permitindo ao receptor validar origem e integridade. |
| PRD-FR-07 | Permitir rotacionar a chave pela API, mantendo a anterior válida por 24 horas em paralelo com a nova. O formato de assinatura durante a janela depende de validação. |
| PRD-FR-08 | Identificar cada evento por UUID em `X-Event-Id` para permitir deduplicação pelo receptor, pois entregas podem ser repetidas; identificar o destino em `X-Webhook-Id`. |
| PRD-FR-09 | Registrar tentativas e disponibilizar histórico de entregas com sucesso ou falha, payload, resposta e tempo de resposta. |
| PRD-FR-10 | Retentar falhas com backoff e, após esgotar o limite, preservar o evento e o motivo em uma DLQ para diagnóstico. |
| PRD-FR-11 | Permitir apenas a usuário com papel ADMIN solicitar replay manual de uma entrada da DLQ e registrar a autoria para auditoria. |

## Requisitos não funcionais

| ID | Requisito |
| --- | --- |
| PRD-NFR-01 | Buscar a meta de chegada inferior a 10 segundos; o worker consulta a fila a cada 2 segundos. A meta não equivale a uma garantia sob qualquer carga ou falha. |
| PRD-NFR-02 | Aceitar apenas destinos HTTPS e rejeitar payloads acima de 64 KB. |
| PRD-NFR-03 | Tratar ausência de resposta após 10 segundos como falha de tentativa. A conciliação entre as cinco tentativas e os cinco intervalos registrados na reunião é uma questão derivada em aberto ([RFC](RFC.md)). |
| PRD-NFR-04 | Adotar entrega at-least-once: o consumidor deve tolerar duplicatas. A equipe pressupôs ordem por pedido com um único worker, sem garantia global. A ordem durante backoff é uma questão derivada em aberto ([RFC](RFC.md)). |
| PRD-NFR-05 | Preservar o processamento do pedido diante de indisponibilidade do destino externo; falha ao gravar o evento na transação deve reverter a mudança. |

## Decisões e trade-offs principais

**PRD-DEC-01.** A outbox no MySQL e o worker separado desacoplam a chamada externa da mudança de status e evitam a infraestrutura adicional de Redis, ao custo de operar e acompanhar uma fila no banco ([ADR-001](adrs/ADR-001-outbox-no-mysql.md), [ADR-002](adrs/ADR-002-worker-separado-com-polling-no-mysql.md)).

**PRD-DEC-02.** Retentativas limitadas e DLQ permitem recuperação sem manter tentativas indefinidas, mas falhas persistentes exigem intervenção administrativa ([ADR-003](adrs/ADR-003-backoff-e-dlq-separada.md)). A entrega at-least-once evita a complexidade de coordenação de exactly-once, transferindo a deduplicação ao receptor ([ADR-005](adrs/ADR-005-at-least-once-com-x-event-id.md)).

**PRD-DEC-03.** Chaves por destino e rotação protegem as integrações, com custo de gestão de credenciais pelos clientes ([ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md)).

**PRD-QA-01.** Permanecem em revisão as questões derivadas sobre assinatura durante a rotação (RFC-QA-04), identidade do evento no replay (RFC-QA-05), ordem durante o backoff (RFC-QA-06) e confirmação de múltiplos destinos (RFC-QA-07). Ver [RFC](RFC.md) e [FDD](FDD.md).

## Dependências

**PRD-DEP-01.** A funcionalidade depende da transação existente de mudança de status, do MySQL, de um worker separado e do [reuso dos padrões do projeto](adrs/ADR-006-reuso-dos-padroes-do-projeto.md).

**PRD-DEP-02.** Reservar pelo menos dois dias úteis para Sofia revisar geração de chaves e assinatura antes do deploy. A estimativa de três sprints inclui essa revisão.

**PRD-DEP-03.** O consumidor precisa expor HTTPS, validar a assinatura e tratar duplicatas.

**PRD-DEP-04.** Marcos documentará a integração no portal para os clientes.

## Riscos e mitigação

Probabilidade e impacto são avaliações qualitativas propostas para priorização, não estimativas acordadas na reunião.

| ID | Risco | Probabilidade | Impacto | Mitigação proposta |
| --- | --- | --- | --- | --- |
| PRD-RSK-01 | Destino indisponível ou lento atrasa entregas e impede a meta de latência. | Média | Alto | Aplicar timeout, retentativas e DLQ; acompanhar falhas e permitir replay administrativo. |
| PRD-RSK-02 | Entregas duplicadas geram processamento repetido no cliente. | Média | Alto | Documentar `X-Event-Id` e orientar deduplicação no consumidor; validar com um receptor de teste. |
| PRD-RSK-03 | Exposição ou uso indevido de credenciais compromete uma integração. | Média | Alto | Exigir HTTPS e assinatura e revisar geração e uso de chaves antes do deploy. |
| PRD-RSK-05 | Acesso indevido entre clientes expõe dados de pedidos. | Média | Alto | Definir com Produto e Segurança a autorização por cliente antes da exposição externa e validar acessos indevidos. |
| PRD-RSK-04 | Crescimento da outbox prejudica a leitura e aumenta a latência. | Média | Médio | Acompanhar volume e idade das pendências; usar índices e lotes pequenos. O arquivamento ficou para outra fase. |

## Critérios de aceitação

Os cenários abaixo são propostas de validação dos requisitos; questões ainda abertas não são consideradas decididas.

1. **PRD-AC-01.** Um usuário autenticado cadastra, lista, edita e remove destinos de cliente e recebe a chave na criação; cada destino pode selecionar status de interesse. (PRD-FR-01–03)
2. **PRD-AC-02.** Uma mudança para status assinado registra evento com o estado da transição; sem assinantes interessados, não cria evento. Se a gravação falhar, a mudança é revertida. (PRD-FR-03–04, PRD-NFR-05)
3. **PRD-AC-03.** Em fila vazia e com receptor saudável, a chegada ocorre em menos de 10 segundos. Uma indisponibilidade do receptor não impede a mudança confirmada do pedido. (PRD-MET-01, PRD-NFR-05)
4. **PRD-AC-04.** O receptor valida assinatura e identifica evento e destino; URLs HTTP e payloads acima de 64 KB são recusados. A chave anterior permanece válida durante as 24 horas após a rotação. (PRD-FR-06–08, PRD-NFR-02)
5. **PRD-AC-05.** Falhas produzem retentativas e, após o limite definido, a falha fica disponível na DLQ. Em uma tentativa sem resposta por 10 segundos, registrar falha. Somente ADMIN consegue solicitar replay, com autoria registrada. A sequência exata de esperas depende da resolução da divergência na reunião. (PRD-FR-09–11, PRD-NFR-03)
6. **PRD-AC-06.** Uma entrega duplicada preserva o identificador do evento nas retentativas automáticas e o consumidor de teste produz um único efeito ao deduplicar. (PRD-FR-08, PRD-NFR-04)
7. **PRD-AC-07.** Verificar entrega assíncrona com dados básicos do pedido e da transição, sem itens, e consulta dos detalhes atuais do pedido pela API. (PRD-FR-05)
8. **PRD-AC-08.** O histórico apresenta sucesso e falha, payload, resposta quando disponível e duração. (PRD-FR-09)
9. **PRD-AC-09.** Após aprovação da política de acesso por cliente, verificar acesso a destinos e histórico conforme papel e vínculo, impedindo operações indevidas de expor dados ou produzir efeitos. O cenário é condicionado à aprovação. (PRD-PUB-02)

10. **PRD-AC-10.** Verificar consulta de pendências a cada dois segundos e, após aprovação da política de ordenação durante backoff, validar o comportamento por pedido com um worker. A ordem durante retentativas continua em aberto. (PRD-NFR-01, PRD-NFR-04)

## Estratégia de testes e validação

**PRD-VAL-01.** Proposta: testar a API para configuração, autenticação e permissões e a integração para atomicidade e filtro por status.

**PRD-VAL-02.** Proposta: testar ponta a ponta com receptor HTTPS controlado a latência, o conteúdo, a assinatura, duplicatas, falhas, histórico e replay. Testar a rotação, o acesso entre clientes e as demais políticas condicionadas após a definição dos pontos em aberto. Os casos técnicos estão no [FDD](FDD.md).

**PRD-VAL-03.** Proposta: validar com integradores a documentação de uso. Submeter o código de segurança à revisão de Sofia antes do deploy, conforme combinado.
