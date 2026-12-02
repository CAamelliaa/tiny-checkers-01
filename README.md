# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/CAamelliaa/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/CAamelliaa/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A deterministic 8x8 English draughts (OpenSpiel rules) engine in one `main.py` of at most 4,096 bytes, Python 3.13 standard library only.

## Run it

```sh
python3 -P -s main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=t42418nq&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>

## Design (dev4)

- Negamax alpha-beta with PVS and iterative deepening to a fixed node budget
  (never a clock, so replays play the same moves); cumulative node throttle,
  20,000 nodes per move for the first 10M nodes, then 8,000.
- Transposition table with depth-preferred replacement; move ordering
  (TT move, killer moves, captures by victim value, crowning); root reuses
  the previous iteration's best move.
- Capture-only quiescence, extended to crowning moves.
- Evaluation: material (man 100, king 210) + piece-square terms + tempo
  + a trade term that grows the material lead as pieces come off.
- The 40-ply no-capture draw is scored inside the search.

It talks to the env only: `POST /game {}`, `POST /move {game, move}`.
No model calls, no other network.

Local trials: mean Elo about 1145 over two practice trials, clock about
189/360 seconds per trial, zero timeouts.
