# second-brain-kit

A folder of plain text files that tells your AI who you are, and remembers every
correction you give it, so you don't explain the same thing again in every new
chat. For Claude Code, and there is a version for your phone too.

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="images/remember-dark-narrow.png">
  <source media="(max-width: 600px)" srcset="images/remember-light-narrow.png">
  <source media="(prefers-color-scheme: dark)" srcset="images/remember-dark.png">
  <img alt="Step 1: you say, remember, always write prices with a comma, a customer read Rs 2500 as Rs 250. Step 2: the AI saves a small file with the rule, why, and how to apply it. Step 3: in a new chat you ask for a WhatsApp message about a cake that costs two thousand eight hundred, and it writes Rs 2,800." src="images/remember-light.png" width="100%">
</picture>

<sub>A real test of this kit, with a made-up bakery.</sub>

## Install

You need [Claude Code](https://claude.com/claude-code). Then, in your terminal:

```bash
git clone https://github.com/SameerKhan/second-brain-kit.git
[ -e ~/my-brain ] || cp -r second-brain-kit/starter ~/my-brain
mkdir -p ~/.claude/skills && cp -r second-brain-kit/skills/remember ~/.claude/skills/
cd ~/my-brain && claude
```

(If you already have a skill called `remember`, the third line replaces its
`SKILL.md`, so keep a copy first.)

Now tell it one thing it always gets wrong about you, and start with the word
"remember":

```
remember: never start my emails with "I hope this finds you well", nobody I know talks like that
```

Look inside `~/my-brain/memory/`. There is a new file, and you can read it, edit
it or delete it like any other file.

## Pick your level

I put this together for my session at SOCH MIND (The Hive, Karachi, 23 Sep 2026).
There are three levels, and for the first one you only need a phone:

| Level | What it is | What you need |
|---|---|---|
| [1. Brain file](#level-1-the-brain-file-phone) | one note you paste into any AI | a phone |
| [2. Brain folder](#level-2-the-brain-folder-claude-code) | a folder your AI reads and writes, this is the one in the picture | Claude Code |
| [3. Crosscheck](#level-3-crosscheck-three-ais-one-decision) | three rival AIs checking the same work | Claude Code, Codex and Antigravity |

## Level 1: the brain file (phone)

Open [`phone/brain-file.md`](phone/brain-file.md), copy the box into a note, fill
the four lines and paste the whole note into ChatGPT, Gemini or whatever you use.
It answers with one next step. Add a `LOG` line when you have done it, and the
next answer builds on that.

<details>
<summary><strong>See one filled in, and what came back</strong></summary>

<br>

A made-up bakery again, tried in Claude. These lines went under the "HOW TO USE
THIS FILE" part:

```
Now: I run a small home bakery and want to sell to two offices near me
Deciding: whether to start with cupcakes or brownies
Learned: people order when they have tasted it first
Rule for AI: be blunt, no pep talk
LOG:
27 Dec: DID ask my cousin who works in one of the offices, she said 40 people sit there
```

And the answer:

```
NEXT: Bake one tray of brownies, cut it into 40 pieces, and ask your cousin when you can bring them in for her office to taste, with your price and how to order on a note.
```

</details>

## Level 2: the brain folder (Claude Code)

After the install above, open `~/my-brain/CLAUDE.md` and fill in the top: who you
are, what you are working on, how you write. Keep it short, facts and not a
biography.

Then just work in that folder. When you say "remember", it saves. When you only
correct it, it shows you the line it wants to save and waits for your yes,
because it is your brain and you decide what goes in.

```
my-brain/
  CLAUDE.md          who you are and your rules, read in every session
  memory/
    MEMORY.md        the index, one line per memory
    feedback_...md   one fact per file, with the why
```

The why is the most useful line in the file. Here is a real one of mine: a transcription tool guessed that my vlogs were in Hindi and wrote a
whole transcript in the wrong script (they are in Urdu!). So the file doesn't only say
"use Urdu", it says what happened, and an AI that reads it knows what to do when
it sees the wrong script next time. [Read that memory](examples/memory-example.md)

<details>
<summary><strong>Use it with Codex or Antigravity</strong></summary>

<br>

Rename `CLAUDE.md` to `AGENTS.md`. Codex and Google's Antigravity CLI (`agy`)
both read that name. The `remember` skill is written for Claude Code, so in the
others say "save this to memory/ following the rules in AGENTS.md".

Google's older Gemini CLI reads `GEMINI.md`, but since 18 June 2026 free, Pro and
Ultra accounts use Antigravity instead.

</details>

<details>
<summary><strong>Doesn't Claude Code already have a memory?</strong></summary>

<br>

Yes, it takes its own notes, in a hidden folder under `~/.claude/projects/`. This one
sits in a folder you can see, asks before it saves a correction, and moves with
you when you change your laptop or your AI. You can use both.

</details>

## Level 3: crosscheck (three AIs, one decision)

I don't let one AI check its own work. So for the big things I ask three of them,
from three different companies: Claude, Codex and Gemini look at the same plan,
code or decision separately, and I get one report which says who found what.

It lives in its own repo, with the install and a real report:
**[model-crosscheck](https://github.com/SameerKhan/model-crosscheck)**.

## Rules that keep a brain healthy

- One fact per file, so you can fix a wrong one without touching the rest.
- Always write the why.
- Write real dates. "23 Sep 2026" still means something next year, "yesterday"
  doesn't.
- No secrets, ever. No passwords, keys, ID or bank numbers, and nothing private
  about other people. The files stay on your computer, but your AI company gets
  whatever the AI reads.

## More

[All my Claude Code skills](https://www.sameerahmedkhan.com/claude-code-skills/)
are on my site. If something here doesn't work for you,
[tell me](https://github.com/SameerKhan/second-brain-kit/issues).

[MIT license](LICENSE)
