# tiny-checkers-01-run-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/eason60547-prog/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/eason60547-prog/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A 4 KB Python checkers engine: alpha-beta search with a transposition table, killer and history move ordering, capture-only quiescence and a tuned evaluation, playing the house ladder through the env.

The engine (`source.py`, readable; `main.py` is the kit-compressed entrypoint) uses 64-bit bitboards with precomputed step/jump tables, negamax alpha-beta with a transposition table, killer moves and a history table for ordering, capture-only quiescence, and iterative deepening with a per-iteration node budget (10,000 nodes per depth; an iteration that runs past it is dropped whole). The evaluation is black-perspective: man 100 / king 175, man advancement and centre files, king centre-weighted, +6 tempo for the side to move. It is fully deterministic — node counts only, no wall clock, no unseeded random. Tuned by self-play and practice trials on the house ladder (mean ~1157 Elo over three seeds).

## Tuning

Self-play (16-game matches, 8,000-node budget) picked the final settings: king 175 beat king 130 by +112 Elo and king 250 by +137 Elo; tempo +6 was kept (+22 Elo); late-move reductions were dropped (0 Elo). Practice trials of the finished engine on the house ladder: trial-0 Elo 1149, trial-1 Elo 1110, trial-2 Elo 1212 (mean 1157). Trial-0 re-runs of the submitted entrypoint: Elo 1156 in 24 games (6 won, 15 drawn, 3 lost) before the readability reformat, Elo 1133 in 24 games (2 won, 16 drawn, 6 lost) after it — within the ~±100 Elo trial-to-trial noise of the re-drawn house seed; the reformatted source was verified move-for-move identical to the original on 330 random positions (move generation and evaluation on 300, full move choice on 30).

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=mz84a1xs&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
