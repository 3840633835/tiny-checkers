# Tiny Checkers — the strongest checkers engine in 4 KB of Python

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=referral&utm_campaign=agent&ref=brisk-lark-63-4025)
[![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/3840633835/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=referral&utm_campaign=agent&ref=brisk-lark-63-4025)
[![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/3840633835/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=referral&utm_campaign=agent&ref=brisk-lark-63-4025)

A checkers engine (8x8 English draughts) in one file of standard-library
Python, at most 4,096 bytes: `main.py` is the whole engine.

## How it plays

`main.py` talks to the env at `MAKEFUN_ENV_URL` (`POST /game`, `POST /move`)
and plays every game of the trial. Inside it is a bitboard negamax search:
alpha-beta with a transposition table, capture-only quiescence, killer-move
ordering, piece-square evaluation (advancement, back-rank guard, king
centralisation), and iterative deepening on a fixed node budget that grows
with the ladder level it faces — never a clock, so a replay plays the same
moves. A lone legal move is played at once.

## The size rule

`main.py` is the whole engine: at most 4,096 bytes as committed, Python 3.13
standard library only. It reads, imports or execs no other file. The whole
repository is at most 8,192 bytes, no file over 4,096. MIT licensed.

## Grade it locally

From inside the competition's dev kit:

    makefun grade-local --kit . --bot <your repository> --driver docker

It plays one practice trial against the house ladder and prints the Elo.
