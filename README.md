# Rubik's Cube Solver

Entry for the make.fun bounty [“Build the best Rubik's Cube solver, 29 November 2026”](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129).

`main.ts` is a self-contained Node program (standard library only, no build
step, no dependencies). It answers every instance of a set: for each instance
`<id>` it reads `/input/<id>/cube.txt` — a 54-letter facelet string in
Kociemba's order (faces U, R, F, D, L, B) — and writes its answer as
`/output/<id>/solution.txt`, a space-separated move string in the half-turn
metric (e.g. `D F2 L F' L' D' B2`), creating the output directory itself.

## Method

- Cubie-level cube model with Kociemba's move tables and coordinates
  (twist, flip, slice, permutations). All pruning/move tables are computed at
  run time from first principles; no data files are shipped.
- Kociemba two-phase search (phase 1 into the `<U,D,R2,F2,L2,B2>` subgroup,
  phase 2 to solved), strengthened three ways:
  - a large deterministic **node budget** per direction (1,000,000 nodes),
    enumerating phase-1 candidates and keeping the shortest total solution
    instead of stopping at the first one found;
  - the cube and its **inverse** are both solved and the shorter solution wins;
  - adjacent same-face turns are merged before output.
- Deterministic: every budget is a node count, never wall-clock time, so two
  runs on the same input produce byte-identical output.

## Running locally

```sh
# input dir holds <id>/cube.txt per instance; answers land in <output>/<id>/solution.txt
MAKEFUN_INPUT_DIR=/path/to/input MAKEFUN_OUTPUT_DIR=/path/to/output node main.ts
```

With no environment variables set, the program defaults to `/input` and
`/output`, as in the grading sandbox.

## Licence

MIT — see `LICENSE`.
