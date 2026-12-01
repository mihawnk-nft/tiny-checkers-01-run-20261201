# Tiny Checkers — 4 KB checkers engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/mihawnk-nft/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/mihawnk-nft/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

A checkers engine (8x8 English draughts, OpenSpiel dialect) in at most
4,096 bytes of pure-stdlib Python 3.13, built for the make.fun bounty
**"The strongest checkers engine in 4 KB of Python"**
(`tiny-checkers-01-run-20261201`).

`main.py` is the whole engine: bitboard move generation, alpha-beta
search with principal-variation search, a transposition table (whose
stored move is always used for ordering), late-move reductions,
iterative deepening to a fixed node budget of 20,000, quiescence
through forced captures, killer/history move ordering, and an
evaluation with material (man 100, king 300), piece-square tables,
back-rank guard, a trade bonus, and mobility. Deterministic:
fixed node budget, no clock, no randomness — a replay plays the same
moves. Local practice trials (kit scorer, 24 games): ~1,090 Elo vs
the house baseline (~700–800 in the same harness).

## Run

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

It talks to the env only (`POST /game`, `/move`, `/resign`) and exits
when the trial is over.
