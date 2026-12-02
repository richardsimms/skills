# Authoring skills

Each skill owns a distinct product responsibility. Prefer decision rules and evidence over generic advice or lengthy checklists.

## Structure

- `skills/<name>/SKILL.md`: concise activation description, workflow, decision rules, output and boundaries.
- `skills/<name>/references/`: optional examples and reusable templates, loaded only when useful.
- `evals/<name>/cases.json`: synthetic or publishable tasks and observable expectations.
- `evals/<name>/README.md`: evaluation instructions, rubric and status.

Use lowercase hyphenated names matching the directory. Include YAML front matter with name and description. Keep instructions portable and avoid dependencies on specific agents or private systems. Planned skills have README outlines only until an executable draft exists.

## Plugin packaging

The repository is also a Claude Code plugin (`rstack`) and its own marketplace (`richardsimms`), defined in `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`. The plugin picks up every folder under `skills/`, and every file under `agents/`, so a new skill or subagent needs no manifest change. A new skill that belongs in a workflow should also be added to the playbook that uses it under `skills/rstack-mode/playbooks/`, and to the tables in `rstack-mode` and `rstack-help`. When a release changes the skills, bump `version` in both files to the same value, because Claude Code only offers an update when the version changes. Check with `claude plugin validate . --strict` before merging.

## Quality gates

1. Explain when the skill should and should not activate.
2. Make the expected artefact and failure conditions explicit.
3. Prefer real evidence, mark assumptions and never invent results.
4. Include realistic positive and negative trigger cases.
5. Compare with an unassisted baseline using the same model, context and tools; record failures and regressions.
6. Do not label a skill validated until evaluation evidence is recorded. Never publish confidential product or customer information.

## Status

Planned = outline only. Draft = usable instructions, not validated. Validated = documented evaluation results against a baseline with known limitations.
