# Exercises, clues and tests

Each package has `exercises/` with five tiers:

| Tier | File | You do | Checked by |
| --- | --- | --- | --- |
| T1 concept | `T1_concept.md` | short questions | yourself, then your instructor |
| T2 derivation | `T2_derivation.md` | derivations by hand | yourself, then your instructor |
| T3 implementation | `exercise.py` | fill in the stubs (`raise NotImplementedError("TODO")`) | oracle tests: `just test` |
| T4 debug | `T4_debug/` | find and fix the planted bugs | `just test` |
| T5 robot | `T5_robot.md`, `T5_sim.py` | a small robot problem and a half-page report | your instructor |

Read the package's `exercises/README.md` first: it lists every stub and what each test checks.

## Run the tests

```bash
just test thrun-pr 4
```

At first every T3 test fails with `NotImplementedError: TODO`. That is expected: they are waiting for your code.
Work one function at a time; run the tests after each.

Every test has an **oracle**: an independent way to know the right answer (a Kalman filter, a dense grid, finite
differences, Monte Carlo, a trusted library). A passing test means your code agrees with the oracle within a stated
tolerance. Never loosen a tolerance to make a test pass; the tolerance is part of the exercise.

To run one file or one test from the package folder:

```bash
cd packages/thrun-pr/ch04-nonparametric-filters
uv run python -m pytest exercises/tests/test_T3.py -q -k resample
```

## Clues

Each exercise has a three-step clue ladder in `exercises/clues.md`. Open them **one at a time**, from the command
line so your progress is recorded:

```bash
just clue thrun-pr 4 T3.2 1      # clue 1 of exercise T3.2
just clue thrun-pr 4 T3.2 2      # only if clue 1 was not enough
```

Clue 1 points you at the idea, clue 2 at the equation, clue 3 at the trap. Your clue use is recorded in
`learner.yaml`, which Chalk reads when it builds your next package: it goes deeper where you needed more clues.

## Solutions

This edition does not include solutions; `just reveal` tells you so. When you are stuck after all three clues,
ask your instructor, or ask an AI agent to **explain** (not write) the step you are stuck on.

## The interactive session in Python

```bash
just session thrun-pr 4          # opens the marimo notebook
```

In this edition the notebook runs on **your** `exercise.py`, so it comes alive once your T3 functions work.
Until then, use the **Interactive session** tab of the Reader, which needs no code.

Next: [Build your own chapter](Build-Your-Own-Chapter) or [Choose an AI engine](Choose-an-AI-Engine).
