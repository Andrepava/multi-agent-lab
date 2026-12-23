# LAB-002 — Persistent Agent Discovery Validation

## Objective

Verify native discovery and invocation of a persistent workspace custom subagent named `persistence-probe`.

## Procedure

1. Attempt to invoke the agent through the native subagent delegation mechanism using the task prompt "Execute your diagnostic responsibility."
2. Wait for its response.
3. Verify that a separate subagent session was created.
4. Report the exact returned message and observable execution state.
5. Archive this prompt verbatim in `docs/prompts/002-persistent-discovery-validation.md`.
6. Append a concise factual test summary to `docs/validation.md`.

## Constraints

- Maximum one subagent invocation.
- Do not manually register the agent using `define_subagent`.
- Do not read the agent's Markdown body to reconstruct its instructions.
- Do not simulate delegation.
- Do not modify the agent definition.
- No additional file creation or modification beyond the specified documentation.
- If native discovery fails, report the failure without attempting workarounds.

## Output

Report PASS, FAIL, or INCONCLUSIVE, with observable evidence and remaining uncertainties.

Stop after validation.
