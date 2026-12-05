# Ready to ship

Someone says it's done. Check that, then decide how you'll know it helped. Three steps.

## When to use it

A feature, fix or build is reported as finished or ready to release.

Apply the [stage policy](../stages.md) when scoping these steps and handing off.

## Steps

### 1. Verify it · `product-verification` (follow the [verification brief](../references/verifier.md))

> The export feature is done. Verify it against its acceptance criteria on the preview build.

Ends with: Pass, Fail or Not verified, criterion by criterion.
Gate: Fail → stop and report what to fix. Not verified → name what evidence is missing.

### 2. Review how it responds · `interaction-craft`

> Review the export flow: loading, empty, error, keyboard, touch and reduced motion.

Ends with: Block, Fix, Refine, Keep or Unverified.
Gate: Block → stop. Fix → fix, then re-run step 1 on the changed build.

### 3. Set up the outcome check · `outcome-evaluation`

> Plan how we'll know the export helped after release, and when we'll look.

Ends with: the metric, the comparison and the date of the first read.

## What you end up with

- A Pass with evidence, not a "looks done"
- Interface issues triaged before release
- A date when someone checks whether it helped
