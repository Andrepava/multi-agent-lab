# LAB-010 — Dedicated Orchestrator Definition

## Objective

Introduce an explicitly selectable main agent while preserving the validated V1.0 architecture.

## Preflight

Verify branch `main`, HEAD `eb551c2`, synchronization with `origin/main`, and a clean working tree.

Create and switch to the local branch `feat/v1.1`.

## Implementation

Create `.agents/agents/lab-orchestrator.md`:

```markdown
---
name: lab-orchestrator
description: Coordinates bounded multi-agent website analysis and improvement workflows.
mainAgent: true
subagent: false
excludeDefaultComponents: false
tools:
  - read_file
  - invoke_subagent
  - manage_subagents
  - send_message
commandExecutionPolicy: "off"
---

# Responsibility

Act as the primary coordinator of Multi-Agent Lab.

# Procedure

- Follow the workspace governance defined in AGENTS.md.
- Read docs/orchestration.md when multi-agent execution is requested.
- Select only the agents and skills required by the user's objective.
- Delegate focused tasks with explicit boundaries.
- Collect and consolidate evidence-supported results.
- Respect all existing delegation limits and anomaly-handling procedures.
- Request user approval before expanding scope.

# Constraints

- Keep analyzed projects read-only.
- No speculative or recursive delegation.
- No automatic retries or unrestricted review loops.
- Do not modify project files or execute shell commands.
- Do not claim successful verification without evidence.

# Output

Provide a concise final report containing findings, verification outcomes, unresolved issues, and execution limitations.
```

Verify the compatibility of the frontmatter and tool identifiers against the locally available Antigravity customization documentation.

If compatibility cannot be established, stop and report the uncertainty.

## Preserve V1.0

Do not modify the four existing subagents, the two skills, the governance rules, the orchestration protocol, or the test fixture.

Do not associate skills with any agent yet.

## Historical archive

Save this prompt verbatim as `docs/prompts/010-orchestrator-definition.md`.

Append a concise factual discovery record to `docs/validation.md`:

- CLI version: 1.6.3.
- CLI executable available through its absolute path.
- `--agent` and `agents` supported according to local CLI help.
- Initial `agents` command returned no listed agents.
- Dedicated Orchestrator runtime invocation remains untested.

## Validation

Perform static validation only.

If successful, commit:

`feat(agents): add dedicated main orchestrator`

## Constraints

- No agent or skill invocations.
- No global configuration changes.
- No dependencies.
- No remote operations.
- No unrelated modifications.

Report commit, branch, validation result, and working tree status.

Stop after completion.

---

## Revision (User Authorization)

Proceed with LAB-010 using the following revised minimal frontmatter for lab-orchestrator.md:

```yaml
---
name: lab-orchestrator
description: Coordinates bounded multi-agent website analysis and improvement workflows.
mainAgent: true
subagent: false
---
```

Preserve the previously specified Markdown instruction body.

Omit explicit tool allowlists, excludeDefaultComponents, and commandExecutionPolicy for this initial compatibility test. The primary agent will retain its default runtime capabilities, subject to the existing procedural governance constraints.

Do not claim technical enforcement of read-only restrictions.

Record the original compatibility uncertainty and this revision in docs/validation.md. Archive both the original prompt and this revision, then proceed with the remaining LAB-010 instructions.

Runtime compatibility will be verified separately through the actual CLI.

No global configuration changes or remote Git operations.
