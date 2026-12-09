# world-live-data

Put live World market data in your app: prices that move as the order book moves, and scores and game clocks that update as a game is played. Ask your agent in plain language and it opens the stream from your backend, subscribes to the right tickers, and keeps your page current.

Four things you can build, each with a prompt to copy. Swap in a different team, league, or asset and go.

> Needs a World API key ([request one](https://docs.world.xyz/api-access/api-keys)) and a backend. The stream wants the key in a header, which a browser cannot send, so your backend connects to World and your page connects to your backend. The pages below embed a snapshot and never contain a key.

---

## 1. A live price ticker

![A table of the live 15-minute crypto markets with YES probability, bid, and ask](examples/01-price-ticker/page.png)

```text
Build me a live price ticker for the current Bitcoin, Ethereum, Solana, XRP, and Hyperliquid 15-minute up-or-down markets. Show each market's YES probability, bid, and ask, updating in real time. Give me a single self-contained page and a small backend that holds my API key.
```

The simplest use and the one that is always available, because there is always a live 15-minute market. The probability is the midpoint of the best bid and ask. Where the two are far apart, as on several rows here, the midpoint is only a rough guide, which is why the bid and ask are shown beside it.

Uses: the prices channel, a REST snapshot for the first paint, coalescing updates.
Open: [`page.html`](examples/01-price-ticker/page.html)

---

## 2. A live scoreboard

![A live Serie A scoreboard: 2-1 in the 67th minute, with each outcome's win probability](examples/02-scoreboard/page.png)

```text
Build a live scoreboard for a football (soccer) game that is on today: both teams, the score, the period and the clock, and the market's chance that each side wins or draws, updating live. Give me a single self-contained page and a small backend that holds my API key.
```

The score and clock come from one channel and the win probabilities from another. A game is one event with a market for each outcome, so the page subscribes to the event for the score and to each market for its price. The image shows a Serie A game in the 67th minute, with Fiorentina ahead 2–1 and the market giving them about 86%.

Uses: the live channel, the prices channel, mapping an event to its markets.
Open: [`page.html`](examples/02-scoreboard/page.html)

---

## 3. Tonight's slate

![A slate of three games with score or start time and each outcome's probability](examples/03-slate/page.png)

```text
Show tonight's football (soccer) and NBA games, one row per game: the score and clock if it has started, or the start time if not, and each outcome's chance of winning. Keep every row updating live. Give me a single self-contained page and a small backend that holds my API key.
```

One row per game, mixing games in progress with games yet to start. A dash means that side of the book has no quote right now, as with Málaga here, and the skill shows a dash rather than a zero. Scores are missing before a game starts, so the page falls back to the start time.

Uses: many subscriptions on one socket, optional score fields, null quotes.
Open: [`page.html`](examples/03-slate/page.html)

---

## 4. Score and price alerts

```text
Watch a game that is on today. Tell me every time the score changes, and print the market's chance of each outcome just before the change and one minute after, so I can see how the price reacted. Run it as a script I can leave open.
```

A backend script with no page, so there is no image. It listens on both channels at once and keeps a short history of prices, so each score change can be shown with the price move around it. The same shape works for "tell me when a team's chance crosses 60%".

Uses: both channels together, a rolling price buffer, alerting from the backend.

---

## Make it your own

- **Another game or league.** Swap in any NFL, NHL, NBA, or European football (soccer) game that has live data.
- **Another asset.** The ticker works the same for the 5- and 60-minute crypto markets.
- **Your own stack.** Add "in Python" or "with server-sent events" to any prompt. The skill states the contract in plain terms.

## What the skill covers

- When to stream and when a plain REST call is enough.
- The prices channel and the live-event channel, and how a game maps to an event and its markets.
- Connecting from a backend with the API key, and reconnecting and resubscribing after a drop.
- Handling repeated frames, null quotes, and missing score fields.

Read [`SKILL.md`](SKILL.md) for the full reference.

## Related skills

- **world-market-scanner**: find the games and markets to watch.
- **world-charts**: history behind the live number.
- **world-portfolio**: what a wallet holds in those markets.
- **world-trading**: quote and trade. Do not trade from a streamed price.
