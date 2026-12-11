---
name: gap-triage
description: "Weekly triage of estack gap notes: reads the open notes in ~/.claude/estack/gaps/, groups them into themes one skill could close, suggests the one or two themes worth fixing, and, once the user picks, writes the theme records, sets each note's theme and status, and lists the 10/10 examples the user needs to make. Use when the user says \"triage the gaps\", \"weekly triage\", \"gap triage\", \"what gaps came up this week\", \"group the gap notes\" or runs /estack:gap-triage. Not for writing a single gap note (the loops do that) or drafting a skill (that's gap-draft)."
---

# Gap Triage

Gap notes pile up one request at a time, and one request is a poor reason to write a skill. Triage looks across them for the same missing decision turning up again, and puts the one or two strongest in front of the user. The user picks. This skill never picks for them, because which gaps matter is a call about their work.

## Before starting

Read `../../shared/gap-notes.md` and `../../shared/gap-themes.md` (relative to this skill's base directory; the same files as `${CLAUDE_PLUGIN_ROOT}/shared/…`). If they aren't there, this skill was copied without the rest of the estack plugin. Stop and tell the user to install it with `/plugin install estack@richardsimms`.

## Step 1 — Read

1. List `~/.claude/estack/gaps/*.md`. If the folder is missing or holds no notes, say so in one line and stop. In a cloud or container session, add that notes written by earlier sessions won't be here, and ask whether the user has notes to paste.
2. Read every note with `status: open`. Also read `grouped` notes whose theme is `parked`: a parked theme that's gained notes may be worth raising again.
3. Read every `themes/*/theme.md`, so a new note can join a theme that already exists rather than starting a duplicate.

## Step 2 — Group

Group by the **missing decision**, not by the surface. Two notes about tables share a theme only if the same rule would have fixed both; a pricing table that needed a density limit and a data table that needed a sort affordance are two themes. Read "What a 10/10 would need" first: it's where the missing decision is named. "Ask" and "Skills tried" are supporting evidence.

- A note that fits an existing theme joins it.
- A note that fits nothing stays on its own as a one-note theme. Don't force it into a group.
- A note too vague to group ("make it better") gets flagged. It can't be grouped until its "What a 10/10 would need" names something.

## Step 3 — Suggest one or two

Rank themes by:

1. **Recurrence:** notes across different weeks, loops or projects beat several notes from one sitting.
2. **Specificity:** a theme whose missing decisions are concrete enough to write as rules and test.
3. **Cost of the gap:** how far "What I made" fell short, judged from the notes.
4. **Fit:** a theme an existing skill nearly covers is cheaper to close as a change to that skill than as a new one. Note which skill, if any. Emil's own skills are his to change, so a gap in one of them becomes a new estack skill or a note to send him, never an edit to his copy.

Present a short table of all themes (slug, notes, loops, one-line gap), then the one or two you suggest, each with the reason in a sentence and the examples you'd ask the user for. Then stop and ask which to pick. **This is a checkpoint: don't pick for the user**, and don't write theme records before they answer. If they're away, leave the suggestion in the report and change nothing.

## Step 4 — Write what the user picked

For each theme the user picks:

1. Create `themes/<slug>/theme.md` in the format in `gap-themes.md`, with `status: waiting-on-examples`, today's date as `picked`, and `skill:` set to `new` or the skill to change. Merge the notes' "What a 10/10 would need" items into "What the skill must decide", removing duplicates but keeping each concrete. Under "Examples wanted", list one example per distinct kind of ask, each tied to a note.
2. Create an empty `themes/<slug>/examples/` folder.
3. In each of the theme's notes, set `theme: <slug>` and `status: grouped`.

For themes the user saw and didn't pick: set each note's `theme:` and `status: grouped`, and write a `theme.md` with `status: parked`, so next week's triage sees the grouping without redoing it. Notes left on their own stay `open`.

Change only the `theme:` and `status:` fields in a note. The rest is the loop's record of what happened.

## Report

```
Read: N open notes, N parked themes
Themes: <slug> (N notes, loops) · …
Picked: <slug> → waiting on your examples: <one line each>
Parked: <slug>, …
Still open: <note>, … (why)
Too vague to group: <note> (what it's missing)
```

Then tell the user how the examples work, once: what goes in an example file and where (the format in `gap-themes.md`), and that when they've added them they can set `status: examples-ready` or run `/estack:gap-draft <slug>`.
