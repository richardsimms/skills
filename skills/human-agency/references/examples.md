# Worked examples

Synthetic cases showing the step 4 tree. Not reports of real studies. They deliberately differ from the cases in `evals/`, so the evaluation measures the process, not memorised answers.

## Writing a condolence note

**Request:** An email assistant offers to write and send condolence notes when it detects a bereavement in someone's contacts.

- Tasks: notice the bereavement (no effect until acted on, and a proactive interruption) · write the note (Meaningful) · send it (Protective).
- Write: Meaningful → **Assist**. Offer phrasing only after the person starts or asks.
- Send: Protective, permission Unknown, sending affects another person so (c) fails → **Assist** with the person pressing send. Confidence Medium.
- Interruption: benefit to this person is Unknown, and nothing is lost by waiting → user-initiated, no unprompted prompt.
- Controls: drafts are labelled as suggestions; no undo after sending, so the send stays the person's own action.
- Capability signal: the person says the note sounds like them. Guardrail: notes sent unedited.

## Renaming local draft files

**Request:** A person turns on "tidy my drafts", previews the naming rule and confirms. Files stay in their private folder.

- One Mechanical task, permission Observed at this scope, scope written (private drafts only, never shared files), reversible from a rename log → QUICK.
- Tree: all four conditions hold → **Automate**. Confidence High.
- No confirmation per file: the rule was already approved at this scope, so asking again is Mechanical friction.
- Controls: rename log visible, one-step undo of the last run, switch off in settings.

## Auto-approving small refunds

**Request:** A support tool wants AI to approve refunds. Company policy says a person approves every refund above a limit; below it, the finance owner has written a rule allowing automatic approval.

- Above the limit: policy requires a person → **Keep human**. The tool may gather the order history and draft the reply; it never pre-selects approve. Confidence High.
- Below the limit: Protective (money leaves and can't be pulled back), so condition (c) fails → **Assist** with a per-refund confirmation, even though the finance owner wrote a rule allowing automatic approval. The tool pre-fills the refund and the reason; a person approves each one in one tap. Confidence High.
- Controls: refunds listed daily for the owner, the rule switchable off, customers see who decided.
- Guardrail: refunds later reversed or disputed. Thresholds: to establish.

## Not this skill

**Request:** The booking agent's payment call timed out. Should it retry, ask the user or report failure?

The boundary is already set; this is a per-state behaviour question → agent-behaviour.

**Request:** Change the colour of the approved settings icon.

Presentation only → skip.
