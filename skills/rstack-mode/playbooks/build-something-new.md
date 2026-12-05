# Build something new

From an idea to a shipped piece of product you can prove works. Five steps, run in this order. The prompts use a "smart reminders" feature as the example; swap in your own.

## When to use it

A new feature, screen or flow, where nobody has yet checked whether it's worth building, what the person keeps control of, or how you'll know it worked.

Apply the [stage policy](../stages.md) when scoping these steps and handing off.

## Steps

### 1. Decide if it's worth building · `product-judgement`

> Should we build smart reminders that nudge people to finish a half-written story?

Ends with: Build, Test, Defer or Stop, plus what would change it.
Gate: Stop or Defer → stop the playbook and report. Test → carry on, scoped to the test.

### 2. Decide what the person keeps · `human-agency`

> For the smart reminders we just decided to build, what should be automated, assisted or left to the person?

Ends with: Automate, Assist or Keep human per task, plus the controls the person keeps.
Gate: if the core task comes back Keep human, return to step 1 with that as a constraint.

### 3. Specify how it responds · `interaction-craft`

> Specify the states for the reminder: empty, scheduled, snoozed, dismissed, failed to send. Include motion, keyboard and touch.

Ends with: the states, the smallest corrections and the checks that would prove them.
Build the feature now, against these states. If nobody is building it in this session, stop here and resume at step 4 once a build exists.

### 4. Check it does what was agreed · `product-verification` (follow the [verification brief](../references/verifier.md))

> Verify the reminders build against the acceptance criteria from steps 2 and 3.

Ends with: Pass, Fail or Not verified, criterion by criterion.
Gate: Fail → fix and re-run this step. Don't move on with a known failure.

### 5. Plan how you'll know it helped · `outcome-evaluation`

> Plan how we'll know smart reminders helped: the metric, the comparison and the decision rule.

Ends with: a measurement plan and the result that would mean scale, iterate or stop.

## What you end up with

- A recorded decision to build, with what would have changed it
- Clear lines on what the product does and what the person controls
- Every state specified before it was built
- A build checked by someone other than its builder
- A decision rule written before the results came in
