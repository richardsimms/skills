# Design an AI feature

Specify an agent or AI assistant so it behaves the same way every time, then prove it does. Four steps.

## When to use it

The product will have an AI act, suggest, ask or interrupt on the person's behalf, and the decision to build it is already made.

Apply the [stage policy](../stages.md) when scoping these steps and handing off.

## Steps

### 1. Set the policy · `human-agency`

> The assistant will book meetings from email threads. What may it do alone, what needs consent, and what stays with the person?

Ends with: Automate, Assist or Keep human per task, plus the controls.
Gate: anything that spends money, sends on the person's behalf or can't be undone needs a consent step before step 2.

### 2. Specify each moment · `agent-behaviour`

> Using that policy, specify what the assistant does in each situation, and what it says when the calendar call fails or times out.

Ends with: Ask, Suggest, Explain, Act or Stay quiet per state, plus the report after each tool call and acceptance scenarios.

### 3. Specify what the person sees · `interaction-craft`

> Specify the interface states for the booking assistant: thinking, proposing, confirmed, failed, undone.

Ends with: the states, motion, focus and accessibility, and the checks that prove them.
Build the feature now, against steps 2 and 3. If nobody is building it in this session, stop here and resume at step 4 once a build exists.

### 4. Verify against the scenarios · `product-verification` (follow the [verification brief](../references/verifier.md))

> Verify the assistant build against the acceptance scenarios from step 2.

Ends with: Pass, Fail or Not verified.
Gate: Fail → fix and re-run.

## What you end up with

- A written policy on what the AI may do alone
- A behaviour contract for every state, including failures
- Interface states that make the AI's actions visible and undoable
- Scenarios checked on a real build
