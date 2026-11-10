# Choose an AI engine

Building a package is done by an **AI coding agent**. It follows Chalk's pipeline (`.claude/skills/teach/`) and
rules (`AGENTS.md`). Choose which agent in the app: click **AI: …** in the top bar.

![The AI engine page](images/ai.png)

## Install one

| Engine | Install | Log in once (in a terminal) |
| --- | --- | --- |
| **Claude Code** | `curl -fsSL https://claude.ai/install.sh \| bash` | `claude`, then `/login` |
| **OpenAI Codex CLI** | `npm install -g @openai/codex` | `codex login` |
| **Gemini CLI** | `npm install -g @google/gemini-cli` | `gemini` |
| **Custom command** | any agent CLI that takes a prompt | its own |

Codex and Gemini need Node.js 18 or newer for `npm`.

## Set it up

1. **Pick** the engine with its radio button. The badge shows **installed** or **not installed**.
2. **Strong model**: used for the stages that read the book (map, highlight, lecture, cards), exercises and review.
   Put your most capable model here.
3. **Fast model**: used for session, build and slides. Leave either field empty to use the engine's default.
4. **Command** (folded): the exact command Chalk runs. Change it only if the tool's options changed. `{prompt}` is
   required, and `{model}` is dropped together with its flag when the model is empty.
   For example, a custom engine: `aider --yes-always --model {model} --message {prompt}`.
5. **Test** sends a one-line prompt. **"Works: it answered."** means the engine is installed and logged in. A test
   costs a few cents.
6. **Save**.

From the terminal, `just engines` shows the same thing:

```console
$ just engines
* claude  Claude Code        installed: /home/you/.local/bin/claude   strong=opus fast=sonnet
  codex   OpenAI Codex CLI   not installed   strong=(default) fast=(default)
  gemini  Gemini CLI         not installed   strong=(default) fast=(default)
  custom  Custom command     not installed   strong=(default) fast=(default)
```

> [!WARNING]
> **Cost:** a whole chapter is about nine stages and costs roughly **$20–30** with strong models (a paper costs
> less). **Quality:** a weaker model writes packages that *look* complete but are subtly wrong. Whatever the engine,
> trust a package only when `just check` says **ship** and the review stage has passed.

**Next →** [Build your own chapter](Build-Your-Own-Chapter)
