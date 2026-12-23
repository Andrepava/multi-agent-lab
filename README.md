# Multi-Agent Lab

A lightweight, reusable multi-agent laboratory developed as an educational exercise for the Boolean AI Web Developer course.

## Project Overview

Multi-Agent Lab demonstrates how specialized AI agents, reusable skills, and a bounded orchestration protocol can cooperate to analyze and improve web projects.

The laboratory is implemented through Markdown instructions and YAML metadata rather than a custom orchestration engine.

## Architecture

The primary AI agent acts as the orchestrator and selectively delegates tasks to four specialized subagents.

| Agent | Responsibility |
| --- | --- |
| Bug Hunter | Technical defect analysis |
| Design Critic | Visual design and usability assessment |
| Verifier | Independent validation of findings |
| Monitor | On-demand execution anomaly diagnosis |

Two reusable skills complement the agent system:

- **Web Improvement Coach:** proposes three practical, prioritized website improvements.
- **Minimizer:** identifies justified simplifications while preserving required behavior.

## Usage

Open this repository as a workspace in a compatible Antigravity IDE environment.

The laboratory configurations are stored under `.agents/`.

Example requests:

- Use Bug Hunter to analyze the specified HTML and CSS files.
- Use Design Critic to evaluate the supplied website screenshot.
- Use Web Improvement Coach to suggest three improvements.
- Use Minimizer to identify unnecessary complexity.
- Perform a multi-agent website audit following the laboratory orchestration protocol.

The orchestrator activates only the components required by the task.

For reuse in another project, transfer the relevant configurations and merge the governance instructions with existing project rules. Do not overwrite existing project instructions indiscriminately.

## Resource Management

The laboratory uses:

- Selective agent activation.
- Restricted tool access.
- Read-only analysis by default.
- Bounded delegation.
- No recursive delegation.
- No automatic retries.
- On-demand verification and anomaly diagnosis.

These procedural constraints reduce unnecessary execution but do not constitute a guaranteed token budget.

## Validation

The laboratory was tested against a controlled HTML/CSS fixture containing intentional defects and simplification opportunities.

All four subagents and both skills passed their respective functional validation scenarios.

The Verifier rejected an intentionally false claim, while Design Critic successfully accessed rendered screenshot evidence.

Monitor validation used a simulated communication anomaly.

Detailed results and limitations are available in `docs/validation.md`.

## Limitations

- Portability of agent definitions depends on the target platform's configuration schema and native delegation capabilities.
- The skills follow the portable Agent Skills format.
- Monitor provides on-demand diagnosis, not autonomous background monitoring.
- The laboratory does not implement a custom execution engine.
- Static and screenshot-based analysis do not replace live browser testing.
- Tool restrictions were observed during normal execution but were not adversarially tested.
- Multi-agent execution can consume considerably more resources than a single-agent conversation.
- Successful controlled tests do not guarantee correctness on arbitrary websites.

## Repository Structure

- `.agents/agents/` — persistent subagent definitions.
- `.agents/skills/` — reusable skill definitions.
- `AGENTS.md` — common governance rules.
- `docs/orchestration.md` — coordination protocol.
- `docs/prompts/` — historical development prompts.
- `docs/test-plan.md` — validation protocol.
- `docs/validation.md` — validation results.
- `tests/` — controlled website fixture and screenshot evidence.

## Development Methodology

This project was developed collaboratively using AI-assisted development, with human supervision, explicit scope boundaries, progressive technical validation, and Conventional Commits.

Its purpose is educational experimentation with multi-agent systems, not unrestricted autonomous software development.
