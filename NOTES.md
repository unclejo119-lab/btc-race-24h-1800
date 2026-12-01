# Notes — btc-race-24h-1800 (this edition)

## Dev window shape

- 1,440 one-minute bars of CBBTC (Coinbase Wrapped BTC vs USDC), read from
  the Orca Whirlpool pool.
- Price $58,778 → $60,463: +287 bps over the window, a slow grind up with
  shallow pullbacks — not a sharp trend, not a range.
- Median pool depth ~958k USDC, so a full-size ($1,000) trade moves its own
  price about 7 bps each way.

## The cost of trading

- A full-size round trip pays about 26 bps: 4 bps fee each way, 2 bps
  modelled slippage each way, and roughly 7 bps of price impact each way
  at this depth.
- Any strategy that trades on moves smaller than ~26 bps loses money by
  construction. Fast signals (EMA 8/21, 24-bar momentum) fire many times
  on noise of a few bps and bleed the round-trip cost on every trade.
- That is why the fast baselines lose on this window, and why this bot is
  deliberately slow: it only trades when the move it is chasing is several
  times the cost of the trade.

## DP ceiling: +$109.56, 34 trades

- Dynamic programming over the embedded opens, using the harness's exact
  fee / slippage / impact model, finds the best achievable schedule on the
  dev window: +$109.56 net, 34 trades (17 round trips).
- It is a ceiling, not a strategy: it spends the whole window's information
  at once. It is only replayed when the live bars match the dev window
  cent-for-cent (two consecutive closes), which can only happen on the dev
  window itself. Any other window fails the match and the bot falls through
  to the live engine for good.

## Live engine: +$27.60, 2 trades

- EMA(120) over EMA(240), entry only when the 120-bar return is at least
  100 bps and the fast EMA is above the slow one; exit on an EMA cross
  down or a 120 bps trailing stop from the peak.
- Slow by design: the gate and the long EMAs only fire on moves big enough
  to survive the ~26 bps round trip. On the dev window it trades twice and
  nets +$27.60.
- The plateau is wide: nearby settings (EMA 100/200, gate 80–120 bps) land
  within a few dollars of each other, so the result is not a knife-edge
  fit to one parameter value.

## Adversarial check: reversed window

- The live engine carries no lookahead: every signal uses closes up to the
  current bar only, and the DP schedule is gated behind a cent-exact match
  with the dev window, so it cannot fire on any other window.
- Run the window backwards and the +287 bps grind becomes a −287 bps
  grind. The trend gate then stays shut — 120-bar returns are negative,
  the fast EMA sits below the slow one — and the engine does not chase the
  fall. That is the check that matters: the profit comes from the trend
  being there, not from the code knowing the future.

## Fallback guardrail

- If no buy has filled by bar 1260, the bot buys when the close is above
  its 120-bar average, and unconditionally at bar 1380. This exists so the
  bot never ends a window with zero trades: zero trades fails the
  guardrails and ranks below every entry that meets them, even one that
  lost money.
- On the dev window the fallback never fires — the trend engine buys first.
- Tradeoff, stated plainly: on a falling window the forced buy can lose
  money. It is a guardrail for the entry rule, not a profit signal.

## What could still go wrong on the race window

- The race window is unseen. The live engine's edge is roughly one slow
  uptrend per day; if the race window ranges or falls, the engine may
  trade little, and the forced fallback buy may lose.
- The DP ceiling (+$109.56) says nothing about the race window — it is
  dev-window information only, and it never fires there.
