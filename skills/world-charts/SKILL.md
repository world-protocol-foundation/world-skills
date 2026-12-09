---
name: world-charts
description: Chart a World prediction market's price over time. Use for "add a chart to my app", "show how this market moved", "price history", "probability over time", "candlesticks", "compare the outcomes of an event", "show the spread over time", "NO-side chart". Covers choosing the right history series, sizing the time window, aligning series, and drawing the current price at the right edge. Read-only. (Finding a market: world-market-scanner; live updates and scores: world-live-data; buying or selling: world-trading.)
compatibility: Requires network access, a World API key (x-api-key header), and a backend that can hold the key and relay requests, in any language. The frontend can use any charting library. The TypeScript reference snippets use fetch, with lightweight-charts as one rendering example.
metadata:
  version: 0.1.0
  author: World
---

# world-charts

## Overview

A World market is a YES/NO question, and its price is a probability in `[0, 1]`: `0.62` means a 62% implied chance. The Metadata API returns that price over time in three shapes. Charting is choosing one, fitting a time window to it, and drawing it.

```
pick a market → pick a series → size the window → fetch → align and reshape → draw → keep the right edge current
```

| Series | Endpoint | What it is |
|---|---|---|
| Probability line | `/market/{ticker}/percentage-history` | One YES probability per bucket, rebuilt from both the YES and NO books. Stays continuous when one side has no quotes. Start here for a plain line chart. |
| Candlesticks | `/market/{ticker}/candlesticks` | OHLC of the YES-side mid, `(best bid + best ask) / 2`, per bucket. The traded range, with the wicks. No volume. |
| Raw quotes | `/market/{ticker}/price-history` | The latest bid, ask, `bidQty`, and `askQty` in each bucket, for YES and NO separately. The spread and depth behind the mid. |

NO is always the mirror of YES: `1 - YES`. One fetch gives you both sides.

This skill reads data and never trades.

## Build Checklist

1. **Keep the API key on your backend.** A browser cannot call `api.world.xyz` with an `x-api-key` header: the preflight request is rejected with 403. Relay chart requests through a backend that adds the key, and have the page call the relay with no key.
2. **Timestamps are Unix seconds, not milliseconds.** `Date.now()` is milliseconds. Passing milliseconds returns 400 `end_ts out of range`. When you print or label a time, convert it with a date library, never by hand. A market's own window is its `openTime` to `closeTime`, so chart a market from `openTime` to `min(closeTime, now)`.
3. **A request can span at most 5000 buckets.** Candles, probability points, and price-history all share this limit, and it applies to the window divided by the interval. A longer window returns 400, so size the window and interval together (see [Size the Window](#size-the-window)).
4. **Use the allowed intervals.** Candlesticks take `periodInterval` in **minutes**: `1`, `5`, `15`, `60`, or `1440`. Probability and price-history take `resolution` in **seconds**: `1`, `5`, `15`, `60`, `300`, `900`, or `3600`. Any other value returns 400. To pair a candle series with a probability line, match the bucket length: 5-minute candles go with `resolution=300`.
5. **Candlestick timestamps mark the start of a bucket, and probability timestamps mark the end.** A candle's `ts` is the first second of its bucket. A probability point's `ts` is the last second (`ts % resolution == resolution - 1`), except the still-open last bucket, whose `ts` is `endTs`. Floor a probability `ts` to its bucket start before overlaying (see [Align Series](#align-series)).
6. **Candles skip empty buckets.** Do not assume one candle per interval. Draw by timestamp, not by array index.
7. **Prices are probabilities, `0` to `1`.** Multiply by 100 for a percent axis. `percentage` is the YES probability.
8. **Quotes in price-history can be `null`.** A `bid` or `ask` is `null` when that side had no quote in the bucket.
9. **A window with no data returns an empty list, not an error.** A market has no history before its first quotes, so a long window on a new market comes back short.
10. **Either outcome mint works on the by-mint endpoints.** `/market/by-mint/{mint}/candlesticks`, `/percentage-history`, and `/price-history` accept the YES or NO mint. Candles and the probability line are always the YES side.

## Services and Credentials

| Service | URL |
|---|---|
| Metadata API | `https://api.world.xyz` |

Every request to it carries `x-api-key`. Request a key at https://docs.world.xyz/api-access/api-keys. The TypeScript reference reads it from the `WORLD_API_KEY` environment variable on the backend as one example; supply it however your environment keeps secrets.

## Pick the Series

| The user wants | Use |
|---|---|
| A price line for one market | Probability line |
| Candlesticks, or the high and low in each period | Candlesticks |
| Candles plus a line that does not break when a book is thin | Both, layered. Where the candles pull away from the line, one side is thin or the spread is wide. |
| The spread, or depth, over time | Raw quotes |
| Several outcomes of one event on one chart ("who wins the league") | [Event probability lines](#compare-outcomes-of-an-event) |
| A small trend line on each row of a market list | [Many markets, one screen](#many-markets-one-screen) |
| The price right now, at the chart's right edge | [Orderbook](#current-price) |
| A NO-side chart | Any of the above, then `1 - YES` |

## What Any Implementation Must Do

1. Have a market ticker, or an event ticker for several outcomes. If the user has not chosen one, use world-market-scanner.
2. Choose the series and an interval that keeps `(endTs - startTs) / interval` at or under 5000. End the window at the current time.
3. Request it from your backend, which adds `x-api-key` and returns the JSON to the page.
4. Convert each point to `{ time, value }` (or `{ time, open, high, low, close }`), with probability timestamps floored to their bucket start when you overlay them on candles.
5. Draw it. Set the right edge from the [orderbook](#current-price) or by refetching the last bucket.

## TypeScript Reference

A reference implementation, not the only way. The backend side: one helper that calls the API with the key, and the series fetches.

```typescript
const API = 'https://api.world.xyz/api/v1';
const headers = { 'x-api-key': process.env.WORLD_API_KEY! };

async function get(path: string, params: Record<string, string> = {}) {
  const res = await fetch(`${API}${path}?${new URLSearchParams(params)}`, { headers });
  if (!res.ok) throw new Error(`${res.status} ${await res.text()}`);
  return res.json();
}

const ALLOWED_RESOLUTIONS = [1, 5, 15, 60, 300, 900, 3600]; // seconds, for probability and price-history
const now = () => Math.floor(Date.now() / 1000);

// Probability line: { time, value } with value in [0, 1].
async function probabilityLine(ticker: string, startTs: number, endTs: number, resolution: number) {
  const { points } = await get(`/market/${ticker}/percentage-history`, {
    startTs: String(startTs), endTs: String(endTs), resolution: String(resolution),
  });
  return points.map((p: any) => ({ time: p.ts, value: p.percentage }));
}

// Candlesticks: periodInterval is in minutes (1, 5, 15, 60, 1440).
async function candles(ticker: string, startTs: number, endTs: number, periodInterval: number) {
  const { candlesticks } = await get(`/market/${ticker}/candlesticks`, {
    startTs: String(startTs), endTs: String(endTs), periodInterval: String(periodInterval),
  });
  return candlesticks.map((c: any) => ({ time: c.ts, open: c.open, high: c.high, low: c.low, close: c.close }));
}
```

## Size the Window

Pick the smallest allowed interval that keeps the bucket count under a number your chart can draw. The hard limit is 5000, and a few hundred points is plenty for a screen.

Windows are inclusive at both ends, so expect one more bucket than the table shows (a 1-day window at `300` returns 289 points).

| Window | Probability `resolution` | Buckets |
|---|---|---|
| 1 hour | `60` | 60 |
| 1 day | `300` | 288 |
| 7 days | `3600` | 168 |
| 30 days | `3600` | 720 |
| 90 days | `3600` (2160 buckets, heavy for a screen), or daily candles with `periodInterval=1440` (90) | 2160 or 90 |

Probability resolutions stop at `3600`, so a window longer than about 200 days passes 5000 buckets even at the coarsest resolution. For anything longer, take daily candles (`periodInterval=1440`), or split the window into requests under 5000 buckets and join them. Splitting works for candles, probability lines, and price-history alike, which is how to get 1-minute candles over a week. Adjacent windows share a boundary bucket, so dedupe the joined result by `ts`.

```typescript
// Smallest allowed resolution that keeps the window at or under maxPoints.
function pickResolution(windowSeconds: number, maxPoints = 500) {
  const r = ALLOWED_RESOLUTIONS.find((s) => windowSeconds / s <= maxPoints);
  if (!r) throw new Error('Window too long for percentage-history; use daily candles or split the window');
  return r;
}

const end = now();
const start = end - 7 * 86400;
const line = await probabilityLine('WXEPLCHAMP-26-ARSE', start, end, pickResolution(end - start));
```

## Align Series

To layer candles and a probability line, give both the same bucket length and put them on the same clock. Candle times are bucket starts. Probability times are bucket ends, so floor them to a bucket start:

```typescript
const bucketStart = (ts: number, resolution: number) => ts - (ts % resolution);

const resolution = 300; // 5-minute buckets: periodInterval=5 for candles
const lineAligned = (await probabilityLine(ticker, start, end, resolution))
  .map((p: any) => ({ time: bucketStart(p.time, resolution), value: p.value }));
const candleData = await candles(ticker, start, end, resolution / 60);
```

The last probability point can sit at `endTs`. On a market that has finished, that is the market's close, and it floors to a bucket after the final candle. Keep it or drop it.

## Raw Quotes and Spread

`GET /market/{ticker}/price-history` (or `/market/by-mint/{mint}/price-history`) returns `{ yes: [...], no: [...], yesMint, noMint }`. Each entry is `{ ts, bid, ask, bidQty, askQty, slotId }`, the latest quote in its bucket. Spread is `ask - bid`.

```typescript
async function yesSpread(ticker: string, startTs: number, endTs: number, resolution: number) {
  const { yes } = await get(`/market/${ticker}/price-history`, {
    startTs: String(startTs), endTs: String(endTs), resolution: String(resolution),
  });
  return yes
    .filter((q: any) => q.bid != null && q.ask != null)
    .map((q: any) => ({ time: q.ts, bid: q.bid, ask: q.ask, spread: q.ask - q.bid }));
}
```

- Skip entries where `bid` or `ask` is `null`, or draw them as gaps.
- A quote can briefly cross, with the ask below the bid. It is a snapshot, not an error. A negative spread can be clamped to zero or left out.
- A spread that widens toward a market's close is normal: liquidity thins as it settles, and the bid can fall to zero.

## Compare Outcomes of an Event

For one event with several markets, use the event endpoints instead of one request per market.

| Endpoint | Returns |
|---|---|
| `/event/{ticker}/percentage-history` | One probability line per market, as `markets: [{ ticker, yesMint, noMint, points }]`. Ranked by current YES probability, highest first. `maxMarkets` defaults to **3** and is capped at 25. |
| `/event/{ticker}/candlesticks` | `markets: [{ ticker, candlesticks }]` |
| `/event/{ticker}/price-history` | `markets: [{ ticker, yesMint, noMint, yes, no }]` |

The default of 3 lines means a 20-team league chart shows only the top three unless you pass `maxMarkets`. Events with more markets than the cap must be fetched per market.

```typescript
const { markets } = await get('/event/WXEPLCHAMP-26/percentage-history', {
  startTs: String(start), endTs: String(end), resolution: '3600', maxMarkets: '5',
});
for (const m of markets) console.log(m.ticker, m.points.at(-1).percentage);
```

## Many Markets, One Screen

An event with one market has nothing for the event endpoints to compare. For a list of separate markets, such as a market list where each row carries a small trend line, request each market's probability line on its own, with the same `startTs`, `endTs`, and `resolution`, and run the requests in parallel. A sparkline needs few points, but a market that just opened has even fewer, so match the resolution to the market's length: `15` (seconds) for a 15-minute market gives up to 60 points, and `60` gives 15.

```typescript
// One sparkline per market. `markets` come from world-market-scanner.
async function sparklines(markets: { ticker: string; openTime: number; closeTime: number }[]) {
  const end = now();
  return Promise.all(markets.map(async (m) => ({
    ticker: m.ticker,
    points: await probabilityLine(m.ticker, m.openTime, Math.min(m.closeTime, end), 15), // 15 s buckets for a 15-minute market
  })));
}
```

A market with no quotes yet returns an empty list. Draw an empty row, not an error.

The number to print beside a sparkline is the YES mid from the [orderbook](#current-price), not the listing's `yesBid` and `yesAsk`, which lag. History can trail the orderbook by about a minute, so the printed number and the end of the line can disagree on a fast market. When the spread is wide, as it can be on a short market, show the bid and ask as well: the mid alone can sit well away from the last point on the line.

## Current Price

A history series ends at the last bucket. For the live number at the chart's right edge, read the orderbook, which is a top-of-book snapshot:

```
GET /api/v1/market/{ticker}/orderbook
GET /api/v1/market/by-mint/{mint}/orderbook
```

The response has `yes` and `no`, each `{ bid, ask, bidQty, askQty, ts, slotId }` or `null` when that side has no quote, plus `yesMint`, `noMint`, and `status`. A market that has finished (`determined` or `finalized`) returns `null` for both sides, so a chart of a finished market has no live edge: end it on the last history point, which is the final price. For a single number, use the mid of the YES bid and ask when both exist. For a live chart, refetch the latest bucket on a timer, or stream prices with world-live-data. A streamed price is for display; to trade, get a quote from `/order` (see world-trading).

## Draw It

Any charting library takes the `{ time, value }` and `{ time, open, high, low, close }` arrays above. Times are Unix seconds, which is what lightweight-charts expects. One example, in the browser, reading from your relay and not from World directly:

```html
<script src="https://unpkg.com/lightweight-charts@5.0.0/dist/lightweight-charts.standalone.production.js"></script>
<div id="chart" style="width: 100%; height: 400px"></div>
<script type="module">
  // /api/chart is your backend route. It adds x-api-key and returns { line, candles }.
  const { line, candles } = await (await fetch('/api/chart?ticker=WXEPLCHAMP-26-ARSE')).json();

  const chart = LightweightCharts.createChart(document.getElementById('chart'), {
    timeScale: { timeVisible: true },
  });
  const candleSeries = chart.addSeries(LightweightCharts.CandlestickSeries, { title: 'YES (traded mid)' });
  candleSeries.setData(candles);
  const lineSeries = chart.addSeries(LightweightCharts.LineSeries, { title: 'YES probability' });
  lineSeries.setData(line);
  chart.timeScale().fitContent();
</script>
```

For a NO chart, map each value to `1 - value` (and each candle's open, high, low, and close, swapping high and low).

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Browser request fails or returns 403 on preflight | The page called `api.world.xyz` directly with `x-api-key`. Relay through your backend. |
| 400 `end_ts out of range` | Timestamps are in milliseconds. Use Unix seconds. |
| 400 `start_ts must be <= end_ts` | `startTs` is after `endTs`. |
| 400 `window would exceed 5000 candles` or `5000 points` | Too many buckets. Use a coarser interval or a shorter window. |
| 400 `period_interval must be 1, 5, 15, 60, or 1440` | Candlesticks take minutes from that list only. |
| 400 `resolution must be 1, 5, 15, 60, 300, 900, or 3600` | Probability and price-history take seconds from that list only. |
| 400 `missing field startTs` | `startTs` and `endTs` are required on every history endpoint. |
| 404 | No market with that ticker. |
| Empty `candlesticks` or `points` | No quotes in the window. The market is newer than the window, or the window predates its data. |
| Gaps in the candles | Empty buckets are skipped. Draw by timestamp. The probability line stays continuous. |
| Candles and the line sit a bucket apart | Probability timestamps mark the bucket end. Floor them to the bucket start. |
| Only 3 lines on an event chart | `maxMarkets` defaults to 3. Pass up to 25. |
| 401 | The `x-api-key` header is missing. |
| 403 from a server-side call | The API key is invalid. |

## Sibling Skills

| Need | Skill |
|---|---|
| Choose which market to chart | `world-market-scanner` |
| Live price updates and live scores | `world-live-data` |
| Buy, sell, or redeem | `world-trading` |
| What a wallet holds and its P&L | `world-portfolio` |

## References

- Recipe: [Chart a Market](https://docs.world.xyz/recipes/chart-market)
- API: [Candlesticks](https://docs.world.xyz/api/markets/market-candlesticks), [Percentage history](https://docs.world.xyz/api/markets/market-percentage-history), [Price history](https://docs.world.xyz/api/markets/market-price-history), [Orderbook](https://docs.world.xyz/api/markets/market-orderbook), [Event percentage history](https://docs.world.xyz/api/events/event-percentage-history), [Event candlesticks](https://docs.world.xyz/api/events/event-candlesticks), [Event price history](https://docs.world.xyz/api/events/event-price-history)
- Concepts: [Units and Precision](https://docs.world.xyz/concepts/units-and-precision), [Data Model](https://docs.world.xyz/concepts/data-model)
