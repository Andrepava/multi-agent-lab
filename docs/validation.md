# Environment Validation Summary

Factual baseline from the initial read-only Environment Discovery assessment (`000-environment-discovery`).

## Environment Metadata

- **Runtime host:** Antigravity IDE (`antigravity-ide`)
- **Language Server version (observed):** `cli-2.42.0`
- **Underlying VS Code / Electron host version (observed):** `1.107.0`
- **Desktop IDE build string:** Not directly observable (`antigravity` / `agy` CLI not on shell `PATH`).

## Verified Runtime Capabilities

- **Dynamic custom subagents:** Supported via `define_subagent` (session-scoped, configurable tool flags `EnableWriteTools`, `EnableSubagentTools`, `EnableMCPTools`) and `invoke_subagent` (`TypeName`, `Role`, `Prompt`, optional `Model` and `Workspace` mode).
- **Asynchronous delegation & reactive messaging:** `invoke_subagent` launches an isolated background execution and returns creation metadata (distinct conversation ID, transcript URI, workspace URIs). Subagent replies reach the parent asynchronously via explicit `send_message` calls; plain assistant output alone is not forwarded to the parent.
- **State inspection:** `manage_subagents` (`Action: "list"`) exposes active direct subagents with `role`, `type`, `conversationId`, `transcript`, `state`, optional `stateDetail`, and `lastStepTime`. Observed transition during execution: `running` (`stateDetail: "thinking"`) -> `idle`.
- **Transcript observability:** The parent can read a subagent's persisted `transcript.jsonl`, verifying independent step execution, token accounting, and outbound `send_message` calls.

## Documented / Declared Capabilities (Not Runtime-Tested)

- **Additional delegation tools:** `manage_subagents` (`kill`, `kill_all`), parent -> subagent `send_message`, `Workspace` isolation modes (`branch`, `share`), `run_workflow`, and `swarm` (restricted to explicit `/swarm` sessions).
- **Built-in subagent types:** `self`, `research`, `browser`, `image-generator`.
- **Customization roots & configuration paths:**
  - Workspace roots (hierarchical CWD to repo root): `.agents/`, `.agent/`, `_agents/`, `_agent/`
  - Global root: `~/.gemini/config/`
  - Rules: directory-level `GEMINI.md` / `AGENTS.md`, `.agents/rules/*.md`, `.agents/rules.json`, `<plugin_dir>/rules/AGENTS.md` (or `<plugin_dir>/rules/<name>.md`)
  - Skills: `.agents/skills/<name>/SKILL.md`, `.agents/skills.json`, `~/.gemini/config/skills/<name>/SKILL.md`, `<plugin_dir>/skills/<name>/SKILL.md`
  - Plugins / Hooks / MCP: `plugins/<name>/plugin.json`, `plugins.json`, `hooks.json`, `mcp_config.json`
  - File-based subagents: documented inside plugins at `<plugin_dir>/agents/<name>.md` with YAML frontmatter (`name`, `description`, `subagent: true`, `mainAgent: false`, `tools: [...]`).

## Runtime Validation Outcome

- **Probe:** Session-scoped custom subagent `lab-probe` (`EnableWriteTools: false`, `EnableSubagentTools: false`, `EnableMCPTools: false`), invoked once.
- **Result:** **PASS**
- **Evidence:** Separate execution confirmed via distinct conversation identity, separate persisted transcript with independent step and token accounting, observed `running` (`thinking`) -> `idle` state transition, and asynchronous delivery of the exact expected string `LAB_PROBE_OK` via `send_message`.

## Remaining Uncertainties

- **Exact desktop IDE release/build version** beyond Language Server `cli-2.42.0` and VS Code host `1.107.0`.
- **Standalone workspace agent discovery:** Whether `.agents/agents/<name>.md` outside a plugin bundle is automatically discovered and invocable natively (target of LAB-001).
- **Full subagent state taxonomy:** Only `running` (`thinking`) and `idle` were observed; tool-execution, approval-wait, error, and terminated states remain unobserved.
- **Untested delegation flows:** Resuming an `idle` subagent via parent `send_message`, `kill`/`kill_all`, `branch`/`share` workspace isolation, built-in subagents, `run_workflow`, and `swarm`.
- **Global `~/.agents/skills/` root:** Active in the session despite not being listed as a global discovery root in the built-in customization documentation.

---

## LAB-002 — Persistent Agent Discovery Validation

Factual summary from the `002-persistent-discovery-validation` test.

- **Target:** Workspace custom subagent `persistence-probe` (`.agents/agents/persistence-probe.md`), tested without `define_subagent` and without reading the agent file.
- **Native discovery:** Confirmed. `persistence-probe` was natively registered in the session's available subagents list with description `"Temporary diagnostic agent for native workspace discovery testing."` prior to invocation.
- **Invocation:** Single native `invoke_subagent` call (`TypeName: "persistence-probe"`, `Role: "Persistence Probe"`, `Prompt: "Execute your diagnostic responsibility."`).
- **Separate session verification:** Confirmed.
  - Parent conversation ID: `abc358ce-a814-4913-97a5-672ea9452ffe`
  - Subagent conversation ID: `07e8a978-52f6-4d4c-8739-d66003b3cad3`
  - Subagent transcript: persisted independently with 4 steps (`step_index` 0–3, `2026-12-23T01:10:15Z` to `2026-12-23T01:10:20Z`), independent token accounting, and an outbound `send_message` call to the parent.
- **Exact returned message:** `LAB_PERSISTENCE_7F3A_OK` (received asynchronously via high-priority `SYSTEM_MESSAGE` from `07e8a978-52f6-4d4c-8739-d66003b3cad3` at `2026-12-23T01:10:20Z`).
- **Observable execution state:** `manage_subagents` (`Action: "list"`) reported 1 active direct subagent (`type: "persistence-probe"`, `role: "Persistence Probe"`, `state: "idle"`, `lastStepTime: "2026-12-23T01:10:20Z"`). Because execution completed in ~5 seconds, no intermediate `running` state was sampled.
- **Result:** **PASS**
- **Remaining uncertainties:**
  - Whether edits to `.agents/agents/<name>.md` are hot-reloaded mid-session or only discovered on new session initialization.
  - Which frontmatter fields (e.g., tool restrictions, permission flags, model overrides) are parsed and enforced for standalone workspace agents in `.agents/agents/`.
  - Discovery precedence if a standalone workspace agent shares a name with a built-in, global, or plugin-defined agent.
