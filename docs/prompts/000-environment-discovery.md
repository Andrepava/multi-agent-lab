# Environment Discovery — Multi-Agent Lab

Perform a minimal capability assessment of the current Antigravity IDE environment.

## Objectives

- Identify support for native and custom subagents.
- Check whether `define_subagent` and `invoke_subagent` are available.
- Identify the supported workspace locations for agents, skills, and rules.
- Determine which subagent execution states and communication mechanisms are observable by the parent agent.

## Runtime validation

If supported, define a temporary custom subagent named `lab-probe` with the sole responsibility of returning the exact string `LAB_PROBE_OK`.

Invoke it once through the native delegation mechanism.

If temporary custom subagents are unavailable, attempt one equivalent test using a built-in subagent.

Do not simulate delegation within the main conversation. If actual delegation is unavailable, report it explicitly.

## Constraints

- Read-only assessment.
- Maximum one subagent invocation.
- No recursive delegation.
- No persistent file creation or modification.
- No dependency installation.
- No external API calls.
- Stop after the test.

## Output

Return a concise factual report containing:

1. IDE version, if observable.
2. Available delegation tools.
3. Custom subagent support.
4. Supported configuration paths.
5. Observable subagent states and communication capabilities.
6. Runtime test result: PASS, FAIL, or NOT SUPPORTED.
7. Observable evidence of a separate subagent execution.
8. Remaining uncertainties.

Distinguish verified runtime capabilities from assumptions and documented capabilities.
