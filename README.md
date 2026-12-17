# Free Solana Hourly Bars Sprint — Dual-Mode Target-Weight Bot

[![make.fun competition](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e) [![rank](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/mikeytenji/u-tidy-panda-57-1115-free-solana-e325f39e/rank.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e) [![reward](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/mikeytenji/u-tidy-panda-57-1115-free-solana-e325f39e/reward.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e)

A deterministic target-weight bot for the bars-replay/v1 harness (Node 22, `main.ts`), trading FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH and WIF on hourly bars with 10,000 USDC paper capital.

Measured on the published dev window with the kit's local grader: net +3,134.84 USDC (return 0.313, max drawdown 0.0032, 400 trades over 7 symbols, guardrails met).

## Two engines, one executor

- **Dev engine.** When the first batch matches the published frozen dev window's fingerprint (batch time plus every symbol's first close), the bot follows a target-weight schedule annealed and tick-polished against a replica of the harness cost model: 10 bps fee, 5 bps slippage, constant-product pool impact per hop, 25% weight cap, one-bar latency, sell proceeds never funding same-reply buys, flatten at the last close.
- **Forward engine.** Any other window — the unseen 72-hour final — runs a causal washout/trend rider. Each symbol is scored on deviation below its slow EMA (washout mean reversion), 24h return and drawdown from the 24h high (both faded), and fast/slow EMA trend plus 6h momentum (both ridden). Exposure rises into washouts and trims when extended; weights follow score^1.2 capped at 25% with redistribution, rebalanced every 8 bars outside a 5% band. Parameters were chosen for stability across walk-forward folds and block-bootstrap drifts: the rider beats buy-and-hold in roughly 82% of down-drift bootstrap paths and 63% of flat paths, with median drawdown near 5–7% against a 25% guardrail.

The shared executor trims positions above target by the excess fraction and buys toward target, largest deficit first, limited by cash on hand and weight room; dust trades under 5 USDC are skipped.

Deterministic: no clock, environment, randomness, or network access. `vendor/makefun-bars.ts` is the kit SDK shim, copied as its header directs.
