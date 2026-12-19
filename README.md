# Processo de produção da documentação

## Sobre o desafio

O trabalho transforma a transcrição de uma reunião sobre webhooks de pedidos e o código existente do OMS em um conjunto de documentos técnicos rastreáveis. A entrega reúne visão de produto, proposta arquitetural, especificação de implementação, decisões arquiteturais e um tracker que associa os pontos documentados às evidências de origem.

A IA foi usada como apoio para analisar as fontes, organizar as decisões e revisar os documentos. A revisão humana serviu para separar decisões explícitas de inferências, preservar questões em aberto e corrigir detalhes que precisavam permanecer alinhados à reunião e ao código.

## Ferramentas de IA utilizadas

- **Codex** — leitura e análise do repositório, elaboração e revisão dos documentos em Markdown.
- **Skill `adrs-management`** — apoio ao mapeamento dos pontos de integração no código, identificação das decisões arquiteturais e produção/validação das ADRs.

## Workflow adotado

Os documentos foram produzidos com apoio do Codex, seguindo a ordem sugerida no desafio: ADRs, RFC, FDD, PRD, Tracker e, por último, este README. A IA recebeu instruções para respeitar o formato de cada documento, os padrões identificados no projeto e as evidências disponíveis, sem transformar hipóteses em decisões confirmadas.

Depois de cada documento, uma conversa separada com a IA era usada para revisar os critérios de aceite e requisitos aplicáveis, conferir as referências do Tracker e apontar lacunas ou inconsistências. A revisão retornava uma análise estruturada, com itens atendidos, problemas encontrados e correções recomendadas. As correções eram aplicadas e os vínculos entre proposta, decisões, detalhes de implementação e rastreabilidade eram revisados ao longo do processo.

## Prompts customizados

Os exemplos abaixo são os prompts usados para orientar duas etapas do trabalho.

### Início do mapeamento e primeira ADR

```text
Use $adrs-management para iniciar a documentação do desafio
“Da Reunião ao Documento”.

Leia README.md para entender os critérios de aceite, TRANSCRICAO.md
para identificar as decisões e o código existente para verificar os
pontos de integração. Execute, nesta ordem, as fases de mapeamento,
identificação e geração da skill.

1. Mapeie os trechos do código relevantes para os webhooks, com foco
   em OrderService.changeStatus, na transação atual e no schema Prisma.
2. Identifique as seis decisões arquiteturais principais da reunião.
   Para cada uma, indique a evidência com timestamp e nome do falante.
   Sinalize ambiguidades, como a contagem de tentativas de retry.
3. Nesta rodada, gere apenas docs/adrs/ADR-001-outbox-no-mysql.md,
   em português e no formato MADR, com Status, Contexto, Decisão,
   Alternativas Consideradas e Consequências. Use as alternativas
   discutidas na reunião e explicite seus trade-offs. Referencie
   o caminho real de order.service.ts e descreva a integração como
   parte da feature proposta.
4. Atualize docs/TRACKER.md na mesma rodada. Use a tabela do enunciado
   com as colunas ID, Documento, Tipo, Conteúdo (resumo), Fonte e
   Localização. Registre os itens rastreáveis do ADR com IDs únicos.
   Para TRANSCRICAO, use [hh:mm] Nome. Para CODIGO, use o caminho real.

Preserve os arquivos da aplicação, a transcrição e o README.
Valide o ADR e as linhas do Tracker contra as fontes e, ao terminar,
apresente os arquivos atualizados.
```

### Revisão das ADRs e do Tracker

```text
Leia integralmente o arquivo REVISAO-TEMPORARIA-ADRS-TRACKER.md,
localizado na raiz do projeto.

Esse documento contém uma revisão anterior das ADRs e do Tracker,
com problemas, incoerências e oportunidades de melhoria.

Sua tarefa é analisar e implementar as correções apontadas.

Antes de realizar qualquer alteração:

1. Leia o README.md, especialmente os requisitos das seções
   4. ADRs e 5. Tracker de Rastreabilidade e seus respectivos
   critérios de aceite.

2. Leia a TRANSCRICAO.md.

3. Leia todas as ADRs existentes em docs/adrs/ e o
   docs/TRACKER.md.

4. Consulte o código-fonte existente sempre que necessário
   para validar as referências técnicas.

5. Utilize a skill adrs-management como apoio.

Durante as correções:

- Analise criticamente cada apontamento da revisão anterior.
- Implemente as correções prioritárias e as melhorias pertinentes.
- Preserve as decisões efetivamente tomadas na reunião.
- Não invente requisitos ou decisões arquiteturais.
- Diferencie decisões explícitas de inferências técnicas,
  alternativas plausíveis e questões derivadas da análise.
- Mantenha abertas as questões que não possuem evidência
  suficiente para uma decisão definitiva.
- Preserve a estrutura MADR utilizada nas ADRs.
- Atualize o Tracker sempre que uma ADR for modificada.
- Preserve os IDs existentes sempre que possível.
- Mantenha somente TRANSCRICAO e CODIGO como fontes do Tracker.
- Garanta que os timestamps, falantes e caminhos de arquivos
  sejam reais e sustentem o conteúdo registrado.

Restrinja as alterações aos seguintes arquivos:

- docs/adrs/ADR-*.md
- docs/adrs/README.md
- docs/TRACKER.md

Não altere o código-fonte, a transcrição, o README principal,
o PRD, o RFC ou o FDD.

Não exclua nem modifique o documento temporário de revisão,
pois ele será utilizado posteriormente em uma nova auditoria.

Após implementar as correções:

1. Execute uma nova validação dos requisitos e critérios de aceite.
2. Recalcule os indicadores quantitativos do Tracker.
3. Apresente uma tabela relacionando cada apontamento original,
   a correção realizada e seu status.
4. Informe quais sugestões não foram implementadas e justifique.
5. Liste os arquivos modificados e eventuais pendências.
6. Informe se as ADRs e o Tracker estão em conformidade com
   o desafio, considerando o estágio atual dos documentos.

Implemente efetivamente as correções nos arquivos.
Não se limite a apresentar recomendações.
```

## Iterações e ajustes

Cada documento passou por pelo menos duas iterações: uma de produção com IA e outra de revisão em uma conversa separada, seguida dos ajustes necessários. As ADRs foram escritas uma a uma; cada uma teve ao menos duas rodadas, incluindo a conferência das respectivas linhas do Tracker. Essa conferência identificou inconsistências de rastreabilidade que foram corrigidas.

O RFC e o PRD passaram por três iterações cada. No PRD, a revisão apontou critérios de aceite e requisitos que precisavam ser completados ou esclarecidos. No RFC, foram refinadas as alternativas, seus trade-offs e as questões que ainda não tinham decisão fechada.

Nas ADRs e no Tracker, foram corrigidas inconsistências entre as decisões registradas e suas fontes, preservando questões sem evidência suficiente como pontos em aberto. No FDD, as revisões refinaram contratos, integrações e cenários de falha para alinhar os detalhes de implementação às decisões documentadas.

## Como navegar a entrega

Ordem sugerida de leitura:

1. [`docs/PRD.md`](docs/PRD.md) — problema, público, escopo, requisitos e critérios de aceitação.
2. [`docs/RFC.md`](docs/RFC.md) — proposta arquitetural, alternativas e questões em aberto.
3. [`docs/adrs/README.md`](docs/adrs/README.md) e os arquivos `docs/adrs/ADR-*.md` — decisões arquiteturais e seus trade-offs.
4. [`docs/FDD.md`](docs/FDD.md) — fluxos, contratos e integração técnica com o OMS.
5. [`docs/TRACKER.md`](docs/TRACKER.md) — rastreabilidade dos itens à transcrição ou ao código.
6. [`TRANSCRICAO.md`](TRANSCRICAO.md) — fonte das decisões e requisitos discutidos na reunião.
