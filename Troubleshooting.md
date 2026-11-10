# Troubleshooting

<details>
<summary><b><code>just: command not found</code> or <code>uv: command not found</code></b></summary>

Open a new terminal after installing, or add `~/.local/bin` (and `~/.cargo/bin`) to your `PATH`.
</details>

<details>
<summary><b><code>ModuleNotFoundError</code> when running a command</b></summary>

Run `uv sync` in the project folder, and use the `just …` commands, which run inside `.venv`. Outside `just`, prefix
with `uv run` (e.g. `uv run python -m pytest`).
</details>

<details>
<summary><b>The Reader has no "Annotated chapter" tab, or a book says "PDF missing"</b></summary>

Book pages aren't in the repository. Add your own PDF as `library/<id>.pdf` and run `just teach <id> <ch>`
([Study a package](Study-a-Package#the-annotated-chapter-needs-your-copy-of-the-book)).
</details>

<details>
<summary><b>Every test fails with <code>NotImplementedError: TODO</code></b></summary>

That's expected: the stubs in `exercise.py` are waiting for your code.
</details>

<details>
<summary><b><code>just session</code> fails with <code>NotImplementedError</code></b></summary>

The notebook runs on your `exercise.py`. Finish the T3 functions it uses, or use the Reader's **Interactive session**
tab.
</details>

<details>
<summary><b>A stage fails at once with "not found on PATH" or an authentication error</b></summary>

The AI engine isn't installed or isn't logged in. Open **AI: …**, press **Test** on the engine, and follow the hint
([Choose an AI engine](Choose-an-AI-Engine)).
</details>

<details>
<summary><b>A stage ran but the next one didn't start</b></summary>

Auto-run stops when a stage fails, when you press **Stop**, or when a stage didn't write its file. Open the Run page,
read the end of the log and the last handoff, then press **Retry**.
</details>

<details>
<summary><b>Slide PDFs don't rebuild</b></summary>

`just slides <book> <ch>` needs LibreOffice (`libreoffice-impress` on Ubuntu, `brew install --cask libreoffice` on
macOS).
</details>

<details>
<summary><b>Can I open the app from another computer?</b></summary>

> [!CAUTION]
> The app has no login, and it lets AI agents edit files in the project. Keep it on `localhost`. To reach it from
> another of **your own** machines, use a private network such as Tailscale (`just serve <tailscale-ip> 8765`).
> Never expose it to the internet.
</details>
