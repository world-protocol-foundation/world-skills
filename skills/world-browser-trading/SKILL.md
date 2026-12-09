---
name: world-browser-trading
description: Let a user trade World prediction markets from a web app with their own connected wallet. Use for "add a buy button to my site", "trade from the browser", "connect a wallet and buy outcome tokens", "sign with Phantom", "wallet adapter error", "Serialization of version 1 transaction messages is not supported", "web app that trades". Covers the two server routes that hold the API key, connecting a wallet through Wallet Standard, choosing the transaction version the wallet can sign, and signing and submitting. Spends real funds. (Trade mechanics, sizing, selling, redeeming, fees: world-trading; finding markets: world-market-scanner.)
compatibility: Requires network access, a World API key held on a server you control (any language), and a browser with a Solana wallet that supports Wallet Standard. The TypeScript snippets use fetch and need no Solana library in the browser.
metadata:
  version: 0.1.0
  author: World
---

# world-browser-trading

## Overview

A web app trades with the user's own wallet, so the user's key never leaves their wallet. Your server holds the World API key. The browser never calls World directly.

```
browser  →  your /api/order  →  quote-api.world.xyz/order     (server adds x-api-key)
browser  →  the user's wallet                                  (wallet signs)
browser  →  your /api/send   →  lander.world.xyz               (server adds x-api-key)
```

This skill is only the browser flow. How a trade works (amounts, slippage, selling, redeeming, platform fees, confirmation) is in **world-trading**. Read it for the mechanics and use this skill for where each step runs.

This skill spends real funds. Confirm the market, side, and amount with the user before the wallet is asked to sign.

## Build Checklist

1. **Put the API key on the server, in two routes only.** A browser cannot call the order API, Lander, or the metadata API: each rejects the CORS preflight that an `x-api-key` header triggers with 403. One route requests the order, the other submits the signed transaction. The page calls those routes with no key.
2. **Whitelist what the order route forwards.** Pass through only `inputMint`, `outputMint`, `amount`, `userPublicKey`, and `transactionVersion`, and set `dynamicComputeUnitLimit=true` on the server. Never forward arbitrary query parameters.
3. **Set platform fee parameters on the server.** If the app charges a platform fee, `platformFeeScale` and `feeAccount` belong in the order route, not in the query string. A value the browser can send is a value the user can remove.
4. **Connect through Wallet Standard, not `@solana/wallet-adapter`.** The adapter pins `@solana/web3.js` 1.x, which throws `Serialization of version 1 transaction messages is not supported`. Reach the wallet through its Wallet Standard features directly.
5. **Ask for the transaction version the wallet can sign.** Read `supportedTransactionVersions` from the wallet's `solana:signTransaction` feature and request `v1` from your order route only if the wallet supports it. Otherwise request `v0`, which is also the default.
6. **Use the wallet's `solana:signTransaction`.** It signs raw bytes and returns the signed transaction. The order's transaction names a second signer the user does not hold, and Lander adds the last signature, so the transaction is submitted through Lander, never straight to an RPC. Do not use a send feature such as `signAndSendTransaction`.
7. **Move bytes as base64.** The order returns the transaction base64-encoded. Decode it to bytes for the wallet, and encode the wallet's `signedTransaction` bytes back to base64 for your send route.
8. **Submit with `skipPreflight: true`** and encoding `base64`, as in world-trading. Lander reports failures as an `error` object inside a normal HTTP 200 response, so check the body for `error`, not the status.
9. **Check the order before signing.** If the order response has no `transaction`, it is an error body: show it and stop. Never pass `undefined` to the wallet.
10. **Confirm from your own RPC.** Lander implements `sendTransaction` only. Poll `getSignatureStatuses` until `confirmed` or `finalized`, and stop when the block height passes `order.lastValidBlockHeight`. From a browser, that RPC is your server or an endpoint you control.
11. **Use `chain: 'solana:mainnet'`** in the sign request, and pass the connected account.
12. **Check your server's configuration before the wallet is asked to sign.** That includes the RPC URL used to confirm. A missing value found after submission has already spent the user's money, and a retry spends it again.

## Services and Credentials

| Service | URL | Reached from |
|---|---|---|
| Order API | `https://quote-api.world.xyz` | your server |
| Lander | `https://lander.world.xyz` | your server |

Every request to either carries `x-api-key`. Request a key at https://docs.world.xyz/api-access/api-keys. The snippets read it from `WORLD_API_KEY` on the server as one example.

## What Any Implementation Must Do

1. Server: expose an order route and a send route that add the API key.
2. Browser: discover and connect a Wallet Standard wallet.
3. Browser: request an order for the connected account, in a transaction version the wallet supports.
4. Browser: have the wallet sign the decoded transaction bytes.
5. Browser: post the signed transaction (base64) to the send route, which submits it to Lander.
6. Confirm the signature, and show the user the result.

## TypeScript Reference

A reference implementation. Server routes first, in a Next.js style; any framework works.

```typescript
// app/api/order/route.ts
export async function GET(request: Request) {
  const incoming = new URL(request.url).searchParams;
  const params = new URLSearchParams();
  for (const key of ['inputMint', 'outputMint', 'amount', 'userPublicKey', 'transactionVersion']) {
    const value = incoming.get(key);
    if (value) params.set(key, value);
  }
  params.set('dynamicComputeUnitLimit', 'true');
  // Platform fee, if you charge one, is set here and never read from the request:
  // params.set('platformFeeScale', '50'); params.set('feeAccount', FEE_ACCOUNT);

  const res = await fetch(`https://quote-api.world.xyz/order?${params}`, {
    headers: { 'x-api-key': process.env.WORLD_API_KEY! },
  });
  return Response.json(await res.json(), { status: res.status });
}
```

```typescript
// app/api/send/route.ts
export async function POST(request: Request) {
  const { transaction } = await request.json();

  const res = await fetch('https://lander.world.xyz', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json', 'x-api-key': process.env.WORLD_API_KEY! },
    body: JSON.stringify({
      jsonrpc: '2.0',
      id: 1,
      method: 'sendTransaction',
      params: [transaction, { encoding: 'base64', skipPreflight: true }],
    }),
  });
  return Response.json(await res.json(), { status: res.status });
}
```

The browser side, with no Solana library:

```typescript
const CASH_MINT = 'CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH';
const OUTCOME_MINT = 'YOUR_OUTCOME_MINT';  // the YES or NO mint of the market being traded
const AMOUNT = '100000';                    // 0.1 CASH, 6 decimals

const b64 = (bytes: Uint8Array) => {
  let s = '';
  for (const b of bytes) s += String.fromCharCode(b);
  return btoa(s);
};
// The wallet lists the transaction versions it can sign. Accept a Set or an array; 1 means v1.
const supports = (versions: any, v: number) =>
  versions instanceof Set ? versions.has(v) : Array.isArray(versions) && versions.includes(v);
const unb64 = (s: string) => Uint8Array.from(atob(s), (c) => c.charCodeAt(0));

// 1. Discover and connect a Wallet Standard wallet.
const found = new Map<string, any>();
const api = { register: (...ws: any[]) => ws.forEach((w) => found.set(w.name, w)) };
window.addEventListener('wallet-standard:register-wallet', (e: any) => e.detail?.(api));
window.dispatchEvent(new CustomEvent('wallet-standard:app-ready', { detail: api }));

const wallet = [...found.values()][0];   // let the user choose if several are installed
const { accounts } = await wallet.features['standard:connect'].connect();
const account = accounts[0];

// 2. Request an order in a version the wallet can sign.
const versions = wallet.features['solana:signTransaction']?.supportedTransactionVersions;
const params = new URLSearchParams({
  inputMint: CASH_MINT,
  outputMint: OUTCOME_MINT,
  amount: AMOUNT,
  userPublicKey: account.address,
  transactionVersion: supports(versions, 1) ? 'v1' : 'v0',
});
const order = await fetch(`/api/order?${params}`).then((r) => r.json());
if (!order.transaction) throw new Error(`Order failed: ${JSON.stringify(order)}`);  // an error body, not a quote

// 3. Sign the raw bytes with the wallet, then submit through your send route.
const [{ signedTransaction }] = await wallet.features['solana:signTransaction'].signTransaction({
  account,
  transaction: unb64(order.transaction),
  chain: 'solana:mainnet',
});

const sent = await fetch('/api/send', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ transaction: b64(signedTransaction) }),
}).then((r) => r.json());
if (sent.error) throw new Error(sent.error.message);   // Lander errors arrive with HTTP 200
const signature = sent.result;
```

Then confirm `signature` as in world-trading, and show the user the result. `order.lastValidBlockHeight` bounds how long to wait.

## Quote Before Connecting

A swap-box UI shows the quote before the user connects a wallet. Call your order route without `userPublicKey`: the response has the amounts and price impact but no `transaction`. `priceImpactPct` is a fraction (`"0.01"` is 1%), so multiply by 100 to show a percent.

When the user confirms, connect, then request the order again with their address. The second quote can differ from the first, so compare `outAmount` with what the user was shown. If it is worse, show the new numbers and ask again. Do not sign a different trade than the one the user approved.

The order's `slippageBps` has a default. To let the user set slippage, add `slippageBps` to the route's whitelist and validate it on the server.

## Wallet Standard Details

- **Wallets can register late.** Listen for `wallet-standard:register-wallet` before and after dispatching `app-ready`, and re-render the wallet list when one arrives.
- **Offer only wallets that can do the job.** Keep wallets that have both `standard:connect` and `solana:signTransaction`.
- **Let users disconnect.** Call the wallet's `standard:disconnect` feature if it has one, and clear your stored account.
- **Handle an empty account list.** If `connect()` returns no accounts, fall back to `wallet.accounts`, and show an error if that is empty too.

## Confirming From a Browser

The page cannot call your RPC with a private endpoint, so add a third route that does it on the server. The page polls it with the signature and `order.lastValidBlockHeight` until it reports a result.

```typescript
// app/api/confirm/route.ts
const rpc = (method: string, params: unknown[]) =>
  fetch(process.env.SOLANA_RPC_URL!, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ jsonrpc: '2.0', id: 1, method, params }),
  }).then((r) => r.json());

export async function GET(request: Request) {
  const q = new URL(request.url).searchParams;
  const signature = q.get('signature')!;
  const lastValid = Number(q.get('lastValidBlockHeight'));

  const status = (await rpc('getSignatureStatuses', [[signature]])).result?.value?.[0];
  if (status?.err) return Response.json({ state: 'failed', err: status.err });
  if (status?.confirmationStatus === 'confirmed' || status?.confirmationStatus === 'finalized') {
    return Response.json({ state: 'confirmed' });
  }
  const height = (await rpc('getBlockHeight', [])).result;
  return Response.json({ state: height > lastValid ? 'expired' : 'pending' });
}
```

## Selling and Redeeming

The same three steps: request an order, have the wallet sign it, send it through Lander. For a sell, swap `inputMint` and `outputMint` and set `amount` in outcome-token base units. A sell needs a bid on the market. The mechanics are in world-trading. Redemption is automatic by default, so most apps never build it.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Browser console shows a CORS or 403 error calling World | The page called World directly. | Call your own routes; keep the key on the server. |
| `Serialization of version 1 transaction messages is not supported` | `@solana/wallet-adapter` (web3.js 1.x) is decoding a v1 transaction. | Use Wallet Standard directly, or request `v0`. |
| Wallet refuses to sign | The version asked for is not in `supportedTransactionVersions`. | Request `v0` when the wallet does not list 1. |
| No wallet found | The app-ready event fired before wallets registered, or none is installed. | Dispatch `wallet-standard:app-ready` and handle an empty list in the UI. |
| Transaction never lands | It was submitted to an RPC, or sent by the wallet, so Lander never added its signature. | Sign only, and submit through your send route to Lander. |
| Lander returns `{ error: { code, message } }` | The send route passed through Lander's JSON-RPC response, for example `Invalid transaction: failed to decode`. | Read `error.message` and show it to the user. Check that the base64 is the wallet's signed bytes. |
| Users can avoid the platform fee | Fee parameters came from the browser. | Set them in the order route. |

## Sibling Skills

- **world-trading**: amounts, slippage, selling, platform fees, confirmation.
- **world-market-scanner**: find the market and its outcome mints.
- **world-portfolio**: show the wallet's positions after a trade.
- **world-charts**, **world-live-data**: the price the user is looking at when they trade.

## References

- Trade from a browser recipe: https://docs.world.xyz/recipes/trade-from-a-browser
- Transaction submission: https://docs.world.xyz/concepts/transaction-submission
