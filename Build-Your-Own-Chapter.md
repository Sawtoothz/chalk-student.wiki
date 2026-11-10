# Build your own chapter

You need: a PDF you are allowed to use (your own copy of a book, or a paper), and an AI engine set up
([Choose an AI engine](Choose-an-AI-Engine)).

## 1. Add the PDF

In the Library, drop the PDF on the **ADD** tray (or click it). Give it a short id, such as `boyd-cvx`, and choose
**book** or **paper**. Chalk reads the outline, finds the chapters and guesses the page offset between printed page
numbers and PDF pages. Check one page: if the guess is wrong, fix `offset:` in `books.yaml` (`just probe <id>` helps).

From the terminal: `just ingest ~/Downloads/cvx.pdf boyd-cvx book`.

## 2. Teach a unit

Click the book, then **Teach** on a chapter. The **Run** page shows the stages and the agent's live log.

| Stage | What the agent writes | Reads the book? |
| --- | --- | --- |
| map | `map.md`: sections, verdicts, times, inventory of equations | yes, all of it |
| highlight | `highlights.json` → `annotated.pdf` | yes |
| lecture | `lecture.md` and generated figures | must-read sections |
| cards | `translate.md`: equation-to-code cards (papers: also the implementation plan) | equation pages |
| exercises | `exercises/`: stubs, oracle tests, clues, solutions | no |
| session | `session.py`, `interactive.html` | no |
| build | annotated PDF, figures, Reader; fixes until `just check` says ship | no |
| review | an independent review against the book; `REVIEW.md` | yes |
| slides | `slides/class.pdf`, `slides/review.pdf` | no |

Each stage runs in a fresh session and leaves `HANDOFF.md` for the next. After a stage finishes, press
**Continue to <stage>**; or switch **Auto-run** on to run them all. Stop any time with **Stop this stage**.

Note: packages you build yourself include their own `exercises/solutions/`. Use them as the clue of last resort.

## 3. Check it

```bash
just check boyd-cvx 4        # must end with: VERDICT: ship
just view  boyd-cvx 4
```

Read `REVIEW.md` first: it lists what the reviewer found and fixed. If something in the package disagrees with the
book, the book wins. Tell the agent, or note it in `learner.yaml` under `feedback:`.

Next: [Command line and any AI agent](Command-Line-and-Any-AI-Agent).
