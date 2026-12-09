---
name: world-portfolio
description: Show what a wallet holds on World prediction markets and how it is doing. Use for "what are my positions", "am I up or down", "what is my P&L", "realized and unrealized profit", "my trade history", "what did I buy and sell", "what can I redeem", "build a portfolio page". Read-only, takes a wallet public key. Covers open positions with mark-to-market, the activity ledger (swaps, redemptions, burns), and average-cost P&L. (Finding markets: world-market-scanner; price history: world-charts; buying, selling, redeeming: world-trading.)
compatibility: Requires network access and a World API key (x-api-key header), in any language. Needs only a wallet public key, never a private key. The TypeScript reference snippets use fetch.
metadata:
  version: 0.1.0
  author: World
---

# world-portfolio

## Overview

Two read-only endpoints describe a wallet's World activity:

| Endpoint | What it answers |
|---|---|
| `GET /api/v1/positions?wallet=` | What does the wallet hold now, what did it cost, and what is it worth? |
| `GET /api/v1/activity?wallet=` | What did the wallet do, in order, and what did each close realize? |

```
get a wallet address → fetch positions and/or activity → reshape to display units → show open P&L and realized P&L separately
```

Both take a public key. This skill never needs a private key and never trades.

## Build Checklist

1. **Ask the user for the wallet address.** Do not guess one or borrow someone else's. The endpoints are read-only, so a public key is enough.
2. **Validate the address yourself** (base58, 32 to 44 characters, decodes to 32 bytes) and ask the user for a corrected one if it fails. A malformed `wallet` returns `200` with an empty list, not `400`, so a typo looks like an empty portfolio. A missing `wallet` returns `400`.
3. **Amounts are base units.** `size` is outcome-token base units, 6 decimals. Every `*Usd` field is CASH base units (6 decimals) and can carry a fraction. Divide by `1_000_000` to display.
4. **Prices are probabilities.** `avgEntryPrice`, `markPrice`, and activity `price` are `0` to `1` strings. A YES token at `0.62` pays 1 CASH if it settles YES.
5. **Mark fields can be missing.** `markPrice`, `marketValueUsd`, `unrealizedPnlUsd`, and `unrealizedPnlPercent` are null or omitted when the market has no quote. Skip those rows in totals and show a dash, not zero.
6. **P&L uses average cost, not FIFO.** `avgEntryPrice` is the running average across all buys of that outcome. Sells realize against that average.
7. **Keep unrealized and realized apart.** Positions carry unrealized P&L on what is still held. Activity carries realized P&L on what was closed. Add them only if the user asks for a total.
8. **Closed positions leave `/positions`.** A position disappears once the wallet sold it, burned it, or the market finalized. Its history stays in `/activity`. A position in an `inactive` market stays listed, usually with no mark. Count it as open and show a dash.
9. **Page the activity.** `limit` is 1 to 250 (default 100). Follow the cursor until it is empty to get the whole ledger.
10. **Realized P&L only exists on closing rows.** Fields such as `realizedPnlUsd` are absent (not null) on buys, so a buy-only history has no realized P&L at all. A market that settles while the wallet still holds the tokens produces no closing row unless the wallet sells, redeems, or burns. A wallet that traded many markets can therefore show a realized total near zero while most of its markets have settled. Say "realized on closed trades", never "total profit", and tell the user when most traded markets have no closing row.
11. **Do not send a market and an event filter together.** `marketTicker` and `eventTicker` are mutually exclusive, and `includeRelated` requires `eventTicker`.

## Services and Credentials

| Service | URL |
|---|---|
| Metadata API | `https://api.world.xyz` |

Every request carries `x-api-key`. Request a key at https://docs.world.xyz/api-access/api-keys. A browser cannot send that header (the preflight is rejected with 403), so call from a backend and relay to the page. Python's default `urllib` user agent gets 403; use `requests`, curl, or fetch.

## What Any Implementation Must Do

1. Get the wallet public key from the user and check it is a valid base58 Solana address.
2. Fetch `/positions?wallet=` for the open book, and `/activity?wallet=` (all pages) for the ledger.
3. Convert base units to display units and probabilities to percent or cents.
4. Show unrealized and realized P&L as separate numbers, skipping rows with no mark.
5. For anything the user wants to act on (sell, redeem), hand off to world-trading with the row's `marketTicker` and `outcome`.

## TypeScript Reference

A reference implementation, not the only way.

```typescript
const API = 'https://api.world.xyz/api/v1';
const headers = { 'x-api-key': process.env.WORLD_API_KEY! };

async function get(path: string, params: Record<string, string> = {}) {
  const res = await fetch(`${API}${path}?${new URLSearchParams(params)}`, { headers });
  if (!res.ok) throw new Error(`${res.status} ${await res.text()}`);
  return res.json();
}

const usd = (base: string | number | undefined) =>
  base == null ? null : Number(base) / 1_000_000;

async function positions(wallet: string) {
  const data = await get('/positions', { wallet });
  return data.positions.map((p: any) => ({
    market: p.marketTicker,
    title: p.shortTitle ?? p.marketTitle,
    outcome: p.outcome,                         // 'yes' | 'no'
    shares: Number(p.size) / 1_000_000,
    avgEntry: Number(p.avgEntryPrice),
    cost: usd(p.costBasisUsd),
    mark: p.markPrice == null ? null : Number(p.markPrice),
    value: usd(p.marketValueUsd),               // null with no quote
    unrealized: usd(p.unrealizedPnlUsd),        // null with no quote
  }));
}

// Whole ledger, newest first.
async function activity(wallet: string) {
  const rows: any[] = [];
  let cursor: string | undefined;
  do {
    const params: Record<string, string> = { wallet, limit: '250' };
    if (cursor) params.cursor = cursor;
    const page = await get('/activity', params);
    rows.push(...page.activity);
    cursor = page.cursor || undefined;
  } while (cursor);
  return rows;
}

// Sums closing rows only. Rows without realizedPnlUsd (buys) are skipped, so report how many closes it covered.
function realizedTotal(rows: any[]) {
  return rows.reduce((sum, r) => sum + (r.realizedPnlUsd == null ? 0 : usd(r.realizedPnlUsd)!), 0);
}
```

The responses are `{ positions: [...] }` and `{ activity: [...], cursor }`. `cursor` is null on the last page.

## Positions

`GET /api/v1/positions?wallet=<pubkey>`. Optional `marketTicker` or `eventTicker` (not both) narrows it, and `includeRelated=true` with `eventTicker` adds the event's other markets.

| Field | Meaning |
|---|---|
| `marketTicker`, `eventTicker` | What the position is in. |
| `marketTitle`, `shortTitle`, `imageUrl` | Display text and image. |
| `outcome` | `yes` or `no`. |
| `outcomeMint`, `settlementMint` | The held token and the CASH mint. |
| `size` | Tokens held, base units. |
| `avgEntryPrice` | Average cost per token, `0` to `1`. |
| `costBasisUsd` | What the held tokens cost, CASH base units. |
| `markPrice` | Current value per token from the live quote. May be null. |
| `marketValueUsd` | `size * markPrice`. May be null. |
| `unrealizedPnlUsd`, `unrealizedPnlPercent` | Value minus cost. May be null. |
| `status` | Market status. |

A position in a market that has been determined (result known, not yet finalized) still appears. Once the market finalizes it counts as closed and drops out.

## Activity

`GET /api/v1/activity?wallet=<pubkey>`. Rows are newest first by default.

| Param | Notes |
|---|---|
| `limit` | 1 to 250, default 100. |
| `cursor` | Opaque to you; take it from the previous page. |
| `marketTicker` or `eventTicker` | Narrow to one market or event. |
| `sortBy` | `blockTimestamp` (default), `inputAmount`, or `outputAmount`. |

| Row field | Meaning |
|---|---|
| `kind` | `swap`, `redeem`, or `burn`. |
| `side` | `buy_yes`, `buy_no`, `sell_yes`, `sell_no`, `redeem_yes`, `redeem_no`, `burn_yes`, `burn_no`. |
| `blockTimestamp`, `timestamp` | Unix seconds, and the same moment as ISO. |
| `outcomeAmount`, `totalUsd` | Tokens moved and CASH moved, base units. |
| `price` | Per-token price of this row. A burn row has price `0`. |
| `avgEntryPrice` | Average cost at the time. Can be null on a redeem. |
| `realizedPnlUsd` | Set on sells, redeems, and burns. Absent or null on buys. |
| `isAutoRedeem` | Present on redeems: true when the redemption was automatic. |
| `receiver` | Present on some rows: wallet that received the proceeds. |

Treat every field except `kind`, `side`, `blockTimestamp`, and the amounts as optional. Buy-only history omits the closing fields.

Realized P&L is the sum of `realizedPnlUsd` over sells, redeems, and burns. A burn of a losing token realizes the loss and removes the position.

## Common Questions

| The user asks | Do |
|---|---|
| "What do I own?" | `/positions`, table of market, outcome, shares, cost, value, unrealized. |
| "Am I up or down?" | Sum `unrealizedPnlUsd` over rows with a mark, and `realizedPnlUsd` over closing rows. Show both, with the count of rows each covers, and say if most traded markets have no closing row. |
| "What did I trade?" | `/activity`, newest first, one line per row. |
| "How did I do on this event?" | `/activity?eventTicker=` and `/positions?eventTicker=`. |
| "What can I redeem?" | Redemption is automatic by default: winning tokens are redeemed for CASH with no action, and appear as `redeem` rows with `isAutoRedeem` true. An integration can opt out of auto-redeem. For a held token in a finalized market that was not redeemed, hand off to world-trading. |
| "Best and worst trades?" | Sort closing rows by `realizedPnlUsd`. If there are none, say so. |
| "Largest position?" | By `marketValueUsd`, or `costBasisUsd` when there is no mark. Say which. |

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Empty list for a wallet that trades | Typo in `wallet` (returns 200, not 400). | Validate the base58 address first and ask for a corrected one. |
| Realized total is 0 | No closing rows: only buys, or markets settled while held. | Report "no closed trades" and show unrealized only. |
| `400` | Missing `wallet`, both `marketTicker` and `eventTicker`, or `includeRelated` without `eventTicker`. | Fix the params. |
| `403` | Python default user agent, or a browser call. | Use curl or a backend. |
| Totals look wrong | Rows with no mark counted as zero, or base units shown as dollars. | Skip null marks, divide by `1_000_000`. |
| A closed position is missing | It left `/positions` on close. | Read it from `/activity`. |
| Ledger stops short | Only the first page was read. | Follow the cursor to the end. |

## Sibling Skills

- **world-market-scanner**: find markets to buy.
- **world-charts**: price history for a market the wallet holds.
- **world-trading**: sell, redeem, or buy more.
- **world-live-data**: streaming prices and scores.

## References

- Track positions recipe: https://docs.world.xyz/recipes/track-positions
- Trade history recipe: https://docs.world.xyz/recipes/trade-history
