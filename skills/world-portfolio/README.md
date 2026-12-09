# world-portfolio

Show what a wallet holds on World and how it is doing. Ask your agent in plain language and it reads the wallet's positions and activity, converts the units, and keeps open P&L and realized P&L apart. The skill is read-only and needs only a wallet public key, never a private key.

Three views you can build, each with a prompt to start from. Replace "my wallet" with your own address.

> Needs a World API key ([request one](https://docs.world.xyz/api-access/api-keys)) and a backend to hold it, because a browser cannot call the World API directly. It needs only a wallet address, never a private key.

---

## 1. Open positions with mark-to-market

![Open positions table with cost, value, and unrealized P&L](examples/01-positions/page.png)

```text
Show my open World positions in a table: market, side, shares, average entry price, current price, cost, value, and unrealized P&L in dollars, with a total at the bottom. Give me a single self-contained HTML page.
```

Everything still held, marked to the live quote. A position whose market has no quote shows a dash and is left out of the total, so a missing price never counts as zero.

Uses: `/positions`, base units to dollars, null marks.
Open: [`page.html`](examples/01-positions/page.html)

---

## 2. The activity ledger

![Activity ledger of buys, burns, and automatic redemptions with realized P&L](examples/02-activity/page.png)

```text
Show my recent World activity, newest first: time, what I did (buy, sell, redeem, burn), the market, tokens, price, cash, and the profit or loss each close realized. Give me a single self-contained HTML page.
```

Every swap, redemption, and burn. Buys carry no realized P&L, because nothing has closed yet. Sells, redemptions, and burns do. Winning tokens are redeemed automatically, which shows up as a redeem row.

Uses: `/activity`, `kind` and `side`, `realizedPnlUsd`, paging.
Open: [`page.html`](examples/02-activity/page.html)

---

## 3. Realized and unrealized P&L

![P&L summary with unrealized and realized totals and a bar for each position and close](examples/03-pnl-summary/page.png)

```text
Summarize how I am doing on World: unrealized P&L on what I hold, realized P&L on what I have closed, and a bar chart of every position and close from best to worst. Give me a single self-contained HTML page.
```

The two numbers kept apart, with the rows behind them. Realized P&L only exists on closing rows, so the page says how many rows it covers. The combined figure is there for anyone who asks for it.

Uses: `/positions` and `/activity` together, average-cost P&L.
Open: [`page.html`](examples/03-pnl-summary/page.html)

---

## Make it your own

- **One event or market.** Ask about a single league or market, such as "my P&L on the Premier League champion market".
- **Another view.** Ask for a best-and-worst-trades list, or a table sorted by loss.
- **Your own stack.** Add "in React" or "as a Python script" to any prompt. The skill states the API contract in plain terms and needs only a wallet address.

## What the skill covers

- Open positions with cost, value, and unrealized P&L, and what to do when a market has no quote.
- The activity ledger: swaps, redemptions, and burns, with paging through the whole history.
- Realized P&L on average cost, and why a wallet with only buys has none.
- Filtering to one market or event, and checking a wallet address before trusting an empty result.

Read [`SKILL.md`](SKILL.md) for the full reference.

## Related skills

- **world-market-scanner**: find markets to buy.
- **world-charts**: price history for a market you hold.
- **world-trading**: buy, sell, or redeem.
