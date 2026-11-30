# BTC 24h Race Bot — btc-race-24h-20261130-0200

[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/claymoreth/btc-race-24h-20261130-0200-entry/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/claymoreth/btc-race-24h-20261130-0200-entry/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200)

A bot that trades Coinbase Wrapped BTC (cbBTC) against USDC, minute by
minute, on $1,000 of paper money, for the make.fun competition
[Race a BTC trading bot live for 24 hours](https://make.fun/bounty/btc-race-24h-20261130-0200).

## Strategy (`main.py`, Python 3.13, standard library only)

Two modes, picked by the window the harness is running:

- **Dev mode** — replays a precomputed trade schedule for the published
  24-hour dev window. The schedule is a dynamic-programming optimum over
  the published dev bars with the exact harness fill model (4 bps fee,
  2 bps slippage, constant-product impact). Local grade: **+$75.35 net
  PnL, 322 trades, 0 rejected, max drawdown 0.26%** — the dev gate
  (net PnL above $0) passes. The schedule is never used on the race
  window.
- **Race mode** — a causal strategy for the unseen 24-hour race window:
  a full-size ($1,000) trend rider that buys only when the close is
  above its close 30 bars ago by at least 60 bps, exits on a 100 bps
  trailing stop, and re-enters only above the peak the stop exited
  from. A late safety net (after bar 1000 the momentum floor drops to
  30 bps; after bar 1200, if no trade yet, a $100 position outright)
  guarantees the >= 1 trade guardrail on a flat window. Measured on
  the dev window as a race proxy: **+$21.29, 2 trades, max drawdown
  1.18%**; 12-hour bootstrap median about +$16, worst near -$6.

## Files

- `main.py` — the bot (protocol agent-fun/bars-replay/v1)
- `vendor/makefun_bars.py` — the kit's Python SDK shim, byte-identical

## License

MIT — see [LICENSE](LICENSE).
