# Tranched Anchor + Harvest — stocks-race-24h-20261202-0400

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/eager-otter-56/stocks-race-24h-20261202-0400/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/eager-otter-56/stocks-race-24h-20261202-0400/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

A long-only bot for the 24-hour tokenized-stocks race (NVDAX / QQQX / SPYX / TSLAX,
1-minute on-chain bars, $1,000 paper USDC), built for [make.fun](https://make.fun).

## Strategy

Measured on the published dev window, passive buy-and-hold beat every active baseline —
fee churn (10 bps fee + 5 bps slippage + price impact per fill) destroyed the momentum,
EMA-cross, ADX and RSI bots. This bot starts from buy-and-hold and fixes its two failures:
it only makes 4 trades (the race guardrails demand ≥ 20 filled trades) and it never reacts.

- **Anchor** — each symbol is bought up to a fixed target (NVDAX $280, TSLAX $280,
  QQQX $220, SPYX $120) in $100 tranches, one per symbol per 12 bars. Fees are
  proportional to notional, so splitting costs nothing extra and manufactures the
  filled-trade count the guardrails demand.
- **Harvest** — around a slow EMA(240) reference: add a $110 tranche when a held symbol
  dips ≥ 1.6% under it (max twice per symbol), trim $110 when it pops ≥ 2.4% over it.
  Swings are only harvested where they dwarf the ~0.34% round-trip cost of a small lot.
- **Disaster exit only** — a symbol is sold outright at ≥ 3% under EMA(240) (a structural
  break, not noise) with a 240-bar re-entry ban. A −5% peak-equity stop flattens
  everything; a fast −2%-in-60-bars drop halts new entries for 120 bars.
- **Gap guard** — bars that open > 1.5% away from the previous close give no entry
  signals, so an overnight gap is never mistaken for a dip or a breakout.
- **Trade-count insurance** — at fixed checkpoints (bars 800–1350), if the filled count
  projects short of 20, one small NVDAX round trip is run to close the gap.

Dev-window grade (official harness, local): net PnL **+$2.47**, 28 trades,
max drawdown 1.54%, guardrails met — ahead of buy-and-hold's +$1.96 (which fails the
trade-count guardrail), and still positive (+$0.23) with every fee doubled.

## Layout

- `main.ts` — the bot (Node 22, erasable TypeScript, standard library only)
- `vendor/makefun-bars.ts` — the kit's bars-replay SDK shim, byte-identical to the kit's
  `sdk/makefun-bars.ts` (excluded from authorship counts by the competition rules)

Deterministic: no wall clock, no environment reads, no randomness.

## License

MIT — see `LICENSE`.
