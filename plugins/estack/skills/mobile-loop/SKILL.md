---
name: mobile-loop
description: "Runs Emil Kowalski's Build for Mobile workflow, in his order: /pick-ui-library → /gestures → /mobile-native → /animation-performance. It picks proven touch components before hand-rolling any, makes drags and swipes track the finger 1:1, fixes the platform tells that make a web app feel like a website, then keeps motion inside the frame budget on a phone. Uses Emil's free public skills. Use when the user says \"build for mobile\", \"make this feel right on touch\", \"run the mobile loop\", or is building drawers, sheets, swipe-to-dismiss or other touch interactions for phones."
---

# Build for Mobile

This is Emil's sequence for making an app feel right on touch devices, from his public library (aiforui.dev/skills).

| # | Skill | Job |
| --- | --- | --- |
| 1 | `pick-ui-library` | Choose a proven library for drawers, sheets, toasts and so on, before building one |
| 2 | `gestures` | Drags, swipes and sheets that track the finger 1:1 and can be caught mid-animation |
| 3 | `mobile-native` | The CSS and meta-tag fixes: stuck hover, tap flash, `100vh`, input zoom, the notch |
| 4 | `animation-performance` | Composite-only properties and off-main-thread motion, inside the frame budget |

**Keep this order.** The library choice decides how much gesture code exists at all: a mature drawer library already handles velocity and interruption. Gestures go before platform fixes because `touch-action`, overscroll and safe areas interact with the gesture code. Performance goes last, because it's measured on the final motion, and phones are where the frame budget runs out first.

## Before step 1

1. **Scope.** The touch surfaces in question (a sheet, a swipeable list, the app shell) or the routes they live on.
2. **Locate.** Read `../../shared/locating-skills.md` (relative to this skill's base directory; the same file as `${CLAUDE_PLUGIN_ROOT}/shared/locating-skills.md`) and find the four skills. If that file isn't there, this skill was copied without the rest of the estack plugin. Stop and tell the user to install it with `/plugin install estack@richardsimms`. They come from Emil's free library (`npx skills@latest add emilkowalski/skills`). `pick-ui-library` is slash-only, so it's read from disk. Give the `Using:` line.
3. **Read** `../../shared/running-loops.md` and follow it throughout.

## Step 1 — pick-ui-library

For each touch component in scope, check the curated list before writing any gesture code. Hand-rolled drawers and sheets are where velocity, interruption and scroll locking quietly break.

- Library already installed in the project → keep it, unless the skill lists it as a common mismatch.
- No fit on the list → note it, and build it in step 2.

Adding a dependency is the user's call. Present the pick with its reason and wait for a yes before installing.

## Step 2 — gestures

For every drag, swipe, fling, hold or dismiss in scope:

- Movement follows the finger 1:1 while dragging.
- Release takes the gesture's velocity into account.
- The animation can be grabbed again mid-flight.

`gestures` opens with the same build-or-use-existing question, so step 1's answer feeds straight into it.

## Step 3 — mobile-native

Work through the skill's symptom table across the scope. Most of these fixes are a line of CSS or a meta tag. The skill's rule is that you test on real hardware: emulation shows layout, not feel. Put every fix that needs a real phone to confirm (tap feel, the keyboard, the status bar colour) on the "needs a device" list.

## Step 4 — animation-performance

Find what animates in scope, diagnose against the frame budget, and fix non-composite properties, motion that runs through React state, and misused `will-change`. When a browser tool is available, profile with **4× CPU throttling**, because a laptop at full speed hides what a mid-range phone drops.

Then follow the verification section of `running-loops.md`, with touch emulation on for every width under 1024px. Finish with the report.

## When a skill isn't installed

| Missing | Do this |
| --- | --- |
| `pick-ui-library` | Skip it. Tell the user the build-or-use-existing choice was made without the curated list. |
| `gestures` | Stop at step 2 for any hand-built gesture. Nothing else covers the track and release rules. Steps 3 and 4 can still run. |
| `mobile-native` | `emil-mobile-native` (course). If neither is installed, skip and say so. |
| `animation-performance` | `emil-performance` (course), labelled as a stand-in |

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
