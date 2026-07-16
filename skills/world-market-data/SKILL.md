---
name: world-market-data
description: Use when reading data for a KNOWN World prediction market — show me the orderbook, get the best bid/ask, stream live prices, pull candlesticks, or fetch trade history. Routes to world-market-scanner to find markets first, world-portfolio for wallet positions, world-trading to place an order.
compatibility: Requires network access and a World API key (x-api-key header), sent on REST requests and the WebSocket upgrade.
metadata:
  version: 0.1.0
  author: World
---

# world-market-data

## Overview

World is a Solana-native prediction-market protocol. This skill covers read-only market data via the World Metadata REST API and WebSocket: orderbook snapshots, top-of-book prices, trade history, candlesticks, and price history.

## Environment

| Variable | Value |
|---|---|
| `WORLD_PREDICTION_MARKETS_API_URL` | `https://api.world.xyz` |
| `WORLD_PREDICTION_MARKETS_WS_URL` | `wss://api.world.xyz/api/v1/ws` |
| `WORLD_API_KEY` | **Required.** Sent as the `x-api-key` header on every REST request and WebSocket upgrade. Request one at https://docs.world.xyz/api-access/api-keys |

## Price formats

Every outcome-token price is a number in **`[0, 1]` denominated in CASH** — at once the cost in CASH per token and the market's implied probability of that outcome (it redeems for 1 CASH if it wins, 0 if it loses). It is not the underlying asset's dollar price. Three encodings coexist — normalize before comparing:

- **Orderbook** `bid`/`ask` — numbers in `[0, 1]`.
- **Market object** `yesBid`/`yesAsk`/`noBid`/`noAsk` and the `world_prices` stream — price **strings** in `[0, 1]` (market object plain; the stream 8-decimal). Parse with `Number()`.
- **Trades** `inputAmount`/`outputAmount` — token **base units**, 6 decimals. A fill's price is the CASH-to-outcome ratio.

CASH and outcome tokens are both 6 decimals.

## Orderbook Snapshot

Fetch the current top-of-book for a market. Two lookup paths — by ticker or by outcome mint:

```
GET /api/v1/market/{ticker}/orderbook
GET /api/v1/market/by-mint/{mint}/orderbook   # mint = YES or NO SPL mint address (base58)
```

Response shape:

```json
{
  "yesMint": "...",
  "noMint": "...",
  "status": "active",
  "yes": { "ts": 1750000000, "slotId": 123456, "bid": 0.51, "ask": 0.53, "bidQty": 100.0, "askQty": 80.0 },
  "no":  { "ts": 1750000000, "slotId": 123456, "bid": 0.46, "ask": 0.48, "bidQty": 90.0,  "askQty": 70.0 }
}
```

`yes` and `no` are each a `PriceSnapshot`. `bid`/`ask` are prices in `[0, 1]` (each also reads as that side's implied probability — see Price formats). Both are `null` when there is no current quote, or the market is closed/finalized. These are top-of-book only; for the full quote evolution see price-history.

If this orderbook is being read before placing a trade, use it for live prices. Prefer the market object's account map for the `/order` mint pair during discovery: `market.accounts[CASH_MINT].yesMint` / `.noMint`. If the orderbook came from the same market, its `yesMint` / `noMint` are equivalent and safe to use.

For "favorite" logic, higher probability wins. Compare normalized YES and NO prices (for example midpoint `(bid + ask) / 2` when both sides are present, otherwise the available bid or ask) and choose the side with the **higher** number. The lower ask is the cheaper side, not the favorite.

This skill is read-only and has no `/order` — to **place** the trade, load **`world-trading`**, which discovers the market and executes end to end.

## Top-of-Book on the Market Object

The market object itself carries snapshot prices: `yesBid`, `yesAsk`, `noBid`, `noAsk` (string, price in `[0, 1]`). Read them from `/api/v1/market/{ticker}` (or `/api/v1/market/by-mint/{mint}` when you have an outcome mint instead of a ticker) for a lightweight quote without a separate orderbook call.

## Trade History

Three endpoints share the same query params:

```
GET /api/v1/trades                             # all trades; filter by wallet or mint
GET /api/v1/trades/by-event/{event_ticker}
GET /api/v1/trades/by-market/{market_ticker}
```

| Param | Values |
|---|---|
| `limit` | 1–250 (default 100) |
| `cursor` | opaque pagination cursor (`block_timestamp,tx_index,event_index`) |
| `sortBy` | `blockTimestamp` (default), `inputAmount`, `outputAmount` |
| `sortOrder` | `desc` (default), `asc` |
| `wallet` | filter by signer address |
| `mint` | filter by input or output mint address |

Key trade fields: `kind` (`swap` or `redeem`), `side` (swaps: `buy_yes`/`buy_no`/`sell_yes`/`sell_no`; redeems: `redeem_yes`/`redeem_no`), `inputAmount`/`outputAmount` (base units, 6 decimals), `blockTimestamp` (Unix seconds), `signers`. Redemptions appear inline (`kind: "redeem"`, with `receiver` and `isAutoRedeem`); for an enriched per-wallet feed that also carries realized PnL, use `GET /api/v1/activity?wallet=`.

## Candlesticks

Market-level and event-level OHLC data, YES side. NO price = `1 - close`.

```
GET /api/v1/market/{ticker}/candlesticks
GET /api/v1/market/by-mint/{mint}/candlesticks
GET /api/v1/event/{event_ticker}/candlesticks
```

| Param | Values |
|---|---|
| `startTs` | Unix seconds (required) |
| `endTs` | Unix seconds (required) |
| `periodInterval` | bucket in minutes: `1` (default), `5`, `15`, `60`, `1440` |

Response: `{ candlesticks: [{ ts, open, high, low, close }] }` — prices are in `[0, 1]`. Cap: **5,000 candlesticks per request**. If the window + interval would exceed this, narrow the range or increase the interval.

## Price History

Raw quote snapshots (every bid/ask update), not bucketed:

```
GET /api/v1/market/{ticker}/price-history
```

| Param | Values |
|---|---|
| `startTs` | Unix seconds (required) |
| `endTs` | Unix seconds (required) |
| `resolution` | sample window in seconds: `1`, `5`, `15`, `60` (default), `300`, `900`, `3600` |

Response: `{ yes: [PriceSnapshot], no: [PriceSnapshot] }` — same `{ts, bid, ask, bidQty, askQty}` shape as the orderbook.

## WebSocket — Live Streams

Connect to `WORLD_PREDICTION_MARKETS_WS_URL` with `x-api-key` in the upgrade headers.

### PM channel: `world_prices`

```typescript
const ws = new WebSocket(process.env.WORLD_PREDICTION_MARKETS_WS_URL, {
  headers: { "x-api-key": process.env.WORLD_API_KEY },
});

ws.onopen = () => {
  // subscribe all markets on a channel
  ws.send(JSON.stringify({ type: "subscribe", channel: "world_prices", all: true }));
  // or specific tickers
  ws.send(JSON.stringify({ type: "subscribe", channel: "world_prices", tickers: ["WXBTC15M-26MAY132130-15"] }));
};
```

`world_prices` message shape:
```json
{ "channel": "world_prices", "type": "ticker", "market_ticker": "...",
  "yes_bid": "0.51000000", "yes_ask": "0.53000000",
  "no_bid": "0.46000000", "no_ask": "0.48000000" }
```
Prices are 8-decimal price strings in `[0, 1]`; may be `null` when no quote exists.

For live trades and orderbook depth, read the REST endpoints above (`/api/v1/trades` and `/api/v1/market/{ticker}/orderbook`).

### Subscription rules

- The `world_prices` channel maintains independent subscription state.
- `all: true` clears any specific-ticker subscriptions on that channel.
- Subscribing to specific tickers disables `all` mode on that channel.
- Resubscribe after reconnect. Implement exponential-backoff reconnection.

## Asks Before Starting

1. Market ticker, event ticker, or outcome mint? (Determines which endpoint to use.)
2. Dataset: orderbook / trades / candlesticks / price-history?
3. Snapshot, history, or live stream?
4. History bounds (`startTs`/`endTs`) and resolution/interval?
5. `WORLD_API_KEY` — required; request one at https://docs.world.xyz/api-access/api-keys

## Troubleshooting

See the [World FAQs](https://docs.world.xyz/api/troubleshooting/faqs).

- **`400` fetching candlesticks** — a single request returns at most 5,000 candlesticks. Narrow the time range or increase `periodInterval`.
- **Estimating fill price before trading** — read the orderbook (`/api/v1/market/{ticker}/orderbook`) for best bid/ask; stream the `world_prices` channel for live updates.
- **`429` rate limit** — back off and retry, and ensure a valid `WORLD_API_KEY` is set.

## References

- Recipes: [Chart a Market](https://docs.world.xyz/recipes/chart-market), [Trade History](https://docs.world.xyz/recipes/trade-history)
- API: [Markets](https://docs.world.xyz/api/markets/markets), [Trades](https://docs.world.xyz/api/trades/trades), [Activity](https://docs.world.xyz/api/portfolio/activity), [WebSockets](https://docs.world.xyz/api/websockets/overview)
- Concepts: [Data Model](https://docs.world.xyz/concepts/data-model)
- Full field-level reference: World docs MCP (`https://docs.world.xyz/mcp`)
