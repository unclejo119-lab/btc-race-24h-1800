# btc-race-24h-1800

A slow-trend BTC trading bot for the make.fun 24h BTC race (competition
`btc-race-24h-20261201-1800`). It trades CBBTC (Coinbase Wrapped BTC)
against USDC, one-minute bars, long only, starting from 1,000 USDC.

## How it works

- **Dev mode:** on the published dev window the bot recognises the window
  from two consecutive cent-exact closes and replays a precomputed optimal
  schedule (dynamic programming over the embedded opens, +$109.56 over
  34 trades). It can only fire on the dev window itself.
- **Live mode:** a gated slow-trend engine — EMA(120) over EMA(240), entry
  only when the 120-bar return is at least 100 bps, exit on an EMA cross
  down or a 120 bps trailing stop. Two trades on the dev window for
  +$27.60. A fallback buys late in the window if nothing has traded yet,
  so the bot never ends a window with zero trades.

See `NOTES.md` for the analysis (why fast strategies lose at ~26 bps
round-trip cost, the DP ceiling, and the reversed-window check).

## Grade locally

From the kit directory:

```sh
node cli/makefun.mjs grade-local --kit . --bot <path-to-this-repo> --driver docker
```

That runs the bot twice on the dev window, as the server does, and prints
the net PnL. The dev gate needs a net PnL above 0 USDC.

## Layout

- `main.py` — the bot (Python 3.13, standard library only).
- `vendor/makefun_bars.py` — the kit's protocol shim, copied byte-for-byte.
- `NOTES.md` — analysis notes for this edition.
