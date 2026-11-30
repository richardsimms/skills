# Worked examples

Synthetic cases showing the trees in SKILL.md. Not reports of real reviews. They deliberately differ from the cases in `evals/`, so the evaluation measures the process, not memorised answers.

## Delete dialog that leaves focus behind

**Request:** Review a delete-project dialog. In the running app, pressing Delete opens the dialog, but Tab keeps moving through the page behind it.

- Depth: destructive step → FULL. Source: Observed (desktop browser, keyboard).
- Triage: keyboard users can't reach Cancel or Confirm → BLOCKER, confidence High.
- Correction: move focus into the dialog on open, keep Tab inside, Escape closes, focus returns to the Delete button. Use the existing dialog component if it already does this. The project can be restored for a period, so propose undo in place of the dialog as a REFINE.
- Check: keyboard only, open the dialog, Tab repeatedly, expect focus to cycle between Cancel and Confirm; press Escape, expect focus on Delete. Screen reader: not run.
- Call: **Block**.

## Filter chips that jump

**Request:** Review a product list. Code and a screen recording show the result count loads after the chips render and pushes the chips down by one line.

- Depth: one component, two states, no blocker suspected → QUICK.
- Triage: people tap the wrong chip as it moves (repeat effort) → FIX, confidence High from the recording.
- Correction: reserve the count's line before it loads. The list reorders with a 400 ms slide; it shows what changed, but filters are toggled many times a session, so the motion tree says fade only, at the bottom of the token range. Reduced motion: instant.
- Call: **Fix**. Check: throttle the network, tap a chip during load, expect the chips not to move.

## Dialog code with no focus return

**Request:** Review this settings dialog component. Only the source is provided.

- Source: Code. No handler restores focus on close, but a parent wrapper you can't see might.
- Triage: if true, focus drops to the top of the page after every save, failing WCAG 2.4.3 on the essential path → BLOCKER, confidence Low (inferred).
- Call: **Unverified**, leading with the suspected blocker. Check: open and close the dialog by keyboard in a render, expect focus back on the trigger.

## Building to a spec

**Request:** Add the toast the design spec describes: slides up after deleting a file, holds an Undo button, auto-dismisses after 4 s.

- Depth: already specified, no open question → no review. Build it with step 5's defaults: ease-out entrance, shorter ease-in exit, fade instead of slide under reduced motion, announced through a live region.
- Exception: Undo is the only recovery and vanishes before many keyboard and screen reader users can reach it. That fails WCAG 2.2.1 (timing adjustable) on the essential path → BLOCKER. Name it in one line (keep the toast until dismissed, or pause the timer on hover and focus), then build.

## Not this skill

**Request:** Should the assistant draft replies automatically, or wait to be asked?

Whether to automate is human-agency, and what the assistant does is agent-behaviour. Skip; return to this skill only once the reply UI exists.
