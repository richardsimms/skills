---
name: rstack-mode
description: Run a product task end to end through the rstack playbooks. Matches the task to one playbook (build something new, should we build this, design an AI feature, add memory, ready to ship, did it work), copies its steps onto a todo list and calls the right rstack skill at each step, carrying each verdict into the next. Use when someone says "rstack this", names a playbook, or brings work that spans more than one decision (deciding, specifying and checking). Not for a single question one skill answers on its own (call that skill directly) or work with no product decision in it.
---

# rstack mode

**Which steps does this work need, and in what order?**

The seven rstack skills each make one call. This skill runs them in sequence so each call feeds the next, and so nothing skips the check that would have caught it. Read [principles.md](principles.md) once at the start of a task; every step follows it.

## 1. Pick the playbook

Ask “What are you trying to do?” Walk the tree. The first match wins.

```
Is it one question a single skill answers? ("is this worth building", "did it pass")
├── Yes → Call that skill directly. Stop here.
└── No
    ├── Results are in from something shipped or piloted       → did-it-work
    ├── Someone says it's done, fixed or ready                 → ready-to-ship
    ├── The idea is not yet decided                            → should-we-build
    ├── The system will remember or retrieve things over time  → add-memory
    ├── An AI will act, suggest or interrupt for the person    → ai-feature
    └── A new piece of product or UI, already decided          → build-something-new
```

Why: a playbook is only worth its steps when the work crosses more than one decision. One question gets one skill. Memory comes before the broader AI branch because an assistant that remembers still needs the memory contract; add-memory already covers its agent behaviour.

If two branches fit, pick the earlier one and say so in one line. If none fits, say which skill you'd call instead and call it.

## 2. Set the evidence bar

For playbook work, apply [the stage policy](stages.md) before opening the list. The task chooses the playbook. The stage determines how much evidence the next decision needs and where to stop.

## 3. Open the todo list

Copy the chosen playbook's steps onto the todo list verbatim, one item per step, before doing any of them. Use the host's task list when available or track the same checklist in the conversation. Add a last item: "Record the decision."

Why: steps written down at the start don't get dropped when a later one turns out to be hard.

## 4. Run each step

For each step, in order:

1. Apply the named skill with the step's prompt, filled in with the person's own subject. If the host cannot invoke a skill by name, read the bundled instructions in `../<skill-name>/SKILL.md` and apply them directly.
2. Carry its verdict into the next step as evidence. A verdict from an earlier step is **Observed** for the next skill only if that skill observed it; otherwise it enters as **Inferred**.
3. Follow the step's gate. If the gate says stop, stop: report the verdict and what would change it. Don't run later steps to make the work look finished.

Why: the order is the point. Building before deciding, or shipping before verifying, is the failure each playbook exists to prevent.

When an independent reviewer is available and authorised, give them the [verification brief](references/verifier.md), the acceptance criteria and the exact build. Otherwise run `product-verification` against observable evidence and report that the review used the current context. Mark checks you could not run or observe as Not verified.

## 5. Record the decision

Use a short handoff in natural prose. Include:

- **Playbook and stage**, and why the playbook was picked
- **Each completed step's verdict**, one line each, with its confidence
- **Stop or escalation condition** and evidence required to continue
- **Next step**, and who owns the decision

Use the record template of the skill whose verdict decides the work (for example `product-judgement`'s decision record) when the person wants the full version.

## Boundaries

- This skill picks and orders; it makes no product calls of its own. Every verdict comes from a named skill.
- Don't add steps the playbook doesn't name. If the work needs one, say so and name the skill.
- If the person asks for a single step, run that step only.

## Playbooks

| Playbook | Use when | Steps |
| --- | --- | --- |
| [build-something-new](playbooks/build-something-new.md) | A new piece of product or UI, from idea to proof | product-judgement → human-agency → interaction-craft → product-verification → outcome-evaluation |
| [should-we-build](playbooks/should-we-build.md) | An idea or proposal needs a call | product-judgement → human-agency → outcome-evaluation |
| [ai-feature](playbooks/ai-feature.md) | An AI will act, suggest or interrupt | human-agency → agent-behaviour → interaction-craft → product-verification |
| [add-memory](playbooks/add-memory.md) | The product will remember or retrieve | human-agency → memory-integrity → agent-behaviour → product-verification |
| [ready-to-ship](playbooks/ready-to-ship.md) | Someone says it's done | product-verification → interaction-craft → outcome-evaluation |
| [did-it-work](playbooks/did-it-work.md) | Results are in | outcome-evaluation → product-judgement |
