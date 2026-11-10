# Troubleshooting

**`just: command not found` / `uv: command not found`**
Open a new terminal after installing, or add `~/.local/bin` (and `~/.cargo/bin`) to your PATH.

**`ModuleNotFoundError` when running a command**
Run `uv sync` in the project folder. Use `just …` commands, which run inside `.venv`.

**The Reader has no "Annotated chapter" tab**
The book pages are not in the repository. Add your own PDF as `library/<id>.pdf` and run `just teach <id> <ch>`
([Study a package](Study-a-Package)).

**Every test fails with `NotImplementedError: TODO`**
Expected: the stubs in `exercise.py` are waiting for your code.

**`just session` fails with `NotImplementedError`**
The notebook runs on your `exercise.py`; finish the T3 functions it uses, or use the Reader's Interactive session tab.

**A stage fails at once with "not found on PATH" or an authentication error**
The AI engine is not installed or not logged in. Open **AI: …**, press **Test** on the engine, and follow the hint.

**A stage ran but the next one did not start**
Auto-run stops when a stage fails, when you press Stop, or when a stage did not write its file. Open the Run page,
read the end of the log and the last handoff, then **Retry**.

**Slide PDFs did not rebuild**
`just slides <book> <ch>` needs LibreOffice (`libreoffice-impress` on Ubuntu).

**Can I open the app from another computer?**
The app has no login and lets AI agents edit files in the project. Keep it on `localhost`. If you must reach it
from another of *your* machines, use a private network such as Tailscale: `just serve <tailscale-ip> 8765`.
Never expose it to the internet.
