# Install

Chalk runs on **Linux** or **macOS**. On Windows, use **WSL 2** (Ubuntu) and run every command below inside it.

## 1. Tools

```bash
# Ubuntu / WSL
sudo apt install -y git python3 python3-venv build-essential libreoffice-impress
curl -LsSf https://astral.sh/uv/install.sh | sh          # Python package manager
sudo snap install just --classic                          # command runner (or: cargo install just, brew install just)
```

```bash
# macOS (Homebrew)
brew install git uv just
brew install --cask libreoffice
```

LibreOffice is only needed to rebuild slide PDFs. Open a new terminal afterwards so `uv` and `just` are on your PATH.

## 2. Get the project

```bash
git clone https://github.com/Sawtoothz/chalk-student.git
cd chalk-student
uv sync            # creates .venv with every Python dependency (Python 3.11 or newer)
just               # lists every command; if this prints a list, you are set up
```

Every `just` command runs inside `.venv` automatically; you do not need to activate it.

## 3. Check it works

```bash
just view thrun-pr 4
```

It prints `open …/reader.html`. Open that file in your browser: you should see the Reader for chapter 4 with its
tabs (Chapter map, Lecture, Equation to code, Interactive session, Slides, Exercises, …).

## 4. An AI agent (only for building new packages)

Studying the four included packages needs **no AI and no account**. To build your own chapters you need one AI
coding agent installed and logged in; see [Choose an AI engine](Choose-an-AI-Engine).

Next: [Open the Library](Open-the-Library).
