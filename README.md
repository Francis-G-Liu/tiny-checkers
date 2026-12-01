# tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Francis-G-Liu/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Francis-G-Liu/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A bitboard alpha-beta checkers engine in a single 4 KB Python file: transposition table, killer and history move ordering, capture quiescence and iterative deepening to a fixed node budget. It plays 8x8 English draughts against the house ladder through the make.fun env, deterministically — no clock, no unseeded randomness, no model calls.

## How it plays

The board is two 32-bit bitboards over the 32 dark squares. Each turn runs iterative-deepening alpha-beta search to a fixed budget of 8,000 nodes: no clock, no randomness, so the same position always yields the same move. Moves are tried in order: the transposition table's best move first, then captures, promotions, killer moves, and history scores. The 32,768-entry table is keyed by a Zobrist hash from a fixed seed. At depth 0 the search keeps going while captures remain (capture quiescence). Evaluation is material (man 100, king 175) plus square tables.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=weyfgvzj&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
