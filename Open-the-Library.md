# Open the Library

```bash
just serve
```

Open **http://localhost:8765**. The app runs only on your own machine.

![The Library room](images/library.png)

## The room

The Library is a small pixel-art room. Books stand on the shelf, papers lie in the **PAPERS** box on the table, and
the **ADD** tray takes new PDFs.

| Do this | What happens |
| --- | --- |
| Click a **book** or a **paper** | It flies to the middle and opens to its table of contents |
| Click **ADD** (or drop a PDF on the room) | The "Add a PDF" card opens ([Build your own chapter](Build-Your-Own-Chapter)) |
| Click **Chalky** | The mascot hops and gives you a tip |
| **Esc** | Closes the open book or card |
| **← / →** | Turns the pages of an open book's contents |

### An open book

![A book open to its contents](images/library-book.png)

Each row is one unit (a chapter, or the whole paper). The nine squares are its stages (map, highlight, lecture,
cards, exercises, session, build, review, slides), and a filled square means that stage is done. **Reader** opens a
finished package; **Teach** builds a new one.

> [!NOTE]
> The contents show "PDF missing at library/…pdf". That's normal: book PDFs are copyrighted and not in the
> repository. You can study the finished packages without them. To see the annotated pages, add your own copy (see
> [Study a package](Study-a-Package#the-annotated-chapter-needs-your-copy-of-the-book)).

### Meet Chalky

![Chalky](images/chalky.png)

Chalky strolls, reads, naps, watches the moon from the window sill, and climbs to the chalkboard to write formulas.
Click it for a tip.

## The top bar

![Top bar](images/topbar.png)

| Item | What it does |
| --- | --- |
| **Library** | Back to the room from anywhere |
| **AI: …** | Which AI agent builds packages ([Choose an AI engine](Choose-an-AI-Engine)) |
| **Auto-run** | When on, building a chapter runs every stage in a row. It spends money on your AI account, so leave it **Off** until you mean it |

In the Reader, **← Library** (or **Esc**) brings you back with the same book open.

**Next →** [Study a package](Study-a-Package)
