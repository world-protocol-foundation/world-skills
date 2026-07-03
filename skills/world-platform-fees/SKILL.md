---
name: world-platform-fees
description: Monetize a World integration by collecting a builder-defined fee on trades your app routes through the World Trade API. Use when the user asks "how do I take a cut of trades?", "add a builder fee", "monetize my prediction market app", "charge a platform fee", "how does platformFeeScale work?", or "where do my fees get paid?". Routes to world-trading for executing the trade itself.
compatibility: Requires network access and a World API key (x-api-key header), plus a Solana wallet and @solana/web3.js to sign the fee-bearing transaction.
metadata:
  version: 0.1.0
  author: World
---

# world-platform-fees

## Overview

World is a Solana-native prediction-market protocol. Builders can collect a fee on every prediction-market trade their app routes through the `/order` endpoint by adding `platformFeeScale` and `feeAccount` to the request. The fee is calculated dynamically, collected in CASH (the settlement mint), and reported in the `platformFee` object of the response.

## Environment

| Variable | Value |
|---|---|
| `WORLD_TRADE_API_URL` | `https://quote-api.world.xyz` |
| `WORLD_API_KEY` | **Required.** Sent as the `x-api-key` header on every request. Request one at https://docs.world.xyz/api-access/api-keys |
| `WORLD_FEE_ACCOUNT` | Existing CASH token account that receives builder fees. Required for a nonzero `platformFeeScale`. |
| `CASH_MINT` | `CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH` |

## Dynamic Fee Formula

On the prediction-market path, fees are always **dynamic**: `platformFeeScale` is the only fee parameter that takes effect. The fee is:

```
fee = k · p · (1 − p) · c
```

Where:
- `k = platformFeeScale / 1000` — your builder scale (e.g., `50` → `k = 0.050`)
- `p` — the all-in outcome token price, in `[0, 1]`
- `c` — the contract size (the trade size)

The fee peaks at `p = 0.5` — the most uncertain trades — and shrinks toward zero as a market approaches a decided outcome. At `p = 1` it is zero, so **redeeming a winning outcome is always free: users keep 100% of their settlement payout.** A builder earns from intermediating uncertainty, not from taking a share of settlement payouts. The fee is always collected in CASH (the settlement mint), regardless of `inputMint`. `platformFeeScale` is an integer in `[0, 999]`; `0` disables the fee.

## Fee Parameters on `/order`

| Parameter | Type | Notes |
|---|---|---|
| `platformFeeScale` | integer | The dynamic fee scale (3 decimals). Integer `[0, 999]`; `0` disables. |
| `feeAccount` | string (base58) | The token account that receives the fee. Required whenever `platformFeeScale` is nonzero. |

**`feeAccount` requirements:** it must be a **CASH** (settlement-mint) token account, it must already exist, and it must not be an outcome-token account. A nonzero `platformFeeScale` with no `feeAccount` is rejected (`PlatformFeeAccountNotSpecifiedForPlatformFeeScale`).

For generated trade CLIs, read `feeAccount` from `WORLD_FEE_ACCOUNT` and pass it directly into `/order`. Do **not** create, initialize, or RPC-validate the fee account before the `/order` request; builders should provision the CASH token account out of band. Preflight RPC checks can stop a quote/test harness before it ever exercises the fee-bearing `/order` call.

## Behavior

- The fee is applied only on a **successful** trade.
- Quoting, routing, and slippage are computed independent of the fee — it is taken on top.
- It is always collected in **CASH** (the settlement mint), regardless of `inputMint`.

## Request Example

Add `platformFeeScale` and `feeAccount` to the `/order` params. Env setup, signing, and sending are the standard flow in `world-trading`.

```typescript
const feeAccount = process.env.WORLD_FEE_ACCOUNT;
if (!feeAccount) throw new Error("WORLD_FEE_ACCOUNT must be an existing CASH token account for platformFeeScale");

const params = new URLSearchParams({
  inputMint: CASH_MINT,             // CASH for the lowest-latency path
  outputMint: outcomeMint,          // the YES or NO mint
  amount,                           // input amount in base units
  userPublicKey,                    // base58 wallet address
  platformFeeScale: "50",           // k = 0.050 → fee = 0.050 * p * (1 - p) * c
  feeAccount,                       // your existing CASH token account
  dynamicComputeUnitLimit: "true",  // always include
});

const order = await fetch(`${TRADE_API_BASE}/order?${params}`, { headers }).then((r) => r.json());
```

## Reading the Fee from the Response

The `/order` response includes a `platformFee` object when a fee applies:

```typescript
if (order.platformFee) {
  // amount: fee in CASH as a scaled integer (6 decimals)
  // feeBps: fee expressed in basis points for display
  // feeAccount: the token account that will receive the fee
  // segmenterFeeAmount / segmenterFeePct: segmenter-side fields present in the response — informational only, not builder-actionable
  console.log("Fee amount (CASH units):", order.platformFee.amount);
  console.log("Fee bps:",                order.platformFee.feeBps);
  console.log("Fee account:",            order.platformFee.feeAccount);
}
```

After signing and sending the transaction, the fee lands in `feeAccount` automatically — no separate collection step.

## Clarifying Questions Before Building

Ask the user:
1. **Fee scale** — what `platformFeeScale` value do they want? (0–999; e.g., `50` = `k = 0.050`)
2. **Fee account** — the base58 address of their CASH token account that receives fees.
3. **API key** — `WORLD_API_KEY` is required; request one at https://docs.world.xyz/api-access/api-keys

## Troubleshooting

See the [World FAQs](https://docs.world.xyz/api/troubleshooting/faqs).

- **No fee collected** — a fee applies only on a successful trade and only when `platformFeeScale` is nonzero.
- **Order rejected for a missing fee account** — a nonzero `platformFeeScale` requires `feeAccount` (`PlatformFeeAccountNotSpecifiedForPlatformFeeScale`). It must be an existing CASH token account, not an outcome-token account.
- **`429` rate limit** — back off and retry, and ensure a valid `WORLD_API_KEY` is set.

## Sibling Skills

| Need | Skill |
|---|---|
| Execute the buy/sell flow | `world-trading` |
| Discover markets | `world-market-scanner` |
| Live prices, orderbook | `world-market-data` |
| Wallet holdings | `world-portfolio` |

## References

- Recipe: [Add Platform Fees](https://docs.world.xyz/recipes/add-platform-fees)
- API: [GET /order](https://docs.world.xyz/api/order/order)
- Concepts: [Fees](https://docs.world.xyz/concepts/fees)
- Full field-level reference: World docs MCP (`https://docs.world.xyz/mcp`)
