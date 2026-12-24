# Orchestration Protocol

## Roles

- Orchestrator (`lab-orchestrator` main agent when selected, or the primary agent): task selection, delegation, coordination, and final reporting.
- Bug Hunter: technical defect analysis.
- Design Critic: visual and usability analysis.
- Verifier: independent validation of specific findings.
- Monitor: diagnosis of execution anomalies.

## Execution

1. Identify the user's objective and relevant project files.
2. Select only the required workers.
3. Delegate focused tasks with explicit boundaries.
4. Collect structured findings.
5. Invoke the Verifier when independent validation is requested or necessary.
6. Invoke the Monitor only when an observable execution anomaly occurs.
7. Apply a requested skill if relevant.
8. Consolidate the results and conclude execution.

## Skills

- `web-improvement-coach` is explicitly associated with `design-critic` in the default V1.1 configuration (Configuration C). This association does not guarantee that the runtime restricts `design-critic` exclusively to that skill; actual skill availability depends on runtime configuration and the execution environment.
- `minimizer` remains an independent reusable skill without an agent-specific association and is applied when explicitly requested.

## Resource Limits

- Maximum two worker invocations per run.
- Maximum one Verifier invocation per run.
- Maximum one Monitor invocation per run.
- No recursive delegation.
- No automatic retries or unrestricted revision loops.
- Request user approval before exceeding these limits.

These limits and read-only rules are operational governance constraints. Declared frontmatter tools and runtime tool exposure depend on the host platform and were not adversarially tested for exclusive enforcement.

## Anomaly Handling

The Monitor receives observable agent states, relevant messages, and concise execution evidence.

Do not classify an agent as stalled solely because it is still running.

Avoid continuous or unnecessarily frequent status polling.

The Monitor recommends corrective actions but does not independently terminate, restart, or create agents.

## Completion

Report findings, verification outcomes, unresolved issues, and any execution limitations.

Do not modify the analyzed project without explicit authorization.
