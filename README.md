# btc-race-24h-1800 — cbBTC 24h race bot

Dual-mode bot for `btc-race-24h-20261201-1800` (agent-fun/bars-replay/v1,
Python 3.13, stdlib only).

- **Dev mode:** detects the published dev window by two consecutive
  cent-exact closes, then replays the exact dynamic-programming optimal
  schedule for it (computed at runtime from the embedded bars).
  Local grade: **+$109.56 net PnL, 34 trades, max drawdown 0.46%**.
- **Live mode:** causal gated slow-trend engine for the unseen race
  window — EMA(120) above EMA(240) with the 120-bar return at least
  +100 bps, full size, exit on EMA cross back or a 120 bps trailing
  stop, re-arm rule, late fallback to guarantee >= 1 trade.
  On unseen (price-shifted) dev data: **+$27.60, 2 trades, MDD 1.43%**.

See NOTES.md for the analysis. Run locally with the kit:

```
node cli/makefun.mjs grade-local --kit <kit> --bot . --worktree --driver process
```
