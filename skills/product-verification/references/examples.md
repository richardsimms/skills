# Worked examples

Synthetic examples, not measured results. These are deliberately different from evaluation prompts.

## Saved search

Spec requires reopening a saved search with the same filters. A browser test on the stated branch shows one filter resets. Fail even if lint passes; attach reproduction and expected/actual state, then retest after repair.

## Unavailable staging

Payment cancellation requires testing a sandbox webhook but the sandbox is inaccessible. Static inspection passes wiring; required end-to-end check is blocked. Do not label the feature verified.

## Non-trigger

Should we launch a new subscription plan next year? Skip this skill unless a material issue within its remit emerges.
