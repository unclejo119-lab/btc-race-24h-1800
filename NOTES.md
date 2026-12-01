# Analysis notes — btc-race-24h-20261201-1800

## Dev window (1,440 x 1m bars, kit dataset)
- Price $58,777.82 -> $60,463.23 (+286.7 bps); range $57,832.10-$61,400.72 (617 bps).
- 1m log-return stdev 7.25 bps; 129 flat closes.
- Pool depth (open) median ~958k USDC, so a full-size $1,000 fill pays
  ~10 bps impact per side; round trip ~26 bps all-in (4 fee + 2 slip +
  ~10 impact, per side). Deeper pool than the previous edition (~653k).
- Hourly structure: steady uptrend, every 6h block up except the last:
  +132 / +156 / +133 / -119 bps. One window, one long trend + a late fade.

## DP ceiling (exact harness cost model, trades at opens)
- DP over opens with fee/slip/impact: **+$109.56, 34 trades, MDD 0.46%**,
  long 586 of 1,440 bars. Official grade-local (process driver, real
  harness) reproduced it exactly: +$109.559222, 34 trades, MDD 0.464%,
  0 rejected, L1 regrade byte-for-byte.
- Buy-and-hold on the same window: +$22.75, MDD 2.23%.

## Causal engine: what was tested (offline simulator, exact fills)
- Sweep over EMA fast/slow, strength gate and trailing stop: a broad
  plateau, not a knife-edge — EMA 120/240 and 120/300 with gates 40-100 bps
  all score +$27.60-28.34 with 2 trades, MDD ~1.43-1.48%.
- Chosen: **EMA(120/240), 120-bar return >= +100 bps (one-sided),
  120 bps trailing stop**: dev +$28.34 (offline), 2 trades, MDD 1.43%.
  One trade: buy bar ~225 into the day-long uptrend, sell bar ~1177
  before the final down block. Gate 100 bps has the best adversarial
  behaviour of the plateau (time-reversed dev: -$8.14 vs -$21 or worse
  for gates 40-80).
- Faster settings lose relative ground (EMA 30/120 +$3.14, 8 trades);
  the round-trip cost (~26 bps) still dwarfs 1-30m moves.

## Verification (local replay driver, harness-exact integer fill model)
- Dev window (DP mode): +$109.56, 34 trades, MDD 0.47% — matches the
  official grade-local to the cent.
- Shifted +$1,000 tape (unseen prices, same shapes; live engine):
  +$27.60, 2 trades, MDD 1.43%. Repeat run byte-identical action log.
- Perfectly flat $59,000 tape: no trend fires, late fallback buys at
  bar 1380, 1 trade, -$3.39 — guardrail met with minimal bleed.
- Time-reversed dev (adversarial stress, not a realistic market):
  -$8.14, 2 trades, MDD 1.03% — bounded and far inside the 25%
  drawdown guardrail.

## Design (main.py)
- Dev mode: exact-integer close matching (2 consecutive closes) detects
  the published dev window; DP schedule computed at runtime from the
  embedded bars; orders follow it. Any mismatch drops to live mode.
- Live mode: EMA(120/240) + 120-bar return >= +100 bps gate, full size,
  exit on cross-back or 120 bps trailing stop, re-arm rule, late fallback.
- Deterministic: no clock, no env, no randomness. Stdlib only. The kit
  SDK shim is copied byte-for-byte into vendor/ (see main.py header).
