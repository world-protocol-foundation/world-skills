---
name: world-market-scanner
description: Screen or rank MANY World prediction markets by a criterion to surface candidates — arbitrage (yes.ask plus no.ask under 1.00), cheap long-shots, biggest movers, closing soon, strong favorites about to close, or highest volume. Read-only screening only. It does NOT place trades and is NOT how you find a market to act on. For any buy/sell or position-changing request — including "find the current market and buy …" — use world-trading, which locates the market AND trades it. Routes to world-market-data for live data on a single known market.
compatibility: Requires network access and a World API key (x-api-key header).
metadata:
  version: 0.1.0
  author: World
---

# world-market-scanner

## Overview

World is a Solana-native prediction-market protocol. Use the World Metadata API to discover Series, Events, and Markets before reading prices or placing trades. This skill covers read-only discovery via the Metadata API only.

> **Scanning finds markets; it does NOT place trades.** If the goal is to buy, sell, or change a position, you are **not finished** — load and follow **`world-trading`** to execute (it discovers the market and places the order end to end). A scan alone does not fulfill a trade request.

## Environment

| Variable | Value |
|---|---|
| `WORLD_PREDICTION_MARKETS_API_URL` | `https://api.world.xyz` |
| `WORLD_API_KEY` | **Required.** Sent as the `x-api-key` header on every request. Request one at https://docs.world.xyz/api-access/api-keys |

## Data Model: Series → Event → Market

```
Series
  └─ Event
      └─ Market
          ├─ YES outcome token (SPL mint)
          └─ NO outcome token (SPL mint)
```

| Entity | What it represents | Example |
|---|---|---|
| **Series** | A category of related events | BTC 15-minute crypto markets |
| **Event** | A real-world occurrence | BTC window opening at 00:15 UTC Jun 7 2026 |
| **Market** | A single YES/NO question within that event | "Will BTC close ≥ open?" |

Use `seriesTicker` as the type discriminator everywhere: it identifies which metadata shape and cardinality to expect.

## Live Series

| Series ticker | What it covers | Markets per event |
|---|---|---|
| `WXBTC15M` | BTC price up/down in each 15-minute window | 1 |
| `WXFIFAWCM26` | FIFA World Cup 2026 match results (Team A / Team B / Draw) | 3 |
| `WXFIFAWCW26` | FIFA World Cup 2026 tournament winner (one market per qualified team) | N (one per team) |

The exact market set per series — outcomes, whether a draw exists, the metadata fields — varies by sport and changes as new series launch. **Load `concepts/market-types` now for the series you're handling** rather than assuming a count or a draw.

## Metadata API Endpoints

All requests require the `x-api-key: <WORLD_API_KEY>` header. Request a key at https://docs.world.xyz/api-access/api-keys.

### List all series
```
GET /api/v1/series
```
Returns an array of Series objects, each with `ticker`, `title`, `activeMarketCount`, `metadata`, and `settlementSources`.

### Get a single series
```
GET /api/v1/series/{series_ticker}
```
Example: `/api/v1/series/WXBTC15M`

### List events
```
GET /api/v1/events
  ?withNestedMarkets=true   # inline each event's markets in the response
  &status=active            # active | initialized | determined | finalized
  &seriesTicker=WXBTC15M   # scope to one series
  &limit=50                 # max results (default varies)
  &cursor=100               # integer offset from previous response's cursor field (null = no more pages)
```
Pass `withNestedMarkets=true` to get outcome mints inline — required for any scan that reads `yesBid`, `yesAsk`, `noBid`, `noAsk`, `closeTime`, or `expirationTime` per market without a second request.

### Get a single event (with its markets)
```
GET /api/v1/event/{event_ticker}
```
Example: `/api/v1/event/WXBTC15M-26JUN070015`

### List markets
```
GET /api/v1/markets
  ?status=active            # active | initialized | determined | finalized
  &limit=50
  &cursor=100               # integer offset from previous response's cursor field (null = no more pages)
```

### Get a single market (by ticker or mint)
```
GET /api/v1/market/{ticker}
GET /api/v1/market/by-mint/{mint_address}   # mint = YES or NO outcome-token mint (base58)
```
Returns one market object. Use `by-mint` to resolve an outcome token you already hold or were handed (from a wallet, a link, or a scan result) back to its market; use the ticker form when you already have the ticker. To classify **many** mints at once, use `POST /api/v1/filter_outcome_mints` instead.

### List categories and their tags
```
GET /api/v1/categories
```
Returns a category-to-tag-slugs map, e.g. `{ "categories": { "crypto": [...], "sports": [...] } }`. Use it to enumerate what's available before bucketing a scan.

### List all tags
```
GET /api/v1/tags
```
Returns `{ "tags": [{ slug, label, category }] }` — the full tag vocabulary. Series and events each carry a `category` string and a `tags` array (a frequency like `5m` / `15m` / `1h` is a tag value, not a separate field), so bucket or filter scans on those fields in memory.

## Key Market Fields for Scanning

| Field | Type | Use |
|---|---|---|
| `yesBid`, `yesAsk`, `noBid`, `noAsk` | string, price in `[0, 1]` | Best prices per side — snapshot |
| `volume`, `volume24h` | integer | Trade volume totals |
| `openInterest` | integer | Open positions |
| `closeTime` | integer | Unix seconds — market closes for trading |
| `expirationTime` | integer | Unix seconds — settlement deadline |
| `status` | string | `active`, `initialized`, `determined`, `finalized` |
| `result` | string | `yes`, `no`, or `""` while undetermined |
| `canCloseEarly` | boolean | Market may finalize before scheduled close (available on single-market responses; may be absent on `withNestedMarkets` results) |

## Named Scans

### Arbitrage: mispriced books
A market is arb-able when the two sides' asks sum to under 1.0 — each price is in `[0, 1]` CASH, i.e. that side's implied probability:

```typescript
const isArb = (m: Market) => {
  const ya = parseFloat(m.yesAsk ?? "1");
  const na = parseFloat(m.noAsk ?? "1");
  return ya + na < 1.0;
};
```

Fetch with `withNestedMarkets=true&status=active`, filter in memory.

### Cheap long-shots
Markets where the lower-priced side is trading below a threshold (e.g. 0.10):

```typescript
const isCheapLongshot = (m: Market, maxPrice = 0.10) => {
  const ya = parseFloat(m.yesAsk ?? "1");
  const na = parseFloat(m.noAsk ?? "1");
  return Math.min(ya, na) <= maxPrice;
};
```

### Biggest movers (via candlesticks or price history)
Fetch candlestick or price-history data per market or event, then rank by `|price_now − price_then|`:

```
GET /api/v1/event/{event_ticker}/candlesticks
GET /api/v1/event/{event_ticker}/price-history
GET /api/v1/market/{ticker}/candlesticks
GET /api/v1/market/{ticker}/price-history
```

See `world-market-data` for deeper per-market data patterns.

### Closing soon
Sort active markets ascending by `closeTime`. Markets with `closeTime` in the next N minutes are closing soon. Note: `closeTime` may be null on active markets, so guard for it before comparing:

```typescript
const closingSoon = (m: Market, windowSecs = 1800) => {
  const now = Math.floor(Date.now() / 1000);
  return m.closeTime !== null && m.closeTime - now <= windowSecs;
};
```

### Last-Mile Favorites
Active markets whose **favored side** (the higher of `yesAsk` / `noAsk`) is trading at or above a high threshold and that close within a short window — a strong favorite about to resolve. Prices are in `[0, 1]` CASH (`yesAsk`/`noAsk` are strings), so a `0.95` floor means the favored side is priced at 95% implied probability.

```typescript
const lastMileFavorite = (m: Market, minPrice = 0.95, windowSecs = 300) => {
  const now = Math.floor(Date.now() / 1000);
  if (m.status !== "active" || m.closeTime == null) return false;
  const favored = Math.max(parseFloat(m.yesAsk ?? "0"), parseFloat(m.noAsk ?? "0"));
  return favored >= minPrice && favored < 1
      && m.closeTime - now <= windowSecs && m.closeTime > now;
};
```

Both thresholds are tunable: the price floor (`minPrice`) and the close window (`windowSecs`). The gap to `1.0` is the return if it resolves as priced (≈ `(1 - favored) / favored`).

A favored price still implies a real chance the other side wins, so this is not risk-free. These are also exactly the lopsided, about-to-close markets where fillable liquidity can thin out, so a buy may return `route_not_found` (see `world-trading`). Surface them; don't present them as guaranteed.

### Highest volume
Sort by `volume24h` descending. Fetch `/api/v1/events?withNestedMarkets=true&status=active`, flatten markets, sort.

### Series scan
Scope any scan to a single series with `seriesTicker=WXBTC15M` (or `WXFIFAWCM26` / `WXFIFAWCW26`).

### Event scan
Fetch a single event with all its markets: `GET /api/v1/event/{event_ticker}`. Useful for FIFA match events where you want all three outcome markets together.

### By category or tag
Discover the vocabulary with `GET /api/v1/categories` (or `GET /api/v1/tags`), then fetch events/markets and bucket by each object's `category` string and `tags` array in memory:

```typescript
const inTag = (e, tag) => (e.tags ?? []).includes(tag);
const byCategory = (e, category) => e.category === category;
```

Combine with any price/time criterion above (e.g. cheapest long-shots within the `crypto` category, or all `15m` markets closing soon).

## Clarifying Questions Before Building

Ask the user:
1. **Criterion** — what makes a market interesting? (arb, cheap long-shot, mover, closing soon, top volume, specific series)
2. **Series filter** — all series, or one of `WXBTC15M` / `WXFIFAWCM26` / `WXFIFAWCW26`?
3. **Status filter** — `active` only, or include `initialized` / `determined` / `finalized`?
4. **API key** — `WORLD_API_KEY` is required; request one at https://docs.world.xyz/api-access/api-keys

## Troubleshooting

See the [World FAQs](https://docs.world.xyz/api/troubleshooting/faqs).

- **Missing outcome mints or prices in results** — pass `withNestedMarkets=true` so each event's markets (and their `yesBid`/`yesAsk`/`noBid`/`noAsk`) come back inline.
- **Results span more than one page** — page with the `cursor` from the previous response until it comes back null.
- **`429` rate limit** — back off and retry, and ensure a valid `WORLD_API_KEY` is set.

> **Reminder — a scan is not a trade.** If the user asked to buy, sell, or change a position, switch to **`world-trading`** now and place the order. You have not completed the task until an order is signed, sent, and confirmed.

## Sibling Skills

| Need | Skill |
|---|---|
| Live orderbook, candlesticks, price history for a **known** market | `world-market-data` |
| **Execute a buy / sell / position-changing trade** | `world-trading` |

## References

- Recipe: [Discover Markets](https://docs.world.xyz/recipes/discover-markets)
- API: [Events](https://docs.world.xyz/api/events/events), [Markets](https://docs.world.xyz/api/markets/markets), [Series](https://docs.world.xyz/api/series/series), [Categories](https://docs.world.xyz/api/taxonomy/categories), [Tags](https://docs.world.xyz/api/taxonomy/tags)
- Concepts: [Data Model](https://docs.world.xyz/concepts/data-model), [Market Types](https://docs.world.xyz/concepts/market-types)
- Full field-level reference: World docs MCP (`https://docs.world.xyz/mcp`)
