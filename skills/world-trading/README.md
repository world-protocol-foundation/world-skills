# world-trading

Buy, sell, and redeem outcome tokens on a World market. Every trade is one `/order` call that returns a quote and a transaction. Your wallet signs it, you submit it to Lander, and your own RPC confirms it.

> **This skill spends real funds.** Use a wallet you are comfortable testing with and start with a small amount. World never holds your funds: you sign every trade.

You need:

- a World API key ([request one](https://docs.world.xyz/api-access/api-keys))
- a Solana RPC endpoint
- a signer that can sign a Solana v1 transaction, in any language. The skill says what the signer must do. It does not need a private key in an environment variable, so a secrets manager or a hardware or custody signer works too.

Building a web app where users trade with their own wallet? Use [`world-browser-trading`](../world-browser-trading/) for the browser side, and this skill for everything else.

## Try these

Choose the market first, with [`world-market-scanner`](../world-market-scanner/) or by name.

```text
Show me a quote for buying 5 CASH of NO on <market ticker> before we do anything.
```

A quote only: how many tokens you would get, the price impact, and the minimum you would accept after slippage. Nothing is signed or sent. A good first prompt.

```text
Buy 0.1 CASH of YES on <market ticker>.
```

The full flow: quote, sign, submit to Lander, and confirm. The agent should repeat the market, side, and amount back to you before it spends anything.

```text
Sell my whole position in <market ticker>.
```

A sell needs a bid on the market. With only an ask, the order comes back as no route, and the skill explains how to check the orderbook for a bid first. The agent reads your position size from your wallet.

```text
Check whether I hold any winning outcome tokens that haven't been redeemed, and redeem them.
```

Most people buy and hold until the market resolves, and winning tokens then settle on their own. This is for tokens that don't auto-redeem.

```text
I'm building a trading app and want to charge a platform fee on every trade. Add that to the buy flow.
```

For builders who want to monetize. The skill asks whether you want a fee, then adds the fee parameters and shows the fee on each quote.

## Make it your own

- **Another market or side.** Give a ticker, or an outcome mint, and say YES or NO.
- **A different amount.** Amounts are in CASH. Start small.
- **Your own stack.** Add "in Python" or "with my custody provider's signer" to any prompt. The skill states what the signer must do and does not assume a language.

## What the skill covers

- Resolving the outcome mint for YES or NO, and checking the market is `active`.
- The buy and sell flow: request, sign, submit, confirm.
- Slippage and price impact, and what a failed transaction costs.
- Redemption, and the auto-redemption settings on a buy.
- Platform fees for builders: the parameters, the fee account, and how the fee scales with price.
- Troubleshooting: no route, slippage errors, a transaction that never lands.

Read [`SKILL.md`](SKILL.md) for the full reference. To see what a wallet holds after a trade, use [`world-portfolio`](../world-portfolio/).
