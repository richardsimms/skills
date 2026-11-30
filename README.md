# Skills for product builders

**Build better products, not just more software.**

Agent skills for product judgement, intentional AI behaviour and evidence-based development. Built around three principles: decide well, make it real, prove it works.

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

## Install

### Claude Code plugin

The repository is its own plugin marketplace. In Claude Code, add it, then install the plugin:

```
/plugin marketplace add richardsimms/skills
/plugin install product-builder@richardsimms
```

On Claude Code 2.1.275 or later, one line does both:

```
/plugin install product-builder --marketplace richardsimms/skills
```

The seven skills then load as `product-builder:<skill>`, for example `product-builder:product-judgement`. Claude picks one up when your question matches its description, or you can name it. Run `/plugin marketplace update richardsimms` to pick up new versions.

### Any agent, with the skills CLI

```
npx skills add richardsimms/skills --skill '*'
```

Install one skill with `--skill <name>`, for example `--skill product-judgement`.

### By hand

Each skill directory holds a `SKILL.md` with name and description front matter, a `references/` folder with worked examples and a record template, and a matching `evals/<name>/` folder with test cases. For an agent that supports this format, copy the whole skill directory into its skills location, then call the skill by name or ask a question it covers.

## Status

All seven skills are drafts. Product judgement has one exploratory evaluation run ([results](evals/product-judgement/results-2026-11-30.md)). All seven were also checked against a product management knowledge base ([knowledge check](evals/knowledge-check-2026-11-30.md)); that checks the rules, not how the skills perform. The other six have evaluation cases that haven't been run yet. No skill is labelled validated until it has been compared with an unassisted baseline and the results are recorded.

## Contributing

Start with a decision the agent routinely gets wrong. Add a concrete example and a measurable evaluation before expanding instructions. See [authoring guidance](CONTRIBUTING.md).

## Licence

[MIT](LICENSE).
