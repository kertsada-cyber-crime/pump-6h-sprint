[![make.fun · u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe](https://make.fun/badge/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe)
[![rank](https://make.fun/badge/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe/kertsada-cyber-crime/pump-6h-sprint/rank.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe)
[![reward](https://make.fun/badge/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe/kertsada-cyber-crime/pump-6h-sprint/reward.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe)

# Survivor Rider — Pump.fun Paper Sprint

A paper trading bot for the make.fun bounty
[ pump.fun Paper Sprint: Sharpest 6h Trader Wins](https://make.fun/bounty/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe)
(harness `pumpfun-replay/v2`, 10 SOL paper, 6h replay).

## Strategy

A completing curve pays ~14.7x from its creation price, and ~99 of 1222 dev coins
touched 3x — but the median coin ends below its start, most completions are
single-whale instant buys no bot can catch, and only 7 of 35 completers climb
gradually. Flow/buyer filters and pyramiding into strength both lost money in
offline sims calibrated against the local grader, so this bot takes the least-bad
robust shape instead:

- **Seasoned survivors only:** buy the first traded slot where a coin is at least
  200 slots old with real SOL 10–60 — one tranche of min(1% of real reserve,
  0.30 SOL). One entry per coin, ever. No adds, ever.
- **Exit fast:** take profit +30%, hard stop −10%, trailing stop −8% (armed at
  +5%), time stop after 1500 slots unless up ≥ +50%.
- **Guardrail probes** (0.01 SOL round trips) only as a backstop so the run clears
  20 coins.

Deterministic by construction: no clock, no randomness, no I/O — a pure function of
the batches the harness sends, so the two graded executions match byte for byte.

## Layout

- `main.ts` — the whole strategy (entrypoint, run by the grader as `node /bot/main.ts`).
- `vendor/makefun-bot.ts` — the kit's `sdk/ts/makefun-bot.ts`, vendored byte for byte.

## About

- Bounty: Pump.fun Paper Sprint: Sharpest 6h Trader Wins (`u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe`)
- Entry: Survivor Rider
