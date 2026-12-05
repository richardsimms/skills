# Should we build this

Turn an idea or proposal into a call before any code is written. Three steps.

## When to use it

Someone brings a feature request, a stakeholder idea or two competing options, and the work hasn't started.

Apply the [stage policy](../stages.md) when scoping these steps and handing off.

## Steps

### 1. Make the call · `product-judgement`

> Should we build an AI summary of each customer's account on the dashboard?

Ends with: Build, Test, Defer or Stop.
Gate: Stop or Defer → stop and report what would change it.

### 2. Check the automation line · `human-agency`

Run only if an AI would take over, act for or interrupt the person.

> For the account summary, which parts should the AI own, assist with or leave to the person?

Ends with: Automate, Assist or Keep human per task. Feed back into step 1 if it narrows the option.

### 3. Set the success test · `outcome-evaluation`

> Plan how we'd know the account summary helped. What result would make us stop?

Ends with: a metric, a comparison and a decision rule, written before the build.

## What you end up with

- One call with its confidence and what would change it
- The automation boundary, if AI is involved
- The result that would mean stop, agreed in advance
