---
name: system-loop
description: "Runs the iterate-on-the-system loop from Emil Kowalski's \"Defining a system\" lesson: has an agent build a real screen from a one-sentence prompt using the project's own components, reads each mistake as a gap in the design system (tokens, component types or docs), fixes the system instead of the screen, and re-probes until a screen comes back clean. Uses emil-design-system-docs, emil-component-design and emil-color. Use when the user says \"test our design system\", \"why does the agent keep hardcoding colors / inventing variants / picking the wrong component\", \"make our system agent-ready\", \"run the system loop\", or wants a DESIGN.md that actually works."
---

# System Loop

An agent that builds bad UI in a codebase usually isn't bad at design. It has nothing good to pick from. Every visual decision that isn't written down as code or text doesn't exist for the agent, so it guesses, and guesses look like decisions. The instinct is to correct the output: *"use the Select here"*. That fixes one screen. Fixing whatever let the agent get it wrong fixes every screen after it.

A system an agent can follow has three layers:

- **Tokens**, named for their role (`--text-danger`), not their look (`--red-500`). To a language model, the names are the design system.
- **Components** with a finite, typed set of choices: variants as unions, so an invented variant fails the build, and no `className` escape hatch to "fix" spacing with.
- **Docs**: per component, when to use it and when to use the alternative, which variant goes where, and one correct and one incorrect example. Models follow examples better than descriptions.

## Before step 1

1. **Locate.** Read `../../shared/locating-skills.md` (relative to this skill's base directory; the same file as `${CLAUDE_PLUGIN_ROOT}/shared/locating-skills.md`) and find `emil-design-system-docs`, `emil-component-design` and `emil-color`. If that file isn't there, this skill was copied without the rest of the estack plugin. Stop and tell the user to install it with `/plugin install estack@richardsimms`. Give the `Using:` line.
2. **Read** `../../shared/running-loops.md` for the checkpoint, lane and report rules.

## Step 1 — Baseline the docs

If the project has no DESIGN.md or component docs, run `emil-design-system-docs` first. It reads the tokens, components and variants that exist and writes docs for them. Probing a system with no docs only tells you the docs are missing, which you already know.

## Step 2 — Probe with a real screen

Ask for a real screen in **one sentence**, naming the project's components and nothing else, e.g. *"Build a dialog for publishing a site's pending changes. Use our existing components."* Pick probes that cover different parts of the system, such as a dialog, a settings form and a data list. Ask the user which screens they build most, and use those.

- **Build the probe without this conversation's context.** When a subagent tool is available, give the one-sentence prompt to a fresh subagent with access to the repo only. This conversation has already seen the system's gaps, so a probe built here would quietly work around them and the gaps would stay hidden.
- Build it on a throwaway route. Nothing imports from it.

## Step 3 — Read every mistake as a hole

Go through the probe line by line. Each mistake points at a gap:

| The mistake | The hole it points at | Fix the system with |
| --- | --- | --- |
| A hardcoded color, size or shadow | Tokens aren't discoverable, or aren't named for their role | Semantic tokens, plus docs that list them. `emil-color` if the palette itself is missing a role, such as no danger text that passes contrast in dark mode. |
| An invented variant (`ghost`, `destructive`) | The types aren't strict enough | A union type so the build fails, and remove `className` escape hatches. `emil-component-design`. |
| The wrong component, or raw HTML where a component exists | The docs don't say when to use which | A "when to use / when not to" section with a correct and an incorrect example. `emil-design-system-docs`. |
| Anything else | Name the gap in one line before fixing it | The skill that owns that layer |

Write the list of gaps down before fixing anything. One mistake can point at two gaps, and fixing as you go hides that.

## Step 4 — Fix the system, never the probe

Apply each fix to the tokens, the types or the docs. **Don't edit the probe screen**: it's evidence, not deliverable. Delete it once its gaps are recorded.

Run one owning skill per gap, in turn. When a fix needs a decision only the user can make (what a token's role is called, whether a variant should exist at all), list it as a checkpoint and move on to the next gap.

## Step 5 — Re-probe

Run the same one-sentence probe again, in a fresh context.

```
Did the gaps from last round come back?
├── Yes → that fix didn't work; go back to step 4 for that gap,
│         and change how the rule is written, not just its wording
└── No
    ├── New mistakes → step 3 with this probe
    └── Clean → next probe from step 2, or stop if all probes are clean
```

Stop after **three rounds per probe**. A gap that survives three fixes is usually a decision the team hasn't made yet, and it belongs with the user.

## Step 6 — Capture the user's corrections (optional)

If the user corrected the agent's taste during the loop (*"no, raised surfaces use a shadow, not a border"*), offer `learn-taste` (public) or `emil-learn-taste` (course) to turn those corrections into rules with reasons. **Checkpoint:** it writes only the rules the user approves.

## Report

Use the report from `running-loops.md`, with one line per gap: `mistake → gap → system fix → gone on re-probe? yes/no`. Add the probes that came back clean and the decisions waiting on the user.

## When a skill isn't installed

| Missing | Do this |
| --- | --- |
| `emil-design-system-docs` | Write the docs to the three-layer shape above by hand, and say so |
| `emil-component-design` | Fix types to the rule above (union variants, no escape hatches) without the skill's API guidance, and say so |
| `emil-color` | Add semantic tokens for the missing roles, but don't invent new color values. List them for the user. |

## When no skill fits
If no installed skill covers this request, still complete the work
using your best judgement. Then write a gap note to
~/.claude/estack/gaps/ named YYYY-MM-DD-short-slug.md, using the format
and rules in `../../shared/gap-notes.md` (relative to this skill's base
directory). That folder is the same whichever project the loop runs in,
so weekly triage sees every note. Be specific in
"What a 10/10 would need": name the missing decision, limit or
reference, not a general quality wish. Don't create or edit a skill
yourself; skills only change through the weekly triage.
