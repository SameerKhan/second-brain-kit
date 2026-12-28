<!-- Privacy: this file stays on your computer, but your AI reads it every session and sends it to the AI company. Only write what you'd say on a stage: no secrets, no client or employer details, nothing private about other people. -->

# About me

<!-- Fill this in once. Your AI reads it at the start of every session. Keep it short: facts, not a biography. -->

- **Who I am:** (role, what you build, city)
- **What I'm working on:** (2 or 3 current projects)
- **How I write:** (tone, words you use, words you never use)
- **How to work with me:** (e.g. "short answers", "ask before deleting anything", "show the diff, skip the summary")

# Rules

<!-- One line each, for rules that apply in every session, whatever the task. Everything else goes in memory/. -->

- (e.g. Never use em dashes in anything I publish.)
- (e.g. Never invent a detail about my life. Ask me for the real one.)

# Memory

You have a memory folder at `memory/` next to this file. Use it.

**Before answering**, read `memory/MEMORY.md` (the index). Open any memory whose description looks relevant to the task. Claude Code loads the index by itself through this line:

@memory/MEMORY.md

**When to save a memory:**
- I say "remember", or tell you how I want something done from now on (type: feedback)
- I correct you: show me the one line you would save, and save it only if I say yes (type: feedback)
- You learn a durable fact about me, my work or my projects: ask me first here too (type: user / project)
- I point you at a tool, account, dashboard or document you'll need again (type: reference)

**Don't save:** things that only matter in this conversation, anything already in this file, or secrets (passwords, API keys, bank details, other people's private information).

**How to save:** one fact per file in `memory/`, named `<type>_<short-slug>.md`, with this shape:

```markdown
---
name: short-slug
description: one line, used later to decide if this memory is relevant
type: user | feedback | project | reference
---

The fact, in one or two sentences.

**Why:** the reason or the incident behind it.
**How to apply:** what you should do differently because of it.
```

Then add one line to `memory/MEMORY.md`: `- [Title](file.md): one-line hook`.

**Before saving**, check whether a memory already covers it. Update that file instead of creating a duplicate. If a memory turns out to be wrong, fix or delete it.

**Dates:** always write absolute dates ("23 Sep 2026"), never "yesterday" or "next week". If I only say "last week", write which week.
