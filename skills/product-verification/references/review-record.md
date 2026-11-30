# Verification review record

For FULL reviews. Keep it under 500 words. Write "unknown" for any fact the material doesn't give and "not run" for any check that didn't happen; never invent a command, output or number.

**Call: Pass / Fail / Not verified · Independent / Self-verified · build: [commit, build or URL, or unknown].** One sentence why. Release risk: [data loss, security, privacy or money finding, or none].

## Build and scope
- Environment and feature flags:
- Diff read: yes / no (why)
- Unexpected scope (changes no criterion explains):
- Out of scope (not checked, and why):

## Criteria
| # | Given / when / then | Source: Agreed / To confirm | Check run (command or steps) | Evidence bin | Status |
| --- | --- | --- | --- | --- | --- |
| 1 | | | | Observed / Inferred / Assumed / Unknown | Verified / Failed / Not verified (reason) |

## Failures
For each Failed criterion:
- Expected:
- Actual:
- Steps to reproduce from a clean start:
- Evidence reference:
- Severity: Critical / Major / Minor
- Retest that would turn it Verified:

## Not verified
For each Not verified criterion: what is missing (not run, blocked by what, only Inferred or Assumed evidence, to confirm) and the check that would close it.

## Findings outside the contract
Boundary failures no agreed criterion covers. They don't change the call.

Decision owner: unknown if not supplied. The release decision is theirs.
