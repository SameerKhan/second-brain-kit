---
name: remember
description: Save a durable fact, correction or preference into the second-brain memory folder (one fact per file, with Why and How to apply) and update the index. Use when the user says "remember", "save this", "add to my brain" or "from now on". When the user merely corrects you, offer to remember it and save only after they say yes.
---

# Remember

Turn what the user just said into a memory that future sessions will actually use.

## Steps

0. **Ask first unless asked.** If the user explicitly said "remember" (or similar), go ahead. If you are only inferring a memory from a correction, show the one-line fact you would save and wait for a yes. The user decides what goes into their brain.
1. **Find the memory folder.** Look for `memory/MEMORY.md` next to the project's `CLAUDE.md` (or `AGENTS.md` / `GEMINI.md`). If it doesn't exist, create `memory/` and an empty `MEMORY.md` with a `# Memory index` heading.
2. **Check for an existing memory.** Read `MEMORY.md`. If a memory already covers this fact, update that file instead of creating a new one. If the new fact contradicts an old one, fix the old one.
3. **Refuse to store secrets.** Passwords, API keys, tokens, bank or ID numbers, and other people's private information never go into memory. Say so and stop. For the user's own health, HR, family, employer or client details, warn that the AI company receives this file every session, and save only a de-identified version, only if they confirm. A story with nobody identifiable in it ("a customer misread the price") is fine as it is.
4. **Pick the type:**
   - `feedback`: a correction or a "do it this way" instruction
   - `user`: a fact about the person (role, preferences, how they work)
   - `project`: a fact about ongoing work, a decision, a deadline
   - `reference`: where something lives (a tool, a dashboard, a document)
5. **Write one file** named `<type>_<short-slug>.md`:

   ```markdown
   ---
   name: short-slug
   description: one line that will tell a future session whether this is relevant
   type: feedback | user | project | reference   (pick one)
   ---

   The fact, in one or two sentences.

   **Why:** the reason or incident behind it. Ask the user if you don't know; never invent it.
   **How to apply:** what to do differently next time.
   ```

   Use absolute dates ("23 Sep 2026"), never relative ones. If the user only said "last week", write which week. In "How to apply", add only what follows from what the user said.
6. **Add one line to `MEMORY.md`:** `- [Title](file.md): one-line hook`.
7. **Confirm in one line** what you saved and where.

## Good memories

- Specific: "Never start emails with 'I hope this finds you well'", not "write better emails".
- Carry the reason: the Why is what lets a future session handle a case the rule didn't anticipate.
- One fact per file, so a wrong memory can be fixed or deleted without touching the rest.
