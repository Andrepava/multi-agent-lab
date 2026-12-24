# Multi-Agent Lab V1.1 — Installation and Usage Guide

## 1. Purpose and Prerequisites

Multi-Agent Lab is an on-demand, read-only multi-agent website analysis and improvement configuration packaged as Markdown instructions and YAML metadata for compatible Antigravity environments.

### Environment Prerequisites

To run the full V1.1 workflow, the target Antigravity environment must support:

- **Native persistent agents** discovered from workspace `.agents/agents/*.md` files.
- **Main-agent selection** (for example, via the Antigravity CLI `--agent` option).
- **Native subagent delegation and asynchronous inter-agent messaging** (`invoke_subagent`, `manage_subagents`, `send_message`).
- **Native skill discovery** from workspace `.agents/skills/*/SKILL.md` files.
- **Model and account access:** Model availability, quotas, and account requirements are environment-dependent; this package does not require a specific model subscription or experimental model.
- **Optional multimodal image reading:** Needed only when requesting screenshot-based visual analysis from `design-critic` or `verifier`.

### Portability Scope

Although the package consists of portable Markdown and YAML files using relative internal paths, **configuration portability does not establish cross-platform runtime compatibility**. This package is designed for compatible Antigravity environments and does not claim universal compatibility with other AI development environments.

---

## 2. Installation

### Package Layout

Extracting `multi-agent-lab-v1.1.zip` directly into a target directory yields the following eleven files (with `.agents/` at the archive root):

```text
<workspace-root>/
├── AGENTS.md
├── INSTALL.md
├── LICENSE
├── docs/
│   └── orchestration.md
└── .agents/
    ├── agents/
    │   ├── lab-orchestrator.md
    │   ├── bug-hunter.md
    │   ├── design-critic.md
    │   ├── verifier.md
    │   └── monitor.md
    └── skills/
        ├── web-improvement-coach/
        │   └── SKILL.md
        └── minimizer/
            └── SKILL.md
```

### Step 1: Check for Conflicts Before Copying

The installation destination is the intended project's **workspace root**. Extract the archive into a separate temporary folder first, and inspect the destination workspace for any conflicts before copying files:

- An existing root `AGENTS.md` file.
- An existing `docs/orchestration.md` file.
- An existing `.agents/` directory and its contents.
- Existing workspace or global agent definitions sharing any of these names: `lab-orchestrator`, `bug-hunter`, `design-critic`, `verifier`, `monitor`.
- Existing workspace or global skill definitions sharing either of these names: `web-improvement-coach`, `minimizer`.
- Existing workspace governance rules or global Antigravity configurations that conflict with the laboratory's read-only or bounded-delegation rules.
- An existing `LICENSE` file in the destination project.

**Do not blindly overwrite existing project instructions, governance documents, or unrelated configuration files.**

### Step 2: Copy and Merge Non-Destructively

1. Preserve the exact relative directory structure when copying files into the destination workspace root (`.agents/agents/*.md`, `.agents/skills/*/SKILL.md`, and `docs/orchestration.md`).
2. **If the destination project does not have an `AGENTS.md`:** copy the package's `AGENTS.md` to the workspace root.
3. **If the destination project already has a compatible `AGENTS.md`:** do not overwrite it. Merge the laboratory-specific sections from the package's `AGENTS.md` into the existing file under a clearly labeled section so your existing project instructions remain intact and the laboratory rules can be cleanly removed later.
4. **If governance or naming conflicts cannot be reconciled:** stop installation and resolve the conflict before using the laboratory.
5. **License handling:** Do **not** overwrite an existing unrelated `LICENSE` file in the destination project. The included `LICENSE` applies solely to Multi-Agent Lab itself and does **not** change the license of the destination project. If the destination project already has its own `LICENSE`, keep the destination project's file intact (you may keep Multi-Agent Lab's license text under a separate non-conflicting filename or alongside your external package copy).

---

## 3. Initial Discovery

Start a fresh Antigravity CLI session from the destination project's workspace root.

### Check Main-Agent Registration

Run the main-agent listing command:

```text
agy agents
```

Confirm that `lab-orchestrator` appears as a selectable main agent. The CLI main-agent list is **not** expected to list all four subagents (`bug-hunter`, `design-critic`, `verifier`, and `monitor` are configured with `mainAgent: false` and `subagent: true`).

### Start an Interactive Orchestrator Session

Launch the dedicated orchestrator interactively:

```text
agy --agent lab-orchestrator
```

Once inside the `lab-orchestrator` session, verify that the four subagents (`bug-hunter`, `design-critic`, `verifier`, `monitor`) and both workspace skills (`web-improvement-coach`, `minimizer`) are discovered natively before running analysis tasks.

### When `agy` Is Not on `PATH`

A global installation is not required. If `agy` is not available on `PATH`, invoke your locally installed Antigravity CLI executable directly from the destination workspace root. For example, in Windows PowerShell (substituting your local installation path):

```powershell
& "<path-to-antigravity-cli>\agy.exe" agents
& "<path-to-antigravity-cli>\agy.exe" --agent lab-orchestrator
```

---

## 4. Normal Usage

All laboratory workflows operate in **read-only analysis mode** by default: target project files are not modified unless you explicitly authorize changes. Following [AGENTS.md](AGENTS.md) and [docs/orchestration.md](docs/orchestration.md), the orchestrator selects only the agents and skills needed for your request and observes bounded delegation limits (at most two worker invocations, one `verifier` invocation, and one `monitor` invocation per run, with no recursive delegation or automatic retries).

### Example Requests

- **Focused technical inspection:**
  > Use Bug Hunter to perform a read-only technical inspection of `index.html` and `style.css`, reporting evidence-supported defects only.

- **Combined technical and design review with verification:**
  > Perform a bounded read-only multi-agent review of `index.html`, `style.css`, and `screenshot.png` using Bug Hunter and Design Critic (with `web-improvement-coach` if appropriate), then invoke Verifier to validate the reported findings.

### Resource Warning

Multi-agent execution spawns separate subagent conversations and may consume **substantially more model resources (tokens and elapsed time)** than an ordinary single-agent conversation. No guaranteed token budget or cost estimate is provided.

---

## 5. Skill Configuration (Configuration C vs. Configuration D)

The package ships with **Configuration C** as the default in `.agents/agents/design-critic.md`:

- `excludeDefaultComponents: false`
- Explicit skill association:

```yaml
skills:
  - ../skills/web-improvement-coach
```

**Configuration D** (`excludeDefaultComponents: false` without the explicit `skills` field) is a documented, reversible alternative. Neither Configuration C nor Configuration D is claimed to be experimentally superior; the choice belongs to the user.

### Switching to Configuration D

1. Open `.agents/agents/design-critic.md`.
2. Remove **only** the `skills` YAML frontmatter field and its entry:

```yaml
skills:
  - ../skills/web-improvement-coach
```

3. Keep `excludeDefaultComponents: false`, all other frontmatter fields, and all Markdown instructions unchanged.
4. Do **not** remove `.agents/skills/web-improvement-coach/SKILL.md`.
5. Start a fresh Antigravity session after editing frontmatter.

### Restoring Configuration C

Re-add the exact `skills` block shown above to `.agents/agents/design-critic.md` while keeping `excludeDefaultComponents: false` and all other frontmatter and Markdown instructions unchanged, then start a fresh Antigravity session.

---

## 6. Usage Limitations

Before using this package, note the following established boundaries:

- **Not a security sandbox:** Procedural governance rules in `AGENTS.md`, `docs/orchestration.md`, and agent definitions guide behavior but do not provide security isolation.
- **Unverified technical permission enforcement:** Frontmatter `tools` allowlists and `commandExecutionPolicy: "off"` have **not** been adversarially tested for exclusive runtime or read-only enforcement.
- **Simulated Monitor scope only:** `monitor` has been validated only for one-shot diagnosis of an explicitly simulated communication anomaly, **not** autonomous live monitoring or actual stalled-agent recovery.
- **No live browser validation:** Analysis relies on static source inspection and optional static screenshot inspection; live browser interaction and runtime DOM verification have **not** been validated.
- **Environment compatibility boundaries:** Unverified execution environments—including non-interactive/headless CLI delegation, IDE-versus-CLI parity, and non-Antigravity platforms—are **not** guaranteed to be compatible.
- **Bounded portability validation scope:** Integrated V1.1 runtime validation across all four subagents and both skills was performed in the interactive Antigravity CLI environment inside the development repository (`LAB-015`). The lightweight eleven-file distribution package was statically verified (`LAB-017A`) and exercised in an independent workspace on the same host via a bounded single-worker portability smoke test (`LAB-017B`: native discovery of all four subagents and both workspace-local laboratory skills, plus one `design-critic` invocation executing `web-improvement-coach` on temporary HTML/CSS source fixtures). That smoke test is not a repeat of full integrated runtime validation and does not claim installation on a different physical machine, a clean user profile, a different operating system, or universal Antigravity compatibility; execution still relies on the host runtime, global skill discovery, and global MCP configuration where present.

---

## 7. Removal

Remove only the files introduced by Multi-Agent Lab without deleting unrelated project configurations:

1. Delete the five laboratory agent files from `.agents/agents/`:
   - `lab-orchestrator.md`
   - `bug-hunter.md`
   - `design-critic.md`
   - `verifier.md`
   - `monitor.md`
2. Delete the two laboratory skill files and their empty skill subdirectories under `.agents/skills/`:
   - `.agents/skills/web-improvement-coach/SKILL.md`
   - `.agents/skills/minimizer/SKILL.md`
3. Delete `docs/orchestration.md` only if it was added by this package and contains no unrelated project rules.
4. Delete `INSTALL.md` (and any separate copy of Multi-Agent Lab's `LICENSE`) if present. Do **not** delete the destination project's own `LICENSE`.
5. **Restore `AGENTS.md`:** If you merged Multi-Agent Lab instructions into an existing `AGENTS.md`, remove **only** the laboratory-specific additions and keep all original project rules intact. Delete `AGENTS.md` only if it was created solely for Multi-Agent Lab.

**Do not delete an entire shared `.agents/` directory, `docs/` directory, or unrelated project configuration files.**

---

## 8. License

Multi-Agent Lab is distributed under the MIT License:

> Copyright (c) 2026 Andrea Pavanello

See the included [LICENSE](LICENSE) file for the complete license terms. This license applies only to Multi-Agent Lab files and does not alter the license of any project in which the laboratory is installed.
