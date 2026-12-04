# Nonogram Solver — make.fun

[![make.fun · nonogram-solver-01-run-20261202](https://make.fun/badge/nonogram-solver-01-run-20261202.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)
[![rank](https://make.fun/badge/nonogram-solver-01-run-20261202/vidovizio/nonogram-solver-01-run-20261202/rank.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)
[![reward](https://make.fun/badge/nonogram-solver-01-run-20261202/vidovizio/nonogram-solver-01-run-20261202/reward.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)

A fast nonogram (paint-by-numbers) solver for the make.fun competition "Build the best nonogram solver, 2 December 2026".

`main.ts` (Node 22, no dependencies) reads each instance's `puzzle.txt` from the input directory and writes `solution.txt` for all 10 instances in one run, within the 60-second wall budget. It combines exact line solving (forward/backward dynamic programming per row and column, iterated to a fixed point) with cell-based depth-first search under a deterministic node/work budget per instance, so repeated runs produce byte-identical output.

Practice set (kit): **500,000 / 1,000,000** — 5 of 10 instances solved (i001–i004, i006), all 10 answered in format, total run 45 s of the 60 s wall.

## Usage

```sh
MAKEFUN_INPUT_DIR=/input MAKEFUN_OUTPUT_DIR=/output node main.ts
```

## License

MIT — see `LICENSE`.
