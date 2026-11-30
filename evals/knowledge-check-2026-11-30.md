# Knowledge check against Lenny's archive, 2026-11-30

The seven skills were checked against Lenny Rachitsky's newsletter and podcast archive. This is a check of the rules against practitioner knowledge. It is not an evaluation run: no skill was run against a baseline, so none of this moves a skill from Draft.

## Summary

| Skill | Archive coverage | Verdict |
| --- | --- | --- |
| product-judgement | Strong | Supported; reversibility test tightened |
| outcome-evaluation | Strong | Supported; two rules added |
| human-agency | Medium | Supported; one rule added |
| memory-integrity | Thin (RAG only) | Supported; one rule added |
| product-verification | Medium | Supported; no change |
| interaction-craft | Thin | One tension noted; no change |
| agent-behaviour | Thin | Nothing to check against; no change |

## What the archive supports

- **Test the riskiest assumption, separate problem from solution** (product-judgement). Teresa Torres treats assumption testing as the start of delivery and splits discovery into learning about the opportunity space versus testing solutions. Maya Prohovnik: a list of feature requests prioritises differently from feeling the problem yourself. This backs the rule that a solution request is Observed for the problem, Inferred for the solution.
- **Guardrails, not one metric** (outcome-evaluation). Lauryn Isford (Airtable): an onboarding team that lifts its metric while revenue drops needs a guardrail. Ronny Kohavi reports results on the key metric plus guardrail metrics.
- **Sample-ratio mismatch and scepticism of wins** (outcome-evaluation). Kohavi calls sample-ratio mismatch the most common sign of an invalid experiment, and says to expect about 80% of bold ideas to fail. The skill already listed sample-ratio mismatch; it now also checks a surprisingly large win before believing it.
- **Model judges must be checked against human labels** (outcome-evaluation, memory-integrity). Hamel Husain and Shreya Shankar: "Can't the AI just eval it? It doesn't work." A judge is trusted only after it is measured against a human-labelled set. Both skills already required this.
- **Remove redundant confirmations, keep protective ones** (human-agency). Nan Yu (Linear) interrupts when you close a brand new issue, but auto-saves an existing draft without asking again. That matches the skill's rule that a confirmation is Protective when it shows something new and Mechanical when it repeats an approval.
- **Start with low autonomy** (human-agency). Kiriti Badam and Aishwarya Reganti: start where impact is minimal and human control is high, then lean into more agency as trust is earned.
- **Self-checks aren't independent** (product-verification). Simon Willison: a passing agent test suite doesn't mean the software is secure. Hamel Husain: many teams say they dogfood but don't, at the level needed. Both back "a self-verified result is never called independent".

## Rules added

- **outcome-evaluation:** AI quality evals start with error analysis on real traces; each check is pass or fail for one failure class, never a 1 to 5 scale; generic scores such as "hallucination" are never the primary metric (Husain and Shankar). A surprisingly large win is checked for a broken measurement before it is read as an effect (Kohavi).
- **memory-integrity:** test retrieval and generation separately, and tell a retrieval fault from a conversational memory fault by asking the same question fresh (Husain and Shankar).
- **human-agency:** widen autonomy in steps, each step needing Observed results from the one before (Badam and Reganti).

## Challenge resolved

**Product-judgement's reversibility test may be too loose.** The tree builds an unproven idea if it "could be switched off within a day with no customer data lost and no money spent". Shreyas Doshi argues most doors that look two-way are one-way for a product team: every shipped feature adds maintenance and support work, and customers come to rely on it. Under that view, "can be switched off" is not the same as "cheap to undo". **Resolved:** Richard chose to tighten it. The reversibility test now also requires that no customer workflow depends on the feature, and the receipt-download example now comes out as Test, not Build.

## Tension noted, no change

**interaction-craft and AI output.** Nick Turley (ChatGPT): with AI, you won't know what to polish until after you ship. That fits the skill for model output, whose qualities emerge in use, but doesn't change its rules for states, keyboard and accessibility, which can be checked before launch.

## Gaps

The archive has little on agent behaviour (when to ask, act or stay quiet), memory provenance and deletion, or accessibility standards. Those rules rest on the skills' own reasoning and on standards like WCAG, not on this source.
