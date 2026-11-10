# Chalk: student tutorial

![The Chalk library](images/library.png)

**Chalk** turns robotics textbook chapters and research papers into **teaching packages**, which are complete
self-study kits. An AI agent writes each package, and a second AI pass reviews it against the book. You learn from it.

| You get | What it is |
| --- | --- |
| 🗺️ **Chapter map** | What to read closely, what to skim, how long it takes |
| 📖 **Lecture** | Each key section as picture, intuition, the book's equations, and real robots |
| 🧮 **Equation-to-code cards** | Every equation as array shapes, naive code, robust code, and what breaks first |
| 🎛️ **Interactive session** | Live figures with sliders: predict first, then check |
| 🖼️ **Slides** | A class deck and a review deck, as PDF study copies |
| 🧪 **Exercises** | Five tiers with clue ladders and oracle tests |

## Included packages

| Package | Source | Id |
| --- | --- | --- |
| ⭐ One-dimensional Kalman filters (open example, book included) | Labbe, *Kalman and Bayesian Filters in Python*, ch. 4 | `labbe-kbf 4` |
| ⭐ A micro Lie theory for state estimation (open example, paper included) | Solà, Deray, Atchuthan, 2018 (paper) | `sola-microlie 1` |
| Nonparametric filters: histogram and particle filters | Thrun, Burgard, Fox, *Probabilistic Robotics*, ch. 4 | `thrun-pr 4` |
| Robot motion: velocity and odometry models | *Probabilistic Robotics*, ch. 5 | `thrun-pr 5` |
| A tour of multiple view geometry | Hartley, Zisserman, *Multiple View Geometry*, ch. 1 | `hz-mvg2 1` |
| FAST-LIO2: LiDAR-inertial odometry | Xu et al., 2021 (paper) | `xu-fastlio2 1` |

> [!TIP]
> **Start with the ⭐ open examples.** Their book and paper are openly licensed (CC BY 4.0 and CC BY-NC-SA 4.0), so
> they ship in `library/open/` and the Reader shows the annotated pages with no extra step. Labbe's chapter is a gentle
> first Kalman filter; Solà's paper is a short, readable introduction to Lie groups for robotics.

## Where to go

```mermaid
flowchart LR
  A[Install] --> B[Open the Library] --> C[Study a package] --> D[Exercises, clues and tests]
  D -->|later| E[Choose an AI engine] --> F[Build your own chapter]
```

| Learn | Build | Good to know |
| --- | --- | --- |
| 1. [Install](Install) or [Windows / Docker](Windows-and-Docker) | 5. [Choose an AI engine](Choose-an-AI-Engine) | 8. [Slides and academic honesty](Slides-and-Academic-Honesty) |
| 2. [Open the Library](Open-the-Library) | 6. [Build your own chapter](Build-Your-Own-Chapter) | 9. [Troubleshooting](Troubleshooting) |
| 3. [Study a package](Study-a-Package) | 7. [Command line and any AI agent](Command-Line-and-Any-AI-Agent) | |
| 4. [Exercises, clues and tests](Exercises-Clues-and-Tests) | | |

> [!IMPORTANT]
> **Chalk never writes your solutions.** Packages give you stubs, tests, clues and explanations; the code in
> `exercises/exercise.py` is yours. This edition does not include reference solutions, so the way to make the tests
> pass is to understand the chapter.

> [!TIP]
> Studying the six included packages needs **no AI account and no internet** once installed. You only need an AI
> agent to build new packages.
