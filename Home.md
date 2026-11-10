# Chalk: student tutorial

Chalk turns robotics textbook chapters and research papers into **teaching packages**: an annotated reading of the
chapter, a lecture with figures, equation-to-code cards, an interactive session, slide decks, and five tiers of
exercises with clues and tests. An AI agent writes the packages; you learn from them.

This edition comes with four finished packages:

| Package | Source | Command id |
| --- | --- | --- |
| Nonparametric filters (histogram, particle filter) | Thrun, Burgard, Fox, *Probabilistic Robotics*, ch. 4 | `thrun-pr 4` |
| Robot motion (velocity and odometry models) | *Probabilistic Robotics*, ch. 5 | `thrun-pr 5` |
| A tour of multiple view geometry | Hartley and Zisserman, *Multiple View Geometry*, ch. 1 | `hz-mvg2 1` |
| FAST-LIO2: LiDAR-inertial odometry | Xu et al., 2021 (paper) | `xu-fastlio2 1` |

## Start here

1. [Install](Install): the tools, about 20 minutes.
2. [Open the Library](Open-the-Library): start the app and find your way around.
3. [Study a package](Study-a-Package): the Reader, tab by tab, and a study plan.
4. [Exercises, clues and tests](Exercises-Clues-and-Tests): where the learning happens.

Then, when you want more:

5. [Choose an AI engine](Choose-an-AI-Engine): Claude Code, Codex, Gemini CLI or your own.
6. [Build your own chapter](Build-Your-Own-Chapter): turn a chapter you own into a package.
7. [Command line and any AI agent](Command-Line-and-Any-AI-Agent): everything without the GUI.
8. [Slides and academic honesty](Slides-and-Academic-Honesty): what the slide PDFs are for.
9. [Troubleshooting](Troubleshooting).

## The one rule

Chalk never writes your solutions. The packages give you stubs, tests, clues and explanations; the code in
`exercises/exercise.py` is yours. This edition does not include the reference solutions, so the only way to make the
tests pass is to understand the chapter.
