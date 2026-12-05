# rstack-mode evaluation

Checks that the router picks the right playbook, writes the steps down before running them, and stops at a gate instead of finishing the playbook for show.

## How to run

For each case in `cases.json`, give the prompt to an agent with the rstack plugin installed and to the same agent without it. Mark each expectation met or missed, and note any step that ran out of order.

For the four recommendation cases, start a fresh session for each prompt. Use the same reading-assistant brief each time. Check the playbook choice and stage separately, including whether the agent waits for evidence or a person at the right point.

## Status

Not run. No routing results are recorded yet.
