# world-market-scanner

Find World prediction markets that match what you're after. Search by topic, browse a category or series, rank by volume, or screen by price, spread, and close time. It only reads. When you've chosen a market, it hands the outcome mint to [`world-trading`](../world-trading/).

> Needs a World API key ([request one](https://docs.world.xyz/api-access/api-keys)).

## Try these

Paste any of these into your agent. Results change as markets open and close.

```text
What are the three most active markets right now by 24-hour volume?
```

A ranked list with each market's title, price, and 24-hour volume. The ranking happens on the server, so it is cheap.

```text
Which markets that I can trade right now close in the next hour?
```

Only markets with status `active` are included. Listings also contain markets that are inactive or already finalized, so the skill filters them out.

```text
Find tight, liquid markets: spread under 3 cents, priced between 10 and 90 cents, ranked by 24-hour volume. Show the top five.
```

A screen run in memory. The 10 to 90 cent band matters: a 2-cent market has a tiny spread by definition and tells you nothing about liquidity.

![A ranked table of the five tightest, most active markets with YES price, bid, ask, spread, and time to close](examples/01-tight-liquid/page.png)

This is a snapshot of live data captured on December 9, 2026 at 15:00 UTC, rendered into a page by a script. Markets change by the minute, so run the prompt to see the current ones. Prices come from market listings, which can lag the orderbook, so check the orderbook before you act on a close call. Open [`page.html`](examples/01-tight-liquid/page.html).

```text
What's the most recent completed Bitcoin 15-minute market, and how did it resolve?
```

Search is not recency-ordered, so the skill lists the series' finalized events newest first and reads the result from the first one.

```text
Find a market about Bitcoin and give me the outcome mint for YES.
```

The handoff to trading: a ticker and the YES or NO mint that `world-trading` takes as input.

```text
Show me every spread and total line for a game that's on this week.
```

A game is one event with several markets, and the lines for a game sit under that event.

## Make it your own

- **Another topic.** Swap in a team, a league, a crypto asset, or an election.
- **Another screen.** Ask for cheap long shots, strong favorites, arbitrage (YES plus NO under $1), or biggest movers.
- **Your own stack.** Add "in Python" or "as a script that writes a CSV" to any prompt. The skill states the API contract in plain terms.

## What the skill covers

- Search by topic. Search returns up to 100 results per page and is not a way to find the latest market.
- Browse by category, tag, or series, and rank on the server by volume or open interest.
- A calendar of what's happening on which day.
- Screens you run in memory: tight and liquid, closing soon, cheap long shots, strong favorites, arbitrage.
- The latest completed market of a recurring series, and game lines.
- The handoff to trading: which fields to give, and which mint to pass.

Read [`SKILL.md`](SKILL.md) for the full reference. To chart a market you've found, see [`world-charts`](../world-charts/). To watch it live, see [`world-live-data`](../world-live-data/).
