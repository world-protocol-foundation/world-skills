---
name: world-portfolio
description: Snapshot a wallet's current World prediction-market holdings. Use when the user asks "what do I hold", "show my positions", "what's redeemable", or "mark my outcome tokens to market". Routes deeper cost-basis P&L to world-pnl, live prices to world-market-data, and selling/redeeming to world-trading.
compatibility: Requires network access and a World API key (x-api-key header). The primary path (GET /positions) needs only a wallet public key; the raw-mints fallback additionally needs a Solana RPC and @solana/web3.js + @solana/spl-token.
metadata:
  version: 0.2.0
  author: World
---

# world-portfolio

## Overview

World is a Solana-native prediction-market protocol. This skill is a **read-only** snapshot of a wallet's current PM holdings. The primary path is one call to `GET /positions`, which returns every open position already marked to market with unrealized P&L. A raw-mints fallback covers the case where you hold token addresses but not a wallet.

## Environment

| Variable | Value |
|---|---|
| `WORLD_PREDICTION_MARKETS_API_URL` | `https://api.world.xyz` |
| `WORLD_API_KEY` | **Required.** Sent as the `x-api-key` header on every request. Request one at https://docs.world.xyz/api-access/api-keys |
| `RPC_URL` | Solana RPC endpoint — only for the raw-mints fallback |
| `SOLANA_PRIVATE_KEY` | base58 private key — only if deriving the wallet pubkey locally |

**CASH mint:** `CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH` (6 decimals — the settlement stablecoin). Outcome mints are **Token-2022**; the fallback path must pass `TOKEN_2022_PROGRAM_ID` explicitly to every `@solana/spl-token` helper (the default classic `TOKEN_PROGRAM_ID` silently targets the wrong program).

## Snapshot a Wallet — `GET /positions`

One call returns the wallet's open positions, each with market, side, size, average entry, current mark, value, and unrealized P&L. Read-only: it takes a public key, never a private key.

```typescript
const API_BASE = process.env.WORLD_PREDICTION_MARKETS_API_URL;
const headers = { "x-api-key": process.env.WORLD_API_KEY! };
const DECIMALS = 1_000_000; // CASH and outcome tokens are both 6 decimals

const params = new URLSearchParams({ wallet /* user pubkey */ });
const { positions } = await fetch(`${API_BASE}/api/v1/positions?${params}`, { headers }).then((r) => r.json());

for (const p of positions) {
  const size = Number(p.size) / DECIMALS;
  const value = p.marketValueUsd == null ? "n/a" : (Number(p.marketValueUsd) / DECIMALS).toFixed(2);
  console.log(`${p.marketTicker}  ${p.outcome.toUpperCase()}  size=${size}  value=${value}  pnl%=${p.unrealizedPnlPercent ?? "n/a"}  status=${p.status}`);
}
```

Each position carries `marketTicker` / `eventTicker`, `outcome` (`yes`/`no`), `size`, `avgEntryPrice`, `markPrice`, `costBasisUsd`, `marketValueUsd`, `unrealizedPnlUsd`, `unrealizedPnlPercent`, `status`, and display fields (`marketTitle`, `shortTitle`, `imageUrl`).

- **Units:** `size` and every `*Usd` field are base units (6 decimals; divide by 1,000,000). `avgEntryPrice` and `markPrice` are prices in `[0, 1]`.
- **Marking:** value and P&L are already computed (mark = midpoint of top-of-book; average-cost basis) — no separate mark step. `markPrice` and the value/P&L fields are `null` when there's no live quote.
- **Filter:** pass `marketTicker` or `eventTicker` alongside `wallet` to scope to one market or event.
- **Scope:** open positions in Active, Inactive, and Determined markets; finalized markets are treated as closed.

## Surface Redeemable Winners

`GET /positions` reports each position's market `status` but not its redemption state. To find redeemable winners (a determined market whose payout hasn't been claimed), read the market's account map:

```typescript
const CASH_MINT = "CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH";
const m = await fetch(`${API_BASE}/api/v1/market/${p.marketTicker}`, { headers }).then((r) => r.json());
const acct = m.accounts?.[CASH_MINT];
const redeemable = p.status === "determined" && acct?.redemptionStatus === "open";
```

Auto-redemption is on by default, so winners usually settle to the wallet's CASH ATA automatically. Surface redeemable markets for wallets that opted out or want a manual flow, and pass them to `world-trading` to execute.

## Fallback: Classify Raw Mints — `filter_outcome_mints`

When you start from token addresses rather than a wallet (for example, mints pulled from an arbitrary source), map them to World markets with `filter_outcome_mints`. Read the wallet's Token-2022 + SPL accounts via RPC (`getTokenAccountsByOwner` with `unpackAccount`, both program IDs), collect the non-zero mints, then:

```typescript
const { markets } = await fetch(`${API_BASE}/api/v1/filter_outcome_mints`, {
  method: "POST",
  headers: { ...headers, "Content-Type": "application/json" },
  body: JSON.stringify({ addresses: heldMints }), // up to 200 per call; chunk if more
}).then((r) => r.json());

// Each market's accounts[CASH_MINT].yesMint / .noMint tells you which side a held mint is.
```

The response returns full market objects for the mints that are World outcome tokens (others dropped). Use this only when `/positions` doesn't fit; for a wallet snapshot, prefer `/positions`. For a **single** mint, `GET /api/v1/market/by-mint/{mint}` returns just that market.

## Asks Before Building

1. **Wallet pubkey** — target wallet address (or derive from `SOLANA_PRIVATE_KEY`).
2. **API key** — `WORLD_API_KEY` is required; request one at https://docs.world.xyz/api-access/api-keys
3. **Goal** — snapshot, redeemable winners, or a raw-mints classification?

## Boundary

Snapshot and basic unrealized P&L (straight from `/positions`) live here. Deeper analysis — realized gains, FIFO/LIFO cost-basis methods, and full trade-tape reconstruction — lives in `world-pnl`. (Settled positions redeem automatically, and their emptied accounts are closed with rent returned to the owner, no cleanup step needed.)

## Troubleshooting

See the [World FAQs](https://docs.world.xyz/api/troubleshooting/faqs).

- **A market shows a scalar payout** — `scalarOutcomePct` is set; both YES and NO redeem proportionally.
- **`429` rate limit** — back off and retry, and ensure a valid `WORLD_API_KEY` is set.

## Sibling Skills

| Need | Skill |
|---|---|
| Realized / unrealized P&L with cost-basis methods | `world-pnl` |
| Live prices, orderbook, candlesticks | `world-market-data` |
| Sell or buy outcome tokens | `world-trading` |

## References

- Recipe: [Track Positions](https://docs.world.xyz/recipes/track-positions)
- API: [Positions](https://docs.world.xyz/api/portfolio/positions), [filter_outcome_mints](https://docs.world.xyz/api/markets/filter-outcome-mints)
- Concepts: [Auto Redemption](https://docs.world.xyz/concepts/auto-redemption)
- Full field-level reference: World docs MCP (`https://docs.world.xyz/mcp`)
