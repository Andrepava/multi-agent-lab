# LAB-017B - Distribution Portability Smoke Test

## Objective

Verify that the extracted Multi-Agent Lab V1.1 distribution
can operate from an independent workspace without relying
on the original development repository or its research archive.

This is a bounded portability smoke test.

It is not a repeated integrated runtime validation.

## Scope

Follow the installed AGENTS.md and docs/orchestration.md.

Use only the current workspace and its installed laboratory
configuration.

Target evidence:

- tests/fixture/index.html
- tests/fixture/style.css

Do not access the original development repository.

Do not access historical prompts, research records,
validation archives, or architectural decision documents.

Do not search external directories for missing operational
files or skills.

Do not access websites.

Do not modify files.

Do not execute shell commands.

Do not register substitute agents dynamically.

Do not perform retries or recursive delegation.

Maximum budget:

- Exactly one design-critic subagent invocation.
- Maximum one skill execution.
- Zero additional subagents.

## Phase 1 - Native Discovery

Report whether all four persistent subagents are
natively discovered:

- bug-hunter
- design-critic
- verifier
- monitor

Report whether the two laboratory skills are natively
visible in the primary agent's discovered skills metadata:

- web-improvement-coach
- minimizer

Report whether native delegation and communication
tools are available.

Do not load either skill during this discovery phase.

Do not search for undiscovered components.

If any required component is unavailable, report it
without introducing a fallback implementation.

## Phase 2 - Single Delegation Test

Invoke design-critic exactly once using native persistent
subagent delegation with the inherited model.

Forward the following task:

BEGIN TASK

Analyze tests/fixture/index.html and tests/fixture/style.css.

Determine whether web-improvement-coach is natively
available in your discovered skill metadata.

If available, access its instructions through the
discovered path and apply its procedure.

Return three concise prioritized improvements supported
by evidence from the source files.

Explicitly report:

- Native skill availability.
- Where its instructions were obtained.
- Whether its procedure was applied.
- The limitations of the source-only assessment.

Do not search for undiscovered skills or guess paths.

Do not modify any files.

Do not invoke other agents.

Send your actual report to the orchestrator.

END TASK

The primary orchestrator must not load or relay
web-improvement-coach instructions.

Wait for the actual subagent report.

Do not repeatedly poll.

## Phase 3 - Portability Report

Return a concise factual report containing:

1. Main-agent identity.
2. Native persistent subagent discovery results.
3. Native laboratory skill discovery results.
4. Delegation outcome.
5. Actual design-critic report.
6. Skill availability and execution evidence.
7. Actual invocation count.
8. Observed file and tool access.
9. Any dependency on resources outside this workspace.
10. Remaining limitations.
11. Overall portability smoke-test verdict:
    PASS, PARTIAL, FAIL, or BLOCKED.

Distinguish native discovery from actual skill execution.

Distinguish a successful single-worker smoke test from
full integrated validation.

Do not claim universal platform compatibility, independence
from global runtime configuration, or technical permission
enforcement.

Do not archive results, modify documentation, create
commits, or perform release operations.

Stop after returning the portability report.
