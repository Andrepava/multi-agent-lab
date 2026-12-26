# Multi-Agent Lab

A lightweight, reusable multi-agent laboratory developed as an educational exercise for the Boolean AI Web Developer course.

> **Release Status:** [v1.1.0](https://github.com/Andrepava/multi-agent-lab/releases/tag/v1.1.0) is published following interactive CLI validation, static reviews, a bounded same-host portability smoke test, and local release closure. See [Validation](#validation) for evidence and scope.

## Project Overview

Multi-Agent Lab demonstrates how a bounded orchestration protocol, specialized AI agents, and reusable skills can cooperate to analyze and improve web projects.

The laboratory is implemented through Markdown instructions and YAML metadata rather than a custom orchestration engine.

## Quick Start

1. Open the repository as a workspace in a compatible Antigravity environment.
2. In interactive Antigravity CLI, select the dedicated orchestrator:

   ```sh
   agy --agent lab-orchestrator
   ```

3. Request a bounded task, for example: `Use Bug Hunter to analyze the specified HTML and CSS files.`

For installation into an existing project, follow [INSTALL.md](INSTALL.md). Substitute the local CLI executable name if necessary. See [Usage](#usage) for validated execution modes and limitations.

## Architecture

Multi-Agent Lab defines a dedicated persistent main orchestrator (`lab-orchestrator`) alongside four specialized subagents. When `lab-orchestrator` is not explicitly selected, the primary agent can act as the orchestrator under `AGENTS.md` and `docs/orchestration.md`.

| Agent | Role | Responsibility |
| --- | --- | --- |
| `lab-orchestrator` | Main agent | Bounded task selection, delegation, coordination, and final reporting |
| `bug-hunter` | Subagent | Technical defect analysis |
| `design-critic` | Subagent | Visual design and usability assessment |
| `verifier` | Subagent | Independent validation of findings |
| `monitor` | Subagent | On-demand execution anomaly diagnosis |

```mermaid
flowchart TD
    U[User] --> O[lab-orchestrator]
    O --> B[bug-hunter]
    O --> D[design-critic]
    O --> V[verifier]
    O --> M[monitor]
    O -.-> MS[minimizer]
    D -.-> WS[web-improvement-coach]
```

Solid arrows represent task initiation or delegation; dashed arrows represent the documented skill usage paths. The diagram describes the default V1.1 logical architecture, not a mandatory execution sequence or an exclusive skill-access policy. Components are activated selectively under the bounded orchestration protocol.

Two reusable skills complement the agent system:

- **Web Improvement Coach (`web-improvement-coach`):** proposes three practical, prioritized website improvements. In the default V1.1 configuration (Configuration C), `design-critic` declares an explicit association with `../skills/web-improvement-coach`. This explicit association reflects an architectural preference and does not imply that `design-critic` is restricted exclusively to that skill; actual skill availability and exposure depend on runtime configuration and the execution environment.
- **Minimizer (`minimizer`):** identifies justified simplifications while preserving required behavior. It remains an independent reusable skill without an agent-specific association, executable directly by the orchestrator when requested under the existing orchestration policy.

## Usage

Open this repository as a workspace in a compatible Antigravity IDE or Antigravity CLI environment.

Operational laboratory configurations are stored under `.agents/`, governed by `AGENTS.md` and `docs/orchestration.md`. Normal laboratory execution does not require loading historical research studies, architectural decision records, development prompts, or validation archives.

### Dedicated Orchestrator in Antigravity CLI

Select the dedicated main agent in interactive Antigravity CLI using `--agent lab-orchestrator` (for example, `agy --agent lab-orchestrator`, substituting the local CLI executable name if different).

In interactive Antigravity CLI, direct selection of `lab-orchestrator`, native discovery of all four persistent subagents, native skill discovery, and an audited integrated V1.1 run across all four subagents and both skills have been validated (LAB-015), alongside the earlier CLI `1.6.4` single-worker comparison across Configurations A–D (LAB-013).

Other execution modes—including full headless/non-interactive (`print` mode) CLI delegation and V1.1 IDE-versus-CLI parity—have **not** been independently validated yet.

### Example Requests

- Use Bug Hunter to analyze the specified HTML and CSS files.
- Use Design Critic to evaluate the supplied website screenshot.
- Use Web Improvement Coach to suggest three improvements.
- Use Minimizer to identify unnecessary complexity.
- Perform a multi-agent website audit following the laboratory orchestration protocol.

The orchestrator activates only the components required by the task.

For installing the lightweight Multi-Agent Lab V1.1 distribution package into another project workspace, checking conflicts, verifying discovery, and removing the laboratory cleanly, see [INSTALL.md](INSTALL.md). Do not overwrite existing project instructions indiscriminately.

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

Permission and tool boundaries distinguish five separate layers:

1. **Procedural governance:** Governance and read-only rules defined in [AGENTS.md](AGENTS.md), [docs/orchestration.md](docs/orchestration.md), and each agent's Markdown instructions.
2. **Frontmatter declarations:** Explicit frontmatter `tools` lists in `.agents/agents/*.md`.
3. **Observed runtime tool exposure:** In both LAB-013 (CLI `1.6.4` `design-critic` runs) and LAB-015 (integrated interactive CLI run across all five agents), recovered runtime tool declarations omitted write, edit, command, and subagent-delegation tools for all subagents (and omitted `read_file` for `monitor`), while four auxiliary runtime/MCP tools (`manage_task`, `call_mcp_tool`, `list_resources`, `read_resource`) appeared outside explicit frontmatter `tools` lists under both `excludeDefaultComponents: true` and `false`.
4. **Verified tool usage:** Across observed runs, agents invoked only allowlisted tools (`read_file` and `invoke_subagent` for `lab-orchestrator`; `read_file` and `send_message` for `bug-hunter`, `design-critic`, and `verifier`; `send_message` only for `monitor`), and the four auxiliary runtime/MCP tools were never invoked.
5. **Technical permission enforcement:** Not tested and not claimed.

Multi-Agent Lab is **not** a security sandbox. Procedural compliance and observed tool exposure do **not** demonstrate technical read-only enforcement or exclusive runtime tool allowlist enforcement. Observing auxiliary runtime/MCP tool declarations is neither proof of unrestricted permissions nor proof of a security vulnerability, and no adversarial permission-enforcement testing has been performed.

## Validation

Historical V1.0 IDE validation and V1.1 interactive CLI validation were executed in different runtime environments and are **not** interchangeable validation baselines.

| Validation scope | Environment | Evidence |
| --- | --- | --- |
| V1.0 functional scenarios and separate cold discovery | Antigravity IDE | LAB-007–009 |
| V1.1 skill-discovery comparison | Antigravity CLI 1.6.4 | LAB-013 |
| V1.1 integrated execution and independent evidence audit | Interactive Antigravity CLI | LAB-015A/B |
| Static consistency and independent reviews | Documentation and configuration | LAB-016 / LAB-016R |
| Static distribution verification | Lightweight package | LAB-017A |
| Single-worker portability smoke test | Independent workspace, same host | LAB-017B |
| Local release closure | Local release candidate | LAB-018 |

The table summarizes the documented evidence; it does not extend the validation scope described below.

### Historical V1.0 Validation (Antigravity IDE)

V1.0 was tested in the Antigravity IDE against a controlled HTML/CSS fixture (`tests/fixture/`) containing intentional defects and simplification opportunities:

- All four V1.0 subagents (`bug-hunter`, `design-critic`, `verifier`, `monitor`) and both skills (`web-improvement-coach`, `minimizer`) passed their respective V1.0 functional validation scenarios.
- `verifier` rejected an intentionally false claim, `design-critic` accessed rendered screenshot evidence (`tests/fixture-render.png`), and `monitor` validation used a simulated communication anomaly.
- The functional validation runs (`LAB-007` and `LAB-008`) executed in continuing sessions; cold fresh-session native discovery of the four V1.0 subagents and two skills was verified separately and subsequently in `LAB-009` (without re-executing agents or skills). Integrated V1.0 execution and cold discovery were therefore not demonstrated within the same session.

### V1.1 Interactive CLI Validation, Portability Smoke Test & Release Readiness

V1.1 adds `lab-orchestrator` and adopts Configuration C as the default `design-critic` skill configuration. Following the four-configuration CLI `1.6.4` skill-discovery study (LAB-013), an integrated read-only V1.1 validation run (`LAB-015A`) and independent offline evidence audit (`LAB-015B`) were completed in interactive Antigravity CLI:

- **Native discovery and selection:** Direct CLI selection of `lab-orchestrator`, native discovery of all four persistent subagents (`bug-hunter`, `design-critic`, `verifier`, `monitor`), and native workspace skill discovery were confirmed.
- **Integrated delegation and communication:** Exactly `4` subagent invocations (`1×` each) and `2` skill executions completed with independent parallel worker execution (`bug-hunter` and `design-critic`), native inter-agent message delivery, preserved fixture integrity, and zero retries, recursive delegations, repeated polling, shell commands, or file modifications.
- **Skills, verification, and simulated monitoring:** `design-critic` natively discovered, read, and applied `web-improvement-coach` with rendered screenshot access (`tests/fixture-render.png`); `lab-orchestrator` executed `minimizer` directly without delegation; `verifier` independently checked worker claims and rejected the false viewport `<meta>` claim; and `monitor` diagnosed an explicitly simulated communication anomaly without intervention.
- **Audited qualifications:** The independent `LAB-015B` audit documented two minor discrepancies: `verifier` (and uncritically the preliminary `LAB-015A` report) named `"Firefox Responsive Design Mode"` without qualifying it as a visual inference from toolbar chrome, and `bug-hunter` used imprecise CSS inheritance phrasing in one contrast note (caught by `verifier`).

Following static distribution packaging verification (`LAB-017A`), package portability was exercised in an independent workspace on the same host (`LAB-017B`) using the extracted eleven-file lightweight distribution:

- **Bounded portability smoke test (`LAB-017B`):** Dedicated `lab-orchestrator` selection, native discovery of all four persistent subagents (`bug-hunter`, `design-critic`, `verifier`, `monitor`) and both workspace-local laboratory skills (`web-improvement-coach`, `minimizer`), and exactly one native `design-critic` invocation with direct `read_file` access to and execution of `web-improvement-coach` on temporary static HTML/CSS fixtures were independently confirmed from CLI records without accessing the original development repository or research archive.
- **Scope boundary:** `LAB-017B` was a bounded single-worker portability smoke test rather than a repeat of full integrated runtime validation; execution of the remaining components (`bug-hunter`, `verifier`, `monitor`, `minimizer`, and screenshot-backed visual inspection) was covered separately by `LAB-015`. `LAB-017B` does **not** claim installation on a different physical machine, a clean user profile, a different operating system, or universal Antigravity compatibility.

Multi-Agent Lab V1.1 completed local release closure (`LAB-018`) and was published as [v1.1.0](https://github.com/Andrepava/multi-agent-lab/releases/tag/v1.1.0). Detailed validation records and static reviews are available in [docs/validation.md](docs/validation.md), [docs/reviews/016-final-consistency-review.md](docs/reviews/016-final-consistency-review.md), and [docs/reviews/016R-independent-review.md](docs/reviews/016R-independent-review.md).

## Limitations

- Portability of agent definitions depends on the target platform's configuration schema and native delegation capabilities; package portability was exercised only via a bounded single-worker smoke test in an independent workspace on the same host (`LAB-017B`) and does not establish installation on a different physical machine, clean user profile, different operating system, or universal Antigravity compatibility.
- The skills follow the portable Agent Skills format.
- Monitor provides on-demand diagnosis from supplied evidence only; autonomous live anomaly detection and actual stalled-agent recovery are **not** tested or implemented.
- The laboratory does not implement a custom execution engine and is **not** a security sandbox.
- Static source and screenshot-based analysis do not replace live browser interaction and runtime DOM verification.
- Tool restrictions were observed during normal execution only; adversarial permission enforcement and technical read-only enforcement have **not** been tested.
- Full headless/non-interactive CLI delegation and V1.1 IDE-versus-CLI parity have **not** been independently validated.
- Production-grade reliability is **not** tested or claimed; successful controlled tests do not guarantee correctness on arbitrary websites.
- Multi-agent execution can consume considerably more resources than a single-agent conversation.

## Repository Structure

### Operational Configuration and Protocol

- `.agents/agents/` — persistent main orchestrator and subagent definitions.
- `.agents/skills/` — reusable skill definitions (`web-improvement-coach`, `minimizer`).
- [AGENTS.md](AGENTS.md) — common operational governance rules.
- [docs/orchestration.md](docs/orchestration.md) — bounded coordination protocol.
- [INSTALL.md](INSTALL.md) — standalone installation, discovery, configuration, and removal guide.
- [LICENSE](LICENSE) — MIT License.

### Research, Validation, and Development Records

Interested readers can inspect the historical project archive (not required during normal laboratory execution):

- [docs/decisions/001-v1.1-default-configuration.md](docs/decisions/001-v1.1-default-configuration.md) — Architectural Decision Record for V1.1 default configuration and future distribution split.
- [docs/experiments/skill-discovery-study.md](docs/experiments/skill-discovery-study.md) — comparative 2×2 skill-discovery study across Configurations A–D.
- [docs/reviews/016-final-consistency-review.md](docs/reviews/016-final-consistency-review.md) — LAB-016 cross-document consistency review and distribution dependency inventory.
- [docs/reviews/016R-independent-review.md](docs/reviews/016R-independent-review.md) — LAB-016R independent technical review (Codex CLI).
- [docs/test-plan.md](docs/test-plan.md) — controlled V1.0 validation protocol.
- [docs/validation.md](docs/validation.md) — chronological validation records.
- `docs/prompts/` — archived historical development prompts.
- `tests/` — controlled website fixture and screenshot evidence.

## Development Methodology

This project was developed collaboratively using AI-assisted development, with human supervision, explicit scope boundaries, progressive technical validation, and Conventional Commits.

Its purpose is educational experimentation with multi-agent systems, not unrestricted autonomous software development.

## License

Multi-Agent Lab is licensed under the MIT License — Copyright (c) 2026 Andrea Pavanello. See [LICENSE](LICENSE) for the complete license text.
