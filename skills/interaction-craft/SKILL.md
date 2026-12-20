---
name: interaction-craft
description: Prototype and compare multiple working UI variants for open design questions and playground experiments. Review or specify how an interface responds to a person (states, feedback, motion, keyboard, touch, focus, accessibility and error recovery) and end with one call (Block, Fix, Refine, Keep or Unverified), the smallest corrections and the checks that would prove them. Use when reviewing a built or proposed UI, designing component states, deciding whether and how something should animate, or checking an AI-built interface. Not for whether to build it, what an AI should say or do, whether to automate a decision or ask consent, pass/fail release testing, or brand and copy choices.
---

# Interaction craft

**Does it feel right to use?**

## Choose the mode first

For a UI prototype, playground experiment or open-ended interaction design build, run the variant workflow below. For critique alone, a specified implementation or a targeted fix, go straight to the review rules below. Respect explicit limits on scope, variant count and editing. Review-only restrictions apply to review mode.

## Prototype variants

1. Write one question about a moment in the task. Preserve the first working version as a baseline. Choose observable criteria before building, including one cost the design must avoid.
2. Sketch five approaches in a sentence each. Build three working variants by default. Give each a different interaction model, prediction and downside. If changing colours, spacing or easing would turn one into another, replace it. For a narrow motion study vary the behaviour under interruption or reversal.
3. Make comparison immediate. Use the same realistic fixture, viewport and starting state. Provide a labelled, keyboard-accessible switcher and reset in the existing playground or an isolated preview. Keep comparison controls out of production. Give each option equal care with typography, alignment, focus and feedback.
4. Perform the same task in each version at normal speed. Try rapid reversal, keyboard, touch, reduced motion and a relevant failure case. Record observations against the criteria. Label anything untested. If execution is unavailable, provide runnable steps and leave the choice provisional.
5. Recommend a direction and explain what it sacrifices. Keep all variants available for the designer to try. If the choice is delegated, proceed. Otherwise keep refinement reversible and leave production unchanged until selection.
6. Refine the leading version. Inspect the awkward intermediate frame in slow motion. Expose a temporary control for the uncertain property, vary one thing at a time, then remove one detail and compare. Repeat the task against the baseline at full speed. Keep changes with a visible or behavioural benefit.
7. Return the preview location, how to switch and reset, a short comparison, the recommendation, what changed during refinement and what remains unverified. End here. Run the review below separately when requested.

### Example

Can someone inspect a job and return to the same place in the feed? Compare inline expansion, a draggable sheet and a persistent split view. Open the same long advert, scroll, then dismiss halfway through a transition. Check whether the original row stays visible, focus returns and the next job is reachable. A smoother entrance cannot compensate for losing the reader's place.

## Review mode

People judge a product by how it responds: did my action register, what state am I in, can I get out. Your job is to find where the interface misleads, excludes or strands someone, name the smallest correction and say how to prove it. You recommend; the owner decides.

## 1. Pick the depth

Walk this every time before writing anything.

```
Is the question how an interface responds to a person (states, feedback, motion, input, focus, accessibility, recovery)?
├── No → Skip. Hand off: whether to build it → product-judgement · what an AI says or does → agent-behaviour
│        automate, assist or ask consent → human-agency · pass/fail against acceptance criteria → product-verification
└── Yes
    ├── Implementing an interaction that is already specified, with no open question?
    │   └── Yes → No review. Build it with step 5's defaults as constraints.
    │             Exception: you spot a step 4 BLOCKER → name it in one line, then build.
    ├── One component, at most two states, no BLOCKER suspected?
    │   └── Yes → QUICK review (≤150 words).
    └── No (payment, sign-in, destructive or consent step, shared component or navigation,
            three or more states, or a suspected BLOCKER) → FULL review: steps 2 to 7.
```

Why: a tooltip tweak doesn't need a record; a checkout that traps focus does. Ask a question only if the answer would change the call and isn't in the material. Ask at most one, and still give a provisional call.

## 2. Say what you inspected

| Source | Can establish | Cannot establish |
| --- | --- | --- |
| Render you operated (name device, browser, input) | behaviour, focus order, timing, layout shift | devices and assistive tech you didn't use |
| Code or markup | semantics, names, roles, handlers, reduced-motion handling | timing feel, themed contrast, real behaviour |
| Screenshot or video | layout, visible text, approximate contrast | focus, semantics, keyboard, screen reader |
| Text description or proposal | what the design intends | anything about the built thing |

- Label the review by its strongest source: **Observed**, **Code** or **Spec-only**. Never write "tested", "passes" or "conforms" for a check you didn't run. Why: an unrun check reported as passed is the finding that ships.
- A defect stated in the material itself ("opens only on hover") is established by that source. You don't need a render to call it.
- Standard: the project's declared one. If none, WCAG 2.2 AA is the default; say so in the record. Why: a review without a stated bar can't be checked.

## 3. Trace the task and walk the states

Write one line: **[person] wants to [goal]; starts at [entry], acts on [primary action], should see [feedback], leaves by [exit].**

Walk only the states that apply: default, hover, focus, pressed, disabled, loading, empty, success, error, recovery. Then the conditions: keyboard only, touch, screen reader, reduced motion, 320 CSS px width, 200% zoom. Mark each inspected, not run or not applicable. Why: reviews dwell on the happy path, and the defects live in the other states.

## 4. Triage each finding

Classify by consequence to the person, never by preference: "I'd use another shade" is not a finding, and taste findings bury the ones that stop people. Stop at the first match.

```
Does it stop someone completing the task, reaching an essential action by keyboard, touch or screen reader,
or recovering from an error? Does it show a false state about money, data, consent or completion?
Does it fail a criterion of the standard on the essential path?
├── Yes → BLOCKER
└── No
    Does it mislead in a recoverable way, cause repeat effort, delay a frequent action, hide a common
    action, fail the standard off the essential path, or animate with no reduced-motion path?
    ├── Yes → FIX
    └── No
        Does a concrete change improve clarity, continuity or consistency with the existing system?
        ├── Yes → REFINE
        └── No → KEEP. Don't list it.
```

- Write severity and confidence separately. Confidence: **High** if observed in a render, **Medium** if read in code or stated in the material, **Low** if inferred. A suspected BLOCKER at Low confidence stays a BLOCKER, with the check that settles it. Why: downgrading a severe finding because it's unproven is how it gets skipped.

## 5. Specify the smallest correction

For each BLOCKER and FIX: observed → consequence → smallest change → why it works. Reuse the existing component and tokens; add a new one only when none solves it. Where the project's design system sets a value, it wins over these defaults.

**Feedback and state**
- Acknowledge input within 0.1 s (pressed state, toggle flip). Over 1 s, show progress. Over 10 s, show progress with steps or an estimate, plus cancel. Why: these are the long-standing response-time limits at which people stop feeling in control.
- Show success only after the system confirms it. Pending, success, failure and unknown are four different states; a timeout is unknown ("still checking"), never success. Optimistic updates only for cheap, reversible actions with a visible rollback; never for payment, deletion or sending to other people. Why: a false "done" makes people act on something that didn't happen.
- While pending, a second press must not submit again. Announce async results through a live region without moving focus. On error, keep what was entered and name the field and the fix in text, never colour alone.

**Input, focus and visual access**
- Every essential action works by keyboard, touch and pointer. Hover may reveal; it is never the only way. Content shown on hover or focus dismisses with Escape and stays while the pointer is over it.
- Native elements (button, a, input) before ARIA; every control has an accessible name. Focus is always visible, at least 3:1 against its surroundings, never hidden under sticky bars.
- Opening a menu or dialog moves focus into it; Escape closes it; focus returns to the trigger. A modal dialog keeps Tab inside until closed.
- Destructive actions fire on release, not press. Prefer undo over confirmation for anything reversible. Why: people click through confirmations by habit; undo catches the mistake after it happens.
- Targets at least 24×24 CSS px (WCAG 2.2 AA); 44×44 for primary touch targets (Apple 44 pt, Material 48 dp).
- Nothing moves under a pointer or finger: reserve space for late content. Public reference if no budget exists: CLS ≤ 0.1, INP ≤ 200 ms, labelled as reference, not target.
- Contrast in every theme the product ships: text 4.5:1; large text (24 px, or 18.66 px bold) 3:1; control boundaries and meaningful icons 3:1.
- Nothing flashes more than three times a second. Anything moving by itself for over 5 s has a pause control.

**Motion**

```
Does it show where something came from or went, what changed, or that input registered?
├── No → Remove it. Decorative motion competes with the task.
└── Yes
    Is it triggered many times a session (tab switch, keyboard list navigation, command palette)?
    ├── Yes → No animation, or an opacity change at the bottom of the duration range.
    │         Why: charming once, a delay the hundredth time.
    └── No
        Is it driven by a gesture (drag, swipe, pinch)?
        ├── Yes → Track the finger 1:1; on release continue with its velocity (spring), no fixed duration.
        └── No → Easing by what the element does: entering → ease-out · leaving → ease-in, shorter than its
                  entrance · moving or resizing on screen → ease-in-out · hover colour or opacity → ease
                  · progress or continuous loop → linear
```

- Duration: the system's motion tokens. With none, propose a value labelled "proposed, tune on device": 100 to 300 ms for component changes, up to 500 ms for full-screen transitions. Why: established guidance puts UI motion in this range, but the right value depends on distance and size, so it's a starting point, never a universal rule.
- Animate transform and opacity only, and let the next input interrupt any animation. Why: layout properties drop frames; uninterruptible motion makes people wait.
- Reduced motion: swap movement (slide, scale, parallax, zoom) for an opacity fade or an instant change. The state change must stay visible. Why: deleting the animation often deletes the only feedback.

## 6. Define the evidence

For each BLOCKER and FIX, write a check someone else can repeat: input mode and device, steps, expected visible or announced result. Contrast, names, roles and target sizes → automated checker. Focus, timing and recovery → operate the render. Screen reader output → a manual run with a named screen reader. Anything not run is "not run". Running the checks as release pass/fail belongs to product-verification; hand them over.

## 7. Make the call

```
Any BLOCKER at High or Medium confidence?
├── Yes → BLOCK
└── No → Any BLOCKER at Low confidence?
    ├── Yes → UNVERIFIED. Lead with the suspected BLOCKER and the check that settles it.
    └── No → Any FIX?
        ├── Yes → FIX
        └── No → Were step 3's essential-path conditions inspected in a render or code?
            ├── No → UNVERIFIED. Name the checks that would settle it.
            └── Yes → REFINE if any REFINE finding remains, otherwise KEEP.
```

Why the last branch: a Spec-only review is never KEEP, because you can't certify what you haven't seen run.

## Output

QUICK: one paragraph, ≤150 words: call, source label, decisive finding, smallest change, check.

FULL: the [review record](references/review-record.md), ≤500 words including tables. First line: the call, source label and decisive reason. Count before sending. If over, cut REFINE findings first, then table cells down to three words. Never cut a BLOCKER, a not-run essential check or the call.

Never write code, edit files or claim conformance as part of a review. Why: the output is advice to an owner, not a change or a certificate. See [worked examples](references/examples.md) for the trees applied.

## Before you send

- [ ] Source label matches what you actually inspected
- [ ] Every finding names a consequence to a person; every BLOCKER and FIX has a correction and a repeatable check
- [ ] Motion went through the tree; durations are tokens or labelled "proposed"
- [ ] No number appears that isn't a cited standard or from the material
- [ ] The call is the one step 7 gives, and it's under the word limit
