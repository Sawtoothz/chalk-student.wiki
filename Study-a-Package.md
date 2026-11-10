# Study a package

Open a Reader from the Library, or from the terminal:

```bash
just view thrun-pr 4        # prints the path of reader.html; open it in a browser
```

## The tabs

| Tab | What it is | How to use it |
| --- | --- | --- |
| **About** | What the package covers and how it was checked | Read once |
| **Annotated chapter** | The book pages with colour highlights and margin notes | Only appears once you have added your own copy of the book (below) |
| **Chapter map** | Sections with a verdict (must read, skim, skip), reading times, prerequisites, what the chapter feeds | Plan your reading from it |
| **Lecture** | Each must-read section in four layers: Picture, Intuition, Formal (the book's equations), Robots | Read alongside the chapter |
| **Equation to code** | One card per equation family: the shape of every symbol, naive code, robust code, cost, what breaks first | Keep open while you code |
| **Interactive session** | Live figures with sliders and "Predict first" prompts | Predict before you move a slider |
| **Slides** | Class and Review decks as PDF, with speaker notes and thumbnails | Revision; see [Slides and academic honesty](Slides-and-Academic-Honesty) |
| **Exercises** | The five tiers | See [Exercises, clues and tests](Exercises-Clues-and-Tests) |
| **Implementation**, **Code anchors** | Papers only: how to build the method, and links into the authors' code | Before you implement a paper |
| **Review record** | Confirms the package was checked before release | — |

## The annotated chapter needs your copy of the book

Book pages are copyrighted, so the repository does not contain them. If you have the book (bought or from the
library), add your PDF and Chalk annotates it on your machine, with no AI involved:

```bash
mkdir -p library
cp ~/Downloads/probabilistic-robotics.pdf library/thrun-pr.pdf    # file name = the book's id in books.yaml
just teach thrun-pr 4                                               # highlights + margin notes, figures, Reader
```

The ids and file names are in `books.yaml` (`pdf: library/<id>.pdf`). If your edition's page numbers differ,
`just probe thrun-pr` reports the page offset to put in `books.yaml`.

## A study plan for one chapter

1. **Chapter map** (10 min): decide what to read closely.
2. **Read** the must-read sections with the annotated chapter or your book, and the **Lecture** beside it.
3. **Interactive session**: do every Predict prompt honestly before checking.
4. **Exercises** T1 and T2 on paper, then T3 in code with the **Equation to code** cards open.
5. **T4** (debugging) and **T5** (a robot problem) when T3 passes.
6. **Slides → Review deck** the next day, to check what stuck.

Expect about 10 minutes per must-read page and about 4 hours of coding per chapter.

Next: [Exercises, clues and tests](Exercises-Clues-and-Tests).
