---
name: world-market-scanner
description: Find World prediction markets that match a criterion, read-only. Use for "find a market about X", "what's the most active market", "what closes soon", "what's on today", "markets in a category or series", "cheap long shots", "strong favorites", "tight spreads", "anything mispriced". Searches by topic, browses by category, tag, or series, ranks by volume, and screens by price, spread, or close time. It never trades. Once a market and side are chosen, hand off to world-trading with the outcome mint. (Prices, orderbook, and history for a known market, and charts: world-charts; live streams and scores: world-live-data; holdings: world-portfolio.)
compatibility: Requires network access and a World API key (x-api-key header). Works in any language that can make HTTPS requests. The TypeScript reference snippets use fetch.
metadata:
  version: 0.1.0
  author: World
---

# world-market-scanner

## Overview

World organizes markets as series, events, and markets. A **series** groups related events, an **event** is one real-world occurrence, and a **market** is one YES/NO question inside an event, with a YES and a NO outcome token. Scanning means walking that tree through the Metadata API to find the markets that fit a criterion, then reading each market's outcome mints so the next step can trade it.

```
series → event → market → outcome mints (yesMint / noMint)
```

This skill is read-only. It finds markets and ranks them. It does not place orders, and a scan alone does not fulfill a request to buy or sell. Once the user has picked a market and side, go to **world-trading** with the mint.

## Build Checklist

1. **Send `x-api-key` on every request.**
2. **Filter nested markets by their own `status`.** `status=active` on `/events` returns events that have an active market, and the nested markets can still be `inactive` (an active market with no live quotes) or `finalized`. Keep only `market.status === "active"` when the user wants something tradable.
3. **Treat every price as nullable.** `yesBid`, `yesAsk`, `noBid`, and `noAsk` are strings in `[0, 1]`, or `null` when that side has no quote. Check for `null` before parsing. A spread needs both a bid and an ask.
4. **Use `volume24hFp` for a market's 24-hour volume, and treat a missing field as zero.** The integer `volume24h` is on events. A market carries `volume24hFp` as a string, and it is omitted when the market has had no volume, which is most markets. `trades24h` is an integer on both events and markets.
5. **Page with `cursor` until it comes back `null`.** The default page is 100 items. `limit=200` works. `/search` caps `limit` at 100 and returns 400 above that.
6. **Pull the whole active set once when you rank or screen in memory.** It is a few hundred events, so a few calls, and it beats many narrow queries.
7. **Pick the market that matches the outcome the user wants.** An event can hold one market, one per competitor, a draw, or something else. Never assume `markets[0]`.
8. **Line events are hidden by default.** Spread and total ladders are separate events, left out unless you pass `kind` (see [Game Lines](#game-lines)).
9. **Hand off the mint, not the title.** Read `market.accounts[CASH_MINT].yesMint` or `.noMint` (CASH is `CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH`). Never guess a mint.
10. **List prices are snapshots, and they lag.** On fast markets the `yesBid` and `yesAsk` in a listing can trail the orderbook by seconds to minutes. For a current number, read `/market/{ticker}/orderbook`. Before anyone acts on a scan result, get a fresh quote from `/order` (see world-trading).

## Services and Credentials

| Service | URL |
|---|---|
| Metadata API | `https://api.world.xyz` |

Every request carries the API key in the `x-api-key` header. Request a key at https://docs.world.xyz/api-access/api-keys. The TypeScript reference reads it from the `WORLD_API_KEY` environment variable as one example; supply it however your environment keeps secrets.

## Pick the Right Query

| The user asks for | Use |
|---|---|
| A market about a topic or name ("bitcoin", "arsenal") | [`/search`](#search) |
| Everything in a category (`sports`) or a tag (`nba`) | [`/events`](#list-events) with `category` or `tags`. `nba` is a tag under the `sports` category, and `category=nba` returns nothing. |
| One series | [`/events`](#list-events) with `seriesTicker` |
| What series exist | [`/series`](#whats-available) |
| What categories and tags exist | [`/categories`](#whats-available) and `/tags` |
| Most active, by volume or open interest | [`/events`](#list-events) with `sortBy` |
| What is happening today or this week | [`/calendar`](#calendar) |
| What closes soonest | [Closing soon](#screens): pull active events, sort in memory |
| Markets matching a price, spread, or favorite criterion | [Screens](#screens): pull active events, filter in memory |
| A game's spreads and totals | [`/event/{ticker}/lines`](#game-lines) |
| What just settled | [Recently settled](#recently-settled) |
| One market, when you have its ticker or mint | `/market/{ticker}` or `/market/by-mint/{mint}` |

## What Any Implementation Must Do

1. Call the Metadata API with `x-api-key`. Narrow on the server when a filter exists (search text, category, tags, series, status).
2. Request `withNestedMarkets=true` whenever you need prices, close times, or mints, so each event comes back with its markets.
3. Page until `cursor` is `null`.
4. Flatten events into markets and apply the screen yourself: check `market.status`, check prices for `null`, parse the strings, compare.
5. Report the market ticker, title, the price you screened on, and the close time. Include the mint only when the user is about to trade.

## TypeScript Reference

Everything below is a reference implementation, not the only way. Setup, a pager, and a loader that flattens the active set into one list of markets:

```typescript
const API = 'https://api.world.xyz/api/v1';
const CASH_MINT = 'CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH';
const headers = { 'x-api-key': process.env.WORLD_API_KEY! };

async function get(path: string, params: Record<string, string> = {}) {
  const res = await fetch(`${API}${path}?${new URLSearchParams(params)}`, { headers });
  if (!res.ok) throw new Error(`${res.status} ${await res.text()}`);
  return res.json();
}

// Page a list endpoint until the cursor is null. `key` is the array field: 'events' or 'markets'.
async function getAll(path: string, key: string, params: Record<string, string> = {}) {
  const items: any[] = [];
  let cursor: number | null = 0;
  while (cursor !== null) {
    const page = await get(path, { limit: '200', ...params, cursor: String(cursor) });
    items.push(...page[key]);
    cursor = page.cursor ?? null;
  }
  return items;
}

const price = (s: string | null) => (s == null ? null : Number(s));

// Every active event with its markets, flattened to one row per market.
async function loadActiveMarkets() {
  const events = await getAll('/events', 'events', { withNestedMarkets: 'true', status: 'active' });
  return events.flatMap((event) =>
    (event.markets ?? []).map((m: any) => ({
      event,
      market: m,
      yesBid: price(m.yesBid), yesAsk: price(m.yesAsk),
      noBid: price(m.noBid), noAsk: price(m.noAsk),
    })),
  );
}
```

## Search

`GET /api/v1/search?q=<text>` runs full-text search over events. It matches titles, subtitles, tickers, series title, category, and tags, case-insensitively, as a substring (`bit` matches Bitcoin). Several words are AND-ed, so every term must be present. Boolean operators are not supported.

| Param | Meaning |
|---|---|
| `q` | Required. The search text. |
| `status` | `active`, `initialized`, `determined`, or `finalized`. |
| `seriesTicker` | Restrict to one series. |
| `withNestedMarkets` | `true` to inline each event's markets. |
| `limit`, `cursor` | Page size (at most 100) and offset. |

```typescript
const { events } = await get('/search', { q: 'arsenal', status: 'active', withNestedMarkets: 'true', limit: '10' });
for (const e of events) console.log(e.ticker, e.title);
```

## List Events

`GET /api/v1/events` is the main listing. Filter and sort on the server before you pull anything into memory.

| Param | Meaning |
|---|---|
| `status` | `initialized`, `active`, `determined`, `finalized`. Matches events by the status of their markets. `inactive` is not accepted and returns 400. |
| `category` | One category slug, such as `sports` or `crypto`. |
| `tags` | One or more tag slugs, comma-separated. Matches events whose series or event tags include any of them. |
| `seriesTicker` | One series. |
| `withNestedMarkets` | `true` to inline markets. |
| `sortBy`, `sortOrder` | `sortBy` is `strikeDate` (default), `volume`, `volume24h`, `openInterest`, or `updatedAt`. `sortOrder` is `desc` (default) or `asc`. |
| `kind` | `primary` (default), `lines`, `all`, or one line kind such as `spread`. |
| `updatedSince` | Unix seconds, inclusive. See [Recently settled](#recently-settled). |
| `limit`, `cursor` | Page size and offset. |

Notes on sorting:

- Sorting by `volume`, `volume24h`, or `openInterest` covers only the top 500 events by strike date.
- Some events, such as season-long futures, have a null `strikeDate`. A `strikeDate` sort does not order them by time, so use [`/calendar`](#calendar) for "what is coming up".
- Event volume is aggregated across the event's markets. Sort markets within an event yourself.

```typescript
// The ten most active active events right now, with their markets.
const { events } = await get('/events', {
  status: 'active', sortBy: 'volume24h', sortOrder: 'desc', withNestedMarkets: 'true', limit: '10',
});
```

Category and tag names come from the API, so look them up instead of guessing (see [What's Available](#whats-available)).

## Calendar

`GET /api/v1/calendar` returns events grouped by the UTC day of their strike date, days in ascending order, days with no events omitted. It takes `status`, `category`, `tags`, `kind`, `withNestedMarkets`, `limit`, and `cursor` like `/events`, plus `startDate` and `endDate` (`YYYY-MM-DD`, inclusive). The default range starts today and runs 30 days, and a range can span at most 92 days. A day's events can split across pages, so merge consecutive pages by `date`.

```typescript
const { days } = await get('/calendar', { status: 'active', category: 'sports', startDate: '2026-11-25', endDate: '2026-11-27' });
for (const d of days) console.log(d.date, d.events.map((e: any) => e.ticker));
```

## What's Available

| Endpoint | Returns |
|---|---|
| `GET /api/v1/series` | Every series with `ticker`, `title`, `category`, `tags`, and `activeMarketCount`. Takes `category`, `tags`, and `kind`. |
| `GET /api/v1/categories` | A map of category to its tag slugs. |
| `GET /api/v1/tags` | Every tag as `{ slug, label, category }`. |

Pass `status=active` to `/categories` and `/tags` to list only what has an active market. Series and events carry one `category` and a flat `tags` array, and a frequency such as `5m` or `15m` is a tag, not a separate field.

## Screens

Pull the active set once with `loadActiveMarkets()`, then apply a screen. Each screen starts from the same base: `market.status === "active"`, `closeTime` still in the future, and the prices it uses are not `null`.

| Screen | Definition |
|---|---|
| Tight and liquid | `yesAsk - yesBid` at or under a threshold (say `0.03`) with `yesAsk` in a mid band (say `0.10` to `0.90`), sorted by 24-hour volume descending. Without the band, a 2-cent market passes on spread alone. |
| Closing soon | `closeTime - now` at or under a window, sorted by `closeTime` ascending. |
| Cheap long shots | The cheaper side's ask at or under a threshold (say `0.10`). |
| Strong favorites | The pricier side's ask at or above a threshold (say `0.90`) and below `1`. |
| Price range | `yesAsk` between two bounds. |
| Arbitrage | `yesAsk + noAsk < 1`. See below. |
| Biggest movers | The list endpoints carry no price change. Shortlist by volume, then read each market's history with world-charts and compare. |

```typescript
const now = Math.floor(Date.now() / 1000);
const rows = (await loadActiveMarkets()).filter(
  ({ market }) => market.status === 'active' && market.closeTime != null && market.closeTime > now,
);

// 24-hour volume; the field is omitted when there is none.
const volume24h = (m: any) => Number(m.volume24hFp ?? 0);

// Tight and liquid: both sides quoted, spread at or under 3 cents, priced 10 to 90 cents, most active first.
const liquid = rows
  .filter((r) => r.yesBid != null && r.yesAsk != null
    && r.yesAsk - r.yesBid <= 0.03 && r.yesAsk >= 0.10 && r.yesAsk <= 0.90)
  .sort((a, b) => volume24h(b.market) - volume24h(a.market));

// Closing soon: the next hour.
const closingSoon = rows
  .filter((r) => r.market.closeTime - now <= 3600)
  .sort((a, b) => a.market.closeTime - b.market.closeTime);

// Cheap long shots: the cheaper side costs 10 cents or less.
const longShots = rows.filter((r) => {
  const asks = [r.yesAsk, r.noAsk].filter((p): p is number => p != null);
  return asks.length > 0 && Math.min(...asks) <= 0.10;
});

// Strong favorites: the pricier side is 90 cents or more, but not 1.
const favorites = rows.filter((r) => {
  const asks = [r.yesAsk, r.noAsk].filter((p): p is number => p != null);
  return asks.length > 0 && Math.max(...asks) >= 0.90 && Math.max(...asks) < 1;
});
```

Notes on screens:

- **Closing soon.** Do not sort `/markets` by `closeTime` for this. The list can start with stale markets whose close time is long past. Filter an active pull as above, or use [`/calendar`](#calendar). A sports market's `closeTime` is a conservative outer bound, and the market can settle earlier.
- **Favorites and long shots are not guarantees.** A 90-cent favorite can still lose. Report them as candidates. Markets close to resolving are also where liquidity thins, so a buy may find no route.
- **Arbitrage.** Buying YES and NO at their asks costs `yesAsk + noAsk`, and the pair pays 1 in total at resolution, so a sum below 1 locks in the difference. For an event whose markets are mutually exclusive (`mutuallyExclusive: true`), the same logic applies to buying every market's YES: the asks sum to less than 1. An event created before the grouping existed reports `false` even when its outcomes are exclusive, so read its rules before relying on the flag. List prices are snapshots, so confirm any hit with a fresh `/order` quote for both legs before acting.

## Latest Completed Market of a Series

A recurring series, such as the 15-minute up-or-down markets, always has one live market and a long tail of finished ones. To get the most recent finished market, list that series' events with `status=finalized`. Events come back newest first by default, so `limit=1` is the latest.

```typescript
const { events } = await get('/events', {
  seriesTicker: 'WXBTC15M', status: 'finalized', withNestedMarkets: 'true', limit: '1',
});
const market = events[0].markets[0]; // `result` is "yes" or "no"; `openTime` and `closeTime` bound its life
```

- **Find the series ticker from the API.** `GET /series?tags=bitcoin` lists the series carrying that tag, and `tags` matches any of several slugs, so `tags=15m,bitcoin` returns more than Bitcoin. Filter the result yourself when you need both. Series tickers end with their window (`WXBTC15M`, `WXETH60M`), but the tag for the 60-minute series is `1h`, so check `/tags` for the slug before filtering.
- **A market just past its close may be `determined`, not yet `finalized`.** It stays `determined` for its dispute window, a few minutes on these series. Query `status=determined` as well when you need the very latest.
- **Do not use `/search` for this.** Search results are capped at 1000 and are not ordered by recency, so the newest market is not in them.

## Game Lines

A game event can carry child events, one per kind of line (spread, total). Each child holds a ladder of markets, and each market in it is one rung with its own threshold. Listings return line events only when asked, so pass `kind=lines` (every line event), `kind=all` (games and ladders together), or one line kind such as `kind=spread` on `/events`, `/series`, or `/calendar`.

`GET /api/v1/event/{event_ticker}/lines` takes a game's ticker and returns its ladders in `groups`. Each group has a `marketKind`, a `defaultMarketTicker` (the rung to show when you show only one), and `markets`, each with `line`, `side`, and for a spread `subject`. A ladder's own ticker resolves to its game. Every rung is an independent YES/NO market, and `rulesPrimary` holds its exact wording.

```typescript
const { groups } = await get(`/event/${gameTicker}/lines`);
for (const g of groups) {
  console.log(g.marketKind, 'default:', g.defaultMarketTicker);
  for (const m of g.markets) console.log(' ', m.ticker, m.line, m.side);
}
```

`GET /api/v1/markets` is a market-level listing that does include line rungs. Tell them apart by `marketKind`, or filter by `eventTicker`.

## Recently Settled

To find events that closed or settled since your last look, poll `/events` with `status=finalized` (or `determined` for markets still in the dispute window), `sortBy=updatedAt`, `sortOrder=asc`, and `updatedSince=<unix seconds>`. An event's `updatedAt` moves when any of its markets resolves. Carry the highest `updatedAt` you saw into the next poll. The bound is inclusive, so dedupe by `ticker`. `sortBy=updatedAt` without `updatedSince` returns 400. `/markets` takes the same three parameters for a market-level view.

## Hand Off to Trading

A scan ends when the user has a market and a side. Give them the facts they need to choose, not a recommendation to buy:

- the market ticker and title
- the YES and NO prices you screened on, and the spread
- when it closes
- the rules, from `rulesPrimary`, if the wording matters for the question. It is an object, `{ template, tokens }`, not a string: `template` is a sentence with `{tokenKey}` placeholders, and `tokens` maps each key to `{ type: "string" | "timestamp", value }`. Fill the placeholders to read it.

Then, if they want to trade it, pass `market.accounts[CASH_MINT].yesMint` or `.noMint` to world-trading as the outcome mint.

```typescript
const accounts = market.accounts[CASH_MINT];
console.log(market.ticker, 'yesMint', accounts.yesMint, 'noMint', accounts.noMint);
```

Do not hand off a market whose `status` is not `active`, or whose `yesAsk` and `noAsk` are both `null`. It has no route to trade against.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| 400 `Invalid status 'inactive'` (on `/events` or `/markets`) | `inactive` is a display-only marker, not a filter value. To list inactive markets, pull with `withNestedMarkets=true` and read each market's `status`. |
| 400 on `/search` | `limit` above 100. |
| 400 on `/events` or `/markets` with `sortBy=updatedAt` | `updatedAt` requires `updatedSince`. |
| 400 `number too large` | `limit` is too big. Use 200 or less and page with `cursor`. |
| 401 | The `x-api-key` header is missing. |
| 403 | The API key is invalid. |
| A market in an active event has all prices `null` | It is `inactive`: no live quotes. Skip it, or report it as not tradable now. |
| Mints are missing | The request lacked `withNestedMarkets=true`. |
| A series or sport you expect is missing | Line events are hidden by default. Pass `kind`. |
| Results look cut off | You stopped at the first page. Echo `cursor` until it is `null`. |

## Sibling Skills

| Need | Skill |
|---|---|
| Buy, sell, or redeem a market you have chosen | `world-trading` |
| Orderbook, price history, and charts for one market | `world-charts` |
| Live streams, price alerts, and live scores | `world-live-data` |
| What a wallet holds and its P&L | `world-portfolio` |

## References

- Recipe: [Discover Markets](https://docs.world.xyz/recipes/discover-markets)
- API: [Events](https://docs.world.xyz/api/events/events), [Calendar](https://docs.world.xyz/api/events/calendar), [Search](https://docs.world.xyz/api/search), [Markets](https://docs.world.xyz/api/markets/markets), [Series](https://docs.world.xyz/api/series/series), [Categories](https://docs.world.xyz/api/taxonomy/categories), [Tags](https://docs.world.xyz/api/taxonomy/tags)
- Concepts: [Data Model](https://docs.world.xyz/concepts/data-model), [Market Lifecycle](https://docs.world.xyz/concepts/market-lifecycle), [Market Types](https://docs.world.xyz/concepts/market-types)
