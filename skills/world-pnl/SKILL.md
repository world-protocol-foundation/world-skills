---
name: world-pnl
description: Compute realized and unrealized P&L for a wallet's World prediction-market trades via the World API. Use when the user asks "am I up or down", "what's my realized P&L", "what's my cost basis", "how much did I make on this market", "show my profit/loss", or "calculate my gains". Routes holdings snapshots to world-portfolio, live prices and marks to world-market-data.
compatibility: Requires network access and a World API key (x-api-key header).
metadata:
  version: 0.1.0
  author: World
---

# world-pnl

## Overview

World is a Solana-native prediction-market protocol. This skill computes realized and unrealized P&L from the World REST API, no onchain program reads.

For plain **average-cost** P&L (the usual "am I up or down"), the API computes it for you: `GET /positions` returns unrealized P&L per open position and `GET /activity` returns realized P&L per event, both average-cost. Use those directly (see the Fast Path section below). The step-by-step method that follows reconstructs P&L from the trade tape and is what you need for **FIFO or LIFO** cost basis, which the API does not offer. Tape reconstruction assumes every position change is a trade; see [Transfers and Cost Basis](#transfers-and-cost-basis) for the caveats, and state that assumption to the user.

## Environment

| Variable | Value |
|---|---|
| `WORLD_PREDICTION_MARKETS_API_URL` | `https://api.world.xyz` |
| `WORLD_API_KEY` | **Required.** Sent as the `x-api-key` header on every request. Request one at https://docs.world.xyz/api-access/api-keys |

Amounts are base units with **6 decimals** (divide by `1_000_000` for human-readable CASH or outcome-token quantities).

## Fast Path

If the user wants average cost (the default for "am I up or down"), skip the tape reconstruction:

- **Unrealized:** `GET /positions?wallet={pubkey}` returns each open position with `unrealizedPnlUsd`, `unrealizedPnlPercent`, `avgEntryPrice`, `markPrice`, and `marketValueUsd`. Mark is the top-of-book midpoint; basis is average cost.
- **Realized:** `GET /activity?wallet={pubkey}` returns the wallet's fills and redemptions, each closing row carrying `realizedPnlUsd` (`null` on buys), on the same average-cost basis. Paginate with `cursor`.

Sum `realizedPnlUsd` across activity and `unrealizedPnlUsd` across positions for a wallet total. Amounts are base units (6 decimals). This matches the method in [How PnL Is Computed](https://docs.world.xyz/recipes/track-positions#how-pnl-is-computed). Use the manual method below only for FIFO/LIFO or when you need to control the accounting.

## Step 1 — Fetch Trade History

Three endpoints all accept `wallet=` to filter by signer address:

```
GET /api/v1/trades?wallet={pubkey}                          # whole wallet
GET /api/v1/trades/by-market/{market_ticker}?wallet={pubkey} # one market
GET /api/v1/trades/by-event/{event_ticker}?wallet={pubkey}   # one event
```

Pagination params (all three endpoints):

| Param | Values |
|---|---|
| `limit` | 1–250 (default 100) |
| `cursor` | opaque string `"block_timestamp,tx_index,event_index"` — pass the `cursor` value from the previous response |
| `sortBy` | `blockTimestamp` (default), `inputAmount`, `outputAmount` |
| `sortOrder` | `asc` or `desc` |

Page exhaustively: keep fetching until the response returns fewer than `limit` records or no `cursor`.

```typescript
const API_BASE = process.env.WORLD_PREDICTION_MARKETS_API_URL;
const headers = { "x-api-key": process.env.WORLD_API_KEY! };
const DECIMALS = 1_000_000;
const CASH_MINT = "CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH"; // settlement-mint address; key into market.accounts[...]

async function fetchAllTrades(wallet: string): Promise<Trade[]> {
  const trades: Trade[] = [];
  let cursor: string | undefined;
  do {
    const params = new URLSearchParams({ wallet, limit: "250", sortBy: "blockTimestamp", sortOrder: "asc" });
    if (cursor) params.set("cursor", cursor);
    const res = await fetch(`${API_BASE}/api/v1/trades?${params}`, { headers });
    const body = await res.json();
    trades.push(...(body.trades ?? []));
    cursor = body.cursor;
  } while (cursor);
  return trades;
}
```

Key trade fields:

| Field | Notes |
|---|---|
| `kind` | `"swap"` (an AMM fill) or `"redeem"` (an outcome-token redemption) |
| `side` | swaps: `"buy_yes"`, `"buy_no"`, `"sell_yes"`, `"sell_no"`; redeems: `"redeem_yes"`, `"redeem_no"` |
| `inputAmount` | base units (6 dec) |
| `outputAmount` | base units (6 dec) |
| `marketTicker` | market this trade belongs to |
| `blockTimestamp` | Unix seconds |
| `signers` | signer wallet addresses |

## Step 2 — Compute Per-Fill Price

For any fill, price is in CASH per outcome token:

```
buy  fill price = inputAmount  / outputAmount   // CASH in → tokens out
sell fill price = outputAmount / inputAmount    // tokens in → CASH out
```

Both amounts are in the same 6-decimal base units, so the ratio is the price in CASH per token — a number in `[0, 1]` (equivalently, the implied probability).

## Step 3 — Lot Accounting per Outcome Mint

Track open lots keyed by `(marketTicker, side)` — e.g., `("WXBTC15M-26MAY131600-15", "yes")`. Each buy creates a cost lot:

```typescript
type Lot = { qty: number; costPerToken: number; timestamp: number };
const lots = new Map<string, Lot[]>(); // key = `${marketTicker}:${outcome}`
```

Outcome from `side`:
- `buy_yes` / `sell_yes` / `redeem_yes` → outcome `"yes"`
- `buy_no`  / `sell_no`  / `redeem_no`  → outcome `"no"`

A `redeem_*` row (`kind: "redeem"`) closes a position just like a sell: outcome tokens go in (`inputAmount`), CASH payout comes out (`outputAmount`). Treat it exactly like a sell in the lot accounting below.

### Cost-Basis Method

Support three methods — ask the user which to use; default to **average cost** (the most intuitive answer to "am I up or down"). FIFO and LIFO are the conventional choices for **tax/accounting** reporting, so prefer one of those when the user wants tax figures.

| Method | Lot order when a sell consumes lots |
|---|---|
| **Average cost** (default) | Collapse all open lots into one weighted-average lot before each sell |
| **FIFO** | Oldest lot first |
| **LIFO** | Most recent lot first |

State the chosen method explicitly in all P&L output.

### Handling Buys

```typescript
const key = `${trade.marketTicker}:${outcome}`;
const qty = Number(trade.outputAmount) / DECIMALS;
const cost = Number(trade.inputAmount) / Number(trade.outputAmount); // CASH per token
lots.get(key)!.push({ qty, costPerToken: cost, timestamp: trade.blockTimestamp });
```

### Handling Partial Sells

A sell may consume only part of the oldest lot. Consume lots in method order; if a lot is only partially consumed, reduce its remaining `qty` and leave it open.

```typescript
function consumeLots(openLots: Lot[], sellQty: number, method: "fifo"|"lifo"|"average"): number {
  // returns total cost basis for the sold quantity
  if (method === "average") {
    const totalQty = openLots.reduce((s, l) => s + l.qty, 0);
    const totalCost = openLots.reduce((s, l) => s + l.qty * l.costPerToken, 0);
    const avgCost = totalCost / totalQty;
    // reduce all lots proportionally
    const ratio = 1 - sellQty / totalQty;
    openLots.forEach(l => l.qty *= ratio);
    return avgCost * sellQty;
  }
  // LIFO: spread-then-reverse shares the same Lot object references, so `lot.qty` mutations below affect the originals; the exhausted-lot filter on `openLots` at the end then sees the updated quantities.
  const ordered = method === "fifo" ? openLots : [...openLots].reverse();
  let remaining = sellQty;
  let costBasis = 0;
  for (const lot of ordered) {
    if (remaining <= 0) break;
    const used = Math.min(lot.qty, remaining);
    costBasis += used * lot.costPerToken;
    lot.qty -= used;
    remaining -= used;
  }
  // remove exhausted lots
  openLots.splice(0, openLots.length, ...openLots.filter(l => l.qty > 1e-9));
  return costBasis;
}
```

## Step 4 — Realized P&L

A lot books realized P&L when it closes. There are two ways it closes:

### A. Sells and redeems on the tape

Both `sell_*` (`kind: "swap"`) and `redeem_*` (`kind: "redeem"`) rows close a position: outcome tokens in (`inputAmount`), CASH out (`outputAmount`). Redemptions, **including auto-redemption at settlement**, appear on the tape now, so most realized P&L comes straight off it.

```typescript
const closeQty = Number(trade.inputAmount) / DECIMALS;   // outcome tokens closed
const proceeds = Number(trade.outputAmount) / DECIMALS;  // CASH received
const basis    = consumeLots(openLots, closeQty, method);
realizedPnl   += proceeds - basis;
```

### B. Fallback: lots still open in a resolved market

Only if a lot remains open in a `determined` / `finalized` market with **no** matching `redeem_*` row on the tape, settle it from the market's resolution:

```
GET /api/v1/market/{ticker}   // or list resolved markets via /api/v1/markets?status=
```

Resolution payout per outcome token:

| `result` | `scalarOutcomePct` | YES payout | NO payout |
|---|---|---|---|
| `"yes"` | `null` | `1.0` CASH | `0.0` CASH |
| `"no"` | `null` | `0.0` CASH | `1.0` CASH |
| `"yes"` or `"no"` | set (0–10 000) | `scalarOutcomePct / 10_000` | `(10_000 - scalarOutcomePct) / 10_000` |

> **Scalar detection:** key off `scalarOutcomePct != null`, not a `"scalar"` result string. The `result` field only takes values `"yes"`, `"no"`, or `""` — there is no `"scalar"` literal.

```typescript
// market.status is "determined" or "finalized", and the lot has no redeem row
const settlementValue = resolvedPayout(market.result, market.accounts[CASH_MINT].scalarOutcomePct, outcome);
for (const lot of openLots) {
  realizedPnl += lot.qty * settlementValue - lot.qty * lot.costPerToken;
}
openLots.length = 0;
```

## Step 5 — Unrealized P&L

For open lots in markets with `status === "active"`, mark at the current mid price:

```typescript
// GET /api/v1/market/{ticker}/orderbook
const ob = await fetchOrderbook(ticker);
const snap = outcome === "yes" ? ob.yes : ob.no;
const mark = snap ? (snap.bid + snap.ask) / 2 : null; // mid price in [0,1]
```

If the orderbook returns `null` (no live quote), fall back to the snapshot price on the market object (`yesBid`/`yesAsk` or `noBid`/`noAsk`) or skip marking that position.

```typescript
for (const lot of openLots) {
  unrealizedPnl += (mark - lot.costPerToken) * lot.qty;
}
```

## Step 6 — Output Format

Report per market/outcome, then totals. Always state the cost-basis method.

```
Cost-basis method: average cost

WXBTC15M-26MAY131600-15     YES  open 150.000 @ 0.5400  mark 0.6200  unrealized +12.00 CASH
WXFIFAWCM26-26JUN28ALGAUT   NO   [resolved: NO]                      realized   +34.50 CASH

Realized +34.50 · Unrealized +12.00 · Net +46.50 CASH
```

## Transfers and Cost Basis

P&L here is reconstructed from **this wallet's** trade tape, so it assumes every position change is a trade. Wallet-to-wallet token transfers aren't trades, so they never appear on the tape — state this assumption to the user. Two edge cases follow:

- **Bought here, then transferred out:** the buy is on this wallet's tape, but the transfer isn't, and any later sale lands on the *recipient's* tape, not this one. So from this wallet's view the lot looks *open*, and the reconstruction settles it at resolution as if still held — a phantom position that overstates P&L, even though the wallet no longer holds it.
- **Received by transfer, then sold here:** the sell is on this wallet's tape but the matching buy isn't, so there's no cost basis to subtract; booking the full proceeds as profit overstates the gain. When a sell finds no open lots to consume, flag it rather than assuming zero cost.

To handle transfers accurately, reconcile against the wallet's actual onchain balances and transfer history via the Solana RPC. That's outside this skill's scope.

## Asks Before Building

1. **Wallet pubkey** — which wallet to analyze.
2. **Scope** — whole wallet, one event (`by-event`), or one market (`by-market`)?
3. **Cost-basis method** — average cost (default), FIFO, or LIFO? (FIFO/LIFO are the usual choices for tax reporting.)
4. **API key** — `WORLD_API_KEY` is required; request one at https://docs.world.xyz/api-access/api-keys

## Troubleshooting

See the [World FAQs](https://docs.world.xyz/api/troubleshooting/faqs).

- **A resolved market pays both sides** — scalar outcome (event canceled or voided): `scalarOutcomePct` is set and both YES and NO redeem proportionally.
- **A matured position isn't showing realized P&L** — redemptions now appear on the tape as `redeem_*` rows (`kind: "redeem"`); process those like sells. Only fall back to resolution inference for a lot that has no redeem row.
- **`429` rate limit** — back off and retry, and ensure a valid `WORLD_API_KEY` is set.

## Sibling Skills

| Need | Skill |
|---|---|
| Current holdings snapshot (no cost basis) | `world-portfolio` |
| Live prices, orderbook, candlesticks | `world-market-data` |

## References

- Recipe: [Trade History](https://docs.world.xyz/recipes/trade-history)
- API: [Trades](https://docs.world.xyz/api/trades/trades)
- Concepts: [Market Resolution](https://docs.world.xyz/concepts/market-resolution), [Auto Redemption](https://docs.world.xyz/concepts/auto-redemption)
- Full field-level reference: World docs MCP (`https://docs.world.xyz/mcp`)
