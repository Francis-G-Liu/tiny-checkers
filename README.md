# tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Francis-G-Liu/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Francis-G-Liu/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A bitboard negamax checkers engine (English draughts) in 4 KB of Python: iterative-deepening alpha-beta with aspiration windows, a transposition table keyed by Zobrist hash and no-capture bucket, killers, countermoves, gravity history, null-move pruning, futility pruning, late-move reductions and capture-plus-promotion quiescence, under a fixed node budget that extends once when the root best move or score proves unstable. Move generation is bit-parallel (shift-mask capture detection), and the evaluation caches by position with incrementally maintained piece-square terms. Evaluation: material (king 200), piece-square terms, mobility, center occupancy, passed men with a promotion race, material-imbalance scaling, conversion pressure as the no-capture count grows, and endgame corner pressure. Every strength change was kept only after head-to-head match wins against the previous version.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=weyfgvzj&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
