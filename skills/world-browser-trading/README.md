# world-browser-trading

Let people trade World markets from your web app with their own wallet. Ask your agent in plain language and it builds the two small server routes that hold your API key, connects the user's wallet, and signs and submits the trade.

> **This skill spends real funds.** The user's wallet asks them to approve each trade. Your agent should confirm the market, side, and amount with you before you run anything against a real wallet.

You need:

- a World API key ([request one](https://docs.world.xyz/api-access/api-keys)), kept on your server and never sent to the browser
- a server that can run two small routes (the example app uses Next.js)
- a Solana RPC endpoint on that server, to confirm trades
- a browser with a Solana wallet installed, such as Phantom

How a trade is shaped, sized, and sold is in [`world-trading`](../world-trading/). This skill is only the part that runs in a browser.

## A whole trading app from one prompt

![A market list of liquid markets, each with YES and NO prices](examples/market-list.png)
![A trade ticket for one market with a quote, and a Connect wallet and confirm button](examples/trade-ticket.png)

```text
Build a Next.js app where I can buy YES or NO on a World prediction market from my own wallet. Show a short list of liquid markets to choose from. When I pick one, let me choose YES or NO and an amount, show me the quote before I confirm, then connect my wallet, sign, and submit. After the trade, show my position in that market. Cap the amount at 0.1 CASH for now.

Make the wallet connection work with Phantom and any other Solana wallet the browser has installed: a "Connect wallet" button that lists the installed wallets and lets me pick one.

Design: a modern, simple UI. One centered column about 480px wide, like a swap box. Light page background (#f6f7f9), white cards with a 1px #e3e6ec border and 12px radius, near-black text (#14171f), system font, generous spacing. One accent color, indigo (#4f46e5), for the primary button. Green (#0a8f4e) for YES and red (#d23a3a) for NO. Probabilities shown as percentages. Clear loading, empty, and error states. No heavy UI libraries.
```

The app in the screenshots was built from this prompt by an agent that had these skills and nothing else, then rendered against live data. It uses three skills together: the scanner picks the liquid markets, this skill and `world-trading` handle the quote and the trade, and `world-portfolio` shows the position afterward. The quote appears before any wallet is connected. The wallet step needs a real wallet extension, so it is not shown here.

The 0.1 CASH cap in the prompt keeps a first run cheap. Change it when you are ready.

## Shorter prompts

Buy button on a market page:

```text
Add a "Buy YES" button to this market page. When a user clicks it, connect their wallet, buy 1 CASH of YES, and show them the transaction link. Keep my World API key on the server.
```

A trade ticket with a confirmation step:

```text
Build a trade ticket for a World market: the user picks YES or NO and an amount, sees what they will get, confirms, and signs with their wallet. Show a clear error if the wallet is missing or the trade fails.
```

A buy button that earns a fee:

```text
Add a buy button to my site that charges a platform fee on every trade, paid to my fee account. The fee settings must live on the server so users cannot remove them.
```

Fix a wallet error:

```text
My trade page fails with "Serialization of version 1 transaction messages is not supported" when users connect a wallet. Fix it.
```

## What the agent will set up

```
browser  →  your /api/order  →  the order API   (your server adds the key)
browser  →  the user's wallet                   (the wallet signs)
browser  →  your /api/send   →  Lander          (your server adds the key)
```

- **Two routes, one job each.** One requests the order and forwards only a short list of parameters. The other passes the signed transaction to Lander.
- **Wallet Standard, not the wallet adapter.** The adapter fails on v1 transactions, so the page talks to the wallet directly.
- **The right version for the wallet.** The page asks for a v1 transaction only if the wallet can sign one.
- **Sign only.** Lander adds the final signature, so the wallet signs and your server submits.

## Related skills

- **world-trading**: amounts, slippage, selling, fees, confirmation.
- **world-market-scanner**: find the market to put the button on.
- **world-portfolio**: show a user's positions after a trade.
- **world-live-data**: the live price next to the button.
