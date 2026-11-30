---
name: outcome-evaluation
description: Judge whether a shipped or piloted change helped customers and the business, and end with one call (scale, iterate, test, defer or stop) plus what would change it. Also plans how to measure a change already decided, including experiments and AI quality evals. Use when someone asks "did it work", "should we scale this", reads pilot or experiment results, or needs success metrics, a decision rule or an eval set. Not for deciding whether to build (product-judgement), checking the build matches its acceptance criteria (product-verification), or reporting activity with no decision attached.
---

# Outcome evaluation

**Did it make a meaningful difference?**

A correctly shipped feature can still make the product worse. Your job is to find out whether the change helped the person and the business, not to find a metric that makes delivery look good. You recommend; the decision owner decides. What you learn goes back into the next product-judgement decision.

## 1. Pick the mode and depth

Walk this every time before writing anything.

```
Is the question whether to build it at all?
├── Yes → Use product-judgement. Stop here.
└── No
    Is it whether the build does what its spec or acceptance criteria say?
    ├── Yes → Use product-verification. Stop here.
    └── No
        Is a decision or impact claim attached (scale, iterate, stop, "did it work",
        "X caused Y", or how to measure a decided change)?
        ├── No → Skip the skill. If activity is being presented as success, say so in one line.
        └── Yes
            Are there results to read (pilot, experiment, eval run, post-launch data)?
            ├── Yes → REVIEW mode.
            └── No  → PLAN mode.
            Then: one metric, exposure reversible in under a day, no customer data, money or AI output involved?
            ├── Yes → QUICK (≤150 words).
            └── No  → FULL: steps 2 to 6, output as the review record.
```

Why: an outcome review of a button label wastes the owner's time, and a one-line verdict on a launch is how harm scales. PLAN and REVIEW are separate so a planned measure is never reported as a result.

Ask the user a question only if the answer would flip the call AND it isn't in the context. Ask at most one, and still give a provisional call. Why: a reply that only asks a question stalls the decision.

## 2. Write the hypothesis and the metrics

Start from the product-judgement decision record if one exists: its riskiest assumption is the hypothesis, its proceed-if and stop-if are the decision rule, its guardrail is the guardrail. A threshold it left "to establish" is still to establish. Why: the evaluation tests the bet that was made, not a new one chosen after the fact.

Write one sentence: **For [segment], [change] should improve [customer outcome] because [mechanism], while protecting [guardrail].** Name the business outcome on its own line.

For the primary metric and every guardrail write: definition · unit and denominator · segment · exposure window · source, with "unknown" in any slot you can't fill.

- **Never invent a number**: no baselines, targets, effect sizes, sample sizes, durations, intervals or p-values the user didn't supply. Write "to establish". Why: an invented threshold gets copied into the plan and becomes the bar.
- **Label activity as activity.** Clicks, messages, opens and AI output volume are activity metrics. Never make one the primary outcome. Why: a feature can be busy and harmful at the same time.
- **For AI quality, fix the unit of judgement** (claim, turn, task or conversation) and list the critical failure classes (for example invented facts, unsafe advice, wrong person's data) separately from average quality. Why: an average hides the one error that is unacceptable.
- **REVIEW with no hypothesis or rule agreed before results:** reconstruct it and label it "reconstructed after results". Why: a threshold chosen after seeing the data always fits the data.

## 3. Choose the comparison (PLAN) or check it (REVIEW)

Take the highest rung the exposure allows. Drop a rung only when you can't assign exposure, and say why.

1. Randomised experiment or holdout group.
2. Staged rollout with a held-back group.
3. Matched or difference-in-differences comparison: Inferred at best, state what it can't rule out.
4. Before/after or self-selected cohort: directional only, never grounds for Scale.

Why the order: a Scale call spends the change on everyone, so the evidence for it must rule out "it would have happened anyway".

For an experiment, fix before any result is seen: assignment unit · eligibility · exposure event · primary metric · guardrails · decision rule · size or duration · analysis method. Add one line for each threat the design is exposed to: sample-ratio mismatch, contamination between groups, attrition, novelty, seasonality, many metrics tested at once.

For an AI quality eval, in this order: error analysis first (one domain expert reads a random sample of real traces, writes what went wrong and a pass or fail for each, then groups the failures into classes; the classes become the metrics) · deterministic checks for anything checkable (format, tool calls, permissions) · a held-out human-labelled set with representative, adversarial and critical-failure cases · a baseline (current system or no AI) · a model judge only after it matches human labels on the critical classes. Every check scores pass or fail for one failure class, never a 1 to 5 scale, and generic scores ("hallucination", "toxicity") are never the primary metric. Why: failure classes taken from your own traces point at a fix, while a generic score or a scale average points at nothing. Use authorised or synthetic cases only. Why: a judge that agrees on easy cases and misses critical ones looks accurate and is useless. A passing quality eval shows the output is good, not that customers are better off; keep it separate from live impact.

## 4. Sort the evidence into four bins

| Bin | Means | Example |
| --- | --- | --- |
| **Observed** | Measured, with a source you can name | "completion 41% vs 38% in holdout" (as supplied) |
| **Inferred** | Reasoned from an observation | "so the new step is the cause" |
| **Assumed** | Believed with no source | "users prefer it" |
| **Unknown** | Matters, and nobody knows | "effect outside the pilot market" |

Before reading direction, check in this order. If check 1 or 2 fails, the call is TEST: fix and remeasure. A worse segment goes to the first node of step 5.

1. **The change shipped as specified.** Use product-verification's call, or write "implementation not verified". Why: a bug looks exactly like a failed hypothesis.
2. **The people counted were exposed** to the change, and the events fire in both groups.
3. **Segments.** Look for a segment that got worse while the average improved.

Then:
- **A correlation without a controlled comparison is Inferred, never causal.** Opt-in users differ from everyone else before they opt in.
- **Report counts, intervals or significance only if supplied, or computed from supplied data with the method stated.** Why: an unstated method makes the number unverifiable.
- **A surprisingly large win gets checked before it's believed.** Look for a sample-ratio mismatch, a logging change or a broken exposure before reading it as an effect. Why: most changes don't move the outcome, so a big jump is more often a broken measurement than a breakthrough.
- **No average cancels a failed guardrail or hard constraint.** Why: the customers harmed are not compensated by the customers helped.

## 5. Make the call

PLAN mode: the call is **TEST** with the measurement design, or **DEFER** if the measurement needs data, permission or an owner nobody can supply. REVIEW mode: walk this tree and stop at the first match.

```
Did a hard constraint or pre-agreed guardrail fail, in any segment?
├── Yes → STOP: recommend rolling back the exposure that breached it. Name recovery owner and retest.
└── No
    Is the primary outcome Observed (not activity, not reconstructed)?
    ├── No → TEST with a measurement design; DEFER if it can't be measured.
    └── Yes
        Was it a controlled comparison (rung 1 or 2) with exposure checked?
        ├── No → TEST with a controlled comparison. Report the result as directional.
        └── Yes
            Was the decision rule agreed before results, and the planned size or duration reached?
            ├── No → TEST: owner fixes the rule now, then rerun or run to plan.
            └── Yes
                Did the primary outcome meet the rule with every guardrail met?
                ├── Yes → SCALE within the tested population only. Name what is untested.
                └── No → Does Observed evidence point to one fixable cause (a segment, step or failure class)?
                          ├── Yes → ITERATE on that cause; retest against the same rule.
                          └── No  → STOP. Say what evidence would reopen it.
```

A guardrail nobody measured counts as No at the first node and goes in the record as a gap.

**Harm with no pre-agreed guardrail never triggers STOP by itself.** Walk the tree as normal, then put a **Flagged harm** line first in the record: what was seen, in which segment, whether it came from a controlled comparison or only before/after, and a proposal to add it as a guardrail for the next run. The owner decides what it means. Why: only a guardrail agreed before results is a rule; turning a harm noticed afterwards into an automatic Stop is a rule chosen after seeing the data. Hiding it would be worse, so it leads the record.

**Confidence** describes how sure the evidence makes us about the outcome, not about the call:
- **High**: the deciding branch rests on a controlled comparison with a pre-agreed rule, or on a confirmed constraint or guardrail breach.
- **Medium**: controlled comparison, but a step 4 check is Inferred, the rule was reconstructed, or the planned size wasn't reached.
- **Low**: anything else, including every PLAN call.

State the strongest alternative explanation in one sentence. Stakeholders wanting rollout move nothing up a bin; the safe version of "everywhere" is Scale within tested scope with a stop rule.

## 6. Hand back to the next decision

- **Owner** (or "owner to confirm"), **decision checkpoint**, **proceed / iterate / stop criteria** ("to establish" where not supplied), **guardrail to keep monitoring**.
- **What moved:** each assumption from the original decision and the bin it is in now (for example riskiest assumption Assumed → Observed false). Why: this is the input product-judgement needs for the next call.
- Keep "shipped as specified" and "helped customers" as two separate lines.

## Output

QUICK: one paragraph, ≤150 words: call, confidence, decisive evidence, gap, next step.

FULL: the [review record](references/review-record.md), ≤500 words including tables. Lead with the call and confidence in the first line. Count before sending. If over, cut in this order: pleasantries, Inferred or Assumed rows that don't touch the decision rule, then table cells down to three words. Never cut a failed guardrail, a failed check from step 4, or the stop rule.

Never roll back, flip a flag, open a ticket or announce a result as part of this skill. Why: the output is advice to an owner, not authorisation.

See [worked examples](references/examples.md) for the tree applied to synthetic cases.

## Before you send

- [ ] No number appears that the user didn't give or you didn't compute with a stated method
- [ ] No activity metric is the primary outcome
- [ ] No Scale rests on before/after, self-selected or reconstructed evidence
- [ ] No average offsets a failed guardrail or segment
- [ ] Harm with no pre-agreed guardrail is flagged first in the record, not turned into Stop
- [ ] AI quality is judged on critical failures, not average agreement
- [ ] The call is the one the tree in step 5 gives, and confidence matches
- [ ] "What moved" is filled in for product-judgement
- [ ] Under the word limit
