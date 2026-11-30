---
name: human-agency
description: "Decide what a product should automate, assist or leave to the person. Use when delegating decisions to AI, introducing proactive interventions, reviewing consent or control, or removing friction that may have human value. Not for routine UI polish or executing an already authorised action."
---

# Human agency

**Does this make the person more capable?**

Not all effort is waste. Some effort is how people learn, express preferences, exercise judgement or retain ownership. Remove the work that gets in their way, not the work that gives them agency.

## 1. Pick the depth

```
Is there a material decision about delegation, control or attention?
├── No → Skip; use interaction-craft for presentation alone.
└── Yes
    ├── Low consequence, reversible, no new data or permission → QUICK.
    └── Consequential, proactive, sensitive, or hard to undo → FULL.
```

Never classify a decision as low consequence merely because the code is easy to revert. Ask at most one question if it would change the call; otherwise state the missing fact and give a provisional recommendation.

## 2. Identify the human value

Write: **[person] wants to [goal]; the system proposes to take over [task or decision].**

Separate the outcome the person wants from the work the system removes. Identify whether the effort is:
- Mechanical: repetitive transfer, formatting, searching or coordination.
- Meaningful: deliberating, learning, remembering, choosing or expressing identity.
- Protective: reviewing consequences, granting consent or detecting an error.

Use Observed / Inferred / Assumed / Unknown for claims about what people value. Do not infer consent from engagement, a default setting or silence. Why: the same action can be mechanical for one person and meaningful for another.

## 3. Set the boundary

Walk the tree for each materially different task, first match wins.

```
Would delegation violate a hard constraint or required human decision?
├── Yes → KEEP HUMAN; assist only within the constraint.
└── No
    Is the effort itself meaningful, or is a personal value judgement central?
    ├── Yes → ASSIST; preserve the choice and the ability to decline.
    └── No
        Is intent specific, permission established, and the effect proportionate and recoverable?
        ├── Yes → AUTOMATE within that scope.
        └── No
            Can a preview or suggestion help without committing the person?
            ├── Yes → ASSIST.
            └── No → KEEP HUMAN until the missing condition is established.
```

For a new product, AUTOMATE is a design recommendation conditional on actual authorisation, never authorisation to execute. Where legally or operationally required, human approval is a hard gate even if the action is reversible.

## 4. Price the intervention

Compare doing nothing, assistance and automation (strike forbidden options). For each: expected user benefit, attention cost, loss of agency, error consequence, recovery. Use short qualitative phrases; never invent a metric or permission.

A proactive prompt must have a specific timely benefit that exceeds its interruption cost. If benefit is unknown, default to user-initiated assistance or test a bounded intervention. Preserve meaningful friction; remove redundant confirmations, not protective ones.

## 5. Design the controls

For each chosen boundary state:
- What the person can see, change, decline, stop or undo.
- Which consent is needed, when, for what scope, and how it can be withdrawn.
- Whether the action has already happened or is only proposed.
- What happens when intent changes, permissions expire, or the system fails.

Do not promise undo if it cannot be implemented; use a preview or explicit confirmation instead. Why: control must be real, not reassuring copy.

## 6. Define proof

Name one observable signal of improved human capability or control, one guardrail (unwanted action, regret, interruptions, loss of learning or trust), and the smallest test that could change the boundary. Unknown thresholds are "to establish". Name an owner and review trigger.

## Output

QUICK review: one paragraph, ≤150 words: call, reason, evidence gap and next step.

FULL review: [review record](references/review-record.md), ≤500 words including tables. Lead with the call (Automate / Assist / Keep human) and the decisive reason. For multiple states, lead with the most consequential decision. Count before sending; cut pleasantries, low-priority detail and redundant prose first. Never cut a material constraint, failed check or unresolved risk. If a large specification requires more detail, keep the review under the cap and place necessary scenario rows in a separate clearly labelled appendix only when requested.

Never invent evidence or treat a recommendation as authorisation. Do not implement changes as part of this review skill unless separately requested.

See [worked examples](references/examples.md) for the rules applied to synthetic cases.

## Before you send

- [ ] The value of effort is considered, not assumed away
- [ ] Permission is distinct from intent and engagement
- [ ] The decision follows the first matching branch
- [ ] Controls are feasible, including recovery
- [ ] A capability signal and guardrail are named
- [ ] Under the word limit
