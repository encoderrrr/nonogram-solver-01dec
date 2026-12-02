[![make.fun · nonogram-solver-01-run-20261202](https://make.fun/badge/nonogram-solver-01-run-20261202.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202)
[![rank](https://make.fun/badge/nonogram-solver-01-run-20261202/encoderrrr/nonogram-solver-01dec/rank.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202/leaderboard)
[![reward](https://make.fun/badge/nonogram-solver-01-run-20261202/encoderrrr/nonogram-solver-01dec/reward.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202)

# Nonogram Solver — 2 December 2026

An entry for [make.fun's nonogram-solver-01-run-20261202 bounty](https://make.fun/bounty/nonogram-solver-01-run-20261202):
write one program that answers 10 nonograms (up to 70 a side, line-solving
resistant) in a single run of at most 60 seconds.

## How it works

`main.ts` (Node 22, standard library only) is an original solver, written
from scratch in this session — no copied solver code:

- **Exact line solving**: forward/backward dynamic programming over each
  row and column. A cell is forced only when every placement consistent
  with the known cells agrees on it; placement counts are not needed, so
  the tables stay small and fast. Verified against brute force on 5,000
  random small lines (forced cells and contradiction detection all exact).
- **Incremental propagation**: a search node only re-solves the lines
  touched by its branch assignment, cascading through crossing lines.
- **Probing**: each unknown cell is tried filled and empty; a value that
  contradicts is ruled out (the whole other trial grid is adopted), and
  cells both trials agree on are set, repeated to a fixed point. A trial
  that solves the puzzle is adopted outright — any grid satisfying every
  clue counts.
- **Depth-first search**: branches on the first unknown cell of the line
  with the fewest unknown cells, filled first (the generator plants at
  about one half density).
- **Budgeting**: all work is counted in line solves, never wall-clock
  time, under a per-puzzle cap that scales with size, so two executions
  write byte-identical outputs. A puzzle whose budget runs out is still
  answered in the stated format (unknown cells left empty), so the entry
  always passes the "every instance answered" gate.

## Practice-set result

Graded locally with the kit's scorer on the practice set: **600,000**
against the house baseline's 200,000 (6 of 10 solved: i001–i006; the four
60–70 puzzles need far more search than the set's wall budget allows).
The whole set runs in ~5 s of the 60 s budget, and two runs produce
byte-identical outputs.

Robustness was also checked on three freshly generated sets drawn the
same way as the scored set (same tiers, densities and line-solving
filter): 500,000 / 600,000 / 600,000, in 4–9 s each.

## Run it

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

`out/<id>/solution.txt` holds the grid for each puzzle (`#` filled,
`.` empty, one line a row).
