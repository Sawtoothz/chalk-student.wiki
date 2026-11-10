# Choose an AI engine

Building a package is done by an AI coding agent that follows Chalk's pipeline (`.claude/skills/teach/`) and rules
(`AGENTS.md`). You choose which one in the app: click **AI: …** in the top bar.

| Engine | Install | Log in once (in a terminal) |
| --- | --- | --- |
| Claude Code | `curl -fsSL https://claude.ai/install.sh \| bash` | `claude`, then `/login` |
| OpenAI Codex CLI | `npm install -g @openai/codex` | `codex login` |
| Gemini CLI | `npm install -g @google/gemini-cli` | `gemini` |
| Custom command | any agent CLI that takes a prompt, e.g. `aider --yes-always --model {model} --message {prompt}` | its own |

Codex and Gemini need Node.js 18 or newer for `npm`.

## On the AI page

1. **Pick** the engine with the radio button. The badge says whether it is installed.
2. **Strong model**: used for the stages that read the book (map, highlight, lecture, cards), exercises and review.
   Put your most capable model here. **Fast model**: session, build, slides. Empty means the engine's default.
3. **Command** (folded): the exact command Chalk runs. Change it only if the tool's options changed. `{prompt}` is
   required; `{model}` is dropped with its flag when the model is empty.
4. **Test** sends a one-line prompt and shows the answer. "Works: it answered" means the engine is installed,
   logged in and reachable. Test costs a few cents.
5. **Save**.

The same choice is used by `just stage` on the command line; `just engines` lists what is installed.

## Cost and quality

A whole chapter is about nine stages and costs roughly **$20–30** with strong models (less for a paper). A weaker
model writes packages that *look* complete and are subtly wrong, which is worse than no package. Whatever engine
built it, a package is only trustworthy when `just check` says `ship` and the review stage passed.

Next: [Build your own chapter](Build-Your-Own-Chapter).
