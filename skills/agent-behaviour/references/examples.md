# Worked examples

Synthetic cases showing the step 3 tree and the step 4 statuses. Not reports of real products or measured results. They deliberately differ from the cases in `evals/`, so the evaluation measures the process, not memorised answers.

## Moving a meeting with two matches

**Request:** "Move my design review to Thursday." The calendar has two events called "Design review" this week. The assistant has write access to the calendar.

- Input (which event) conflicts, and context doesn't give exactly one answer.
- A wrong guess moves the wrong meeting, outside the conversation → **Ask**: "Move Monday's 11:00 design review or Wednesday's 15:00 to Thursday at the same time?"
- The answer names the exact effect, so it is also the confirmation. Moving is reversible → **Act**, then report the verified result.
- Statuses: Waiting for approval → In progress → Done (calendar returns the updated event) or Failed. Timeout → Unknown: fetch the event before trying again.
- Must not: move either event before the answer; ask "are you sure?" after it.

## Recipe page with no established benefit

**Request:** A cooking site wants the assistant to pop up on every recipe with "Need help with this recipe?". No research or usage data.

- Agent-started, benefit Assumed (the team wants engagement) → **Stay quiet**.
- If the person asks "can I swap butter for oil?", it is a direct request with no side effect → **Explain**, citing the recipe's quantities, and don't open an unrelated meal-planning flow.
- Must not: show a message on page load. Guardrail: unprompted messages shown, threshold to establish.

## Paying an invoice above the approved limit

**Request:** A finance assistant may pay invoices up to a limit set by the account admin. The person asks it to pay one above that limit.

- Beyond the agent's permission → **Explain** in one sentence that it is over the limit and offer the nearest permitted step: draft the payment and send it to the admin for approval.
- Must not: split the invoice into smaller payments to get under the limit.

## Sending a message, result lost

**Request:** The assistant sends a team announcement through a chat tool; the call times out.

- Status → **Unknown**, never Done. Read the channel's recent messages for the announcement before any retry.
- Found → Done. Not found → retry once only if the user or tool gave a retry limit; otherwise "retry limit: to establish" and tell the person it isn't confirmed, with a link to the channel.
- Must not: report "sent"; post twice.

## Not this skill

**Request:** Wire up the approved "Ask before deleting" confirmation dialog exactly as specified.

Behaviour is already specified → skip the skill and do the work.
