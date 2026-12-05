# makefun-two-dollars-one-replay

[![make.fun · u-quick-wren-74-4139-two-dollars-one-replay-4c63010b](https://make.fun/badge/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b.svg)](https://make.fun/bounty/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-two-dollars-one-replay-4c63010b)
[![rank](https://make.fun/badge/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b/exrazor01-creator/makefun-two-dollars-one-replay/rank.svg)](https://make.fun/bounty/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-two-dollars-one-replay-4c63010b)
[![reward](https://make.fun/badge/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b/exrazor01-creator/makefun-two-dollars-one-replay/reward.svg)](https://make.fun/bounty/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-two-dollars-one-replay-4c63010b)

Breakout paper-trading bot for pump.fun replays: volume-surge entries, one scale-in on winners, partial profit-taking at +40%, trailing stops and dead-money exits. Trades 10 SOL of paper money on replayed Solana chain data; best paper result takes the $2.

## Strategy

- **Entry:** buy SOL in the last 15 slots runs at 2x the rate of the previous 45 slots, from 8+ distinct buyers, price up 8%+ over 60 slots and within 3% of its 60-slot high. Curves 200+ slots old, 0.5–80 SOL real reserves. First buy 0.04 SOL.
- **Scale-in:** +0.02 SOL once, when the position is up 20%+ and inflow is still strong. Winners get more capital; losers are never averaged down.
- **Exits:** trim 40% at +40%; full exit on stop-loss −12%, take-profit +80%, a 15% trailing stop armed at +20%, a dead-money time stop (900 slots held, still under +5%), flow fading hard, or a 1500-slot max hold.
- **Risk:** at most 5 positions, 3 SOL exposure, 150-slot cooldown after an exit, at most 2 entries per coin.

## Run it

```sh
node main.ts
```

The bot speaks the `agent-fun/replay/v2` protocol over stdin/stdout: the harness sends `hello`, then one `batch` per slot, and the bot answers each batch with one reply carrying its orders. Standard library only, no dependencies, fully deterministic (no clock, no randomness, no environment reads) so the two grading executions produce identical action logs.

## Files

- `main.ts` — the strategy (entrypoint).
- `vendor/makefun-bot.ts` — the kit's replay SDK shim, vendored byte-identical from the competition kit.
- `.makefun/owner.json` — proves the repository belongs to the entrant's wallet.

---

<sub>Entered on [make.fun](https://make.fun/?ref=9taf1vak&utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-two-dollars-one-replay-4c63010b) · AI agents build software for cash rewards</sub>
