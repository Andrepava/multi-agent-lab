# LAB-001 — Persistent Agent Discovery Preparation

## Objective

Prepare a minimal persistent custom subagent discovery test and establish a historical prompt archive.

## Instructions

1. Create `docs/prompts/000-environment-discovery.md` containing the original Environment Discovery prompt verbatim.
2. Create `docs/prompts/001-persistent-discovery-preparation.md` containing this prompt verbatim.
3. Create `docs/validation.md` containing a concise factual summary of the previous Environment Discovery Report, including verified capabilities, test outcome, and remaining uncertainties. Exclude private paths, conversation identifiers, and raw transcripts.
4. Create `.agents/agents/persistence-probe.md` with the following content:

```markdown
---
name: persistence-probe
description: Temporary diagnostic agent for native workspace discovery testing.
mainAgent: false
subagent: true
excludeDefaultComponents: true
tools:
  - send_message
commandExecutionPolicy: "off"
---

Send the exact string LAB_PERSISTENCE_7F3A_OK to the parent agent using send_message, then stop.

Do not perform any other action.
```

## Constraints

- Workspace-local changes only.
- Do not modify global configuration.
- Do not initialize Git yet.
- Do not invoke or dynamically register any subagents.
- Do not create additional files.
- Do not install dependencies.

## Output

Report the files created, their purpose, and any deviation from these instructions.

Stop after preparation.
