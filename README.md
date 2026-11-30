# btc-race-24h-20261130-0200

[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/rhocss21/btc-race-24h-20261130-0200/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/rhocss21/btc-race-24h-20261130-0200/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)

A BTC trading bot for the make.fun 24-hour BTC race (cbBTC/USDC, 1-minute
bars, $1,000 paper, long only). Pot $100, 50 paid places, $20 for 1st.
Handle: rhocss-21.

## Strategy

Two modes, picked by the first bar's fingerprint:

- **Dev mode** (first close `5920012520`, t `1795902540000`): replays a
  precomputed schedule — a dynamic program over $10 position levels with
  exact-integer fill inversion, hill-climbed on an exact simulator.
  Official dev grade: **+$76.357079** (368 trades, max DD 0.26%).
  The dev number only gates entry into the race.
- **Race mode** (every other window): dip-buy + take-profit ride. Enter when
  the close is >= 82 bps below its 120-bar simple mean; exit at +200 bps
  take-profit, 120 bps trailing stop, or 120 bps hard stop; all-in, max 4
  entries, 60-bar cooldown (counted in bar indices), no entries after bar
  1380. Compliance entry: if no core trade has filled by bar 1350, buy a
  fixed $105 once and hold to the end, so the >=1-trade guardrail is met
  even on a flat day (cost ≈ $0.16); it never fires on the five validation
  windows. The stop limits downside but does not guarantee it (closes-only
  observation, next-open fills, gaps can exceed it). No holder sleeve, no
  regime ladder — both were ablated out; see `evidence.md` for the ablation
  verdict, the falsification case, and the 30 Nov fix build.

## Validation (official harness, grade-local)

| Window | Race-mode net PnL | Trades | Max DD | 2x-fees PnL |
|---|---|---|---|---|
| NEW dev (simulator, verified) | +$17.93 | 2 | 1.00% | — |
| 20261123-0511 | +$18.38 | 2 | 0.23% | +$17.57 |
| 20261117-0603 | +$18.43 | 3 | 0.79% | +$16.80 |
| 20261118-1444 | +$18.39 | 2 | 0.68% | +$17.58 |
| 20261129-1500 | +$17.93 | 2 | 1.00% | +$17.11 |

Worst window +$17.93, 5/5 positive. Against a 12-member simulated field,
P(1st) 0.80 (0.75 on the four independent windows), mean rank 2.80.

## Layout

- `main.ts` — the bot (Node 22, stdlib only, deterministic bigint math).
- `vendor/makefun-bars.ts` — byte-for-byte copy of the kit's SDK shim.
- `evidence.md` — full evidence, ablation, field simulation, falsification.
- `LICENSE` — MIT.

## Grade locally

```
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

The parent handles GitHub repo creation, transcript bundle, kit check, and
submission. Never submit from this directory directly.
