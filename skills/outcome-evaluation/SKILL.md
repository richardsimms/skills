---
name: outcome-evaluation
description: "Define or evaluate customer and business outcomes, experiments and AI quality against hypotheses, baselines and guardrails. Use before building to define success, when designing an experiment or AI eval, or when deciding whether evidence supports scaling, iterating or stopping. Not for implementation acceptance testing or reporting activity alone."
---

# Outcome evaluation

**Did it make a meaningful difference?**

A correctly shipped feature can make a product worse. The purpose of evaluation is to learn whether the change helped the person and the business, not to find a metric that makes delivery look successful.

## 1. Pick the depth

```
Is the question about value, impact or evaluation quality?
├── No → Skip; use product-verification for acceptance.
└── Yes
    ├── One bounded metric or low-risk hypothesis → QUICK.
    └── Launch decision, experiment, AI quality or conflicting outcomes → FULL.
```

Choose mode: PLAN (before evidence) or REVIEW (after evidence). Never treat planned measures as measured results. Ask at most one question if the missing answer flips the call; otherwise give a provisional call with unknowns.

## 2. Define the outcome

Write: **For [segment], changing [behaviour] should improve [customer outcome] because [mechanism], while protecting [guardrail].**

Name the business outcome separately. For every primary metric and guardrail state definition, numerator/denominator or unit, segment, exposure window and source. Identify activity/proxy metrics as such; clicks or AI output volume do not establish value. Mark unknown baselines, targets, sample sizes, durations and effect sizes as "to establish"; never invent them.

For AI quality, define the unit of judgement (claim, turn, task or conversation), failure classes and unacceptable errors separately from average quality.

## 3. Choose credible evidence

Use the least costly design that answers the hypothesis, not the one easiest to run. Prefer existing evidence and qualitative discovery for understanding the problem, controlled comparison for incremental impact where feasible, and explicit limitations for observational comparisons.

For an experiment: specify assignment unit, comparison, exposure, instrumentation, eligibility, primary outcome, guardrails and decision rule before examining results. Flag contamination, selection, attrition, sample-ratio mismatch, seasonality, novelty and multiple comparisons where relevant. Do not infer causal effects from a before/after change or a self-selected cohort. Do not claim statistical significance without a valid analysis and inputs.

For AI evaluations: use authorised or synthetic cases, representative and adversarial segments, a held-out labelled set and a baseline. Use deterministic checks where possible; calibrate a model judge against human labels before trusting it. Track critical error rates and false negatives, not just average agreement. Keep quality evaluation separate from live customer/business impact.

## 4. Read the evidence

Sort claims as Observed / Inferred / Assumed / Unknown. Report actual counts, denominators, uncertainty or intervals only when supplied or validly computed from supplied data with method stated. Check instrumentation and exposure before interpreting direction. Look for harmed segments, conflicting signals, and alternative explanations. No average metric can cancel a violated hard constraint or pre-agreed critical guardrail.

## 5. Make the call

Use PLAN to return TEST with a measurement design, or DEFER when a required measurement or permission is unavailable. For REVIEW, walk the first matching branch.

```
Did an established critical guardrail or hard constraint fail?
├── Yes → STOP or roll back the offending exposure; name recovery owner.
└── No
    Is the evidence adequate for the pre-agreed decision rule?
    ├── No → TEST if a bounded study can resolve it; otherwise DEFER.
    └── Yes
        Is the primary outcome meaningfully better and are guardrails met?
        ├── Yes → SCALE within evaluated scope; monitor remaining risk.
        └── No
            Is there credible evidence for a specific correctable mechanism?
            ├── Yes → ITERATE and retest that mechanism.
            └── No → STOP if evidence rules out meaningful value;
                     otherwise TEST or DEFER, not a success claim.
```

Confidence: High when the decisive criterion is established with adequate evidence (including confirmed critical harm); Medium for directional but limited evidence; Low for major unresolved uncertainty. Never upgrade confidence because stakeholders want rollout.

## 6. Define the next decision

State owner, decision checkpoint, proceed/iterate/stop criteria, and the guardrail to monitor. If no thresholds were pre-agreed, propose establishing them before a new test; do not retroactively choose a favourable threshold. State the strongest alternative explanation and what would change the call. Keep implementation acceptance and outcome evidence as separate claims.

## Output

QUICK review: one paragraph, ≤150 words: call, reason, evidence gap and next step.

FULL review: [review record](references/review-record.md), ≤500 words including tables. Lead with the call (Scale / Iterate / Test / Defer / Stop) and the decisive reason. For multiple states, lead with the most consequential decision. Count before sending; cut pleasantries, low-priority detail and redundant prose first. Never cut a material constraint, failed check or unresolved risk. If a large specification requires more detail, keep the review under the cap and place necessary scenario rows in a separate clearly labelled appendix only when requested.

Never invent evidence or treat a recommendation as authorisation. Do not implement changes as part of this review skill unless separately requested.

See [worked examples](references/examples.md) for the rules applied to synthetic cases.

## Before you send

- [ ] Customer outcome is distinct from activity and delivery
- [ ] No invented numbers or unsupported causal claims
- [ ] Guardrails override averages
- [ ] AI evaluation includes critical failures and calibrated judgement
- [ ] The call follows evidence and pre-agreed criteria
- [ ] Under the word limit
