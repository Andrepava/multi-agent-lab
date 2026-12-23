# LAB-003 — Governance and Repository Initialization

## Objective

Establish the governance foundations of Multi-Agent Lab V1.0.

## Repository initialization

Verify the current workspace and Git status.

If the workspace is not already a Git repository and does not belong to an ancestor repository, initialize a local Git repository with branch `main`.

Review the existing discovery documents and diagnostic agent, then commit the discovery baseline:

`chore: initialize multi-agent lab`

Do not create a remote repository or push anything.

## Governance

Create `AGENTS.md` with the following content:

```markdown
# Multi-Agent Lab

## Purpose

This laboratory provides lightweight, reusable, platform-adaptable multi-agent workflows for website analysis and improvement.

The primary agent acts as the orchestrator when the user explicitly requests laboratory execution.

## Operating Rules

- Use the minimum number of agents necessary.
- Analyze only the files and context needed for the assigned task.
- Keep target projects read-only unless explicitly authorized otherwise.
- Do not allow recursive subagent delegation.
- Do not launch agents speculatively.
- Do not automatically retry failed tasks.
- Do not introduce external dependencies or services.
- Distinguish verified findings from assumptions.
- Report limitations and unresolved uncertainties.
- Stop and request user approval before expanding scope.

## Orchestration

Read `docs/orchestration.md` only when multi-agent execution is requested.

Do not automatically load historical prompts or validation records.

Skills are reusable procedures, not independent agents.

## Version Control

Use English Conventional Commits.

Only perform repository changes explicitly authorized by the user.
```

Create `docs/orchestration.md` with the following content:

```markdown
# Orchestration Protocol — V1.0

## Roles

- Orchestrator: task selection, delegation, coordination, and final reporting.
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

## Resource Limits

- Maximum two worker invocations per run.
- Maximum one Verifier invocation per run.
- Maximum one Monitor invocation per run.
- No recursive delegation.
- No automatic retries or unrestricted revision loops.
- Request user approval before exceeding these limits.

## Anomaly Handling

The Monitor receives observable agent states, relevant messages, and concise execution evidence.

Do not classify an agent as stalled solely because it is still running.

Avoid continuous or unnecessarily frequent status polling.

The Monitor recommends corrective actions but does not independently terminate, restart, or create agents.

## Completion

Report findings, verification outcomes, unresolved issues, and any execution limitations.

Do not modify the analyzed project without explicit authorization.
```

## Cleanup

Remove the temporary persistence-probe definition after confirming that its original content is preserved in the archived preparation prompt and its successful test is documented.

## Historical archive

Save this prompt verbatim as `docs/prompts/003-governance.md`.

## Validation

Review all changes for consistency with the approved V1.0 scope.

If validation succeeds, commit the governance changes:

`docs: establish lab governance and orchestration protocol`

## Constraints

- No subagent invocation.
- No additional roles or skills.
- No new dependencies.
- No global configuration changes.
- No remote repository operations.
- Stop after reporting the resulting file structure, validation outcome, and commit history.
