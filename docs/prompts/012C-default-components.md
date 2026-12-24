# LAB-012C — Default Components Experiment

## Objective

Determine whether excluding default components prevents native skill discovery within the Design Critic subagent.

## Preflight

Verify branch `feat/v1.1`, HEAD `db607ca`, and a clean working tree.

## Implementation

In `.agents/agents/design-critic.md`, change only:

```yaml
excludeDefaultComponents: true
```

to:

```yaml
excludeDefaultComponents: false
```

Preserve the existing explicit tool allowlist, command execution policy, skill association, and Markdown instructions.

Do not modify any other operational configuration.

## Documentation

Append the following results to `docs/validation.md`:

- Configuration A: no explicit skill association, default components excluded, NOT_AVAILABLE.
- Configuration B: explicit skill association, default components excluded, NOT_AVAILABLE.
- Configuration C: explicit skill association, default components included, runtime validation pending.
- The relationship between default component inclusion and skill availability remains an unverified hypothesis.

Archive this prompt verbatim as `docs/prompts/012C-default-components.md`.

## Validation

Perform static validation only.

Verify that the Design Critic tool allowlist remains unchanged. Do not claim that actual runtime tool restrictions are guaranteed.

Commit:

`test(agents): evaluate default components for skill discovery`

## Constraints

- No agent or skill invocations.
- No additional tools or permission changes.
- No dependencies.
- No global configuration changes.
- No remote operations.

Report the result and stop.
