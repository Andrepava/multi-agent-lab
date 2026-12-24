# LAB-011R2 — Explicit Orchestrator Tools

Verify branch `feat/v1.1`, HEAD `af006b8`, and a clean working tree.

Add only the following frontmatter field to `.agents/agents/lab-orchestrator.md`:

```yaml
tools:
  - read_file
  - invoke_subagent
  - manage_subagents
  - send_message
```

Preserve the existing agent dependencies, instruction body, and all other configuration.

Append the following observed results to docs/validation.md:

- Explicit agent dependencies did not resolve blocked delegation in the custom main agent.
- In the default interactive Antigravity CLI 1.6.4 session, invoke_subagent and manage_subagents were exposed and all four persistent workspace subagents were discovered.
- The explicit tool list is a provisional compatibility hypothesis based on observed native tool identifiers.

Do not claim runtime enforcement or successful delegation until tested.

Archive this prompt as `docs/prompts/011R2-orchestrator-tools.md`.

Perform static validation only and commit:

`fix(agents): configure orchestrator delegation tools`

Do not invoke agents, associate skills, modify global settings or perform remote operations.

Report the result and stop.
