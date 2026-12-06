# Running a loop

Every estack loop chains Emil's skills in a fixed order. These rules apply to all of them. Where a loop's own SKILL.md says otherwise, the loop wins.

## One skill at a time

Load only the current step's skill and put the previous one aside. Every skill is a bar the agent holds the work to, and with several in view at once none of them gets applied properly. Emil's own rule is one or two skills per run, in sequence.

## Give every skill a concrete target

Many of Emil's skills open with a fixed "Initial Response" when invoked with no specific question. Always invoke a step's skill with the exact target and what's wrong with it, e.g. *"break-ui: the member row in /settings/team"*, never with the bare skill name. Name the problem precisely, too: *"the long domain wraps and the counts don't line up"*, not *"make it better"*. A precise complaint is what lets a skill pick the right rule.

## Checkpoints: where the loop stops for the user

Some skills end by stopping for the user on purpose. Pause the loop at that point, say what you're waiting for in one line, and resume from the same step when the user answers.

| Skill | It stops for | Running the loop counts as the user's request for… |
| --- | --- | --- |
| `prototype` / `emil-prototype` | The user to pick a variant | Nothing. Never pick for them. Promote only the one they choose. |
| `break-ui` | The user to flip the Demo data / Worst case toggle and look | Fixing what its report lists under "What broke". Items under "Decisions for you" wait for the user. |
| `learn-taste` / `emil-learn-taste` | Approval of the proposed rules | Nothing. Write only the rules the user approves. |
| `review-animations` | Nothing; it ends with Block or Approve | Fixing what it blocks on, then re-reviewing once |
| `emil-ui-review` | Nothing; it ends with a verdict | Fixing its findings, by the skill each finding names |
| `emil-prep-for-prod` | Nothing; it ends with Ship or Not yet | Its own fixes. Its "Needs a device" and "Needs a human" lists go to the user. |

The loop is a request to run the steps. It's never a stand-in for a decision a skill deliberately hands to the user, because those are the taste calls that make the work the user's own.

When the user has said they're away, and a step reaches a checkpoint: do everything up to the checkpoint, leave the choice set up and waiting (the picker or toggle running, the proposed rules listed), then go on to steps that don't depend on that choice. If every remaining step depends on it, stop. Say where it stopped in the report.

## Stay in the step's lane

When a step turns up a problem outside its lane (a contrast failure during an animation pass, say), don't fix it in that step. Note it and name the skill that owns it, asking `emil-ask-emil` (or the public `ask-emil`) when unsure. A fix made under the wrong skill's rules is a guess that looks like a decision.

## Keep each step's changes separate

Keep one change set per step, with one commit per step if the user has asked for commits, so a single pass can be reverted without losing the others.

## Look between steps

Emil's rule is to look at the screen between runs. When a browser tool is available, load the affected route after each step and check that the change did what the step claimed. When the check needs a real phone or a person's eye, put it on the "needs a device or a person" list rather than claiming it passed.

## Verify like the automated polish loop

When a loop's final step is done and a browser tool is available, test the routes in scope:

- At widths **375, 768, 1024, 1280 and 1440px**. 1024–1279 is where install commands and toolbars wrap.
- With **touch emulation** on.
- On a **throttled connection** (slow 3G) with the cache disabled.
- Through an **interrupted load**: block one JS chunk and check that the page doesn't fall over to a bare error.

Fix what breaks. Save a before and an after screenshot for every fix, next to the report or wherever the project keeps such things, and list them in the report. This is the loop Emil ran before launching the aiforui skills pages. It found copy buttons failing silently, examples taller than a phone screen, and spinners that never stopped.

## Report

End every loop with one short block: the scope, one line per step (what was fixed, what was listed, what was skipped and why), the checkpoints still waiting, the out-of-lane findings with their owning skill, and the "needs a device or a person" list. Keep it to the facts: the user can open the screenshots and the diff for detail.
