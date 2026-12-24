# LAB-014 — Configuration Selection and Documentation Alignment

## 1. Objective

Establish the intended Multi-Agent Lab V1.1 default configuration
following the completed LAB-013 comparative study.

Preserve scientific neutrality, experimental evidence, historical
traceability, and user freedom of configuration.

This task is a configuration and documentation alignment operation,
not a new research experiment or a final release validation.

## 2. Expected Repository Baseline

Branch: feat/v1.1
HEAD: f2ef3b9
Expected working tree: clean

Verify the baseline before performing any modifications.

Confirm that the current operational configuration corresponds to
Configuration D from the completed skill discovery experiment.

If the repository baseline or configuration differs from the
expected state, stop and report the discrepancy.

Do not switch branches or restore files automatically.

## 3. Read-Only Preliminary Review

Inspect the relevant existing files:

- AGENTS.md
- README.md
- .agents/agents/lab-orchestrator.md
- .agents/agents/design-critic.md
- Other persistent agent definitions
- Both existing skill definitions
- docs/orchestration.md
- docs/validation.md
- docs/experiments/skill-discovery-study.md
- Relevant archived prompts from LAB-010 through LAB-013

Determine the exact changes required to align the operational
documentation with the approved V1.1 configuration.

Do not modify historical records during this review.

## 4. Approved Architectural Decision

The user has explicitly selected Configuration C as the intended
V1.1 default configuration.

Configuration C:

- excludeDefaultComponents: false
- Explicit skills association:
  ../skills/web-improvement-coach

Configuration D:

- excludeDefaultComponents: false
- No explicit skills association

The selection of Configuration C follows the original instructor
suggestion of explicitly associating relevant skills with agents.

This is an architectural and configuration preference.

It is NOT an experimentally demonstrated efficiency advantage,
scientific conclusion, or claim that Configuration C is superior
to Configuration D.

Both configurations remain valid alternatives within the tested
environment and experimental scope.

The final choice between these alternatives belongs to the user
of the laboratory.

Do not characterize the comparative experiment as an attempt to
disprove, refute, or validate the instructor's expertise.

Its purpose was to investigate observable configuration behavior
and resource consumption.

## 5. Operational Configuration Change

Modify only the frontmatter of:

.agents/agents/design-critic.md

Restore the following field:

skills:
  - ../skills/web-improvement-coach

Preserve:

- excludeDefaultComponents: false
- Existing name and description
- Existing mainAgent and subagent values
- Existing tools declaration
- Existing commandExecutionPolicy
- All existing Markdown instructions

Verify that the resulting design-critic configuration is identical
to the previously tested Configuration C at commit 8eb0cc7.

Use that historical Git version for comparison only.

Do not restore the entire file automatically if doing so would
introduce unrelated changes.

Do not modify:

- lab-orchestrator.md
- bug-hunter.md
- monitor.md
- verifier.md
- Either skill definition
- Any test fixture
- Global Antigravity configuration

Do not introduce additional skill associations.

In particular, preserve minimizer as an independent reusable skill
under the existing orchestration policy.

No additional agent-skill mapping may be introduced during LAB-014.

## 6. Scientific Neutrality Requirements

Preserve the existing experimental records, measurements,
configuration matrix, archived prompts, and observations.

Do not modify, remove, recompute, or selectively summarize historical
results to favor either Configuration C or Configuration D.

The operational documentation must accurately distinguish:

1. Native skill discovery.
2. Explicit skill association.
3. Skill execution.
4. Observed resource consumption.
5. Architectural preference.

Record that, under the tested conditions:

- Configurations A and B returned NOT_AVAILABLE.
- Configurations C and D returned AVAILABLE.
- Both C and D accessed and applied web-improvement-coach.
- Both C and D received the same discovered skills registry.
- Their initial input token counts were nearly identical.
- The observed execution resource consumption differed.
- Each configuration was executed exactly once.
- No statistically supported efficiency conclusion was established.
- No causal relationship between explicit skill association and
  resource savings was demonstrated.

Do not claim:

- Configuration C is more efficient than Configuration D.
- Configuration D is methodologically superior to Configuration C.
- Explicit skill association is universally necessary.
- Explicit skill association is universally ineffective.
- Explicit skill association restricts the available skill registry.
- The experiment demonstrated general compatibility across
  Antigravity versions, models, or execution environments.

Where discussing the resource differences, distinguish observed
per-turn token differences and cache behavior from proven causal
explanations.

Do not present stochastic model variability or cache behavior as
a conclusively established root cause.

Preserve the existing research study and historical experimental
records unchanged.

If additional interpretive clarification is necessary, record it
in the new architectural decision document rather than rewriting
the historical study.

## 7. Architectural Decision Archive

Create:

docs/decisions/001-v1.1-default-configuration.md

Use a concise Architectural Decision Record (ADR) structure.

Include:

- Title
- Status: Accepted
- Context
- Instructor suggestion
- Research objective
- Experimental evidence and limitations
- Considered alternatives
- User-approved decision
- Practical consequences
- Configuration reversibility
- References to existing experimental documentation

Document explicitly that:

- Configuration C is selected as the V1.1 default.
- Configuration D remains a documented alternative.
- The selection is not an experimental efficiency ranking.
- The user retains freedom to choose either configuration.
- No additional agents or skill associations are introduced.
- No new experiments are required for this decision.

Link the existing skill discovery study instead of duplicating
its entire contents or quantitative tables.

Do not include personal names, account information, private paths,
conversation identifiers, or raw execution transcripts.

## 8. Operational Documentation Alignment

Review and update, where necessary:

- README.md
- AGENTS.md
- docs/orchestration.md

Make only changes directly required by the approved V1.1
architecture and configuration decision.

Maintain clear separation between:

A. Operational instructions required to use the laboratory.

B. Historical research, experiment records, and development
   documentation.

The operational agent instructions and orchestration protocol
must not require loading the research study, historical prompts,
or validation archive during normal laboratory execution.

The README may link to these documents for interested readers.

### 8.1 Dedicated Orchestrator

Ensure that the operational documentation accurately describes
the dedicated lab-orchestrator main agent.

Document its observed direct selection and native delegation
through the Antigravity CLI.

Distinguish verified runtime behavior from untested execution modes.

Do not claim that full headless delegation has been independently
validated after the delegation-tool correction.

Preserve the existing delegation limits and governance constraints.

### 8.2 Default Skill Configuration

Document Configuration C as the default configuration.

Explain that design-critic has an explicit association with
web-improvement-coach.

Do not imply that this association limits the agent exclusively
to that skill.

Skill availability and exposure remain dependent on runtime
configuration and the execution environment.

### 8.3 Alternative Configuration

Add a concise README section explaining how to switch to
Configuration D.

The instructions must identify:

File:
.agents/agents/design-critic.md

Required change:
Remove only the following frontmatter field and its value:

skills:
  - ../skills/web-improvement-coach

Preserve:

excludeDefaultComponents: false

Do not instruct users to remove or disable the underlying skill.

All other agent settings and instructions must remain unchanged.

Explain how to restore Configuration C by reintroducing the
same skills field.

Recommend starting a fresh Antigravity session after configuration
changes to reproduce the tested initialization conditions.

Do not claim that a fresh session is technically mandatory unless
supported by existing evidence.

### 8.4 Permission and Tool Boundaries

Preserve the existing read-only governance.

Accurately distinguish procedural restrictions, declared tools,
observed runtime tool exposure, and verified tool usage.

Do not claim exclusive tool allowlist enforcement.

LAB-013 recovered additional auxiliary runtime/MCP tool
declarations outside the explicit design-critic tools list.

This observation must not be interpreted as proof of unrestricted
permissions or proof of a security vulnerability.

No adversarial permission-enforcement testing has been performed.

### 8.5 Release Status

Do not present V1.1 as released or fully validated.

The selected configuration remains a release candidate pending
integrated runtime validation, final documentation review,
and distribution verification.

Preserve the historical V1.0 validation claims without presenting
them as new V1.1 test results.

## 9. Future Distribution Decision

Record the following approved future distribution requirement
in the architectural decision document:

The project will maintain:

1. A complete development repository containing research,
   historical prompts, experiments, validation records, and fixtures.

2. A lightweight distribution ZIP containing only the operational
   configuration, required governance and orchestration documents,
   and installation/use instructions.

The distribution package must eventually be generated from the
final validated operational files rather than maintaining a
duplicated configuration source.

The final package contents and installation procedure must be
verified in a separate future task.

Do NOT create the ZIP, installer, packaging script, or GitHub
Release during LAB-014.

## 10. Historical Archive

Archive this complete task prompt verbatim as:

docs/prompts/014-configuration-selection.md

Append a new factual LAB-014 entry to:

docs/validation.md

Include:

- Starting repository baseline
- User-approved configuration decision
- Exact operational configuration change
- Reference to the previously tested Configuration C
- Documentation changes
- Architectural Decision Record reference
- Preservation of Configuration D as an alternative
- Static validation results
- Remaining runtime and distribution validation requirements

Preserve all previous validation entries verbatim.

Do not record new runtime test results because no runtime test
will be performed during this task.

## 11. Change Boundaries

Authorized paths:

- .agents/agents/design-critic.md
- README.md
- AGENTS.md, only if alignment is necessary
- docs/orchestration.md, only if alignment is necessary
- docs/decisions/001-v1.1-default-configuration.md
- docs/validation.md
- docs/prompts/014-configuration-selection.md

Do not modify any other file.

No:

- Subagent invocations
- Skill executions
- New experimental runs
- Additional agents or skills
- Dependencies
- Global configuration changes
- Packaging operations
- GitHub operations
- Remote Git operations
- Branch merging
- Release creation

Use local repository evidence only.

## 12. Static Quality Control

Before committing, verify:

[ ] Expected repository baseline was confirmed.
[ ] Configuration C is restored exactly.
[ ] The explicit skill directory exists and contains SKILL.md.
[ ] Agent Markdown instructions remain unchanged.
[ ] All other operational agent definitions remain unchanged.
[ ] Both skill definitions remain unchanged.
[ ] All test fixtures remain unchanged.
[ ] Existing orchestration limits are preserved.
[ ] Documentation correctly distinguishes C and D.
[ ] Configuration switching instructions are reversible.
[ ] No unsupported efficiency or causal claims are introduced.
[ ] No implication of exclusive runtime tool enforcement is added.
[ ] Historical research evidence remains unchanged.
[ ] Historical validation entries remain unchanged.
[ ] User decisions are recorded in the ADR.
[ ] Normal laboratory execution does not require loading the
    historical research archive.
[ ] V1.1 is not incorrectly presented as released.
[ ] No credentials, private paths, raw transcripts, or unintended
    personal information are introduced.
[ ] Only authorized files have changed.
[ ] git diff --check passes.

If any check fails, stop and report the issue rather than
expanding the scope or making unrelated corrections.

## 13. Commit

After successful static validation, create one local commit:

feat(agents): establish default skill association

Include only the authorized changes.

Do not push, merge, or perform remote operations.

## 14. Final Report

Return a concise factual implementation report containing:

1. Baseline verification.
2. Exact design-critic frontmatter change.
3. Comparison with historical Configuration C.
4. Files created or modified.
5. Architectural decisions recorded.
6. Documentation neutrality and consistency checks.
7. Static validation outcome.
8. Remaining limitations.
9. Commit hash and message.
10. Branch and working tree status.

Explicitly distinguish static validation from runtime validation.

Conclude with the repository status and readiness for the
next integrated V1.1 runtime validation task.
