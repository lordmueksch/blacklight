# Blacklight — find the Hyperliquid & Polymarket traders actually worth copying

**Blacklight** ([blacklight.observer](https://blacklight.observer/)) tells you which Hyperliquid and Polymarket traders would actually make *you* money if you copied them — not just which ones look good on a PnL leaderboard. Read-only, a web app plus an open [MCP endpoint](https://blacklight.observer/mcp) for AI agents.

A leaderboard ranks by profit, but profit doesn't tell you whether *you'd* get the same result following along. Copy the wrong wallet and its edge — leverage, speed, or luck — doesn't come with you, and you lose. Blacklight scores the thing that actually matters: **would the returns hold up if you copied it**, after copy-lag, fees, de-levering, and execution — and hands you the ones that would.

## What it finds

We analyzed the full Hyperliquid leaderboard (~39,000 accounts) and ~850 of the most active Polymarket wallets. The pattern is consistent:

- **Hyperliquid:** of the wallets that even *look* followable, only around **1 in 5** actually hold up once you model how a real copier would do — the rest look great on PnL and come apart the moment you follow them.
- **Polymarket:** far harsher — the large majority of profit sits with market-makers whose fills you simply can't reproduce, so only a **tiny fraction** are genuinely worth following. The value is telling those few apart from the "winners" that are really traps.

*(Exact counts drift a little day to day as the data re-runs; live numbers on the site.)*

Live, auto-updated: **https://blacklight.observer/the-call**

## Why most "top traders" can't be copied

Three structural edges don't transfer when you mirror the trades:

| Edge | Why copying fails |
|---|---|
| **Market-making** | The profit is queue priority / spread capture. By the time the fill is public, the price has moved. |
| **Speed / latency** | At-close & in-play sniping is stale the instant it's visible. |
| **Leverage** | Headline returns vanish when de-levered to a size you'd actually run. |

## How the Realizability Score works

A score from 0–100, built as a product of gates — every one has to pass, because a single weak link (the "edge" is really just leverage, say) sinks the whole thing:

- **copy-lag survival** — captured return at a realistic follower lag ÷ leader return (simulated on candle data)
- **de-levered quality** — normalize to 1× before scoring
- **alpha vs BTC-beta** — strip out "you just levered crypto"
- **regime robustness** — penalize single-regime samples
- **persistence** — one big win ≠ a repeatable edge
- **Polymarket** also gates on adverse-selection and **execution** (maker fills are unfollowable → near-zero)

Each wallet's full breakdown — maker/taker reconstruction, drawdown, de-levered return, the binding factor — is at [blacklight.observer](https://blacklight.observer/).

## For developers / AI agents

Open MCP (Model Context Protocol) endpoint, no auth: **`https://blacklight.observer/mcp`**
Tools: `find_copyable_traders`, `find_vaults`, `find_pm_traders`, `analyze_wallet`. REST API at `/api/v1`.

## Notes

Public on-chain / API data only. No custody, no execution, no account. Not affiliated with Hyperliquid or Polymarket. **Not financial advice** — research tooling.
