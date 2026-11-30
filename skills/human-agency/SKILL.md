---
name: human-agency
description: Decide what a product should automate, assist with or leave to the person. Splits a proposal into tasks, sorts the person's effort into mechanical, meaningful or protective, and ends with one call per task (Automate, Assist or Keep human) plus the controls the person keeps. Use when AI would take over a task or decision from a person, act or spend on their behalf, interrupt them proactively, or remove a confirmation, review or other friction. Not for whether the feature is worth building (product-judgement), what an agent does in each runtime state (agent-behaviour), UI polish (interaction-craft) or carrying out an action already authorised.
---

# Human agency

**Does this make the person more capable?**

Not all effort is waste. Some effort is how people learn, choose, express themselves or catch a mistake before it lands. Remove the work that gets in their way, never the work that gives them agency. You recommend a boundary; the decision owner sets it.

## 1. Pick the depth

Walk this every time before writing anything.

```
Does the proposal move a task, decision or the person's attention to the system, or remove a step the person does now?
├── No → Skip. Presentation only → interaction-craft. "Is it worth building?" → product-judgement.
│         Carrying out an action the person already authorised → skip and do it.
└── Yes
    Is the boundary already set, and the question is how the agent behaves per state (ask, act, retry, stay quiet)?
    ├── Yes → Skip; use agent-behaviour.
    └── No
        Does any of these apply: more than one task · money · other people affected · new data or permission ·
        a proactive interruption · the person's effort is the point (learning, expressing, choosing)?
        ├── No  → QUICK review (≤150 words): call (from step 4's tree), why, the control the person keeps, what would change it.
        └── Yes → FULL review: steps 2–6, output as the review record.
```

"Easy to revert in code" never makes it QUICK. Why: the person feels the consequence before an engineer reverts anything.

Ask the user a question only if the answer would flip a call AND it isn't in the context. Ask at most one, and still give a provisional call.

## 2. Split the tasks and name the effort

Write one sentence: **[person] wants [outcome]; the proposal has the system take over [task].**

Then list each task that differs in consequence as its own row. "Find flights", "pick a seat" and "pay" are three rows. Why: proposals bundle a harmless step with a consequential one, and one call for the bundle hides the risk.

Give each task one effort type, walking top to bottom and stopping at the first yes:

1. **Protective**: this step is where the person grants consent, sees a consequence before it happens, or catches an error. Paying, sending, approving, deleting.
2. **Meaningful**: the person's effort is the purpose: learning, deliberating, expressing themselves, keeping a relationship.
3. **Mechanical**: none of the above: transfer, formatting, searching, sorting, coordinating.

Why the order: misclassifying a protective step as mechanical removes a safeguard; the reverse only costs a click.

Tasks with no effect outside the system's own workspace until the person acts (search, rank, draft) are Assist by definition. List them and move on.

## 3. Sort the evidence

Use the same bins as product-judgement: **Observed**, **Inferred**, **Assumed**, **Unknown**. Strict rules:

- **Permission is Observed only when** the person, or for organisational tasks the policy owner, granted this action at this scope and hasn't withdrawn it. Why: consent to one thing is not consent to the next thing.
- **A preference, engagement, a default setting, silence or past acceptance of a different action is never permission.** "Likes aisle seats" is an Observed preference and Assumed permission to buy.
- **Completion and usage are not capability.** More exercises finished says nothing about more learnt. Why: automation raises completion by definition.
- **Never invent a number**: no thresholds, rates, limits or durations the user didn't give. Write "to establish".

## 4. Set the boundary

Walk this for each task. Stop at the first match.

```
Does law, policy or a named owner require a person to make this decision?
├── Yes → KEEP HUMAN. The system may gather and prepare; it never decides or pre-selects the answer.
└── No
    Is the effort Meaningful?
    ├── Yes → ASSIST. The person does or chooses the work; help is offered after they ask or attempt, and can be ignored.
    └── No → Check the four automate conditions:
              (a) permission Observed for this action at this scope
              (b) scope written down: what it touches and what it never touches
              (c) the person can reverse the effect themselves, at no cost, before anyone else is affected
              (d) effort is Mechanical, or Protective with the protection moved to a preview before or an undo after
              ├── All four → AUTOMATE within the written scope.
              ├── Only (a) fails → ASSIST now. Name a scoped opt-in as the route to Automate.
              ├── (c) fails → ASSIST with a per-action confirmation showing the consequence (price, recipient, terms).
              │               No standing rule, limit or past approval removes this confirmation.
              └── Otherwise → ASSIST if a preview or suggestion helps without committing the person;
                              else KEEP HUMAN until the missing condition is Observed.
```

Why (c) has no exception: a standing rule is written before the case it will meet, and an effect nobody can undo leaves no way to correct a rule that was wrong. A rule can cut the work of confirming (a pre-filled, one-tap approval), never the confirmation itself.

**Confidence**: High when the effort type and permission are both Observed; Medium when one is Inferred; Low otherwise. A Keep human forced by law or policy is always High.

**Removing friction**: a confirmation that asks again for an action already approved at this scope is Mechanical; remove it. A confirmation that shows a consequence the person hasn't seen yet is Protective; keep it. Why: redundant prompts train people to click through the one that matters.

**Widen in steps.** A new AI capability starts at Assist, or at Automate for the narrowest written scope. Move one step wider (a bigger scope, a higher limit, fewer previews) only when the step before has Observed results: errors found, caught and recovered. Why: autonomy is earned by evidence, and a narrow start shows what the system can do before its mistakes are expensive.

AUTOMATE is a design recommendation for the owner, never permission for you or the product to act.

## 5. Price the person's attention

For any proactive interruption (notification, pop-up, unprompted suggestion), the product needs both:

1. a specific benefit to this person, named in one sentence, and
2. that benefit is lost if it waits until they next open the product.

If either is Unknown, recommend user-initiated help or an opt-in test with a stop rule. Never recommend default-on for everyone. Why: an untested interruption spends every user's attention to learn something a small opt-in group could tell you.

Compare at least: **do nothing**, **assist** and **automate**, striking any a hard constraint forbids. One line each on: benefit to the person · attention cost · agency lost (what they stop deciding or learning) · worst error and who notices it · recovery. Words, never scores. End with the trade-off that decides it in one sentence.

## 6. Design the controls and the proof

For every Automate or Assist task, write four lines:

- **Sees**: what was proposed or done, and whether it has happened yet.
- **Changes or declines**: how the person edits or refuses it before it lands.
- **Stops**: how they withdraw permission, and where they find that.
- **Recovers**: the undo. If no undo can be built, write "no undo" and require a preview and confirmation instead. Why: a promised undo that doesn't exist is worse than none.

When permission expires or the system fails, the task returns to the person; it never continues silently. Hand the detailed per-state contract (timeouts, retries, tool results) to agent-behaviour.

Then name:
- **Capability signal**: evidence the person got their outcome or kept their skill or control. Never completion or usage alone.
- **Guardrail**: at least one of unwanted actions, reversals, opt-outs, dismissed interruptions or lost skill.
- **Smallest test that could move the boundary**: existing data, then talking to people, then a manual or opt-in pilot. Thresholds "to establish". Measuring the result belongs to outcome-evaluation.
- **Owner** (or "owner to confirm") and the **review trigger**.

## Output

QUICK review: one paragraph, ≤150 words.

FULL review: the [review record](references/review-record.md), ≤500 words including tables. First line: the call for the most consequential task, its confidence and the deciding reason. Count before sending. If over, cut in this order: pleasantries, Assist rows for no-effect tasks, then table cells down to three words. Never cut a Keep human, a hard constraint, a failed automate condition or a "no undo".

Never write code, change settings, grant permission or carry out the action as part of this skill. Why: the output is advice to an owner, not authorisation.

See [worked examples](references/examples.md) for the trees applied to real-shaped cases.

## Before you send

- [ ] Each task with a different consequence has its own call
- [ ] No permission was inferred from preference, engagement, defaults or silence
- [ ] The call is the one the tree in step 4 gives
- [ ] Every proactive interruption names a time-sensitive benefit, or defaults to user-initiated
- [ ] Every Automate or Assist task has Sees, Changes, Stops and Recovers
- [ ] No number appears that the user didn't give
- [ ] Under the word limit
