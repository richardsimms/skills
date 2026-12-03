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

Seven skills, one router, six playbooks and one subagent, built on three principles: decide well, make it real, prove it works.

- **Skills** each make one call and hand off the rest. Call one by name, for example `/rstack:product-judgement`.
- **rstack-mode** picks a playbook, puts its steps on a todo list, and runs the skills in order, stopping when a verdict says stop.
- **Playbooks**: build-something-new, should-we-build, ai-feature, add-memory, ready-to-ship, did-it-work. The table in `rstack-mode/SKILL.md` lists their steps.
- **verifier** is a subagent that checks a build in a fresh context, so the agent that built it doesn't mark its own work.
- **Principles** live in `rstack-mode/principles.md`.

## Install and update

```
/plugin marketplace add richardsimms/skills
/plugin install rstack@richardsimms
```

Update with `/plugin marketplace update richardsimms`. Anyone who installed the earlier `product-builder` plugin should uninstall it (`/plugin uninstall product-builder@richardsimms`) and install `rstack`.
