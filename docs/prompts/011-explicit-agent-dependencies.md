# LAB-011R1 — Explicit Agent Dependencies

Verify branch `feat/v1.1`, HEAD `9e40b32`, and a clean working tree.

Add only the following frontmatter field to `.agents/agents/lab-orchestrator.md`:

```yaml
agents:
  - ./bug-hunter.md
  - ./design-critic.md
  - ./verifier.md
  - ./monitor.md
```

Preserve all other content and configurations.

Record the observed CLI results in docs/validation.md: successful main agent discovery and direct selection, but blocked native subagent delegation in both print and interactive modes. Note the reported CLI versions 1.6.3 and 1.6.4.

Treat the explicit agent dependencies as a provisional compatibility hypothesis, not a confirmed fix.

Archive this prompt as `docs/prompts/011-explicit-agent-dependencies.md`.

Perform static validation only and commit:

`feat(agents): declare orchestrator agent dependencies`

No agent invocations, skill associations, tool permission changes, dependencies, global configuration changes, or remote operations.

Report the result and stop.
