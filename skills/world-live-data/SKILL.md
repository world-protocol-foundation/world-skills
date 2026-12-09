---
name: world-live-data
description: Stream live World market data into an app. Use for "live price ticker", "update prices in real time", "stream the orderbook", "websocket", "live scoreboard", "show the score next to the market", "game clock", "alert me when a price moves". Covers the prices WebSocket channel (bid/ask per market), the live-event channel (sports scores and game clock), and the REST snapshot for each. Read-only. (Finding markets: world-market-scanner; history charts: world-charts; buying or selling: world-trading.)
compatibility: Requires network access, a World API key (x-api-key header), and a backend that can open a WebSocket with a custom header and hold the key, in any language. The frontend can be anything. The TypeScript reference snippets use the ws package in Node.
metadata:
  version: 0.1.0
  author: World
---

# world-live-data

## Overview

Two WebSocket channels share one connection:

| Channel | Subscribe by | What it streams |
|---|---|---|
| `world_prices` | market ticker (or `all`) | Best YES and NO bid and ask, many times a second. |
| `live` | **event** ticker | Sports score, period, and game clock, on a poll interval of seconds, not instantly. |

Each has a REST snapshot for a first paint: the orderbook for prices, `GET /event/{eventTicker}/live` for scores.

```
find tickers → fetch a REST snapshot → open the socket from your backend → subscribe → coalesce updates → fan out to the UI → reconnect and resubscribe
```

This skill reads data and never trades. Stream for display, but quote before trading: when a user can sign a trade, fetch a quote from the order API and trade against that, not the stream (see world-trading).

## When to Use Live Data

**Sports is the main case.** A game event has a score and clock on one channel and a price for each outcome on another. Together they let you build what people want to watch: the score, the clock, and the market's chance of each team winning, moving as the game does.

| Build | Streams |
|---|---|
| **Game card or scoreboard**: teams, score, period, clock, and the win probability beside them | `live` for the event, `world_prices` for its markets |
| **A slate of today's games** with scores and prices on every row | `live` for each event, `world_prices` for each market |
| **"Why did the price move?"**: show the score change next to the price change | Both, on one timeline (draw history with world-charts, append stream points) |
| **Game alerts**: tell me when the score changes, or when a team's chance crosses a level | Both, in a backend |
| **A ticker** across many markets | `world_prices` |

How a game maps to data: each game is an **event** (for example `WXNHL-26DEC14BUFOTT`) with one **market** per outcome (a team, or a draw in football (soccer)). Scores are on the event, prices are on the markets. Get the markets with `GET /markets?eventTicker=`, subscribe `live` with the event ticker, and subscribe `world_prices` with each market ticker. A price-only app works the same way without the `live` half.

Many sports events have live data, such as American football (NFL), ice hockey (NHL), basketball (NBA), and the major European football (soccer) leagues. Coverage changes over time, so check an event with the REST `/live` call (404 means none) rather than assuming. Season-long futures, such as a league champion, never have live data.

Outside sports, the stream is the right tool for any display that should move while the user watches: a price ticker, a market list, or the edge of a chart, and for alerts and bots that react within a second.

**Do not stream when:**

- You need a number once. A REST orderbook call is simpler. A snapshot every few seconds is enough for most dashboards, and you skip the socket, the reconnect logic, and the browser relay.
- The user can sign a trade. The stream is for display. Quote first, then trade (world-trading).
- You want history. Use world-charts.
- You want to find markets. Use world-market-scanner. `all` is for backends that aggregate, not for browsing.

Rule of thumb: if nothing needs to change while the user is looking, fetch REST. If it does, stream.

## Build Checklist

1. **Open the socket from a backend, with the key in a header.** The server authenticates the handshake from the `x-api-key` header. A browser WebSocket cannot set headers, so a browser cannot connect directly. Connect from your backend, and have the page connect to your own socket (or server-sent events) with no key. Without a valid key the handshake fails with HTTP 403.
2. **Use `wss://api.world.xyz/api/v1/ws`.** The order API host (`quote-api.world.xyz`) does not serve the WebSocket.
3. **Send your subscribe after the socket opens, and again after every reconnect.** A new connection has no subscriptions. Reconnect with exponential backoff, and rebuild the subscription set from your own state.
4. **The server never sends errors or acknowledgements.** A bad ticker, malformed JSON, an unknown channel, and a finalized market all get silence, and the connection stays open. Check tickers with REST first, and do not treat a quiet socket as proof that a ticker is valid.
5. **Subscribe to the tickers you need, not `all`.** `all` on `world_prices` delivers every update on every market at once, which is a very high message rate that grows with the number of markets. Use it only in a backend process that aggregates, never fan it to clients.
6. **The stream repeats itself.** Prices arrive about once per Solana slot, several times a second, and most frames repeat the previous quote. Keep the latest quote per ticker, skip frames identical to the last one, and repaint on a timer (for example every 250 ms), not per message.
7. **Prices are probability strings and either side can be null.** `yes_bid`, `yes_ask`, `no_bid`, `no_ask` are 8-decimal strings in `0` to `1`, or `null` when that side has no quote. A market can have only an ask. Show a dash, never zero, and compute a midpoint only when both sides exist.
8. **The `live` channel takes event tickers, not market tickers, and has no `all`.** Take the event ticker from the market's `eventTicker`. Futures such as a league champion have no live data: the REST call returns 404 and the socket stays silent.
9. **Frame casing differs.** WebSocket frames are snake_case at the top (`event_ticker`, `game_id`) and camelCase inside `summary`. REST uses camelCase throughout and adds `source`.
10. **Scores can be absent.** Before a game starts, `home.score` and `away.score` are missing, as are `period` and `clock`. Treat every `summary` field except `status`, `home.name`, and `away.name` as optional.
11. **`status` text varies by sport and provider.** For example: `Not started`, `Scheduled`, `F/SO`, `F/OT`, `Finished`. Show it; do not branch on exact strings. To know a market is over, read the market's `status` over REST, not the score text.
12. **Use `summary`, not `data`.** `data` is the raw provider object and its shape changes by sport.

## Services and Credentials

| Service | URL |
|---|---|
| WebSocket | `wss://api.world.xyz/api/v1/ws` |
| Metadata API (REST snapshots) | `https://api.world.xyz` |

Every connection and request carries `x-api-key`. Request a key at https://docs.world.xyz/api-access/api-keys. The TypeScript reference reads it from `WORLD_API_KEY` on the backend as one example.

## What Any Implementation Must Do

1. Choose market tickers (prices) and/or event tickers (scores). If the user has not chosen, use world-market-scanner.
2. Fetch a REST snapshot so the page has numbers before the first frame.
3. From the backend, open the socket with the key header and subscribe per channel.
4. Keep the latest value per ticker, drop repeats, and push to the UI on a timer.
5. On close or error, back off and reconnect, then resubscribe.

## Subscribe and Unsubscribe

All frames are JSON text. Tickers in these examples show the format only. Short-dated markets expire, so get current tickers from the REST API.

```json
{ "type": "subscribe",   "channel": "world_prices", "tickers": ["WXBTC15M-26DEC072100-15"] }
{ "type": "subscribe",   "channel": "live",         "tickers": ["WXNHL-26DEC14BUFOTT"] }
{ "type": "unsubscribe", "channel": "world_prices", "tickers": ["WXBTC15M-26DEC072100-15"] }
{ "type": "unsubscribe", "channel": "world_prices", "all": true }
```

Rules from the docs:

- Each channel keeps its own subscription state.
- Subscribing to `all` clears specific tickers on that channel. Subscribing to specific tickers turns `all` off.
- Unsubscribing specific tickers does nothing while `all` is on. Unsubscribe from `all` first.
- A frame or two can still arrive just after an unsubscribe.

## Price Frames

```json
{
  "channel": "world_prices",
  "type": "ticker",
  "market_ticker": "WXBTC15M-26DEC072100-15",
  "yes_bid": "0.51999999",
  "yes_ask": "0.53000002",
  "no_bid": "0.46999997",
  "no_ask": "0.48000001"
}
```

Frames can also carry `percentage` (a YES probability), `timestamp` (Unix seconds), and `slot`. Treat them as optional extras, and compute from the bid and ask when you need a guaranteed value.

- A subscribed market streams from within a fraction of a second, including quiet ones, at several frames a second.
- A market that is finalized streams nothing.
- NO is the mirror of YES, but the stream gives all four sides, so use them as sent.

## Live Event Frames

```json
{
  "channel": "live",
  "type": "sportsScore",
  "event_ticker": "WXNBA-26DEC11OKCPHO",
  "sport": "nba",
  "game_id": 20025114,
  "summary": { "status": "Scheduled", "home": { "name": "PHO" }, "away": { "name": "OKC" } },
  "data": {}
}
```

| `summary` field | Notes |
|---|---|
| `status` | Provider text. Always present. |
| `home`, `away` | `{ name, score }`. `score` is absent until the game starts. |
| `period` | Optional label such as `Quarter 4`, `Second Half`, `Shootout`. |
| `clock` | Optional: a match minute in football (soccer), a count in baseball. |
| `state` | Baseball only: balls, strikes, outs, and provider ids for batter and pitcher (ids, not names). |

Scores are polled, not pushed instantly. The first snapshot arrives within seconds of subscribing, then updates repeat on the server's poll interval, on the order of ten to fifteen seconds, and are identical when nothing changed. The docs say updates push on every poll, not only on change. Do not hard-code the interval, and do not promise users second-by-second scores.
Subscribing to an event with no live data is not an error. You just get nothing. To check first, call `GET /event/{eventTicker}/live` (404 means no live data). Finished games still return their final score over REST.

## TypeScript Reference

A reference implementation, not the only way. A backend client that reconnects, resubscribes, and coalesces.

```typescript
import WebSocket from 'ws';

const WS_URL = 'wss://api.world.xyz/api/v1/ws';
const API = 'https://api.world.xyz/api/v1';
const key = process.env.WORLD_API_KEY!;

type Quote = { yesBid: string | null; yesAsk: string | null; noBid: string | null; noAsk: string | null };

class LiveFeed {
  private ws?: WebSocket;
  private attempt = 0;
  private markets = new Set<string>();
  private events = new Set<string>();
  readonly quotes = new Map<string, Quote>();          // latest per market
  private lastKey = new Map<string, string>();
  readonly scores = new Map<string, any>();            // latest summary per event

  constructor(private onFlush: (q: Map<string, Quote>, s: Map<string, any>) => void, flushMs = 250) {
    setInterval(() => this.onFlush(this.quotes, this.scores), flushMs); // repaint on a timer, not per frame
    this.connect();
  }

  watchMarkets(tickers: string[]) { tickers.forEach(t => this.markets.add(t)); this.sendSubs(); }
  watchEvents(tickers: string[])  { tickers.forEach(t => this.events.add(t));  this.sendSubs(); }

  private sendSubs() {
    if (this.ws?.readyState !== WebSocket.OPEN) return; // on (re)open, connect() sends the full set
    if (this.markets.size) this.ws.send(JSON.stringify({ type: 'subscribe', channel: 'world_prices', tickers: [...this.markets] }));
    if (this.events.size)  this.ws.send(JSON.stringify({ type: 'subscribe', channel: 'live', tickers: [...this.events] }));
  }

  private connect() {
    const ws = (this.ws = new WebSocket(WS_URL, { headers: { 'x-api-key': key } }));
    ws.on('open', () => { this.attempt = 0; this.sendSubs(); });
    ws.on('message', raw => {
      const m = JSON.parse(raw.toString());
      if (m.channel === 'world_prices') {
        const q = { yesBid: m.yes_bid, yesAsk: m.yes_ask, noBid: m.no_bid, noAsk: m.no_ask };
        const k = JSON.stringify(q);
        if (this.lastKey.get(m.market_ticker) === k) return;   // identical to the last frame: skip
        this.lastKey.set(m.market_ticker, k);
        this.quotes.set(m.market_ticker, q);
      } else if (m.channel === 'live') {
        this.scores.set(m.event_ticker, m.summary);
      }
    });
    const retry = () => setTimeout(() => this.connect(), Math.min(30_000, 500 * 2 ** this.attempt++));
    ws.on('close', retry);
    ws.on('error', () => ws.close()); // 403 and network errors end up in 'close', which retries
  }
}

// REST snapshots for the first paint. Shapes differ from the stream: the REST orderbook is
// { yesMint, noMint, status, yes: { bid, ask, ... }, no: { ... } } with numeric values and nested
// sides (a whole side can be null when it has no quotes), while stream frames are flat with string prices. Convert one into the other once, in one place.
async function get(path: string) {
  const res = await fetch(`${API}${path}`, { headers: { 'x-api-key': key } });
  if (res.status === 404) return null;
  if (!res.ok) throw new Error(`${res.status} ${await res.text()}`);
  return res.json();
}
const scoreSnapshot = (eventTicker: string) => get(`/event/${eventTicker}/live`);   // null: no live data
const bookSnapshot  = (marketTicker: string) => get(`/market/${marketTicker}/orderbook`);

// A midpoint only when both sides exist.
const yesMid = (q: Quote) => (q.yesBid && q.yesAsk ? (Number(q.yesBid) + Number(q.yesAsk)) / 2 : null);
```

To reach a browser, run your own WebSocket or server-sent events endpoint that sends `LiveFeed`'s flushed state to each client. Never forward the World socket or the key.

## Common Questions

| The user asks | Do |
|---|---|
| "Live price on this market" | Subscribe `world_prices` for the ticker; show the YES mid when both sides exist. With only one side, show that side labeled as a bid or ask, not as a price. |
| "Ticker for these 20 markets" | One subscribe with 20 tickers; coalesce; repaint on a timer. |
| "Score next to the market" | Take `eventTicker` from the market, call REST `/live` for the first paint, then subscribe `live`. |
| "Alert me when it crosses 60%" | Subscribe in a backend, compare the YES mid on each flush, and fire once per crossing. |
| "A chart that keeps moving" | Draw history with world-charts, then append stream points on a timer. |
| "Why is nothing arriving?" | See Troubleshooting. |

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Handshake fails with 403 | No key, a bad key, or a browser trying to connect directly. | Connect from the backend with `x-api-key`. |
| Handshake fails with 404 | Using `quote-api.world.xyz`. | Use `wss://api.world.xyz/api/v1/ws`. |
| Connected, no frames | Wrong ticker, finalized market, an event ticker on `world_prices` (or the reverse), a futures event on `live`, or no subscribe sent. | Verify the ticker with REST and the channel. There are no error frames. |
| Frames stop after a drop | Subscriptions did not survive the reconnect. | Resubscribe in `open`. |
| UI freezes or CPU spikes | Repainting on every frame, or using `all`. | Coalesce to a timer, subscribe to specific tickers. |
| Price shows 0 | A null side was coerced to a number. | Treat null as missing and show a dash. |
| Score fields missing | Game has not started. | Treat scores, `period`, and `clock` as optional. |
| Event 404 on REST `/live` | That event has no live data. | Hide the scoreboard for it. |

## Sibling Skills

- **world-market-scanner**: find the markets and events to watch.
- **world-charts**: history behind the live number.
- **world-portfolio**: what the wallet holds in those markets.
- **world-trading**: quote and trade. Do not trade off a streamed price.

## References

- WebSocket overview, prices, and live channel: https://docs.world.xyz/api/websockets/overview
- Live data model: https://docs.world.xyz/concepts/live-data
- Build a live scoreboard recipe: https://docs.world.xyz/recipes/build-a-live-scoreboard
