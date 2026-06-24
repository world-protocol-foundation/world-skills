---
name: world-portfolio
description: Snapshot a wallet's current World prediction-market holdings. Use when the user asks "what do I hold", "show my positions", "what's redeemable", or "mark my outcome tokens to market". Routes realized/unrealized P&L to world-pnl, live prices to world-market-data, selling/redeeming to world-trading, and rent reclamation to world-account-maintenance.
compatibility: Requires network access and a World API key (x-api-key header), plus a Solana RPC and @solana/web3.js + @solana/spl-token to read the wallet's token accounts.
metadata:
  version: 0.1.0
  author: World
---

# world-portfolio

## Overview

World is a Solana-native prediction-market protocol. This skill is a **read-only** snapshot of a wallet's current PM holdings: identify which token accounts are outcome mints, map each to market + side, optionally mark them to current prices, and surface redeemable winners.

## Environment

| Variable | Value |
|---|---|
| `WORLD_PREDICTION_MARKETS_API_URL` | `https://api.world.xyz/` |
| `WORLD_API_KEY` | **Required.** Sent as the `x-api-key` header on every request. Request one at https://docs.world.xyz/api-access/api-keys |
| `RPC_URL` | your Solana RPC endpoint |
| `SOLANA_PRIVATE_KEY` | base58-encoded private key |

**CASH mint:** `CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH` (6 decimals — the settlement stablecoin).

Outcome mints are **Token-2022** (`TOKEN_2022_PROGRAM_ID`). Pass this program ID explicitly to every `@solana/spl-token` helper — the default classic `TOKEN_PROGRAM_ID` silently targets the wrong program.

## Step 1 — Read Wallet Token Accounts

Fetch both SPL and Token-2022 accounts, then union the non-zero mints:

```typescript
import { TOKEN_2022_PROGRAM_ID, TOKEN_PROGRAM_ID, unpackAccount } from "@solana/spl-token";
import { Connection, PublicKey } from "@solana/web3.js";

const connection = new Connection(process.env.RPC_URL!, "confirmed");
const wallet = new PublicKey(/* user pubkey */);

const [splAccounts, t22Accounts] = await Promise.all([
  connection.getTokenAccountsByOwner(wallet, { programId: TOKEN_PROGRAM_ID }),
  connection.getTokenAccountsByOwner(wallet, { programId: TOKEN_2022_PROGRAM_ID }),
]);

// Use raw unpackAccount — RPC jsonParsed falls back to base64 for Token-2022,
// breaking the parsed-response validator.
const allMints = [
  ...splAccounts.value.map(({ pubkey, account }) =>
    unpackAccount(pubkey, account, TOKEN_PROGRAM_ID)),
  ...t22Accounts.value.map(({ pubkey, account }) =>
    unpackAccount(pubkey, account, TOKEN_2022_PROGRAM_ID)),
]
  .filter((a) => a.amount > 0n)
  .map((a) => a.mint.toBase58());
```

## Step 2 — Classify via `filter_outcome_mints`

POST up to 200 addresses at once. The API returns only those that are World outcome mints, each with full market metadata.

```typescript
const CASH_MINT = "CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH";
const API_BASE = process.env.WORLD_PREDICTION_MARKETS_API_URL;
const API_KEY = process.env.WORLD_API_KEY;
const headers: HeadersInit = { "Content-Type": "application/json" };
if (API_KEY) headers["x-api-key"] = API_KEY;

const { markets } = await fetch(`${API_BASE}/api/v1/filter_outcome_mints`, {
  method: "POST",
  headers,
  body: JSON.stringify({ addresses: allMints }),
}).then((r) => r.json());

// Map each market to the wallet's side (YES or NO)
for (const market of markets ?? []) {
  const acct = market.accounts?.[CASH_MINT];
  const side = allMints.includes(acct?.yesMint) ? "YES"
             : allMints.includes(acct?.noMint)  ? "NO"
             : "UNKNOWN";
  console.log(`${market.ticker}  side=${side}  status=${market.status}`);
}
```

`market.accounts` is a map keyed by settlement mint. For CASH-settled markets the key is the CASH mint. Each value is a `MarketAccountInfo` with `yesMint`, `noMint`, and `redemptionStatus`.

If the wallet holds more than 200 mints, chunk `allMints` into batches of ≤200 and concatenate results.

## Step 3 — Mark to Current Price (Unrealized Value)

The market object returned by `filter_outcome_mints` includes snapshot prices (`yesBid`, `yesAsk`, `noBid`, `noAsk` as probability strings in `[0, 1]`). Use the relevant bid as an approximate mark:

```typescript
const priceBid = side === "YES" ? Number(market.yesBid) : Number(market.noBid);
// Outcome mints have 6 decimals — divide raw bigint balance by 1_000_000 before multiplying by price.
// priceBid is a probability in [0, 1]; notionalCash is denominated in CASH.
const notionalCash = (Number(balance) / 1_000_000) * priceBid;
```

For a tighter mark, fetch the live orderbook: `GET /api/v1/market/{ticker}/orderbook`. See `world-market-data` for orderbook details.

## Step 4 — Surface Redeemable Winners

Auto-redemption is on by default: when a market resolves, the winning payout lands in the wallet's CASH ATA automatically. Surface markets that are redeemable for wallets that have opted out or want a manual flow:

```typescript
const redeemable = (markets ?? []).filter((m) => {
  const acct = m.accounts?.[CASH_MINT];
  return (m.status === "determined" || m.status === "finalized")
      && acct?.redemptionStatus === "open";
});
```

Pass redeemable markets to `world-trading` to execute the redemption call.

## Asks Before Building

1. **Wallet pubkey** — target wallet address (or derive from `SOLANA_PRIVATE_KEY`).
2. **API key** — `WORLD_API_KEY` is required; request one at https://docs.world.xyz/api-access/api-keys
3. **Goal** — snapshot only, mark-to-market, or surface redeemable?

## Boundary

This skill is the current-state snapshot (read-only). Deep realized/unrealized P&L with cost basis lives in `world-pnl`; closing empty accounts to reclaim rent lives in `world-account-maintenance`.

## Troubleshooting

See the [World FAQs](https://docs.world.xyz/api/troubleshooting/faqs).

- **A market shows both sides redeemable** — that's a scalar outcome (`scalarOutcomePct` is set); both YES and NO redeem proportionally.
- **`429` rate limit** — back off and retry, and ensure a valid `WORLD_API_KEY` is set.

## Sibling Skills

| Need | Skill |
|---|---|
| Realized / unrealized P&L with cost basis | `world-pnl` |
| Live prices, orderbook, candlesticks | `world-market-data` |
| Sell or buy outcome tokens | `world-trading` |
| Reclaim rent / close empty accounts | `world-account-maintenance` |

## References

- Recipe: [Track Positions](https://docs.world.xyz/recipes/track-positions)
- API: [filter_outcome_mints](https://docs.world.xyz/api/markets/filter-outcome-mints)
- Concepts: [Auto Redemption](https://docs.world.xyz/concepts/auto-redemption)
- Full field-level reference: World docs MCP (`https://docs.world.xyz/mcp`)
