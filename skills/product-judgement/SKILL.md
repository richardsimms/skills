---
name: product-judgement
description: Frame product problems, challenge assumptions, compare alternatives and recommend whether to build, test, defer or stop. Use when exploring or prioritising a feature, reviewing a product proposal, resolving a product trade-off, or deciding whether to continue an existing initiative.
---

# Product judgement

**Is this worth building?**

The cost of creating software is falling. The cost of consuming, maintaining and supporting it is not. Treat a proposal as a hypothesis, not a commitment to build. Help the decision owner make an informed choice; do not substitute your preferences for theirs.

## Non-negotiables

- No solution without a clearly framed problem.
- Distinguish observed evidence, inference, assumptions and unknowns. Do not invent research, metrics or stakeholder views.
- Consider doing nothing and improving or removing existing behaviour before adding a feature.
- Account for customer attention, human agency, commercial value, feasibility, risk and ongoing cost, not just build effort.
- Choose the cheapest credible way to reduce important uncertainty. A prototype may be the right next step, but it is not evidence of demand or permission to ship.
- Define what would change the decision and what success or failure would look like.
- Do not implement, publish or commit to a product decision merely because this skill was invoked.

## When not to use

Skip for straightforward implementation, bug fixes, formatting, or technical choices with no material product trade-off, unless the user requests product review. Do not turn a small reversible decision into a workshop. If a decision is already made, respect it; flag only material new evidence or a consequential unresolved risk.

## Workflow

### 1. Establish the decision

Identify the affected person or segment, their goal, the current behaviour and the decision to be made. Inspect available briefs, research, product behaviour, metrics and constraints before requesting information. Use tools only when authorised and relevant.

Ask a focused question only when the answer materially changes the recommendation and cannot be found in the context. If the user wants a rapid review, proceed with explicit assumptions instead. State who owns the decision; if unknown, say so.

Frame the problem independently of the proposed solution: who struggles, in what context, with what consequence, and why it matters. If the problem is unproven, say so.

### 2. Separate evidence from belief

Summarise what is known and its source, date or scope when available. Distinguish direct observations from interpretation. Identify contradictory signals, gaps and the assumptions that would invalidate the proposal. Rank assumptions by consequence and uncertainty, not by how easily they can be tested.

Never infer adoption, satisfaction or causal impact from technical feasibility. Never treat a stakeholder request as proof of customer demand.

### 3. Compare meaningful alternatives

Compare the proposal against the current state (including doing nothing) and at least one genuinely different approach for material decisions. Consider removing friction, simplifying an existing journey or changing a policy before proposing a new interface. Use proportional detail for smaller decisions.

Assess each alternative against:
- Customer outcome and affected segment.
- Business outcome and opportunity cost.
- Attention, accessibility, consent and human agency where relevant.
- Feasibility, dependencies, operational and maintenance costs.
- Risk, reversibility and the quality of supporting evidence.

State the most important trade-off and why rejected options are weaker. Use qualitative ratings only when they aid comparison; do not manufacture numeric scores or false precision. Treat hard safety, consent or compliance constraints as constraints, not scores to be offset by value.

### 4. Make a recommendation

Choose one primary disposition:

- **Build** — evidence is sufficient for the proposed scope; specify guardrails and remaining risks.
- **Test** — a material assumption remains; recommend the smallest credible experiment or prototype that resolves it.
- **Defer** — value may exist, but a dependency, constraint or higher priority prevents progress; state the reopening condition.
- **Stop** — evidence, risk or opportunity cost makes the proposal unjustified; explain why and what would reverse that judgement.

Separate recommendation from authorisation. Give a reason grounded in evidence, confidence (high, medium or low with rationale), and the strongest counterargument. If there is no uniquely correct answer, state the competing priorities and identify the accountable decision owner.

### 5. Define the next evidence

Identify the riskiest remaining assumption. Specify a next action, owner or owner to confirm, and a checkpoint or decision trigger. Define the intended customer outcome, business outcome and relevant guardrails. When baselines or targets are missing, label them to be established rather than inventing numbers.

For an experiment, define what evidence supports proceeding, iterating or stopping. For a build, specify the behavioural acceptance criteria to be elaborated with the implementation team. Distinguish implementation verification from outcome evaluation.

## Output

Return a concise decision record. Use the [decision record template](references/decision-record.md) for consequential decisions; compress it for lightweight reviews. Always include:

- Decision and problem.
- Evidence, assumptions and material unknowns.
- Meaningful alternatives and trade-offs.
- Recommendation, confidence and rationale.
- Next action and evidence that would change the recommendation.

For examples, see [worked examples](references/examples.md).

## Handoff

For AI autonomy or attention trade-offs, hand off to human-agency; for system behaviour, agent-behaviour; for implementation, the appropriate engineering or interaction skill; for verification, product-verification; for impact, outcome-evaluation. Do not require those skills to be installed or assume they exist. If a handoff is unavailable, include the unresolved requirement in the decision record.

## Final check

Before responding, check that the problem is not merely the proposed solution rewritten, alternatives are meaningfully different, evidence is separated from belief, the recommendation follows from the trade-offs, and the next action can change the decision.
