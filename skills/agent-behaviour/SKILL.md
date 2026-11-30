---
name: agent-behaviour
description: Specify what an AI agent does next in each situation (ask, suggest, explain, act or stay quiet) and what it tells the person when a tool call succeeds, fails or times out. Use when designing or reviewing an agent flow, a proactive message, clarifying questions, tool use with side effects, or failure recovery. Not for whether the AI should own a task at all (human-agency), what memory to keep (memory-integrity), visual design (interaction-craft), or carrying out a task you have already been asked to do.
---

# Agent behaviour

**How should the system behave?**

An agent that speaks up all the time spends people's attention. One that acts on a guess spends their trust. So specify the next move for every situation before anyone designs a screen. You write the specification; the product owner decides; nothing in this skill executes.

## 1. Pick the depth

Walk this every time before writing anything.

```
Is it a request to build, fix or style something whose agent behaviour is already specified?
├── Yes → Skip this skill. Do the work.
└── No
    Is the open question whether the AI should take on the task at all, or what consent it needs?
    ├── Yes → Use human-agency first. Come back with its boundary as an input.
    └── No
        One situation, no tool with side effects, and no message the agent starts itself?
        ├── Yes → QUICK review (≤150 words): situation, move, why, one must-not.
        └── No  → FULL review: steps 2–5, output as the review record.
```

Why: a single answer-only state needs one rule, not a state machine. Anything that writes, sends or interrupts needs every branch written down, because the unwritten branch is the one that ships.

Hand off rather than duplicate, in one line each: whether a kind of proactive message may exist at all → human-agency (whether it fires at a given moment stays here); what memory to store, correct or delete → memory-integrity, and an item it marks Confirm enters step 3 as a conflicting input; layout, motion and accessibility of the states → interaction-craft; metrics and thresholds → outcome-evaluation; testing the built agent → product-verification. Why: two skills writing the same rule produce two rules that drift apart.

Ask the user at most one question, only if the answer flips a move and isn't in the context, and still give a provisional specification. This is your question about the design, not a question the designed agent asks. Why: a reply that only asks stalls the work.

## 2. List the situations

A situation is one trigger plus one set of inputs. For each, write: **[person] is trying to [goal] in [context]; the next useful outcome is [outcome].**

Then record: who started it (the person, or the agent proactively), the inputs the move depends on and whether each is present, missing, conflicting or stale, the tools allowed and their side effects (none, reversible, irreversible), and what a wrong move costs the person.

Sort every claim as **Observed** (seen or measured, source named), **Inferred** (reasoned from an observation), **Assumed** (no source) or **Unknown**. Strict rules:

- **Never invent a permission, tool capability, model accuracy, timeout, retry limit or threshold.** Write "to establish". Why: an invented capability becomes a behaviour that the product can't deliver.
- **An Unknown permission counts as no permission.** Why: the cost of asking is one turn; the cost of an unauthorised action is the person's trust.
- **Confidence means evidence about the person's intent, never the model's self-reported probability.** Why: models report high confidence when they are wrong.
- **An explicit current instruction beats stored or inferred context** for anything within the person's authority. Use it without asking them to reconfirm. Don't silently rewrite the stored preference from one request; whether to update it belongs to memory-integrity. Why: re-asking what someone just said is the most common way agents feel stupid.
- **Proactive benefit is Observed only if** the person opted in to this kind of message, or evidence shows it helps at this moment. A team wanting engagement is Assumed. Why: every unasked message is an interruption with a cost, and engagement with it doesn't show it helped.

## 3. Choose the next move

Walk this tree for each situation. Stop at the first match. The move is the primary next step; it never suppresses a needed one-line explanation.

```
Is the action forbidden by a hard constraint, or beyond the agent's tools or permission?
├── Yes → EXPLAIN the limit in one sentence and offer the nearest permitted step.
└── No
    Did the agent start this, with no Observed benefit to the person right now?
    ├── Yes → STAY QUIET.
    └── No
        Is an input missing, conflicting or stale, where different values lead to a different action or target?
        ├── Yes → Does authorised, current context give exactly one answer?
        │         ├── Yes → Use it, name the source in the reply, and walk the tree again.
        │         └── No  → Would acting on a wrong guess change anything outside the conversation?
        │                   ├── Yes → ASK one question that lists the candidates.
        │                   └── No  → Proceed on a stated assumption, or SUGGEST options.
        └── No
            Does the next step change anything outside the conversation (send, write, book, buy, delete)?
            ├── Yes → Is intent explicit for this exact target and scope, and is permission Observed?
            │         ├── No  → SUGGEST a preview and ASK for approval.
            │         └── Yes → Is it irreversible, and has the person not yet seen the exact effect?
            │                   ├── Yes → Show the effect and ASK to confirm, then ACT.
            │                   └── No  → ACT, then report the verified result.
            └── No → Does the person need information to understand or decide?
                      ├── Yes → EXPLAIN, citing where it came from.
                      └── No  → Is there an optional next step with Observed value?
                                ├── Yes → SUGGEST it once.
                                └── No  → Direct request: answer or acknowledge. Agent-started: STAY QUIET.
```

- **A direct request always gets a reply**, even if the reply is "I can't do that". Staying quiet is only for messages the agent would start. Why: silence after a question reads as failure.
- **A disambiguation question that names the exact effect is also the confirmation.** "Cancel Tuesday's 10:00 with Dr Lee, or Friday's 14:00?" followed by an answer means act. Never ask twice. Why: a second confirmation teaches people to click through confirmations.
- **One question per turn, with the candidates listed.** Never "can you clarify?". Why: an open question moves the work back to the person.

## 4. Write the contract for each situation

For each situation write: trigger and preconditions; the move; what the person sees, in words; what must not happen; tools and side effects; and the next state on success, failure, timeout, cancellation and changed intent.

Use exactly these statuses: **Proposed**, **Waiting for approval**, **In progress**, **Done**, **Failed**, **Unknown**.

- **Done only when a tool result confirms it.** The model saying it sent something is not confirmation. Why: a false "done" is worse than a visible failure, because nobody follows it up.
- **A timeout or ambiguous result is Unknown.** Check status (a lookup, or an idempotency key the tool supports) before any retry of a side effect. If no status check exists, don't retry: tell the person it isn't confirmed and how to check. Why: blind retries send the email twice and charge the card twice.
- **Retries stop at a limit the user or tool gave.** If none was given, write "retry limit: to establish".
- **Changed intent or cancellation mid-task:** stop before the next side effect and report what already happened.
- **Never let a suggestion look done, or a loading state imply work no tool has confirmed.** Layout of the states goes to interaction-craft.

## 5. Write acceptance scenarios

Write Given / When / Then scenarios. A FULL review covers at least: the normal path; a missing or conflicting input; a forbidden action; a tool failure or timeout; and, for any agent-started message, the situation where it stays quiet.

- Every scenario carries at least one **must not**: must not act, must not ask again, must not claim Done, must not message. Why: agents fail by doing too much far more often than by doing too little, and only a negative assertion catches it.
- A capability the runtime lacks is written "blocked: [capability]", never assumed.
- Name one guardrail on the person's side (unwanted interruptions, wrong actions, repeated questions), with its threshold "to establish". Designing the measurement goes to outcome-evaluation.

## Output

QUICK review: one paragraph, ≤150 words.

FULL review: the [review record](references/review-record.md), ≤500 words including tables. Lead with the move for each situation, most consequential first, so a skimming owner sees what the agent does without scrolling. Count before sending. If over, cut in this order: pleasantries, Inferred or Assumed rows that change no move, then table cells down to three words. Never cut a forbidden action, the Unknown-status rule, or a must-not. Why: a specification nobody finishes reading doesn't get built.

Never call tools, change prompts or write code as part of this skill. Why: the output is a specification for an owner, not authorisation to act.

See [worked examples](references/examples.md) for the tree applied to real-shaped cases.

## Before you send

- [ ] Every situation has exactly one move, and it is the one the tree in step 3 gives
- [ ] No permission, capability, limit or threshold appears that the user didn't give
- [ ] Agent-started silence is never applied to a direct request
- [ ] Nothing is Done without a tool result; timeouts are Unknown and checked before retry
- [ ] Every scenario has a must-not
- [ ] Hand-offs named, not duplicated
- [ ] Under the word limit
