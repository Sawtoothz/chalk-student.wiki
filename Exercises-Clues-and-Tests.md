# Exercises, clues and tests

Each package has `exercises/` with five tiers. Start with the package's `exercises/README.md`: it lists every stub
and what each test checks.

| Tier | File | You do | Checked by |
| --- | --- | --- | --- |
| **T1** concept | `T1_concept.md` | short questions | you, then your instructor |
| **T2** derivation | `T2_derivation.md` | derivations by hand | you, then your instructor |
| **T3** implementation | `exercise.py` | fill in the stubs | oracle tests (`just test`) |
| **T4** debug | `T4_debug/` | find and fix the planted bugs | `just test` |
| **T5** robot | `T5_robot.md`, `T5_sim.py` | a small robot problem and a half-page report | your instructor |

## The loop

```mermaid
flowchart LR
  W[Write one function<br/>in exercise.py] --> T[just test] -->|fails| C{Stuck?}
  C -->|no| W
  C -->|yes| K[just clue … 1, 2, 3] --> W
  T -->|passes| N[Next function]
```

## Run the tests

```bash
just test thrun-pr 4
```

On a fresh package every T3 test fails, because the stubs are waiting for your code:

```text
FAILED exercises/tests/test_T3.py::test_transition_columns_are_distributions_and_match_probes
FAILED exercises/tests/test_T3.py::test_hist_predict_is_table_4_1_line_3 - No...
FAILED exercises/tests/test_T3.py::test_hist_update_is_normalized_product_and_survives_underflow
…
recorded: 0 passed, 31 failed
```

Work **one function at a time**. To run only the tests you're working on, from the package folder:

```bash
cd packages/thrun-pr/ch04-nonparametric-filters
uv run python -m pytest exercises/tests/test_T3.py -q -k resample
```

> [!IMPORTANT]
> Every test has an **oracle**: an independent way to know the right answer, such as a Kalman filter, a dense grid,
> finite differences, Monte Carlo or a trusted library. Passing means your code agrees with the oracle within the
> stated tolerance. **Never loosen a tolerance**: the tolerance is part of the exercise.

## Clues

Each exercise has a three-step clue ladder. Open them **one at a time** from the terminal, so your progress is recorded:

```console
$ just clue thrun-pr 4 T3.2 1
[T3.2 clue 1/3]
Stay in log space: add, then normalize so the log probabilities sum (after exp) to 1.
```

| Clue | Points you to |
| --- | --- |
| 1 | the idea |
| 2 | the equation |
| 3 | the trap |

Your clue use goes into `learner.yaml`. When Chalk builds your next package, it goes deeper where you needed more
clues.

## No solutions in this edition

```console
$ just reveal thrun-pr 4 T3
This is the student edition: solutions are not included. Use the clues (just clue) and the tests, or ask your instructor.
```

Stuck after all three clues? Ask your instructor, or ask an AI agent to **explain** the step. Don't ask it to write
it (see [Command line and any AI agent](Command-Line-and-Any-AI-Agent#asking-an-agent-for-help-with-exercises)).

## The session in Python

```bash
just session thrun-pr 4          # opens the marimo notebook
```

In this edition the notebook runs on **your** `exercise.py`, so it comes alive once your T3 functions work. Until
then, use the Reader's **Interactive session** tab, which needs no code.

**Next →** [Choose an AI engine](Choose-an-AI-Engine) or [Build your own chapter](Build-Your-Own-Chapter)
