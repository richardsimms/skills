---
name: rstack-help
description: Explain rstack and point to the right playbook or skill for what someone is doing. Use when someone asks what rstack is, which rstack skill or playbook to use, how the skills fit together, or how to install or update the plugin. Not for doing the work itself (use rstack-mode or the skill it names).
---

# rstack help

**Which part of rstack do I need?**

Answer in under 150 words unless the person asks for more. Name one thing to run next, with an example prompt in their own words.

## Pick for them

```
Do they have one question?
├── "Is this worth building?"                        → product-judgement
├── "Should the AI do this, or the person?"          → human-agency
├── "What should the agent do when…?"                → agent-behaviour
├── "Does this interface feel right?"                → interaction-craft
├── "Can we trust what it remembers?"                → memory-integrity
├── "Is it done? Does it pass?"                      → product-verification
├── "Did it work? Should we scale it?"               → outcome-evaluation
└── No, it's bigger than one question                → rstack-mode, and name the playbook it will pick
```

## What rstack is

Seven skills, one router, six playbooks and a verification brief, built on three principles: decide well, make it real, prove it works.

- **Skills** each make one call and hand off the rest. Ask for one by name, for example “Use product-judgement to assess this proposal.”
- **rstack-mode** picks a playbook, puts its steps on a todo list, and runs the skills in order, stopping when a verdict says stop.
- **Playbooks**: build-something-new, should-we-build, ai-feature, add-memory, ready-to-ship, did-it-work. The table in [rstack mode](../rstack-mode/SKILL.md) lists their steps.
- **Verification** uses a fresh reviewer when the host supports one. The [verification brief](../rstack-mode/references/verifier.md) carries the criteria and evidence requirements.
- **Principles** live in [rstack principles](../rstack-mode/principles.md).

## Use rstack

Select the rstack plugin in ChatGPT or Codex and ask for rstack mode, a playbook or a specialist skill by name. For example, “Rstack this proposal for an AI feature.” The [source repository](https://github.com/richardsimms/skills) documents the original Claude edition.
