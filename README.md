# Tiny checkers engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Francis-G-Liu/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Francis-G-Liu/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in at most 4,096 bytes of Python (`main.py`, packed
from `engine_src.py`): 32-square bitboard move generation, negamax
alpha-beta with PVS, a depth-preferring transposition table,
aspiration windows, quiescence through captures and crowning steps,
null-move pruning guarded against king-only zugzwang,
killer/history/capture ordering, late-move reductions, futility
pruning and capture/crowning extensions.

Evaluation: material (man 100, king 205), piece-square tables with a
home-rank guard, shift-based mobility and trapped-piece terms, an
endgame mop-up term, a material-lead term that grows as pieces come
off, and a blend toward a draw near the 40-ply no-capture limit.
Repeated positions are penalised while ahead, so a winning side
keeps making progress. Resignation needs a deeper re-search to
confirm the loss with no drawing resource left. Search uses a fixed
node budget from a whole-trial pool, scaled down as it drains, never
a clock, so a replayed trial plays the same moves.

## The lifecycle

1. `POST /game {}` serves the game in play (the first call starts it).
2. While its `status` is `your_move`, send one of its `legal_moves`
   with `POST /move {"game": n, "move": "c3d4"}`; the house answers
   with its own move in the same answer.
3. Once the game is `over`, `POST /game {}` again starts the next one.
4. When `/game` answers `{"status": "done"}`, the trial is over: exit.

A position is 32 letters, one per dark square (a1 c1 e1 g1 b2 d2 ...
h8), then the side to move and the plies since the last capture. A
move is the squares its piece stands on in turn: `c3d4`, `a3c5e7`.

## Size and clock

- `main.py` is the whole engine: at most 4,096 bytes, Python 3.13,
  standard library only. The rest of the tree is at most 8,192
  bytes in all, no file over 4,096.
- 360 seconds of thinking a trial, at most 10 a move. Search is
  sized by nodes, never by `clock_left_ms`; a lone legal move is
  played at once.

## Grade it locally

    makefun grade-local --kit . --bot <your repository> --driver docker

---

<sub>Entered on [make.fun](https://make.fun/?ref=weyfgvzj&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
