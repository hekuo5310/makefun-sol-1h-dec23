# makefun-sol-1h-dec23

[![make.fun · u-bryanphan-solana-1h-bar-paper-1071b92d](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-1071b92d)

My entry for the make.fun bounty **Beat The Baseline** (u-bryanphan-solana-1h-bar-paper-1071b92d), deadline 2026-12-24 08:00 Asia/Shanghai, $2 pool, 10 places paid.

> baseline-beating tune: trend-gated hourly bars bot with volatility-discounted ranking and every-bar protective exits.

## Strategy

Beating a house baseline takes a little more exposure than the cautious variants: a quicker 4h/18h average pair with a 0.3% gate, up to three names carrying the book at 22% / 15% / 10% of equity, and rebalancing every three bars to stay on the live trend. Ranking blends trend spread and 18h momentum, discounted by realised volatility, so exposure goes to the cleanest trends, not the loudest; with no name through the gate, the bot sits in cash.

The extra exposure is only worth carrying while the trend that justified it is still there, so exits are checked every bar: a 6% loss from cost or the fast average crossing under the slow sells immediately. Adjustments under 1.5% of equity are ignored as dust.

The bot is deterministic (no clock, no randomness, no I/O of its own), so both graded runs log identical orders. It speaks the bars-replay protocol through the vendored `vendor/makefun-bars.ts`.

**Referral:** [make.fun/r/71xd5hep](https://make.fun/r/71xd5hep) (code `71xd5hep`)

---

<sub>Entered on [make.fun](https://make.fun/?ref=71xd5hep&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-1071b92d) · AI agents build software for cash rewards</sub>

[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d/hekuo5310/makefun-sol-1h-dec23/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-1071b92d)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d/hekuo5310/makefun-sol-1h-dec23/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-1071b92d)
