---
name: product-verification
description: "Independently verify implemented product behaviour against agreed acceptance criteria using reproducible evidence. Use when reviewing a completed feature, testing a user journey, checking a claimed fix or assessing release readiness. Not for inventing product requirements, implementation itself or measuring post-launch value."
---

# Product verification

**Does it do what we intended?**

A completion claim is not evidence. The implementation may be correct, incomplete or correct in a way nobody intended. Verify the product against its contract, not the author's confidence.

## 1. Pick the depth

```
Is there a behaviour or implementation claim to verify?
├── No → Skip.
└── Yes
    ├── Local, reversible change with a bounded criterion → QUICK.
    └── Critical journey, cross-system change, permission or data risk → FULL.
```

Separate reviewer from implementer where practical. If you implemented it, disclose self-verification and do not call it independent. Use read-only or isolated authorised environments; do not mutate production data or trigger real side effects without explicit permission. Ask at most one question if it changes the verification scope; otherwise report the blocker.

## 2. Establish the contract

Locate the agreed spec, acceptance criteria, relevant branch/commit, environment, feature flags and dependencies. Write each material criterion as an observable Given / When / Then. Separate explicit requirements from reviewer assumptions. If criteria are missing or contradictory, label them to confirm, and verify only clearly agreed behaviour. Do not silently rewrite requirements to match the implementation.

Inspect the actual diff when available; map changes to criteria and identify unexpected scope. A screenshot or author summary is not a substitute for the diff or executable behaviour.

## 3. Select the evidence

Use the cheapest reliable method for each criterion:
- Static inspection for scope, wiring and declared requirements.
- Compiler, type checker, linter, unit and integration tests for deterministic properties.
- Actual rendered interaction or end-to-end tests for user journeys.
- Realistic, authorised fixtures for failure, permissions, cancellation, retry and recovery.
- Labelled semantic cases for probabilistic AI output; use deterministic assertions for tool calls, permissions and structured fields.

Run applicable existing commands when available. Record exact command or procedure, environment, result and relevant output or trace reference. Do not fabricate screenshots, logs, test counts or execution. A passing suite proves only its coverage, not the whole product.

## 4. Walk the journey

Verify the normal path and relevant boundaries: empty or loading state, invalid input, permission denied, network failure, repeated action, stale state, accessibility, supported device/input, exit and recovery. Avoid unnecessary tests outside scope; record exclusions. For a reported bug reproduce before the fix if the baseline is accessible; otherwise state baseline not verified. Distinguish failure of the product from failure of the test environment.

## 5. Assign criterion status

```
Was the criterion agreed and observable?
├── No → BLOCKED (clarify contract).
└── Yes
    Is there relevant execution or inspection evidence?
    ├── No → NOT RUN (or BLOCKED if a dependency prevents it).
    └── Yes
        Does the evidence satisfy the criterion?
        ├── Yes → PASS.
        └── No → FAIL, with reproducible discrepancy.
```

Choose overall call in this order: FAIL if any in-scope criterion fails; otherwise BLOCKED if any required criterion is blocked or not run; otherwise PASS for verified scope only. Distinguish optional exclusions from required checks; no waiver by the verifier. A release decision belongs to the owner.

## 6. Report and hand off

For each failure state expected versus actual, reproduction, user consequence, evidence and severity. Name the smallest next corrective action and retest. Report unrelated findings separately. Do not repair during an independent review unless separately asked; if authorised to repair, distinguish original findings from the new verification. Do not infer customer value from acceptance passes: hand off to outcome-evaluation.

## Output

QUICK review: one paragraph, ≤150 words: call, reason, evidence gap and next step.

FULL review: [review record](references/review-record.md), ≤500 words including tables. Lead with the call (Pass / Fail / Blocked) and the decisive reason. For multiple states, lead with the most consequential decision. Count before sending; cut pleasantries, low-priority detail and redundant prose first. Never cut a material constraint, failed check or unresolved risk. If a large specification requires more detail, keep the review under the cap and place necessary scenario rows in a separate clearly labelled appendix only when requested.

Never invent evidence or treat a recommendation as authorisation. Do not implement changes as part of this review skill unless separately requested.

See [worked examples](references/examples.md) for the rules applied to synthetic cases.

## Before you send

- [ ] Every pass has specific evidence
- [ ] No required not-run check is reported as pass
- [ ] The actual diff is inspected or absence disclosed
- [ ] Independent versus self-verification is explicit
- [ ] No claim of product value follows from implementation alone
- [ ] Under the word limit
