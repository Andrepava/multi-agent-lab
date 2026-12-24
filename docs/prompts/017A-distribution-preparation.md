# LAB-017A — Release Preparation and Distribution Packaging

## 1. Objective

Complete the approved documentary remediation following
the independent LAB-016R Codex CLI review.

Archive the independent review, establish the approved MIT
license, prepare installation instructions, and generate
the lightweight Multi-Agent Lab V1.1 distribution package.

The operational architecture is frozen.

Do not introduce new functionality or repeat previous experiments.

## 2. Expected Repository Baseline

Branch: feat/v1.1
HEAD: a21acd5
Working tree: clean

Verify the expected baseline before making modifications.

If the baseline differs, stop and report the discrepancy.

Do not restore files automatically or switch branches.

## 3. Independent Review Archive

Recover the complete original LAB-016R user prompt and final
review report from the local Codex CLI session.

The session can be identified by:

- Task identifier: LAB-016R
- Prompt title: Independent Repository Review
- Repository baseline: a21acd5
- Final report title: LAB-016R — Revisione tecnica indipendente
- Final distribution verdict: READY_WITH_CONDITIONS

Locate the relevant records in the configured local Codex
session storage.

The default user-level Codex storage and any configured
CODEX_HOME may be considered as lookup locations.

Access only the matching review session and the user prompt
and final assistant report required for archival.

Do not inspect unrelated conversations or private reasoning.

Do not archive raw session files or tool execution logs.

Create:

docs/prompts/016R-independent-review.md

docs/reviews/016R-independent-review.md

Preserve the actual user prompt and complete final review
report verbatim.

Check both documents for unintended sensitive information.

If the exact originals cannot be recovered, stop before
performing repository modifications and request the original
texts from the user.

Do not reconstruct the report from summaries.

## 4. Approved Decisions

The user has explicitly approved:

- Acceptance of LAB016R-01 through LAB016R-06 as
  documentation remediation findings.
- Preservation of LAB016R-07 as an optional future
  clarification, without implementing it.
- Anonymization of historical local conversation identifiers
  in the current tracked documentation.
- Preservation of the existing Git history without rewriting.
- Adoption of the standard MIT License.
- Copyright holder: Andrea Pavanello.
- Copyright year: 2026.
- Creation of the lightweight distribution ZIP.

These decisions must be recorded in the validation archive.

Do not interpret the approval as authorization to change
agent behavior, introduce new dependencies, or expand
the architecture.

## 5. Documentary Remediation

### 5.1 LAB016R-01 — Experimental Causal Wording

Add a prominent interpretive clarification to:

docs/experiments/skill-discovery-study.md

Distinguish:

- Measured token and elapsed-time differences.
- Observed correlations between model turns.
- Hypothesized explanations for generation variability
  and cache behavior.
- Causal mechanisms that remain unverified.

Explicitly state that the single execution per configuration
does not establish:

- A definitive stochastic mechanism.
- A proven cache eviction or TTL mechanism.
- Repeatability of observed resource differences.
- A causal efficiency advantage of either configuration.

Preserve the existing experimental tables, measurements,
original historical analysis, and configuration matrix.

Do not replace or selectively remove historical results.

The clarification must be visible to a reader accessing
the research study independently of other review documents.

Do not repeat the research experiment.

### 5.2 LAB016R-02 — Historical Conversation Identifiers

Identify the historical local conversation identifiers
in the LAB-002 section of:

docs/validation.md

Replace only the identified conversation identifiers with
consistent neutral labels distinguishing:

- Parent conversation.
- Persistence-probe subagent conversation.

Preserve all relevant evidence of distinct agent execution,
message delivery, state transitions, and token accounting.

Do not reproduce the original identifiers elsewhere.

Record this explicitly as an authorized narrow exception
to the historical append-only policy.

Do not characterize opaque conversation identifiers
as credentials without supporting evidence.

Verify that the current tracked documentation no longer
contains those identifiers.

Preserve the original Git history.

Do not perform:

- Git history rewriting.
- Commit amendment.
- Rebasing.
- Filter-branch or filter-repo operations.
- Force pushes.
- Remote operations.

Document that the historical identifiers originated in the
previously published V1.0 history and may remain accessible
through historical commit versions.

Do not claim that current-file anonymization removes them
from the repository's entire Git history.

The existing Git author and committer metadata is outside
the scope of this remediation.

Do not modify Git identity settings.

### 5.3 LAB016R-03 — V1.0 Fresh-Session Validation

Clarify in the current README validation summary that:

- LAB-007 and LAB-008 executed in continuing sessions.
- Fresh-session discovery was subsequently verified
  separately in LAB-009.

Preserve the existing functional validation results.

Do not imply that integrated V1.0 execution and cold
discovery were demonstrated in the same session.

### 5.4 LAB016R-04 — Worker Terminology

Record a clarification in the validation archive:

The LAB-015 aggregate comprises four subagents:

- Two workers.
- One verifier.
- One monitor.

The historical heading referring to four workers is
terminologically imprecise.

The original invocation counts, token measurements,
and resource totals remain correct.

Do not modify the numerical results.

### 5.5 LAB016R-05 — Historical Monitor Tools

Add a clarification to the research study identifying
the Monitor's distinct V1.0 frontmatter configuration:

- Monitor explicitly declared send_message only.
- Other relevant V1.0 subagents declared read_file
  and send_message.

Distinguish declared tools from runtime tool exposure.

Do not modify any agent definition.

### 5.6 LAB016R-06 — CSS Link State Observations

Add a clarification to the research study distinguishing:

- Absence of explicit custom hover and focus-visible
  declarations in the inspected CSS.
- Actual browser-provided default interactive states.
- Visible link underlining in the existing screenshot.

Do not claim that interactive feedback is absent merely
because custom CSS rules are absent.

Live interaction behavior remains unverified.

### 5.7 LAB016R-07 — Optional Governance Clarification

Record the finding as acknowledged but not implemented.

Do not change existing governance or orchestration limits.

## 6. MIT License

Create a root-level file:

LICENSE

Use the complete standard MIT License text corresponding
to SPDX identifier MIT.

Use exactly the following copyright attribution:

Copyright (c) 2026 Andrea Pavanello

Do not replace the name with a username or pseudonym.

Do not modify the standard license permissions, conditions,
warranty disclaimer, or liability disclaimer.

Do not introduce additional licensing conditions.

Apply the approved license to the original project contents
and associated documentation.

Add a concise MIT license reference and relative LICENSE
link to README.md.

The authorized copyright-holder name is intentional public
attribution and must not be classified as unintended
personal information during hygiene checks.

Include the identical LICENSE file in the distribution ZIP.

## 7. Canonical Installation Guide

Create:

INSTALL.md

The guide must be concise, practical, and suitable for
a third-party user who has not read the research archive.

Include the following sections.

### 7.1 Purpose and Prerequisites

Describe the laboratory as an on-demand multi-agent
analysis configuration for compatible Antigravity
environments.

Identify:

- Required native persistent agent support.
- Required main-agent selection support.
- Required native subagent delegation and messaging.
- Required skill discovery support.
- Model/account requirements as environment-dependent.

Do not claim universal compatibility with other AI
development environments.

Distinguish configuration portability from proven
cross-platform runtime compatibility.

Do not require a particular model subscription or
experimental model unless technically established.

### 7.2 Installation

Explain how to extract the package while preserving
its relative directory structure.

The installation destination is the intended project's
workspace root.

Before copying anything, instruct the user to check for
conflicts involving:

- Existing AGENTS.md.
- Existing docs/orchestration.md.
- Existing .agents directory contents.
- Agent definitions with identical names.
- Skill definitions with identical names.
- Existing workspace governance and global configurations.

Explicitly prohibit blindly overwriting existing project
instructions or unrelated configuration files.

Explain how to integrate the laboratory's AGENTS.md
instructions into an existing compatible AGENTS.md.

If governance conflicts cannot be reconciled, instruct
the user to stop installation and resolve the conflict.

Do not propose overwriting an unrelated existing LICENSE
file in the destination project.

The included LICENSE concerns Multi-Agent Lab itself.

Do not imply that installing the laboratory changes
the license of the destination project.

### 7.3 Initial Discovery

Explain how to start a fresh Antigravity CLI session
from the destination workspace.

Document the previously verified main-agent listing
command:

agy agents

Clarify that the listing should expose lab-orchestrator
as a selectable main agent.

Do not claim that the CLI main-agent list must contain
all four subagents.

Explain that subagent and skill discovery should be
checked from the selected main-agent session.

Document the direct interactive invocation:

agy --agent lab-orchestrator

Where agy is not available on PATH, explain that the user
must invoke the locally installed CLI executable.

A Windows PowerShell example may be included without
embedding private usernames or absolute machine-specific
paths.

Do not prescribe a mandatory global installation.

### 7.4 Normal Usage

Provide two short example requests:

- Focused technical website inspection.
- Combined technical and design review with verification
  when appropriate.

Explain that the orchestrator selects only the required
agents and skills according to the task and governance.

Preserve the read-only procedural analysis scope.

Warn that multi-agent execution may consume substantially
more model resources than ordinary single-agent analysis.

Do not provide guaranteed token or cost estimates.

### 7.5 Skill Configuration

Document Configuration C as the package default.

Explain how to switch to Configuration D by removing
only the explicit skills field from design-critic.md,
while preserving excludeDefaultComponents: false.

Explain how to restore Configuration C.

Do not claim either configuration is experimentally
superior.

### 7.6 Usage Limitations

State the currently established limitations, including:

- Procedural governance is not a security sandbox.
- Technical permission enforcement has not been
  adversarially tested.
- Monitor has been validated for simulated diagnosis,
  not autonomous live monitoring or real stalled-agent
  recovery.
- Live browser interaction has not been validated.
- Unverified execution environments are not guaranteed
  to be compatible.

Distinguish the previously audited integrated CLI run
from the package portability check that remains pending.

Do not claim that package runtime validation has already
been performed.

### 7.7 Removal

Explain how to remove the laboratory without deleting
unrelated project instructions or configurations.

Only remove files introduced by this package.

If AGENTS.md instructions were merged, remove only the
laboratory-specific additions.

Do not recommend deleting an entire shared .agents
directory or existing project configuration.

### 7.8 License

Reference the included MIT license and its copyright holder.

## 8. Distribution Package Specification

Create a ZIP named:

multi-agent-lab-v1.1.zip

Generate the archive directly from the current canonical
repository files.

The ZIP must contain exactly eleven files:

1. AGENTS.md
2. INSTALL.md
3. LICENSE
4. docs/orchestration.md
5. .agents/agents/lab-orchestrator.md
6. .agents/agents/bug-hunter.md
7. .agents/agents/design-critic.md
8. .agents/agents/verifier.md
9. .agents/agents/monitor.md
10. .agents/skills/web-improvement-coach/SKILL.md
11. .agents/skills/minimizer/SKILL.md

Directory entries are permitted but do not count as files.

Preserve all relative paths exactly.

The .agents directory must be at the archive root.

Do not introduce an enclosing repository directory
that changes the expected extraction layout.

Do not include:

- .git
- README.md
- Historical prompts
- Research studies
- Validation archives
- Review reports
- Architectural decision records
- Test fixtures
- Screenshots
- Machine-specific configuration
- Logs
- Temporary files
- Additional dependencies

Do not create a duplicated operational configuration
inside the repository.

Do not introduce a permanent packaging script.

Use available standard local ZIP facilities and verify
that the dot-prefixed .agents directory is included.

Do not install packaging dependencies.

## 9. External Distribution Workspace

Create a dedicated distribution output directory outside
the source Git repository, adjacent to the repository:

multi-agent-lab-v1.1-distribution

Place the generated ZIP inside that directory.

Create a new, empty portability test directory within it:

portability-workspace

If the distribution destination already exists,
stop and request user direction.

Do not overwrite or delete existing external files.

Extract the generated ZIP into portability-workspace.

Verify that the extracted files have the expected
operational layout and contents.

Confirm that the test directory is outside the original
laboratory repository.

Identify any relevant ancestor workspace customization
that could affect the subsequent portability test.

Do not modify global or ancestor configurations.

After verifying the extracted package contents, copy
the original fixture HTML and CSS into the separate test
workspace at:

tests/fixture/index.html
tests/fixture/style.css

These are temporary portability-test inputs only.

Verify that they were not included in the ZIP.

Do not modify the source repository fixture.

Do not invoke any agents or skills in the test workspace.

The runtime portability test will be performed separately
by the user in LAB-017B.

## 10. Package Static Validation

Independently verify:

- Exact ZIP file inventory.
- Absence of unintended archive entries.
- Presence of the .agents directory.
- Correct relative paths.
- No unsafe extraction paths.
- Successful extraction into the separate workspace.
- Byte-for-byte equivalence between archived files
  and their canonical source files.
- Correct resolution of agent dependencies.
- Correct resolution of the Design Critic skill association.
- Presence and identity of LICENSE and INSTALL.md.
- No dependency on excluded research documentation.
- No unintended sensitive information in package contents.

Compute and record:

- ZIP file size in bytes.
- ZIP SHA-256 digest.
- Archived file count.
- Extracted file integrity result.

Record static packaging validation as PASS only if
all required checks succeed.

Do not describe successful file extraction as proof
of successful native runtime discovery or delegation.

## 11. Archive and Documentation

Archive this complete task prompt verbatim as:

docs/prompts/017A-distribution-preparation.md

Append a new factual LAB-017A entry to:

docs/validation.md

Include:

- Independent review archive references.
- Finding disposition for LAB016R-01 through LAB016R-07.
- Authorized historical anonymization exception.
- Explicit preservation of Git history.
- MIT licensing decision and copyright attribution.
- Installation guide creation.
- Package inventory.
- ZIP size and SHA-256.
- Static extraction and integrity validation result.
- Pending runtime portability verification.

Do not record private absolute output paths in tracked
documentation.

The final local task report may identify the actual
output location for the user's convenience.

Update README.md to link the installation guide and
license.

Maintain release-candidate status until the subsequent
runtime portability check and final closure.

Do not claim that the GitHub Release already exists.

## 12. Authorized Changes

Authorized tracked paths:

- README.md
- LICENSE
- INSTALL.md
- docs/experiments/skill-discovery-study.md
- docs/validation.md
- docs/prompts/016R-independent-review.md
- docs/reviews/016R-independent-review.md
- docs/prompts/017A-distribution-preparation.md

The research study may receive additive interpretive
clarifications only.

Historical validation records may receive additive
clarifications and the explicitly authorized narrow
conversation-identifier anonymization only.

Authorized external outputs:

- Distribution ZIP.
- Separate extracted portability workspace.
- Temporary fixture copies inside that workspace.

No other tracked files may change.

No:

- Agent configuration changes
- Skill definition changes
- Governance changes
- Orchestration protocol changes
- Source fixture changes
- New agent invocations
- Skill executions
- Repeated experiments
- Global configuration changes
- Additional dependencies
- Git history rewriting
- GitHub operations
- Remote Git operations
- Release creation

## 13. Final Quality Control

Verify:

[ ] LAB-016R prompt and report archived accurately.
[ ] All six accepted findings addressed.
[ ] Optional finding preserved without implementation.
[ ] Experimental measurements and original historical
    analysis preserved.
[ ] Scientific neutrality maintained.
[ ] Historical conversation identifiers anonymized
    without altering their evidential meaning.
[ ] Historical Git commits preserved.
[ ] No claim that previous versions were erased.
[ ] Standard MIT license present.
[ ] Andrea Pavanello copyright attribution exact.
[ ] Installation and removal instructions are non-destructive.
[ ] Configuration C remains unchanged.
[ ] Configuration D remains documented.
[ ] All five agents and both skills remain unchanged.
[ ] Governance and orchestration files remain unchanged.
[ ] Original controlled fixture remains unchanged.
[ ] ZIP contains exactly eleven expected files.
[ ] ZIP files match canonical source bytes.
[ ] Archive paths and extraction validated.
[ ] Separate portability workspace prepared.
[ ] Temporary test fixtures excluded from ZIP.
[ ] SHA-256 and ZIP size recorded accurately.
[ ] No unintended sensitive information introduced.
[ ] Only authorized tracked paths changed.
[ ] New prompt archived verbatim.
[ ] git diff --check passes.

If a blocking issue is detected, stop rather than
expanding the scope or making unauthorized corrections.

## 14. Commit

After successful static validation, create one local commit:

chore(release): prepare v1.1 distribution

Do not commit the generated ZIP, extracted test workspace,
or temporary packaging artifacts.

Verify after committing that all eleven packaged files
match their final committed canonical versions.

Do not push, merge, or create a release.

## 15. Final Report

Return:

1. Starting repository baseline.
2. Independent review archive recovery result.
3. Disposition of all seven Codex findings.
4. Historical identifier anonymization result.
5. Confirmation that Git history was preserved.
6. License and copyright attribution.
7. Installation guide summary.
8. Exact ZIP file inventory.
9. ZIP size and SHA-256.
10. Package static validation outcome.
11. Actual local ZIP output location.
12. Actual local portability workspace location.
13. Remaining runtime portability check.
14. Files created or modified.
15. Commit hash and message.
16. Branch and working tree status.

Explicitly distinguish static distribution validation
from runtime portability validation.

Stop after completing LAB-017A.

Do not initiate LAB-017B automatically.
