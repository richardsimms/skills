# Authoring skills

Each skill owns a distinct product responsibility. Prefer decision rules and evidence over generic advice or lengthy checklists.

## Structure

- `skills/<name>/SKILL.md`: concise activation description, workflow, decision rules, output and boundaries.
- `skills/<name>/references/`: optional examples and reusable templates, loaded only when useful.
- `evals/<name>/cases.json`: synthetic or publishable tasks and observable expectations.
- `evals/<name>/README.md`: evaluation instructions, rubric and status.

Use lowercase hyphenated names matching the directory. Include YAML front matter with name and description. Keep instructions portable and avoid dependencies on specific agents or private systems. Planned skills have README outlines only until an executable draft exists.

## Quality gates

1. Explain when the skill should and should not activate.
2. Make the expected artefact and failure conditions explicit.
3. Prefer real evidence, mark assumptions and never invent results.
4. Include realistic positive and negative trigger cases.
5. Compare with an unassisted baseline using the same model, context and tools; record failures and regressions.
6. Do not label a skill validated until evaluation evidence is recorded. Never publish confidential product or customer information.

## Status

Planned = outline only. Draft = usable instructions, not validated. Validated = documented evaluation results against a baseline with known limitations.
