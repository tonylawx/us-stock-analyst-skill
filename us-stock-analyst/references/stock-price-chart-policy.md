# Stock & ETF Share-Price Chart Policy

## Mandatory chart choice

When a research note materially discusses the **USD share price** of a named stock or ETF—its current or closing price, stop, support, resistance, target, entry, exit, or buy/sell range—show a dated **candlestick/K-line** chart for that exact ticker. If several stocks have price setups, include one K-line per instrument. Do not silently substitute a bar chart of hypothetical price levels.

Use **bars** (`kind: "bars"`) for index/sector single-day return divergences, geographic revenue exposure comparisons, peer forward-multiple comparisons (e.g., forward P/E across sector leaders), mechanical flow depletion, revenue-promise vs run-rate gaps, or other non-share-price quantities. Plain index point ranges (SPX, NDX) need not be plotted as a single-stock K-line; an ETF with a dollar share-price setup (SPY, QQQ) does. Always include units, reporting period/cutoff, and source attribution in `subtitle`/`caption`.

**Newly listed IPO exception:** When a recently listed stock has too little daily trading history to establish reliable technical support/resistance zones, state that limitation explicitly in prose (or plot its post-IPO daily candles strictly around dated supply events such as lock-up expirations) rather than inventing fine-grained swing levels.

## Data integrity

- K-lines represent actual OHLC observations, not invented candles or interpolated price paths.
- Prefer reliable and clearly dated exchange/market data, and preserve the correct trading session, interval and information cutoff.
- Mark support/resistance or scenario prices as **overlays**, not observed historical OHLC.
- Never use candles from *after* the article's information cutoff for a historical market note.
- If OHLC is inaccessible or lacks trustworthy timestamps, stop the chart step, explain the source failure and seek verified candles. Do not downgrade to bars simply to make publication pass.
- The corresponding English written article keeps the same underlying candles, levels and ticker; English listening versions may omit graphics.

## Generic fenced chart example

When the downstream renderer supports chart-JSON fences, use this generic shape. This illustrates *structure only*; replace the ticker and levels with documented figures, and let a trusted data adapter provide OHLC.

    ``chart
    {"id":"example-daily-price","kind":"kline","title":"Example price levels","ticker":"EXAMPLE","interval":"1d","range":"3mo","levels":[{"label":"Support","price":100}]}
    ``

A chart-data adapter may expect the keys date/o/h/l/c for independently verified candles. Do not add synthetic candles to satisfy rendering.
