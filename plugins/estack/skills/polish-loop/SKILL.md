---
name: polish-loop
description: "Runs Emil Kowalski's Polish Your Product workflow over an app, one installed skill at a time in a fixed order: /break-ui, /fix-layout-shift, /mobile-native, /review-animations, then /emil-design-eng, fixing what each pass finds before the next one starts. Use when the user says \"polish my app\", \"polish the product\", \"polish your product\", \"run the polish workflow\", \"polish pass on the whole app\", \"make the app feel finished\", or names that sequence of skills. Not for a launch-week defect sweep (that's emil-prep-for-prod) or a single component (that's emil-ui-polish)."
---

# Polish Loop

Different users notice different failures. Some judge an app by how it holds up on a phone, some by whether the page jumps while they read it, some by its motion. A polish pass that only looks at one of these leaves the others broken. This workflow runs five passes over the same scope in a fixed order, so each kind of user gets a pass built for them.

## The sequence

| # | Skill | What the pass is for |
| --- | --- | --- |
| 1 | `break-ui` | Push the interface into the states nobody built for (empty, loading, error, long content, extreme input) and fix what breaks |
| 2 | `fix-layout-shift` | Stop anything moving after the user starts reading |
| 3 | `mobile-native` | Make it feel installed on a phone, not like a website |
| 4 | `review-animations` | Review the motion that's there and fix what's wrong |
| 5 | `emil-design-eng` | A final pass for taste and craft |

**Never reorder the passes.** One reason is to fix structure before feel. Animations reviewed on a layout that still jumps get tuned against movement that step 2 then removes. A taste pass done before the edge cases exist gets thrown away when step 1 adds the empty and error states. Each pass works on the result of the one before it.

## Step 0 — Scope, then locate

1. **Scope.** Use the routes, screens or components the user names. If they name none, use the routes touched on the current branch compared with the main branch. If there's no git history to go on, ask once which routes to cover. Five deep passes over a whole app don't fit in one sitting, so write the scope down in one line before starting.
2. **Locate.** Read `../../shared/locating-skills.md` (relative to this skill's base directory; the same file as `${CLAUDE_PLUGIN_ROOT}/shared/locating-skills.md`). If that file isn't there, this skill was copied without the rest of the estack plugin. Stop and tell the user to install it with `/plugin install estack@richardsimms`. Find all five skills, plus `emil-ask-emil`, with its rules before step 1, and give the `Using:` line.
3. **Read** `../../shared/running-loops.md` and follow it throughout: one skill at a time, a concrete target for each, checkpoints, staying in lane, separate changes per step, looking between steps, verification and the report. This file only adds what's specific to polishing.

### When a step's skill isn't installed

This workflow comes from Emil's **free public library** (aiforui.dev/skills, github.com/emilkowalski/skills), not the paid course. `break-ui`, `fix-layout-shift`, `mobile-native`, `review-animations` and `emil-design-eng` all ship there. Install them with `npx skills@latest add emilkowalski/skills`, or add that repo as a Claude Code plugin marketplace (its plugin is called `emil`). Point the user there in the missing-skill notice, not to the course installer.

The course has its own `emil-mobile-native`, with different content. For step 3, use the public `mobile-native` when both are installed, because it's the one this workflow names.

After the one-line notice the locating rules require, use the stand-in below and **label every finding from it as coming from the stand-in**:

| Missing | Stand-in | What the stand-in doesn't cover |
| --- | --- | --- |
| `break-ui` | Lane E in `emil-prep-for-prod`'s `stability-and-states.md`: the four states of every data-driven view | Only states, not deliberately breaking the interface with hostile input |
| `fix-layout-shift` | Section 6 of `emil-performance` ("Zero layout shift from dynamic content"), then section 4 of `emil-ui-polish` | Any layout-shift method specific to the missing skill |
| `mobile-native` | Skip the step | Everything. No other skill covers the platform layer on a phone |
| `review-animations` | The "Review checklist" in `emil-animations`, with the Lapse recording from step 4 when it's available | The strict Block / Approve standards of the missing skill |
| `emil-design-eng` | `emil-ui-polish` | The design engineering philosophy layer, so say that the taste pass ran on polish rules only |

If a stand-in isn't installed either, skip the step and say so.

## Steps 1–5 — One pass at a time

Run each step's skill on the scope exactly as the skill says, then fix what it finds before the next step starts. The pass-specific rules:

- **Step 1, `break-ui`:** a checkpoint. It renders the worst case behind its toggle and stops. Fix what it lists under "What broke", and leave "Decisions for you" to the user.
- **Step 2, `fix-layout-shift`:** its method loads every page on a slow connection with the cache disabled, at mobile and desktop widths. Let it, rather than judging shifts from the code.
- **Step 3, `mobile-native`:** most of its checks need a real phone to confirm, so they go on the "needs a device" list.
- **Step 4, `review-animations`:** record the motion before reviewing it. If `@aiforui/lapse` is in the project's dependencies, follow Emil's motion review: slow the page to 0.25×, record the interactions under review, scrub to each frame that looks wrong, annotate it, and copy that frame's animation state. Attach the export to the finding it backs. A frame export shows *which* transition and curve is wrong, where a screenshot only shows that something looks off. After fixing, record again and check the frame.
  - **Block** → fix, then re-review once.
  - Still blocked → list what remains for the user.
  - If Lapse isn't installed, mention once that `emil-ask-lapse` can set it up, and review from the code.
- **Step 5, `emil-design-eng`:** the taste pass, on everything the first four left.

## After step 5 — Close the loop once

If step 5 changed layout or motion, run step 2 or step 4 again, **on the files step 5 touched and nothing else**. The taste pass often adds the exact things the earlier passes removed: a reveal that shifts the layout, a transition with no reduced-motion path. Do this at most once, because a third round becomes the passes fighting each other rather than the app getting better.

## Verify, then report

Run the verification section of `running-loops.md`: the five widths, touch emulation, slow 3G, an interrupted load, and before/after screenshots for every fix. If verification turns up a layout shift or a motion problem, it goes back to step 2 or 4 respectively. That counts as the one re-run above, not an extra one.

Then end with one short block:

```
Scope: <routes>
1 break-ui            fixed N · listed N · waiting on: <decisions> · (stand-in: …)
2 fix-layout-shift    …
3 mobile-native       …
4 review-animations   Approve | Block · Lapse exports: N
5 emil-design-eng     …
Re-run: <step, files> or none
Verification: <widths/touch/3G/interrupted: issues fixed> · screenshots: <path>
Needs a device or a person: <list>
Out-of-lane findings: <finding> → <owning skill>
```

Don't give a Ship / Not yet verdict. That's `emil-prep-for-prod`'s job, and this loop is about feel, not launch readiness.

## When this isn't the right loop

- **"We launch Thursday", "fix the blockers", a pre-release sweep** → `emil-prep-for-prod`. It crosses every lane an inch deep and ends with a verdict. This loop goes deep on five.
- **One component or screen that "feels unfinished"** → `emil-ui-polish`. Five passes over a single card is overhead.
- **A target the agent keeps missing** → `tool-loop`.
- **The screen is still being designed** → none of these. Polish fixes finished work, and polishing a layout that's about to change wastes the pass.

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
