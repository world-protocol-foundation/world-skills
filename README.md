# world-skills

Claude Code skills for the **World** prediction-market API.

World is a Solana-native, **self-custodial** prediction market protocol — trade YES/NO contracts on real-world questions across sports, crypto, politics, and culture. Markets run 24/7, trades settle in seconds and verify onchain, your wallet signs every trade (World holds no funds or positions on your behalf), and YES/NO outcomes are standard SPL tokens you can compose into yield, lending, or hedging products.

These skills give Claude Code agents the tools to trade, discover markets, stream prices, analyze portfolios, compute P&L, and collect builder fees — all through the World REST and WebSocket APIs.

---

## Skills

| Skill | Purpose |
|---|---|
| `world-trading` | Buy and sell outcome tokens via `/order`. |
| `world-market-scanner` | Discover events, markets, and series that match a criterion. |
| `world-market-data` | Orderbook, trades, prices, candlesticks, history, crypto/data-stream prices, and live WebSocket streams for a known market. |
| `world-portfolio` | Snapshot a wallet's holdings: positions, current value, and redeemable winners. |
| `world-pnl` | Realized and unrealized P&L from a wallet's trade history, with cost-basis methods. |
| `world-platform-fees` | Take a builder fee on trades via `platformFeeScale`. |
| `world-account-maintenance` | Reclaim SOL rent from a wallet's emptied outcome-token accounts after settlement. |

---

## Install / Use

Each skill is a file at `skills/<skill-name>/SKILL.md`. Skills are discovered and loaded by an agent (e.g. Claude Code) — point Claude at the relevant file, or include its contents in your system prompt.

```
skills/
  world-trading/SKILL.md
  world-market-scanner/SKILL.md
  world-market-data/SKILL.md
  world-portfolio/SKILL.md
  world-pnl/SKILL.md
  world-platform-fees/SKILL.md
  world-account-maintenance/SKILL.md
```

Reference individual skill files directly when prompting Claude, or load them all at session start.

---

## World Docs MCP

Add the World documentation MCP server so the agent can pull live API docs:

```bash
claude mcp add --transport http World https://docs.world.xyz/mcp
```

## How the skills and the MCP fit together

The skills are self-contained — they call the World REST and WebSocket APIs directly, so they work on their own. The World docs MCP is an **optional companion**: it gives the agent live access to the full API reference, so when a skill defers a field-level detail (exact response schemas, every query parameter), the agent can look it up against current docs instead of guessing. **Skills capture the workflow; the MCP provides the reference.**

---

## API Key

An API key is **required** for every request, sent in the `x-api-key` header. Request one at the [World API access docs](https://docs.world.xyz/api-access/api-keys).

---

## Environment Variables

Set these before running any skill:

| Variable | Description | Value |
|---|---|---|
| `WORLD_PREDICTION_MARKETS_API_URL` | Metadata API base URL | `https://api.world.xyz/` |
| `WORLD_TRADE_API_URL` | Order/Trade API base URL | `https://quote-api.world.xyz` |
| `WORLD_PREDICTION_MARKETS_WS_URL` | WebSocket base URL | `wss://api.world.xyz/api/v1/ws` |
| `WORLD_API_KEY` | **Required.** Your World API key ([request one](https://docs.world.xyz/api-access/api-keys)) | — |
| `RPC_URL` | Solana RPC endpoint | — |
| `SOLANA_PRIVATE_KEY` | Solana wallet private key | — |

---

## Compliance

Builders are responsible for enforcing geographic restrictions in their applications — including geo-blocking the United States and other restricted jurisdictions. Failure to enforce these restrictions may result in revocation of API access. See the [World Restricted Countries list](https://docs.world.xyz/countries) for the current list of restricted jurisdictions.
