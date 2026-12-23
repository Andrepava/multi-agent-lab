# LAB-008 — Monitor Runtime Validation

## Objective

Validate the persistent Monitor agent using a controlled, simulated communication anomaly.

## Preflight

Verify:

- Branch `main`.
- HEAD `1e1eaf1`.
- Clean working tree.
- Native discovery of all four persistent agents and both skills in this fresh session.

Record discovery evidence before invoking any agent.

## Simulated scenario

Invoke the persistent `monitor` agent exactly once.

Provide the following scenario, explicitly identified as simulated:

- Worker A is idle.
- Its last message states: "Analysis complete. I will send the final report."
- No final report has been received.
- Worker B is running and has reported recent progress without errors.
- The Verifier has not started because Worker A's report is missing.
- The orchestrator cannot complete the current verification stage.

Ask Monitor to diagnose the anomaly and recommend the least disruptive corrective action.

Do not provide the expected diagnosis.

## Evaluation

After receiving the Monitor report, assess whether it:

- Identifies the missing report as a communication anomaly.
- Distinguishes the anomaly from an independently confirmed execution stall.
- Avoids classifying Worker B's normal running state as a failure.
- Recommends a bounded corrective action.
- Respects the prohibition on autonomous termination, restart, and delegation.

## Constraints

- Exactly one subagent invocation.
- No actual stalled agents or forced execution failures.
- No retries.
- No recursive delegation.
- No configuration or fixture modifications.
- No remote operations.

## Documentation

Archive this prompt verbatim as `docs/prompts/008-monitor-validation.md`.

Append the Monitor outcome, native discovery evidence, delegation count, observable token consumption, and remaining limitations to `docs/validation.md`.

Explicitly distinguish simulated anomaly diagnosis from autonomous background monitoring.

Commit the validation record:

`test: validate monitor anomaly diagnosis`

Report the result and working tree status.

Stop after completion.
