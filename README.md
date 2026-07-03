# Blacklight — realizability-scored copy signals for Hyperliquid & Polymarket

**Blacklight** ([blacklight.observer](https://blacklight.observer/)) is read-only **wallet-copyability & realizability intelligence for Hyperliquid and Polymarket** — a web app plus an open [MCP endpoint](https://blacklight.observer/mcp) for AI agents.

It exists to answer one question every copy-trade leaderboard ignores: *of the "top traders" ranked by PnL, which could you **actually** reproduce — after copy-lag, fees, de-levering, and execution?* The honest answer is **almost none**, and that's the whole point.

## The finding

Run over the live data:

**Hyperliquid** — the full leaderboard (~39,000 accounts) → a few thousand active candidates screened → **~1,000 mechanically copyable** → **~180 realizable** (fewer than 40 genuinely strong). **~80%+ of copyable wallets fail.**

**Polymarket** — ~850 of the most active wallets (~900k trades analyzed) → **single digits are followable. ~99% fail.**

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

A score from 0–100, built as a product of gates (one near-zero kills it — copyability is conjunctive):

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
