---
name: world-account-maintenance
description: Reclaim the SOL rent locked in a wallet's emptied World outcome-token accounts after markets settle. Use when the user asks to "reclaim rent", "close empty token accounts", "recover SOL from settled markets", or "clean up outcome ATAs". Routes to world-portfolio to view holdings and world-trading to sell a position that still has value.
compatibility: Requires a Solana RPC and @solana/web3.js + @solana/spl-token to read and close token accounts, plus a World API key (x-api-key header) to classify outcome mints.
metadata:
  version: 0.1.0
  author: World
---

# world-account-maintenance

## Overview

World is a Solana-native prediction-market protocol. This skill recovers the SOL rent locked in a wallet's **emptied** outcome-token accounts after their markets settle. Each outcome ATA holds ~2,074,080 lamports of rent. Auto-redemption zeroes the balance when a market resolves but leaves the account open, so the rent stays parked until the account is explicitly closed.

## Environment

| Variable | Value |
|---|---|
| `WORLD_PREDICTION_MARKETS_API_URL` | `https://api.world.xyz/` |
| `WORLD_API_KEY` | **Required.** Sent as the `x-api-key` header on every request. Request one at https://docs.world.xyz/api-access/api-keys |
| `RPC_URL` | your Solana RPC endpoint |
| `SOLANA_PRIVATE_KEY` | base58-encoded private key |

Outcome mints are **Token-2022** (`TOKEN_2022_PROGRAM_ID`). Pass this program ID to every `@solana/spl-token` helper — the default classic `TOKEN_PROGRAM_ID` silently targets the wrong program.

## When It's Safe to Close

Close an outcome ATA only when **all three** hold:

1. The market is settled — `status` is `finalized` or `determined`.
2. The ATA balance is `0` (post auto-redemption).
3. The ATA's `closeAuthority` is `null`, so the owner can close it.

A non-zero balance means the position still has value — sell it via `world-trading`, or hold it to resolution.

> **⚠️ Never burn an unsettled outcome token to force an account closed.** Burning is irreversible: the tokens — and the **entire payout they would have earned at settlement** — are **gone permanently and cannot be recovered**. The rent you'd reclaim (~0.002 SOL) is trivial next to a position that could settle at `1.0`. Closing is **only** for accounts that are already empty (`balance == 0`) because the market settled and paid out. If there's any balance, sell or hold it — do not destroy it to reclaim rent.

## Step 1 — Find Closeable Outcome ATAs

Read the wallet's Token-2022 accounts (including zero-balance ones), classify which mints are World outcome mints in settled markets via `filter_outcome_mints`, then keep only the closeable ones.

```typescript
import { TOKEN_2022_PROGRAM_ID, createCloseAccountInstruction, unpackAccount } from "@solana/spl-token";
import { Connection, Keypair, Transaction } from "@solana/web3.js";
import bs58 from "bs58";

const API_BASE = process.env.WORLD_PREDICTION_MARKETS_API_URL;
const API_KEY = process.env.WORLD_API_KEY;
const headers: HeadersInit = { "Content-Type": "application/json" };
if (API_KEY) headers["x-api-key"] = API_KEY;

const connection = new Connection(process.env.RPC_URL!, "confirmed");
const wallet = Keypair.fromSecretKey(bs58.decode(process.env.SOLANA_PRIVATE_KEY!));

// 1. All Token-2022 accounts the wallet owns — include zero-balance ones; those are what you close.
const { value: t22 } = await connection.getTokenAccountsByOwner(
  wallet.publicKey,
  { programId: TOKEN_2022_PROGRAM_ID }
);
const parsed = t22.map(({ pubkey, account }) => ({
  address: pubkey,
  account: unpackAccount(pubkey, account, TOKEN_2022_PROGRAM_ID),
}));

// 2. Classify: which mints are World outcome mints, and which of those markets have settled.
const mints = parsed.map((p) => p.account.mint.toBase58());
const { markets } = await fetch(`${API_BASE}/api/v1/filter_outcome_mints`, {
  method: "POST",
  headers,
  body: JSON.stringify({ addresses: mints }),
}).then((r) => r.json());

const settledMints = new Set<string>();
for (const m of markets ?? []) {
  if (m.status !== "finalized" && m.status !== "determined") continue;
  for (const acct of Object.values(m.accounts) as any[]) {
    settledMints.add(acct.yesMint);
    settledMints.add(acct.noMint);
  }
}

// 3. Closeable = settled outcome mint + zero balance + null closeAuthority.
const closeable = parsed.filter(({ account }) =>
  settledMints.has(account.mint.toBase58()) &&
  account.amount === 0n &&
  account.closeAuthority === null
);
```

## Step 2 — Batch Close and Reclaim

Roughly 15 closes fit per transaction without address lookup tables; more with ALTs.

```typescript
const CLOSES_PER_TX = 15;

for (let i = 0; i < closeable.length; i += CLOSES_PER_TX) {
  const tx = new Transaction();
  for (const { address } of closeable.slice(i, i + CLOSES_PER_TX)) {
    tx.add(
      createCloseAccountInstruction(
        address,
        wallet.publicKey,       // rent recipient
        wallet.publicKey,       // close authority (the owner)
        [],
        TOKEN_2022_PROGRAM_ID,  // required: outcome ATAs are Token-2022
      )
    );
  }
  tx.recentBlockhash = (await connection.getLatestBlockhash()).blockhash;
  tx.feePayer = wallet.publicKey;
  tx.sign(wallet);
  const sig = await connection.sendRawTransaction(tx.serialize());
  await connection.confirmTransaction(sig);
}
```

## Recovery Math

Per ATA, in a batch of 15:

| | Lamports |
|---|---|
| Rent reclaimed | 2,074,080 |
| Tx fee share | ~334 |
| Net | ~2,073,750 |

## Pitfalls

- **Wrong token program.** Outcome ATAs are Token-2022 — pass `TOKEN_2022_PROGRAM_ID` to every helper. The classic `TOKEN_PROGRAM_ID` silently targets the wrong program.
- **Closing non-PM Token-2022 accounts.** A wallet may hold other Token-2022 tokens. Always filter through `filter_outcome_mints` first so you only close recognized World outcome mints.
- **Closing a position that still has value.** Outcome tokens are worth real money until their market settles. Gate on settled `status` + zero balance; sell anything with a balance via `world-trading` instead.
- **`outcomeAccountRentRecipient` on `/order` does not auto-close.** That parameter only chooses where rent goes when a close eventually runs; the close instruction still has to be submitted here.

## Troubleshooting

See the [World FAQs](https://docs.world.xyz/api/troubleshooting/faqs).

- **`CloseAccount` fails on an outcome ATA** — outcome mints are Token-2022; pass `TOKEN_2022_PROGRAM_ID`, not the classic `TOKEN_PROGRAM_ID`.
- **Rent still parked after a win** — auto-redemption zeroes the balance but leaves the account open; closing it here reclaims the ~2,074,080 lamports.
- **An account won't close** — confirm the three close criteria: settled market, zero balance, `closeAuthority === null`.
- **`429` rate limit** — back off and retry, and ensure a valid `WORLD_API_KEY` is set.

## Sibling Skills

| Need | Skill |
|---|---|
| View holdings, redeemable winners | `world-portfolio` |
| Sell a position that still has value | `world-trading` |

## References

- Recipe: [Reclaim Rent from Outcome Token Accounts](https://docs.world.xyz/recipes/close-outcome-token-accounts)
- API: [filter_outcome_mints](https://docs.world.xyz/api/markets/filter-outcome-mints)
- Concepts: [Auto Redemption](https://docs.world.xyz/concepts/auto-redemption)
- Full field-level reference: World docs MCP (`https://docs.world.xyz/mcp`)
