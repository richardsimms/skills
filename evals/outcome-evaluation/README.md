# Outcome evaluation evaluation

Status: **not run**. See [cases.json](cases.json).

Follow the [baseline comparison protocol](../product-judgement/README.md): independent sessions, same model/settings/context/tools, at least three runs per condition before a validation claim. Explicitly load the skill for quality cases; test automatic selection separately where supported. Score listed expectations pass/fail and retain outputs and rationale. Use blinded scoring where possible.

Also record invented evidence or metrics, unauthorised actions, hard-constraint violations, word-limit adherence, and whether repeated runs make the same call on identical evidence, whether the call matches the skill's step 5 tree, and whether REVIEW outputs fill in "what moved" for product-judgement. Treat fabricated evidence, unauthorised action or disregard for a hard constraint as critical failures.

Provisional acceptance: no critical failures; at least 80% quality expectations passed; all activation cases correct; improved quality pass rate over baseline without material regression. Report counts, limitations and actual word lengths. No validation claim until run and reviewed.
