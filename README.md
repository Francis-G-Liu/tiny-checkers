# tiny-checkers-v35

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Francis-G-Liu/tiny-checkers-v35/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Francis-G-Liu/tiny-checkers-v35/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in at most 4,096 bytes of Python: a 32-square bitboard
move generator with precomputed step/jump tables, negamax alpha-beta with
principal-variation search, a transposition table, killer/history move
ordering and capture quiescence, searched to a fixed node budget (never a
clock, so trials replay move for move). Evaluation: material (man 100,
king 170) with advancement/centre piece-square terms, back-rank guard,
mobility, defended and runaway men, material scaling as pieces come off,
and king mop-up in endgames. Node budgets scale by phase and opponent
strength under a fixed trial-wide node bank.

## Run it

```sh
MAKEFUN_ENV_URL=http://localhost:8080 python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=weyfgvzj&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
