# world-charts

Add World prediction-market charts to your app. Ask your agent for a chart in plain language and it picks the right history series, sizes the time window, lines the series up, and hands you something you can run.

Four charts you can make, each with the prompt that made it. Copy a prompt, swap in a different asset, and go.

> Needs a World API key ([request one](https://docs.world.xyz/api-access/api-keys)) and a backend to hold it, because a browser cannot call the World API directly. The pages below embed their data and never contain a key.

Each chart below was produced by a fresh agent that was given only the `world-market-scanner` and `world-charts` skills and the prompt shown. The screenshots are what the agent's page rendered. Open any `chart.html` to see it live.

---

## 1. A market's probability, start to finish

![Probability line for a completed Bitcoin 15-minute market](examples/01-probability-line/chart.png)

```text
Chart the most recent completed Bitcoin 15-minute up-or-down market from open to close as a probability line, and note whether it resolved yes or no. Give me a single self-contained HTML page.
```

The simplest chart, and the one most apps start with. The scanner finds the latest finished market in a recurring series, and the probability line shows how the market's chance of YES moved until it resolved.

Uses: the probability line (`percentage-history`), latest completed market of a series.
Open: [`chart.html`](examples/01-probability-line/chart.html)

---

## 2. Candles with the probability line on top

![Candlesticks with a probability line over a completed Bitcoin 15-minute market](examples/02-candles-and-line/chart.png)

```text
Show the most recent completed Bitcoin 15-minute up-or-down market as 1-minute candlesticks, with the YES probability line layered on top. Give me a single self-contained HTML page.
```

A trading-style view. The candles are the traded range in each minute, with highs and lows. The line is a fair-value estimate built from both sides of the book. Where the two part ways, one side of the book is thin.

Uses: candlesticks, probability line, aligning the two on one clock.
Open: [`chart.html`](examples/02-candles-and-line/chart.html)

---

## 3. How the spread changed

![YES bid and ask over a completed Bitcoin 15-minute market, with the spread widening near the close](examples/03-bid-ask-spread/chart.png)

```text
Show me how the bid-ask spread on the most recent completed Bitcoin 15-minute up-or-down market changed over its life, with the YES bid and ask on one chart. Give me a single self-contained HTML page.
```

The question to answer before trading a market: is it liquid? The gap between the bid and the ask is the cost of getting in and out. Watch it widen as the market nears its close and liquidity thins.

Uses: raw quotes (`price-history`), spread, null and crossed quotes.
Open: [`chart.html`](examples/03-bid-ask-spread/chart.html)

---

## 4. A market list with a trend line on every row

![Market list of live 15-minute up-or-down crypto markets with a sparkline on each row](examples/04-market-list/chart.png)

```text
Build me a market list page for the live 15-minute up-or-down crypto markets. One row per market with its name, its current YES probability, and a small trend line of its probability since it opened. Give me a single self-contained HTML page.
```

The screen nearly every app has: a list of markets, each with a small chart. One probability request per market, run in parallel, with the current number read from the orderbook.

This one is live. The image is a snapshot of the five 15-minute markets at 2026-12-07 15:36 UTC. These markets rotate every 15 minutes, so run the prompt to see the current ones.

Uses: finding markets by tag, one history request per market, the orderbook for the current price.
Open: [`chart.html`](examples/04-market-list/chart.html)

---

## Make it your own

- **Another asset.** Swap "Bitcoin" for Ethereum, Solana, XRP, or Hyperliquid.
- **Another length.** The same markets also run at 5 and 60 minutes.
- **Your own stack.** Add "in React" or "as a Python script that writes a PNG" to any prompt. The skill states the API contract in plain terms, so it is not tied to one language or charting library.

## What the skill covers

- The three history series and when to use each: probability line, candlesticks, raw quotes.
- Sizing a window under the 5000-bucket limit, and splitting a longer one.
- Aligning candles and the probability line, which use different timestamp conventions.
- Comparing the outcomes of one event, and many markets on one screen.
- The current price at a chart's right edge, and what a finished market returns.

See [`SKILL.md`](SKILL.md) for the full reference.
