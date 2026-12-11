---
name: tool-loop
description: "Spots the prompt loop on visual and UI work and breaks it: stops re-prompting for the artifact, uses the installed emil-ask-emil as the router to pick the skill that builds the tool (emil-build-a-tool, emil-get-creative or emil-prototype) and the one material skill the tool's render logic needs, and after harvest runs the harvested code through review. Use when an artifact has missed twice, when the user says \"closer, but not quite\", \"not quite\", \"almost\", \"try again\", \"make me a few variants\", \"none of these are it\", \"it's still off\", \"build me a tool for this\", or shares a reference (screenshot, Figma frame, another app's output) that attempts keep failing to match. Also use for \"harvest\", \"this one's the keeper\" or \"ship the saved config\" after a lab tool was built, for \"build me a tool that checks…\", \"an inspector for…\" or \"I keep checking X by eye\" (review tools that check work instead of making it), and for \"/tool-loop check\" to see which emil skills are installed."
---

# Tool Loop

The user wants an artifact, and prompting for it directly isn't converging. Every extra attempt costs another round trip, comes back "close", and leaves the user steering only by rewording the prompt. Building the artifact well is not the hard part. The hard part is noticing the moment to stop and knowing which tool to ask for. This skill does both, then hands the work to the skill that owns it.

## Locate the skills before using them

This plugin bundles none of the `emil-*` skills. **Read `../../shared/locating-skills.md`** (relative to this skill's base directory; the same file as `${CLAUDE_PLUGIN_ROOT}/shared/locating-skills.md`) and find every skill this run needs with its rules, once, at the start. If that file isn't there, this skill was copied without the rest of the estack plugin. Stop and tell the user to install it with `/plugin install estack@richardsimms`. It also sets out the `Using:` line and what to say when a skill is missing.

### When a skill isn't installed

After the one-line notice that the locating rules require:

| Missing | Do this |
| --- | --- |
| `emil-ask-emil` | Route with the Step 2 tree only and say routing is running without Ask Emil. Pick no material skill, because the tree doesn't cover materials and guessing one would pass a guess off as the author's routing. |
| `emil-build-a-tool`, or whichever loop skill Step 2 picked | **Stop.** It holds the diagnosis and build rules this loop exists to run, and a tool built without them is the generic playground those rules prevent. |
| The material skill | Build without it and say the render logic isn't held to that skill's rules. |
| One of the Step 5 checks | Skip it, say so, and run the rest. |
| `emil-interaction-details` (Ask Emil names it) | Use `emil-animations` for curve, duration or spring only. Say plainly that delays, thresholds, drag tension and velocity aren't covered. |
| `emil-learn-taste` | Write the user's corrections into the harvest note from Step 5. |
| `emil-package-my-work` | Don't stand in for it. Answer normally. |

## The router: emil-ask-emil

**Read `emil-ask-emil` before Step 2, every run.** Every choice of skill in this loop goes through it: its two routing questions (phase, then material), its Overlaps table and its Stacking sequences. Don't route from memory or from the skill descriptions. Ask Emil is the author's own map of which skill owns what, and because it's the installed copy, routing stays current when the course updates. This file only adds the loop-specific rules on top: when to stop prompting, the two-skill limit while building, and the order of checks after harvest.

Load **no more than two craft skills at a time**: the loop skill plus one material skill. With four craft bars in view, the agent's attention spreads across all of them and it applies none of them properly. `emil-ask-emil` doesn't count toward the two, because it's a router and sets no craft bar of its own.

## Step 1 — Detect the loop

The loop is on when any of these are true:

- This would be the second attempt at the same artifact.
- The user's reply to an attempt is "closer", "not quite", "almost", "still off", "try again", or a request for variants.
- A reference is on screen and the last output doesn't match it.
- The user asked for a tool outright.

When the loop is on, say so in one line, e.g. *"This is the prompt loop. Another attempt is just another spin, so I'll build the tool that makes it instead."* Then go to Step 2. **Never** quietly retry the same request in different words: the user can already see the target, so the loop itself is the evidence that it needs a tool.

When the loop is off and one or two direct attempts would land the artifact, route with `emil-ask-emil` to the one or two skills it names, build the artifact directly, and stop here. A tool with nothing to decide is overhead.

## Step 2 — Route to the loop skill

The loop is on, so Ask Emil's first question is already answered: you're in its **Decide** phase, or at `emil-build-a-tool` or `emil-product-thinking` in its **Standalone** group. Pick among them like this:

```
Is the job to check existing work, not to make something?
├── Yes → the "Review tools" section below
└── No
    Is the real question whether to build this at all?
    ├── Yes → emil-product-thinking, then come back if the idea holds
    └── No
        Can the user point at, or precisely describe, the exact output?
        (a reference image, a Figma frame, another app's output, a spec)
        ├── Yes → emil-build-a-tool
        └── No
            ├── Product UI with a few nameable directions ("modal or popover?")
            │   → emil-prototype
            └── Only a vibe, mood words, "I'm stuck", "something like…"
                → emil-get-creative
```

Why the split: `emil-build-a-tool` dials a tool in toward a target that already exists. `emil-get-creative` researches a target into existence first. `emil-prototype` compares discrete directions. Pointing a matching tool at a vibe produces a generic playground, and researching a target the user already has wastes the research.

## Step 3 — Pick the one material skill the tool needs

A tool rebuilds a process, and its render function has to encode that process correctly. When the process belongs to a material, load the skill that holds its rules alongside the loop skill. To find it, put Ask Emil's second question ("What is the thing?") to **what the tool renders or exports**, not to the tool's own interface:

- Only take an answer from Ask Emil's **Start here** and **Build** groups, or `emil-animations`. The other groups judge finished work, and the tool is scaffolding.
- When two skills both fit, settle it with the question in Ask Emil's Overlaps table. Don't load both.
- When the tool reproduces a known technique (dithering, ripped paper, halftone), load no material skill. The technique named in the loop skill's "What knows the process?" step is the source.
- When nothing fits, load nothing.

Name the choice in the loop skill's pitch as one extra line: **Supporting skill:** `<name>`, because `<reason>`. Pick at most one, because of the two-skill limit above.

**Controls.** When the tool has a control panel, also read `CONTROLS.md` from the `emil-prototype` skill's folder for how to implement it: controls write to CSS variables rather than React state, every value is visible and copyable, and anything that moves gets a speed multiplier. If that file isn't there, build the panel from the loop skill's rules alone. Wherever the two disagree, the loop skill wins. In particular, **Save writes a JSON file in the project**, not only the clipboard, because production imports that file and saving *is* shipping the decision.

## Step 4 — Diagnose, pitch, build, hand off

Follow the loop skill's phases in order. Never skip its diagnosis, because a tool earns its place by targeting the exact reason the direct path fails.

- Give the `Using:` line, then the pitch in the loop skill's exact shape (the gap, the tool, the controls, the export) plus the Supporting skill line. If the user is present, give them a beat to redirect; if they've already said go, build straight away.
- Build on an isolated route (`/lab/<slug>` or the project's equivalent).
- Hand off in two lines, the URL and the verbs, and **stop**. Don't run review skills on the lab tool. It's scaffolding, and reviewing scaffolding wastes the pass.

## Step 5 — Harvest, then check

Harvest starts when the user picks a keeper ("harvest", "this one", "ship it").

1. Run the loop skill's Harvest phase: read the saved config file and never copy values by eye from the panel. Then wire the export and the cleaned-up render logic into the real artifact. Leave the lab route in place.
2. Check the **production diff only**, never the lab route. This applies Ask Emil's Check group and its "never in parallel" stacking rule to code that started life as scaffolding, so run these one after another:
   1. `emil-unslop-code`, on the promoted render logic. It was written fast as scaffolding and has now become production code.
   2. `emil-ui-review`, on the diff. It reports and doesn't fix, so show the ranked findings and fix only the ones the user accepts.
   3. `emil-touch-and-accessibility`, but only if people can interact with the artifact (click, drag, punch, hover). Treat it as a floor, not a refinement: if it fails, the artifact ships broken for someone.
3. Note the lab route, the saved-config path, and which controls actually moved, wherever the project keeps notes (otherwise a `README.md` next to the lab route). The next asset in the same visual language goes through the same tool, and this note is how it gets found.

`emil-prep-for-prod` is not part of this loop. It sweeps a whole app before launch; run it only when the user is shipping the app, not a single artifact.

## Review tools — the other half

Everything above builds tools that *make* things. Emil's "Reviewing your work" lesson is the other half: tools that *check* things. Code has linters, type checkers and tests, but design review is still done by eye. Lapse is one of these review tools for motion, and the same idea works for any rule that can be checked mechanically.

Take this branch when the user wants to **check** existing work rather than produce an artifact: *"I keep getting nested radii wrong"*, *"I always tab through the page to check focus order"*, *"review the spacing on this preview URL"*.

1. **Is it worth a tool?** Build one only when all three hold. Emil warns about spending more time setting up tools than doing the work, so if any fails, say the skill alone covers it and stop.
   - The check has a rule or formula, e.g. inner radius = outer radius − inset. Without a formula there's nothing for the tool to test, and a taste call stays a skill's job.
   - The user does this check often, or on work they can't easily run a skill on, such as someone else's preview URL.
   - Seeing it on the page beats reading it in a review, e.g. a focus path drawn over the page versus a list of tab stops.
2. **Find the rule's owner.** Take the rule from the skill that owns it, via `emil-ask-emil`: nested radii → `emil-surfaces`, focus order and tap targets → `emil-touch-and-accessibility`, type scale and measure → `emil-typography`, contrast → `emil-color`. The tool enforces the skill's rule. It never invents its own.
3. **Pitch it in four lines:**
   - **The rule:** stated as a check, with its source skill.
   - **The overlay:** what hovering or tapping shows, actual against expected.
   - **The scan:** the button that checks the whole page.
   - **The report:** what the copy button puts on the clipboard.
4. **Build it as a mountable inspector**, not a `/lab` route, so it runs on the real pages:
   - A dev-only component, or a script that can be mounted on any page.
   - An **Inspect** toggle. While it's on, hovering or tapping an element shows actual against expected.
   - A **Scan page** button that checks every match on the page and marks each failure in place.
   - A **Copy report** button that produces markdown an agent can act on: element selector, actual, expected, and the fix. A report that can go straight back to an agent closes the loop without anyone describing the problem.
   - Mount it in development only, and never in a production bundle.
5. **Hand off in two lines** (where it's mounted, and the verbs) and stop.

## Invocation variants

| Invocation | Behaviour |
| --- | --- |
| `<the thing you're stuck on>` | Steps 1–4: detect → route → pitch → build → hand off |
| `check` | Locate every skill this file names and list where each was found, or that it's missing, plus any duplicates that were skipped. Build nothing. |
| `route` | Steps 1–3 only: route with Ask Emil, name the loop skill and the supporting skill, each with a one-line reason, and build nothing |
| `diagnose` | Route, then the loop skill's diagnose and pitch phases only |
| `harvest` / `harvest <path/to/config.json>` | Step 5 |
| `more knobs` / `export as <format>` | Pass straight through to the loop skill's matching variant |
| `review <the check>` | The review-tools branch: worth-it test, rule owner, pitch, mountable inspector |

## When this doesn't apply

This loop covers artifacts you judge by eye: visuals, motion, interface pieces. It doesn't cover backend logic, data fetching, state or build tooling. Say no skill applies and answer normally, because a tool for a problem with no taste decisions is a detour that looks like progress.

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
