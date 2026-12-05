---
name: quack-brain
description: Project memory, "code first". Where knowledge lives (code comments + INDEX.md, gotchas, decisions, short feature cards, diary), what to read before acting and what to write after. Use when orienting on a repo, before touching unfamiliar code, after non-trivial work, when saving a discovery, or when the user says "document this", "save what we learned" or "update the docs".
---

# Quack Brain v5: code first, docs for the why

The code is the source of truth. Docs hold only what the code cannot say.

Docs that describe how the code works are a second copy of it, and every change can make them wrong.
An agent that trusts a stale doc starts on the wrong foot before it opens a single file.
(Idea from Matt Pocock, [Delete (most of) your docs](https://youtube.com/shorts/Fj8DKMbdIzU).)

Test for every line of docs: **which mistake does it prevent?** If you cannot name one, delete it.

## Where things live

| Knowledge | Place | Written by |
|---|---|---|
| How a file or function works, and why it is built that way | Comments in the code | Whoever changes the code |
| Map of the repo: folder, file, purpose, symbols | `documentation/INDEX.md` (+ `index/<folder>.md`) | `/quack:index` from the `quack` plugin, refreshed every session. Never by hand |
| A trap: symptom, cause, fix | `documentation/gotchas/NNN-slug.md` | After hitting it |
| A choice and the options turned down | `documentation/decisions/NNN-slug.md` | When choosing |
| Human name of a feature, where it lives, why it exists, facts outside the repo | `documentation/features/NNN-slug.md` (short card) | When a feature is born or changes purpose |
| What changed, why, what is missing | `documentation/diary/YYYY-MM-DD.md` | After every non-trivial task |
| Rules for the whole project | `CLAUDE.md`, short and stable | Rarely |
| Traps and patterns that cross projects | `~/.quack/brain/` (global) | When it applies to more than one repo |

## Code comments feed the map

`/quack:index` takes the **first comment of each code file** as that file's purpose in INDEX.md.
So the header comment is the cheapest doc there is: one line, next to the code, and it reaches the map by itself.

- Every non-trivial file starts with one line: what it is for. `// Sends the order confirmation email after payment`
- Above a non-obvious function or branch: the **why** (constraint, trap, business rule), not the what.
- A trap that lives in one spot: a comment in that spot, plus a gotcha file only if it can bite elsewhere.
- Never line numbers in docs: paths and symbol names only.

## Reading: before acting

1. `CLAUDE.md` (already loaded) and the "where work stopped" lines from the session hook.
2. `documentation/INDEX.md`, then only the sub-index of the folder you need. Missing in a git repo: suggest `/quack:index`.
3. List `gotchas/` and `decisions/` titles; open the ones that match the task.
4. The feature card, if the task touches a named feature.
5. Then the code: Grep, and Read with a line range.
6. The diary only on demand: grep it for a keyword to learn when and why something changed, or what was done outside git. Never read whole diary files by default.
7. The global brain only for traps or patterns that cross projects.

If a doc contradicts the code, the code wins: fix or delete the doc in the same change.

## Writing: after acting

**Always, after non-trivial work:** one diary line (the `quack:scribe` subagent can write it).

```
- [HH:MM] what changed + why. What is still missing. KEY INSIGHT: the non-obvious bit, if any.
```

The diary is worth most for what git cannot show: database rows written, panel or server settings changed,
content published without a commit, a service that failed or ran out of credits. Do not list files or line details: git has them.

**Only when it happened:**
- New trap: a gotcha, and a comment where the code is.
- Real choice between options: a decision.
- New or renamed feature: a feature card.
- Changed behaviour: update the code comments; the map follows by itself.

**When you touch any doc:** delete lines that describe code, lines nobody can name a mistake for, and anything the code now contradicts.

## Templates

Every file has YAML frontmatter: `type`, `date`, `tags`.

**Feature card (max ~15 lines):**
```markdown
---
type: feature
date: 2026-12-05
tags: [checkout, payments]
---
# 012 · Checkout
What it is for, in one or two plain sentences.

- Code: `src/features/checkout/`
- How to use it: the command or flow a person or agent runs, if any
- Outside the repo: payment provider account, webhook URL set in its dashboard, env var names
- Rules: gotchas/004-..., decisions/002-...
```
No file-by-file lists, no CSS classes, no component trees: those are in INDEX.md and in the code.

**Gotcha:**
```markdown
# Short title of the trap
**Symptom:** what you see. **Cause:** why it happens. **Fix:** what to do, and where the code comment is.
```

**Decision:**
```markdown
# What we chose
**Why:** the reason. **Turned down:** the alternatives and why not. **Date:** 2026-12-05.
```

## Coming from v4

`map.md`, `AST.md`, `encyclopedia.md`, `architecture.md`, `plans/`, `recaps/`, `bugs/` and `patterns/` inside a project are no longer needed.
Map: INDEX.md. Glossary: the feature card titles. Bugs: gotchas. Plans: the task itself, or the feature card while the work is open.
Do not create them in new repos. In old repos, migrate an area only when you are already working on it.
