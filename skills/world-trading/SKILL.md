---
name: world-trading
description: Place a trade on a World prediction market — buy, sell, take, or exit a position — INCLUDING finding the market to act on. The skill for any request to buy/sell/take/exit a position, e.g. "find the current BTC 15-min market and buy the favorite", "take a DRAW position on a World Cup match", "buy YES on X", "sell my position", "take the favorite". It runs the whole trade in one skill end to end — locate the market, read its outcome mint, then /order → sign → send → confirm. No other skill is needed to complete a trade — start here for anything that buys or sells. (For screening many markets by a criterion see world-market-scanner; live prices world-market-data; holdings world-portfolio; P&L world-pnl; builder fees world-platform-fees.)
compatibility: Requires network access and a World API key (x-api-key header), plus a Solana wallet, an RPC endpoint, and @solana/web3.js to sign and send transactions.
metadata:
  version: 0.1.0
  author: World
---

# world-trading

## Overview

World is a Solana-native prediction-market protocol. Trading goes through the World Trade API (`/order`): a buy and a sell are the same endpoint with the mint direction reversed. The only Solana operations you perform directly are signing and sending the transaction the API returns, and (where needed) SPL token-account reads.

**This skill is self-contained for the buy/sell/trade flow.** It includes the small amount of market discovery a trade needs, so you can go from a request like "buy the BTC favorite" to a confirmed trade **without loading another skill** — the **Complete Buy** section below shows the whole path end to end.

## Build Checklist (do not skip)

Every buy must get all four right:

1. **Buy with CASH.** `inputMint = CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH` (the settlement mint); `outputMint` = the YES or NO mint.
2. **Amounts are scaled integers**, passed as strings. Multiply by the token's decimals: CASH and outcome tokens are **6 decimals** (`0.1 CASH → "100000"`), SOL is **9**.
3. **`x-api-key` header on every request** — REST and WebSocket.
4. **`dynamicComputeUnitLimit=true` on every `/order` call** — orders fail without it.
5. **Resolve outcome mints from market metadata.** Prefer `market.accounts[CASH_MINT].yesMint` or `market.accounts[CASH_MINT].noMint` during discovery; it is the canonical metadata path and does not require an orderbook fetch. If you already fetched an orderbook for the same market, its `yesMint` / `noMint` are equivalent and safe to use. Do not invent flat fields that are not returned by the API.
6. **"Favorite" means higher probability.** The market-favored side is the one with the higher YES/NO price — not the cheaper one. Scoring is in **Choosing the Favorite** below.
7. **Tournament favorites are a price argmax.** For one-market-per-team events (e.g. FIFA World Cup tournament winner), filter to the right event, then pick the highest-YES-price market. Title/team-name text only filters candidates; never let it outrank a higher YES price. See **Choosing the Favorite** below.

## Position Lifecycle: Buy, Sell, Redeem

This is the mental model to get right before building.

While a market is **active**, a user can:

- **Buy** YES or NO outcome tokens to open or grow a position — including buying more at different prices over time, which builds an average entry.
- **Sell** those tokens back to CASH at the current market price **any time before the market resolves** — to take profit, cut a loss, or exit a changed view. Selling stands on its own; it does not depend on resolution.

A **sell** and a **redemption** are the same `/order` call — outcome mint in, CASH out. The difference is only *when* and *at what price*:

- **Sell (market is `active`):** the user receives the current market price.
- **Redemption (market resolved):** the user receives the fixed settlement value — a winning token is worth 1 CASH, a losing token is worth 0, and a scalar outcome redeems for a proportional amount.

When a market resolves, winning tokens **redeem automatically** to the user's CASH account. This is the default for essentially every wallet, so most apps never build a redemption step at all. The manual redemption flow below applies only to the rare wallet that has turned auto-redemption off.

## Environment

| Variable | Value |
|---|---|
| `WORLD_TRADE_API_URL` | `https://quote-api.world.xyz` |
| `WORLD_PREDICTION_MARKETS_API_URL` | `https://api.world.xyz` |
| `WORLD_API_KEY` | **Required.** Sent as the `x-api-key` header on every request. Request one at https://docs.world.xyz/api-access/api-keys |
| `RPC_URL` | your Solana RPC endpoint |
| `SOLANA_PRIVATE_KEY` | base58-encoded private key |

**CASH mint:** `CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH` (6 decimals — the settlement stablecoin).

**Load the signer** from `SOLANA_PRIVATE_KEY` with this exact line — `bs58.decode`, not `Buffer.from(key, "base58")` and not `JSON.parse(key)` (both crash):

```typescript
import { Keypair } from "@solana/web3.js";
import bs58 from "bs58";

const wallet = Keypair.fromSecretKey(bs58.decode(process.env.SOLANA_PRIVATE_KEY!));
```

## Trade Gate

Submit orders only when `market.status === "active"`. Markets move through `initialized → active → determined → finalized`; only `active` accepts trades. Check status before every order. Market `status` and `redemptionStatus` are fetched from the Metadata API (`WORLD_PREDICTION_MARKETS_API_URL`) — see the `world-market-data` skill for details.

For geo-restrictions, see [`/countries`](https://docs.world.xyz/countries). Geo-blocking is a builder responsibility — failure to enforce may result in API access revocation.

## The `/order` Flow

Buying and selling are the same API call. Mint direction determines the action:

| Operation | `inputMint` | `outputMint` |
|---|---|---|
| **Buy YES** | CASH (or any SPL) | `yesMint` |
| **Buy NO** | CASH (or any SPL) | `noMint` |
| **Sell / decrease** | outcome mint held | CASH |

`inputMint` and `outputMint` are token **mint addresses**, not market tickers — the Trade API works in mints. Finding a market's `yesMint` / `noMint` is part of this skill: the **Complete Buy** below discovers the active market and reads the mint from `accounts[CASH_MINT]`. When the user hands you a specific market ticker or an outcome mint, resolve it directly with `GET /api/v1/market/{ticker}` or `GET /api/v1/market/by-mint/{mint}` and read `accounts[CASH_MINT]` from the result, skipping the event list. Prefer that account-map path when discovering a market; orderbook `yesMint` / `noMint` are equivalent when they come from the same market. You don't need another skill for a basic buy or sell — reach for `world-market-scanner` only for advanced multi-market filtering or scanning.

**Required parameters on every call:**

```
GET ${WORLD_TRADE_API_URL}/order
  ?userPublicKey=<wallet>
  &inputMint=<mint>
  &outputMint=<mint>
  &amount=<scaled integer>
  &dynamicComputeUnitLimit=true        ← always include for reliable execution
```

`amount` is the input token amount in its native decimals (6 for CASH, 9 for SOL; outcome tokens are 6 decimals). An outcome-token price is a number in `[0, 1]` denominated in CASH — read it as both the cost in CASH to buy one token and the market's implied probability of that outcome (it redeems for 1 CASH if it wins, 0 if it loses). It is not the underlying asset's dollar price: a BTC market's YES might be `0.55` while BTC itself trades near $65,000.

**Fractional amounts.** Every current market accepts fractional outcome tokens, so position sizes don't have to be whole numbers. (Each market carries a `fractionalTradingEnabled` flag; read it only if you need to confirm.)

**Slippage — two separate controls; don't mix them up:**

- **`predictionMarketSlippageBps`** protects the **outcome-token price** (the prediction-market fill). This is the one for any YES/NO buy or sell — what you want ~99% of the time, **including CASH-funded trades**.
- **`slippageBps`** protects only the **input → CASH swap**, and only when you pay with a **non-CASH** token (SOL, BONK, …). On a CASH-funded trade it does nothing.

Rule of thumb: protecting the outcome-token fill → `predictionMarketSlippageBps`; protecting a non-CASH payment's conversion → `slippageBps`. Leave either unset for the `"auto"` default.

When `inputMint` is any token other than CASH, the API routes `Input → CASH → Outcome` in a single transaction, adding ~50ms. Using CASH directly is the lowest-latency path.

## Choosing the Favorite

For prompts like "buy the favorite" or "whichever side the market thinks will win", compare the YES and NO prices and choose the **higher** probability side.

Recommended scoring:

```typescript
function sidePrice(bid: unknown, ask: unknown): number | null {
  const b = typeof bid === "string" ? Number(bid) : bid;
  const a = typeof ask === "string" ? Number(ask) : ask;
  if (typeof b === "number" && Number.isFinite(b) && typeof a === "number" && Number.isFinite(a)) return (b + a) / 2;
  if (typeof a === "number" && Number.isFinite(a)) return a;
  if (typeof b === "number" && Number.isFinite(b)) return b;
  return null;
}

const yesPrice = sidePrice(market.yesBid, market.yesAsk);
const noPrice = sidePrice(market.noBid, market.noAsk);
const side = noPrice != null && (yesPrice == null || noPrice > yesPrice) ? "no" : "yes";
const outcomeMint =
  side === "yes"
    ? market.accounts[CASH_MINT].yesMint
    : market.accounts[CASH_MINT].noMint;
```

If you fetch an orderbook to estimate the live top of book, use `orderbook.yes.bid` / `orderbook.yes.ask` and `orderbook.no.bid` / `orderbook.no.ask` for the price comparison. Prefer `market.accounts[CASH_MINT].yesMint` / `.noMint` for mint selection during discovery; if the orderbook came from the same market, its `yesMint` / `noMint` are equivalent.

For tournament-winner or "which team is favored" prompts, the favorite is the single team market with the highest YES probability. After you have narrowed to the right event/series, rank only by price:

```typescript
function yesProbability(market: any): number | null {
  return sidePrice(market.yesBid, market.yesAsk);
}

const candidates = event.markets.filter((m: any) => m.status === "active" && m.accounts?.[CASH_MINT]?.yesMint);
const favorite = candidates
  .map((market: any) => ({ market, p: yesProbability(market) }))
  .filter((x: any) => x.p != null)
  .sort((a: any, b: any) => b.p - a.p)[0];
if (!favorite) throw new Error("no priced tournament-winner market");
const outcomeMint = favorite.market.accounts[CASH_MINT].yesMint;
```

Do not sort tournament-winner candidates primarily by title words such as "World Cup", "winner", team code, or country name. Those words help find the event, but the chosen team must be the price argmax.

## Complete Buy: Discover → Order → Confirm

One copy-pasteable buy on the active BTC 15-minute market. It bakes in the checklist items above.

```typescript
import "dotenv/config";
import { Connection, Keypair, VersionedTransaction } from "@solana/web3.js";
import bs58 from "bs58";

const API_BASE = process.env.WORLD_PREDICTION_MARKETS_API_URL!;   // https://api.world.xyz  (no trailing slash)
const TRADE_API_BASE = process.env.WORLD_TRADE_API_URL!;          // https://quote-api.world.xyz
const headers = { "x-api-key": process.env.WORLD_API_KEY! };       // on every request
const CASH_MINT = "CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH"; // inputMint when buying (6 decimals)

const connection = new Connection(process.env.RPC_URL!, "confirmed");
const wallet = Keypair.fromSecretKey(bs58.decode(process.env.SOLANA_PRIVATE_KEY!));

// 1. Discover an active market; choose the higher-priced YES/NO side.
const { events } = await fetch(
  `${API_BASE}/api/v1/events?withNestedMarkets=true&status=active&seriesTicker=WXBTC15M`,
  { headers },
).then((r) => r.json());
const market = events?.[0]?.markets?.[0];   // BTC: one market per event. Multi-outcome events (sports): pick by intent — see "Selecting the right market" below
if (!market || market.status !== "active") throw new Error("no active market");
// Favorite = higher-priced side. sidePrice() is defined in "Choosing the Favorite" above (include it when running standalone).
const yesP = sidePrice(market.yesBid, market.yesAsk);
const noP = sidePrice(market.noBid, market.noAsk);
const side = noP != null && (yesP == null || noP > yesP) ? "no" : "yes";
const outcomeMint = side === "yes"
  ? market.accounts[CASH_MINT].yesMint
  : market.accounts[CASH_MINT].noMint;

// 2. Build the order. amount is a scaled integer: 0.1 CASH = 0.1 * 1e6 = 100000.
const params = new URLSearchParams({
  userPublicKey: wallet.publicKey.toBase58(),
  inputMint: CASH_MINT,            // buy with CASH
  outputMint: outcomeMint,         // the YES (or NO) mint
  amount: "100000",                // 0.1 CASH, 6 decimals
  dynamicComputeUnitLimit: "true", // required — orders fail without it
});
const order = await fetch(`${TRADE_API_BASE}/order?${params}`, { headers }).then((r) => r.json());

// 3. Deserialize, sign, send, confirm by signature.
const tx = VersionedTransaction.deserialize(Buffer.from(order.transaction, "base64"));
tx.sign([wallet]);
const signature = await connection.sendRawTransaction(tx.serialize(), { skipPreflight: true, maxRetries: 2 });
await connection.confirmTransaction({
  signature,
  blockhash: tx.message.recentBlockhash,
  lastValidBlockHeight: order.lastValidBlockHeight,
});
console.log(`Bought ${outcomeMint} — ${signature}`);
```

### Selecting the right market within an event

An event can hold multiple markets — one per outcome. **Never assume `markets[0]`.** Pick the market matching the user's intended outcome (by `title` / metadata), then trade its mint from `accounts[CASH_MINT].yesMint` / `.noMint`. The shape depends on the category:

- **Crypto** (e.g. BTC price markets): typically a single binary market — YES/NO on a price condition (close ≥ open = "up"). Choose YES or NO.
- **Sports:** usually several markets, one per outcome — but the set varies by sport: two competitors, a three-way with a draw (e.g. football/soccer), or one market per competitor (tournament winners). A draw exists only in some sports (football/soccer yes; tennis no). Don't assume a draw or a fixed count — match the user's intent.
- **FIFA World Cup tournament winner (`WXFIFAWCW26`):** one event (`WXFIFAWCW26-FINAL`) with one market per qualified team. To take the favorite, inspect all active team markets and buy YES on the market with the highest YES price.

Sports structures differ and new ones launch regularly. **Before selecting a market for a series you haven't hardcoded, load `concepts/market-types` now** for the exact markets, fields, and values of that series. Don't hardcode team codes or assume every sport has a draw.

## Sign and Send (synchronous)

Orders are synchronous: deserialize the base64 `order.transaction`, `sign([wallet])`, `sendRawTransaction`, then `confirmTransaction` using `order.lastValidBlockHeight` (shown in the complete buy above). The confirmed signature is your proof the trade landed — there is no status to poll.

## Redemption

Auto-redemption is **on by default**: when a market resolves, the winning payout lands in the user's CASH ATA automatically. By default it also **closes the emptied outcome account and returns its rent** to the owner (creating a CASH ATA if the wallet lacks one), so there is no cleanup or rent-reclaim step to build. **Most apps need no redemption code at all** — before building any, load `concepts/auto-redemption` now to confirm it's actually required (it is only for wallets that have turned auto-redemption off).

When the user asks for a "redeem winning positions" CLI, make that default visible in the code or output. A correct CLI should say or log that auto-redemption is normally automatic, and that the manual `/order` redemption path is only for wallets with `auto_redeem_disabled = true`. Do not silently attempt to redeem every settled position as if manual redemption were the normal path.

Manual redemption applies only when the wallet has set `auto_redeem_disabled = true` on its `UserSettings` PDA. Gate on both market status and `redemptionStatus`:

- Market must be `finalized` (or `determined`)
- `market.accounts[CASH_MINT].redemptionStatus === "open"`

Then call `/order` with `inputMint = winningOutcomeMint`, `outputMint = CASH_MINT`, `amount = full held balance`. Sign and send identically to a trade.

## Priority Fees

`prioritizationFeeLamports` accepts a lamport integer or the strings `"auto"` (default), `"medium"`, `"high"`, `"veryHigh"`, or `"disabled"`. Use `prioritizationFeeMaxLamports` to cap auto-determined fees. Mutually exclusive with `computeUnitPriceMicroLamports`.

## Sponsorship (Gasless Flows)

Two parameters cover sponsored/gasless trades:

- `sponsor` — base58 address of the wallet paying tx fees and ATA creation costs. Both user and sponsor must sign.
- `sponsorExec` — if `true` (default), the sponsor is the transaction executor.
- `predictionMarketInitPayer` — pays for market initialization when the market account is uninitialized at execution time. Mutually exclusive with `sponsor`.

`sponsor` and `predictionMarketInitPayer` cannot both be set in the same request.

## Clarifying Questions Before Building

Ask the user:
1. **Signer** — who holds the private key, and is sponsorship needed?
2. **API key** — `WORLD_API_KEY` is required; if the user doesn't have one, point them to https://docs.world.xyz/api-access/api-keys
3. **Priority fee** — `"auto"` is fine for most cases; ask only if the user has latency or cost requirements.
4. **Sponsorship** — does the app pay fees on behalf of users?

## Troubleshooting

Drawn from the [World FAQs](https://docs.world.xyz/api/troubleshooting/faqs).

- **`route_not_found` on a market near expiry** — liquidity can dry up in the last minute or so before close (especially when one side is heavily favored), leaving no fillable route. Retry, or trade a market with more time left.
- **Trade slower than expected** — the input mint affects latency. CASH (the settlement mint) is the lowest-latency path; a non-CASH input adds a swap leg (~50ms).
- **`429` rate limit** — back off and retry, and ensure a valid `WORLD_API_KEY` is set.

## Sibling Skills

| Need | Skill |
|---|---|
| Advanced multi-market scanning / filtering | `world-market-scanner` |
| Live prices, orderbook | `world-market-data` |
| Wallet holdings, positions | `world-portfolio` |
| Realized / unrealized P&L | `world-pnl` |
| Builder platform fees | `world-platform-fees` |

## References

- Recipes: [Buy Outcome Tokens](https://docs.world.xyz/recipes/buy-outcome-tokens), [Change Position Size](https://docs.world.xyz/recipes/change-position-size), [Redeem Outcome Tokens](https://docs.world.xyz/recipes/redeem-outcome-tokens)
- API: [GET /order](https://docs.world.xyz/api/order/order)
- Concepts: [Market Lifecycle](https://docs.world.xyz/concepts/market-lifecycle), [Flow of Funds](https://docs.world.xyz/concepts/flow-of-funds), [Auto Redemption](https://docs.world.xyz/concepts/auto-redemption)
- Full field-level reference: World docs MCP (`https://docs.world.xyz/mcp`)
