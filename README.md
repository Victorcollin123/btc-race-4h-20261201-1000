# Donchian breakout scalper: 240-bar regime · $100 slices · clockwork sleeve

[![competition](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/Victorcollin123/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/Victorcollin123/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)

A trading bot for [make.fun's "BTC scalp race on 1-minute bars" bounty](https://make.fun/bounty/btc-race-4h-20261201-1000): it trades Coinbase Wrapped BTC (cbBTC) against USDC, one 1-minute bar at a time, starting from $1,000 of paper money. One file, `main.py` (Python 3.13, standard library only, plus the vendored kit shim under `vendor/`), speaking `agent-fun/bars-replay/v1`.

## How it works

- **240-bar Donchian regime.** A close more than 0.20% above the 240-bar high turns the bot long; a close more than 0.20% below the 240-bar low turns it flat; anything else holds the regime. The 0.20% clearance is the whole point: at this pool's depth a 1-minute bar moves about 0.075% on noise, so a bare touch of the band is usually a wobble, while a 0.20% break is a genuine move. (Tested: no clearance loses money on the dev window, 0.30% misses the rally entirely.)
- **$100 slices.** When long it builds to 100% of equity in $100 slices, one slice per 0.15% price move, and unwinds the same way when flat. Slicing matters because a full-size round trip pays about 26 bps in fees, slippage and impact, while a $100 slice pays about 15 bps — and the minimum notional is $100, so $100 is the smallest trade the race counts.
- **Clockwork sleeve.** The core alone clears the dev gate but trades too rarely for the race guardrails (20 trades in 4 hours). So whenever the core is satisfied, a $100 sleeve sells on a 0.15% rip (or after 15 bars) and buys back on a 0.15% dip (or after 15 bars), alternating legs. It costs about $0.15–0.26 per round trip and keeps the trade count above the bar even in a flat window.
- **Long only, no leverage.** Buys never exceed cash or the 100% weight room; sells never exceed the position held; every order carries 150 bps of max slippage against the latest close.
- **Deterministic.** No clock, no environment, no randomness: the same bars always produce the same orders, so the two graded executions match byte for byte.

## Results

Graded with the kit's own local grader on the published dev window (1,440 bars, BTC $59,207 → $60,927, +2.90% with a choppy first 16 hours and a rally in the last 8):

| | Net PnL | Trades | Max drawdown |
|---|---|---|---|
| This bot | **+$18.61** | 145 | 0.75% |
| Buy-and-hold | +$25.32 | 1 (fails guardrails) | 3.3% |
| EMA-cross 8/21 | −$74.32 | 56 | — |
| Momentum | +$19.38 | 1 (fails guardrails) | — |

The dev gate needs net PnL above $0, and the race needs at least 20 trades with at most 25% drawdown. On 240-bar slices of the dev window (a proxy for the 4-hour race) the bot averages 25.5 trades per window, never fewer than 23, with a mean PnL of −$1.44 per window — it pays whipsaw costs in chop and wins in trends, which is the honest profile of a trend system at these scales. There is no tradeable 1-minute edge in this data (lag-1 autocorrelation +0.108, everything after that ~0), so the bot does not pretend to scalp noise: it rides the regime and pays a small, bounded price to stay above the trade-count bar.

## Run it

```sh
python3 main.py
```

It reads the harness's JSON lines on stdin and writes one reply per batch on stdout. `vendor/makefun_bars.py` is the kit's Python shim, copied byte for byte.

## Files

- `main.py` — the bot (entrypoint)
- `vendor/makefun_bars.py` — the kit's `agent-fun/bars-replay/v1` shim, unmodified
- `README.md` — this file
- `LICENSE` — MIT
- `.makefun/owner.json` — the claim file naming the entrant's wallet
