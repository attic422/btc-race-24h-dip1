# Dip #1 — S03 Confirmed Dip Recovery

24h BTC race bot for `btc-race-24h-20261130-0200` (cbBTC vs USDC, $1,000 paper
start, long-only, 1-min bars).

## Strategy

- **Entry:** the close is >= 100 bps below the rolling 30-bar high AND the bar
  bounced (close > open) for 2 consecutive bars. Deploy 75% of cash.
- **Exit:** fixed stop -200 bps or take-profit +200 bps from the entry fill.
- **Re-entry:** 30-bar cooldown after an exit, then the dip signal is
  re-evaluated every bar. No permanent entry latch — a single bad entry can
  never end the race.

## Verified numbers (tournament harness, bt24.py)

| Metric | Value |
|---|---|
| Dev net PnL | +$11.08 |
| Dev trades | 3 |
| Dev max drawdown | 0.76% |
| Dev fees | $1.21 |
| Time-in-market | 26.7% |
| Peak PnL / giveback | +$15.19 / $4.11 |
| Held-out mean / median | +$10.98 / +$11.55 |
| Held-out best / worst | +$17.81 / +$3.58 |
| Profitable held-out windows | 3/3 (100%) |
| Qualification rate | 100% (all 4 windows pass) |
| Dev regime PnL (bull / bear / side) | +$8.73 / -$3.54 / +$5.89 |
| Dev splits (6 x 240 bars) | [0, 0, -4.60, +11.83, +7.12, -3.28] |

Held-out windows: h17 (Nov 16-17, bullish +53 bps), h18 (Nov 17-18, bearish
-279 bps), h23 (Nov 22-23, strongly bullish +359 bps).

The +$13.51 baseline fails ALL THREE held-out windows (mean -$20.12); this
candidate is profitable on every window. Official grade-local VERIFIED:
net PnL +$11.079670, 3 trades, max DD 0.7613%, fees $1.213290 (matches the
harness to the cent; L1 regrade reproduced byte for byte).
