# LAB-018 — Final Release Closure

## 1. Objective

Complete Multi-Agent Lab V1.1 local release closure following
the successful LAB-017B distribution portability smoke test.

Archive the portability evidence, align the final documentation,
verify distribution package integrity, and prepare the
repository for user-controlled publication.

The operational architecture is frozen.

Do not introduce new functionality or execute new experiments.

## 2. Expected Repository Baseline

Branch: feat/v1.1
HEAD: b026f8c
Working tree: clean

Confirm the expected source repository before making changes.

Ensure that the active workspace is the original development
repository, not the extracted portability-workspace.

If the baseline differs, stop and report the discrepancy.

Do not switch branches or restore files automatically.

## 3. Portability Evidence Recovery

Recover the complete submitted LAB-017B runtime prompt
and relevant execution evidence from the existing local
Antigravity CLI records.

Use the local conversation identifier supplied in the
LOCAL-ONLY LOOKUP APPENDIX.

Identify the corresponding primary orchestrator conversation
through the recorded parent-child session relationship.

Review only the two relevant conversations:

- lab-orchestrator
- design-critic

Confirm that both belong to the same LAB-017B execution
in the external portability-workspace.

Inspect only necessary structured metadata, tool calls,
tool results, message delivery records, and final reports.

Do not reproduce raw transcripts, private reasoning,
private absolute paths, conversation identifiers,
or unrelated personal information.

If evidence cannot be recovered, report the limitation
rather than inventing or reconstructing missing events.

## 4. Portability Smoke-Test Audit

Verify from the recovered evidence:

- Dedicated lab-orchestrator selection.
- Native discovery of all four persistent subagents.
- Discovery of both workspace-local laboratory skills.
- Availability of native delegation and messaging.
- Exactly one design-critic invocation.
- Model and workspace inheritance.
- Native delivery of the actual subagent report.
- Native discovery of web-improvement-coach by design-critic.
- Actual read_file access to the installed SKILL.md.
- Actual inspection of the temporary HTML and CSS fixture.
- Application of the skill procedure.
- Absence of retries, recursive delegation, and fallback
  agent registrations.

Confirm whether recorded file access remained within
the intended portability workspace.

Distinguish workspace-local operational files from
host-level runtime metadata and storage.

Do not claim independence from the host runtime,
global skill discovery, or global MCP configuration.

Confirm that the original development repository and
historical research archive were not accessed through
recorded execution tool calls.

Confirm that no unauthorized file modifications or
shell commands occurred.

Do not invoke additional agents, skills, or verifier.

This audit concerns package operation and portability,
not an independent re-evaluation of every website finding.

Record a qualified PASS, PARTIAL, FAIL, or BLOCKED verdict
based on recovered evidence.

If a material portability failure is identified, stop
and report it instead of declaring the release ready.

## 5. Prompt Archive

Create:

docs/prompts/017B-portability-smoke-test.md

Recover the exact submitted runtime prompt from the
primary orchestrator's recorded user input.

Archive it verbatim.

Do not include local conversation identifiers, raw
transcript material, or surrounding private runtime context.

If the original prompt cannot be recovered exactly,
request the original from the user.

Do not create a reconstructed substitute.

## 6. Post-Execution Integrity Verification

Verify that the source repository remains unchanged
from baseline b026f8c before documentation edits.

Compare all eleven packaged files against the
corresponding canonical repository files.

Compare the extracted workspace's operational files
against the original package.

Verify that the temporary HTML/CSS test fixtures
remain unchanged.

Identify any unexpected workspace files or modifications.

The original ZIP expected SHA-256 is:

e8680e656c413fdd8f2f284da62c186cab3a951fe340587f713e63eabfc29a82

Verify the archive against this digest.

Do not modify or delete existing portability test evidence.

## 7. Final Documentation Alignment

Update only README.md and INSTALL.md where necessary
to reflect the completed portability smoke test.

State that:

- V1.1 integrated validation was performed in the
  interactive Antigravity CLI environment.
- The lightweight distribution was statically verified.
- Package portability was exercised in an independent
  workspace on the same host.
- The portability test used one Design Critic invocation
  and web-improvement-coach execution.
- All four subagents and both laboratory skills were
  natively discovered.
- Other component executions were covered by the
  separate integrated LAB-015 validation.

Do not describe LAB-017B as a repeat of full integrated
runtime validation.

Do not claim installation on a different physical machine,
clean user profile, different operating system, or
universal Antigravity compatibility.

Preserve all known operational and security limitations.

Remove outdated statements that package portability
validation is still pending, only where the actual
audited result supports updating them.

Present V1.1 as complete and ready for user-controlled
publication if the final checks pass.

Do not claim the GitHub Release has already been published.

Preserve the exact MIT copyright attribution:

Copyright (c) 2026 Andrea Pavanello

Preserve scientific neutrality and Configuration C
as the approved default, with D as an alternative.

## 8. Final Distribution Package

Preserve the exact eleven-file package specification
established in LAB-017A.

If INSTALL.md requires a documentation-only update:

- Regenerate the ZIP from the final canonical files.
- Keep the original portability test evidence unchanged.
- Verify that all nine operational files and LICENSE
  remain byte-for-byte identical to the tested package.
- Verify the updated archive inventory and byte integrity.
- Compute the final ZIP size and SHA-256.
- Replace only the intended distribution ZIP after
  successful static verification.

Record both the tested package digest and the final
distribution digest if they differ.

Explain that the final package differs only in the
installation document, if this is the case.

Do not repeat runtime testing for a documentation-only
INSTALL.md update.

If any operational file or LICENSE differs unexpectedly,
stop and report the discrepancy.

Do not introduce a permanent packaging script.

Do not commit the ZIP or extracted workspace.

## 9. Final Validation Archive

Append LAB-017B and LAB-018 entries to:

docs/validation.md

Include:

- Portability smoke-test procedure.
- Independently recovered execution evidence.
- Native discovery results.
- Actual delegation and skill execution.
- Source-only assessment boundary.
- Workspace and package integrity verification.
- Portability verdict and limitations.
- Final distribution file inventory.
- Tested and final ZIP digests, where applicable.
- Final ZIP size.
- Local release readiness.

Where relevant, recover a concise resource accounting
summary from the existing execution metadata.

Do not initiate a new benchmark or comparative study.

Preserve the existing historical and anonymized records.

Archive this complete task prompt as:

docs/prompts/018-release-closure.md

Omit only the marked LOCAL-ONLY LOOKUP APPENDIX.

Record the omission without reproducing the lookup data.

## 10. Authorized Changes

Authorized tracked paths:

- README.md
- INSTALL.md
- docs/validation.md
- docs/prompts/017B-portability-smoke-test.md
- docs/prompts/018-release-closure.md

Authorized external output change:

- Regeneration of the existing distribution ZIP,
  only if INSTALL.md requires updating.

Do not modify any other file.

Specifically preserve:

- All five agent definitions.
- Both skill definitions.
- AGENTS.md.
- docs/orchestration.md.
- LICENSE.
- Controlled source fixtures.
- Historical research and decision documents.
- Codex independent review archive.
- Previously archived prompts.

No:

- New agent invocations.
- Skill executions.
- Additional experiments.
- Architecture changes.
- New dependencies.
- Global configuration changes.
- History rewriting.
- Git tag creation.
- Branch merging.
- GitHub operations.
- Remote operations.
- Release creation.

## 11. Final Quality Control

Verify:

[ ] LAB-017B prompt archived exactly.
[ ] Portability outcome supported by recovered evidence.
[ ] Exactly one native worker invocation.
[ ] Skill discovery and execution accurately distinguished.
[ ] Original source repository preserved.
[ ] Extracted operational configuration unchanged.
[ ] Source and portability fixtures preserved.
[ ] All five agents and two skills remain unchanged.
[ ] Configuration C remains the default.
[ ] Configuration D remains documented.
[ ] MIT license unchanged.
[ ] Andrea Pavanello attribution preserved.
[ ] Scientific neutrality maintained.
[ ] Runtime and security limitations preserved.
[ ] Codex independent review remains archived.
[ ] Final ZIP contains exactly eleven expected files.
[ ] Package files match final canonical repository files.
[ ] Any package digest change is accurately documented.
[ ] Historical validation records preserved.
[ ] No unintended sensitive information introduced.
[ ] Only authorized paths modified.
[ ] git diff --check passes.

If a blocking issue is detected, stop and report it.

Do not expand the architecture or initiate new tests.

## 12. Commit

After successful closure validation, create one local commit:

docs(release): finalize multi-agent lab v1.1

After committing, confirm that all eleven packaged files
match their final committed canonical versions.

Do not push, merge, or tag.

Publication will be performed manually by the user.

## 13. Final Report

Return:

1. Starting repository baseline.
2. Portability evidence audit result.
3. Post-execution integrity result.
4. Final V1.1 validation scope.
5. Documentation alignment.
6. Final distribution ZIP location.
7. Exact eleven-file inventory.
8. Final ZIP size and SHA-256.
9. Whether the ZIP changed after the portability test.
10. Remaining documented limitations.
11. Files created or modified.
12. Final quality-control result.
13. Commit hash and message.
14. Branch and working tree status.
15. Readiness for manual publication.

Do not claim that remote publication has occurred.

Stop after completing local release closure.

---

> **Archive Note:** The original prompt included a `LOCAL-ONLY LOOKUP APPENDIX` containing a local conversation identifier and local host paths used exclusively for read-only evidence recovery and external distribution verification. That appendix and its lookup values were intentionally omitted from this archived prompt.
