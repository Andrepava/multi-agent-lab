# LAB-012B — Explicit Skill Association Experiment

Verify branch `feat/v1.1`, HEAD `6de350d`, and a clean working tree.

Add only the following frontmatter field to `.agents/agents/design-critic.md`:

```yaml
skills:
  - ../skills/web-improvement-coach
```

Verify that the relative path resolves to the existing skill directory.

Preserve every other agent instruction, tool allowlist, skill definition, governance document, and fixture.

Append the observed runtime results to docs/validation.md:

- CLI 1.6.4 successfully selected lab-orchestrator and delegated one task to design-critic using invoke_subagent.
- The worker ran with Model: inherit from the Gemini Neon High primary agent.
- Configuration A, without an explicit skill association, returned NOT_AVAILABLE.
- Design Critic produced its ordinary five-finding source-based assessment without applying the skill-specific procedure.
- No additional agents were invoked and no fixture files were modified.
- Configuration B remains untested.

Archive this prompt as `docs/prompts/012-skill-association-experiment.md`.

Perform static validation only and commit:

`test(agents): configure explicit skill association experiment`

Do not invoke agents or skills, expand permissions, create dependencies, modify global settings, or perform remote operations.

Report the result and stop.
