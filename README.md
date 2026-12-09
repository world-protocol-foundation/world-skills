# world-skills

Skills that teach AI agents to build with **World**, a Solana-native prediction market. Trade YES/NO outcome tokens on real-world events, 24/7, with onchain settlement. You stay in control of your wallet: World never holds your funds.

## Skills

| Skill | You say | What it does |
|---|---|---|
| [`world-market-scanner`](skills/world-market-scanner/README.md) | "Find me a market" | Search, browse, rank, and screen markets. Read-only. |
| [`world-trading`](skills/world-trading/README.md) | "Buy, sell, or redeem" | Quote, sign, submit, and confirm a trade. |
| [`world-browser-trading`](skills/world-browser-trading/README.md) | "Add a buy button to my site" | Trade from a web app with the user's connected wallet. Spends real funds. |
| [`world-charts`](skills/world-charts/README.md) | "Add a chart to my app" | Probability lines, candlesticks, spreads, and market lists. |
| [`world-portfolio`](skills/world-portfolio/README.md) | "What do I hold, and am I up?" | Positions, activity, and realized and unrealized P&L for a wallet. Read-only. |
| [`world-live-data`](skills/world-live-data/README.md) | "Show live prices and scores" | Streaming prices and sports scores for tickers, scoreboards, and alerts. Read-only. |

Each skill folder has a README with prompts you can copy.

## Install

```bash
npx skills add world-protocol-foundation/world-skills
```

Or point your agent at a skill's `SKILL.md` directly.

## Credentials

Every request needs a World API key in the `x-api-key` header. [Request one](https://docs.world.xyz/api-access/api-keys). Trading also needs a Solana RPC endpoint and a signer, and the skill says what the signer must do, so you can bring your own.

## Docs

The skills work on their own. For field-level reference, add the World docs MCP:

```bash
claude mcp add --transport http World https://docs.world.xyz/mcp
```

## Compliance

Builders are responsible for enforcing geographic restrictions in their applications, including geo-blocking the United States and other restricted jurisdictions. Failure to enforce these restrictions may result in revocation of API access. See the [World Restricted Countries list](https://docs.world.xyz/countries).
