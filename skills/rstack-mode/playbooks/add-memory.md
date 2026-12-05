# Add memory

Give a product memory people can trust: what it keeps, when it uses it, and how it asks. Four steps.

## When to use it

The product will store preferences, history or personal context, or retrieve documents to ground its answers.

Apply the [stage policy](../stages.md) when scoping these steps and handing off.

## Steps

### 1. Decide what it may remember · `human-agency`

> The app will remember family members people mention. What should it keep automatically, ask about, or never keep?

Ends with: Automate, Assist or Keep human for each kind of memory, plus the person's controls (view, correct, delete).

### 2. Write the memory contract · `memory-integrity`

> Write the memory contract for remembered family members: source, freshness, permission, and when to use, confirm or withhold.

Ends with: Use, Confirm or Withhold per item, the keep/correct/delete rules and the checks.
Gate: a cross-user leak or a delete that leaves copies → Block. Fix before step 3.

### 3. Decide how it asks · `agent-behaviour`

> When a remembered item needs confirming, what does the assistant say, and when does it stay quiet?

Ends with: the next move and wording per situation.
Build the memory now, against steps 2 and 3. If nobody is building it in this session, stop here and resume at step 4 once a build exists.

### 4. Verify the memory checks · `product-verification` (follow the [verification brief](../references/verifier.md))

> Verify the memory build: correction, deletion, stale items and another user's data.

Ends with: Pass, Fail or Not verified.

## What you end up with

- A memory the person can see, correct and delete
- A rule for every item: use it, confirm it or leave it out
- Confirmation prompts that don't nag
- Deletion and isolation checked, not assumed
