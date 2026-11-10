# Windows (and any OS) with Docker

Docker runs Chalk in a ready-made Linux container, so you don't need to install Python, `uv`, `just` or LibreOffice
yourself. This is the easiest way on **Windows**, and it works the same on macOS and Linux.

```mermaid
flowchart LR
  Y["Your PC<br/>chalk-student folder<br/>(your code, your notes)"] <-->|shared folder| C["Docker container<br/>Python, just, LibreOffice<br/>Chalk app"]
  C -->|http://localhost:8765| B[Your browser]
```

Your files stay in your normal folder: edit `exercise.py` with VS Code or any editor, and the container sees the
change immediately.

## 1. Install (once)

| Install | Notes |
| --- | --- |
| [**Docker Desktop**](https://www.docker.com/products/docker-desktop/) | Accept the **WSL 2** option when asked; restart if prompted. Start Docker Desktop and wait until it says *Engine running* |
| [**Git for Windows**](https://git-scm.com/download/win) | Default options are fine |
| An editor, e.g. [VS Code](https://code.visualstudio.com/) | Optional |

## 2. Get Chalk

Open **PowerShell** (or Command Prompt):

```powershell
git clone https://github.com/Sawtoothz/chalk-student.git
cd chalk-student
```

> [!TIP]
> It's faster if you clone inside WSL (`wsl` in PowerShell, then the same commands). The folder is then at
> `\\wsl$\Ubuntu\home\<you>\chalk-student`, and VS Code opens it with the WSL extension. A clone under `C:\` works
> too, just more slowly.

## 3. Start it

```powershell
chalk
```

That's `docker compose up`. The **first time** it builds the container: about 2 GB and a few minutes. After that it
starts in seconds. When the log shows `Uvicorn running`, open **http://localhost:8765**. It's the same Library as on
Linux:

![The Chalk library](images/library.png)

Stop it with **Ctrl+C** (or `docker compose down`).

## 4. Run commands

Every `just …` command in this tutorial becomes `chalk …`:

| Tutorial says | On Windows type | macOS / Linux with Docker |
| --- | --- | --- |
| `just test thrun-pr 4` | `chalk test thrun-pr 4` | `./chalk test thrun-pr 4` |
| `just clue thrun-pr 4 T3.2 1` | `chalk clue thrun-pr 4 T3.2 1` | `./chalk clue thrun-pr 4 T3.2 1` |
| `just view thrun-pr 4` | `chalk view thrun-pr 4`, then use **Reader** in the app | same |
| `just session thrun-pr 4` | `chalk session thrun-pr 4`, then open the `http://localhost:2718/?access_token=…` address it prints | same |

`chalk` uses the running container if the app is up, or starts a temporary one. Real output:

```console
> chalk test thrun-pr 4
…
FAILED exercises/tests/test_T3.py::test_is_neff - NotImplementedError: TODO
recorded: 0 passed, 31 failed
```

(All failing is right at the start: the stubs are waiting for your code. See [Exercises, clues and tests](Exercises-Clues-and-Tests).)

## 5. AI agents (only to build your own chapters)

The container has **no AI tool by default**: you don't need one to study the included packages. To add one:

1. Copy `.env.example` to `.env` (in the `chalk-student` folder).
2. Uncomment and set the tools you want, e.g. `CHALK_AI=@anthropic-ai/claude-code`. Codex is `@openai/codex` and
   Gemini is `@google/gemini-cli`; you can list several, separated by spaces.
3. Rebuild: `docker compose build`
4. Log in once, either:
   - interactively: `docker compose run --rm chalk claude` (then `/login`); `codex login`, or `gemini`, works the same way; or
   - with an API key: put `ANTHROPIC_API_KEY=…`, `OPENAI_API_KEY=…` or `GEMINI_API_KEY=…` in `.env`.

Logins are kept in a Docker volume, so you only do this once. Then pick the engine on the **AI** page:
[Choose an AI engine](Choose-an-AI-Engine).

> [!CAUTION]
> `.env` holds secrets: never commit it (it is already in `.gitignore`) and never share it.

## Troubleshooting

<details>
<summary><b><code>docker: command not found</code> or "cannot connect to the Docker daemon"</b></summary>

Start **Docker Desktop** and wait for *Engine running*, then open a new PowerShell.
</details>

<details>
<summary><b>"port is already allocated" (8765)</b></summary>

Another Chalk is already running. Stop it (`docker compose down`), or close the other program using port 8765.
</details>

<details>
<summary><b><code>bash\r: No such file or directory</code> or <code>$'\r': command not found</code></b></summary>

The files were checked out with Windows line endings. Chalk's `.gitattributes` prevents this for a fresh clone; if
you copied the files another way, re-clone with Git.
</details>

<details>
<summary><b>Everything is slow</b></summary>

Folders under `C:\` are shared into the container slowly. Clone inside WSL instead (see the tip in step 2).
</details>

<details>
<summary><b>I changed <code>.env</code> or pulled a new version and nothing changed</b></summary>

Rebuild: `docker compose build`, then `chalk` again.
</details>

<details>
<summary><b>Is the app reachable from other computers?</b></summary>

No. The container publishes its ports on `127.0.0.1` only, so just your own PC can open it. Keep it that way: the app
has no login.
</details>
