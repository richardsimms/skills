---
name: screen-loop
description: "Takes one screen at a time through Emil Kowalski's course loop: decide (emil-prototype, only if undecided) → build with one material skill → refine (emil-ui-polish, then emil-animations if it moves) → review (emil-ui-review), looping back until review says ship, then emil-prep-for-prod once across the whole app. Use when the user asks to \"run the screen loop\", \"take this screen through the loop\", \"build this screen properly\", \"decide, build, refine, review\", or wants a screen built from scratch to Emil's standard. Not for a single quick fix, which goes straight to the owning skill."
---

# Screen Loop

Agents fail at screens in a predictable way: they try to one-shot the whole thing, and get it technically working but generic, with card-in-card layouts, gradient icons, every line of text the same size, and no edge cases handled. The fix is to stop treating a screen as one prompt. Each skill belongs to one moment in the work, and the moments run in order: **decide, build, refine, review.** Polishing a layout that's about to change wastes the polish, so the order matters.

## Before step 1

1. **Scope: one screen per pass.** Name it, e.g. `/settings/domains`. With several screens, run the loop on each in turn, then step 6 once at the end.
2. **Locate.** Read `../../shared/locating-skills.md` (relative to this skill's base directory; the same file as `${CLAUDE_PLUGIN_ROOT}/shared/locating-skills.md`) and find the skills below. If that file isn't there, this skill was copied without the rest of the estack plugin. Stop and tell the user to install it with `/plugin install estack@richardsimms`. Give the `Using:` line.
3. **Read** `../../shared/running-loops.md` and follow it throughout. It covers one skill at a time, checkpoints, staying in lane, looking between steps, and the report.

## Step 1 — Decide (only if undecided)

Is the user able to describe exactly what the screen should be?
- **Yes** → skip to step 2, and turn their description into a precise first prompt. Running a picker over a settled question wastes the run.
- **No, or the first attempt came back generic** → `emil-prototype`: three to five genuinely different versions behind a picker. **Checkpoint:** the user picks one, and it gets promoted.

Generic is partly intentional in product UI. The goal is predictable and consistent, so correctness wins over creativity here. A screen that looks plain but correct is ready for step 2. Don't keep prototyping to make it exciting.

## Step 2 — Build with one material skill

Pick the one skill for what the screen is made of, using `emil-ask-emil`'s "What is the thing?" question:

| The screen is mostly… | Skill |
| --- | --- |
| Something people type into or press | `emil-forms-and-inputs` |
| Cards, modals, dropdowns, shadows, borders | `emil-surfaces` |
| Text whose font, size, weight or line height is the problem | `emil-typography` |
| A component other people will reuse, where the props are the problem | `emil-component-design` |
| Palette and contrast | `emil-color` |

Invoke it with what's actually broken, e.g. *"the add-domain form accepts anything and Enter doesn't submit"*. One material skill per pass. If the screen needs two, run the second on the next pass of the loop, not alongside the first.

## Step 3 — Refine

1. `emil-ui-polish`, always. It's the pass that fixes the cheap feeling: truncation, tabular numbers, layout that holds its width, focus rings and pressed states.
2. `emil-animations`, but only if something on the screen moves or should.
3. Only when the user names the complaint, swap in the skill for it: feels slow → `emil-performance`, wrong on a phone → `emil-mobile-native`, can't reach it with a thumb, a keyboard or a screen reader → `emil-touch-and-accessibility`, looks vibe-coded → `emil-unslop-design`. Never run the whole refine group by default, for the one-skill-at-a-time reason.

## Step 4 — Review

`emil-ui-review` on the screen's diff. It opens with a verdict, then a ranked list of findings.

```
Verdict?
├── Ship it → this screen is done; go to the next screen, or step 6 if it was the last
├── Approve with changes → fix the findings, each with the skill it names, then done
└── Blocked → fix the blockers, then go back to the step the blockers point at
              (a broken form → step 2, a missing state or a jumpy layout → step 3)
              and run the loop again from there
```

Loop back **at most twice** per screen. If the screen is still blocked after that, stop and show the user what keeps failing. A third round is usually a design question that review can't settle, and it belongs with the user or with `emil-prototype`.

## Step 5 — Next screen

Repeat steps 1–4 for each screen in scope.

## Step 6 — Prep for prod, once, across the whole app

When every screen has been through the loop, run `emil-prep-for-prod` on the whole app or branch. It's the one exception to the one-skill rule: it crosses every lane on purpose, an inch deep. It catches what was never checked while building on a fast laptop, in light mode, with a seeded account and a mouse: dark mode, empty states, slow connections, the keyboard.

- If the user is still mid-build, run `emil-prep-for-prod audit` instead. It changes nothing and shows what's coming.
- Its "Needs a device" and "Needs a human" lists go straight into the report. Empty-state copy is the user's to write, and the skill flags it rather than inventing it.

Then follow the verification and report sections of `running-loops.md`. Prep for prod's Ship / Not yet is the verdict for the loop as a whole.

## When a skill isn't installed

| Missing | Do this |
| --- | --- |
| `emil-prototype` | Use the public `prototype` if installed. Otherwise ask the user to describe the screen and go to step 2. |
| The material skill | Build with `emil-design-foundations` if installed, and say step 2 ran without its material rules |
| `emil-ui-polish` | Stop at step 3 and say so. It's the backbone of refine. |
| `emil-ui-review` | Use the public `review-animations` for motion only, and say the rest went unreviewed |
| `emil-prep-for-prod` | Skip step 6. Run the verification section of `running-loops.md` and report without a verdict. |

## When no skill fits
If no installed skill covers this request, still complete the work
using your best judgement. Then write a gap note to
~/.claude/estack/gaps/ named YYYY-MM-DD-short-slug.md, using the format
and rules in `../../shared/gap-notes.md` (relative to this skill's base
directory). That folder is the same whichever project the loop runs in,
so weekly triage sees every note. Be specific in
"What a 10/10 would need": name the missing decision, limit or
reference, not a general quality wish. Don't create or edit a skill
yourself; skills only change through the weekly triage.
