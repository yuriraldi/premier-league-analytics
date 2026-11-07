# Premier League Analytics — Temporada 2025/26

Este projeto é o meu primeiro projeto de analise de dados, conciliando a fundamentação teórica de análise de dados com a aplicação prática no futebol de alto rendimento.

O fluxo de trabalho compreende a identificação e documentação do dataset, limpeza e transformação de dados (*Data Wrangling*), modelagem analítica via SQL, criação de dashboards interativos para monitoramento de KPIs e publicação de todo o ciclo  no GitHub.

## 1. Definição do Problema
Como os clubes da Premier League se diferenciam em desempenho nos campos ofensivo, defensivo, disciplinar e de eficiência técnica?

## 2. Escopo do Projeto
* **Competição:** Premier League
* **Temporada:** 2025/26
* **Objeto de Análise:** Equipes na temporada definida
* **Granularidade:** Partida a partida 

---

## 3. Objetivos dos KPIs do Projeto

| Dimensão | Indicadores (KPIs) |
| :--- | :--- |
| **Ataque** | Gols marcados, gols em casa, gols fora e média de gols por partida. |
| **Defesa** | Gols sofridos, gols sofridos em casa/fora e jogos sem sofrer gols (*clean sheets*). |
| **Disciplina** | Total de faltas cometidas, média de faltas por partida e cartões recebidos. |
| **Construção de Jogo** | Total de passes, média de passes por partida e precisão de passes (se disponível). |

### KPIs de Eficiência e Produtividade

* **Eficiência Ofensiva (Taxa de Conversão):**  
Eficiência Ofensiva: Gols Marcados / Finalizações Realizadas

Resistência Defensiva: Finalizações Sofridas / Gols Sofridos

Precisão de Passes: (Passes Certos / Passes Tentados) * 100

Aproveitamento Geral: (Pontos Conquistados / Pontos Disputados) * 100

> *Nota: A validação e o cálculo dos indicadores de passes e finalizações dependem da disponibilidade dessas variáveis no dataset bruto.*

---

## 4. Perguntas que o Projeto Visa Responder

### Desempenho Descritivo
* Qual equipe possui o melhor ataque da competição?
* Quais equipes apresentam melhor aproveitamento e saldo como mandantes vs. visitantes?
* Qual equipe possui a defesa mais consistente da liga?
* Quais equipes cometem o maior número de faltas e recebem mais cartões?

### Análise Diagnóstica e Correlação
* Quais equipes apresentam o maior volume e precisão de passes?
* Existe relação estatística entre volume de passes e taxa de conversão em gols?
* Equipes com maior índice de cartões/faltas sustentam defesas mais consistentes (*clean sheets*)?
* Quais equipes apresentam maior eficiência ofensiva (poucos chutes para marcar gol)?

---

## 5. Entregáveis do Projeto

* **Dataset Selecionado e Documentado:** Versão original, versão tratada e dicionário de dados detalhado.
* **Pipeline ETL / Data Wrangling:** Scripts em Python (Pandas) com rotinas de limpeza, padronização e validação.
* **Análise Exploratória de Dados (EDA):** Notebook documentado com distribuição estatística e correlações.
* **Consultas SQL:** Scripts analíticos estruturados com views e cálculo das métricas de negócio.
* **Dashboard Interativo:** Painel dinâmico em ferramenta de BI com visão executiva e tática por clube.
* **Repositório GitHub:** Código versionado, boas práticas de estruturação e documentação técnica.
* **Publicação no LinkedIn:** Post estruturado com storytelling, gráficos de destaque e conclusões da análise.