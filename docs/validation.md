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
