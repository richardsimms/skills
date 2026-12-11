# Gaps

A gap note records a request that no installed skill covered. When a loop finds no fitting skill, it still does the work with its best judgement, then writes a gap note. The notes are the input to the weekly triage, which is the only place skills get created or changed.

## Where notes go

Loops write notes to **`~/.claude/estack/gaps/`**, not to this folder. The loops run inside other projects, so a relative `gaps/` would scatter notes across every project; one user-level folder lets triage read every note in one place. The rules the loops follow, including what to do in cloud sessions whose home folder doesn't last, ship with the plugin in [`plugins/estack/shared/gap-notes.md`](../plugins/estack/shared/gap-notes.md). That file is the canonical copy of the format; keep the copy below in step with it.

This folder documents the format and holds [`_template.md`](_template.md) for writing a note by hand.

## Naming

One note per request, named `YYYY-MM-DD-short-slug.md`, e.g. `2026-12-11-pricing-table-density.md`.

## Format

```markdown
---
date: 2026-12-11
loop: polish
status: open        # open | grouped | skill-drafted | closed
theme:              # filled in at weekly triage
---

## Ask
What was requested, in the requester's words.

## What I made
What the loop produced without a fitting skill, with a path to the output.

## Skills tried
- skill-name: why it didn't fit

## What a 10/10 would need
The decisions, limits or references that were missing.
```

### Front matter

| Field | What goes in it |
| --- | --- |
| `date` | The day the note was written, `YYYY-MM-DD` |
| `loop` | The loop that hit the gap, without the `-loop` suffix: `screen`, `build-new`, `mobile`, `polish`, `system` or `tool` |
| `status` | `open` when written. Triage moves it to `grouped`, `skill-drafted` or `closed` |
| `theme` | Left empty by the loop. Triage fills it in to group related gaps |

### Sections

- **Ask:** the request as the requester put it, quoted rather than paraphrased.
- **What I made:** what the loop produced anyway, with a path to the output so triage can look at it.
- **Skills tried:** each skill considered, and why it didn't fit.
- **What a 10/10 would need:** the specific decision, limit or reference that was missing. "A rule for how dense a pricing table can get before it splits into tabs" is useful; "better guidance on tables" is not.

## Status lifecycle

| Status | Meaning |
| --- | --- |
| `open` | Written by a loop, not yet triaged |
| `grouped` | `gap-triage` has given it a `theme` alongside related gaps |
| `skill-drafted` | `gap-draft` has opened a PR for a skill that covers the theme |
| `closed` | `gap-prove` reran the ask with the drafted skill and the output was clearly better |

## The rest of the loop

After capture, three estack skills carry a note through to a skill, with the user deciding between them: `gap-triage` (weekly: group into themes, suggest one or two, the user picks), the user's own 10/10 examples, `gap-draft` (works back from the examples to a skill and opens a PR) and `gap-prove` (reruns the original asks and closes only the notes that clearly improved). Themes, the example format and theme statuses are in [`plugins/estack/shared/gap-themes.md`](../plugins/estack/shared/gap-themes.md).

## Rules

- Loops write notes; they never create or edit a skill to close a gap themselves.
- Triage happens weekly. The user picks which themes become skill work.
- The user writes the 10/10 examples and merges skill PRs. No agent does either.
