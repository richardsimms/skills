# estack

Emil Kowalski's workflows from [aiforui.dev](https://aiforui.dev), as loops that run over the Emil skills you already have installed. Each loop is a skill: it calls Emil's skills in his order, pauses where his skills hand you a decision, and ends with a report.

| Loop | Source | Sequence |
| --- | --- | --- |
| `screen-loop` | Course: "How to build with aiforui skills" | decide (`emil-prototype`, if undecided) → one material skill → `emil-ui-polish` (+ `emil-animations`) → `emil-ui-review` ↺, then `emil-prep-for-prod` once across the app |
| `build-new-loop` | Public: Build Something New | `prototype` → `animate` → `break-ui` → `review-animations` → `learn-taste` |
| `mobile-loop` | Public: Build for Mobile | `pick-ui-library` → `gestures` → `mobile-native` → `animation-performance` |
| `polish-loop` | Public: Polish Your Product | `break-ui` → `fix-layout-shift` → `mobile-native` → `review-animations` (with Lapse) → `emil-design-eng` |
| `system-loop` | Course: "Defining a system" | probe with a one-sentence screen → read mistakes as gaps → fix tokens, types or docs → re-probe |
| `tool-loop` | Course: "Build a tool to build the tool" | detect the prompt loop → `emil-build-a-tool` / `emil-get-creative` / `emil-prototype` → harvest → check. A `review` mode builds inspectors that check work. |

## Install

estack lives in the `richardsimms` marketplace, alongside rstack:

```
/plugin marketplace add richardsimms/skills
/plugin install estack@richardsimms
```

Install it as a plugin, not skill by skill: every loop reads the rules in `shared/`, which only come with the whole plugin. Then install the Emil skills the loops run (see "Two libraries" below).

## Usage

Invoke one as `/estack:<loop> <target>`. `tool-loop` and `polish-loop` also trigger on their own when what you say matches them.

## Which loop

```
Starting something?
├── A whole screen → screen-loop
├── One component or piece of UI → build-new-loop
├── Touch interactions for phones → mobile-loop
Something exists?
├── Polish the app before people see it → polish-loop
├── The agent keeps missing a target → tool-loop
├── The agent keeps making the same mistakes in your codebase → system-loop
└── Launching this week → just run emil-prep-for-prod
```

## Two libraries

Emil publishes two sets of skills, and the loops use both:

- **The course:** `emil-` prefixed, paid. Install from your aiforui.dev course page. Used by `screen-loop`, `system-loop` and `tool-loop`.
- **The public library:** mostly unprefixed, MIT-licensed. Install with `npx skills@latest add emilkowalski/skills`, or as the `emil` plugin from github.com/emilkowalski/skills. Used by `build-new-loop`, `mobile-loop` and `polish-loop`.

Some skills exist in both libraries with different content, such as `mobile-native` and `emil-mobile-native`. Each loop looks for the exact name its workflow uses first.

estack contains none of Emil's skills, so course updates take effect without rebuilding estack, nothing triggers twice, and estack is safe to share.

## Shared rules

- **`shared/locating-skills.md`:** how the loops find installed skills. Skills the model can call load normally. Slash-only skills are read from the project's or your home folder's `.claude/skills` or `.agents/skills`, or from installed plugins. A project copy wins, so a repo can pin a team fork. Each run starts with a `Using:` line.
- **`shared/gap-notes.md`:** where gap notes go (`~/.claude/estack/gaps/`) and their format, for requests no installed skill covers.
- **`shared/gap-themes.md`:** themes, the 10/10 example format and the statuses the gap loop skills share.
- **`shared/running-loops.md`:** how every loop runs:
  - One skill at a time, each given a concrete target.
  - **Checkpoints:** a loop pauses where Emil's skills deliberately hand you the call, such as picking a prototype, flipping break-ui's worst-case toggle, or approving learn-taste rules. It never decides those for you.
  - Out-of-lane problems get assigned to the right skill, not fixed on the spot.
  - One change set per step, and a look in the browser between steps.
  - **Verification at the end:** 375 to 1440px widths, touch emulation, slow 3G and an interrupted load, with before and after screenshots of every fix.

## When no skill fits

If no installed skill covers a request, every loop still does the work, then writes a gap note to `~/.claude/estack/gaps/`, the same folder whichever project it runs in, in the format in [`shared/gap-notes.md`](shared/gap-notes.md). Loops never create or edit a skill themselves: skills only change through the gap loop below.

## The gap loop

Three skills turn gap notes into skills, with the user making the calls between them. Themes, examples and statuses are in [`shared/gap-themes.md`](shared/gap-themes.md).

| Step | Who | Run | What happens |
| --- | --- | --- | --- |
| 1. Triage, weekly | Agent suggests, you pick | `/estack:gap-triage` | Groups open notes into themes by the missing decision, suggests the one or two worth fixing, and marks the picks as waiting on your examples |
| 2. 10/10 examples | You | none | You put reference examples in `~/.claude/estack/gaps/themes/<theme>/examples/`, each with the decisions that make it right |
| 3. Draft the skill | Agent | `/estack:gap-draft <theme>` | Works back from your examples to a new or changed skill, adds eval cases, and opens a PR. Never merges |
| 4. Prove it | Agent, you check | `/estack:gap-prove <theme>` | Reruns each original ask with the draft, compares it with the old output and your examples, and records verdicts on the PR and notes. A note closes only when the output is clearly better |

You merge the PR when the proof convinces you.

Run `/estack:tool-loop check` to see which skills each loop will find, and where.

## Status

Draft. The loops follow Emil's published sequences, but none has been evaluated against an unassisted baseline yet, and there are no eval cases. By this repo's [quality gates](../../CONTRIBUTING.md), that keeps them at Draft.

## Credit

The workflows, and every skill the loops run, are Emil Kowalski's, from [aiforui.dev](https://aiforui.dev) and [emilkowalski/skills](https://github.com/emilkowalski/skills). estack only sequences them.
