# Métricas DORA — Sprint 2

**Repositório:** `Cassio3103/Marketplace-UFRN` · **Fonte:** GitHub CLI (`gh`) · **Período:** 14/10/2026 (primeiro workflow de CI) a 28/11/2026

Os dados brutos do GitHub vêm em UTC. As datas e horas deste documento estão no horário local (UTC-3).

## Definição de implantação

Como o projeto não está hospedado, **uma implantação é cada push na `main` cujo workflow `CI` termina com sucesso** (na prática, o merge de um pull request). Antes da proteção da `main` (T3, 26/11), a `main` também recebeu pushes diretos de documentação, que contam do mesmo jeito.

## 1. Frequência de implantação

```bash
gh run list --branch main --event push --limit 100 --json conclusion,createdAt \
  --jq '[.[] | select(.conclusion=="success") | (.createdAt | fromdateiso8601 - 10800 | strftime("%Y-%m-%d"))] | group_by(.) | map({dia: .[0], implantacoes: length})'
```

**Resultado:** 13 implantações, todas com CI verde.

| Semana | Implantações |
|---|---|
| 12/10 a 18/10 | 6 (dias 14, 15 e 16/10) |
| 19/10 a 22/11 (5 semanas) | 0 |
| 23/11 a 29/11 | 7 (dias 25, 26 e 28/11) |

**Interpretação:** a média, de cerca de 1,9 por semana, esconde o padrão. As implantações vieram em dois blocos, nos últimos dias antes de cada entrega, com quase 40 dias sem nenhuma entre eles. A primeira implantação saiu 30 dias depois do início da Sprint 1 e 24 dias depois do início da Sprint 2. O processo não entrega de forma contínua, e isso confirma o gargalo da retrospectiva 01: o trabalho começa tarde.

**Limitação:** sem ambiente de produção, o merge é o proxy da implantação. Na Sprint 1, 5 das 6 implantações foram commits diretos de documentação, sem PR.

## 2. Taxa de falha de mudança

**Definição:** implantações cujo CI na `main` terminou vermelho ou exigiram reversão, dividido pelo total de implantações.

```bash
gh run list --branch main --event push --limit 100 --json conclusion \
  --jq 'group_by(.conclusion) | map({resultado: .[0].conclusion, total: length})'
git log --oneline --grep='^Revert'
```

**Resultado:** 0 falhas em 13 implantações (0%). O `git log` não lista nenhuma reversão.

**Interpretação:** desde a proteção da `main` (26/11), um commit com CI vermelho não consegue entrar nela. Antes disso, os 5 pushes diretos também passaram. As falhas observadas ficaram só em branches (item 3).

**Limitação:** CI verde mede só o que os testes e o lint cobrem, e não prova ausência de defeitos. O único teste que usa banco real é o `contextLoads`.

## 3. Tempo de recuperação

**Definição:** do primeiro run vermelho de uma branch até o próximo verde na mesma branch.

```bash
gh run list --limit 60 --json databaseId,headBranch,conclusion,createdAt,event,displayTitle
```

| Branch | Primeiro vermelho | Próximo verde | Tempo |
|---|---|---|---|
| `feat/us4-buscar-anuncios` | 26/11 22:50 | 26/11 22:59 | 8 min 58 s |
| `feat/us5-contatar-anunciante` | 28/11 00:19 | 28/11 00:25 | 5 min 48 s |

Média: 7 min 23 s. Fica fora a branch `test/prova-bloqueio-ci`, que foi vermelha de propósito e nunca foi mergeada.

**Interpretação:** os dois eventos foram o commit de teste falhando do ciclo TDD, e a recuperação foi o commit da implementação. Nenhum chegou à `main`, então não houve incidente a restaurar nela, e o tempo de recuperação da `main` não se aplica.

**Limitação:** só 2 eventos, e ambos previsíveis.

## 4. Tempo de espera da mudança

**Definição:** do primeiro commit do PR até o merge.

```bash
gh pr list --state merged --limit 20 --json number,mergedAt,commits \
  --jq '.[] | {pr: .number, minutos: (((.mergedAt|fromdateiso8601) - ((.commits|map(.committedDate)|min)|fromdateiso8601)) / 60 | floor)}'
gh pr list --state merged --limit 20 --json number,createdAt,mergedAt \
  --jq '.[] | {pr: .number, segundos: ((.mergedAt|fromdateiso8601) - (.createdAt|fromdateiso8601))}'
```

| PR | Entrega | Primeiro commit → merge | PR aberto → merge |
|---|---|---|---|
| #10 | US1 | 2.930 min (2 dias e 1 h)| 4 min |
| #15 | CI com lint | 3 min | 14 s |
| #17 | US2 | 80 min | 19 s |
| #19 | Proteção da `main` (docs) | 2 min | 59 s |
| #20 | Docker | 5 min | 1 min 18 s |
| #21 | US4 | 18 min | 9 min 13 s |
| #23 | US5 | 27 min | 2 min 54 s |
| #30 | T8 (docs e licença) | 2 min | 1 min 24 s |



**Primeiro commit → merge:** mediana de 11,5 min e média de 6 h 23 min nos 8 PRs. Sem o PR #10, a mediana é de 5 min e a média, de cerca de 20 min.
**PR aberto → merge:** mediana de 1 min 21 s e média de 2 min 33 s.

**Interpretação:** na Sprint 1 a única mudança integrada por PR, a US1, ficou 2 dias e 1 h entre o primeiro commit e o merge. Na Sprint 2 os PRs levaram de 2 a 80 min, com mediana de 5 min. A média de 6 h é puxada pelo #10, e por isso a mediana representa melhor o processo atual. O trecho "PR aberto → merge" é curto porque o CI já roda no push da branch, e o check do mesmo commit vale para o PR. O tempo grande não está no PR, e sim antes do primeiro commit, e o mapa de fluxo de valor (`docs/fluxo-de-valor.md`) mede essa parte.

**Limitações:** o primeiro commit marca o início do código, não o do pedido, e o commit costuma acontecer ao fim da sessão de trabalho, então estes tempos são um mínimo. Entre os 7 PRs da Sprint 2, 3 são de documentação ou configuração (#15, #19, #30), que são pequenos por natureza. 
**Limitação:** o primeiro commit marca o início do desenvolvimento, e não o do pedido. A espera do cartão no quadro entra só no mapa.