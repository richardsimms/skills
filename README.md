# Skills for product builders

**Build better products, not just more software.**

**rstack** is a Claude Code plugin of agent skills for product judgement, intentional AI behaviour and evidence-based development. Seven skills each make one call; a router, `rstack-mode`, runs them in order as playbooks. Built around three principles: decide well, make it real, prove it works.

[The philosophy](https://www.rsimms.com/stories/when-building-gets-cheap) · [Richard Simms](https://www.rsimms.com)

## The collection

| Skill | Stage | Question it answers | Ends with | Status |
| --- | --- | --- | --- | --- |
| [product-judgement](skills/product-judgement/SKILL.md) | Decide well | Is this worth building? | Build, Test, Defer or Stop | Draft |
| [human-agency](skills/human-agency/SKILL.md) | Decide well | What should the product automate, assist with or leave to the person? | Automate, Assist or Keep human, per task, plus the controls the person keeps | Draft |
| [agent-behaviour](skills/agent-behaviour/SKILL.md) | Make it real | What should the agent do next in each situation? | Ask, Suggest, Explain, Act or Stay quiet, per state, plus what it reports after each tool call | Draft |
| [interaction-craft](skills/interaction-craft/SKILL.md) | Make it real | Does the interface respond well to a person? | Block, Fix, Refine, Keep or Unverified | Draft |
| [memory-integrity](skills/memory-integrity/SKILL.md) | Make it real | Can the system trust and use what it remembers? | Use, Confirm or Withhold per item; Block, Fix, Unverified or Pass for a system | Draft |
| [product-verification](skills/product-verification/SKILL.md) | Prove it works | Does the build do what was agreed? | Pass, Fail or Not verified | Draft |
| [outcome-evaluation](skills/outcome-evaluation/SKILL.md) | Prove it works | Did it help customers and the business? | Scale, Iterate, Test, Defer or Stop | Draft |

## How they fit together

Every skill follows the same shape, so they read as one set:

1. **Pick the depth.** A decision tree first decides whether the skill applies at all, and whether the job needs a quick answer or a full review.
2. **Sort the evidence.** Every claim goes into one of four bins: Observed, Inferred, Assumed or Unknown. No skill invents a number the user didn't supply.
3. **Walk the call tree.** The first matching branch decides the call. Each rule carries a "Why:" so the agent can extend it to cases the skill doesn't name.
4. **Recommend, don't decide.** The output names the call, the confidence, and what evidence would change it. The decision owner makes the call.

Each skill owns one responsibility and hands off the rest instead of repeating it:

- **product-judgement** decides whether to build. Whether a task should be automated goes to **human-agency**, and reading results goes to **outcome-evaluation**.
- **human-agency** sets the policy: what the AI may own, what needs consent, and which kinds of proactive message may exist. **agent-behaviour** applies it moment to moment: whether a message fires now, when to ask, and how to report a tool call that failed or timed out.
- **memory-integrity** decides that a remembered item needs confirming. **agent-behaviour** decides how to ask.
- **interaction-craft** owns the states, motion and accessibility of whatever the other skills specify.
- **product-verification** checks the build against its acceptance criteria. **outcome-evaluation** checks whether the shipped change helped, and its evidence goes back into **product-judgement** for the next decision.

## Workflows

The skills work best in sequence, so each verdict feeds the next. `rstack-mode` picks one of six playbooks, writes its steps onto a todo list, and runs them, stopping when a step's verdict says stop. Ask for one by name ("rstack this", or `/rstack:rstack-mode build something new for…`), or let the router pick.

The task selects the playbook. The [Learn, Land or Refine stage](skills/rstack-mode/stages.md) sets the evidence needed for the next decision.

| Playbook | Use when | Steps |
| --- | --- | --- |
| [Build something new](skills/rstack-mode/playbooks/build-something-new.md) | A new piece of product, from idea to proof | product-judgement → human-agency → interaction-craft → product-verification → outcome-evaluation |
| [Should we build this](skills/rstack-mode/playbooks/should-we-build.md) | An idea needs a call before any code | product-judgement → human-agency → outcome-evaluation |
| [Design an AI feature](skills/rstack-mode/playbooks/ai-feature.md) | An AI will act, suggest or interrupt | human-agency → agent-behaviour → interaction-craft → product-verification |
| [Add memory](skills/rstack-mode/playbooks/add-memory.md) | The product will remember or retrieve | human-agency → memory-integrity → agent-behaviour → product-verification |
| [Ready to ship](skills/rstack-mode/playbooks/ready-to-ship.md) | Someone says it's done | product-verification → interaction-craft → outcome-evaluation |
| [Did it work](skills/rstack-mode/playbooks/did-it-work.md) | Results are in | outcome-evaluation → product-judgement |

### Build something new, step by step

Run them in this order. The prompts are about a "smart reminders" feature; change them to your own.

1. **Decide if it's worth building** · `product-judgement`
   `/rstack:product-judgement should we build smart reminders that nudge people to finish a half-written story?`
   You get Build, Test, Defer or Stop. On Stop or Defer, the playbook stops here.
2. **Decide what the person keeps** · `human-agency`
   `/rstack:human-agency for smart reminders, what should be automated, assisted or left to the person?`
   You get Automate, Assist or Keep human per task, and the controls the person keeps.
3. **Specify how it responds** · `interaction-craft`
   `/rstack:interaction-craft specify the reminder states: empty, scheduled, snoozed, dismissed, failed to send`
   You get every state, with motion, keyboard and touch, and the checks that prove them. Build against these.
4. **Check it does what was agreed** · `product-verification`, run by the `verifier` subagent
   `/rstack:product-verification verify the reminders build against the criteria from steps 2 and 3`
   You get Pass, Fail or Not verified per criterion, from an agent that didn't build it. On Fail, fix and re-run.
5. **Plan how you'll know it helped** · `outcome-evaluation`
   `/rstack:outcome-evaluation plan how we'll know smart reminders helped, and what result would make us stop`
   You get a metric, a comparison and a decision rule, written before the results come in.

What you end up with: a recorded decision to build, a clear line on what the person controls, every state specified before it was built, a build checked by someone other than its builder, and a stop rule agreed in advance.

### Also in the plugin

- `rstack-help` tells you which skill or playbook fits what you're doing.
- `verifier` is a subagent that runs `product-verification` in a fresh context.
- [principles.md](skills/rstack-mode/principles.md) holds the eleven rules every skill and playbook follows.

## Also in this marketplace: estack

[estack](plugins/estack/README.md) is a second plugin. It turns Emil Kowalski's design engineering workflows from [aiforui.dev](https://aiforui.dev) into six loops that run over his skills: `screen-loop`, `build-new-loop`, `mobile-loop`, `polish-loop`, `system-loop` and `tool-loop`. It bundles none of his skills, so you install those separately. Install estack with `/plugin install estack@richardsimms`. Like rstack, it's a draft.

## Install

### Claude Code plugin

The repository is its own plugin marketplace. In Claude Code, add it, then install the plugin:

```
/plugin marketplace add richardsimms/skills
/plugin install rstack@richardsimms
```

On Claude Code 2.1.275 or later, one line does both:

```
/plugin install rstack --marketplace richardsimms/skills
```

The skills then load as `rstack:<skill>`, for example `/rstack:product-judgement`, and the router as `/rstack:rstack-mode`. Claude picks one up when your question matches its description, or you can name it. Run `/plugin marketplace update richardsimms` to pick up new versions.

The plugin was called `product-builder` before version 0.2.0. If you installed it under that name, run `/plugin uninstall product-builder@richardsimms`, then install `rstack`.

### Any agent, with the skills CLI

```
npx skills add richardsimms/skills --skill '*'
```

Install one skill with `--skill <name>`, for example `--skill product-judgement`.

### By hand

Each skill directory holds a `SKILL.md` with name and description front matter, a `references/` folder with worked examples and a record template, and a matching `evals/<name>/` folder with test cases. For an agent that supports this format, copy the whole skill directory into its skills location, then call the skill by name or ask a question it covers.

## Status

All seven skills, the router and the playbooks are drafts. Product judgement has one exploratory evaluation run ([results](evals/product-judgement/results-2026-11-30.md)). All seven were also checked against a product management knowledge base ([knowledge check](evals/knowledge-check-2026-11-30.md)); that checks the rules, not how the skills perform. The other six skills and the router have evaluation cases that haven't been run yet. No skill is labelled validated until it has been compared with an unassisted baseline and the results are recorded.

## Contributing

Start with a decision the agent routinely gets wrong. Add a concrete example and a measurable evaluation before expanding instructions. See [authoring guidance](CONTRIBUTING.md).

## Licence

[MIT](LICENSE).
