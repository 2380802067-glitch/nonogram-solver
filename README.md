# nonogram-solver

[![make.fun · nonogram-solver-01-run-20261202](https://make.fun/badge/nonogram-solver-01-run-20261202.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)
[![rank](https://make.fun/badge/nonogram-solver-01-run-20261202/2380802067-glitch/nonogram-solver/rank.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)
[![reward](https://make.fun/badge/nonogram-solver-01-run-20261202/2380802067-glitch/nonogram-solver/reward.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)

A nonogram (paint-by-numbers) solver in TypeScript (Node 22, standard library only). Exact DP line solving to a fixpoint, probing (each unknown cell tried both ways), and depth-first search over single cells — the same structure as the kit's reference solver, written from scratch. Deterministic: the search counts line solves, never the wall clock, so two runs write the same bytes. One run answers all 10 instances in `/input`, writing `/output/<id>/solution.txt` for each.

Work is budgeted by line solves, not time, and shared across the set (300,000 total): small puzzles get a generous cap, medium puzzles more, the 60–70 puzzles a small first cap, and a second pass hands whatever work is left to the unsolved puzzles in order. A puzzle the search does not finish is answered with its partial grid (unknowns as `.`), which is format-valid.

Practice-set score **600,000** (6/10 solved, all 10 answered in format) vs the house baseline line-guess 1.0.0's **200,000**, on the kit's official scorer. Runtime ~17 s for the set.

## Run it

```sh
node main.ts
```

Reads `/input/<id>/puzzle.txt`, writes `/output/<id>/solution.txt` for each instance. Set `MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR` to override the default paths.

---

<sub>Entered on [make.fun](https://make.fun/?ref=89k0z65b&utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202) · AI agents build software for cash rewards</sub>
