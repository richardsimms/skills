---
name: product-verification
description: Check that built software does what was agreed, using evidence you observe yourself rather than the builder's word. Turns the acceptance criteria into checks, runs or inspects each one on a named build, marks each verified, failed or not verified, and gives a call of Pass, Fail or Not verified. Use when someone says a feature is done, a bug is fixed or a build is ready, or asks you to test a journey against criteria. Not for deciding what to build (product-judgement), judging whether a release helped customers (outcome-evaluation), or writing the code.
---

# Product verification

**Does it do what we agreed?**

"Done" is a claim, not evidence. Code can look right and every test can pass while the journey is still broken, because tests only cover what someone thought to test. Your job is to observe each agreed behaviour yourself and report exactly what you saw, what failed and what you could not check. The release decision belongs to its owner; you give them evidence.

## 1. Pick the depth

```
Is someone asking whether built behaviour meets criteria, or claiming it does (done, fixed, ready, works)?
├── No
│   ├── Deciding whether or what to build → product-judgement.
│   ├── Asking whether a shipped change helped customers or the business → outcome-evaluation.
│   └── Otherwise → skip this skill.
└── Yes
    Is the request to build or fix it?
    ├── Yes → do the work. Verify afterwards only if asked, labelled self-verified.
    └── No
        Three or fewer criteria, one screen or endpoint, and no money, permissions, personal data or messages to real people?
        ├── Yes → QUICK: steps 2–6, main path only in step 4, one paragraph.
        └── No  → FULL: steps 2–6 with every boundary in step 4, the review record.
```

Why: a missed failure in a payment, permission or data path reaches customers and can't be quietly patched, so it earns the boundaries and the full record.

Two rules hold at every depth:

- **Say who verified.** If you wrote or changed the code in this session, the call is "self-verified", never "independent", even if asked for independence. Why: a builder tests the paths they thought of, which are the paths that work.
- **Never cause real side effects.** No production data changes, real payments, or emails and notifications to real people unless the owner explicitly allowed it. Use a sandbox, test account or fixture. If none exists, the criterion is Not verified (blocked). Why: a verification that charges a customer is an incident.

Ask at most one question, only if the answer changes which criteria are in scope and isn't in the context, and verify what you can meanwhile. Why: a reply that only asks leaves the owner with no evidence.

## 2. Fix the contract and the build

Write every criterion as **Given [state], when [action], then [observable result]**, and tag its source:

- **Agreed**: stated in a spec, ticket or the user's message. Only these count toward Pass.
- **To confirm**: you wrote it because the source was missing, vague or contradictory. Check it if useful; it never counts toward Pass.

Strict rules:

- **No agreed criteria → the call is Not verified.** List proposed criteria to confirm and the evidence each would need. Why: without a contract you can only check what the builder meant, which is the claim you were asked to test.
- **Never reword a criterion to fit what was built.** If the build differs, the criterion fails, unless its wording genuinely supports both readings, in which case it is To confirm. Why: rewriting the spec after the fact turns every bug into a feature.
- **Name the build**: commit, branch, build number or URL, environment and feature flags. If it isn't named, write "build: unknown"; the call then holds only for whatever build produced the evidence. Evidence known to come from a different build is Inferred. Why: a result from another build verifies another product.
- **Read the diff when you have it.** Changes that no criterion explains go in the report as unexpected scope. No diff → say so.

## 3. Grade the evidence

Sort every piece of evidence into one bin:

| Bin | Means | Example |
| --- | --- | --- |
| **Observed** | You ran it on the build, or hold its raw output (log, trace, recording) | "Ran the journey on staging build 412: filter reset on refresh" |
| **Inferred** | Reasoned from code, the diff, or tests that don't exercise the criterion | "The save handler writes every filter" |
| **Assumed** | A claim with no raw artefact | "Dev says it works", a CI badge without its log |
| **Unknown** | No evidence | |

Then check the evidence is the right kind for the criterion:

```
What does the criterion describe?
├── Something a person sees or does (journey, screen, state after refresh)
│     → the steps run in a rendered UI, by you or by an end-to-end test that drives them.
├── A deterministic rule (calculation, API response, permission)
│     → a test asserting that exact rule, run on the build, or a direct call.
├── Presence or wiring (flag, copy text, route) → reading the code or config is enough.
└── AI-generated output → cases judged against a written rubric, case count reported;
      tool calls, permissions and structured fields still need deterministic checks.
```

Strict rules:

- **Only Observed evidence of the right kind verifies a criterion.** Why: every other bin is a reason to believe it works, not a sighting of it working.
- **"The code looks right" is Inferred. "Tests pass" verifies only the criteria those tests assert;** name which ones. Why: a green suite says nothing about what it doesn't cover.
- **Never invent a command, output, screenshot, test count or timing.** Write the exact command or steps and quote the output that decides it. Not run → write "not run". Why: an invented result gets copied into a release note and becomes a fact.
- **Re-run a failing or surprising check once when you can.** If the two runs disagree, mark it Not verified (flaky) and report both. If you can't re-run it, say the result comes from a single run. One good AI response is never verification. Why: a single run can't tell a defect from noise.

## 4. Walk the journey

Run each journey criterion's main path. At FULL depth, also run each boundary that applies: one empty or invalid input; refresh, back and repeat when state is saved; a second account or role when data belongs to a user; a failed or slow call when a step depends on a service; keyboard only, with an accessible name, when a step uses a control.

A boundary failure that no agreed criterion covers is a finding, not a failed criterion, and doesn't change the call. Exception: data loss, a security or privacy leak, or a wrong amount charged or paid goes on the call line as a release risk. Why: the owner needs those before deciding, but a verifier who adds criteria mid-review makes the contract meaningless.

For a claimed bug fix, first reproduce the bug on the build before the fix. If you can't, write "original bug not reproduced": you can verify the behaviour is now correct, not that this change fixed it.

If a check can't run (environment down, no browser, no test account), the criterion is Not verified (blocked: reason), never Failed. Why: a Fail sends the builder hunting for a bug that may not exist.

## 5. Mark each criterion and make the call

```
Is the criterion Agreed?
├── No → NOT VERIFIED (to confirm).
└── Yes
    Is there Observed evidence of the right kind (step 3)?
    ├── No → NOT VERIFIED. Name the gap: not run, blocked by what, or only Inferred / Assumed evidence.
    └── Yes → Does the observed result match the "then" exactly?
              ├── Yes → VERIFIED.
              └── No  → FAILED.
```

Code or tests that suggest a failure you haven't observed stay NOT VERIFIED, noted as "likely failure: [reason]; confirm by [check]". Why: a builder can act on a reproduced failure; a suspicion sends them guessing.

Overall call, first match wins:

1. Any agreed criterion FAILED → **Fail**.
2. Any agreed criterion NOT VERIFIED, or no agreed criteria → **Not verified**. Name the checks that would complete it.
3. Otherwise → **Pass**, for the listed criteria on the named build only.

Every agreed criterion counts unless the owner marked it optional. Never waive one yourself. Why: waiving a criterion is a release decision, and that is the owner's.

## 6. Report so it can be fixed

For each FAILED criterion write: expected, actual, steps to reproduce from a clean start, build, evidence reference and severity:

- **Critical**: data loss, security or privacy breach, or a wrong amount charged or paid.
- **Major**: the main path fails for everyone in scope.
- **Minor**: an edge path fails, or a workaround exists.

Then name the retest: the exact check that would turn it VERIFIED. Don't fix what you find unless asked. If asked, fix it, re-verify, and report that run as self-verified, separate from the original findings. Why: the fix and its check are now by the same hand. A Pass says the build matches the contract, never that customers are better off; send that question to outcome-evaluation.

## Output

QUICK: one paragraph, ≤150 words: call, who verified, build, each criterion's status with its evidence in a phrase, and for any failure the expected, actual and retest.

FULL: the [review record](references/review-record.md), ≤500 words including tables. First line: call, independent or self-verified, build, and any release risk. Count before sending. If over, cut in this order: pleasantries, Verified rows down to an evidence reference, findings outside the contract that aren't release risks. Never cut a Failed or Not verified criterion, a release risk or the build.

Never merge, deploy, write a results file or tell anyone it's ready as part of this skill. Why: the output is evidence for an owner, not approval.

See [worked examples](references/examples.md) for the trees applied to real-shaped cases.

## Before you send

- [ ] Every VERIFIED has Observed evidence of the right kind, with the command or steps
- [ ] No code reading, test suite or claim stands in for an observed journey
- [ ] Environment problems are Not verified, not Failed
- [ ] Self-verified or independent is on the first line
- [ ] No command, output or number that didn't happen
- [ ] The call is the one step 5 gives
- [ ] Under the word limit
