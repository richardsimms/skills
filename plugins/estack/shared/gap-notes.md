# Gap notes

A gap note records a request that no installed skill covered. The loop still does the work with its best judgement, then writes a gap note. The notes feed the weekly triage, which is the only place skills get created or changed. Never create or edit a skill yourself to close a gap.

## Where notes go

Write every note to **`~/.claude/estack/gaps/`**, whichever project the loop is running in. Create the folder if it doesn't exist. One fixed folder means triage reads one place and sees every loop's notes, instead of hunting through each project's tree. It also keeps the notes out of the project's own repo, where they'd show up in diffs and commits.

Name each note `YYYY-MM-DD-short-slug.md`, using today's date and a few words for the ask, e.g. `2026-12-11-pricing-table-density.md`. If that name is taken, add `-2`.

### When the home folder won't last

In a cloud or container session (Claude Code on the web, a CI job, a dev container), the home folder is usually thrown away when the session ends, and a note written there is lost before triage sees it. When the session looks like one of these (the home folder is `/root` or the working folder is under `/home/user`, or the user has said so), still write the note, but also put its full text in the loop's report under "Gap note", and say that it needs copying into `~/.claude/estack/gaps/` on the user's own machine.

In every session, name the note's path in the report.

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

- **`date`:** the day the note was written.
- **`loop`:** the loop that hit the gap, without the `-loop` suffix: `screen`, `build-new`, `mobile`, `polish`, `system` or `tool`.
- **`status`:** always `open` when a loop writes it. Only the gap loop skills change it: `gap-triage` sets `grouped`, `gap-draft` sets `skill-drafted`, and `gap-prove` sets `closed` only when the rerun clearly improves on the original.
- **`theme`:** leave empty. `gap-triage` fills it in with the theme's slug.
- **Ask:** quote the request rather than paraphrase it.
- **What I made:** give a path to the output, with the project it's in, since the note lives outside the project.
- **Skills tried:** each skill considered and why it didn't fit.
- **What a 10/10 would need:** name the missing decision, limit or reference. "A rule for how dense a pricing table can get before it splits into tabs" is useful; "better guidance on tables" is not.

## After a note is written

The rest of the loop runs on themes, groups of notes one skill could close. `gap-themes.md` holds the theme record, where the user's 10/10 examples go, and the statuses. The skills are `gap-triage` (weekly), `gap-draft` and `gap-prove`.
