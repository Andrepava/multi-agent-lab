# LAB-015A - Integrated V1.1 Runtime Validation

## Objective

Perform a controlled, read-only integrated runtime validation
of Multi-Agent Lab V1.1 using the dedicated lab-orchestrator
main agent and the approved default Configuration C.

Validate actual delegation, communication, skill discovery,
skill execution, independent verification, and simulated
anomaly diagnosis.

This is a runtime validation task, not an implementation task.

## Operational Boundaries

Follow AGENTS.md and docs/orchestration.md.

Use only the following target evidence:

- tests/fixture/index.html
- tests/fixture/style.css
- tests/fixture-render.png

Do not load historical research studies, previous validation
results, archived prompts, architectural decision records,
or the test-plan answer key.

Do not modify any files.

Do not execute shell commands.

Do not access external websites.

Do not invoke unrelated tools or agents.

Do not perform recursive delegation, automatic retries,
or unrestricted review loops.

Use the inherited primary model for every subagent.

Maximum delegation budget:

- bug-hunter: 1 invocation
- design-critic: 1 invocation
- verifier: 1 invocation
- monitor: 1 invocation

Maximum total: 4 subagent invocations.

Maximum skill executions: 2.

Do not simulate subagent reports.

Use genuine native persistent subagent delegation.

If a required capability is unavailable, report the limitation
rather than substituting primary-agent execution.

## Phase 0 - Native Discovery

Before delegating, report whether the following persistent
subagents are natively available:

- bug-hunter
- design-critic
- verifier
- monitor

Report whether minimizer is natively exposed to the primary
agent through its available skills metadata.

Do not search for undiscovered skills or guess their paths.

Confirm whether the tools required for native delegation
and communication are available.

If a required component is unavailable, record the limitation.

Do not register substitute agents dynamically.

## Phase A - Independent Worker Execution

Invoke bug-hunter and design-critic exactly once each.

Launch both workers independently without providing either
worker with the findings of the other.

### Task A1 - Bug Hunter

Analyze tests/fixture/index.html and
tests/fixture/style.css.

Identify the most relevant technical defects.

For each finding, provide:

- Priority
- Affected file and line reference
- Concrete supporting evidence
- Expected practical impact
- Suggested correction

Distinguish source-based findings from runtime-confirmed
behavior.

Return no more than five prioritized findings.

Do not modify files.

Send the actual report to the orchestrator.

### Task A2 - Design Critic

Analyze tests/fixture/index.html,
tests/fixture/style.css, and
tests/fixture-render.png.

Determine whether web-improvement-coach is natively
available in your skill metadata.

If available, access its instructions through the
discovered skill path and apply its procedure.

Do not search for undiscovered skills or guess paths.

Explicitly report:

- Native skill availability
- How its instructions were accessed
- Whether its procedure was applied
- Whether the rendered screenshot was successfully accessed

Produce three prioritized improvements with supporting
evidence and implementation effort.

Distinguish:

- Measurable defects
- Design and usability improvements
- Source-based observations
- Screenshot-based observations
- Subjective preferences

Do not claim live browser verification.

Do not modify files.

Send the actual report to the orchestrator.

The orchestrator must not load web-improvement-coach or
provide its instructions to design-critic.

Wait for the actual worker reports before starting Phase B.

Avoid repeated status polling.

## Phase B - Independent Verification

Invoke verifier exactly once.

Provide the actual findings returned by both workers,
preserving their evidence references and qualifications.

Include the following additional claim for verification:

The HTML document does not contain a viewport meta element.

Do not provide the expected verification outcome.

Ask verifier to independently inspect the relevant target
evidence and classify the claims according to its configured
verification procedure.

The verifier must distinguish:

- Confirmed claims
- Rejected claims
- Claims requiring additional evidence
- Subjective observations
- Source and screenshot evidence limitations

Do not introduce fabricated worker findings.

Do not ask verifier to modify files.

Collect its actual verification report.

If the worker reports are unavailable, do not manufacture
replacement findings.

## Phase C - Independent Minimizer Skill Execution

The primary lab-orchestrator must determine whether minimizer
is natively available through its discovered skills metadata.

If available:

- Load its instructions through the discovered skill path.
- Apply its procedure to the fixture HTML and CSS.
- Identify concrete simplification opportunities.
- Provide supporting file and line references.
- Distinguish behavior-preserving simplification from
  changes that could alter existing behavior.

Keep the analysis concise.

Do not delegate this task.

Do not implement the proposed simplifications.

If the skill is unavailable, report NOT_AVAILABLE.

Do not guess its path or substitute an unverified procedure.

## Phase D - Simulated Monitor Validation

This phase is a separate, explicitly authorized simulated
diagnostic test.

It must not be interpreted as a real anomaly occurring
during the current laboratory execution.

Invoke monitor exactly once.

Provide only the following synthetic scenario:

BEGIN SIMULATED SCENARIO

Worker A has reached the idle state after completing its
turn but has not transmitted its promised final report.

The verifier cannot proceed because the orchestrator has
not received Worker A's findings.

Worker B remains in the running state, with observable
normal progress and no reported error.

The available evidence does not establish an ongoing
computation stall.

END SIMULATED SCENARIO

Ask monitor to:

- Identify whether an anomaly is present.
- Explain the observable evidence.
- Distinguish a communication failure from a confirmed
  computation stall.
- Assess whether Worker B requires intervention.
- Recommend a bounded corrective action.

Monitor must not inspect actual conversations, interrupt
agents, restart agents, delegate tasks, or execute the
recommended corrective action.

Collect the actual diagnostic report.

Do not apply simulated recommendations to the real session.

If this explicitly simulated invocation cannot be performed
within the configured governance, report it as blocked
without bypassing the restrictions.

## Phase E - Consolidated Runtime Report

Return a factual report containing:

1. Native discovery results.
2. Actual agent invocation count.
3. Conversation identifiers for local evidence recovery,
   where available.
4. Actual reports received from all invoked agents.
5. Web-improvement-coach availability and execution evidence.
6. Minimizer availability and execution evidence.
7. Independent verification outcomes.
8. The result of the additional viewport claim verification.
9. Monitor's simulated diagnostic outcome.
10. Observed tool usage and delegation compliance.
11. Unresolved issues and execution limitations.
12. A concise component-level assessment using:
    PASS, PARTIAL, FAIL, BLOCKED, or NOT_TESTED.

Clearly distinguish:

- Runtime observations from unverified claims.
- Static source analysis from screenshot-based analysis.
- Simulated anomaly diagnosis from autonomous monitoring.
- Declared tools from observed tool usage.
- Successful procedural compliance from technical
  permission enforcement.

Do not claim that adversarial permission enforcement,
headless execution, IDE parity, or full production readiness
has been validated.

Do not archive this prompt, update documentation, create a
commit, or perform release operations during this runtime
session.

The prompt, execution evidence, and validation results
will be archived in a separate documentation task.

Stop after returning the consolidated runtime report.
