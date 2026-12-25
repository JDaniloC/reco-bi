# Reco BI

> Painel em Power BI para analisar a inadimplência condominial de uma administradora hipotética e os seus impactos.

<p align="center">
  <img alt="Tela inicial do painel Reco" src="./home.png" width="100%">
</p>

## O que dá para ver

- **Condomínios:** quantidade administrada, média de apartamentos por condomínio e valores de aluguel.
- **Moradores:** taxa de inadimplência, média de dívida por CPF, dias de atraso e os fatores que mais influenciam a inadimplência.
- **Contabilidade:** devedores por condomínio e o valor recebido em dia comparado ao esperado, ano a ano.

<p align="center">
  <img alt="Visão de moradores, com os indicadores e os principais influenciadores da inadimplência" src="./debtors.png" width="100%">
</p>

<p align="center">
  <img alt="Visão de contabilidade, com devedores por condomínio e recebimentos por ano" src="./contability.png" width="100%">
</p>

## Como foi feito

- Power BI, com tratamento dos dados no Power Query (linguagem M) e medidas em DAX.
- Duas bases públicas do Kaggle, uma de inadimplência em empréstimos, usada para os condôminos, e outra de aluguéis em condomínios de Singapura, ligadas entre si e completadas com nomes, CPFs e faturas gerados aleatoriamente com apoio do Faker. Os dados de pessoas e faturas exibidos não são de uma administradora real.
- Preparação em Python com pandas.
- Carga dos dados por JSON ou por SQLite, via ODBC.

## Contexto

Feito em equipe, em 2023.

[Ver o código no GitHub](https://github.com/JDaniloC/reco-bi)
