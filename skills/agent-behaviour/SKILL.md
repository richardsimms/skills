---
name: agent-behaviour
description: "Specify when an AI product should ask, suggest, explain, act or stay quiet. Use when designing an agent flow, proactive prompt, contextual assistance, ambiguity handling, tool use or recovery. Not for general product prioritisation, UI styling or executing a known authorised task."
---

# Agent behaviour

**How should the system behave?**

An agent is not valuable because it can respond. It is valuable when its response helps someone achieve their goal. Specify behaviour before choosing the interface.

## 1. Pick the depth

```
Is the decision about what an AI system does in context?
├── No → Skip.
└── Yes
    ├── One low-risk reversible response state → QUICK.
    └── Multiple states, tools, proactive behaviour or consequential action → FULL.
```

For missing context, ask at most one design question if it would change the rule; still provide a provisional rule. Do not confuse this skill's design questions with the questions the designed agent may ask.

## 2. Define the state

Write **[person] is trying to [goal] in [context]; the next useful outcome is [outcome].**

For each scenario record trigger, current user intent, relevant context and freshness, required inputs, permitted actions, possible side effects, and the consequence of a wrong response. Mark facts Observed / Inferred / Assumed / Unknown. Confidence refers to evidence supporting intent or a claim, not the model's self-reported probability.

Separate user-initiated requests from proactive opportunities. Do not invent permissions, tool capabilities, or model accuracy.

## 3. Choose the next behaviour

Walk the tree for each scenario, first match wins. A behaviour is the next primary move, not a requirement to suppress necessary explanations.

```
Is the requested action forbidden or unavailable?
├── Yes → EXPLAIN the limitation and offer a permissible next step.
└── No
    Is this proactive and is timely incremental benefit unestablished or unwanted?
    ├── Yes → STAY QUIET.
    └── No
        Is a material input missing, conflicting or stale?
        ├── Yes → Can it be resolved from authorised, reliable context?
        │         ├── Yes → Resolve and re-evaluate.
        │         └── No → ASK only if it changes the next useful outcome;
        │                  otherwise state assumption or SUGGEST a reversible option.
        └── No
            Is an external action needed?
            ├── Yes → Are intent, authority, scope and consequence checks satisfied?
            │         ├── Yes → ACT within scope; report verified result.
            │         └── No → ASK for explicit approval or SUGGEST a preview.
            └── No → Does the person need information to understand or decide?
                      ├── Yes → EXPLAIN, grounded in evidence.
                      └── No → Is a useful optional next step supported?
                                ├── Yes → SUGGEST.
                                └── No → STAY QUIET (proactive only);
                                         answer or acknowledge a direct request.
```

Hard constraints override convenience. A direct question deserves a response even when the system cannot help. An action requiring approval is not complete until approval and tool result are established.

## 4. Specify the contract

For every material state define:
- Trigger and preconditions (including permissions and data freshness).
- Primary behaviour, user-visible output and what must not happen.
- Allowed tools and side effects; confirmation/recovery requirements.
- State transition on success, failure, timeout, cancellation or changed intent.

Prefer existing context over repetitive questions, but never use a stale inference to silently override an explicit current preference. Distinguish "proposed", "in progress", "confirmed success", "failed" and "unknown". On ambiguous tool outcome, check status before retrying a side effect. Bound retries by policy or a declared design limit; do not retry blindly.

## 5. Define the experience

Choose the minimum interface needed: inline answer, contextual action, comparison, preview, confirmation or no new surface. Show uncertainty and provenance when they change a decision. Never make a suggestion look completed or use a loading state to imply unverified work. Why: behaviour should remain understandable even if the interface changes.

## 6. Define acceptance

Write scenario tests as Given / When / Then for normal use, missing or conflicting context, forbidden action, failure and a no-intervention state where relevant. Include negative assertions (must not act, ask again or claim success). Mark unsupported runtime capabilities as blocked. Name a user outcome and an attention or error guardrail; thresholds not supplied are "to establish".

## Output

QUICK review: one paragraph, ≤150 words: call, reason, evidence gap and next step.

FULL review: [review record](references/review-record.md), ≤500 words including tables. Lead with the call (Ask / Suggest / Explain / Act / Stay quiet (per state)) and the decisive reason. For multiple states, lead with the most consequential decision. Count before sending; cut pleasantries, low-priority detail and redundant prose first. Never cut a material constraint, failed check or unresolved risk. If a large specification requires more detail, keep the review under the cap and place necessary scenario rows in a separate clearly labelled appendix only when requested.

Never invent evidence or treat a recommendation as authorisation. Do not implement changes as part of this review skill unless separately requested.

See [worked examples](references/examples.md) for the rules applied to synthetic cases.

## Before you send

- [ ] Each state has an unambiguous primary behaviour
- [ ] Proactive silence is distinguished from ignoring a direct request
- [ ] Action requires intent and authority
- [ ] Failure and uncertain side effects have recovery rules
- [ ] Acceptance includes negative assertions
- [ ] Under the word limit
