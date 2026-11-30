# Worked examples

Synthetic cases showing the step 5 tree. Not reports of real experiments. They deliberately differ from the cases in `evals/`, so the evaluation measures the process, not memorised answers.

## Pop-up tips on every app open

**Request:** The head of growth wants a tips carousel to show each time the app opens. No research or usage data.

- Problem: users struggle to [unknown] → the problem is not Observed.
- Head of growth asking: Assumed demand.
- Options: do nothing · carousel on every open · tips shown once, beside the feature they explain.
- Tree: no hard constraint → no evidence of harm → problem not Observed → **Test** the problem. Confidence Low.
- Next step (rung 1–2): read support contacts and feature-usage data for what users fail to discover. Guardrail: time to first action after opening, and dismissals. Thresholds: to establish.

## Payouts without an ID check

**Request:** Skip identity checks on payouts to speed them up; regulation requires the check.

- Tree: hard constraint blocks the proposal → **Stop** skipping the check.
- Best option within the constraint: start the check earlier, at signup, so payout day has nothing left to verify. Measure time to payout and failed checks.

## Receipt download with real demand

**Request:** Support handled 60 requests last month for a PDF receipt; customers have no way to get one themselves; the billing data exists. Receipt download, or a full billing portal?

- Problem Observed (60 requests, no self-serve route). Riskiest assumption (a download is what solves it) Inferred: requests name a solution but don't prove it.
- Portal: solves problems nobody reported, at many times the cost.
- Tree: no constraint, no harm, problem Observed, riskiest assumption Inferred, and not cheap to undo because customers would come to rely on a download → **Test** the riskiest assumption. Confidence Low.
- Smallest test: support sends a generated receipt link in reply to each request for a few weeks. If customers use it and don't come back asking for something else, the download is Observed as the fix → Build. If they ask for other billing details, the problem is wider than receipts.

## Recommendations with mixed results

**Request:** A recommendations pilot raised product clicks, but returns went up. Cause unknown. The product lead wants it on for everyone this week.

- Clicks: Observed activity. Returns up: Observed. Recommendations caused the returns: Inferred at most.
- Tree: no hard constraint → harm not proven, because a pilot correlation is Inferred → problem not Observed (nobody has said what shoppers struggle with) → **Test**. Confidence Low.
- Riskiest assumption: recommendations help people buy things they keep. Test it alongside the problem.
- Safe "this week": keep the pilot at its size with a holdout, look at which recommended items get returned, stop if returns stay above the holdout.

## Not this skill

**Request:** Rename "Submit" to "Send" on an approved form, as the brief says.

Already decided, a copy change → skip the skill and do it.
