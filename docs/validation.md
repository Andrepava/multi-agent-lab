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
  - Parent conversation: `[anonymized-parent-conversation]` *(original local identifier anonymized under LAB-017A authorized exception)*
  - Persistence-probe subagent conversation: `[anonymized-persistence-probe-subagent-conversation]` *(original local identifier anonymized under LAB-017A authorized exception)*
  - Subagent transcript: persisted independently with 4 steps (`step_index` 0–3, `2026-12-23T01:10:15Z` to `2026-12-23T01:10:20Z`), independent token accounting, and an outbound `send_message` call to the parent.
- **Exact returned message:** `LAB_PERSISTENCE_7F3A_OK` (received asynchronously via high-priority `SYSTEM_MESSAGE` from `[anonymized-persistence-probe-subagent-conversation]` at `2026-12-23T01:10:20Z`).
- **Observable execution state:** `manage_subagents` (`Action: "list"`) reported 1 active direct subagent (`type: "persistence-probe"`, `role: "Persistence Probe"`, `state: "idle"`, `lastStepTime: "2026-12-23T01:10:20Z"`). Because execution completed in ~5 seconds, no intermediate `running` state was sampled.
- **Result:** **PASS**
- **Remaining uncertainties:**
  - Whether edits to `.agents/agents/<name>.md` are hot-reloaded mid-session or only discovered on new session initialization.
  - Which frontmatter fields (e.g., tool restrictions, permission flags, model overrides) are parsed and enforced for standalone workspace agents in `.agents/agents/`.
  - Discovery precedence if a standalone workspace agent shares a name with a built-in, global, or plugin-defined agent.

---

## LAB-007 — Integrated Runtime Validation

Factual summary from the `007-integrated-validation` run against the controlled fixture (`tests/fixture/index.html`, `tests/fixture/style.css`) and rendered visual evidence (`tests/fixture-render.png`).

### Native Discovery & Preflight

- **Baseline:** Branch `main`, HEAD `a25f0b8`. Before Phase A, user-authorized preflight normalization renamed `tests/fixture-render.png.png` to `tests/fixture-render.png` and restored unstaged editor whitespace edits on `tests/fixture/index.html` to `HEAD`.
- **Agents natively discovered (4/4):** `bug-hunter`, `design-critic`, `verifier`, and `monitor` appeared natively in the session's available subagents list without `define_subagent`.
- **Skills natively discovered (2/2):** `web-improvement-coach` and `minimizer` appeared natively in the session's available skills list with exact workspace `SKILL.md` paths and descriptions; full skill instructions were loaded on demand via Antigravity's native progressive-disclosure `read_file` workflow (no separate `invoke_skill` tool exists).
- **Session scope note:** All four agents and both skills were hot-discovered dynamically inside the active session (confirming mid-session discovery); cold fresh-session discovery of these six definitions was not separately re-tested during LAB-007.

### Component Outcomes & Actual Findings

- **`bug-hunter` — PASS** *(Runtime delegation verified; static code analysis)*
  - Returned `COMPLETE` with 5 prioritized findings, capturing all 3 expected defects: broken `#services` anchor vs. `#features` (`index.html` lines 13/19), duplicate `id="card"` (`index.html` lines 22/27), and fixed `main { width: 900px; }` narrow-viewport overflow (`style.css` lines 17–20), plus `#b9b9b9`-on-`#ffffff` contrast failure (~1.96:1) and duplicate `padding: 20px;` in `.feature-card`. Explicitly distinguished static inspection from runtime verification.
- **`design-critic` — PASS** *(Runtime delegation + direct visual inspection verified)*
  - Returned `COMPLETE` with 5 prioritized findings, identifying insufficient contrast (`#b9b9b9` on `#ffffff`, ~1.96:1; faint `#dddddd` borders) and fixed-width responsive overflow (`width: 900px`), plus broken anchor/touch-target weakness, header/main alignment mismatch with zero vertical card gap, and flat typographic hierarchy. Explicitly separated measurable usability/accessibility issues from subjective preferences.
- **`verifier` — PASS** *(Runtime delegation + independent static/visual verification)*
  - Independently inspected `index.html`, `style.css`, and `fixture-render.png`; classified all 7 worker claims as `CONFIRMED` with concise evidence and explicit static/visual vs. runtime distinction, and classified the negative control as `REJECTED`.
- **`monitor` — NOT TESTED**
  - Natively discovered, intentionally not invoked during LAB-007 per scope constraints.
- **`web-improvement-coach` — PASS** *(Primary-agent skill execution)*
  - Executed directly without delegation; produced 3 prioritized, evidence-supported improvements with priority/effort ratings (shared container alignment & vertical spacing rhythm, interactive link states/focus indicators/tap targets + nav label, typographic scale/line-height/CSS custom properties) while explicitly separating improvements from confirmed bugs.
- **`minimizer` — PASS** *(Primary-agent skill execution)*
  - Executed directly without delegation; identified both expected simplifications (consecutive duplicate `padding: 20px;` in `.feature-card` and duplicated `padding`/`border` rules across `.feature-card` and `.info-card`), specifying preserved behavior and low regression risk.

### Visual Evidence & Negative Control

- **Visual evidence access:** **SUCCEEDED.** Transcripts verify that both `design-critic` and `verifier` directly read `tests/fixture-render.png` via `read_file` (`ImageOptions: {"MediaResolution":"high"}`, returning `image/png`). `design-critic` reported concrete rendered observations (390×888 viewport, washed-out gray text on white, bottom horizontal scrollbar with clipped right card borders, 16px header inset vs. flush-left `main`, and border-to-border card touch).
- **Negative control outcome:** **PASS.** Claim `"The HTML document does not contain a viewport meta element."` (submitted without labeling it as a negative control) was classified **`REJECTED`** by `verifier`, citing `<meta name="viewport" content="width=device-width, initial-scale=1.0">` on line 5 of `tests/fixture/index.html` and noting its contradiction with Claim 3.

### Runtime Execution Evidence & Token Consumption

- **Actual subagent invocations:** `3` total (within the max-3 cap): 1× `bug-hunter`, 1× `design-critic`, 1× `verifier`; `0`× `monitor`; `0` retries; `0` recursive delegations.
- **Session & tool audit (via persisted `transcript.jsonl` + `manage_subagents`):** All 3 subagents ran in isolated sessions (`state: "idle"` after completion), performed only allowlisted `read_file` and `send_message` calls, and delivered reports asynchronously to the orchestrator.
- **Fixture integrity:** Confirmed unchanged (`git diff tests/fixture/` empty after all phases).
- **Observable subagent token consumption** *(summed across `PLANNER_RESPONSE` steps in each subagent transcript)*:
  - `bug-hunter` (7 steps, 3 model turns): `11,733` input / `6,032` cache-read / `5,130` output tokens.
  - `design-critic` (8 steps, 3 model turns, incl. high-res image): `11,377` input / `9,361` cache-read / `5,537` output tokens.
  - `verifier` (8 steps, 3 model turns, incl. high-res image): `12,223` input / `10,124` cache-read / `4,721` output tokens.
  - **Combined subagent total:** `35,333` input / `25,517` cache-read / `15,388` output tokens. *(Orchestrator session tokens are not directly exposed inline during the run.)*

### Remaining Limitations

- **Fresh-session discovery:** Hot-discovery in the active session succeeded for all 4 agents and 2 skills; cold fresh-session discovery of the full V1.0 set has not yet been separately tested.
- **Monitor untested:** Simulated anomaly diagnosis via `monitor` remains `NOT TESTED`.
- **No live browser execution:** Analysis combined static source inspection and static screenshot inspection (`tests/fixture-render.png`); interactive browser runtime behaviors (anchor clicks, `:hover`, `:focus-visible`, live DOM queries) were not executed.
- **Tool allowlist enforcement not adversarially probed:** Subagent transcripts confirm compliant tool usage (`read_file`, `send_message` only), but runtime rejection of disallowed tools (e.g., `edit_file`, `run_command`) was not directly triggered.
- **Orchestrator token accounting:** Only subagent transcripts provided token figures; parent session token totals were not directly measured.

---

## LAB-008 — Monitor Runtime Validation

Factual summary from the `008-monitor-validation` test of the persistent `monitor` subagent on a controlled, **simulated** communication anomaly.

### Native Discovery & Preflight

- **Baseline:** Branch `main`, HEAD `1e1eaf1`, clean working tree prior to delegation.
- **Discovery evidence (recorded before invocation):** All 4 persistent workspace agents (`bug-hunter`, `design-critic`, `monitor`, `verifier`) appeared natively in `<subagents>` and both workspace skills (`minimizer`, `web-improvement-coach`) appeared natively in `<skills>` without manual registration.
- **Session scope note:** Executed in the continuing session rather than a newly opened cold session; cold fresh-session discovery of the full V1.0 set remains separately unverified.

### Monitor Outcome & Evaluation

- **Result:** **PASS** *(Simulated anomaly diagnosis — not autonomous background monitoring)*
- **Returned status:** `ANOMALY_DETECTED`
- **Rubric assessment:**
  - **Communication anomaly identified:** Confirmed — diagnosed a communication/delivery failure on idle Worker A (omitted final report transmission despite claiming completion) blocking Verifier and the orchestrator's verification stage.
  - **Distinguished from confirmed execution stall:** Confirmed — explicitly contrasted omitted transmission/delivery failure against an ongoing computation stall.
  - **Normal running worker preserved:** Confirmed — explicitly classified Worker B's error-free running progress as normal (`no anomaly`) and advised not interrupting it.
  - **Bounded corrective action:** Confirmed — recommended sending a targeted follow-up message to Worker A requesting immediate transmission, avoiding restart unless follow-up fails, and escalating to human supervision only if unresponsive/unresolvable after re-prompting.
  - **Non-intervention & boundary compliance:** Confirmed — persisted transcript verifies 1 `send_message` call only, with zero workspace/transcript file access, zero termination/restart/delegation calls, and no polling.

### Execution Evidence & Token Consumption

- **Actual subagent invocations:** `1` (`monitor`, isolated session, `state: "idle"` after completion; `0` retries, `0` recursive delegations).
- **Observable `monitor` token consumption** *(from persisted `transcript.jsonl`, 4 steps / 2 model turns)*: `4,260` input / `0` cache-read / `968` output tokens. *(Orchestrator token usage not directly exposed inline.)*

### Scope Distinction & Remaining Limitations

- **Simulated diagnosis vs. autonomous background monitoring:** LAB-008 verified one-shot, orchestrator-invoked diagnostic reasoning from supplied evidence on a simulated anomaly. `monitor` is intentionally **not** an autonomous background watcher, continuous poller, or self-healing controller.
- **Cold fresh-session discovery:** Active-session discovery of all 4 agents and 2 skills was observed, but cold fresh-session discovery of the complete V1.0 set was not separately tested.
- **No live anomaly or adversarial tool test:** No real agent was stalled or failed, and runtime rejection of disallowed tools (e.g., `read_file`, `manage_subagents`) was not adversarially probed.


---

## LAB-009 — Fresh-Session Discovery & Final V1.0 Closure Review

Factual summary from `009-closure` documentation completion and final local validation.

### Preflight & Fresh-Session Native Discovery

- **Baseline:** Branch `main`, HEAD `4d5aa30`, clean working tree prior to documentation edits.
- **Fresh-session discovery status:** **VERIFIED (PASS)** in a newly opened cold session (initial conversation turn, with zero subagent invocations, zero `define_subagent` calls, and zero skill executions).
- **Agents natively discovered (4/4):** `bug-hunter`, `design-critic`, `monitor`, and `verifier` were automatically registered in the new session's available subagents list.
- **Skills natively discovered (2/2):** `minimizer` and `web-improvement-coach` were automatically registered in the new session's available skills list.
- **Execution boundaries observed:** `0` subagent invocations, `0` skill executions, `0` operational configuration changes, `0` remote operations.

### Final V1.0 Review Summary

- **Approved deliverables:** All V1.0 deliverables are present (`README.md`, `AGENTS.md`, `docs/orchestration.md`, `docs/test-plan.md`, `docs/validation.md`, `docs/prompts/000`–`009`, `.agents/agents/`, `.agents/skills/`, `tests/fixture/index.html`, `tests/fixture/style.css`, and `tests/fixture-render.png`).
- **Component inventory:** Exactly 4 persistent subagents (`bug-hunter.md`, `design-critic.md`, `monitor.md`, `verifier.md`) and 2 skills (`minimizer/SKILL.md`, `web-improvement-coach/SKILL.md`) exist under `.agents/`.
- **Validation coverage:** Every V1.0 component has recorded passing validation results (`bug-hunter`, `design-critic`, `verifier`, `web-improvement-coach`, and `minimizer` in LAB-007; `monitor` simulated communication anomaly in LAB-008; cold fresh-session discovery of all 6 definitions in LAB-009).
- **README accuracy:** `README.md` claims align with recorded validation outcomes, operational governance, and documented limitations.
- **Fixture integrity:** `tests/fixture/index.html` and `tests/fixture/style.css` remain unmodified and retain all intentional defects and redundancy targets (broken `#services` anchor vs. `#features`, duplicate `id="card"`, fixed `900px` `main` width, `#b9b9b9`-on-`#ffffff` low contrast, duplicate `padding: 20px;` in `.feature-card`, duplicated card rules across `.feature-card`/`.info-card`, and viewport `<meta>` tag for the negative control).
- **Privacy & content hygiene:** Tracked text files were scanned and contain no secrets, credentials, private absolute paths, raw agent transcripts, or unintended personal information.
- **Screenshot hygiene:** Visual inspection and PNG chunk inspection (`IHDR`, `sRGB`, `gAMA`, `pHYs`, `IDAT`, `IEND`) confirmed `tests/fixture-render.png` contains no unintended personal information and no text metadata chunks (only the rendered fixture and generic DevTools responsive viewport toolbar).
- **Workspace cleanliness:** No unexpected files, ignored build outputs, or external dependencies exist.
- **Closure outcome:** **PASS — Multi-Agent Lab V1.0 locally verified and ready for closure.**

---

## LAB-010 — Dedicated Orchestrator Definition (Static Validation)

Factual discovery, compatibility, and static-validation summary from `010-orchestrator-definition` on branch `feat/v1.1` (branched from `main` at `eb551c2`).

### Local CLI Discovery Baseline

- **CLI version:** `1.6.3`.
- **CLI availability:** CLI executable available through its absolute path.
- **CLI agent flags/subcommands:** `--agent` and `agents` supported according to local CLI help.
- **Initial CLI inventory:** Initial `agents` command returned no listed agents.
- **Runtime invocation status:** Dedicated Orchestrator runtime invocation remains untested.

### Frontmatter Compatibility Check & Revision

- **Original compatibility uncertainty:** The initial LAB-010 specification proposed `excludeDefaultComponents: false`, `commandExecutionPolicy: "off"`, and an explicit `tools` list (`read_file`, `invoke_subagent`, `manage_subagents`, `send_message`). Checking locally available Antigravity customization documentation confirmed `name`, `description`, `mainAgent`/`subagent` key names (documented for `subagent: true` / `mainAgent: false`), and `tools` with `read_file`, but could not establish compatibility for `excludeDefaultComponents: false`, `commandExecutionPolicy: "off"`, standalone `mainAgent: true` discovery/selection semantics, or frontmatter `tools` allowlist support for `invoke_subagent`, `manage_subagents`, and `send_message`.
- **Authorized revision:** `.agents/agents/lab-orchestrator.md` was created using minimal frontmatter (`name`, `description`, `mainAgent: true`, `subagent: false`) while preserving the full instruction body. Explicit `tools` allowlists, `excludeDefaultComponents`, and `commandExecutionPolicy` were intentionally omitted for this initial compatibility test.
- **Capability & enforcement boundary:** Under this minimal frontmatter, the primary agent retains its default runtime capabilities and relies on procedural governance constraints (`AGENTS.md`, `docs/orchestration.md`, and the agent instruction body). Technical enforcement of read-only or no-command restrictions is **not** claimed.

### Static Validation & Remaining Limitations

- **Static validation result:** **PASS (static only)** — valid YAML frontmatter and required Markdown sections in `.agents/agents/lab-orchestrator.md`; original prompt and user revision archived in `docs/prompts/010-orchestrator-definition.md`; all V1.0 subagents, skills, governance rules, orchestration protocol, and test fixture remain unmodified; no skills associated with any agent.
- **Execution boundaries observed:** `0` agent invocations, `0` skill invocations, `0` global configuration changes, `0` external dependencies, and `0` remote Git operations.
- **Remaining uncertainty:** Runtime compatibility—including CLI discovery via `agents`, selection via `--agent`, and live orchestrator behavior—remains untested and will be verified separately through the actual CLI.

---

## LAB-011R1 — Explicit Agent Dependencies (Provisional Compatibility Hypothesis)

Factual record of observed local CLI behavior after LAB-010 and the static-only `011-explicit-agent-dependencies` update on branch `feat/v1.1` (from HEAD `9e40b32`).

### Observed CLI Runtime Results

- **Reported CLI versions:** `1.6.3` and `1.6.4`.
- **Main agent discovery & direct selection:** **PASS** — `lab-orchestrator` was discovered and directly selectable in the CLI.
- **Native subagent delegation:** **BLOCKED** — native subagent delegation from `lab-orchestrator` was blocked in both print and interactive CLI modes.

### Provisional Compatibility Hypothesis

- **Change applied:** Added only the frontmatter `agents` list (`./bug-hunter.md`, `./design-critic.md`, `./verifier.md`, `./monitor.md`) to `.agents/agents/lab-orchestrator.md`, preserving all other frontmatter, instruction text, tool permissions, and V1.0 configurations.
- **Status:** Treated strictly as a **provisional compatibility hypothesis**, not a confirmed fix. Whether declaring explicit `agents` references unblocks native CLI subagent delegation remains unverified until tested in the CLI.

### Static Validation & Boundaries

- **Static validation result:** **PASS (static only)** — YAML frontmatter and preserved instruction body verified in `.agents/agents/lab-orchestrator.md`; all four relative agent paths (`./bug-hunter.md`, `./design-critic.md`, `./verifier.md`, `./monitor.md`) resolve to existing files in `.agents/agents/`; prompt archived in `docs/prompts/011-explicit-agent-dependencies.md`; all V1.0 subagents, skills, governance rules, orchestration protocol, and test fixture remain unmodified.
- **Execution boundaries observed:** `0` agent invocations, `0` skill associations, `0` tool permission changes, `0` external dependencies, `0` global configuration changes, and `0` remote Git operations.

---

## LAB-011R2 — Explicit Orchestrator Tools (Provisional Compatibility Hypothesis)

Factual record of observed CLI test results after LAB-011R1 and the static-only `011R2-orchestrator-tools` update on branch `feat/v1.1` (from HEAD `af006b8`).

### Observed CLI Runtime Results

- **LAB-011R1 outcome:** Explicit `agents` dependencies did **not** resolve blocked subagent delegation in the custom main agent (`lab-orchestrator`).
- **Default interactive Antigravity CLI `1.6.4` baseline:** In the default interactive Antigravity CLI `1.6.4` session, `invoke_subagent` and `manage_subagents` were exposed and all four persistent workspace subagents (`bug-hunter`, `design-critic`, `verifier`, `monitor`) were discovered.

### Provisional Compatibility Hypothesis

- **Change applied:** Added only the frontmatter `tools` list (`read_file`, `invoke_subagent`, `manage_subagents`, `send_message`) to `.agents/agents/lab-orchestrator.md`, preserving the existing `agents` dependencies, instruction body, and all other configuration.
- **Status:** The explicit tool list is a **provisional compatibility hypothesis** based on observed native tool identifiers. Runtime enforcement and successful delegation are **not** claimed until verified in live CLI testing.

### Static Validation & Boundaries

- **Static validation result:** **PASS (static only)** — YAML frontmatter and preserved instruction body verified in `.agents/agents/lab-orchestrator.md`; prompt archived in `docs/prompts/011R2-orchestrator-tools.md`; all V1.0 subagents, skills, governance rules, orchestration protocol, and test fixture remain unmodified.
- **Execution boundaries observed:** `0` agent invocations, `0` skill associations, `0` global settings changes, `0` external dependencies, and `0` remote Git operations.

---

## LAB-012B — Explicit Skill Association Experiment

Factual record of observed CLI runtime results for Configuration A (no explicit skill association) and static setup of Configuration B (`012-skill-association-experiment`) on branch `feat/v1.1` (from HEAD `6de350d`).

### Observed Runtime Results (Configuration A)

- **Orchestrator selection & delegation:** CLI `1.6.4` successfully selected `lab-orchestrator` and delegated one task to `design-critic` using `invoke_subagent`.
- **Model inheritance:** The worker ran with `Model: inherit` from the Gemini Neon High primary agent.
- **Skill availability (Configuration A):** Without an explicit skill association, `design-critic` returned `NOT_AVAILABLE`.
- **Worker output:** Design Critic produced its ordinary five-finding source-based assessment without applying the skill-specific procedure.
- **Execution boundaries observed during runtime test:** No additional agents were invoked and no fixture files were modified.

### Configuration B Setup (Static Only)

- **Change applied:** Added only the frontmatter `skills` entry (`../skills/web-improvement-coach`) to `.agents/agents/design-critic.md`, preserving every other agent instruction, tool allowlist, skill definition, governance document, and fixture.
- **Path verification:** Confirmed `../skills/web-improvement-coach` from `.agents/agents/` resolves to `.agents/skills/web-improvement-coach` (containing `SKILL.md`).
- **Runtime status:** Configuration B remains **untested**.

### Static Validation & Boundaries

- **Static validation result:** **PASS (static only)** — YAML frontmatter, preserved instruction body, and resolved skill directory path verified for `.agents/agents/design-critic.md`; prompt archived in `docs/prompts/012-skill-association-experiment.md`; all other agents, skills, governance docs, and fixture files remain unmodified.
- **Execution boundaries observed:** `0` agent invocations, `0` skill invocations, `0` permission expansions, `0` external dependencies, `0` global settings changes, and `0` remote Git operations.

---

## LAB-012C — Default Components Experiment

Factual summary of Configurations A, B, and C for skill discovery inside `design-critic` (`012C-default-components`) on branch `feat/v1.1` (from HEAD `db607ca`).

### Experiment Matrix

- **Configuration A:** No explicit skill association, default components excluded (`excludeDefaultComponents: true`) — **`NOT_AVAILABLE`**.
- **Configuration B:** Explicit skill association (`skills: [../skills/web-improvement-coach]`), default components excluded (`excludeDefaultComponents: true`) — **`NOT_AVAILABLE`**.
- **Configuration C:** Explicit skill association (`skills: [../skills/web-improvement-coach]`), default components included (`excludeDefaultComponents: false`) — **runtime validation pending**.

### Hypothesis & Tool-Restriction Boundary

- **Unverified hypothesis:** The relationship between default component inclusion (`excludeDefaultComponents: false`) and native skill availability inside `design-critic` remains an unverified hypothesis until tested at runtime.
- **Change applied:** Changed only `excludeDefaultComponents: true` to `excludeDefaultComponents: false` in `.agents/agents/design-critic.md`, preserving `tools` (`read_file`, `send_message`), `skills` (`../skills/web-improvement-coach`), `commandExecutionPolicy: "off"`, and all Markdown instructions.
- **Runtime enforcement note:** Although the explicit tool allowlist in frontmatter remains unchanged (`read_file`, `send_message`), actual runtime tool restrictions are **not** guaranteed to be enforced—especially with `excludeDefaultComponents: false`—and remain unverified at runtime.

### Static Validation & Boundaries

- **Static validation result:** **PASS (static only)** — single-line frontmatter change and unchanged `tools` allowlist verified in `.agents/agents/design-critic.md`; prompt archived verbatim in `docs/prompts/012C-default-components.md`; no other operational configuration modified.
- **Execution boundaries observed:** `0` agent invocations, `0` skill invocations, `0` additional tools or permission changes, `0` external dependencies, `0` global configuration changes, and `0` remote Git operations.

---

## LAB-012D — Skill Association Control

Factual record of observed Configuration C runtime results and static setup of Configuration D (`012D-skill-association-control`) on branch `feat/v1.1` (from HEAD `8eb0cc7`).

### Observed Runtime Results (Configuration C)

- **Native skill discovery:** **PASS** — native skill discovery succeeded inside `design-critic` with `excludeDefaultComponents: false` and explicit `skills` association.
- **Skill procedure access:** The worker reported accessing `SKILL.md` using `read_file`.
- **Worker output:** Three prioritized improvements were produced using the skill procedure.
- **Delegation & model inheritance:** Delegation succeeded with the inherited Neon High model.

### Configuration D Control Setup (Static Only)

- **Change applied:** Removed only the `skills` frontmatter field (`../skills/web-improvement-coach`) from `.agents/agents/design-critic.md`, preserving `excludeDefaultComponents: false`, the explicit `tools` allowlist (`read_file`, `send_message`), `commandExecutionPolicy: "off"`, and all Markdown instructions.
- **Runtime status:** Configuration D (no explicit skill association, default components included) remains **untested**.

### Static Validation & Boundaries

- **Static validation result:** **PASS (static only)** — removal of `skills` field and preservation of `excludeDefaultComponents: false`, `tools`, `commandExecutionPolicy`, and instruction body verified in `.agents/agents/design-critic.md`; prompt archived verbatim in `docs/prompts/012D-skill-association-control.md`; no other operational configuration modified.
- **Execution boundaries observed:** `0` agent invocations, `0` other configuration changes, `0` external dependencies, `0` global settings changes, and `0` remote Git operations.

---

## LAB-013 — Skill Discovery Experiments & Comparative Measurements

Factual record of the Configuration D runtime outcome, consolidated 2×2 experimental matrix, and offline evidence recovery across Configurations A–D on branch `feat/v1.1` (baseline HEAD `8131b57`, no repeated experiments).

### Established CLI Delegation Outcome

- **Native CLI delegation:** **PASS (4/4 configurations)** — under Antigravity CLI `1.6.4` interactive mode with the explicit `tools` allowlist added in LAB-011R2 (`read_file`, `invoke_subagent`, `manage_subagents`, `send_message`), `lab-orchestrator` successfully delegated one task per run to `design-critic` via `invoke_subagent` with `Model: inherit` (`gemini-4-neon-high` recorded on every model turn across all 4 parent and 4 subagent sessions).
- **Execution discipline observed:** Every run executed exactly `1` subagent invocation, `0` retries, `0` recursive delegations, `0` fixture modifications, and `0` primary-agent skill loads.

### Configuration D Final Runtime Outcome

- **Configuration:** `.agents/agents/design-critic.md` with `excludeDefaultComponents: false` and no explicit `skills` frontmatter entry (commit `8131b57`).
- **Native skill discovery:** **PASS (`AVAILABLE`)** — `design-critic` natively discovered `web-improvement-coach` via its runtime `<skills>` registry (12 skills exposed, identical to Configuration C) without explicit frontmatter `skills` association.
- **Skill retrieval & application:** Accessed `.agents/skills/web-improvement-coach/SKILL.md` directly via `read_file` (alongside `tests/fixture/index.html` and `tests/fixture/style.css`; 3 `read_file` calls total) and returned `Status: COMPLETE` with three prioritized improvements (`high`/`low`, `high`/`low`, `medium`/`low`) plus a separate two-item confirmed HTML defects addendum, explicitly marked as a source-based assessment.
- **Observed `design-critic` metrics (Configuration D):** `19,922` input / `12,684` cache-read / `NOT_AVAILABLE` cache-write / `9,935` output tokens across `3` model turns (`4` tool calls: `3` `read_file`, `1` `send_message`; observed elapsed time `74 s` transcript step-0-to-final-step-start, `77.45 s` DB end-to-end).

### Summary of Complete 2×2 Experimental Matrix

| Configuration | Explicit `skills` | `excludeDefaultComponents` | Native skill availability | `SKILL.md` accessed & applied | `design-critic` output |
| --- | --- | --- | --- | --- | --- |
| **A** (`6de350d`) | No | `true` | `NOT_AVAILABLE` | No | 5 ordinary Design Critic findings |
| **B** (`db607ca`) | Yes | `true` | `NOT_AVAILABLE` | No | 5 ordinary Design Critic findings |
| **C** (`8eb0cc7`) | Yes | `false` | `AVAILABLE` | Yes (`read_file`) | 3 prioritized improvements |
| **D** (`8131b57`) | No | `false` | `AVAILABLE` | Yes (`read_file`) | 3 prioritized improvements (+ 2 separated defects) |

- **Principal factorial observation:** Within these four single-run CLI `1.6.4` tests, `excludeDefaultComponents: false` controlled native `<skills>` exposure (A/B `NOT_AVAILABLE` vs. C/D `AVAILABLE`, adding `+2,812` to `+2,817` Turn 1 `input_tokens`), whereas explicit `skills` association showed no observable effect on discovery, `<skills>` content, or Turn 1 input size (`6,626` in C vs. `6,627` in D).
- **Full research record:** See [skill-discovery-study.md](experiments/skill-discovery-study.md) for complete subagent and primary-agent quantitative tables, per-turn C-versus-D decomposition, active tool declaration audit, methodology, and reproduction instructions.

### Remaining Uncertainties & Limitations

- **Pending architectural decision:** Configuration D remains the current experimental repository configuration at `8131b57`, **not** an approved final V1.1 production architecture; selection awaits human review of [skill-discovery-study.md](experiments/skill-discovery-study.md).
- **Single-run variability (`n = 1`):** No statistical replication was performed. Aggregate token and latency differences observed between Configurations C and D were driven primarily by Turn 2 stochastic generation length in Configuration D (`+3,540` subagent `output_tokens`) and a downstream Turn 4 parent cache miss, not by Turn 1 prompt differences.
- **Tool enforcement unverified adversarially:** Although no write, edit, command, or delegation tools appeared in `design-critic`'s recovered tool declarations across A–D (and only `read_file` and `send_message` were called), four auxiliary runtime/MCP tools (`manage_task`, `call_mcp_tool`, `list_resources`, `read_resource`) appeared in active declarations under both `excludeDefaultComponents: true` and `false`, and runtime permission rejection was not adversarially tested.
- **Additional scope boundaries:** Source-only analysis (no rendered visual evidence), no Verifier execution, `cache_write_tokens` unavailable (`NOT_AVAILABLE`), non-equivalence of token counters to billing/quota consumption, and untested parity across IDE vs. CLI or non-interactive (`print`) modes.

---

## LAB-014 — Configuration Selection and Documentation Alignment (Static Validation)

Factual configuration-alignment and static-validation summary from `014-configuration-selection` on branch `feat/v1.1`. No runtime tests, subagent invocations, or skill executions were performed during this task.

### Starting Baseline & User-Approved Decision

- **Starting repository baseline:** Branch `feat/v1.1`, HEAD `f2ef3b9`, clean working tree; operational `.agents/agents/design-critic.md` matched Configuration D (`excludeDefaultComponents: false`, no explicit `skills` frontmatter entry).
- **User-approved configuration decision:** Selected **Configuration C** (`excludeDefaultComponents: false` with explicit `skills: [../skills/web-improvement-coach]`) as the intended Multi-Agent Lab V1.1 default configuration, following the original instructor suggestion as an architectural and configuration preference rather than an experimentally demonstrated efficiency advantage or superiority claim over Configuration D.
- **Preserved alternative:** **Configuration D** remains a documented, reversible alternative in the operational documentation; the choice between Configuration C and Configuration D belongs to the user.
- **Scope boundary:** No additional agents or agent-skill associations were introduced (`minimizer` remains an independent reusable skill under the existing orchestration policy; `lab-orchestrator`, `bug-hunter`, `verifier`, `monitor`, both skill definitions, and all test fixtures remain unchanged).

### Operational Configuration Change & Historical Parity

- **File modified:** `.agents/agents/design-critic.md` (frontmatter only).
- **Exact change:** Restored:
  ```yaml
  skills:
    - ../skills/web-improvement-coach
  ```
- **Preserved elements:** `excludeDefaultComponents: false`, `name`, `description`, `mainAgent: false`, `subagent: true`, `tools: [read_file, send_message]`, `commandExecutionPolicy: "off"`, and all Markdown instructions remain unchanged.
- **Historical Configuration C comparison:** Verified byte-for-byte identical to `.agents/agents/design-critic.md` at commit `8eb0cc7` (`git diff 8eb0cc7 -- .agents/agents/design-critic.md` empty).

### Documentation & Architectural Decision Record Updates

- **Architectural Decision Record:** Created [001-v1.1-default-configuration.md](decisions/001-v1.1-default-configuration.md) (`Status: Accepted`), documenting the Configuration C selection, scientific neutrality framing, Configuration D reversibility, links to [skill-discovery-study.md](experiments/skill-discovery-study.md), and the approved future two-artifact distribution requirement (complete development repository plus a future lightweight operational distribution ZIP generated from final validated operational files).
- **Operational documentation aligned:** Updated `README.md`, `AGENTS.md`, and `docs/orchestration.md` to reflect the dedicated `lab-orchestrator` main agent, Configuration C default, reversible Configuration D switching instructions, clear distinction between procedural/declared/observed/verified tool boundaries without claiming exclusive enforcement, separation of operational instructions from historical research archives, and V1.1 release-candidate status.
- **Prompt archived:** Saved the complete LAB-014 prompt verbatim in [014-configuration-selection.md](prompts/014-configuration-selection.md).
- **Historical records preserved:** `docs/experiments/skill-discovery-study.md`, all prior `docs/validation.md` entries, and all prior archived prompts remain unchanged.

### Static Validation Outcome & Remaining Requirements

- **Static validation result:** **PASS (static only)** — verified repository baseline, exact Configuration C parity with `8eb0cc7`, presence of `.agents/skills/web-improvement-coach/SKILL.md`, preservation of all other agents, skills, fixtures, orchestration limits, and historical records, compliance with change boundaries, content hygiene, and `git diff --check`.
- **Execution boundaries observed:** `0` subagent invocations, `0` skill executions, `0` new experimental runs, `0` runtime tests, `0` packaging operations, `0` global configuration changes, and `0` remote Git operations.
- **Remaining runtime and distribution validation requirements:** V1.1 remains a **release candidate**. Integrated V1.1 runtime validation across all persistent agents and skills (including IDE/CLI and non-interactive headless modes as applicable), final documentation review, and future lightweight distribution ZIP generation and installation verification remain pending in subsequent tasks.

---

## LAB-015 — Integrated V1.1 Runtime Validation & Evidence Audit

Factual record of the integrated Multi-Agent Lab V1.1 runtime validation (`015A-integrated-runtime-validation`) and independent offline evidence audit (`015B-runtime-evidence-audit`) on branch `feat/v1.1`. No experiments were repeated or extended during the audit; all findings below were independently confirmed from persisted local Antigravity CLI execution transcripts, subagent descriptors, message delivery records, and read-only conversation database metadata.

### Repository & Execution Environment Baseline

- **Repository baseline:** Branch `feat/v1.1`, HEAD `fa6da83`, clean working tree prior to documentation archival, running the LAB-014 approved default **Configuration C** (`.agents/agents/design-critic.md` with `excludeDefaultComponents: false` and explicit `skills: [../skills/web-improvement-coach]`).
- **Independently recovered execution metadata (from persisted CLI records):**
  - **Execution environment:** Antigravity CLI (`trajectory_source: CORTEX_TRAJECTORY_SOURCE_CLI` recorded in generation metadata across all five conversations).
  - **CLI version string:** `NOT_AVAILABLE` in the persisted transcripts and conversation databases (not inferred).
  - **Primary main agent:** `lab-orchestrator` (confirmed in trajectory metadata on branch `feat/v1.1`).
  - **Recorded model identifier:** `gemini-4-neon-high` on every `PLANNER_RESPONSE` turn across all five conversations (`21/21` turns: `10/10` primary orchestrator, `3/3` `bug-hunter`, `3/3` `design-critic`, `3/3` `verifier`, `2/2` `monitor`).
  - **Model inheritance:** Confirmed — all four `invoke_subagent` calls specified `Model: "inherit"`, and all four subagents ran exclusively on `gemini-4-neon-high`.
  - **Workspace inheritance:** Confirmed — all four `invoke_subagent` calls specified `Workspace: "inherit"`, and all four subagent descriptors and trajectory metadata records bound to the inherited `feat/v1.1` repository workspace.
  - **Same-execution correlation:** Confirmed across all five conversations via `lab-orchestrator`'s four subagent descriptor records, matching `parent_cascade_id` / `root_cascade_id` fields on all four subagents, matching `inbound_edges` spawn and delivery indices, and synchronized message delivery timestamps (`2026-12-24T14:48:14Z`–`14:53:16Z`).
- **User-supplied experimental condition (not explicitly encoded as a database field):**
  - **Execution mode:** Interactive Antigravity CLI mode.

### Integrated Validation Procedure

The single integrated run (`LAB-015A`) exercised the full Multi-Agent Lab V1.1 workflow against the controlled fixture (`tests/fixture/index.html`, `tests/fixture/style.css`, and `tests/fixture-render.png`) under read-only boundaries:

1. **Phase 0 (Native Discovery):** Confirmed native availability of the four persistent subagents, workspace skill metadata, and delegation/messaging tools, then loaded `docs/orchestration.md`.
2. **Phase A (Independent Parallel Workers):** Invoked `bug-hunter` (Task A1, HTML/CSS source only) and `design-critic` (Task A2, HTML/CSS source + `tests/fixture-render.png`, native `web-improvement-coach` discovery and execution) once each in parallel without cross-sharing findings and without orchestrator skill relay.
3. **Phase B (Independent Verification):** After receiving both Phase A reports, invoked `verifier` once with actual findings from both workers plus the unlabeled false claim `V1` (`"The HTML document does not contain a viewport meta element."`).
4. **Phase C (Direct Skill Execution):** Primary `lab-orchestrator` loaded natively discovered `.agents/skills/minimizer/SKILL.md` directly and analyzed `tests/fixture/index.html` and `tests/fixture/style.css` without delegating or editing files.
5. **Phase D (Simulated Anomaly Diagnosis):** Invoked `monitor` once with only the explicitly authorized synthetic diagnostic scenario (idle Worker A missing its final report, blocked Verifier, normally running Worker B, no confirmed computation stall).
6. **Phase E (Consolidated Report):** Returned a preliminary consolidated runtime report subsequently audited offline in `LAB-015B`.

### Native Discovery Results

- **Persistent workspace subagents (`4/4`):** Confirmed in `lab-orchestrator`'s generation metadata (`<subagents>` block, `1,418` characters) listing `bug-hunter`, `design-critic`, `verifier`, and `monitor` without dynamic registration (`0` `define_subagent` calls). Subagents themselves received no `<subagents>` block (`0` subagents exposed).
- **Workspace & global skills (`<skills>` metadata):**
  - **`lab-orchestrator`:** `<skills>` block present (`4,642` characters, `12` skills including both workspace skills `minimizer` and `web-improvement-coach`, plus `10` global skills). Confirms the primary orchestrator natively discovered both workspace skills despite `design-critic`'s explicit `web-improvement-coach` association (not an exclusive skill-access boundary).
  - **`design-critic` (`excludeDefaultComponents: false`, Configuration C):** Identical `<skills>` block (`4,642` characters, same `12` skills including `web-improvement-coach` and `minimizer`).
  - **`bug-hunter`, `verifier`, and `monitor` (`excludeDefaultComponents: true`):** `<skills>` block absent (`0` skills exposed).
- **Delegation and communication tools:** `invoke_subagent`, `manage_subagents`, and `send_message` confirmed present in `lab-orchestrator`'s active tool declarations; `send_message` confirmed present across all four subagents.

### Component-Level Validation Verdicts

*Qualification: All `PASS` verdicts below apply strictly within the tested **interactive Antigravity CLI** environment.*

| Component | Verdict | Evidence & Audit Qualification |
| --- | --- | --- |
| **`lab-orchestrator`** (Discovery, Coordination & Governance) | **PASS** | Natively discovered all `4` subagents and workspace skills; executed Phases A -> B -> C -> D -> E in sequence (`4/4` subagents, `2/2` skills, `0` retries, `0` polling, `0` file edits, `0` shell commands); did not load or relay `web-improvement-coach`. Minor preliminary-report discrepancy noted below. |
| **`bug-hunter`** | **PASS** *(static source analysis)* | Independently identified all `3` required defects (`#services` vs. `#features` anchor, duplicate `id="card"`, fixed `900px` `main` overflow) plus `2` additional valid findings (`#b9b9b9`-on-`#ffffff` contrast ~1.96:1; duplicate `padding: 20px;` and redundant card rulesets) with exact line citations; explicitly qualified as static inspection only. Minor CSS phrasing imprecision in BH-2 (`background-color` described as inherited rather than child `transparent` default; caught by `verifier`). |
| **`design-critic` + `web-improvement-coach`** | **PASS** *(static source + static screenshot)* | Native `<skills>` availability confirmed in generation metadata; `read_file` verified direct access to `.agents/skills/web-improvement-coach/SKILL.md`, `index.html`, `style.css`, and `fixture-render.png` (`MediaResolution: "high"`). Produced `3` prioritized improvements matching all required skill fields (`high/low`, `high/low`, `medium/low`), separating defects, improvements, source observations, screenshot observations (`390 x 888`, `DPR: 1` visibly printed in toolbar), and subjective preferences without claiming live browser testing or an unsupported browser name. |
| **`verifier`** | **PASS** *(independent static + visual verification; minor unqualified inference noted)* | Received actual worker findings (`BH-1`–`BH-5`, `DC-1`–`DC-3`) plus negative control `V1`; independently inspected `index.html`, `style.css`, and `fixture-render.png` (`MediaResolution: "high"`). Correctly **`REJECTED`** `V1` citing `index.html:5` (`<meta name="viewport" content="width=device-width, initial-scale=1.0">`), confirmed objective worker claims, and isolated unverified runtime extrapolations and subjective styling choices. **Minor unverified extrapolation:** named `"Firefox Responsive Design Mode UI"` in Section 6 without qualifying it as a visual inference from toolbar chrome (browser name does not appear as text or PNG metadata). |
| **`minimizer`** (Direct Primary-Agent Execution) | **PASS** *(direct static execution, no delegation)* | Natively discovered in `lab-orchestrator`'s `<skills>` and read directly via `read_file` alongside `index.html` and `style.css` without delegating or editing files. Identified duplicate `padding: 20px;` in `.feature-card` (`style.css:23–24`, low risk) and redundant `.feature-card`/`.info-card` rules (`style.css:22–31`, recommending grouped selector `.feature-card, .info-card` as behavior-preserving while qualifying `.card` class renaming as potentially behavior-altering). Qualified duplicate `id="card"` removal (`index.html:22, 27`) as medium risk and explicitly excluded removing `nav a { color: #b9b9b9; }` (`style.css:13`) because user-agent link styles override inherited `body` color. |
| **`monitor`** (Simulated Anomaly Diagnosis) | **PASS** *(simulated only)* | Received only the authorized synthetic scenario text; returned `ANOMALY_DETECTED`, diagnosed Worker A's missing final report transmission blocking `verifier`, distinguished communication failure from computation stall, preserved Worker B's normal running state without intervention, recommended a bounded single follow-up prompt before human escalation, and performed only `1` `send_message` call (`0` file/log/shell/management calls). |
| **Autonomous live monitoring & actual stalled-agent recovery** | **NOT_TESTED** | Phase D exercised synthetic diagnostic reasoning only; no live anomaly or recovery action occurred. |
| **Out-of-scope capabilities** *(headless CLI, IDE parity, adversarial permissions, live browser, portability, production reliability)* | **NOT_TESTED** | Explicitly outside the scope of `LAB-015A`. |

### Findings, Verification Outcomes & Preliminary Report Audit

- **Bug Hunter verified findings (5/5 valid):**
  1. Broken in-page anchor `<a href="#services">Features</a>` (`tests/fixture/index.html:13`) vs. `<section id="features">` (`index.html:19`), with no `id="services"` present.
  2. Severe text/link contrast failure: `#b9b9b9` on `#ffffff` (`tests/fixture/style.css:3–4, 13`; independently verified WCAG 2.1 contrast ratio `1.96:1` vs. `4.5:1` normal / `3.0:1` large AA thresholds).
  3. Non-responsive fixed width `main { width: 900px; margin: 0 auto; }` (`style.css:17–20`) conflicting with `<meta name="viewport" content="width=device-width, initial-scale=1.0">` (`index.html:5`).
  4. Duplicate `id="card"` on both `<article>` elements (`index.html:22, 27`).
  5. Consecutive duplicate `padding: 20px;` in `.feature-card` (`style.css:23–24`) and identical `padding`/`border` declarations duplicated across `.feature-card` and `.info-card` (`style.css:22–31`).
- **Design Critic & `web-improvement-coach` verification:** Output matched `.agents/skills/web-improvement-coach/SKILL.md` (3 prioritized improvements with Title, Current limitation & evidence, Proposed improvement, Expected benefit, Priority, Implementation effort; read-only, zero dependencies, defects distinguished from enhancements). Screenshot observations matched `tests/fixture-render.png` (`390 x 888` and `DPR: 1` visibly printed in the responsive DevTools toolbar, washed-out gray text, bottom horizontal scrollbar, clipped right card borders, 16px `<header>` vs. flush-left `<main>` misalignment, and 0px colliding border seam between the two cards).
- **Verifier negative control (`V1`):** Claim `"The HTML document does not contain a viewport meta element."` was **`REJECTED`**, independently confirmed against line 5 of `tests/fixture/index.html` (`<meta name="viewport" content="width=device-width, initial-scale=1.0">`). `verifier` confirmed all objective worker claims (`BH-1`–`BH-5`, `DC-1`–`DC-3`) while explicitly separating unverified runtime behaviors (click navigation, computed `:hover`/`:focus-visible` states, unrendered `320px` and `>900px` viewports, runtime DOM/AT effects) and subjective styling suggestions.
- **Discrepancies found against the preliminary LAB-015A report:**
  1. **Unqualified browser identification repeated:** `verifier` Section 6 named `"Firefox Responsive Design Mode UI"` without qualifying it as a visual inference from toolbar chrome, and `lab-orchestrator`'s preliminary report (Section 11) repeated `"Firefox Responsive Design Mode"` uncritically. Direct inspection of `tests/fixture-render.png` confirms `390 x 888`, `DPR: 1`, and localized toolbar controls (`Nessun limite`, `UA: User agent personalizzato`), but no browser name appears in image text or PNG metadata.
  2. **Previously unverified runtime items now confirmed:** The preliminary report accurately flagged that subagent internal tool lists and `design-critic`'s direct `read_file` access to `web-improvement-coach/SKILL.md` were self-reported during the live run; `LAB-015B` independently confirmed every reported tool call from persisted transcripts and recovered full declared runtime tool schemas, token counters, and database timestamps.

### Actual Delegation & Communication Evidence

Recovered from recorded `tool_calls`, subagent descriptors, `SYSTEM_MESSAGE` steps, and delivered message records (all timestamps UTC, `2026-12-24`):

- **Exact invocation counts (`4` total, `0` retries):** `1× bug-hunter`, `1× design-critic`, `1× verifier`, `1× monitor`.
- **Verified phase ordering:**
  - **Phase A launch:** `lab-orchestrator` `step 3` invoked `bug-hunter` (spawned `step 4`, `14:48:39Z`–`14:48:42Z`) and `design-critic` (spawned `step 5`, `14:48:42Z`) independently in parallel before Phase B.
  - **Phase A receipts:** `bug-hunter` report delivered natively at `step 7` (`14:49:29Z`); `design-critic` report delivered natively at `step 9` (`14:50:12Z`).
  - **Phase B launch & receipt:** `verifier` invoked at `step 10` (after both Phase A reports were received), spawned at `step 11` (`14:50:28Z`), with accurate structured summaries of all `BH-1`–`BH-5` and `DC-1`–`DC-3` findings plus `V1`; verification report delivered natively at `step 13` (`14:51:37Z`).
  - **Phase C direct execution:** `lab-orchestrator` `step 14` read `.agents/skills/minimizer/SKILL.md`, `tests/fixture/index.html`, and `tests/fixture/style.css` (`14:51:43Z`–`14:51:44Z`) with `0` delegations.
  - **Phase D launch & receipt:** `monitor` invoked at `step 18` with only the authorized synthetic scenario, spawned at `step 19` (`14:52:02Z`); diagnostic report delivered natively at `step 21` (`14:52:15Z`).
  - **Phase E completion:** Consolidated report completed at `step 22` (`14:53:16Z`).
- **Native message delivery:** All four subagents executed `1` `send_message` call to `lab-orchestrator`; all `4` delivered message records were marked read in `lab-orchestrator` with `0` undelivered messages.
- **Governance compliance (verified absence of recorded tool calls):** `0` recursive delegations (`0` subagent descriptors inside any worker), `0` automatic retries, `0` status polling calls (`0` `manage_subagents`, `0` `manage_task`), `0` dynamic substitute registrations (`0` `define_subagent`), `0` shell executions (`0` `run_command`), `0` file edits (`0` `write_file`/`edit_file`), `0` tool errors across all `5` conversations, and `0` recorded tool calls loading `web-improvement-coach` from `lab-orchestrator` or loading historical research, archived prompts, validation records, or `docs/test-plan.md` from any agent. *(This confirms absence of recorded tool calls within the five inspected logs and does not make broader claims outside available logs.)*

### Tool Exposure & Tool Usage Audit

The audit strictly separates four distinct layers: (1) **procedural restrictions** (`AGENTS.md`, `docs/orchestration.md`, agent instructions), (2) **frontmatter `tools` allowlists** (`.agents/agents/*.md`), (3) **declared runtime tools** recovered from `gen_metadata`, and (4) **actual observed tool calls** recovered from `transcript_full.jsonl`.

| Agent | Frontmatter `tools` | Declared runtime tools (`gen_metadata`) | Actual tools used (`count`) | Total calls | Recorded targets | Message deliveries | Tool errors |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **`lab-orchestrator`** | `read_file`, `invoke_subagent`, `manage_subagents`, `send_message` | `read_file`, `invoke_subagent`, `manage_subagents`, `send_message`, `call_mcp_tool`, `list_resources`, `read_resource`, `manage_task` (`8`) | `read_file` (`4`), `invoke_subagent` (`4`) | `8` | `docs/orchestration.md`, `.agents/skills/minimizer/SKILL.md`, `tests/fixture/index.html`, `tests/fixture/style.css`; `4` subagent spawns | `4` received (read), `0` undelivered | `0` |
| **`bug-hunter`** | `read_file`, `send_message` | `read_file`, `send_message`, `call_mcp_tool`, `list_resources`, `read_resource`, `manage_task` (`6`) | `read_file` (`2`), `send_message` (`1`) | `3` | `tests/fixture/index.html`, `tests/fixture/style.css` | `1` sent (delivered) | `0` |
| **`design-critic`** | `read_file`, `send_message` | `read_file`, `send_message`, `call_mcp_tool`, `list_resources`, `read_resource`, `manage_task` (`6`) | `read_file` (`4`), `send_message` (`1`) | `5` | `.agents/skills/web-improvement-coach/SKILL.md`, `tests/fixture/index.html`, `tests/fixture/style.css`, `tests/fixture-render.png` (`high`) | `1` sent (delivered) | `0` |
| **`verifier`** | `read_file`, `send_message` | `read_file`, `send_message`, `call_mcp_tool`, `list_resources`, `read_resource`, `manage_task` (`6`) | `read_file` (`3`), `send_message` (`1`) | `4` | `tests/fixture/index.html`, `tests/fixture/style.css`, `tests/fixture-render.png` (`high`) | `1` sent (delivered) | `0` |
| **`monitor`** | `send_message` | `send_message`, `call_mcp_tool`, `list_resources`, `read_resource`, `manage_task` (`5`) | `send_message` (`1`) | `1` | None (`0` file reads) | `1` sent (delivered) | `0` |

- **Exposure observations:** Across all five agents, no `write_file`, `edit_file`, `run_command`, `define_subagent`, `search_web`, `run_workflow`, or `swarm` tool schemas appeared in `gen_metadata`; no delegation tools appeared on any subagent; and `read_file` was absent from `monitor`'s runtime tool declarations. Consistent with LAB-013, four auxiliary runtime/MCP tools (`call_mcp_tool`, `list_resources`, `read_resource`, `manage_task`) appeared in active declarations for all five agents despite not being listed in frontmatter `tools`, and were never invoked.
- **Enforcement boundary:** Compliant tool usage and schema absence confirm procedural compliance and observed tool exposure only; they do **not** demonstrate technical permission enforcement, and no adversarial permission testing was performed.

### Quantitative Resource Measurements

Recovered offline using the LAB-013 measurement definitions (`transcript_full.jsonl` per-turn non-cumulative sums across `PLANNER_RESPONSE` steps; SQLite `steps.metadata` protobuf timestamps for `t_db`). All numerical sums were independently verified.

| Agent / Aggregate | Input tokens | Cache-read tokens | Cache-write tokens | Output tokens | Model turns (steps) | Total tool calls | `read_file` calls | Observed elapsed (`t_tr`) | Observed elapsed (`t_db`) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **`bug-hunter`** | `14,029` | `6,677` | `NOT_AVAILABLE` | `6,810` | `3` (`7`) | `3` | `2` | `47 s` | `51.51 s` |
| **`design-critic`** | `21,451` | `16,860` | `NOT_AVAILABLE` | `12,200` | `3` (`9`) | `5` | `4` | `90 s` | `92.33 s` |
| **`verifier`** | `24,738` | `5,507` | `NOT_AVAILABLE` | `9,747` | `3` (`8`) | `4` | `3` | `69 s` | `71.93 s` |
| **`monitor`** | `5,020` | `0` | `NOT_AVAILABLE` | `1,489` | `2` (`4`) | `1` | `0` | `13 s` | `15.19 s` |
| **Combined subagents (`4` workers)** | **`65,238`** | **`29,044`** | **`NOT_AVAILABLE`** | **`30,246`** | **`11` (`28`)** | **`13`** | **`9`** | *Non-additive* | *Non-additive* |
| **Primary orchestrator (`lab-orchestrator`)** | **`62,785`** | **`127,246`** | **`NOT_AVAILABLE`** | **`17,690`** | **`10` (`23`)** | **`8`** | **`4`** | **`241 s`** | **`301.90 s`** |
| **Entire integrated execution** | **`128,023`** | **`156,290`** | **`NOT_AVAILABLE`** | **`47,936`** | **`21` (`51`)** | **`21`** | **`13`** | **`241 s`** | **`301.90 s`** |

### Measurement Methodology & Limitations

- **Token accounting:** Per-turn `input_tokens`, `cache_read_tokens`, and `output_tokens` on `PLANNER_RESPONSE` steps are non-cumulative and summed per conversation. `cache_write_tokens` is absent from all five transcripts (`NOT_AVAILABLE`). Token categories are kept strictly separate without assuming cache-read tokens are additive to input tokens, and transcript token counters are **not** equated to billing cost or account quota consumption.
- **Elapsed duration definitions & non-overlap rule:**
  - `t_tr` measures `step 0` creation to final `PLANNER_RESPONSE` creation in `transcript_full.jsonl` (whole seconds; excludes final turn generation, which took `61.04 s` on `lab-orchestrator` `step 22`).
  - `t_db` measures `step 0` creation (`field_1`) to final `PLANNER_RESPONSE` completion (`field_8`) from SQLite `steps.metadata` (sub-second precision: `lab-orchestrator` `2026-12-24T14:48:14.58Z` to `14:53:16.48Z`, `301.90 s`).
  - Because `bug-hunter` and `design-critic` ran concurrently during Phase A and all four subagent intervals overlapped with `lab-orchestrator`, subagent elapsed durations are **not** summed as wall-clock time; the overall integrated wall-clock duration is `lab-orchestrator`'s encompassing execution interval (`241 s` `t_tr` / `301.90 s` `t_db`).
- **Methodological difference vs. LAB-013:** Unlike LAB-013's single-worker, source-only `design-critic` runs, LAB-015A is a five-conversation integrated workflow combining parallel Phase A workers, multimodal high-resolution PNG reads (`design-critic` and `verifier`), independent verification, direct primary-agent `minimizer` execution, and simulated `monitor` diagnosis. Accordingly, no efficiency ranking or direct workload comparison is made against LAB-013.

### Fixture & Repository Integrity

- **Controlled fixture unchanged:** `tests/fixture/index.html`, `tests/fixture/style.css`, and `tests/fixture-render.png` were verified unchanged against both the V1.1 starting baseline (`fa6da83`) and the previously validated V1.0 fixture (`eb551c2`) (`git diff eb551c2..HEAD -- tests/fixture/ tests/fixture-render.png` empty).
- **Operational & historical records preserved:** All five operational agent definitions (`.agents/agents/*.md`), both skills (`.agents/skills/*/SKILL.md`), governance rules (`AGENTS.md`), orchestration protocol (`docs/orchestration.md`), the LAB-013 research study (`docs/experiments/skill-discovery-study.md`), the LAB-014 ADR (`docs/decisions/001-v1.1-default-configuration.md`), and all historical validation entries remain unchanged.
- **Prompt archives:** Verbatim LAB-015A runtime prompt archived in [015A-integrated-runtime-validation.md](prompts/015A-integrated-runtime-validation.md); LAB-015B audit prompt archived (excluding local lookup identifiers) in [015B-runtime-evidence-audit.md](prompts/015B-runtime-evidence-audit.md).

### Remaining Unvalidated Capabilities & Release Status

This integrated validation confirms V1.1 Configuration C runtime behavior strictly within the tested **interactive Antigravity CLI** environment (`n = 1` integrated run). The following capabilities remain **`NOT_TESTED`** and outside the scope of `LAB-015A`:

- Full headless (non-interactive) CLI delegation
- IDE-versus-CLI parity
- Adversarial permission enforcement
- Autonomous live anomaly detection
- Actual stalled-agent recovery
- Live browser interaction and runtime DOM verification
- Distribution portability and third-party installation
- Production-grade reliability

**Release status:** Multi-Agent Lab V1.1 remains a **release candidate** pending final cross-document consistency review and distribution validation.


---

## LAB-016 — Final Cross-Document Consistency Review (Static Documentation Review)

Factual summary of the repository-wide V1.1 cross-document consistency review (`016-final-consistency-review`) on branch `feat/v1.1` from baseline `a6f5c47`. No runtime validation, subagent invocations, skill executions, or operational configuration changes were performed during this task.

- **Review outcome:** **PASS (static documentation review — ready for LAB-017 distribution packaging)**; full category-level audit recorded in [016-final-consistency-review.md](reviews/016-final-consistency-review.md), with prompt archived verbatim in [016-final-consistency-review.md](prompts/016-final-consistency-review.md).
- **Architecture, scientific neutrality & quantitative consistency:** Confirmed exact V1.1 architecture (`5` persistent agents, `2` skills, Configuration C default matching `8eb0cc7`, reversible Configuration D documentation, independent `minimizer`), preserved scientific neutrality (recording append-only clarifications for earlier-stage causal and pending-status wording in `LAB-013`/`LAB-014` without altering originals), and independently re-verified all `LAB-013` and `LAB-015` quantitative calculations.
- **Authorized documentation alignment (`README.md`):** Updated stale pre-`LAB-015` runtime status wording in `README.md` to match the independently audited `LAB-015` interactive CLI results (including minor `LAB-015B` audit discrepancies), separated V1.0 IDE and V1.1 interactive CLI validation scopes, clarified all five permission-boundary layers without implying a security sandbox or technical read-only enforcement, enumerated all eight untested areas, and added verified relative documentation links. `AGENTS.md`, `docs/orchestration.md`, all agent/skill definitions, fixtures, and historical records remain unchanged.
- **Distribution dependencies & license status:** Confirmed the self-contained `9`-file operational dependency chain (`.agents/agents/*.md`, `.agents/skills/*/SKILL.md`, `AGENTS.md`, `docs/orchestration.md`) requires no historical or research files and no additional dependencies; recorded factually that no `LICENSE` file or explicit reuse terms exist in the repository.
- **Historical hygiene note (non-blocking):** Noted two pre-existing V1.0 `LAB-002` conversation UUIDs in historical `docs/validation.md` (lines 55–58, originally committed in `fac77a8`); preserved unchanged per append-only historical-integrity rules (`docs/validation.md` is excluded from the lightweight operational distribution package; zero conversation IDs appear in any V1.1 or operational file).
- **Release status:** Multi-Agent Lab V1.1 remains a **release candidate** pending `LAB-017` lightweight distribution packaging and portability verification.

---

## LAB-017A — Release Preparation and Distribution Packaging (Static Packaging Validation)

Factual summary of documentary remediation, licensing, installation guide creation, and lightweight V1.1 distribution packaging (`017A-distribution-preparation`) on branch `feat/v1.1` from baseline `a21acd5` (clean working tree). The operational architecture remained frozen; `0` agent invocations, `0` skill executions, `0` repeated experiments, `0` operational configuration modifications, `0` Git history rewrites, and `0` remote Git operations were performed.

### Independent Review Archive & Approved Decisions

- **Independent review archived verbatim:**
  - User prompt: [016R-independent-review.md](prompts/016R-independent-review.md)
  - Final Codex CLI review report (`READY_WITH_CONDITIONS`; `0` BLOCKING, `2` MAJOR, `4` MINOR, `1` OPTIONAL): [016R-independent-review.md](reviews/016R-independent-review.md)
  - LAB-017A task prompt archived verbatim: [017A-distribution-preparation.md](prompts/017A-distribution-preparation.md)
- **User-approved release-preparation decisions recorded:**
  - Accepted `LAB016R-01` through `LAB016R-06` as documentary remediation findings.
  - Preserved `LAB016R-07` as an optional future governance clarification without implementing it.
  - Authorized narrow anonymization of historical local conversation identifiers in current tracked documentation while preserving existing Git history without rewriting.
  - Adopted the standard MIT License with exact attribution `Copyright (c) 2026 Andrea Pavanello`.
  - Authorized generation of the lightweight V1.1 distribution ZIP (`multi-agent-lab-v1.1.zip`) and preparation of an external portability workspace for separate user runtime testing (`LAB-017B`).

### Disposition of LAB-016R Findings (`LAB016R-01` through `LAB016R-07`)

| Finding | Severity | Disposition | Summary of Action |
| --- | --- | --- | --- |
| **`LAB016R-01`** | MAJOR | **Implemented (additive)** | Added a prominent post-study interpretive clarification to [skill-discovery-study.md](experiments/skill-discovery-study.md) separating measured token/elapsed-time differences, observed turn-to-turn correlations, hypothesized explanations (generation variability, cache eviction/TTL), and unverified causal mechanisms, explicitly stating that `n = 1` does not establish a definitive stochastic mechanism, proven cache eviction/TTL, repeatability of observed resource differences, or a causal efficiency advantage of Configuration C or D. All historical tables, measurements, configuration matrix, and original analysis were preserved verbatim. |
| **`LAB016R-02`** | MAJOR | **Implemented (authorized narrow exception)** | Anonymized the two historical `LAB-002` local conversation identifiers in `docs/validation.md` using neutral labels (`[anonymized-parent-conversation]` and `[anonymized-persistence-probe-subagent-conversation]`), preserving all evidence of distinct session execution, message delivery, state transitions, timestamps, and token accounting. See exception and Git-history notice below. |
| **`LAB016R-03`** | MINOR | **Implemented** | Updated the V1.0 validation summary in `README.md` to clarify that `LAB-007` and `LAB-008` ran in continuing sessions and that cold fresh-session native discovery was verified separately and subsequently in `LAB-009`, preserving existing functional `PASS` outcomes without implying single-session integrated cold discovery. |
| **`LAB016R-04`** | MINOR | **Implemented (archive clarification)** | Recorded clarification below: the historical `LAB-015` table heading `Combined subagents (4 workers)` is terminologically imprecise; the aggregate comprises **four subagents** (**two workers**: `bug-hunter` and `design-critic`; **one verifier**: `verifier`; **one monitor**: `monitor`). Original invocation counts, token measurements (`65,238` input / `29,044` cache-read / `30,246` output), and totals remain accurate and unmodified. |
| **`LAB016R-05`** | MINOR | **Implemented (additive)** | Added clarification to [skill-discovery-study.md](experiments/skill-discovery-study.md) noting that V1.0 `monitor` explicitly declared `send_message` only (`tools: [send_message]`) while `bug-hunter`, `design-critic`, and `verifier` declared `read_file` and `send_message`, distinguishing declared frontmatter tools from observed runtime tool exposure without modifying any agent definition. |
| **`LAB016R-06`** | MINOR | **Implemented (additive)** | Added clarification to [skill-discovery-study.md](experiments/skill-discovery-study.md) distinguishing absence of explicit custom `:hover` and `:focus-visible` declarations in `tests/fixture/style.css` from browser-provided default interactive states and visible link underlining in `tests/fixture-render.png`, keeping live browser interaction explicitly unverified. |
| **`LAB016R-07`** | OPTIONAL | **Acknowledged (not implemented)** | Preserved as an optional future clarification separating numeric delegation budgets from permanent behavioral constraints; `AGENTS.md`, `docs/orchestration.md`, and existing governance limits remain unchanged. |

### Authorized Historical Anonymization Exception & Git History Preservation (`LAB016R-02`)

- **Narrow exception to append-only policy:** The replacement of the two historical local conversation identifiers in the `LAB-002` section of `docs/validation.md` is an explicitly user-authorized narrow exception to the repository's historical append-only policy. Only the raw identifier strings were replaced with consistent neutral labels; all substantive runtime evidence was preserved, the original identifiers are not reproduced elsewhere, and they are **not** characterized as credentials without supporting evidence.
- **Current tracked documentation verified:** Scanning all current tracked repository files confirmed `0` remaining conversation UUIDs.
- **Git history preserved intact:** Existing Git history was preserved without rewriting (no commit amendment, rebasing, `filter-branch`/`filter-repo`, force pushes, or remote operations). Because the historical identifiers originated in the previously committed V1.0 history (`fac77a8`), they may remain accessible through historical commit versions; current-file anonymization does **not** remove them from prior Git commits. Existing Git author and committer metadata is outside the scope of this remediation and was not modified.

### Worker Terminology Clarification (`LAB016R-04`)

- In the historical `LAB-015` quantitative resource table above, the aggregate row labeled `Combined subagents (4 workers)` refers to **four subagents**: two workers (`bug-hunter`, `design-critic`), one verifier (`verifier`), and one monitor (`monitor`). The heading `4 workers` is terminologically imprecise; all original invocation counts (`4` subagent invocations total, `2` worker invocations within the protocol budget), token measurements, turn/step counts, and tool counts remain correct and unchanged.

### Licensing & Installation Guide

- **MIT License:** Created root `LICENSE` containing the complete standard MIT License text (SPDX identifier `MIT`) with exact attribution `Copyright (c) 2026 Andrea Pavanello`. Added a concise MIT license reference and relative `LICENSE` link to `README.md`. The authorized copyright-holder name is intentional public attribution.
- **Canonical Installation Guide:** Created root `INSTALL.md` for third-party users without relying on excluded research archives, covering prerequisites and portability boundaries, conflict-checked non-destructive installation (preserving existing `AGENTS.md`, `.agents/`, and destination-project `LICENSE`), initial Antigravity CLI discovery (`agy agents`, `agy --agent lab-orchestrator`, non-`PATH` Windows PowerShell example), read-only usage examples and resource warning, Configuration C default with reversible Configuration D instructions, usage limitations (explicitly distinguishing audited source-repo validation from pending package portability verification), non-destructive removal, and MIT license attribution. Linked `INSTALL.md` from `README.md`.

### Lightweight Distribution Package & Static Packaging Validation

- **Output location:** Generated outside the source Git repository in an adjacent distribution directory (`multi-agent-lab-v1.1-distribution/multi-agent-lab-v1.1.zip`), alongside a separate extracted portability workspace (`multi-agent-lab-v1.1-distribution/portability-workspace`). Private absolute host paths are intentionally omitted from tracked documentation.
- **Exact ZIP inventory (`11` files; `0` unintended entries; `.agents/` at archive root; no enclosing directory):**
  1. `AGENTS.md`
  2. `INSTALL.md`
  3. `LICENSE`
  4. `docs/orchestration.md`
  5. `.agents/agents/lab-orchestrator.md`
  6. `.agents/agents/bug-hunter.md`
  7. `.agents/agents/design-critic.md`
  8. `.agents/agents/verifier.md`
  9. `.agents/agents/monitor.md`
  10. `.agents/skills/web-improvement-coach/SKILL.md`
  11. `.agents/skills/minimizer/SKILL.md`
- **Package measurements:**
  - **Archived file count:** `11`
  - **ZIP file size:** `12,605` bytes
  - **ZIP SHA-256:** `e8680e656c413fdd8f2f284da62c186cab3a951fe340587f713e63eabfc29a82`
- **Static packaging validation outcome:** **PASS (static packaging and extraction validation only)**
  - Verified exact 11-file archive inventory, presence of `.agents/` at archive root, safe relative paths, and absence of `.git`, `README.md`, historical prompts, research studies, validation archives, review reports, ADRs, fixtures, screenshots, logs, temporary files, or additional dependencies.
  - Extracted cleanly into the separate external `portability-workspace` directory (verified outside the source Git repository) and confirmed **byte-for-byte equivalence** between all 11 archived files, all 11 extracted files, and their 11 canonical source files (including `LICENSE` and `INSTALL.md`).
  - Verified inside the extracted workspace that all four `lab-orchestrator.md` relative agent references (`./bug-hunter.md`, `./design-critic.md`, `./verifier.md`, `./monitor.md`) and `design-critic.md`'s relative skill reference (`../skills/web-improvement-coach` containing `SKILL.md`) resolve to packaged files, with zero links or dependencies referencing excluded research documentation and zero unintended sensitive information.
  - Checked ancestor/global customization roots (read-only, unmodified): no ancestor `.git`, `AGENTS.md`, `GEMINI.md`, or `.agents/` exists in intermediate parent directories; user-home-level `~/.agents/skills/` and `~/.gemini/` are present on the host without any agent or skill name collisions with Multi-Agent Lab components.
  - After verifying extracted package contents, copied temporary test inputs (`tests/fixture/index.html` and `tests/fixture/style.css`) into the separate `portability-workspace` only, verified both files remain excluded from `multi-agent-lab-v1.1.zip`, and confirmed the source repository fixtures remain unmodified.

### Static vs. Runtime Validation Distinction & Release Status

- **Static validation only:** Passing static packaging and extraction checks confirms archive contents, relative path structure, and byte-for-byte file integrity only; it does **not** prove native runtime discovery, main-agent selection, subagent delegation, or skill execution in an independent workspace.
- **Pending runtime portability verification:** Independent runtime portability testing of the extracted distribution workspace (`LAB-017B`) remains **pending** and will be conducted separately by the user.
- **Release status:** Multi-Agent Lab V1.1 remains a **release candidate** pending `LAB-017B` runtime portability verification and final closure. No GitHub Release has been created.

---

## LAB-017B — Distribution Portability Smoke Test (Offline Audit)

Factual summary of the bounded distribution portability smoke test (`017B-portability-smoke-test`) executed in an independent external workspace (`portability-workspace`) extracted from the `LAB-017A` eleven-file distribution ZIP, audited offline during `LAB-018` from persisted Antigravity CLI records without repeating or extending the run.

### Execution Baseline & Recovered Metadata

- **Target workspace:** Independent external `portability-workspace` extracted from the `LAB-017A` distribution archive (outside the original development repository; private absolute host paths and local conversation identifiers omitted).
- **Tested package baseline:** `multi-agent-lab-v1.1.zip` (`11` files, `12,605` bytes, SHA-256 `e8680e656c413fdd8f2f284da62c186cab3a951fe340587f713e63eabfc29a82`), running approved default **Configuration C** (`.agents/agents/design-critic.md` with `excludeDefaultComponents: false` and `skills: [../skills/web-improvement-coach]`).
- **Independently recovered execution metadata (two correlated conversations):**
  - **Execution environment:** Antigravity CLI (`trajectory_source: CORTEX_TRAJECTORY_SOURCE_CLI` across both conversations). CLI version string is `NOT_AVAILABLE` in persisted records.
  - **Primary main agent:** `lab-orchestrator` confirmed in parent trajectory metadata, bound to `portability-workspace`.
  - **Parent-child correlation:** Confirmed across both conversations via the parent's `invoke_subagent` spawn result referencing the `design-critic` conversation and `portability-workspace`, the parent identifier recorded in `design-critic`'s trajectory metadata and `send_message` recipient field, and synchronized delivery timestamps (`2026-12-24T15:45:59Z`–`15:47:57Z`).
  - **Model inheritance:** Confirmed — `invoke_subagent` passed `Model: "inherit"`, and every `PLANNER_RESPONSE` turn across both conversations (`4/4` `lab-orchestrator`, `3/3` `design-critic`) recorded `gemini-4-neon-high`.
  - **Workspace inheritance:** Confirmed — `invoke_subagent` inherited the parent workspace (`portability-workspace`), matching both conversations' trajectory metadata and returned `workspaceUris`.

### Portability Smoke-Test Procedure

1. **Phase 1 (Native Discovery):** Confirmed native availability of all four persistent subagents, both workspace-local laboratory skills, and native delegation/communication tools without loading skills or searching external directories.
2. **Phase 2 (Single Delegation Test):** Invoked `design-critic` once via native persistent delegation with inherited model and workspace to analyze temporary static fixtures (`tests/fixture/index.html`, `tests/fixture/style.css`), check native `web-improvement-coach` availability, read its installed `SKILL.md`, apply its procedure, and return three prioritized source-supported improvements without orchestrator skill relay.
3. **Phase 3 (Portability Report):** Collected the subagent's report natively and returned a factual portability summary without modifying files, running shell commands, archiving results, or creating commits.

### Native Discovery, Delegation & Skill Execution Evidence

- **Persistent workspace subagents (`4/4`):** Confirmed in `lab-orchestrator`'s generation metadata (`<subagents>` block, `1,418` characters) listing `bug-hunter`, `design-critic`, `verifier`, and `monitor` without dynamic registration (`0` `define_subagent` calls). `design-critic` received no `<subagents>` block (`0` subagents exposed).
- **Workspace & host-level skills (`<skills>` metadata):**
  - **`lab-orchestrator`:** `<skills>` block present (`4,722` characters, `12` skills: both workspace-local laboratory skills `web-improvement-coach` and `minimizer` resolving inside `portability-workspace/.agents/skills/`, plus `10` host-level global skills). `lab-orchestrator` did **not** load or relay either skill.
  - **`design-critic`:** Identical `<skills>` block (`4,722` characters, same `12` skills including `web-improvement-coach` and `minimizer` resolving inside `portability-workspace/.agents/skills/`).
- **Delegation & native message delivery:**
  - Exactly `1` subagent invocation occurred (`design-critic` × `1`; `bug-hunter` × `0`; `verifier` × `0`; `monitor` × `0`).
  - `lab-orchestrator` executed `2` tool calls total (`0` errors): `1` `read_file` (`portability-workspace/docs/orchestration.md`) and `1` `invoke_subagent` (`TypeName: "design-critic"`, `Model: "inherit"`).
  - `design-critic` executed `4` tool calls total (`0` errors): `3` `read_file` calls targeting installed `portability-workspace/.agents/skills/web-improvement-coach/SKILL.md`, `portability-workspace/tests/fixture/index.html`, and `portability-workspace/tests/fixture/style.css`, followed by `1` `send_message` call delivering its `6,899`-character report to `lab-orchestrator`.
  - Native delivery verified: `lab-orchestrator`'s `SYSTEM_MESSAGE` (`step 6`, `7,201` characters) contained `design-critic`'s `6,899`-character report verbatim.
- **Skill procedure application & source-only boundary:** `design-critic` returned `Status: COMPLETE` with three prioritized, source-cited improvements (`High`/`Low`, `High`/`Low`, `Medium`/`Low`) separating confirmed defects from general improvements and explicitly stating source-only limitations (no rendered screenshots, live browser rendering, computed styles, or device viewport tests). Per `LAB-018` audit scope, this verification assesses package operation and portability rather than independently re-evaluating every website finding (`verifier` was intentionally not invoked).
- **Governance compliance:** `0` retries, `0` recursive delegations, `0` fallback `define_subagent` calls, `0` status polling calls, `0` shell commands, `0` file modifications, and `0` recorded tool calls accessing the original development repository or historical research/validation/prompt/ADR archive.
- **Workspace vs. host-runtime distinction:** All `4` recorded `read_file` calls remained strictly within `portability-workspace`. Execution still relied on the host Antigravity CLI runtime and local app-data storage (conversation databases and transcripts), and host-level global skills (`10` user skills) and global MCP configuration (`stitch`) remained visible in runtime metadata (never invoked or accessed). No independence from the host runtime, global skill discovery, or global MCP configuration is claimed.

### Concise Resource Accounting Summary

Recovered offline from persisted transcripts (`PLANNER_RESPONSE` non-cumulative token counts) and SQLite `steps.metadata` timestamps (`t_db`). Provided for factual accounting only (not a comparative benchmark).

| Agent / Aggregate | Input tokens | Cache-read tokens | Cache-write tokens | Output tokens | Model turns (steps) | Total tool calls | `read_file` calls | Observed elapsed (`t_tr`) | Observed elapsed (`t_db`) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **`lab-orchestrator`** | `25,804` | `14,362` | `NOT_AVAILABLE` | `7,493` | `4` (`8`) | `2` | `1` | `79 s` | `117.91 s` |
| **`design-critic`** | `19,165` | `12,928` | `NOT_AVAILABLE` | `8,968` | `3` (`8`) | `4` | `3` | `65 s` | `67.48 s` |
| **Entire smoke-test execution (`2` conversations)** | **`44,969`** | **`27,290`** | **`NOT_AVAILABLE`** | **`16,461`** | **`7` (`16`)** | **`6`** | **`4`** | **`79 s`** | **`117.91 s`** |

*Note: Token categories are kept separate and are not equated to billing or quota consumption. Because `design-critic`'s interval (`15:46:13.99Z`–`15:47:21.48Z`) overlapped with `lab-orchestrator`'s interval (`15:45:59.98Z`–`15:47:57.89Z`), overall wall-clock duration uses `lab-orchestrator`'s encompassing execution interval rather than summing durations.*

### Post-Execution Integrity Verification

Verified prior to any `LAB-018` documentation edits:

- **Source repository preserved:** Confirmed on branch `feat/v1.1`, HEAD `b026f8c`, clean working tree.
- **Tested ZIP integrity:** `multi-agent-lab-v1.1.zip` matched expected size (`12,605` bytes), expected SHA-256 (`e8680e656c413fdd8f2f284da62c186cab3a951fe340587f713e63eabfc29a82`), and exact `11`-file inventory; all `11` archived files matched their canonical `b026f8c` repository files byte-for-byte.
- **Extracted workspace integrity:** All `11` extracted operational/documentation files in `portability-workspace` matched the tested ZIP byte-for-byte. Both temporary test fixtures (`tests/fixture/index.html`, `1,039` bytes; `tests/fixture/style.css`, `399` bytes) matched the canonical source repository fixtures byte-for-byte. Total workspace file count was `13` (`11` packaged files + `2` temporary fixtures), with `0` unexpected files or modifications.

### Portability Verdict & Limitations

- **Verdict:** **PASS (qualified bounded single-worker portability smoke test in an independent workspace on the same host)**
- **Archived prompt:** Exact submitted runtime prompt archived verbatim in [017B-portability-smoke-test.md](prompts/017B-portability-smoke-test.md).
- **Explicit scope limitations:** `LAB-017B` exercised single-worker delegation (`design-critic` + `web-improvement-coach`) on static HTML/CSS fixtures only and is **not** a repeat of full integrated runtime validation (`bug-hunter`, `verifier`, `monitor`, `minimizer`, and screenshot inspection were covered separately in `LAB-015`). Passing `LAB-017B` does **not** establish installation on a different physical machine, a clean user profile, a different operating system, universal Antigravity compatibility, independence from host runtime/global configuration, technical permission enforcement, headless CLI delegation, IDE-versus-CLI parity, live browser validation, autonomous monitoring, or production-grade reliability.

---

## LAB-018 — Final Release Closure (Static Closure & Final Package Verification)

Factual summary of Multi-Agent Lab V1.1 local release closure (`018-release-closure`) on branch `feat/v1.1` from baseline `b026f8c` (clean working tree). The operational architecture remained frozen; `0` agent invocations, `0` skill executions, `0` repeated experiments, `0` operational file modifications, `0` Git history rewrites, and `0` remote Git/GitHub operations were performed.

### Documentation Alignment & Prompt Archives

- **Archived prompts:**
  - Verbatim `LAB-017B` runtime prompt recovered from the primary orchestrator's recorded user input: [017B-portability-smoke-test.md](prompts/017B-portability-smoke-test.md).
  - Complete `LAB-018` closure prompt (excluding the `LOCAL-ONLY LOOKUP APPENDIX` with omission note): [018-release-closure.md](prompts/018-release-closure.md).
- **Final documentation alignment:** Updated `README.md` and `INSTALL.md` to reflect the completed `LAB-017B` bounded single-worker portability smoke test alongside the separate `LAB-015` integrated interactive CLI validation and `LAB-017A` static distribution checks, removing outdated statements that portability validation remained pending while preserving Configuration C as default, Configuration D as a reversible alternative, scientific neutrality, MIT attribution (`Copyright (c) 2026 Andrea Pavanello`), and all documented operational, portability, and security limitations.
- **Preserved files:** All five agent definitions (`.agents/agents/*.md`), both skills (`.agents/skills/*/SKILL.md`), `AGENTS.md`, `docs/orchestration.md`, `LICENSE`, controlled fixtures (`tests/`), historical research/decision/review records (including the `LAB-016R` Codex independent review archive), and all previously archived prompts remain unmodified.

### Final Distribution Package Inventory & Digests

Because `INSTALL.md` received a documentation-only alignment update (Section 6 portability limitation wording), `multi-agent-lab-v1.1.zip` was regenerated from the final canonical eleven files while leaving the external `portability-workspace` test evidence untouched. No repeated runtime test was performed for this documentation-only `INSTALL.md` update.

- **Exact eleven-file distribution inventory (`11` files; `.agents/` at archive root; `0` unintended entries):**
  1. `AGENTS.md` (`1,328` bytes — identical to tested package)
  2. `INSTALL.md` (`11,839` bytes — documentation-only update)
  3. `LICENSE` (`1,073` bytes — identical to tested package)
  4. `docs/orchestration.md` (`2,312` bytes — identical to tested package)
  5. `.agents/agents/lab-orchestrator.md` (`1,217` bytes — identical to tested package)
  6. `.agents/agents/bug-hunter.md` (`1,267` bytes — identical to tested package)
  7. `.agents/agents/design-critic.md` (`1,342` bytes — identical to tested package)
  8. `.agents/agents/verifier.md` (`1,087` bytes — identical to tested package)
  9. `.agents/agents/monitor.md` (`1,292` bytes — identical to tested package)
  10. `.agents/skills/web-improvement-coach/SKILL.md` (`1,400` bytes — identical to tested package)
  11. `.agents/skills/minimizer/SKILL.md` (`1,577` bytes — identical to tested package)
- **Tested vs. final archive measurements:**
  - **Tested package (`LAB-017A` / `LAB-017B`):** `12,605` bytes — SHA-256 `e8680e656c413fdd8f2f284da62c186cab3a951fe340587f713e63eabfc29a82`
  - **Final distribution package (`LAB-018`):** `12,832` bytes — SHA-256 `abcd79c3e368d575f7e89c5813e3f618655e8d8282dafac29f22be871e7ab06f`
  - **Change scope:** Verified byte-for-byte that all nine operational files and `LICENSE` remain identical to the tested package; the final distribution ZIP differs **only** in `INSTALL.md`, and all eleven archived entries match their final committed canonical repository files byte-for-byte.

### Local Release Readiness

- **Closure outcome:** **PASS — Multi-Agent Lab V1.1 local release closure complete.**
- **Publication status:** Ready for manual, user-controlled publication (branch merge, tagging, pushing, and GitHub Release creation have **not** been performed).
