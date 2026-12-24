# LAB-016 — Final Cross-Document Consistency Review

## 1. Objective

Perform the final repository-wide documentation consistency
review of Multi-Agent Lab V1.1 following the completed
LAB-015 integrated runtime evidence audit.

Verify that the current operational configuration,
documentation, historical research, architectural decisions,
and validation evidence are mutually consistent.

Prepare the repository for the subsequent lightweight
distribution packaging task.

This is a documentation review and alignment operation,
not a new implementation or runtime validation task.

## 2. Expected Repository Baseline

Branch: feat/v1.1
HEAD: a6f5c47
Working tree: clean

Verify the expected baseline before making modifications.

Confirm that the LAB-015 evidence audit has been committed.

If the repository baseline differs, stop and report
the discrepancy.

Do not switch branches or restore files automatically.

## 3. Complete Repository Review

Inspect all relevant tracked repository contents, including:

- README.md
- AGENTS.md
- All persistent agent definitions
- Both skill definitions
- docs/orchestration.md
- docs/test-plan.md
- docs/validation.md
- docs/experiments/
- docs/decisions/
- All archived prompts from LAB-000 through LAB-015
- Controlled test fixtures
- Relevant local Git history

Review historical records according to the configuration
and development stage they describe.

Do not treat superseded historical instructions or historical
validation limitations as current operational requirements.

Do not load or inspect raw private execution transcripts.

The completed LAB-013 and LAB-015 evidence audits are the
authoritative archived sources for recovered measurements
and execution evidence.

## 4. Architecture Consistency

Confirm that the current V1.1 configuration contains
exactly five persistent agent definitions:

- lab-orchestrator
- bug-hunter
- design-critic
- verifier
- monitor

Confirm that:

- lab-orchestrator is configured as a main agent.
- The other four agents are configured as subagents.
- The orchestrator retains its validated delegation tools
  and existing explicit agent dependency declarations.
- Agent responsibilities remain clearly separated.
- No additional agents have been introduced.
- Delegation budgets and governance constraints remain
  consistent across operational documentation.

Confirm exactly two skill definitions:

- web-improvement-coach
- minimizer

Verify that:

- Configuration C remains the approved default.
- design-critic retains its explicit association with
  web-improvement-coach.
- design-critic retains excludeDefaultComponents: false.
- Configuration D remains an accurately documented,
  reversible alternative.
- minimizer remains an independent reusable skill,
  executable directly by the orchestrator when needed.
- No other agent-skill associations were introduced.

Verify the relevant relative paths.

Do not modify any operational agent or skill definition.

If operational configuration differs from the validated
architecture, stop and report the discrepancy.

## 5. Experimental and Scientific Consistency

Review the complete LAB-012 and LAB-013 experimental
history against its subsequent documentation.

Confirm that all four experimental configurations,
measurements, observed behaviors, and limitations are
preserved accurately.

Verify that no current document claims:

- Experimentally proven superiority of Configuration C.
- Experimentally proven superiority of Configuration D.
- Guaranteed token savings from explicit skill association.
- Guaranteed exclusive skill access.
- Universally necessary or ineffective skill associations.
- Statistically established results from single executions.

Confirm that the approved selection of Configuration C
is presented as an architectural preference rather than
a scientific conclusion.

Preserve the user's freedom to choose Configuration D.

Verify that the distinction between observed resource
differences and established causal explanations is
maintained in current documentation.

Do not rewrite historical experimental records, even if
their wording reflects an earlier development stage.

If a historical statement requires qualification,
record the clarification in the new LAB-016 review
rather than altering the original historical record.

## 6. Runtime Validation Consistency

Cross-check every current runtime validation claim
against the LAB-015 evidence audit.

Confirm that documented V1.1 results include:

- Native discovery of all four persistent subagents.
- Native CLI selection of lab-orchestrator.
- Successful integrated native delegation.
- Independent worker execution.
- Successful inter-agent message delivery.
- Native skill discovery and actual skill access.
- Independent verifier execution.
- Correct rejection of the false viewport claim.
- Direct minimizer execution by the orchestrator.
- Monitor's simulated anomaly diagnosis.
- Preservation of the controlled fixture.
- Four subagent invocations and two skill executions.
- Zero retries, recursive delegations, repeated polling,
  shell commands, and file modifications during LAB-015A.

Ensure that minor discrepancies identified by LAB-015B
remain accurately documented.

Do not convert the preliminary runtime report into
a stronger claim than the independently audited result.

Verify that:

- V1.0 IDE validation remains historical evidence.
- V1.1 interactive CLI validation remains separately
  identifiable.
- The two versions are not presented as interchangeable
  validation environments.

## 7. Limitations and Permission Boundaries

Ensure that current documentation explicitly preserves
the following untested or unverified areas:

- Full headless CLI delegation.
- IDE-versus-CLI parity for V1.1.
- Adversarial permission enforcement.
- Autonomous live anomaly detection.
- Actual stalled-agent recovery.
- Live browser interaction and DOM verification.
- Production-grade reliability.
- Third-party distribution portability, pending LAB-017.

Maintain the distinction between:

- Procedural governance.
- Frontmatter declarations.
- Observed runtime tool exposure.
- Verified tool usage.
- Technical permission enforcement.

Preserve the documented observation that auxiliary
runtime/MCP tools may be exposed outside explicitly
declared frontmatter tool lists.

Do not describe the laboratory as a security sandbox.

Do not imply technical read-only enforcement where
only procedural compliance has been demonstrated.

Do not perform additional experiments to resolve
these documented limitations.

## 8. Quantitative Consistency

Review all quantitative summaries currently presented
in operational or overview documentation.

Cross-check any referenced measurements against
the authoritative LAB-013 and LAB-015 tables.

Confirm that:

- Input, output, cache-read, and cache-write tokens
  remain separate.
- Missing metrics are not silently replaced with zero.
- Token measurements are not presented as billing
  or account-quota measurements.
- Concurrent execution durations are not incorrectly
  summed as overall wall-clock duration.
- Single-worker experiments are not directly ranked
  against the integrated workload as equivalent tests.

Do not repeat the complete historical transcript audit.

Recalculate values only when necessary to verify
a current documented numerical claim.

## 9. Operational Documentation Independence

Verify that normal laboratory execution does not
require loading:

- Historical prompts.
- Research studies.
- Architectural decision records.
- Historical validation archives.
- Test-plan answer keys.

Identify the complete operational dependency chain
for the future lightweight distribution package.

Check whether the following proposed package contents
are sufficient to preserve the validated configuration
and its required operational instructions:

- .agents/
- AGENTS.md
- docs/orchestration.md
- Future installation and usage instructions

Identify any additional operational dependencies
using actual file references.

Distinguish required runtime files from optional
research and development documentation.

Check for absolute paths, workspace-specific assumptions,
hardcoded personal references, or dependencies on
the original repository location.

Identify whether the repository contains an existing
LICENSE file or explicit reuse terms.

Record its presence or absence without drawing legal
conclusions or selecting a license on the user's behalf.

Do not create a license during this task.

Do not create the ZIP, installation instructions,
installer, packaging script, or GitHub Release.

Distribution validation belongs to LAB-017.

## 10. README and Operational Documentation Review

Ensure that the README accurately communicates:

- Project purpose.
- V1.1 architecture.
- Agent responsibilities.
- Skill responsibilities.
- Explicit default Configuration C.
- Reversible Configuration D instructions.
- How to select the dedicated CLI orchestrator.
- Tested runtime environment and validation scope.
- Intended on-demand usage.
- Resource-conscious governance.
- Known limitations.
- Current release-candidate status.
- Separation between operational configuration
  and historical research documentation.

Ensure that relative documentation links resolve
to actual tracked files.

Review terminology and consistency across README.md,
AGENTS.md, and docs/orchestration.md.

Make only necessary documentation corrections.

Do not introduce newly invented procedures,
unsupported instructions, performance promises,
or additional agent responsibilities.

Keep operational instructions concise and avoid
duplicating entire historical research records.

## 11. Historical Integrity

The following must remain unchanged:

- All archived prompts predating LAB-016.
- The LAB-013 experimental study.
- The LAB-014 architectural decision record.
- All existing historical validation entries.
- All test fixtures.
- All agent definitions.
- All skill definitions.

Document historical qualifications through an
append-only review entry.

Do not rewrite previous prompts or experimental results.

Do not erase superseded historical observations.

If resolving a discrepancy requires changing the
approved architecture or historical evidence,
stop and request user direction.

## 12. Review Record and Prompt Archive

Create:

docs/reviews/016-final-consistency-review.md

For every reviewed category, record:

- Scope reviewed.
- Evidence inspected.
- PASS, MINOR, BLOCKING, or NOT_APPLICABLE status.
- Any discrepancy detected.
- Any authorized correction performed.
- Remaining limitations.
- Readiness for distribution packaging.

Include an explicit summary of:

- Current operational files required for distribution.
- Any additional dependency identified.
- Existing license or reuse-term status.
- Items remaining outside validated scope.

Keep the review factual and avoid duplicating
the complete research archive.

Archive this entire prompt verbatim as:

docs/prompts/016-final-consistency-review.md

Append a concise LAB-016 review outcome to:

docs/validation.md

Preserve all previous validation entries verbatim.

## 13. Authorized Change Boundaries

Authorized paths:

- README.md, only if a correction is necessary.
- AGENTS.md, only if a correction is necessary.
- docs/orchestration.md, only if a correction is necessary.
- docs/validation.md, append-only.
- docs/reviews/016-final-consistency-review.md
- docs/prompts/016-final-consistency-review.md

Do not modify any other file.

Any correction to operational instructions must preserve
the behavior and constraints of the validated configuration.

If an operational instruction requires a substantive
behavioral change, stop and request user approval.

No:

- Subagent invocations
- Skill executions
- Runtime experiments
- New agents or skills
- Operational agent configuration changes
- External dependencies
- Global configuration changes
- Packaging operations
- GitHub operations
- Remote Git operations
- Branch merging
- Release creation

## 14. Final Quality Control

Verify:

[ ] All architecture claims match current configuration.
[ ] Exactly five agent definitions and two skills remain.
[ ] Configuration C remains unchanged.
[ ] Configuration D remains accurately documented.
[ ] All experimental records remain unchanged.
[ ] Scientific neutrality is preserved.
[ ] Runtime claims match LAB-015 audited evidence.
[ ] V1.0 and V1.1 validation scopes remain distinct.
[ ] Known limitations are accurately documented.
[ ] No unsupported permission-enforcement claims exist.
[ ] Quantitative claims are consistent with archived evidence.
[ ] Operational dependencies are identified.
[ ] Historical research loading is not required for normal use.
[ ] All relevant relative documentation links resolve.
[ ] Existing license or reuse-term status is recorded.
[ ] Historical validation entries remain unchanged.
[ ] Fixture and operational definitions remain unchanged.
[ ] No credentials, account identifiers, private paths,
    conversation IDs, raw transcripts, or unintended
    personal information are present in tracked files.
[ ] Only authorized paths have changed.
[ ] Prompt archive is verbatim.
[ ] git diff --check passes.

If a blocking inconsistency cannot be resolved within the
authorized documentation scope, stop and report it.

Do not expand the task scope.

## 15. Commit

If all blocking issues have been resolved within the
authorized scope, create one local commit:

docs: review v1.1 documentation and consistency

Do not push or merge.

## 16. Final Report

Return:

1. Baseline verification.
2. Review coverage.
3. Category-level review results.
4. Discrepancies found.
5. Corrections performed, if any.
6. Scientific neutrality assessment.
7. Runtime claim consistency assessment.
8. Operational distribution dependencies.
9. Existing license or reuse-term status.
10. Remaining limitations.
11. Files created or modified.
12. Quality control outcome.
13. Commit hash and message.
14. Branch and working tree status.

Explicitly distinguish documentation review results
from runtime validation results.

Conclude with readiness for LAB-017 distribution packaging
or identify any unresolved blocking issue.
