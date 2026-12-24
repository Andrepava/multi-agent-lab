# LAB-012D — Skill Association Control

Verify branch `feat/v1.1`, HEAD `8eb0cc7`, and a clean working tree.

Remove only the following frontmatter field from `.agents/agents/design-critic.md`:

```yaml
skills:
  - ../skills/web-improvement-coach
```

Preserve `excludeDefaultComponents: false`, the explicit tool allowlist, command execution policy, and all Markdown instructions.

Append the Configuration C results to docs/validation.md:

- Native skill discovery succeeded.
- The worker reported accessing SKILL.md using read_file.
- Three prioritized improvements were produced using the skill procedure.
- Delegation succeeded with the inherited Neon High model.
- Configuration D, without explicit skill association but with default components included, remains untested.

Archive this prompt as `docs/prompts/012D-skill-association-control.md`.

Perform static validation only and commit:

`test(agents): isolate explicit skill association effect`

No agent invocations, other configuration changes, dependencies, global settings changes, or remote operations.

Report the result and stop.
