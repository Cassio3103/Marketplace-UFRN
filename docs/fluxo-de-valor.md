# Mapa do fluxo de valor — Sprint 2

**Itens medidos:** US2 (criar anúncio), US4 (buscar anúncios) e US5 (contato), os três concluídos nesta sprint.
**Fontes:** histórico dos cartões no GitHub Projects, `gh pr list` e `gh run list` (comandos em `docs/metricas-02.md`) e meus comentários nos cartões.
**Horas:** todas são **horas corridas** (incluem noites e dias sem trabalho), no horário local (UTC-3). Valores com `~` são estimativas.

## 1. O fluxo real

```mermaid
flowchart LR
    A["Sprint Backlog<br/>ESPERA ~46 h 54 min (98%)"] --> B["Desenvolvimento com TDD<br/>PROCESSAMENTO ~52 min (1,8%)"]
    B --> C["Último push até o PR aberto<br/>ESPERA ~5 min"]
    C --> D["CI e merge<br/>~1 min 21 s"]
    D --> E["Implantação<br/>merge na main com CI verde"]
```

O quadro mostra Sprint Backlog, Em progresso, Em revisão e Pronto. Duas etapas só aparecem nos horários dos commits e dos PRs: a espera entre o último push e a abertura do PR, e a espera do CI até o merge. A proteção da `main` (T3) exige PR e CI verde, então nenhuma mudança chega à `main` sem passar pela última etapa.

## 2. Medições

**Ponto de compromisso: 24/11 ~23h40**, quando a Sprint 2 foi planejada e o primeiro cartão da sprint foi criado. O histórico do quadro não serve de ponto de partida, porque os três cartões estavam no Sprint Backlog desde 07/09, 79 a 82 dias antes de serem trabalhados.

**Horários (local)**

| Item | Início | Último push | PR aberto | Merge |
|---|---|---|---|---|
| US2 | 25/11 ~21h20 (est.) | 25/11 22:53 | 25/11 23:08 | 25/11 23:09 |
| US4 | 26/11 22:33 | 26/11 22:59 | 26/11 22:50 | 26/11 23:00 |
| US5 | 27/11 ~23h50 (est.) | 28/11 00:25 | 28/11 00:25 | 28/11 00:28 |

O início da US4 é o horário que anotei no cartão. O da US2 vem do Start date (25/11) e do horário da conversa de trabalho. O da US5 é consistente com o meu comentário de ~40 min de desenvolvimento.

**Tempos**

| Item | Espera antes de iniciar | Desenvolvimento | Último push/PR até o merge* | Lead time | Eficiência de fluxo |
|---|---|---|---|---|---|
| US2 | 21 h 40 min | 1 h 35 min | 15 min + 19 s | 23 h 29 min | 6,7% |
| US4 | 46 h 53 min | 26 min | 50 s | 47 h 20 min | 0,9% |
| US5 | 72 h 10 min | 35 min | 36 s + 2 min 54 s | 72 h 49 min | 0,8% |
| **Média** | **46 h 54 min** | **52 min** | **~6 min 30 s** | **47 h 53 min** | **2,8%** |

\* Na US2 e na US5, o primeiro valor é a espera entre o último push e a abertura do PR, e o segundo, do PR ao merge. Na US4 o PR já estava aberto desde o commit de teste.

- **Eficiência de fluxo** = desenvolvimento ÷ lead time. A média é a das três eficiências. Somando os tempos, ela seria de 1,8%.
- **Tempo de processamento** = do início ao último push. O comentário da US5 diz ~40 min porque inclui a abertura do PR e o merge.
- **Lead time** = do ponto de compromisso (24/11 ~23h40) ao merge. Contado da criação das issues (07/09), seria de 79, 80 e 82 dias, e a espera passaria de 99,9%.

## 3. Gargalo

**A espera antes de iniciar o trabalho**: média de 46 h 54 min, **98% do lead time**. Ela cresce a cada cartão (21 h, 47 h, 72 h), porque o limite de WIP 1 forma uma fila e o trabalho acontece em cerca de uma sessão por dia, enquanto o trabalho em si leva de 26 a 95 min. O CI e o merge (~1 min 21 s) não são gargalo.

O mesmo padrão aparece na Sprint 1: a US1 ficou 34 dos 37 dias do lead time esperando (92%), segundo a retrospectiva 01.

## 4. Melhoria e métrica-alvo

- **Mudança:** limitar o Sprint Backlog a 2 cartões, e só entra um cartão que será iniciado em até 1 dia.
- **Responsável e prazo:** Cássio, 30/11.
- **Métrica-alvo:** espera média entre entrar no Sprint Backlog e entrar em "Em progresso" ≤ 24 h corridas.
- **Antes:** 46 h 54 min (US2, US4 e US5).
- **Depois:** *não medido de forma conclusiva dentro do prazo.* O limite de 2 cartões no Sprint Backlog foi aplicado em 28/11, mas a janela até a entrega (cerca de 2 dias) e a amostra (T8, T5 e T6) não dão uma média confiável.

A mudança limita a fila comprometida e faz o quadro mostrar o compromisso real, mas **não aumenta a capacidade** de trabalho por dia. Por isso ela reduz a espera medida, e não necessariamente o tempo do pedido até o merge.

## 5. Limitações

- Amostra de 3 itens, todos de uma mesma sprint e de uma só pessoa.
- Duas horas de início são estimadas (US2 e US5), e o ponto de compromisso (24/11 ~23h40) também.
- As automações do GitHub Projects mudam as colunas quando um PR é aberto ou fechado, então o histórico do quadro por coluna é aproximado, e por isso os tempos usam commits e PRs.
  - A janela de medição da melhoria é de cerca de 2 dias, e não de uma semana.