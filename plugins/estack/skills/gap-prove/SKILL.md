---
name: gap-prove
description: "Proves or disproves a drafted gap skill: reruns each original gap request from a theme's notes with the drafted skill from its PR, compares the new output with what the loop made before and with the user's 10/10 examples, records the verdicts on the PR and in ~/.claude/estack/gaps/, and closes a gap note only when the output clearly improves. Use when the user says \"prove the skill\", \"does the draft work\", \"rerun the gaps\", \"test the gap skill\" or runs /estack:gap-prove <theme>. Not for drafting the skill (that's gap-draft); never merges the PR."
---

# Gap Prove

A drafted skill is a guess until it's been run on the requests that exposed the gap. This skill reruns each one with the draft, puts the new output beside the old output and the user's 10/10, and records what changed. A note closes only when the improvement is clear, so the gap list shrinks for real.

## Before starting

Read `../../shared/gap-notes.md` and `../../shared/gap-themes.md` (relative to this skill's base directory). If they aren't there, stop and tell the user to install estack with `/plugin install estack@richardsimms`.

## Step 1 — Gather

1. Read `themes/<slug>/theme.md`. It needs `status: skill-drafted` (or `not-proved`, for a second attempt) and a `pr:` URL. If either is missing, say which step is left (`gap-triage` or `gap-draft`) and stop.
2. Read every note the theme lists, every example, and the PR's diff. Check out the PR's branch so the drafted skill is the one that runs.
3. For each note, find the "before" output from its "What I made" path. If it's gone (a cloud session, a project since changed), say so for that note: it can be compared with the 10/10 example only, and the verdict is marked as such.

## Step 2 — Rerun each ask

For each note, in a clean state:

- Run the note's "Ask", word for word, in the loop the note names, with the drafted skill installed from the PR branch. Use the same project and target where they still exist; otherwise a minimal fixture that reproduces the ask, described in the proof.
- Don't feed the run the 10/10 example, the theme record or the PR description. The skill has to get there on its own, or the rerun proves nothing.
- Don't steer the rerun or retry it until it looks good. One run per ask. A flaky result is itself a finding.
- Save the output under `themes/<slug>/proof/<note-slug>/`, with screenshots at the widths the loop's verification uses when it's UI.
- Also run the eval cases `gap-draft` added under `evals/<skill>/cases.json`, including the negative case, which must not trigger the skill.

## Step 3 — Compare

Judge each ask against the theme's "What the skill must decide" and the example's "Why it's right" lines, one line at a time: met in the before output, met in the after output, or not. Then give the ask one verdict:

| Verdict | When |
| --- | --- |
| **Clearly better** | The after meets every line the before missed that the skill is meant to cover, and loses nothing the before got right |
| **Mixed** | It meets some new lines but misses others, or regresses anything |
| **No better** | No line newly met |
| **Worse** | It loses something the before got right |

Only "clearly better" counts. When unsure between two verdicts, take the lower one. Where the user's eye is the real test (motion, feel, how it reads on a phone), say so and leave that ask's verdict to them, with the outputs side by side.

## Step 4 — Record

1. **Proof file:** write `themes/<slug>/proof/proof.md`: the date, the PR's commit, and per ask the line-by-line table, the verdict, and the output paths. Then the eval results.
2. **PR:** post one comment on the PR with the per-ask verdicts, the eval results and the overall result.
3. **Notes:**
   - Each **clearly better** note: `status: closed`.
   - Every other note: back to `status: grouped`, still in the theme.
4. **Theme:** `status: proved` if every note it set out to close is now closed, otherwise `not-proved`. Leave the PR open either way.

A skill closes only the notes it clearly improved. Don't close a note for a mixed result, an untested ask, or an ask left to the user's eye until they've said it's better.

**Never merge, approve or enable auto-merge on the PR.** A `proved` theme is ready for the user's review, not shipped. When the user merges, they or the next triage set the theme to `shipped`.

## Report

```
Theme: <slug> · PR: <url> @ <commit>
<note-slug>   clearly better | mixed | no better | worse | needs your eye   (before: found | missing)
Evals: N/N passed · negative case: did not trigger | triggered
Closed: N notes · back to grouped: N
Theme: proved | not-proved
Next: review and merge the PR | change the skill and rerun gap-prove
```
