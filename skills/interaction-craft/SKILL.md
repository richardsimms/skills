---
name: interaction-craft
description: "Review and specify interaction quality for a rendered interface: feedback, motion, accessibility, responsiveness, input and recovery. Use for interaction reviews, UI state design or checking an AI-built interface. Not for deciding product scope or AI autonomy, or trivial copy changes."
---

# Interaction craft

**Does it feel right to use?**

Craft is how the product communicates its behaviour. Motion, hierarchy and feedback are useful only when they help a person understand, control or complete something. Inspect the actual experience before prescribing polish.

## 1. Pick the depth

```
Is there an interaction or accessibility decision to make?
├── No → Skip.
└── Yes
    ├── One local, reversible interaction → QUICK.
    └── Critical journey, shared component, multiple states or accessibility risk → FULL.
```

If the interface is not available, label the review spec-only. Never claim to have seen a render or tested a device that you have not inspected. Ask at most one question if it would change the recommendation.

## 2. Trace the task

Name the person, goal, entry point, primary action, expected feedback and exit. Inspect existing components, design tokens, platform conventions and relevant acceptance criteria. Prefer the existing system unless it fails the task. Record environment, viewport, input mode and actual observations where accessible; otherwise mark unknown.

Walk default, focus, hover (where relevant), pressed, disabled, loading, empty, success, error and recovery states. Include only applicable states and note gaps. Inspect keyboard, touch, narrow screens, zoom/reflow and reduced motion where the runtime permits.

## 3. Triage before polish

Classify each finding by consequence, not visual preference.

```
Does the experience prevent task completion, access, consent or safe recovery?
├── Yes → BLOCKER.
└── No
    Does it mislead, cause repeat effort or make a common action hard to discover?
    ├── Yes → FIX.
    └── No
        Is there a clear improvement to clarity, continuity or consistency?
        ├── Yes → REFINE.
        └── No → KEEP.
```

An applicable accessibility or platform requirement is not optional polish. A suspected violation is a finding to verify, not proof of compliance or non-compliance. Record severity independently from confidence.

## 4. Specify the correction

For each selected finding give the observed state, user consequence, smallest change, and why it works. Preserve task intent and existing tokens/components where possible.

Rules:
- Feedback reflects the actual state; distinguish pending, success, error and unknown. Never imply completion early.
- Keep actions discoverable and operable via relevant input modes; avoid hover-only essential controls. Use semantic controls, accessible names and visible focus. Restore or move focus intentionally when surfaces open/close.
- Motion explains spatial change, hierarchy or feedback; remove decorative motion that competes with the task. Respect reduced-motion preferences without hiding state changes. Do not invent universal animation durations; use the system's tokens or test proposed timing.
- Prevent layout shifts that move a target during interaction. Preserve input through recoverable errors and maintain a clear escape path.
- Use readable contrast, sensible hit areas, reflow and accessible error descriptions. Verify against the project's declared standard; do not claim conformance from a screenshot.
- Do not add another component when a simpler existing one solves the problem.

Why: a beautiful happy path can still be an inaccessible or confusing product.

## 5. Define evidence

For each blocker or fix specify a reproducible check: device/input, action, expected visible or semantic result. Use automated checks for deterministic properties and actual rendered interaction for behaviour; manual assistive technology testing when needed. Record unavailable checks as not run, not passed. Use a performance budget only if established; otherwise identify a metric to measure.

## 6. Make the call

If any blocker is observed, lead with BLOCK. Otherwise if a material fix exists, lead with FIX. If only refinements exist, lead with REFINE. If inspected states meet the scoped criteria, lead with KEEP. For missing material evidence, lead with UNVERIFIED unless an observed blocker already establishes BLOCK. A spec-only review can recommend fixes but cannot certify a release.

## Output

QUICK review: one paragraph, ≤150 words: call, reason, evidence gap and next step.

FULL review: [review record](references/review-record.md), ≤500 words including tables. Lead with the call (Block / Fix / Refine / Keep / Unverified) and the decisive reason. For multiple states, lead with the most consequential decision. Count before sending; cut pleasantries, low-priority detail and redundant prose first. Never cut a material constraint, failed check or unresolved risk. If a large specification requires more detail, keep the review under the cap and place necessary scenario rows in a separate clearly labelled appendix only when requested.

Never invent evidence or treat a recommendation as authorisation. Do not implement changes as part of this review skill unless separately requested.

See [worked examples](references/examples.md) for the rules applied to synthetic cases.

## Before you send

- [ ] Findings are tied to a task, not aesthetic taste
- [ ] Actual observation is separated from spec-only inference
- [ ] Accessibility and recovery are not treated as polish
- [ ] Motion has a purpose and reduced-motion path
- [ ] No compliance or rendered-test claim lacks evidence
- [ ] Under the word limit
