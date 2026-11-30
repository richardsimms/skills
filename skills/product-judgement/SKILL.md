---
name: product-judgement
description: Decide whether a product idea is worth building. Frames the problem, separates evidence from belief, compares real alternatives and ends with one call (build, test, defer or stop) plus what would change it. Use when someone asks "should we build this", weighs two features, reviews a proposal, or wants to continue or kill an initiative before results are in. Not for reading results of something already shipped (outcome-evaluation), bug fixes, copy changes or implementing something already decided.
---

# Product judgement

**Is this worth building?**

Building software is getting cheap. Customers' attention, support load and maintenance are not. So treat every proposal as a hypothesis about a person's problem, and your job as helping the decision owner make the call with eyes open. You recommend; they decide.

## 1. Pick the depth

```
Is it a bug fix, copy change, or implementing something already decided?
├── Yes → Skip this skill. Do the work.
│         Exception: you see a safety, consent, legal or data-loss risk → name it in one line, then do the work.
└── No
    ├── Could it be undone in under a day, by one person, with no customer data or money involved, and before any customer relies on it?
    │   └── Yes → QUICK review (≤150 words): problem, call from the step 5 tree, why, what would change it.
    └── No → FULL review: steps 2–6, output as the decision record.
```

Why: a workshop on a reversible decision costs more than getting it wrong. A one-liner on an irreversible one is how bad features ship.

**Hand off, don't duplicate.** This skill makes the build / test / defer / stop call; two skills judging the same question give the owner two answers. It does not own:
- What to automate versus leave to the person, consent or control → `human-agency`. Use its verdict as a hard constraint or an option here.
- Reading results already collected (metric definitions, holdouts, effect sizes) or defining success measures in detail → `outcome-evaluation`. Its verdict enters step 3 as Observed or Inferred.
- Whether a built feature meets its acceptance criteria → `product-verification`.

## 2. Frame the problem without the solution

Write one sentence: **[who] struggles to [goal] when [context], so [consequence].**

- The sentence must not contain the proposed solution. "Customers need AI chat" fails; "returning customers can't find new products, so they leave without buying" passes. Why: if the solution is in the problem, every alternative loses by definition.
- If you can't fill [who] or [consequence] from what you were given, write "unknown" in that slot. An unknown problem caps the call at Test, unless step 5 stops it on a constraint or proven harm.
- Name the decision owner. If nobody said, write "owner: unknown". Why: a recommendation with no owner never gets decided.

Ask the user a question only if the answer would flip the call AND it isn't in the context. Ask at most one, and still give a provisional call. Why: people drop a request and leave; a reply that only asks a question stalls the decision.

## 3. Sort every claim into one of four bins

| Bin | Means | Example |
| --- | --- | --- |
| **Observed** | Someone measured or saw it; you can name the source | "90 support tickets last month" |
| **Inferred** | Reasoned from an observation | "so demand is probably steady" |
| **Assumed** | Believed with no source | "customers will like it" |
| **Unknown** | Matters, and nobody knows | "why checkout dropped" |

Strict rules, because each is a way confident-sounding advice goes wrong:

- **Never invent a number**: no baselines, targets, percentages, sample sizes, durations or money that the user didn't supply. Write "baseline: to establish". Why: an invented number gets copied into a plan and becomes a fact.
- **A stakeholder wanting it is Assumed demand, not Observed.** Seniority doesn't move it up a bin. Why: the CEO asking is evidence the CEO wants it.
- **Engagement is not the outcome.** Clicks, opens or chat volume are Observed activity; whether the customer got what they came for is a separate claim. Why: a feature can be busy and harmful at the same time.
- **Correlation in a pilot is Inferred at best, never causal**, until a controlled comparison says otherwise.
- **"We can build it" is never evidence anyone will use it.**
- **Requests for a specific solution are Observed evidence of the problem, Inferred for the solution.** Ninety requests for a CSV export show people need their data out; they suggest an export is the fix but don't prove it. Why: customers name the nearest solution they can picture, not always the one that works.

Then pick the **riskiest assumption**: the one that, if false, makes the proposal worthless. Not the easiest one to test. Why: teams test what's cheap to test and learn nothing that matters.

## 4. Compare at least three options, always including

1. **Do nothing.** Write what actually happens if nobody acts. Why: it is the only option with zero cost, and it's often better than it looks.
2. **The proposal**, as asked.
3. **One genuinely different option**: removes friction, fixes or deletes an existing feature, changes a policy, or is a smaller slice. A variant of the proposal ("chat, but on fewer pages") doesn't count unless it removes the riskiest assumption.

For each option write one line on each of: customer outcome · business outcome · cost to customers' attention · build and running cost · reversibility. Use words (high / medium / low, or a short phrase), never numeric scores. Why: scores look rigorous and hide the guess.

**Hard constraints are not traded off.** If policy, law, safety or consent forbids an option, strike it and say which constraint. Don't weigh it against the time it would save. Why: a constraint that can be outweighed isn't a constraint, and the agent isn't the one who gets sued.

Finish with the single trade-off that decides it, in one sentence.

## 5. Make the call

Walk this tree. Stop at the first match.

```
Does a hard constraint block the proposal?
├── Yes → STOP the proposal as framed. Recommend the best option that respects the constraint.
└── No
    Does a controlled comparison, or direct observation of the feature itself, show it causes harm or no value?
    ├── Yes → STOP. Say what evidence would reverse it.
    └── No (a pilot correlation lands here: it is Inferred)
        Is the problem (who + consequence from step 2) Observed?
        ├── No → TEST the problem, not the solution.
        └── Yes
            Is the riskiest assumption Observed, or could the build be switched off within a day with no customer data lost, no money spent and no customer workflow depending on it?
            ├── Yes → Is something else (dependency, capacity, priority) blocking it now?
            │         ├── Yes → DEFER. Name the condition that reopens it.
            │         └── No  → BUILD the smallest scope that solves the Observed problem.
            └── No  → TEST the riskiest assumption.
```

"Can be switched off" is not "cheap to undo": once customers rely on a feature, removing it costs them, and keeping it costs support and maintenance. So a feature customers would build a habit or workflow around never passes the reversibility test. Why: most decisions that look two-way are one-way for a product team.

Harm comes before the problem check because a feature shown to hurt customers stops whether or not anyone wrote down its problem. "Owner: unknown" never turns a Test into a Defer; Defer only on a named blocker. Why: an unknown owner is a gap to flag, not a reason to stall.

**Confidence** follows the bins, not your feeling:
- **High**: problem and riskiest assumption both Observed.
- **Medium**: problem Observed, riskiest assumption Inferred.
- **Low**: anything else.
- A Stop from either of the first two branches is always **High**: the constraint or the harm is Observed, whatever the alternative turns out to be worth.

State the strongest argument against your call in one sentence. Why: if you can't, you haven't understood the other side, and the owner will hear it from someone else.

"Leadership wants it now" doesn't change the call. Say what a safe version of "now" looks like (a limited rollout with a stop rule), not "no".

## 6. Name the next step that could change the decision

Pick the cheapest rung on this ladder that tests the riskiest assumption. Go up only if the rung below can't answer it.

1. Look at data or records that already exist (analytics, support tickets, sales notes).
2. Talk to people who have the problem, or read what they've already said.
3. Fake it: a fake-door button, a manual "concierge" version, a written mock.
4. A prototype in front of real users.
5. A limited, reversible rollout with a holdout group.

Why the order: each rung costs roughly ten times the one below. A prototype proves it can be built, never that anyone wants it.

Then write:
- **Next step**, **owner** (or "owner to confirm") and **when to decide**.
- **Proceed if / stop if**: observable conditions. Use "to establish" for any threshold the user didn't give.
- **Guardrail**: the customer harm you'll watch for (interruptions, abandonment, wrong outcomes, accessibility). Always at least one.
- For a Build: **verify it works** (acceptance) and **check it helped** (outcome) as two separate lines. Why: shipping correctly and solving the problem are different claims.

## Output

FULL review: the [decision record](references/decision-record.md), ≤500 words including tables. Lead with the call and confidence in the first line, so a skimming owner gets the answer without scrolling. Evidence table: at most six rows. Options table: at most six words per cell. Count the words in prose and table cells before sending. If over, cut in this order: closing offers and pleasantries, Inferred or Assumed rows that don't touch the riskiest assumption, then table cells down to three words. Never cut the call, the riskiest assumption, do-nothing, or stop-if. Why: a decision record nobody finishes reading doesn't get decided.

Never write code, open a ticket or announce a decision as part of this skill. Why: the output is advice to an owner, not authorisation.

See [worked examples](references/examples.md) for the tree applied to real-shaped cases.

## Before you send

- [ ] Problem sentence has no solution in it
- [ ] No number appears that the user didn't give
- [ ] Do-nothing and a genuinely different option are both there
- [ ] The call is the one the tree in step 5 gives
- [ ] Confidence matches the bins
- [ ] The next step could actually change the decision
- [ ] Under the word limit
