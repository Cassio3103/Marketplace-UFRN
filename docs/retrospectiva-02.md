# Retrospectiva final — Sprint 2

**Projeto:** IMDConecta (individual) · **Entrega:** 30/11/2026

## 1. Ações da retrospectiva 01, com evidência

| # | Ação | Resultado | Evidência |
|---|---|---|---|
| 1 | Criar um cartão com estimativa para cada tarefa técnica antes de começá-la e ligar cada PR com `Closes #n` | **Parcial** | Os cartões T2, T3 e T4 existiram antes de começarem (o #12 foi criado em 24/11 e iniciado em 25/11). T5 a T10 só foram criados em 28/11, e a autenticação foi feita dentro da US2, sem cartão próprio. As issues #2, #4 e #5 foram fechadas pelos PRs #17, #21 e #23. O campo Estimate ficou vazio na US4 e na US5. |
| 2 | Check-in semanal com dia fixo, a partir de 26/10 | **Não cumprida** | O histórico do quadro não registra movimentos entre 16/10 e 24/11, e o DORA não mostra implantações nesse período. A US2 ficou em "Em progresso" de 16/10 a 25/11 sem trabalho. |
| 3 | Replanejar o backlog para a Sprint 2 até 26/10 | **Cumprida com atraso** | O replanejamento (cartões da Sprint 2 e corte do escopo) foi feito em 24/11, 29 dias depois do prazo. A US5 nunca recebeu estimativa. |

## 2. Evolução do processo, com dados

| Medida | Sprint 1 | Sprint 2 |
|---|---|---|
| Lead time, da criação da issue ao merge | ~37 dias (US1) | 79 a 82 dias (US2, US4, US5), porque ficaram no Sprint Backlog desde 07/09. Contado do planejamento da Sprint 2: ~48 h |
| Cycle time, do início do trabalho ao merge | ~3 dias | de 18 a 80 min do primeiro commit ao merge (PRs #21, #23 e #17) |
| Espera antes de iniciar | 34 dos 37 dias (92%) | 98% do lead time (46 h 54 min de 47 h 53 min). Eficiência de fluxo média de 2,8% |
| Implantações (merge na `main` com CI verde) | 6, sendo 5 commits diretos de documentação | 7 até 28/11, todas por PR |
| Gate de qualidade | CI sem proteção e sem lint | Lint, proteção da `main` (PR e check `build-e-testes` obrigatórios) e PR #18 de prova, bloqueado. Taxa de falha de mudança de 0/13 |
| Execução | Sem containers | `docker compose up` do zero, validado por um colega do IMD |
| WIP | Limite de 1 respeitado | Excedido em 25/11 por poucas horas (T2, US2 e T3 em progresso) e corrigido ao perceber. Limite de 2 no Sprint Backlog a partir de 28/11 |
| MVP | Cadastro | Cadastro, anúncio, busca com filtro e contato |

O cycle time e o processo de entrega melhoraram. O gargalo continuou o mesmo: a espera antes de começar, que ficou até maior em dias, porque as histórias de 07/09 ficaram paradas no quadro. A melhoria da T7 (limitar o Sprint Backlog) começou só em 28/11, e os detalhes e as limitações da medição estão em `docs/fluxo-de-valor.md`.

## 3. Uso de IA (detalhes em `docs/uso-de-ia.md`)

- **Ajudou:** o ciclo teste, casca e implementação deu estrutura ao TDD, os erros de lint, git, CI e ambiente foram diagnosticados rápido, e os rascunhos de documentos economizaram tempo.
- **Atrapalhou:** assumiu o domínio de e-mail `@estudante.ufrn.br` sem confirmar, usou datas do cronograma antigo, sugeriu uma biblioteca (`spring-dotenv`) que não funcionou com o Spring Boot 4.1.1 e sugeriu puxar uma tarefa que estourou o limite de WIP.
- **Meu papel:** as decisões de escopo e de processo, a depuração, os commits, os PRs e as correções foram minhas. 

## 4. Fatos, causas e ações para um próximo projeto

**Fatos**
- A espera antes de iniciar foi 98% do lead time dos itens da Sprint 2 e 92% da US1.
- O trabalho se concentrou nos últimos dias de cada sprint: nenhuma implantação entre 16/10 e 24/11.
- O CI bloqueou um merge de PR cuja implementação não tinha sido commitada (US4), e o PR #18 provou o bloqueio.
- Foram entregues a US1, a US2, a US4 e a US5. Ficaram de fora a regra "Monitoria exige disciplina", o perfil, editar e excluir, listar os meus anúncios e o front em Vue.
- Um colega do IMD rodou o MVP com Docker seguindo o README. O tempo não foi cronometrado, e ele relatou confusão com a instalação do PostgreSQL.

**Causas (5 Porquês)** — problema: o trabalho só começava no fim de cada sprint.
1. Porque as histórias ficavam no Sprint Backlog por semanas, sem data de início.
2. Porque o Sprint Backlog não tinha limite e funcionava como um segundo backlog: todas as histórias P1 foram comprometidas em 07/09.
3. Porque o planejamento definia o escopo, mas não metas por semana.
4. Porque o único ritual que criaria cobrança semanal, o check-in, dependia só de mim e não tinha horário fixo.
5. Porque, trabalhando sozinho, ninguém cobrava o ritmo, e as sessões de trabalho aconteciam quase sempre à noite, em blocos curtos.

**Ações para o próximo projeto**

| # | Ação | Responsável | Prazo | Como verificar |
|---|---|---|---|---|
| 1 | Marcar no calendário um check-in semanal, com dia e hora fixos, e registrar uma meta por semana no quadro | Cássio | Primeira semana do projeto | Ao menos um cartão movido por semana no histórico |
| 2 | Limitar o Sprint Backlog a 2 cartões desde o primeiro planejamento | Cássio | Primeiro planejamento | Espera média entre Sprint Backlog e "Em progresso" ≤ 24 h |
| 3 | Criar o cartão, com estimativa, antes de começar qualquer tarefa técnica e ligar o PR com `Closes #n` | Cássio | A partir da primeira tarefa | Todo PR integrado fecha uma issue com Estimate preenchido |

## 5. Limitações
- Não há revisão por outro integrante, por ser um projeto individual.
- O teste externo do README não foi cronometrado.
- A janela de medição da melhoria da T7 foi de cerca de 2 dias.
  - A hipótese de valor da proposta não foi validada com usuários: o formulário previsto na Sprint 0 não foi aplicado.