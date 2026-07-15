# Grade de Programação — Futebol Internacional (Agosto/2026)

View de grade de programação dos jogos de futebol internacional, com horários
convertidos para **Brasília (UTC−3)** e **pré-jogo de 40 minutos** antes de cada partida.

## Conteúdo

- **`index.html`** — visão **calendário** (grade com slots de horário). Arquivo servido na raiz.
- **`grade-calendario-agosto-2026.html`** — mesma visão calendário (arquivo de trabalho).
- **`grade-programacao-agosto-2026.html`** — visão em **tabela** (lista cronológica).

## Recursos da visão calendário

- Modos de visualização: **Semana**, **3 dias** (Sex/Sáb/Dom) e **Dia**.
- Cada bloco mostra o **início do pré-jogo** (faixa listrada) e a hora da **bola rolando** (▶).
- Filtro por campeonato: La Liga, Premier League, Serie A, Bundesliga e Ligue 1.

## Campeonatos e fusos aplicados

| Campeonato | Fuso de origem (agosto) | Conversão p/ Brasília |
|---|---|---|
| La Liga, Serie A, Bundesliga, Ligue 1 | CEST (UTC+2) | −5h |
| Premier League | BST (UTC+1) | −4h |

## Observações

- **Premier League — Rodada 2 (29/08):** horários de TV ainda provisórios.
- **Ligue 1 — Jornada 2 (29–30/08):** horários não oficializados até o momento.

## Deploy

Projeto estático (HTML/CSS/JS puro), sem build. Basta hospedar em qualquer
serviço de arquivos estáticos (ex.: Vercel, GitHub Pages).
