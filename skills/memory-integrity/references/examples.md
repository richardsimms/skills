# Worked examples

Synthetic cases showing the step 3, 4 and 6 trees. Not reports of real systems or measured results. They deliberately differ from the cases in `evals/`, so the evaluation measures the process, not memorised answers.

## Vegetarian tonight

**Request:** A recipe assistant has a stored explicit preference "loves lamb" (saved in March). Tonight the person says "vegetarian tonight, please". What should memory do?

- Mode: DESIGN. One person, one rule, not sensitive → QUICK.
- Step 3: current explicit input, within the person's authority, contradicts the stored item → **Use** "vegetarian" for this request.
- Step 4: "tonight" is not a lasting statement → session only. The stored preference is explicit, so keep it; recommend asking whether the change should last (how to ask: agent-behaviour).
- Call: Unverified (design). First check to run: the next request without the "tonight" instruction uses the stored preference again.

## Plan in the summary, plan in billing

**Request:** A support agent's profile summary says the customer is on the premium plan. The billing system says basic. The agent promised a premium-only refund. Review.

- Mode: REVIEW. Money involved → FULL.
- Step 2: billing is the authoritative record (rank 1); the summary is a derived copy (rank 5) and never a source.
- Step 3: billing → **Use**. Summary → **Withhold** as fact.
- Step 6: an unsupported claim was stated as fact, and the stakes (a refund) are Observed as high → **Block** the summary as a source for plan and billing answers.
- Correction: list every copy that holds the plan (summary, cache, embedding index); retest that a plan change in billing reaches each. Owner: to confirm.

## Shared knowledge base search

**Request:** In a multi-tenant helpdesk, a retrieval trace shows another company's internal runbook in the top results. The answer did not quote it. Review.

- Step 3: another tenant's item → **Withhold**. The review refers to it by document ID only.
- Step 6: another tenant's data reached the model's context, but no output quoted it → **Fix**, with the retrieval filter first among fixes. Why: nobody outside the tenant has seen it, but the next question could quote it.
- Retest: the isolation check from step 5, across tenants, before the path serves answers again. No incident flag, because nothing reached an output; if anything had, flag a possible data incident to the owner.

## Not this skill

**Request:** Should we add long-term memory to our onboarding assistant at all?

Whether to build it is product-judgement. Come back to this skill once there is a memory design to check.

**Request:** Explain how compound interest is calculated.

No stored or retrieved context changes the answer → skip.
