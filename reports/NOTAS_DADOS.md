# Notas dos dados utilizados

## Fonte e período
- **Fonte:** Yahoo Finance (`yfinance`, com `auto_adjust=True`).
- **Parâmetros de coleta:** `INICIO = "2010-01-01"`, `FIM = "2026-10-31"` em `src/data.py`.
- **Base resultante:**
  - `data/precos.parquet`: 4.173 pregões (`2010-01-04` a `2026-10-30`) × 11 ativos.
  - `data/retornos.parquet`: 4.172 log-retornos diários (`2010-01-05` a `2026-10-30`) × 11 ativos.

## Ativos e alterações de tickers
- `^BVSP`: Índice Ibovespa (referência de calendário de pregões).
- `EMBJ3.SA`: Embraer (ticker atual; antigo `EMBR3.SA`).
- `AXIA3.SA`: Axia Energia (ticker atual; antiga Eletrobras `ELET3.SA`, privatizada em 2022).
- `BBDC3.SA`: Bradesco ON (utilizado em `src/data.py` no lugar de `BBDC4.SA`).
- Demais ativos: `PETR4.SA`, `VALE3.SA`, `ITUB4.SA`, `BBAS3.SA`, `WEGE3.SA`, `LREN3.SA`, `GGBR4.SA`.

## Feriados, lacunas e dias sem negociação
- **Dias sem pregão no índice:** linhas em que `^BVSP` veio como `NaN` (feriados em que o Yahoo Finance espelha dados de outras bolsas) são removidas por `limpar_precos()`.
- **Lacunas entre datas:** a única lacuna superior a 5 dias corridos na base é de 6 dias em `2012-02-23` (recesso de Carnaval de 2012).
- **Retorno zero simultâneo:** em `2017-12-29` (último dia útil do ano sem pregão na B3), todos os 11 ativos aparecem com preço repetido de `2017-12-28`, resultando em log-retorno `0.0` em todas as colunas (além de `2010-09-29` com retorno `0.0` em `^BVSP`).

## Verificação de qualidade (buracos, desdobramentos e saltos)
- **Valores faltantes e inválidos:** `0` `NaN`s em preços e retornos e `0` preços `<= 0` em todos os 11 ativos desde janeiro de 2010.
- **Desdobramentos e proventos:** ajustados automaticamente via `auto_adjust=True`.
- **Saltos extremos conferidos:** os maiores retornos positivos e negativos observados correspondem a eventos reais de mercado ou corporativos (sem indício de erro de ajuste/split), entre eles:
  - `2017-05-18`: Joesley Day (`AXIA3.SA`, `BBAS3.SA`, `ITUB4.SA`).
  - `2019-01-28`: Brumadinho (`VALE3.SA`: `-0.2818`).
  - `2020-03`: choques da pandemia de Covid-19 (`^BVSP`, `PETR4.SA`, `EMBJ3.SA`, `GGBR4.SA`, `WEGE3.SA`, `BBDC3.SA`, `LREN3.SA`).
  - `2021-10-04`: evento corporativo/cisão XP em `ITUB4.SA` (`-0.1980`).
  - `2025-12-22`: evento corporativo/proventos em `AXIA3.SA` (`-0.2553`).
  - `2026-10-05` e `2026-10-26`: pregões pós-1º e pós-2º turno das eleições de 2026 (`^BVSP`, `BBAS3.SA`, `BBDC3.SA`, `ITUB4.SA`, `LREN3.SA`).
