# Build your own chapter

You need two things:
- a PDF you're allowed to use: your own copy of a book, or a paper;
- an AI engine ([Choose an AI engine](Choose-an-AI-Engine)).

## 1. Add the PDF

Click the **ADD** tray in the Library, or drop the PDF on the room:

![Add a PDF](images/library-add.png)

| Field | What to enter |
| --- | --- |
| Short name | an id such as `boyd-cvx`, used in every command |
| Kind | **Book** (one unit per chapter) or **Paper** (one unit) |
| Title, Authors, Year | optional; read from the PDF if left empty |

Chalk reads the PDF's outline, finds the chapters, and guesses the offset between printed page numbers and PDF
pages. Check one page; if the guess is wrong, fix `offset:` in `books.yaml` (`just probe <id>` helps).

From the terminal: `just ingest ~/Downloads/cvx.pdf boyd-cvx book`

## 2. Teach a unit

Open the book and press **Teach** on a chapter. The **Run** page shows the stages, the agent's live log and the last
handoff:

![The Run page](images/run.png)

```mermaid
flowchart TB
  subgraph row1 ["1 · understand the chapter"]
    direction LR
    map --> highlight --> lecture --> cards
  end
  subgraph row2 ["2 · practise and package"]
    direction LR
    exercises --> session --> build --> review --> slides
  end
  row1 --> row2
  classDef book fill:#e3f3ec,stroke:#1d9e75;
  class map,highlight,lecture,cards,review book;
```

The green stages read the book; the others work from what was already written.

| Stage | The agent writes | Reads the book? |
| --- | --- | --- |
| map | `map.md`: sections, verdicts, times, an inventory of equations | ✅ all of it |
| highlight | `highlights.json`, then `annotated.pdf` | ✅ |
| lecture | `lecture.md` and its generated figures | ✅ must-read sections |
| cards | `translate.md`, the equation-to-code cards (papers: also the implementation plan) | ✅ equation pages |
| exercises | `exercises/`: stubs, oracle tests, clues, solutions | — |
| session | `session.py`, `interactive.html` | — |
| build | annotated PDF, figures and the Reader; fixes until `just check` says ship | — |
| review | an independent check against the book, written to `REVIEW.md` | ✅ |
| slides | `slides/class.pdf`, `slides/review.pdf` | — |

Each stage runs in a **fresh session** and leaves `HANDOFF.md` for the next one. When a stage finishes, press
**Continue to <stage>**, or turn on **Auto-run** to run them all. **Stop this stage** stops at any time.

> [!NOTE]
> Packages you build yourself include their own `exercises/solutions/`. Treat them as the clue of last resort.

## 3. Check it

```bash
just check boyd-cvx 4        # must end with: VERDICT: ship
just view  boyd-cvx 4
```

Read `REVIEW.md` first: it lists what the reviewer found and fixed. If the package disagrees with the book, **the
book wins**. Tell the agent, or note it in `learner.yaml` under `feedback:`.

**Next →** [Command line and any AI agent](Command-Line-and-Any-AI-Agent)
