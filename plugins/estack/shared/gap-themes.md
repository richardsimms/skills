# Gap themes

Gap notes (see `gap-notes.md`) record single requests no skill covered. A **theme** is a group of notes that one new or changed skill could close. Themes are where the rest of the gap loop happens:

| Step | Who | Skill | Theme status after |
| --- | --- | --- | --- |
| 1. Triage | Agent proposes, user picks | `gap-triage` | `waiting-on-examples` (picked) or `parked` |
| 2. 10/10 examples | The user, by hand | none | `examples-ready` |
| 3. Draft the skill | Agent, ending in a PR | `gap-draft` | `skill-drafted` |
| 4. Prove it | Agent, user reads the result | `gap-prove` | `proved` or `not-proved` |
| Merge | The user | none | `shipped` |

No agent merges a skill PR, writes a 10/10 example, or picks a theme for the user.

## Where themes live

Next to the notes, one folder per theme:

```
~/.claude/estack/gaps/
├── 2026-12-11-pricing-table-density.md     ← gap notes, flat
├── 2026-12-12-comparison-table-mobile.md
└── themes/
    └── dense-tables/
        ├── theme.md                        ← the theme record
        ├── examples/                       ← the user's 10/10 examples
        │   ├── 01-pricing-table.md
        │   └── 01-pricing-table/           ← optional: code, screenshots
        └── proof/                          ← gap-prove's reruns and verdicts
            ├── proof.md
            └── 2026-12-11-pricing-table-density/
```

The cloud-session caveat in `gap-notes.md` applies here too: a home folder that won't last loses the themes, so say so and paste what was written into the report.

## theme.md

```markdown
---
theme: dense-tables
status: waiting-on-examples   # waiting-on-examples | examples-ready | skill-drafted | proved | not-proved | shipped | parked
picked: 2026-12-14
skill: new                    # new, or the name of the skill to change
pr:                           # URL, set by gap-draft
---

## Gap
One or two sentences: what keeps going wrong, across the notes.

## Notes
- 2026-12-11-pricing-table-density
- 2026-12-12-comparison-table-mobile

## What the skill must decide
The missing decisions, limits and references, merged from the notes'
"What a 10/10 would need" sections. Each one specific enough to test.

## Examples wanted
One line per example the user is asked to make, each tied to a note.
```

The theme's slug is short and kebab-case, and goes into each note's `theme:` field.

## 10/10 examples

The user makes these. They're the target the drafted skill is worked back from, and the bar `gap-prove` judges against, so each one shows a result the user would ship without changes. Put each in `examples/` as `NN-short-slug.md`, with any code, screenshots or recordings in a folder of the same name:

```markdown
---
note: 2026-12-11-pricing-table-density   # the gap note it answers, or "none"
---

## The ask
The request this example answers, in the requester's words.

## The 10/10
The result itself, or a path to it in the folder beside this file.

## Why it's right
The decisions that make it a 10/10, one per line, each one a rule a
skill could follow: "splits into tabs past 4 plans", not "feels clean".

## Not this
Optional: what a near miss looks like and why it misses.
```

"Why it's right" carries most of the weight. The drafting agent turns those lines into the skill's rules, so a line that only says the example looks good gives it nothing to work from.

When the user has added the examples they want, they set `status: examples-ready` in theme.md, or tell `gap-draft` to go ahead. One example is enough to draft from; two or three that differ make the rules less likely to overfit.

## Statuses

| Theme status | Meaning | Its notes' status |
| --- | --- | --- |
| `waiting-on-examples` | Picked at triage, waiting on the user's 10/10 examples | `grouped` |
| `examples-ready` | Examples in, ready to draft | `grouped` |
| `skill-drafted` | A skill PR is open | `skill-drafted` |
| `proved` | The rerun clearly improved on every note it closes | proved notes `closed`, others back to `grouped` |
| `not-proved` | The rerun didn't clearly improve | `skill-drafted`, until the PR is changed and proved again |
| `shipped` | The user merged the PR | `closed` |
| `parked` | Seen at triage and not worth a skill now | `grouped` |
