# Command line and any AI agent

Everything in the app can be done from the terminal. Run `just` for the full list.

## Commands

| Command | What it does |
| --- | --- |
| `just serve` | Start the app at http://localhost:8765 |
| `just view <book> <ch>` | Build the Reader page |
| `just test <book> <ch>` | Run the oracle tests against your `exercise.py` |
| `just clue <book> <ch> <exercise> <n>` | Show clue *n* and record it |
| `just session <book> <ch>` | Open the marimo notebook |
| `just teach <book> <ch>` | Rebuild the annotated PDF, figures and Reader (no AI) |
| `just check <book> <ch>` | Check a package you built |
| `just ingest <pdf> <id> [book\|paper]` | Add a PDF |
| `just stage <book> <ch> [stage]` | Run one stage with the AI engine chosen in the app |
| `just slides <book> <ch>` | Rebuild the slide PDFs from `slides/*.yaml` |
| `just engines` | Show which AI engines are installed |
| `just list` | Every source and unit, with its stage status |

`<book>` is the id in `books.yaml`; `<ch>` is the chapter number (a paper is `1`).

## Running stages yourself in an agent

Open your agent in the project folder. The rules are in **`AGENTS.md`**: Codex reads it directly, and `CLAUDE.md` and
`GEMINI.md` import it for Claude Code and Gemini CLI.

| Agent | How to run a stage |
| --- | --- |
| Claude Code | `/teach boyd-cvx 4 --stage map`, then `/clear`, then `/teach boyd-cvx 4 --stage next`, … |
| Codex, Gemini CLI, others | *"Read AGENTS.md and .claude/skills/teach/SKILL.md, then run `/teach boyd-cvx 4 --stage map`"*, with a new session for each stage |

> [!IMPORTANT]
> One stage per session, always. `HANDOFF.md` tells the next session where to pick up.

## Asking an agent for help with exercises

| ✅ Good questions | ❌ Not these |
| --- | --- |
| "Explain why the low-variance resampler uses one random number." | "Write `low_variance_resample` for me." |
| "Which line of Table 4.3 does my `pf_step` get wrong? Don't fix it; tell me where to look." | "Make the tests pass." |
| "Quiz me on chapter 4's Review deck." | "Turn the slides into PowerPoint." |

The project tells agents not to write your `exercise.py`. Explaining, quizzing you and checking your reasoning are
exactly what they're there for.
