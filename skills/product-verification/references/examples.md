# Worked examples

Synthetic cases showing the step 1 and step 5 trees. Not reports of real reviews. They deliberately differ from the cases in `evals/`, so the evaluation measures the process, not memorised answers.

## Saved search loses a filter

**Request:** "Saved searches are done." Ticket criterion: reopening a saved search restores every filter. Build: preview URL for commit a1b2c3. Lint and unit tests are green in CI, with logs.

- Depth: one criterion, one screen, no money or personal data → QUICK.
- Unit tests assert the save payload, not the reopened screen → they verify nothing about this journey criterion.
- Ran it in the preview: saved a search with three filters, reopened it, the date filter was empty. Re-ran: same result. Observed.
- Step 5: Agreed, Observed, result doesn't match → FAILED → **Fail**. Severity Major. Retest: same three-filter steps on the fixed build.

## Refund webhook with no sandbox

**Request:** "Refunds are ready for release." Spec has four criteria, including "when the provider sends a refund webhook, the order shows Refunded". The provider sandbox is down.

- Depth: money → FULL.
- Three criteria verified in the rendered UI on the staging build. The webhook handler reads correctly in the diff: Inferred.
- Firing a real refund to test it is a real side effect → not allowed without the owner's say-so.
- Step 5: webhook criterion Not verified (blocked: sandbox down) → **Not verified**. Never Fail: nothing was observed failing.

## Self-verified fix

**Request:** You fixed a date-format bug earlier in this session; the user asks you to confirm it works.

- Label: self-verified, on the first line.
- Reproduced the bug on the commit before the fix, then ran the same steps on the fix: correct format. Observed.
- Step 5 → **Pass (self-verified)**, for that criterion on that commit only.

## AI summary quality

**Request:** "The new meeting summaries are accurate now." No rubric, one example output shown.

- One good response is not verification; no written rubric means no agreed criterion for accuracy.
- Step 5 → **Not verified**. Propose a rubric (to confirm) and a labelled case set; count to establish.

## Not this skill

**Request:** "Did the new onboarding increase week-one retention?"

About customer outcome, not built behaviour against criteria → outcome-evaluation.
