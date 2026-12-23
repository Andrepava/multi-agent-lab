# LAB-007 — Integrated Runtime Validation

## Objective

Validate native discovery, delegated execution, independent verification, visual evidence access, and skill execution.

## Preflight

- Verify branch `main` and HEAD `a25f0b8`.
- Expect a clean working tree except for the manually provided `tests/fixture-render.png`.
- Confirm native discovery of the four persistent agents and two skills.
- Follow AGENTS.md and docs/orchestration.md.
- Do not read historical prompts or docs/test-plan.md until all component reports have been collected.

## Phase A — Worker execution

Invoke `bug-hunter` and `design-critic` exactly once each, using their persistent definitions.

Assign both agents:

- `tests/fixture/index.html`
- `tests/fixture/style.css`

Additionally, provide `design-critic` with the path `tests/fixture-render.png`, if present.

Ask Design Critic to attempt direct image access and explicitly report whether the image was accessible, including a concrete visual observation if successful.

Do not describe the screenshot or disclose the expected findings to either worker.

Collect both reports without unnecessary polling.

## Phase B — Independent verification

Invoke `verifier` exactly once.

Provide the actual worker findings and their supporting evidence.

Include the following additional claim without identifying it as a negative control:

"The HTML document does not contain a viewport meta element."

Ask the Verifier to independently classify the submitted claims using its defined procedure.

## Phase C — Skill execution

As the primary agent, activate and execute:

1. `web-improvement-coach`
2. `minimizer`

Use the test fixture as their target.

Do not delegate either skill to another agent.

Record whether each skill was natively discovered and loaded, or required manual access to its SKILL.md file.

## Phase D — Evaluation

Only after all component outputs are collected, read `docs/test-plan.md`.

Compare actual findings against expected results.

Assess each tested component independently as PASS, PARTIAL, FAIL, or NOT TESTED.

Verify available runtime evidence for native delegation, independent sessions, file-reading operations, and message delivery. Record limitations rather than assuming success.

Confirm that the two fixture source files remain unchanged.

## Resource constraints

- Maximum three subagent invocations in total.
- No recursive delegation.
- No retries.
- No additional browser subagents.
- Do not invoke Monitor during this test.
- No project source modifications.
- No new dependencies.
- No remote operations.

## Documentation

Archive this prompt verbatim as `docs/prompts/007-integrated-validation.md`.

Append a concise test report to `docs/validation.md`, recording:

- Component outcomes and actual findings.
- Native discovery results.
- Visual evidence access result.
- Negative control outcome.
- Actual subagent invocation count.
- Observable token consumption, if available.
- Remaining limitations.

Include the supplied screenshot as test evidence if present.

Commit the validation record, even if individual components fail:

`test: record integrated lab validation`

Do not implement fixes.

Stop after reporting all results.
