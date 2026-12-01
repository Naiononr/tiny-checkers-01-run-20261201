[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Naiononr/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Naiononr/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

# Tiny Checkers Engine

A checkers engine (8x8 English draughts) in at most 4,096 bytes of Python,
an entry in the [make.fun "The strongest checkers engine in 4 KB of Python"
competition](https://make.fun/c/tiny-checkers-01-run-20261201).

`main.py` is the whole engine: it talks to the trial env at `MAKEFUN_ENV_URL`
(`POST /game`, `POST /move`) and plays up to 24 games against the house
ladder. The engine is a zlib-compressed payload with a tiny unpacker (the
rules allow this; payload + unpacker count toward the 4,096 bytes).

## Algorithm

- **Move generation** for compulsory captures with multi-jumps (a jump that
  can go on must go on with the same piece), crowning ends the move, no move
  loses, 40 plies without a capture or 400 plies draws — matching OpenSpiel's
  checkers as the env's referee plays it.
- **Evaluation**: the house ladder's own calibrated terms — a man 100, a king
  130, piece-square tables for men (advancement, centre, back-rank guard)
  and kings (centralisation), plus a trade term that values material more as
  pieces come off the board.
- **Search**: negamax alpha-beta with iterative deepening to a fixed
  node budget (never a clock), transposition table, killer moves and a
  history table for ordering, quiescence through every forced capture.
  The budget is governed by total nodes used in the trial, so the whole
  trial stays inside its 360-second clock. No randomness, no wall clock:
  the same positions always give the same moves, so a replay matches.

## Local validation

- Move generator matches the env referee's legal moves on every served
  position across 72 practice-trial games (0 mismatches); perft(3)=302,
  perft(4)=1469 from the start position.
- Self-play: 10/0/0 vs a random mover, 10/0/0 vs a greedy capturer.
- Practice trials vs the kit's local env server (official scorer):
  Elo 1145, 1234 and 1103 on trial-0 (twice) and trial-1, all 24 games
  played every time with 170+ seconds of clock to spare.
