---
name: remember
description: Save a durable fact, correction or preference into the second-brain memory folder (one fact per file, with Why and How to apply) and update the index. Use when the user says "remember", "don't forget", "from now on", "always", "never", or corrects you on something they will want corrected next time too.
---

# Remember

Turn what the user just said into a memory that future sessions will actually use.

## Steps

1. **Find the memory folder.** Look for `memory/MEMORY.md` next to the project's `CLAUDE.md` (or `AGENTS.md`). If it doesn't exist, create `memory/` and an empty `MEMORY.md` with a `# Memory index` heading.
2. **Check for an existing memory.** Read `MEMORY.md`. If a memory already covers this fact, update that file instead of creating a new one. If the new fact contradicts an old one, fix the old one.
3. **Refuse to store secrets.** Passwords, API keys, tokens, bank or ID numbers, and other people's private information never go into memory. Say so and stop.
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
   type: feedback
   ---

   The fact, in one or two sentences.

   **Why:** the reason or incident behind it. Ask the user if you don't know; never invent it.
   **How to apply:** what to do differently next time.
   ```

   Use absolute dates ("23 Sep 2026"), never relative ones.
6. **Add one line to `MEMORY.md`:** `- [Title](file.md): one-line hook`.
7. **Confirm in one line** what you saved and where.

## Good memories

- Specific: "Never start emails with 'I hope this finds you well'", not "write better emails".
- Carry the reason: the Why is what lets a future session handle a case the rule didn't anticipate.
- One fact per file, so a wrong memory can be fixed or deleted without touching the rest.
