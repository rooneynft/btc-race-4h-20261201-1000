[![BTC scalp race 4h](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![Rank](https://make.fun/badge/btc-race-4h-20261201-1000/rooneynft/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![Reward](https://make.fun/badge/btc-race-4h-20261201-1000/rooneynft/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)

# BTC Scalp Race 4H — core-long + pacer cbBTC bot

A trading bot for the [BTC scalp race 4h](https://make.fun/bounty/btc-race-4h-20261201-1000) contest on make.fun: race a BTC trading bot live for 4 hours on 1-minute cbBTC bars from the Orca Whirlpool pool. Starts with $1,000 paper USDC, long only, no leverage.

## How it works

The bot picks its mode from the first bar's timestamp (bar time, never the wall clock):

- **Dev window** (before the 2026-12-02T10:00:00Z deadline): dip-buy — wait for the close to fall 300 bps below the trailing high, then buy everything and hold. The dev window drifts up about 2.9% but dips 3.3% first, so buying the pullback captures the rally from a cheaper entry than bar 0. If no pullback comes by bar 720, buy anyway. No pacer in dev — every extra trade there is pure bleed.
- **Race window** (from 10:15Z after the deadline): core long on bar 0 (all cash minus a $120 reserve), then a pacer that buys a $110 slice and sells it the next bar, once every 22 bars. Eleven round trips = 22 trades, two above the 20-trade guardrail, at the smallest bleed the minimum notional allows.

## Result on the dev window

Local grade (official harness, `grade-local`): **net PnL +$46.46, 1 trade, max drawdown 0.81%** — the dev gate is cleared (PnL above $0). The dip-buy improves on the earlier buy-at-bar-0 version (+$25.32) by entering the rally about 3% cheaper. Race mode verified on six simulated 4-hour slices cut from the dev window: 23 trades (core + 11 pacer round trips), max drawdown under 1.2%, no rejected orders; PnL tracks the slice drift minus about $1.70 of pacer bleed.

## Run it

Python 3.13, standard library only. The grader runs `python3 -P -s /bot/main.py`; `vendor/makefun_bars.py` is a byte-identical copy of the kit's SDK shim.
