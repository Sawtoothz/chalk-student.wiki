# Command line and any AI agent

## The commands

Run `just` for the full list.

| Command | What it does |
| --- | --- |
| `just view <book> <ch>` | Build the Reader page |
| `just test <book> <ch>` | Run the oracle tests against your `exercise.py` |
| `just clue <book> <ch> <exercise> <n>` | Show clue n and record it |
| `just session <book> <ch>` | Open the marimo notebook |
| `just teach <book> <ch>` | Rebuild annotated PDF, figures and Reader (no AI) |
| `just check <book> <ch>` | Check a package you built |
| `just ingest <pdf> <id> [book\|paper]` | Add a PDF |
| `just stage <book> <ch> [stage]` | Run one stage with the AI engine chosen in the app |
| `just slides <book> <ch>` | Rebuild the slide PDFs from `slides/*.yaml` |
| `just engines` | Which AI engines are installed |
| `just list` | Every source and unit with its stage status |
| `just serve` | Start the app at http://localhost:8765 |

`<book>` is the id in `books.yaml`; `<ch>` is the chapter number (a paper is `1`).

## Running stages yourself in an agent

Open your agent in the project folder. The project's rules are in `AGENTS.md` (Codex reads it; `CLAUDE.md` and
`GEMINI.md` import it for Claude Code and Gemini CLI).

- **Claude Code:** `/teach boyd-cvx 4 --stage map`, then `/clear`, then `/teach boyd-cvx 4 --stage next`, …
- **Codex, Gemini CLI, others:** ask *"Read AGENTS.md and .claude/skills/teach/SKILL.md, then run
  `/teach boyd-cvx 4 --stage map`"*. Start a new session for each stage.

One stage per session, always. `HANDOFF.md` tells the next session where to pick up.

## Asking an agent for help with exercises

Good: *"Explain why the low-variance resampler uses one random number"*, *"Which line of Table 4.3 does my
`pf_step` get wrong? Don't fix it, tell me where to look."*

The project instructs agents not to write your `exercise.py` for you. Asking them to explain, quiz you or check
your reasoning is exactly what they are there for.
