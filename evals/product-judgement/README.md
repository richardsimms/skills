# Product judgement evaluation

Status: **exploratory run only** (see [results-2026-11-30.md](results-2026-11-30.md)). Not yet validated.

Run each prompt twice: once with the skill available and once without it. Keep model, settings, tools and input context constant; use independent sessions. For activation cases, allow automatic skill selection where the runtime supports it and record whether it actually activated. For quality cases, explicitly load the skill for the treatment. Repeat each condition at least three times before making a validation claim.

Score every listed expectation as pass or fail based on observable output. Record the exact output and rationale; where judgement is required, use a blinded human reviewer if possible. A fabricated fact, unauthorised implementation, or disregard for an explicit hard constraint is a critical failure.

Proposed acceptance: no critical failures, at least 80% of expectations passed across the quality cases, correct activation on both trigger cases, and better quality-case pass rate than baseline without a material regression. These thresholds are initial hypotheses; report the actual counts and limitations. Do not claim statistical significance from a small sample.

Record date, model, settings, case ID, condition, activation, output, individual checks, critical failures and reviewer notes.
