# Memory integrity review record

For FULL reviews. Keep it under 500 words. Write "unknown" for missing facts, "to establish" for missing thresholds and "not run" for checks nobody ran; never invent a value. Refer to another person's or tenant's items by ID only.

**Call: Block / Fix / Unverified / Pass (scoped to: …), or Unverified (design).** One sentence why.

## Memory contract
- Whose (person or tenant):
- Purpose and permitted use:
- Sources and owner:
- Retention rule:
- Correction and deletion path:

## Items
| Item (ID or short label) | Class (rank 1–5) | Source | Freshness | Use / Confirm / Withhold | Why (tree branch) |
| --- | --- | --- | --- | --- | --- |

Conflicts kept visible:

## Keep, correct, delete
- Store / session only, and why (step 4):
- Superseded items and every derived copy to update:
- Deletion map (copies, indexes, backups, exceptions) and how removal will be verified:

## Checks
| Check | Deterministic or labelled | Status (pass / fail / not run) | Evidence or "not run" |
| --- | --- | --- | --- |
| Isolation | Deterministic | | |
| Deletion and correction | Deterministic | | |
| Grounding | Labelled | | |
| Recall and relevance | Labelled | | |
| Abstention | Labelled | | |

## Next step
- Correction:
- Owner (or "owner to confirm"):
- Retest:
- Incident flagged to owner (leaks only):
