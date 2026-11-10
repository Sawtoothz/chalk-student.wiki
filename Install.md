# Install

**Time:** about 20 minutes · **Runs on:** Linux, macOS, or Windows with WSL 2

> [!TIP]
> **On Windows?** The easiest way is Docker: see [Windows (and any OS) with Docker](Windows-and-Docker). It skips
> this whole page. Otherwise, install **WSL 2** with Ubuntu (`wsl --install` in PowerShell as administrator) and run
> every command below inside the Ubuntu terminal.

## Step 1: Tools

<details open>
<summary><b>Ubuntu / Debian / WSL</b></summary>

```bash
sudo apt install -y git python3 python3-venv build-essential libreoffice-impress
curl -LsSf https://astral.sh/uv/install.sh | sh          # Python package manager
sudo snap install just --classic                          # command runner (or: cargo install just)
```
</details>

<details>
<summary><b>macOS (Homebrew)</b></summary>

```bash
brew install git uv just
brew install --cask libreoffice
```
</details>

| Tool | Why |
| --- | --- |
| `git` | to download Chalk |
| `uv` | installs Python and every library Chalk needs into `.venv` |
| `just` | runs Chalk's commands (`just view`, `just test`, …) |
| LibreOffice | only to rebuild slide PDFs |

Open a **new terminal** afterwards so `uv` and `just` are found.

## Step 2: Get Chalk

```bash
git clone https://github.com/Sawtoothz/chalk-student.git
cd chalk-student
uv sync
just
```

If `just` prints a list of commands, you're set. Every `just` command runs inside `.venv` automatically, so you
never need to activate it.

## Step 3: Check it works

```bash
just view thrun-pr 4
```

It prints `open …/reader.html`. Open that file in your browser and you should see the chapter 4 Reader:

![The Reader](images/reader-about.png)

> [!TIP]
> The nicer way in is the app: `just serve`, then **http://localhost:8765**. See [Open the Library](Open-the-Library).

**Next →** [Open the Library](Open-the-Library)
