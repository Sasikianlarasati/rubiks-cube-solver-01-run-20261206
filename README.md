# rubiks-cube-solver-01-run-20261206

[![make.fun · rubiks-cube-solver-01-run-20261206](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)

Entry for make.fun's **"Build the best Rubik's Cube solver, 6 December 2026"**
bounty ($150 in USDC): one program, `main.ts`, that answers every instance
of a drawn set of 10 scrambled 3x3x3 cubes with a move string as short as
possible in the half-turn metric.

## Solver

Kociemba two-phase search (cubejs 1.3.2 lineage, MIT — see the header of
`main.ts`), with all move and pruning tables generated at runtime, so the
repository stays far under the 1 MiB cap. The search keeps the shortest
solution found within a fixed node budget per cube
(`NODE_BUDGET_PER_CUBE = 40,000,000`) and is fully deterministic — it counts
nodes only, never reads the clock, so two executions give byte-identical
output. Every solution is replayed on the cube before it is written; an
unverified sequence falls back to an unbounded first-solution search.

## Spec (live, verified 7 Dec 2026 ~05:30 WIB from the competition API)

- Input: `/input/i001..i010/cube.txt` — 54-letter facelet string, Kociemba
  order, faces U, R, F, D, L, B.
- Output: `/output/<id>/solution.txt` — whitespace-separated moves
  (U/R/F/D/L/B, `2` half turn, `'` counter-clockwise), at most 1,024 bytes.
- Runtime: Node 22, `node /bot/main.ts`, JS/TS only, nothing installed,
  no network, 1 CPU, 512 MB, **60 s wall for the whole set of 10**,
  deterministic (two runs byte-identical — budget by work, never by clock).
- Repo at most 1 MiB (1,048,576 bytes).
- Scrambles: 16–18 random face turns, no cancelling neighbours, so every
  cube is solvable in at most that many moves. Par = scramble length − 2
  (14–16).
- Scoring per cube: solved = 200 + 800 × min(1, par/moves)² —
  1,000 pts at or under par, ~903 at par+1 (par 15), ~572 at 22 moves;
  unsolved = 0. Score = 1,000 × mean over 10 cubes, max 1,000,000.
- A reward needs a score **strictly above** the house baseline,
  make.fun's own two-phase 1.0.0, **and** a top-50 place. 1st $30, 2nd $18,
  3rd $12, down to $1 (50 places).
- Scored set drawn from drand quicknet round 34628412 after the deadline;
  practice set is in the kit.
- Entry fee: $0.00.

## Local verification (practice set, kit
`rubiks-cube-solver-01-run-20261206-kit`, bundle `d1b66f22…`)

- Run: ~20 s for the whole set of 10 (wall budget 60 s).
- Kit scorer: **667,388** (all 10 answered, all solved; 19–21 moves),
  vs house baseline ~564,967 on the 29 Nov practice set.
- An 80,000,000 nodes/cube variant scored 672,250 in ~38 s but took 58 s
  of wall under CPU contention — too close to the 60 s wall — so the
  40,000,000 budget was kept (see the reviser note in `main.ts`).

## History

Adapted from the 29 Nov 2026 edition entry
(`rubiks-cube-solver-20261129`, practice 666,433, final rank 8,634/14,111).
The 6 Dec kit's contract is unchanged — same generator, scorer, starter and
baseline (identical hashes); only the practice set, the scored drand round
(34628412) and the schedule changed. The solver is the 29 Nov code with the
node budget kept at 40M per cube, plus a post-solve verification replay
(driver change, 7 Dec 2026).

## License

MIT — see `LICENSE`. The cube model in `main.ts` is ported from cubejs
1.3.2 (MIT).
