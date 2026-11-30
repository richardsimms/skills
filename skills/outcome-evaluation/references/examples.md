# Worked examples

Synthetic cases showing the step 1 and step 5 trees. Not reports of real experiments. They deliberately differ from the cases in `evals/`, so the evaluation measures the process, not memorised answers.

## Faster account recovery

**Request:** A randomised test of a shorter recovery flow ran to its planned duration in one market. It met the recovery-completion threshold agreed before launch. Support contacts, the guardrail, were flat. Roll out everywhere?

- Mode: REVIEW, FULL (customer accounts).
- Tree: no guardrail failed → primary outcome Observed → controlled, exposure checked → rule agreed before results and duration reached → rule met → **Scale** within the tested market. Confidence High.
- Untested: other markets and assisted-recovery users. Each new market is a staged rollout with a held-back group; stop if support contacts rise above the held-back group.
- What moved: "a shorter flow gets more people back in" Assumed → Observed (one market).

## Support replies with a model judge

**Request:** A model judge agrees with human reviewers on most AI-drafted support replies, but passes every reply that promises a refund the policy doesn't allow. The team agreed off-policy promises are a critical failure.

- Mode: REVIEW, FULL (AI output, money).
- Tree: a pre-agreed critical failure class fails → **Stop** the affected release. Confidence High. Average agreement offsets nothing.
- Next: add off-policy promise cases to the held-out human-labelled set, add a deterministic check against the refund policy, recalibrate the judge on that class before trusting it, retest.

## Onboarding checklist, no rule agreed

**Request:** A holdout test of a new onboarding checklist shows more week-one activation than the holdout. Nobody set a threshold beforehand. The product lead calls it a win.

- Tree: no guardrail failed → outcome Observed → controlled → rule not agreed before results → **Test**: the owner fixes the threshold and duration now, then reruns. Report the current result as directional. Confidence Medium.
- Why not Scale: a threshold chosen after seeing this result will fit this result.

## Planning a measure for a decided build

**Request:** product-judgement called Build on in-app receipt download, with "check it helped: receipt requests to support fall". How do we measure it?

- Mode: PLAN. Call **Test**, confidence Low.
- Primary: receipt-related support contacts per active paying account per month (source: support tagging). Guardrail: billing-page errors. Thresholds: to establish.
- Comparison: rung 2, staged rollout with a held-back group, because exposure can be assigned per account.

## Not this skill

**Request:** Check that the new export button downloads the file named in the spec.

Acceptance against a spec → product-verification.
