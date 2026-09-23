# second-brain-kit

A second brain you own: plain files that tell your AI who you are, what you're working on, and every correction you've ever made, with the reason. Built for the **Mind Hour** workshop at The Hive, Karachi (23 Sep 2026).

Your AI changes, your laptop changes, the files stay yours.

## Pick your level

| Level | What it is | Needs |
|---|---|---|
| **1. Brain file** | One note you paste into any AI. It returns one next step, you log what you chose and did. | Any phone, any AI |
| **2. Brain folder** | The same idea as a folder: `CLAUDE.md` (who you are, your rules) plus `memory/` (one fact per file). Your AI reads it every session and writes to it when you correct it. | Claude Code (or Codex / Gemini CLI) |
| **3. Crosscheck** | Three different AIs (Claude, GPT, Gemini) review the same plan, code or decision independently, then challenge each other. On code and plans, agreement is signal; on decisions, even agreement gets challenged. | Level 2 + Codex CLI + Google Antigravity CLI (`agy`) |

## Level 1: the brain file (phone)

Open [`phone/brain-file.md`](phone/brain-file.md), copy the box into a note, fill four lines, paste it into ChatGPT or Gemini. That's the whole thing. Add a `LOG` line every time you use it; the next answer builds on what you already did.

## Level 2: the brain folder (Claude Code)

Needs [Claude Code](https://claude.com/claude-code) installed. Then:

```bash
git clone https://github.com/SameerKhan/second-brain-kit.git
cp -r second-brain-kit/starter ~/my-brain
mkdir -p ~/.claude/skills && cp -r second-brain-kit/skills/remember ~/.claude/skills/
cd ~/my-brain && claude
```

Then:

1. Fill in the top of `CLAUDE.md` (who you are, how you work, your rules). Five minutes.
2. Work normally. When the AI gets something wrong, say **"remember: …"**. It writes one file to `memory/` with the fact, **why**, and **how to apply** it, and adds a line to `memory/MEMORY.md`.
3. Next session, it reads the index first. Corrections stick.

The pattern in [`starter/CLAUDE.md`](starter/CLAUDE.md) is the one Sameer runs on his own machine every day, trimmed to the essentials. [`examples/memory-example.md`](examples/memory-example.md) is a real memory from Sameer's system, so you can see the shape. Your `memory/` starts empty.

**Using Codex CLI or Gemini CLI instead?** Rename `CLAUDE.md` to `AGENTS.md` (Codex) or `GEMINI.md` (Gemini CLI), then run `codex` or `gemini` in the folder. The memory instructions are plain English. The `remember` skill is Claude Code only; in other tools just say "save this to memory/ following the rules in AGENTS.md".

## Level 3: crosscheck (three AIs, one decision)

Sameer's multi-model skills live in their own repo: **[SameerKhan/model-crosscheck](https://github.com/SameerKhan/model-crosscheck)**.

- `tri-review`: Claude, Codex and Gemini review the same diff; findings are ranked by how many models agree.
- `tri-plan`: Claude drafts a plan, the other two tear it apart, up to three rounds.
- `tri-research`: every number gets a source and a status (confirmed, corrected, disputed).
- `tri-decide` and `tri-strategy`: hard decisions argued from different lenses, ending in a decision record.
- `dual-plan`, `dual-review`: the two-model versions.

Needs Codex CLI for the `dual-*` and `tri-*` skills, plus Google Antigravity CLI (`agy`) for every `tri-*` skill. Install inside Claude Code, one command at a time:

```
/plugin marketplace add SameerKhan/model-crosscheck
```

```
/plugin install crosscheck@model-crosscheck
```

Plugin skills are namespaced: run them as `/crosscheck:tri-review`, `/crosscheck:tri-plan` and so on.

Also by Sameer: **[apple-photos-to-social](https://github.com/SameerKhan/apple-photos-to-social)**, which reviews an Apple Photos library and turns it into post ideas, privately, on your Mac.

## Rules that keep a brain healthy

- **One fact per file.** A wrong memory can be fixed without touching the rest.
- **Always write the Why.** It's what lets the AI handle the case your rule didn't anticipate.
- **Absolute dates.** "23 Sep 2026", never "yesterday".
- **No secrets, ever.** No passwords, keys, ID or bank numbers, and nothing private about other people. Whatever you paste into an AI, that company keeps a copy.
- **You decide what goes in.** The AI can suggest a memory; you approve it.

## License

MIT
