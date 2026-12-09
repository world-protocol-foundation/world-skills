---
name: world-trading
description: Execute a trade on a World prediction market — buy, sell, exit, or redeem — once the market and side are known. Use for "buy YES on <market>", "put 5 CASH on NO", "sell my position", "exit this trade". Takes an outcome mint (or a market ticker to resolve) and runs /order → sign → submit to Lander → confirm. If the market or side still has to be *chosen* — "buy the favorite", "find a market about X and buy into it" — select it with world-market-scanner first, then come here to execute. Also covers charging a platform fee on trades, for builders who want to monetize. (Prices, orderbook, and history: world-charts; holdings and P&L: world-portfolio.)
compatibility: Requires network access, a World API key (x-api-key header), a Solana RPC endpoint, and a signer that can decode and sign a Solana v1 transaction, in any language. The TypeScript reference snippets use @solana/kit (and @solana-program/token-2022 for manual redemption).
metadata:
  version: 0.1.0
  author: World
---

# world-trading

## Overview

World is a Solana-native, self-custodial prediction market. Every trade is one call to `GET /order` on the Order API, which returns a quote and a base64 transaction. Sign it with the user's wallet, submit it to Lander, and confirm it on your own RPC. A buy and a sell use the same endpoint with the mints swapped.

```
/order (quote + transaction) → sign → submit to Lander → confirm on your own RPC
```

This skill executes a trade on a market that is already chosen. It does not pick markets.

Most users buy outcome tokens and hold them until the market resolves. Winning tokens then settle automatically (see [Redemption](#redemption)), so there is no sell or redeem step to build. Some users trade the price instead, buying and selling before the market resolves. Sell only when the user asks to exit early, with words like "sell", "exit", or "take profit". "Sell", "exit", "cash out", and "redeem" all end in the same `/order` call: outcome token in, CASH out. Before the market resolves, that needs a bid. After it resolves, the payout normally arrives on its own (see [Redemption](#redemption)); redeem by hand only if the wallet still holds the tokens.

## Build Checklist

1. **Ask the user: "Do you want to monetize these trades with a platform fee?"** If yes, follow [Platform Fees](#platform-fees) and pass `platformFeeScale` and `feeAccount` on every `/order` call. If no, pass neither.
2. **Check the market is `active`.** Only `status: "active"` accepts trades. A market with no live quotes returns `status: "inactive"` and has no routes until liquidity returns.
3. **Buy with CASH.** Set `inputMint` to CASH (`CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH`), the settlement mint, and `outputMint` to the market's YES or NO mint. CASH is the lowest-latency path. Any other SPL token works as input, routed through CASH, at about 50ms extra.
4. **Read the mints from the market**, at `market.accounts[CASH_MINT].yesMint` or `.noMint`. Never guess a mint.
5. **Pass amounts as scaled integer strings.** CASH and outcome tokens have 6 decimals (`0.1 CASH` is `"100000"`). SOL has 9.
6. **Send `x-api-key` on every request**, including to Lander.
7. **Set `dynamicComputeUnitLimit=true` on every `/order` call.**
8. **Set `transactionVersion=v1` on every `/order` call**, unless the signer cannot produce a v1 signature (a browser wallet may support only `v0`, which is the default). Sign it without filling the empty signature slot that Lander adds (kit: `partiallySignTransaction`). Lander accepts either version. For a browser app with a connected wallet, use world-browser-trading.
9. **Submit to Lander with `skipPreflight: true`**, then **confirm on your own RPC**. Lander implements `sendTransaction` only.

## Services and Credentials

| Service | URL |
|---|---|
| Metadata API (markets, positions) | `https://api.world.xyz` |
| Order API (`/order`) | `https://quote-api.world.xyz` |
| Lander (submit transactions) | `https://lander.world.xyz` |

A trade needs three things from your app:
- **A World API key**, sent as `x-api-key` on every request. Request one at https://docs.world.xyz/api-access/api-keys
- **A Solana RPC endpoint** for reads and confirmation.
- **A signer for the user's wallet** that can sign the transaction bytes. A private key, a secrets manager, a hardware wallet, or a custody service all work. Where the key comes from is up to your app.

## What Any Implementation Must Do

These steps are the same in every language:

1. **Request the order.** `GET /order` on the Order API with `userPublicKey`, `inputMint`, `outputMint`, `amount`, `dynamicComputeUnitLimit=true`, and `transactionVersion=v1`. Send `x-api-key`.
2. **Decode `order.transaction`.** It is base64. A v1 transaction uses a different binary encoding from v0, so decode it with a library that supports v1.
3. **Sign it as `userPublicKey`**, and leave the other signature slot empty. Lander adds that signature, so a check that every signature is present fails.
4. **Submit it to Lander** with the standard JSON-RPC `sendTransaction` method, the transaction as base64, and `skipPreflight: true`:

   ```json
   {
     "jsonrpc": "2.0",
     "id": 1,
     "method": "sendTransaction",
     "params": ["<base64 signed transaction>", { "encoding": "base64", "skipPreflight": true, "maxRetries": 2 }]
   }
   ```

   The response's `result` is the signature.
5. **Confirm on your own RPC.** Poll `getSignatureStatuses` until the status is `confirmed` or `finalized`. Fail if `err` is set. Treat the transaction as expired once `getBlockHeight` passes `order.lastValidBlockHeight`.

## TypeScript Reference

The TypeScript snippets below use `@solana/kit` and are one script. The imports, constants, `headers`, `lander`, `rpc`, and `wallet` here carry through every later snippet, so each one shows only its own new code. `wallet` is a kit `KeyPairSigner`: `wallet.address` is the public key and `wallet.keyPair` is the key pair that signs.

This example loads a base58 private key and the other values from environment variables. `import 'dotenv/config'` reads `.env` from the current directory, and `node --env-file=<path>` loads one from another path. Any other way of supplying the same values works.

| Variable | Value |
|---|---|
| `WORLD_API_KEY` | Your World API key. |
| `SOLANA_PRIVATE_KEY` | base58-encoded private key. |
| `RPC_URL` | Your Solana RPC endpoint. |

```typescript
import 'dotenv/config';
import {
  createKeyPairSignerFromBytes,
  createSolanaRpc,
  getBase58Encoder,
  getBase64Encoder,
  getBase64EncodedWireTransaction,
  getTransactionDecoder,
  partiallySignTransaction,
} from '@solana/kit';

const API_BASE = 'https://api.world.xyz';
const TRADE_API_BASE = 'https://quote-api.world.xyz';
const LANDER_URL = 'https://lander.world.xyz';
const CASH_MINT = 'CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH';

const API_KEY = process.env.WORLD_API_KEY;
if (!API_KEY) throw new Error('WORLD_API_KEY is required');
if (!process.env.SOLANA_PRIVATE_KEY) throw new Error('SOLANA_PRIVATE_KEY is required');
if (!process.env.RPC_URL) throw new Error('RPC_URL is required');

const headers: HeadersInit = { 'x-api-key': API_KEY };

// Lander submits transactions. Your own RPC reads onchain state and confirms.
const lander = createSolanaRpc(LANDER_URL, { headers: { 'x-api-key': API_KEY } });
const rpc = createSolanaRpc(process.env.RPC_URL);
const wallet = await createKeyPairSignerFromBytes(
  getBase58Encoder().encode(process.env.SOLANA_PRIVATE_KEY),
);
```

## Resolve the Outcome Mint

Given a market ticker, fetch the market, check it is tradable, and read its mints.

```typescript
// ticker: the chosen market's ticker, for example from world-market-scanner.
const market = await fetch(`${API_BASE}/api/v1/market/${ticker}`, { headers }).then((r) => r.json());
if (market.status !== 'active') throw new Error(`Market is ${market.status}, not tradable`);

const { yesMint, noMint } = market.accounts[CASH_MINT];
```

If you start from a mint, `GET /api/v1/market/by-mint/{mint}` returns the market (404 if it is not a World outcome mint).

## Buy

```typescript
const params = new URLSearchParams({
  userPublicKey: wallet.address,
  inputMint: CASH_MINT,
  outputMint: yesMint,            // or noMint
  amount: '100000',               // 0.1 CASH
  dynamicComputeUnitLimit: 'true',
  transactionVersion: 'v1',
});

const res = await fetch(`${TRADE_API_BASE}/order?${params}`, { headers });
const order = await res.json();
if (!res.ok) throw new Error(`Order failed (${res.status}): ${JSON.stringify(order)}`);

// order.transaction (base64, signed in Sign and Submit), order.lastValidBlockHeight,
// order.inAmount, order.outAmount, order.minOutAmount, order.slippageBps, order.priceImpactPct
```

`priceImpactPct` is a fraction in a string: `"0.01"` means 1%. Multiply by 100 to show a percent.

Leave out `userPublicKey` to get a quote with no transaction. The response has the amounts and price impact but no `transaction`, so it can be shown before a wallet is connected. Request the order again with `userPublicKey` when it is time to sign.

`outAmount` is the quoted output and `minOutAmount` is the floor. The fill can land below the quote, anywhere down to `minOutAmount`. To learn how many outcome tokens the wallet received, read the `size` from `GET /api/v1/positions` or the wallet's token account after the transaction confirms, and do not use `outAmount`.

To pay with another token, change only `inputMint` and `amount`, scaled to that token's decimals (native SOL is `So11111111111111111111111111111111111111112`, with 9). `/order` routes input → CASH → outcome token in a single transaction.

## Sell

Swap the mints. Set `inputMint` to the outcome mint, `outputMint` to CASH (or any SPL token), and `amount` to outcome-token units (6 decimals).

You can sell only while the market has a bid. A market with an ask and no bid returns `route_not_found`. `GET /api/v1/market/{ticker}/orderbook` returns `yes` and `no`, each with top-of-book `bid` and `ask` prices (a number, or `null` when that side has no quote). Both `yes` and `no` are `null` for a market with no live quote.

To exit a whole position, pass the wallet's full balance. `GET /api/v1/positions?wallet=<pubkey>&marketTicker=<ticker>` returns `{ positions: [...] }`, where each entry has `outcomeMint` and `size`, the net outcome tokens held in raw base units as a string. You can also read the balance from the wallet's outcome token account over RPC.

```typescript
const { positions } = await fetch(
  `${API_BASE}/api/v1/positions?wallet=${wallet.address}&marketTicker=${ticker}`,
  { headers },
).then((r) => r.json());
const positionSize = positions.find((p: any) => p.outcomeMint === yesMint)?.size;
if (!positionSize) throw new Error('No position to sell');

const params = new URLSearchParams({
  userPublicKey: wallet.address,
  inputMint: yesMint,
  outputMint: CASH_MINT,
  amount: positionSize,           // base-unit string; half of it is a partial sell
  dynamicComputeUnitLimit: 'true',
  transactionVersion: 'v1',
});

const res = await fetch(`${TRADE_API_BASE}/order?${params}`, { headers });
const order = await res.json();
if (!res.ok) throw new Error(`Order failed (${res.status}): ${JSON.stringify(order)}`);
```

Then sign and submit this `order` exactly as in [Sign and Submit](#sign-and-submit), using the same `wallet`, `lander`, and `rpc`.

## Sign and Submit

The TypeScript version of the steps in [What Any Implementation Must Do](#what-any-implementation-must-do): decode the order's transaction, sign it, submit it to Lander, then poll your own RPC until it confirms or `order.lastValidBlockHeight` passes.

```typescript
const transaction = getTransactionDecoder().decode(
  getBase64Encoder().encode(order.transaction),
);
const signed = await partiallySignTransaction([wallet.keyPair], transaction);

const signature = await lander
  .sendTransaction(getBase64EncodedWireTransaction(signed), {
    encoding: 'base64',
    skipPreflight: true,
    maxRetries: 2n,
  })
  .send();

let confirmed = false;
while (!confirmed) {
  const { value: [status] } = await rpc.getSignatureStatuses([signature]).send();
  if (status?.err) throw new Error(`Transaction failed: ${JSON.stringify(status.err, (_, v) => (typeof v === 'bigint' ? v.toString() : v))}`);

  if (status?.confirmationStatus === 'confirmed' || status?.confirmationStatus === 'finalized') {
    confirmed = true;
  } else if ((await rpc.getBlockHeight().send()) > BigInt(order.lastValidBlockHeight)) {
    throw new Error('Transaction expired before it landed');
  } else {
    await new Promise((resolve) => setTimeout(resolve, 1000));
  }
}
```

- **Sign with `partiallySignTransaction`** when you hold a kit keypair. The order's transaction names a signer you do not hold, and Lander adds that signature, so kit's `signTransaction` throws because that slot is empty. A browser wallet signs through its own Wallet Standard `solana:signTransaction` feature instead (see world-browser-trading).
- **Submit to Lander, not a public RPC.** Without Lander's signature the transaction never lands.
- **Set `skipPreflight: true`.** Preflight simulation runs against state that can change before the transaction lands.
- **Send Jito bundles to `https://lander.world.xyz/jito`** (`sendBundle`, up to five transactions per bundle, same API key). Set `forJitoBundle=true` on `/order` only when the order will go out in a bundle.

## v0 Fallback

v1 is recommended. Request `transactionVersion=v0` (the default) only when your signing library cannot produce a v1 signature. The submission flow above is unchanged.

`@solana/web3.js` 1.x cannot decode a v1 transaction and throws `Serialization of version 1 transaction messages is not supported`. Use `@solana/kit`, or request `v0`.

## Slippage and Price Impact

An order has a slippage cap and two price-impact limits. Pass these on `/order`:

| Parameter | What it does |
|---|---|
| `slippageBps` | Max slippage in basis points (`50` is 0.5%). One cap governs both legs. Omit it to use the server's default. |
| `priceImpactTolerancePct` | Rejects the order if the route's price impact, both legs, exceeds this percentage (`10` is 10%). The server picks a threshold if omitted. |
| `maxOutcomeAbsolutePriceImpact` | Max absolute move in the outcome price (a probability in `[0, 1]`) away from top of book, as a decimal string (`"0.01"` is one cent). Prediction-market leg only. A default applies if omitted. |

Both legs of a non-CASH-input trade settle in a single atomic transaction. If either leg fails, the whole order fails and the user keeps the original input.

## Platform Fees

A builder can take a fee on every trade its app routes. The Build Checklist asks the user up front whether they want one. If they do, add two parameters to the same `/order` request used in [Buy](#buy) and [Sell](#sell):

| Parameter | What to pass |
|---|---|
| `platformFeeScale` | An integer from `0` to `999` with three implied decimals: `50` means `k = 0.050`. `0` or omitted means no fee. |
| `feeAccount` | The CASH token account that receives the fee, usually the builder wallet's CASH associated token account. Required whenever the scale is nonzero. |

The fee is `k * p * (1 - p) * c`, where `p` is the outcome token's price in `[0, 1]` and `c` is the number of contracts. It is paid in CASH, in the same transaction as the trade, so there is no separate collection step. Treat the formula as an estimate: read the fee from the quote's `platformFee.amount`, and do not compute it yourself.

```typescript
const params = new URLSearchParams({
  // ...the same parameters as in Buy or Sell...
  platformFeeScale: '50',
  feeAccount: FEE_ACCOUNT,        // the builder's CASH token account, which must already exist
});
// order.platformFee is { amount, feeBps, mode } with amount in CASH base units, or null when no fee applies
```

What to know:

- **Buys and sells both carry the fee.** On a buy it comes out of the CASH the user spends (`mode: "inputMint"`): `inAmount` is the total spent, fee included, and the user receives fewer tokens. On a sell it comes out of the CASH the user receives (`mode: "outputMint"`): `outAmount` is already net of the fee. `feeBps` is the fee as a share of the amount before the fee: the `inAmount` on a buy, and `outAmount` plus the fee on a sell.
- **As a share of spend, the fee is not highest at 50 cents.** Per contract it is, but the share of what the user spends works out to `k * (1 - p)`. At `platformFeeScale` `50` (`k = 0.050`), buying near 0.70 costs about 1.5% of the spend and buying near 0.02 about 5%. Choose the scale by reading `feeBps` on quotes at the prices your users will trade.
- **Redeeming a winning token has no fee.** The curve is zero at `p = 1`.
- **Create the fee account first.** `/order` does not create it. Validate it yourself before you route trades: check that the account exists and that its mint is CASH.

## Redemption

**Most apps never build this.** After a market is determined, winning tokens redeem automatically: the payout lands in the holder's CASH account, and the emptied outcome account is closed with its rent returned. Build a manual redeem only for a wallet that has set `auto_redeem_disabled = true` on its `UserSettings` account.
Redeem with the same `/order` call, outcome mint in and CASH out, once the market is `determined` or `finalized` and `accounts[CASH_MINT].redemptionStatus` is `open`:

```typescript
const params = new URLSearchParams({
  userPublicKey: wallet.address,
  inputMint: outcomeMint,
  outputMint: CASH_MINT,
  amount: balance,
  dynamicComputeUnitLimit: 'true',
  transactionVersion: 'v1',
});
```

To find a wallet's redeemable positions, read its Token-2022 accounts as raw bytes, then map the held mints to markets with `POST /api/v1/filter_outcome_mints` (body `{ "addresses": [...] }`). Use `encoding: 'base64'` with `getTokenDecoder` from `@solana-program/token-2022`, because the `jsonParsed` encoding returns some outcome token accounts unparsed on certain RPCs:

```typescript
import { getTokenDecoder, TOKEN_2022_PROGRAM_ADDRESS } from '@solana-program/token-2022';

const { value: tokenAccounts } = await rpc
  .getTokenAccountsByOwner(wallet.address, { programId: TOKEN_2022_PROGRAM_ADDRESS }, { encoding: 'base64' })
  .send();
const held = tokenAccounts
  .map(({ account }) => getTokenDecoder().decode(getBase64Encoder().encode(account.data[0])))
  .filter((token) => token.amount > 0n);
```

A binary market redeems only the winning side: `result` is `yes` or `no`. A scalar outcome (`result` is `""` or `"scalar"`, with `scalarOutcomePct` set) redeems both sides. YES pays `scalarOutcomePct / 10_000` per token and NO pays `(10_000 - scalarOutcomePct) / 10_000`. Pass whichever mint the wallet holds to `/order`, and the Order API computes the payout. A manual redeem ignores `payoutReceiver`.

## Auto-Redemption Settings on a Buy

These `/order` parameters configure auto-redemption when the order buys an outcome mint. The defaults suit almost every case.

| Parameter | Effect |
|---|---|
| `setOutcomeAccountCloseAuthority` | Default `true`. The protocol closes the outcome account at determination and returns the rent to the owner. Set `false` to keep the account yourself, in which case auto redemption does not create the CASH account and one must already exist. Ignored with `destinationWallet` or `destinationTokenAccount`. |
| `destinationWallet` | Deliver the outcome tokens to another wallet. No close authority is set, so pair it with `initSettlementAta=true` to create that wallet's CASH account. |
| `initSettlementAta` | Creates the receiver's CASH account at buy time (`destinationWallet` if set, otherwise the buyer). Cannot be combined with `destinationTokenAccount`. |
| `payoutReceiver` | Routes auto-redeem payouts to another wallet. It is saved on the wallet's `UserSettings`, so it applies to every later auto redemption until changed, and it enables auto redemption for the target. If the receiver is neither the buyer nor `destinationWallet`, its CASH account must already exist when the market settles. Rent from the closed outcome account still goes to its owner. |
| `resetUserSettings` | Resets auto-redemption to defaults (enabled, payout to the holder). Cannot be combined with `payoutReceiver`. |

A standard SPL `CloseAccount` on an outcome account is rejected while the close authority is set. The protocol closes it for the owner at determination.

## Before You Trade

- **Compliance.** Builders must geo-block the United States and the other restricted jurisdictions, or API access can be revoked. See https://docs.world.xyz/countries.
- **Confirm intent when it is ambiguous**: which market, which side (YES or NO), how much, and whether the amount is in CASH or outcome tokens. When a human is in the loop, quote the order and show `inAmount`, `outAmount`, and `priceImpactPct` before signing.
- **Real funds.** Signing moves the user's money. Never sign without an explicit instruction to trade.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `route_not_found` (400) on a sell | The market has no bid. A sell needs a bid, which the orderbook shows. |
| `route_not_found`, `zero_out_amount` (400) | No route for this pair or amount. The market may be inactive (empty orderbook) or the amount too small. |
| `leg_price_at_limit` (400) | A leg reached the edge of its price range. `limit: 1000000` (`$1`) means the buy side is too expensive to fill; `0` means selling an outcome mint with no quote mint. |
| `price_impact_too_high` (400) | The order moves the market more than the allowed tolerance. Reduce `amount`, or loosen `priceImpactTolerancePct` or `maxOutcomeAbsolutePriceImpact`. |
| `same_input_and_output_mint`, `invalid_input_mint`, `invalid_output_mint` (400) | Wrong or identical mints. Re-read them from the market. |
| `unverified_wallet_not_allowed`, `wallet_restricted` (400) | The wallet is not permitted to trade. |
| 401 | Missing `x-api-key` header. |
| 403 | The API key is invalid or revoked. |
| 429 | Rate limited. Retry with backoff and reduce the request rate. |
| 503 `amm_map_not_initialized` / `amm_map_lagging` | Order API warming up. Retry with backoff. |
| `InstructionError` with `Custom: 15001` (`SlippageLimitExceeded`) onchain | The price moved past `minOutAmount` between the quote and the transaction landing. The transaction landed and failed, so no tokens moved and the network fee was spent. Request a new `/order` and sign that one. A quote cannot be reused. |
| `ProgramFailedToComplete` onchain | `dynamicComputeUnitLimit=true` was missing. The order carried a static compute limit and no server-side simulation. |
| Kit's `signTransaction` throws on a missing signature | Use `partiallySignTransaction`. Lander adds the last signature. |
| Transaction never lands | It was submitted to a public RPC instead of Lander. |
| `Serialization of version 1 transaction messages is not supported` | The signer uses web3.js 1.x. Use `@solana/kit`, or request `transactionVersion=v0`. |
| `invalid_platform_fee_scale` | `platformFeeScale` is 1000 or more. Use 0 to 999. |
| `platform_fee_account_not_specified_for_platform_fee_scale` | A nonzero `platformFeeScale` needs a `feeAccount`. |
| `route_not_found` with a very high `platformFeeScale` | A very high scale can leave no viable route, even on a liquid market. Try a lower scale. |

The `/order` spec defines more 400 codes than are listed here (sponsorship, destination, and fee validation). The `code` field names the failure; check it against the API reference.

## Sibling Skills

- **world-market-scanner**: find or choose a market or side first.
- **world-charts**: prices, orderbook, and price history for a market.
- **world-live-data**: live price streams and scores.
- **world-portfolio**: positions, value, and P&L.
- **world-browser-trading**: the same trade from a web app, signed by the user's connected wallet.

## References

- Buy or sell: https://docs.world.xyz/recipes/buy-outcome-tokens
- Change position size: https://docs.world.xyz/recipes/change-position-size
- Redeem: https://docs.world.xyz/recipes/redeem-outcome-tokens
- Order: https://docs.world.xyz/api/order/order
- Transaction submission: https://docs.world.xyz/concepts/transaction-submission
- Auto redemption: https://docs.world.xyz/concepts/auto-redemption
- Slippage and price impact: https://docs.world.xyz/concepts/slippage
- Platform fees: https://docs.world.xyz/recipes/add-platform-fees and https://docs.world.xyz/concepts/fees
- Market lifecycle: https://docs.world.xyz/concepts/market-lifecycle
- Error codes: https://docs.world.xyz/api/troubleshooting/error-codes
