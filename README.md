# tiny-checkers-01-v7

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/zulfakarali013/tiny-checkers-01-v7/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/zulfakarali013/tiny-checkers-01-v7/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 3,778 bytes of Python. Bitboard board representation
with packed integer moves; negamax alpha-beta search with PVS, LMR, killer
and history move ordering and a transposition table; capture extension so a
leaf is never a position with a capture pending. Evaluation is a handcrafted
chunk-table score (man 100, king 175 middlegame / 260 endgame, advancement
and centre terms, house-style trade term). The search runs on a fixed,
deterministic node budget — never a clock — tiered by game phase (14k nodes
a move in the opening up to 55k in the endgame, 1.1M-node bank a game) and
shaped against the 40-ply no-capture draw: quiet positions lose value as
the draw approaches, so the engine presses while it is ahead. `main.py`
carries the engine as an lzma-compressed, base85-encoded payload that it
unpacks and execs; the readable source was measured at Elo 1261 mean over
3 local practice instances (kit grade-local, process driver).

## Design notes

Node budget per move, by pieces left on the board: 14,000 (opening,
more than 16 pieces), 24,000 (middlegame), 38,000 (late game), 55,000
(endgame, 5 or fewer pieces), drawn from a 1.1M-node bank per game with a
4,000-node floor, so long games never starve the search. LMR is switched
off at 6 or fewer pieces, where tactics are too sharp to reduce. Against
the 40-ply no-capture draw, leaf values decay toward a draw from 20 quiet
plies on, and a position at the limit keeps only a quarter of its value
for the side ahead — the engine spends its advantage before the clock
takes it.

## Run it

```sh
MAKEFUN_ENV_URL=<env url> python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=69p4ff7p&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
