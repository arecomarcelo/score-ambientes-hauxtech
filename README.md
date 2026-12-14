# Score de Ambientes — HauxTech

Página pública estática para acompanhar a implantação das aplicações dos ambientes HauxTech, Oficial e Volt.

Desde 04/12/2026 a página tem uma visão geral e uma vista por ambiente, trocadas pelo menu do topo (endereço com `#`):

- `#visao-geral` — um cartão por ambiente: % de implantação, padrão visual, versões mobile, auditadas, com API e a situação das apps.
- `#hauxtech`, `#oficial` e `#volt` (desde 14/12/2026) — destaques, notas e as aplicações do ambiente agrupadas por tipo (Web, Mobile, Desktop, Serviços e módulos, Portal e estrutura), com filtros por tipo, situação e nome.

O tipo e o nome de exibição de cada app vêm do payload (`tipo`, `nome_exibicao`, schema 2.0.0). Fidelidade ao legado não é mais publicada.

URL oficial:

https://score.hauxtech.com.br/

URL alternativa via GitHub Pages:

https://arecomarcelo.github.io/score-ambientes-hauxtech/

## Dados

- `score-data-hauxtech.json`, `score-data-oficial.json` e `score-data-volt.json` — dados públicos de cada ambiente, publicados separadamente.
- `score-data.json` — os três ambientes juntos, lido pela página; gerado por `scripts/agrega_score.py`, que também confere que nenhum dado interno vaza.
