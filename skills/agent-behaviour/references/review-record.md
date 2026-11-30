# Agent behaviour review record

For FULL reviews. Keep it under 500 words. Write "unknown" or "to establish" in any slot the user's material doesn't fill, and "blocked: [capability]" for anything the runtime can't do. Never invent a permission, capability, limit or threshold.

**Moves: [situation] → Ask / Suggest / Explain / Act / Stay quiet**, one line per situation, most consequential first. One sentence on the decisive reason.

## Situations
- [person] is trying to [goal] in [context]; the next useful outcome is [outcome].
- Started by: person / agent
- Decision owner:
- Hand-offs (human-agency, memory-integrity, interaction-craft, outcome-evaluation, product-verification):

## Evidence
| Claim (input, permission, capability, benefit) | Source | Observed / Inferred / Assumed / Unknown |
| --- | --- | --- |

## Contract
| Situation | Trigger and preconditions | Move | Person sees | Must not | Tools and side effects |
| --- | --- | --- | --- | --- | --- |

## States and recovery
| From | On success | On failure | On timeout (Unknown) | On cancel or changed intent |
| --- | --- | --- | --- | --- |

- Status check before retry:
- Retry limit: (to establish if not given)

## Acceptance scenarios
- Given / When / Then / Must not (normal path):
- Missing or conflicting input:
- Forbidden action:
- Tool failure or timeout:
- Agent stays quiet (if it ever starts a message):
- Guardrail (threshold to establish):
