# Multi-Agent Lab

A lightweight, reusable multi-agent laboratory developed as an educational exercise for the Boolean AI Web Developer course.

> **Release Status:** V1.0 is locally verified. The current V1.1 configuration on this branch is a **release candidate** pending integrated runtime validation, final documentation review, and distribution verification.

## Project Overview

Multi-Agent Lab demonstrates how a bounded orchestration protocol, specialized AI agents, and reusable skills can cooperate to analyze and improve web projects.

The laboratory is implemented through Markdown instructions and YAML metadata rather than a custom orchestration engine.

## Architecture

Multi-Agent Lab defines a dedicated persistent main orchestrator (`lab-orchestrator`) alongside four specialized subagents. When `lab-orchestrator` is not explicitly selected, the primary agent can act as the orchestrator under `AGENTS.md` and `docs/orchestration.md`.

| Agent | Role | Responsibility |
| --- | --- | --- |
| `lab-orchestrator` | Main agent | Bounded task selection, delegation, coordination, and final reporting |
| `bug-hunter` | Subagent | Technical defect analysis |
| `design-critic` | Subagent | Visual design and usability assessment |
| `verifier` | Subagent | Independent validation of findings |
| `monitor` | Subagent | On-demand execution anomaly diagnosis |

Two reusable skills complement the agent system:

- **Web Improvement Coach (`web-improvement-coach`):** proposes three practical, prioritized website improvements. In the default V1.1 configuration (Configuration C), `design-critic` declares an explicit association with `../skills/web-improvement-coach`. This explicit association reflects an architectural preference and does not imply that `design-critic` is restricted exclusively to that skill; actual skill availability and exposure depend on runtime configuration and the execution environment.
- **Minimizer (`minimizer`):** identifies justified simplifications while preserving required behavior. It remains an independent reusable skill without an agent-specific association under the existing orchestration policy.

## Usage

Open this repository as a workspace in a compatible Antigravity IDE or Antigravity CLI environment.

Operational laboratory configurations are stored under `.agents/`, governed by `AGENTS.md` and `docs/orchestration.md`. Normal laboratory execution does not require loading historical research studies, architectural decision records, development prompts, or validation archives.

### Dedicated Orchestrator in Antigravity CLI

In interactive Antigravity CLI `1.6.4`, direct selection of the dedicated main agent (`--agent lab-orchestrator`) and native single-worker delegation to `design-critic` via `invoke_subagent` have been observed.

Other execution modes—including full headless/non-interactive (`print` mode) delegation after the delegation-tool configuration update, as well as full V1.1 integrated multi-agent runs across all agents and skills—have **not** been independently validated yet.

### Example Requests

- Use Bug Hunter to analyze the specified HTML and CSS files.
- Use Design Critic to evaluate the supplied website screenshot.
- Use Web Improvement Coach to suggest three improvements.
- Use Minimizer to identify unnecessary complexity.
- Perform a multi-agent website audit following the laboratory orchestration protocol.

The orchestrator activates only the components required by the task.

For reuse in another project, transfer the relevant operational configurations and merge the governance instructions with existing project rules. Do not overwrite existing project instructions indiscriminately.

## Configuration Options (Configuration C vs. Configuration D)

The V1.1 default configuration is **Configuration C**, in which `.agents/agents/design-critic.md` sets `excludeDefaultComponents: false` and explicitly declares `skills: [../skills/web-improvement-coach]`.

**Configuration D** (`excludeDefaultComponents: false` with no explicit `skills` association) remains a valid, documented alternative within the tested environment and experimental scope. In the LAB-013 single-run comparative study, both Configuration C and Configuration D discovered, accessed, and applied `web-improvement-coach` with the same discovered skills registry and nearly identical initial input token counts; no statistically supported efficiency conclusion or causal efficiency advantage was established. The choice between Configuration C and Configuration D belongs to the user.

### Switching to Configuration D

1. Open `.agents/agents/design-critic.md`.
2. Remove **only** the following YAML frontmatter field and its value:

```yaml
skills:
  - ../skills/web-improvement-coach
```

3. Preserve `excludeDefaultComponents: false`, all other frontmatter fields, and all Markdown instructions unchanged.
4. Do **not** remove or disable `.agents/skills/web-improvement-coach/SKILL.md`.

### Restoring Configuration C

Reintroduce the exact same `skills` frontmatter field in `.agents/agents/design-critic.md` while keeping `excludeDefaultComponents: false` and all other settings unchanged:

```yaml
skills:
  - ../skills/web-improvement-coach
```

Starting a fresh Antigravity session after editing agent frontmatter is recommended to reproduce the tested initialization conditions (this is a practical recommendation rather than a claim that a fresh session is technically mandatory).

## Resource Management and Tool Boundaries

The laboratory uses procedural governance constraints:

- Selective agent activation.
- Read-only analysis by default.
- Bounded delegation (maximum two worker invocations, one Verifier invocation, and one Monitor invocation per run).
- No recursive delegation.
- No automatic retries or unrestricted revision loops.
- On-demand verification and anomaly diagnosis.

These procedural constraints reduce unnecessary execution but do not constitute a guaranteed token budget.

Permission and tool boundaries distinguish four separate layers:

1. **Procedural restrictions:** Governance and read-only rules defined in `AGENTS.md`, `docs/orchestration.md`, and each agent's Markdown instructions.
2. **Declared tools:** Frontmatter `tools` lists in `.agents/agents/*.md`.
3. **Observed runtime tool exposure:** In LAB-013 CLI `1.6.4` runs, recovered tool declarations for `design-critic` did not include write, edit, command, or delegation tools, while four auxiliary runtime/MCP tools (`manage_task`, `call_mcp_tool`, `list_resources`, `read_resource`) appeared outside its explicit `tools` list under both `excludeDefaultComponents: true` and `false`.
4. **Verified tool usage:** Across observed runs, subagents invoked only allowlisted tools (`read_file`, `send_message`).

The laboratory does **not** claim exclusive runtime tool allowlist enforcement. Observing auxiliary runtime/MCP tool declarations is neither proof of unrestricted permissions nor proof of a security vulnerability, and no adversarial permission-enforcement testing has been performed.

## Validation

### Historical V1.0 Validation

V1.0 was tested in the Antigravity IDE against a controlled HTML/CSS fixture (`tests/fixture/`) containing intentional defects and simplification opportunities:

- All four V1.0 subagents (`bug-hunter`, `design-critic`, `verifier`, `monitor`) and both skills (`web-improvement-coach`, `minimizer`) passed their respective V1.0 functional validation scenarios.
- `verifier` rejected an intentionally false claim, `design-critic` accessed rendered screenshot evidence (`tests/fixture-render.png`), and `monitor` validation used a simulated communication anomaly.
- Fresh-session native discovery of the four V1.0 subagents and two skills was verified in LAB-009.

### V1.1 Release-Candidate Status

V1.1 adds `lab-orchestrator` and adopts Configuration C as the default `design-critic` skill configuration. Interactive Antigravity CLI `1.6.4` selection of `lab-orchestrator`, single-worker delegation to `design-critic`, and the four-configuration skill-discovery comparison (Configurations A–D) have been recorded; full V1.1 integrated runtime validation, final documentation review, and distribution verification remain pending.

Detailed validation records are available in `docs/validation.md`.

## Limitations

- Portability of agent definitions depends on the target platform's configuration schema and native delegation capabilities.
- The skills follow the portable Agent Skills format.
- Monitor provides on-demand diagnosis, not autonomous background monitoring.
- The laboratory does not implement a custom execution engine.
- Static and screenshot-based analysis do not replace live browser testing.
- Tool restrictions were observed during normal execution and were not adversarially tested for exclusive enforcement.
- Full headless/non-interactive CLI delegation and full V1.1 integrated runs have not yet been independently validated.
- Multi-agent execution can consume considerably more resources than a single-agent conversation.
- Successful controlled tests do not guarantee correctness on arbitrary websites.

## Repository Structure

### Operational Configuration and Protocol

- `.agents/agents/` — persistent main orchestrator and subagent definitions.
- `.agents/skills/` — reusable skill definitions (`web-improvement-coach`, `minimizer`).
- `AGENTS.md` — common operational governance rules.
- `docs/orchestration.md` — bounded coordination protocol.

### Research, Validation, and Development Records

Interested readers can inspect the historical project archive (not required during normal laboratory execution):

- `docs/decisions/001-v1.1-default-configuration.md` — Architectural Decision Record for V1.1 default configuration and future distribution split.
- `docs/experiments/skill-discovery-study.md` — comparative 2×2 skill-discovery study across Configurations A–D.
- `docs/test-plan.md` — controlled validation protocol.
- `docs/validation.md` — chronological validation records.
- `docs/prompts/` — archived historical development prompts.
- `tests/` — controlled website fixture and screenshot evidence.

## Development Methodology

This project was developed collaboratively using AI-assisted development, with human supervision, explicit scope boundaries, progressive technical validation, and Conventional Commits.

Its purpose is educational experimentation with multi-agent systems, not unrestricted autonomous software development.
