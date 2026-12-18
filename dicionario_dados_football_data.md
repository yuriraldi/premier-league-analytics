# Dicionário de Dados — Premier League (`E0.csv`)

**Fonte oficial:** [Football-Data.co.uk — Notes](https://www.football-data.co.uk/notes.txt)  
**Aplicação:** Temporada 2025/26 da Premier League (`E0`).

Este documento traduz e organiza as siglas presentes no arquivo bruto `Data/bruto/E0.csv`, facilitando a etapa de *Data Wrangling*, seleção de colunas e documentação dos KPIs do projeto.

---

## 1. Informações Gerais da Partida

| Sigla | Significado (Inglês) | Tradução / Descrição |
| :--- | :--- | :--- |
| **`Div`** | League Division | Divisão da liga (`E0` = Premier League) |
| **`Date`** | Match Date | Data da partida (`dd/mm/aa` ou `dd/mm/aaaa`) |
| **`Time`** | Time of match kick off | Horário de início da partida |
| **`HomeTeam`** | Home Team | Equipe mandante |
| **`AwayTeam`** | Away Team | Equipe visitante |
| **`Referee`** | Match Referee | Árbitro da partida |

---

## 2. Resultados e Gols

| Sigla | Significado (Inglês) | Tradução / Descrição |
| :--- | :--- | :--- |
| **`FTHG`** / **`HG`** | Full Time Home Team Goals | Gols da equipe mandante no tempo normal |
| **`FTAG`** / **`AG`** | Full Time Away Team Goals | Gols da equipe visitante no tempo normal |
| **`FTR`** / **`Res`** | Full Time Result | Resultado final (`H` = Mandante, `D` = Empate, `A` = Visitante) |
| **`HTHG`** | Half Time Home Team Goals | Gols da equipe mandante no 1º tempo (intervalo) |
| **`HTAG`** | Half Time Away Team Goals | Gols da equipe visitante no 1º tempo (intervalo) |
| **`HTR`** | Half Time Result | Resultado no intervalo (`H` = Mandante, `D` = Empate, `A` = Visitante) |

---

## 3. Estatísticas de Jogo (Ataque, Defesa e Disciplina)

Estas são as principais colunas utilizadas para calcular os KPIs ofensivos, defensivos, disciplinares e de eficiência do projeto.

| Sigla | Significado (Inglês) | Tradução / Descrição |
| :--- | :--- | :--- |
| **`HS`** | Home Team Shots | Finalizações totais do mandante |
| **`AS`** | Away Team Shots | Finalizações totais do visitante |
| **`HST`** | Home Team Shots on Target | Finalizações no alvo do mandante |
| **`AST`** | Away Team Shots on Target | Finalizações no alvo do visitante |
| **`HHW`** | Home Team Hit Woodwork | Bolas na trave do mandante *(quando disponível)* |
| **`AHW`** | Away Team Hit Woodwork | Bolas na trave do visitante *(quando disponível)* |
| **`HC`** | Home Team Corners | Escanteios a favor do mandante |
| **`AC`** | Away Team Corners | Escanteios a favor do visitante |
| **`HF`** | Home Team Fouls Committed | Faltas cometidas pelo mandante |
| **`AF`** | Away Team Fouls Committed | Faltas cometidas pelo visitante |
| **`HFKC`** | Home Team Free Kicks Conceded | Faltas/tiros livres cedidos pelo mandante *(quando disponível)* |
| **`AFKC`** | Away Team Free Kicks Conceded | Faltas/tiros livres cedidos pelo visitante *(quando disponível)* |
| **`HO`** | Home Team Offsides | Impedimentos do mandante *(quando disponível)* |
| **`AO`** | Away Team Offsides | Impedimentos do visitante *(quando disponível)* |
| **`HY`** | Home Team Yellow Cards | Cartões amarelos recebidos pelo mandante |
| **`AY`** | Away Team Yellow Cards | Cartões amarelos recebidos pelo visitante |
| **`HR`** | Home Team Red Cards | Cartões vermelhos recebidos pelo mandante |
| **`AR`** | Away Team Red Cards | Cartões vermelhos recebidos pelo visitante |

---

## 4. Cotações de Casas de Apostas (*Odds*)

> **Nota de Escopo:** Para análises estritamente esportivas (ataque, defesa, disciplina e eficiência), as colunas de *odds* abaixo costumam ser descartadas na etapa de limpeza (`drop`), a menos que o objetivo inclua análise de probabilidade implícita ou desempenho contra o mercado.

### Prefixos de Casas de Apostas (Exemplo: Resultado Final 1x2)
Os sufixos **`H`**, **`D`** e **`A`** indicam vitória do mandante (*Home*), empate (*Draw*) e vitória do visitante (*Away*).

| Prefixo | Casa de Apostas / Fonte |
| :--- | :--- |
| **`B365`** | Bet365 |
| **`BW`** | Bet&Win (Bwin) |
| **`BF`** | Betfair |
| **`IW`** | Interwetten |
| **`PS`** / **`P`** | Pinnacle |
| **`WH`** | William Hill |
| **`VC`** | VC Bet (BetVictor) |
| **`1XB`** | 1xBet |
| **`BFE`** | Betfair Exchange |
| **`Max`** | Cotação máxima de mercado |
| **`Avg`** | Cotação média de mercado |

### Outros Mercados Comuns
* **Total de Gols (Acima / Abaixo de 2.5 gols):** `>2.5` (ex: `B365>2.5`, `P>2.5`, `Max>2.5`, `Avg>2.5`) e `<2.5` (ex: `B365<2.5`, `P<2.5`, `Max<2.5`, `Avg<2.5`).
* **Handicap Asiático:** `AHh` (tamanho do handicap), `AHH` (vitória do mandante com handicap) e `AHA` (vitória do visitante com handicap), acompanhados do prefixo da casa (ex: `B365AHH`, `PAHH`).
* **Odds de Fechamento (*Closing Odds*):** Colunas com a letra **`C`** logo após o prefixo da casa (ex: `B365CH`, `B365CD`, `B365CA`, `PSCH`, `MaxCH`, `AvgCH`) representam a cotação no momento imediatamente anterior ao início da partida.