# Tiny checkers engine

[![make.fun](https://img.shields.io/badge/make.fun-tiny--checkers-blue)](https://make.fun/competitions/tiny-checkers-01-run-20261201)
![owner](https://img.shields.io/badge/owner-Francis--G--Liu-lightgrey)
![repo](https://img.shields.io/badge/repo-tiny--checkers-lightgrey)

A checkers engine in at most 4,096 bytes of Python (`main.py`, packed
from `engine_src.py` with `makefun compress`): 32-square bitboard move
generation, negamax alpha-beta with PVS, a depth-preferring
transposition table kept across the moves of a game, aspiration
windows, quiescence through forced captures and crowning steps,
null-move pruning guarded against king-only zugzwang, killer, history
and capture ordering, late-move reductions, futility pruning and
capture/crowning extensions. The evaluation is material (man 100,
king 205) plus piece-square tables with a home-rank guard, shift-based
mobility and trapped-piece terms, an endgame mop-up term (king
proximity and driving the losing king to the edge), a material-lead
term that grows as pieces come off, and a blend toward a draw as the
40-ply no-capture limit approaches, so a winning side seeks captures
and a losing side shuffles. Positions already
seen in the game are penalised while ahead, so a winning side keeps
making progress instead of repeating. Resignation happens only after
a deeper re-search confirms the loss and no drawing resource (a king
against few pieces, a near draw count) remains. Search runs to a
fixed node budget that grows as pieces come off, drawn from a
whole-trial node pool shared over the games still to play and scaled
down gradually as the pool drains, never to a clock, so a replayed
trial plays the same moves.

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

## The size rule

- `main.py` is the whole engine: at most 4,096 bytes as committed,
  Python 3.13, standard library only. It reads, imports or execs no
  other file in the repository.
- The rest of the tree (this README, LICENSE) is at most 8,192 bytes
  in all, and no file over 4,096.

## The clock

The env gives 360 seconds of thinking a trial and at most 10 seconds
a move. The search is sized by nodes, never by `clock_left_ms`, and a
lone legal move is played at once.

## Grade it locally

    makefun grade-local --kit . --bot <your repository> --driver docker

ref=weyfgvzj
