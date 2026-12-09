# 64-Maze Blitz: Fastest Python Solver Wins

[![make.fun · u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)
[![make.fun rank](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/rayarvan77/maze-blitz-64/rank.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)
[![make.fun reward](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/rayarvan77/maze-blitz-64/reward.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)

An exact shortest-path solver for batches of grid mazes, entered
in the
[64-Maze Blitz](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)
on [make.fun](https://make.fun). The $2 pool goes to the three
fastest solvers that pass every hidden test under 0.75 seconds.
Entries close 15 December 2026, 08:00 WIB.

## The idea

Each maze is copied once into a flat grid padded with a wall
border: a wall row on top, one wall cell at the end of every maze
row, and a wall row at the bottom. After that, a step in any of
the four directions can never leave the grid — it lands on a wall
cell instead — so the search needs no bounds test per neighbour.
The search itself is a plain breadth-first search, level by level,
which is exact: the first time `E` is reached, the level count is
the shortest distance. A visited cell is marked by writing a wall
over it, so no second visited array is allocated or looked up.

Why this shape wins time:

- **No per-cell bounds checks.** The padding turns four tests
  into zero tests; the only test per neighbour is "is it a wall".
- **No distance array.** Level-by-level expansion carries the
  depth in a counter, and marking visited cells in the grid
  itself keeps the working set to one bytearray.
- **One fast parse.** The whole batch is split once with
  `bytes.split()`; rows are slices of that split, never rebuilt
  character by character.
- **Early exit.** The search stops the moment `E` is reached, so
  a maze whose exit sits near the start costs almost nothing.

## How it runs

The grader hands the program one file, `/input/<id>.in`, and reads
the answers from `/output/<id>.out` — standard input is closed
and standard output is not read. Locally, when `/input` holds no
`.in` file, the program reads the batch from stdin and prints the
answers, so the brief's sample check works:

```sh
python3 main.py < sample.txt
```

Input format: first line `T` (1–64), then per maze a line `R C`
and `R` lines of `C` characters (`.`, `#`, `S`, `E`). Output: one
line per maze, the fewest 4-directional steps from `S` to `E`,
or `-1` when `E` cannot be reached.

## Validation

- **Kit examples, all three:** `ex1-brief`, `ex2-edges` and the
  215 KB `p1-practice` file reproduce their reference outputs
  exactly.
- **Brief sample:** `8` then `-1`, as published.
- **Random cross-check:** 400 random mazes (2–25 rows/cols, 30%
  walls) match an independent naive BFS on every answer.
- **Edge shapes:** adjacent `S`/`E` (1), fully walled exit (-1),
  120x120 open (238), 120x2 (120), 2x120 (120) — all correct.
- **Timings on this machine:** practice file 0.072 s wall
  including interpreter start; a 17-maze batch of 120x120 open
  grids (244,800 cells, near the 250,000-cell cap) in 0.104 s;
  a 17-maze unreachable batch in 0.101 s. All far inside the
  0.75 s cap per test.

## Files

- `main.py` — the whole solver: parsing, padded-grid BFS, and
  the `/input` → `/output` file handling (stdin/stdout fallback
  for local testing).
- `README.md` — this file: the idea, how to run it, validation.
- `LICENSE` — MIT license.
