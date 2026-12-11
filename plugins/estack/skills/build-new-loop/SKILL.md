---
name: build-new-loop
description: "Runs Emil Kowalski's Build Something New workflow on one new piece of UI, in his order: /prototype → /animate → /break-ui → /review-animations → /learn-taste. It explores directions, builds the motion, stress-tests it with worst-case data, reviews the motion strictly, then turns the session's corrections into rules. Uses Emil's free public skills. Use when the user says \"build something new\", \"run the build-new loop\", \"build this component the Emil way\", \"explore, build, break, review\", or starts a new component, card, menu or flow from scratch."
---

# Build Something New

This is Emil's sequence for one new piece of UI, from his public library (aiforui.dev/skills): explore it, build it, break it, review it, and keep what you learned.

| # | Skill | Job |
| --- | --- | --- |
| 1 | `prototype` | Several genuinely different versions behind a picker. You pick one, and it gets promoted. |
| 2 | `animate` | Motion, decided in order: whether to animate, purpose, tool, properties, curve, interruption, exit |
| 3 | `break-ui` | Worst-case data behind a Demo data / Worst case toggle, and a report of what broke |
| 4 | `review-animations` | A strict motion review that ends in Block or Approve |
| 5 | `learn-taste` | This session's corrections turned into rules, with reasons |

**Keep this order.** Motion goes in before breaking, so the worst case is tested with the motion running (a long name inside an animating row, forty items staggering in). Review goes after breaking, because the fixes from step 3 change layout and the motion has to be judged on the final layout. Taste comes last because it learns from every correction made in steps 1–4.

## Before step 1

1. **Scope: one piece of UI.** A component, a card, a menu, a flow. For a whole screen, use `screen-loop`.
2. **Locate.** Read `../../shared/locating-skills.md` (relative to this skill's base directory; the same file as `${CLAUDE_PLUGIN_ROOT}/shared/locating-skills.md`) and find the five skills. If that file isn't there, this skill was copied without the rest of the estack plugin. Stop and tell the user to install it with `/plugin install estack@richardsimms`. They come from Emil's free library (`npx skills@latest add emilkowalski/skills`). The course's `emil-prototype`, `emil-animations` and `emil-learn-taste` are acceptable fallbacks under the other-spelling rule. Give the `Using:` line.
3. **Read** `../../shared/running-loops.md` and follow it throughout. Steps 1, 3 and 5 all have checkpoints.

## Step 1 — prototype

Invoke it with what the piece is and what it has to do. **Checkpoint:** the user picks a variant, and `prototype` promotes it into the real code and deletes the harness.

If the user already knows exactly what they want, skip this step and build the piece directly from their description. A picker over a settled question wastes the run.

## Step 2 — animate

Run `animate` on the promoted piece. Its first question is whether it should animate at all. If the answer is no, record that and move on. A piece with no motion skips step 4 too.

## Step 3 — break-ui

Run `break-ui` on the piece. **Checkpoint:** it renders the worst case behind its toggle, reports, and stops for the user to flip the toggle and look.

- Fix what it lists under "What broke". The loop counts as the request for those fixes.
- Leave "Decisions for you" to the user, e.g. whether a long name truncates or wraps.

## Step 4 — review-animations

Run `review-animations` on the motion as it is now.

- **Block** → fix the findings with the values it cites from its standards file, then re-review once.
- Still blocked after that → stop and show the user the remaining findings. Don't keep cycling.
- **Approve** → step 5.

Skip this step if step 2 decided nothing should animate.

## Step 5 — learn-taste

Run `learn-taste` on this session. It collects the corrections the user made in steps 1–4 (said out loud, edits to files the agent wrote, repeated nudges), filters them, and proposes rules with their reasons. **Checkpoint:** it writes only the rules the user approves.

Skip it if the user corrected nothing.

Then follow the verification and report sections of `running-loops.md`.

## When a skill isn't installed

| Missing | Do this |
| --- | --- |
| `prototype` | `emil-prototype`. If neither is installed, ask the user to describe the piece and build it directly. |
| `animate` | `emil-animations` |
| `break-ui` | Lane E (stability and states) of `emil-prep-for-prod`, labelled as a stand-in. It covers empty, loading and error states, not hostile data. |
| `review-animations` | The review checklist in `emil-animations`, labelled as a stand-in |
| `learn-taste` | `emil-learn-taste`. If neither is installed, list the corrections in the report so the user can keep them. |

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
