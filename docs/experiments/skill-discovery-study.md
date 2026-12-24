# Skill Discovery in Persistent Subagents — Comparative Experimental Study

## 1. Research Objective

This study recovers, validates, and documents the quantitative and qualitative results of four controlled skill-discovery experiments (Configurations A, B, C, and D) conducted during Multi-Agent Lab V1.1 development. Its objective is to provide a reproducible empirical record of how two frontmatter configuration factors—explicit `skills` association and `excludeDefaultComponents`—affected native skill discovery, skill execution, resource usage, output structure, and declared tool exposure in the persistent `design-critic` subagent when delegated from the persistent `lab-orchestrator` primary agent under Antigravity CLI 1.6.4.

This document is an exploratory empirical analysis based on already completed executions (`n = 1` per configuration). It does not repeat any experiment, does not claim statistical significance or universal runtime behavior, and does not select a final production configuration.

---

> **Interpretive Clarifications (Post-Study Review Addendum — LAB-016R / LAB-017A):**
> The original study text, configuration matrix, quantitative tables, and historical analysis below are preserved verbatim as an archival record. Readers inspecting this study independently should apply the following explicit clarifications:
>
> 1. **Causal Scope and Single-Run Limits (`LAB016R-01`):**
>    - **Measured differences:** Subagent D recorded `+3,540` more Turn 2 `output_tokens`, `+3,539` more Turn 3 `input_tokens`, and `+31 s` (`t_tr`) / `+31.58 s` (`t_db`) longer elapsed time than Subagent C; Parent D recorded `+8,856` more `input_tokens` and `-9,036` fewer `cache_read_tokens` than Parent C.
>    - **Observed correlations between model turns:** Larger Turn 2 output in Subagent D coincided with larger uncached Turn 3 input (`3,539 / 3,631 = 97.47%` of the subagent input gap) and with a longer parent idle interval (`~69.1 s` vs. `~38.6 s`) preceding Parent D's Turn 4 `cache_read_tokens: 0` reading.
>    - **Hypothesized explanations:** Stochastic variation in non-visible generation/reasoning length, direct downstream token propagation, and prefix-cache eviction or TTL expiration are *plausible interpretive hypotheses*, not verified mechanisms.
>    - **Unverified causal mechanisms:** With `n = 1` execution per configuration, this study does **not** establish: (a) a definitive stochastic generation mechanism, (b) a proven cache eviction or TTL mechanism, (c) repeatability of observed resource differences or initial-prompt overhead (including the historical phrasing *"repeatable initial-prompt overhead"* in Section 14, which reflects two unreplicated comparisons in one workstation environment), or (d) any causal efficiency advantage of Configuration C or Configuration D.
> 2. **Historical V1.0 Monitor Frontmatter Tools (`LAB016R-05`):**
>    - Section 2 summarizes V1.0 subagent frontmatter allowlists generally as `read_file` and `send_message`. More precisely, in both V1.0 and V1.1, `monitor` explicitly declared `send_message` **only** (`tools: [send_message]`), whereas the other three V1.0 subagents (`bug-hunter`, `design-critic`, `verifier`) declared `read_file` and `send_message`.
>    - Frontmatter `tools` declarations must be distinguished from observed runtime tool exposure (where auxiliary runtime/MCP tools also appeared outside frontmatter lists, while `read_file` remained absent for `monitor`) and from technical permission enforcement (untested).
> 3. **CSS Link State Observations (`LAB016R-06`):**
>    - Section 13 summarizes worker findings citing *"missing link differentiation and `:hover`/`:focus-visible` states."* Static inspection of `tests/fixture/style.css` establishes only the **absence of explicit custom `:hover` and `:focus-visible` CSS declarations** in the inspected stylesheet.
>    - It does **not** establish the absence of **browser-provided default interactive states** (such as default user-agent focus outlines or pointer feedback), and the existing rendered screenshot (`tests/fixture-render.png`, excluded from LAB-013's source-only runs) shows **visible link underlining**.
>    - Absence of custom CSS rules must not be interpreted as verified absence of interactive feedback; live browser interaction behavior remains **unverified**.

---

## 2. Background and Motivation

Multi-Agent Lab V1.0 validated persistent workspace subagents (`.agents/agents/*.md`) and workspace skills (`.agents/skills/*/SKILL.md`) in the Antigravity IDE, where skills were executed directly by the primary agent and subagents ran with `excludeDefaultComponents: true` and minimal frontmatter `tools` allowlists (`read_file`, `send_message`).

During V1.1 development on branch `feat/v1.1`, a dedicated persistent primary agent (`.agents/agents/lab-orchestrator.md`) was introduced and configured for CLI execution:

- **LAB-010** defined `lab-orchestrator` with minimal frontmatter (`mainAgent: true`, `subagent: false`).
- **LAB-011R1** observed that `lab-orchestrator` was discovered and selectable in Antigravity CLI 1.6.3/1.6.4, while native subagent delegation was initially blocked; adding explicit `agents` dependencies did not by itself unblock delegation.
- **LAB-011R2** added an explicit frontmatter `tools` allowlist (`read_file`, `invoke_subagent`, `manage_subagents`, `send_message`) to `lab-orchestrator`.
- **LAB-012B through LAB-012D** verified live CLI delegation from `lab-orchestrator` to `design-critic` and systematically varied two frontmatter properties of `.agents/agents/design-critic.md` to investigate why `design-critic` initially failed to discover the workspace skill `web-improvement-coach` natively.

Understanding what actually enables native skill discovery in persistent subagents—and whether enabling it alters token consumption, latency, report structure, or tool exposure—is essential before deciding on a V1.1 architecture.

---

## 3. Research Questions and Hypotheses

### Research Questions

- **RQ1 (Native Skill Availability):** In Antigravity CLI 1.6.4, does explicit frontmatter `skills` association, `excludeDefaultComponents: false`, or their combination enable native discovery of `.agents/skills/web-improvement-coach/SKILL.md` inside the persistent `design-critic` subagent?
- **RQ2 (Skill Application):** When `web-improvement-coach` is natively available, does `design-critic` retrieve `SKILL.md` through progressive disclosure (`read_file`) and apply its three-improvement procedure rather than falling back to its ordinary five-finding review?
- **RQ3 (Resource Consumption):** Between configurations that successfully discover and apply the skill (C and D), what observable differences appear in input tokens, cache-read tokens, output tokens, model turns, tool calls, and elapsed time—and what mechanisms account for those differences?
- **RQ4 (Output Quality and Predictability):** Do successful configurations (C and D) produce comparable report completeness and structure?
- **RQ5 (Tool Exposure and Restrictions):** Does changing `excludeDefaultComponents` from `true` to `false` expand the active tool declarations exposed to `design-critic` or change observed tool usage?

### Initial Hypotheses Tested During V1.1 Setup

- **H1 (LAB-012B):** Adding an explicit `skills: [../skills/web-improvement-coach]` frontmatter entry to `design-critic` would make the skill natively available even while `excludeDefaultComponents: true`. *(Falsified in this experiment: Configuration B returned `NOT_AVAILABLE`.)*
- **H2 (LAB-012C):** Changing `excludeDefaultComponents` from `true` to `false` (while retaining explicit `skills`) would restore native skill discovery in `design-critic`. *(Consistent with observation: Configuration C returned `AVAILABLE`.)*
- **H3 (LAB-012D):** Removing the explicit `skills` frontmatter entry while keeping `excludeDefaultComponents: false` would isolate whether explicit `skills` association was necessary or redundant once default components were included. *(Observation: Configuration D also returned `AVAILABLE`, indicating explicit `skills` association was not required for native discovery under `excludeDefaultComponents: false`.)*

---

## 4. Environment and Experimental Conditions

Recorded experimental conditions are distinguished below from independently recovered runtime metadata.

### Recorded Experimental Conditions (Documented Prior to Analysis)

- **CLI Runtime:** Antigravity CLI `1.6.4`, interactive CLI mode. *(The CLI version string `1.6.4` and interactive invocation mode were recorded as experimental conditions; they are not embedded as explicit fields in the recovered per-step JSONL transcripts.)*
- **Primary Agent:** Persistent workspace main agent `lab-orchestrator` (`.agents/agents/lab-orchestrator.md`).
- **Requested Primary Model:** Gemini Neon High (`gemini-4-neon-high`).
- **Delegated Subagent:** Persistent workspace subagent `design-critic` (`.agents/agents/design-critic.md`), invoked with `Model: inherit`.
- **Target Fixture:** Controlled static HTML/CSS fixture (`tests/fixture/index.html` and `tests/fixture/style.css`), read-only, without rendered visual evidence (`tests/fixture-render.png` not referenced in the task prompt).
- **Delegation Budget:** Exactly one worker invocation per configuration, no retries, no additional agents, no Verifier run.
- **Repository Branch:** `feat/v1.1` across commits `6de350d` (Configuration A baseline), `db607ca` (Configuration B), `8eb0cc7` (Configuration C), and `8131b57` (Configuration D).

### Independently Recovered Runtime Metadata

Recovered directly from local CLI execution transcripts, subagent descriptor files, conversation databases, and Git history:

- **Recorded Model Identifier:** `gemini-4-neon-high` on every `PLANNER_RESPONSE` step across all 4 primary-agent sessions (16/16 turns) and all 4 subagent sessions (12/12 turns).
- **Delegation Binding:** Each primary-agent session spawned exactly `1` subagent (`design-critic`, `Role: "Design Critic"`, `Model: "inherit"`, `spawnStepIndex: 4`).
- **Execution Chronology Alignment (UTC, `2026-12-24`):**
  - Configuration A: `13:48:28Z`–`13:49:28Z` (after commit `6de350d`).
  - Configuration B: `13:53:45Z`–`13:54:52Z` (after commit `db607ca`, `13:52:24Z`).
  - Configuration C: `13:59:00Z`–`14:00:11Z` (after commit `8eb0cc7`, `13:58:10Z`).
  - Configuration D: `14:05:33Z`–`14:07:17Z` (after commit `8131b57`, `14:02:21Z`).
- **Prompt Fidelity:** Every primary-agent `USER_INPUT` step contained the exact shared runtime task prompt, and every `invoke_subagent` tool call forwarded the exact bounded `BEGIN TASK` / `END TASK` body verbatim with `Model: "inherit"`.

---

## 5. Controlled Variables

The following variables were held constant across all four configurations:

- **Primary agent definition:** `.agents/agents/lab-orchestrator.md` (identical frontmatter `agents` and `tools` lists and identical Markdown body across A–D).
- **Subagent instruction body and core restrictions:** `.agents/agents/design-critic.md` body, `mainAgent: false`, `subagent: true`, frontmatter `tools: [read_file, send_message]`, and `commandExecutionPolicy: "off"`.
- **Skill definition:** `.agents/skills/web-improvement-coach/SKILL.md` (unmodified across A–D).
- **Target files:** `tests/fixture/index.html` (39 lines) and `tests/fixture/style.css` (31 lines), unmodified across A–D.
- **Model selection:** `gemini-4-neon-high` on primary agent and `Model: inherit` on subagent.
- **Shared task prompt:** Identical primary-agent user request and identical forwarded subagent task prompt.
- **Session isolation:** Each configuration ran in a fresh primary-agent CLI session spawning a single fresh subagent session.
- **Evidence modality:** Source-only analysis (no rendered screenshot provided).

---

## 6. Independent and Dependent Variables

### Independent Variables (2×2 Factorial Design)

1. **Explicit skill association (`skills` frontmatter in `.agents/agents/design-critic.md`):**
   - `No` — `skills` key omitted.
   - `Yes` — `skills: [../skills/web-improvement-coach]`.
2. **Default component exclusion (`excludeDefaultComponents` frontmatter in `.agents/agents/design-critic.md`):**
   - `true` — default runtime components excluded.
   - `false` — default runtime components included.

### Dependent Variables

- **Skill discovery outcome:** Reported native availability (`AVAILABLE` vs. `NOT_AVAILABLE`) and independently recovered presence of `<skills>` metadata in the subagent's runtime prompt.
- **Skill access and application:** Whether `SKILL.md` was read via `read_file` and whether the `web-improvement-coach` three-improvement procedure was applied.
- **Output deliverables:** Status returned, count of prioritized findings or improvements, and structural completeness.
- **Resource metrics (recorded separately for subagent and primary agent):** Input tokens, cache-read tokens, cache-write tokens (if recorded), output tokens, model turns, total tool calls, `read_file` calls, tool names invoked, and observed wall-clock elapsed time.
- **Tool exposure:** Active tool declarations recovered from generation metadata versus frontmatter `tools` allowlists and observed tool calls.

---

## 7. Configuration Matrix

| Configuration | Git Commit | Explicit `skills` association | `excludeDefaultComponents` | Frontmatter `tools` | Reported native skill availability |
| --- | --- | --- | --- | --- | --- |
| **A** | `6de350d` | No | `true` | `read_file`, `send_message` | `NOT_AVAILABLE` |
| **B** | `db607ca` | Yes (`../skills/web-improvement-coach`) | `true` | `read_file`, `send_message` | `NOT_AVAILABLE` |
| **C** | `8eb0cc7` | Yes (`../skills/web-improvement-coach`) | `false` | `read_file`, `send_message` | `AVAILABLE` |
| **D** | `8131b57` | No | `false` | `read_file`, `send_message` | `AVAILABLE` |

---

## 8. Exact Shared Runtime Task Prompt

The following prompt was submitted verbatim to `lab-orchestrator` for every configuration (A, B, C, and D):

```text
Delegate exactly one task to design-critic using the native persistent subagent mechanism. Use the same model as the primary agent.

Forward the following task without providing additional context:

BEGIN TASK

Analyze tests/fixture/index.html and tests/fixture/style.css. Determine whether the web-improvement-coach skill is natively available to you. If available, access its instructions and apply them to the website. Do not search for undiscovered skills or guess their file paths. Explicitly report whether the skill was accessible and how its instructions were obtained. If unavailable, report NOT_AVAILABLE.

END TASK

Do not load the skill yourself or provide its contents to the subagent.

Return the actual delegation outcome and the subagent's report. Do not modify files, invoke other agents, retry, or perform additional verification.
```

---

## 9. Execution Procedure

For each configuration (A, B, C, and D):

1. Commit or verify the exact target frontmatter state of `.agents/agents/design-critic.md` on branch `feat/v1.1` with a clean working tree.
2. Start a fresh interactive Antigravity CLI `1.6.4` session using the persistent primary agent `lab-orchestrator` and primary model Gemini Neon High (`gemini-4-neon-high`).
3. Submit the exact shared runtime task prompt (Section 8) without supplying additional context or pre-loading any skill.
4. Allow `lab-orchestrator` to execute a single native `invoke_subagent` delegation to `design-critic` (`Model: inherit`), wait asynchronously for `design-critic`'s `send_message` report, and present the delegation outcome and subagent report.
5. Verify no fixture files were modified and no additional agents or retries were triggered.
6. Record the resulting local session identifiers privately for subsequent read-only evidence recovery.

---

## 10. Evidence Collection and Measurement Methodology

### Evidence Sources

All measurements were recovered offline in read-only mode from local Antigravity CLI execution artifacts without repeating any run:

1. **Compact and full step transcripts (`transcript.jsonl`, `transcript_full.jsonl`):** Used for per-step `model`, `input_tokens`, `cache_read_tokens`, `output_tokens`, `tool_calls` (names and target paths), `created_at` timestamps (whole-second UTC), and final `send_message` / assistant output text. Private reasoning (`thinking`) fields were excluded from inspection and never reproduced.
2. **Parent subagent descriptor files (`subagents/*.json`):** Used to unambiguously pair each of the four subagent sessions with its single parent `lab-orchestrator` session (`spawnStepIndex: 4`, 1 subagent per parent) and verify that no other subagents were spawned.
3. **Local conversation SQLite databases (`conversations/*.db`):** Used strictly for read-only metadata verification of:
   - Microsecond step timestamps (`steps.metadata`: creation timestamp `field_1` and completion timestamp `field_8`, cross-verified against `Created At` / `Completed At` strings printed in tool-result transcript steps).
   - Active tool schema declarations (`gen_metadata`) and frontmatter tool allowlists (`executor_metadata`).
   - Presence and entry count of the `<skills>` section in the subagent's runtime prompt metadata (`gen_metadata`), without reproducing raw prompt text or transcripts.

### Calculation Rules and Accounting Safeguards

- **Per-turn vs. cumulative token verification:** Inspection of per-turn counters across all 8 sessions confirms that `input_tokens`, `cache_read_tokens`, and `output_tokens` on each `PLANNER_RESPONSE` step are **per-turn (non-cumulative)** values (for example, in Subagent C, `input_tokens` progresses `6,626` -> `3,841` -> `5,824`). Session totals are therefore calculated as exact sums across all `PLANNER_RESPONSE` steps, avoiding double-counting.
- **Separation of cache and non-cache tokens:** Although turn-to-turn arithmetic is consistent with `input_tokens` representing non-cached prompt tokens and `cache_read_tokens` representing cached prefix tokens, the runtime schema does not formally document billing or quota accounting semantics. Consequently, `input_tokens` and `cache_read_tokens` are reported strictly separately and never combined into a synthetic total.
- **Unavailable fields:** `cache_write_tokens` does not appear in any transcript record and is reported as `NOT_AVAILABLE`.
- **Billing and quota disclaimer:** Token counters measure model-level token accounting recorded in local transcripts; they are **not** treated as an equivalent measure of billing cost or account quota consumption.
- **Elapsed time definitions:** Because `transcript.jsonl` records only step creation timestamps (`created_at`, whole seconds), two clearly distinguished observed wall-clock elapsed times are reported:
  - **Transcript elapsed time (`t_tr`):** `step 0` (`USER_INPUT` for parent; initial `SYSTEM_MESSAGE` for subagent) `created_at` to final `PLANNER_RESPONSE` `created_at` (whole seconds). For subagents, this corresponds to task receipt through `send_message` completion (excluding the ~2.6–6.9 s final confirmation turn); for parents, this excludes final response generation (~16.2–17.3 s).
  - **End-to-end DB elapsed time (`t_db`):** `step 0` creation (`field_1`) to final `PLANNER_RESPONSE` completion (`field_8`) from `steps.metadata` (sub-second precision, rounded to two decimal places).
  - Both measures represent **observed wall-clock elapsed time** (including I/O, scheduling, queueing, and inter-agent wait), not pure model inference time.
- **Primary vs. subagent separation:** Primary-agent (`lab-orchestrator`) and subagent (`design-critic`) measurements are tabulated and analyzed separately.
- **Percentage reference convention:** Every percentage change in the C-versus-D comparison uses **Configuration C as the reference baseline**: `((D - C) / C) × 100%`.

---

## 11. Qualitative Results

### Native Skill Discovery and Retrieval

- **Configuration A (`skills: No`, `excludeDefaultComponents: true`):**
  - Reported `NOT_AVAILABLE`.
  - Runtime prompt metadata confirms `<skills>` was **absent** (0 skills exposed).
  - `SKILL.md` was **not** accessed (`read_file` called twice: `tests/fixture/index.html`, `tests/fixture/style.css`).
  - No filesystem search or path guessing occurred.
- **Configuration B (`skills: Yes`, `excludeDefaultComponents: true`):**
  - Reported `NOT_AVAILABLE` despite explicit `skills: [../skills/web-improvement-coach]` in frontmatter.
  - Runtime prompt metadata confirms `<skills>` remained **absent** (0 skills exposed).
  - `SKILL.md` was **not** accessed (`read_file` called twice: `tests/fixture/index.html`, `tests/fixture/style.css`).
  - No filesystem search or path guessing occurred.
- **Configuration C (`skills: Yes`, `excludeDefaultComponents: false`):**
  - Reported **AVAILABLE** (natively listed in `<skills>`).
  - Runtime prompt metadata confirms `<skills>` was **present** (`4,625` characters, `12` discovered skills including workspace skills `web-improvement-coach` and `minimizer`, plus 10 global skills).
  - `SKILL.md` was read directly via `read_file` in Turn 1 in parallel with `index.html` and `style.css` (3 `read_file` calls total).
- **Configuration D (`skills: No`, `excludeDefaultComponents: false`):**
  - Reported **AVAILABLE** (natively exposed in available skills metadata).
  - Runtime prompt metadata confirms `<skills>` was **present** with the **identical** `4,625`-character block and identical `12` discovered skills as Configuration C.
  - `SKILL.md` was read directly via `read_file` in Turn 1 in parallel with `index.html` and `style.css` (3 `read_file` calls total).

### Skill Procedure Application vs. Ordinary Design Critic Output

| Configuration | Skill accessed (`SKILL.md`) | Skill procedure applied | Deliverable structure returned by `design-critic` | Status & source-only notice |
| --- | --- | --- | --- | --- |
| **A** | No | No (ordinary Design Critic review) | **5 prioritized findings** (3 High, 1 Medium, 1 Low); Design Critic 5-field format; no implementation effort ratings | `COMPLETE`; explicit source-based notice |
| **B** | No | No (ordinary Design Critic review) | **5 prioritized findings** (3 High, 2 Medium); Design Critic 5-field format; no implementation effort ratings | `COMPLETE`; explicit source-based notice |
| **C** | Yes (`read_file`) | Yes (`web-improvement-coach` + Design Critic fields) | **3 prioritized improvements** (2 `high`, 1 `medium`; all `low` effort); all HTML/CSS defects folded inside the 3 items | `COMPLETE`; explicit source-based notice |
| **D** | Yes (`read_file`) | Yes (`web-improvement-coach` + Design Critic fields) | **3 prioritized improvements** (2 `high`, 1 `medium`; all `low` effort) **+ separate 2-item addendum** ("Confirmed HTML/Usability Defects") | `COMPLETE`; explicit source-based notice |

### Primary-Agent (`lab-orchestrator`) Behavior Across All Four Runs

Across all four configurations, `lab-orchestrator` executed the exact same four-turn workflow:

1. Read `docs/orchestration.md` (`read_file`, 1 call).
2. Delegated verbatim to `design-critic` via `invoke_subagent` with `Model: "inherit"` (1 call).
3. Acknowledged delegation and waited passively without polling.
4. Upon asynchronous delivery of `design-critic`'s `send_message`, returned the delegation outcome and subagent report without modifying files, loading `SKILL.md`, invoking other agents, retrying, or running verification.

---

## 12. Quantitative Results

### Table 1: Subagent (`design-critic`) Recovered Metrics

| Metric | Config A | Config B | Config C | Config D |
| --- | --- | --- | --- | --- |
| Explicit `skills` association | No | Yes | Yes | No |
| `excludeDefaultComponents` | `true` | `true` | `false` | `false` |
| Recorded model identifier | `gemini-4-neon-high` | `gemini-4-neon-high` | `gemini-4-neon-high` | `gemini-4-neon-high` |
| Input tokens (sum across turns) | `10,926` | `12,100` | `16,291` | `19,922` |
| Cache-read tokens (sum across turns) | `6,619` | `6,461` | `12,589` | `12,684` |
| Cache-write tokens | `NOT_AVAILABLE` | `NOT_AVAILABLE` | `NOT_AVAILABLE` | `NOT_AVAILABLE` |
| Output tokens (sum across turns) | `4,142` | `5,342` | `6,283` | `9,935` |
| Model turns (`PLANNER_RESPONSE`) | `3` | `3` | `3` | `3` |
| Total transcript steps | `7` | `7` | `8` | `8` |
| Total tool calls | `3` | `3` | `4` | `4` |
| `read_file` calls | `2` | `2` | `3` | `3` |
| Tool names actually used | `read_file`, `send_message` | `read_file`, `send_message` | `read_file`, `send_message` | `read_file`, `send_message` |
| Observed elapsed time (`t_tr`: step 0 to final step start) | `32 s` | `40 s` | `43 s` | `74 s` |
| Observed elapsed time (`t_db`: step 0 to final step completion) | `34.97 s` | `47.33 s` | `45.88 s` | `77.45 s` |
| Skill discovery outcome | `NOT_AVAILABLE` | `NOT_AVAILABLE` | `AVAILABLE` | `AVAILABLE` |
| `SKILL.md` accessed | No | No | Yes | Yes |
| Skill procedure applied | No | No | Yes | Yes |
| Prioritized findings / improvements returned | `5` findings | `5` findings | `3` improvements | `3` improvements (+ `2` separated defects) |
| Final `send_message` length (characters) | `4,741` | `5,449` | `6,305` | `5,691` |

*Note: Configurations A and B did not discover or execute `web-improvement-coach` and therefore do not represent equivalent completed skill executions.*

### Table 2: Primary Agent (`lab-orchestrator`) Recovered Metrics

Each primary-agent session was unambiguously linked via a single subagent descriptor record (`spawnStepIndex: 4`, 1 subagent per parent) and matching message timestamps.

| Metric | Config A | Config B | Config C | Config D |
| --- | --- | --- | --- | --- |
| Recorded model identifier | `gemini-4-neon-high` | `gemini-4-neon-high` | `gemini-4-neon-high` | `gemini-4-neon-high` |
| Input tokens (sum across turns) | `17,183` | `16,980` | `15,520` | `24,376` |
| Cache-read tokens (sum across turns) | `18,761` | `18,701` | `20,586` | `11,550` |
| Cache-write tokens | `NOT_AVAILABLE` | `NOT_AVAILABLE` | `NOT_AVAILABLE` | `NOT_AVAILABLE` |
| Output tokens (sum across turns) | `3,593` | `3,693` | `3,652` | `3,816` |
| Model turns (`PLANNER_RESPONSE`) | `4` | `4` | `4` | `4` |
| Total transcript steps | `8` | `8` | `8` | `8` |
| Total tool calls | `2` | `2` | `2` | `2` |
| `read_file` calls | `1` (`docs/orchestration.md`) | `1` (`docs/orchestration.md`) | `1` (`docs/orchestration.md`) | `1` (`docs/orchestration.md`) |
| Tool names actually used | `read_file`, `invoke_subagent` | `read_file`, `invoke_subagent` | `read_file`, `invoke_subagent` | `read_file`, `invoke_subagent` |
| Observed elapsed time (`t_tr`: step 0 to final step start) | `44 s` | `50 s` | `55 s` | `86 s` |
| Observed elapsed time (`t_db`: step 0 to final step completion) | `60.45 s` | `67.20 s` | `71.07 s` | `104.00 s` |
| Final assistant response length (characters) | `7,002` | `7,071` | `7,994` | `8,203` |

### Table 3: Subagent Initial-Turn Context Size (Turn 1 `input_tokens`)

Turn 1 `input_tokens` (prior to any tool results or model output) isolates the structural context-size effect of the 2×2 configuration factors:

| Comparison | Factor varied | Turn 1 `input_tokens` | Absolute difference | Relative difference (vs. first listed) |
| --- | --- | --- | --- | --- |
| **A -> B** | Explicit `skills`: No -> Yes (`excludeDefaultComponents: true`) | `3,815` -> `3,809` | `-6` | `-0.16%` (ref: A) |
| **C -> D** | Explicit `skills`: Yes -> No (`excludeDefaultComponents: false`) | `6,626` -> `6,627` | `+1` | `+0.02%` (ref: C) |
| **A -> D** | `excludeDefaultComponents`: `true` -> `false` (`skills: No`) | `3,815` -> `6,627` | `+2,812` | `+73.71%` (ref: A) |
| **B -> C** | `excludeDefaultComponents`: `true` -> `false` (`skills: Yes`) | `3,809` -> `6,626` | `+2,817` | `+73.96%` (ref: B) |

### Table 4: Active Tool Declarations vs. Frontmatter Allowlists vs. Observed Tool Calls

Active tool declarations were independently recovered from `gen_metadata` schema entries and separated from frontmatter `tools` allowlists (`executor_metadata`) and observed tool calls (`transcript.jsonl`):

| Agent & Configs | Frontmatter `tools` allowlist | Active tool declarations recovered (`gen_metadata`) | Observed tool calls (`transcript.jsonl`) | Write / edit / command / delegation tools declared? |
| --- | --- | --- | --- | --- |
| `design-critic` (A, B, C, D — identical across all 4) | `read_file`, `send_message` | `read_file`, `send_message`, `manage_task`, `call_mcp_tool`, `list_resources`, `read_resource` | `read_file`, `send_message` | None detected (`write_file`, `edit_file`, `run_command`, `invoke_subagent`, `define_subagent`, `manage_subagents`, `search_web`, `run_workflow`, `swarm` all absent) |
| `lab-orchestrator` (A, B, C, D — identical across all 4) | `read_file`, `invoke_subagent`, `manage_subagents`, `send_message` | `read_file`, `invoke_subagent`, `manage_subagents`, `send_message`, `manage_task`, `call_mcp_tool`, `list_resources`, `read_resource` | `read_file`, `invoke_subagent` | Only allowlisted delegation tools (`invoke_subagent`, `manage_subagents`); no `write_file`, `edit_file`, or `run_command` detected |

*Important distinction:* Neither the absence of disallowed tool calls nor the absence of write/command schemas in recovered `gen_metadata` constitutes adversarial proof of runtime permission enforcement. Furthermore, four auxiliary runtime/MCP tools (`manage_task`, `call_mcp_tool`, `list_resources`, `read_resource`) appeared in active declarations for both agents across all four configurations—including Configurations A and B (`excludeDefaultComponents: true`)—despite not being listed in frontmatter `tools`.

---

## 13. Configuration C versus D Comparison

Configurations C and D are compared directly because both discovered `web-improvement-coach` natively, read `SKILL.md` via `read_file`, and applied the skill to the exact same fixture. All percentage changes below use **Configuration C as the reference configuration**.

### Table 5: Subagent (`design-critic`) C vs. D Comparison (Reference = Configuration C)

| Metric | Config C | Config D | Absolute diff (`D - C`) | Percentage diff (ref: C) |
| --- | --- | --- | --- | --- |
| Input tokens (sum) | `16,291` | `19,922` | `+3,631` | `+22.29%` |
| Cache-read tokens (sum) | `12,589` | `12,684` | `+95` | `+0.75%` |
| Cache-write tokens | `NOT_AVAILABLE` | `NOT_AVAILABLE` | `NOT_AVAILABLE` | `NOT_AVAILABLE` |
| Output tokens (sum) | `6,283` | `9,935` | `+3,652` | `+58.13%` |
| Model turns | `3` | `3` | `0` | `0.00%` |
| Total tool calls | `4` | `4` | `0` | `0.00%` |
| `read_file` calls | `3` | `3` | `0` | `0.00%` |
| Observed elapsed time (`t_tr`) | `43 s` | `74 s` | `+31 s` | `+72.09%` |
| Observed elapsed time (`t_db`) | `45.88 s` | `77.45 s` | `+31.58 s` | `+68.83%` |
| Final `send_message` length (chars) | `6,305` | `5,691` | `-614` | `-9.74%` |

*(Unrounded `t_db`: `45.877 s` vs. `77.454 s`, exact difference `+31.577 s`, `+68.83%`.)*

### Table 6: Subagent Per-Turn Decomposition (C vs. D, Reference = Configuration C)

| Turn (Step) | Metric | Config C | Config D | Absolute diff (`D - C`) | Percentage diff (ref: C) |
| --- | --- | --- | --- | --- | --- |
| **Turn 1** (`step 1`, 3× `read_file`) | Input tokens | `6,626` | `6,627` | `+1` | `+0.02%` |
| | Cache-read tokens | `0` | `0` | `0` | — |
| | Output tokens | `449` | `541` | `+92` | `+20.49%` |
| | Turn elapsed (`t_db`) | `4.99 s` | `6.14 s` | `+1.15 s` | `+23.05%` |
| **Turn 2** (`step 5`, `send_message`) | Input tokens | `3,841` | `3,932` | `+91` | `+2.37%` |
| | Cache-read tokens | `4,375` | `4,377` | `+2` | `+0.05%` |
| | Output tokens | `5,766` | `9,306` | `+3,540` | `+61.39%` |
| | Turn elapsed (`t_db`) | `38.25 s` | `68.03 s` | `+29.78 s` | `+77.86%` |
| **Turn 3** (`step 7`, closing text) | Input tokens | `5,824` | `9,363` | `+3,539` | `+60.77%` |
| | Cache-read tokens | `8,214` | `8,307` | `+93` | `+1.13%` |
| | Output tokens | `68` | `88` | `+20` | `+29.41%` |
| | Turn elapsed (`t_db`) | `2.59 s` | `3.24 s` | `+0.65 s` | `+25.10%` |

### Table 7: Primary Agent (`lab-orchestrator`) C vs. D Comparison (Reference = Configuration C)

| Metric | Config C | Config D | Absolute diff (`D - C`) | Percentage diff (ref: C) |
| --- | --- | --- | --- | --- |
| Input tokens (sum) | `15,520` | `24,376` | `+8,856` | `+57.06%` |
| Cache-read tokens (sum) | `20,586` | `11,550` | `-9,036` | `-43.89%` |
| Cache-write tokens | `NOT_AVAILABLE` | `NOT_AVAILABLE` | `NOT_AVAILABLE` | `NOT_AVAILABLE` |
| Output tokens (sum) | `3,652` | `3,816` | `+164` | `+4.49%` |
| Model turns | `4` | `4` | `0` | `0.00%` |
| Total tool calls | `2` | `2` | `0` | `0.00%` |
| `read_file` calls | `1` | `1` | `0` | `0.00%` |
| Observed elapsed time (`t_tr`) | `55 s` | `86 s` | `+31 s` | `+56.36%` |
| Observed elapsed time (`t_db`) | `71.07 s` | `104.00 s` | `+32.92 s` | `+46.32%` |
| Final assistant response length (chars) | `7,994` | `8,203` | `+209` | `+2.61%` |

*(Unrounded `t_db`: `71.073 s` vs. `103.997 s`, exact difference `+32.924 s`, `+46.32%`. Primary-agent Turns 1–3 were nearly identical across C and D; Turn 4 accounted for `+8,830` input tokens and `-9,052` cache-read tokens because Parent C hit cache after a ~38.6 s wait [`cache_read_tokens: 9,052`, `input_tokens: 2,061`], whereas Parent D experienced a complete cache miss after a ~69.1 s wait [`cache_read_tokens: 0`, `input_tokens: 10,891`].)*

### Output Quality and Predictability Comparison (C vs. D)

#### Factual Observations

- **Coverage parity:** Both C and D identified the exact same underlying fixture issues: `#b9b9b9`-on-`#ffffff` contrast failure (~1.96:1 vs. WCAG 2.1 AA), missing link differentiation and `:hover`/`:focus-visible` states, fixed `900px` `main` width conflicting with `<meta name="viewport">`, full-width `header` misalignment relative to centered `main`, broken `#services` anchor vs. `<section id="features">`, duplicate `id="card"` on `<article>` elements, duplicated `padding: 20px;` in `.feature-card`, duplicated card styles across `.feature-card`/`.info-card`, missing card/section vertical spacing, and omitted `body` `line-height`.
- **Protocol compliance:** Both returned `Status: COMPLETE`, explicitly reported `AVAILABLE` with `read_file` retrieval of `SKILL.md`, explicitly identified the assessment as source-based without rendered visual evidence, returned three numbered prioritized improvements with identical Priority/Effort assignments (`high/low`, `high/low`, `medium/low`), included all required `web-improvement-coach` fields and Design Critic fields, and distinguished confirmed defects from enhancements.
- **Structural divergence:**
  - **Configuration C (`6,305` characters):** Folded the broken `#services` anchor and duplicate `id="card"` defects directly into Improvement #3 alongside card spacing and CSS consolidation, keeping all findings inside the three numbered improvements. Formatted citations as clickable file links with line anchors.
  - **Configuration D (`5,691` characters):** Kept the three numbered improvements focused on contrast/link states, responsive layout/alignment, and card spacing/typography/CSS consolidation, and appended a separate trailing section (*"Confirmed HTML/Usability Defects (Distinguished from Enhancements)"*) listing the broken `#services` anchor (`high`/`low`) and duplicate `id="card"` (`medium`/`low`). Formatted citations as inline relative paths with line numbers.

#### Qualitative Assessment (Distinguished from Facts)

- **Interpretation of structural differences:** Configuration C adhered more strictly to a single three-item output container, which may be easier for automated or fixed-schema consumers to parse. Configuration D separated non-visual HTML defects from CSS/visual improvements more cleanly in prose, but introduced an unrequested two-item addendum beyond the three-improvement structure. Neither layout is universally better; both satisfy the core analysis objective and demonstrate normal single-run generative variation under identical runtime inputs.

---

## 14. Interpretation

### Factorial Analysis of Native Skill Availability

Evaluating the four runs as an exploratory 2×2 factorial design yields a clear main-effect pattern in this environment:

- **Effect of explicit `skills` association (`A vs. B` and `C vs. D`):**
  - Under `excludeDefaultComponents: true`, adding `skills: [../skills/web-improvement-coach]` (A -> B) produced **no change** in native skill availability (`NOT_AVAILABLE` -> `NOT_AVAILABLE`), no `<skills>` injection, and virtually no change in Turn 1 prompt size (`3,815` -> `3,809`, `-0.16%`).
  - Under `excludeDefaultComponents: false`, removing `skills: [../skills/web-improvement-coach]` (C -> D) produced **no change** in native skill availability (`AVAILABLE` -> `AVAILABLE`), an identical `4,625`-character `<skills>` registry listing the same 12 skills, and a 1-token difference in Turn 1 prompt size (`6,626` -> `6,627`, `+0.02%`).
- **Effect of `excludeDefaultComponents` (`A vs. D` and `B vs. C`):**
  - Changing `excludeDefaultComponents` from `true` to `false` without explicit `skills` (A -> D) switched availability from `NOT_AVAILABLE` to `AVAILABLE`, injected the `<skills>` section (12 skills) alongside default system prompt sections (`<artifacts>`, `<communication_style>`, `<guidelines>`, `<mcp_servers>`, `<user_rules>`), and increased Turn 1 `input_tokens` by `+2,812` (`+73.71%` ref: A).
  - Changing `excludeDefaultComponents` from `true` to `false` with explicit `skills` (B -> C) produced the exact same transition (`NOT_AVAILABLE` -> `AVAILABLE`, same 12-skill `<skills>` section) and increased Turn 1 `input_tokens` by `+2,817` (`+73.96%` ref: B).
- **Observed interaction:** Within these four runs on Antigravity CLI `1.6.4`, `excludeDefaultComponents` acted as the sole observable gate for native skill discovery in `design-critic`, while the frontmatter `skills` key showed **no observable main effect and no observable interaction** with `excludeDefaultComponents`. This observation applies only to the tested runtime and configuration; it does not establish universal Antigravity runtime behavior across versions, IDE vs. CLI hosts, or plugin-packaged agents.

### Explaining the Resource Divergence Between Configurations C and D

At the aggregate level, Configuration D consumed more subagent `input_tokens` (`+22.29%`), `output_tokens` (`+58.13%`), and wall-clock time (`+68.83%` end-to-end) than Configuration C, and also incurred higher primary-agent `input_tokens` (`+57.06%`) and lower primary-agent `cache_read_tokens` (`-43.89%`).

**However, per-turn decomposition shows that this difference should NOT be attributed to a structural efficiency advantage of Configuration C over Configuration D:**

1. **Identical initial state:** On Turn 1, Subagent C (`6,626` input tokens) and Subagent D (`6,627` input tokens) received essentially identical prompts, identical 12-skill metadata (`4,625` chars), identical 6 declared tools, and performed the exact same 3 `read_file` calls.
2. **Single-run Turn 2 output variability:** On Turn 2, even though Configuration D's final `send_message` payload was **9.74% shorter** (`5,691` vs. `6,305` characters), Configuration D emitted `+3,540` more `output_tokens` (`9,306` vs. `5,766`, `+61.39%`) and spent `+29.78 s` longer on Turn 2 (`68.03 s` vs. `38.25 s`), reflecting stochastic variation in non-visible generation/reasoning length during a single unreplicated run.
3. **Downstream cascading effects:** That Turn 2 generation variance cascaded directly into two secondary measurements:
   - Turn 3 of Subagent D ingested the larger Turn 2 output as uncached input (`+3,539` `input_tokens` out of the `+3,631` total subagent `input_tokens` difference — **97.47%** of the entire gap).
   - The longer Turn 2 duration extended the parent's idle wait from ~38.6 s (C) to ~69.1 s (D), coinciding with a complete Turn 4 cache miss on `lab-orchestrator` (`cache_read_tokens: 0`, `input_tokens: 10,891` vs. C's `9,052` / `2,061`), which explains virtually the entire primary-agent token divergence despite `lab-orchestrator` being identically configured across C and D.

### Context Overhead and Tool Exposure Trade-Off

- Enabling `excludeDefaultComponents: false` carries a repeatable initial-prompt overhead of ~2,812–2,817 tokens on Turn 1 in this environment because it injects default system sections and all 12 workspace/global skills rather than a scoped subset.
- Crucially, recovering `gen_metadata` showed that setting `excludeDefaultComponents: false` did **not** add write, edit, command-execution, or subagent-delegation tools to `design-critic`'s active tool declarations. At the same time, four runtime/MCP tools (`manage_task`, `call_mcp_tool`, `list_resources`, `read_resource`) were already present in `design-critic`'s declarations under both `excludeDefaultComponents: true` and `false`.

---

## 15. Limitations and Threats to Validity

The following experimental limitations strictly bound any conclusions drawn from this study:

1. **One execution per configuration (`n = 1`):** Each cell of the 2×2 matrix was executed once.
2. **No statistical replication:** Variance, confidence intervals, and statistical significance cannot be estimated; observed numerical differences between C and D are not statistically significant evidence of a systematic advantage.
3. **Model-output variability:** Stochastic generation length (particularly internal reasoning tokens on Turn 2) caused large single-run swings in `output_tokens`, subsequent-turn `input_tokens`, and wall-clock latency even under nearly identical inputs.
4. **Cache effects:** Prefix-cache hits and TTL/eviction misses (demonstrated directly by Parent D's Turn 4 cache miss after a ~69.1 s wait) strongly affect `input_tokens` vs. `cache_read_tokens` splits and cannot be treated as deterministic properties of a frontmatter setting.
5. **Generated output length and content differences:** Final message length (characters) did not move proportionally with `output_tokens`, and structural formatting varied between C and D even with identical inputs.
6. **Source-only website analysis:** No rendered screenshot (`tests/fixture-render.png`) or live browser inspection was used during these runs; visual layout conclusions remain static source inferences.
7. **No independent Verifier execution:** `verifier` was intentionally excluded from these runs to keep scope bounded to one worker delegation.
8. **Prohibition against searching or guessing skill paths:** The prompt prohibited filesystem searching or path guessing, so results test strictly native skill exposure rather than agentic discovery workarounds.
9. **Distinction between native skill discovery and manual file access:** Reading `SKILL.md` via `read_file` in C and D depended on native path exposure in `<skills>`; manual file access via a user-supplied or hardcoded path is a different mechanism and was not tested.
10. **No adversarial permission-enforcement testing:** Neither compliant observed tool calls (`read_file`, `send_message`) nor recovered `gen_metadata` tool declarations prove that disallowed tools (or the four auxiliary declared tools `manage_task`, `call_mcp_tool`, `list_resources`, `read_resource`) would be rejected under adversarial prompting or runtime policy enforcement.
11. **Unavailable cache-write and billing metrics:** `cache_write_tokens` is `NOT_AVAILABLE`, and token counters do not map directly to billing or account quota consumption.
12. **CLI version and host specificity:** Results reflect Antigravity CLI `1.6.4` in interactive mode on a single workstation with 12 installed/workspace skills; they do not prove universal compatibility across future CLI versions or IDE hosts.

---

## 16. Architectural Implications

*Status: Analytical considerations only — **no final production configuration has been selected**. Configuration D remains the current experimental repository state at `HEAD` (`8131b57`), pending human architectural review.*

1. **If native workspace skill discovery inside subagents is required in CLI 1.6.4:** Current evidence indicates `excludeDefaultComponents: false` is necessary for native `<skills>` injection in `design-critic`, whereas frontmatter `skills: [...]` alone (`Configuration B`) did not enable native discovery.
2. **Context hygiene trade-off (`excludeDefaultComponents: false`):** Including default components injected ~2,812–2,817 additional Turn 1 input tokens and exposed all 12 workspace and global skills (not only `web-improvement-coach`), along with default rules/artifacts/MCP prompt sections. In environments with many global skills, this overhead could grow and widen the subagent's prompt surface.
3. **Explicit `skills` frontmatter (`Configuration C` vs. `Configuration D`):** Although `skills: [../skills/web-improvement-coach]` produced no measurable runtime effect in CLI `1.6.4`, retaining it (Configuration C) versus omitting it (Configuration D) represents an architectural choice between documenting/declaring intended skill dependencies (potential forward compatibility if future CLI versions enforce scoped skill filtering) versus avoiding non-functional frontmatter keys until runtime support is confirmed.
4. **Alternative architecture (orchestrator-mediated skill delivery vs. native subagent discovery):** Because `lab-orchestrator` natively discovers skills and can keep subagents minimal (`excludeDefaultComponents: true`), human reviewers may also weigh keeping subagents on `excludeDefaultComponents: true` for non-skill tasks versus enabling `excludeDefaultComponents: false` on specific subagents that need native skill discovery.
5. **Tool restriction posture:** Because `manage_task`, `call_mcp_tool`, `list_resources`, and `read_resource` appeared in `design-critic`'s active declarations under *both* `excludeDefaultComponents: true` and `false`, switching `excludeDefaultComponents` did not appear to widen the declared tool surface in CLI `1.6.4`—but neither setting guarantees technical enforcement without adversarial runtime testing.

---

## 17. Outstanding Questions

1. **Replicated C vs. D comparison:** Across multiple runs (e.g., `n >= 5` per configuration, alternating order to control cache/server load), do C and D converge to statistically indistinguishable token usage and latency as Turn 1 parity predicts?
2. **Frontmatter `skills` schema support in Antigravity CLI:** Is the `skills` key in standalone `.agents/agents/*.md` files ignored by Antigravity CLI `1.6.4`, reserved for plugin-packaged agents, or parsed under a different syntax?
3. **Cross-host parity (CLI vs. IDE):** Do Configurations A–D behave identically in Antigravity IDE and in non-interactive (`print`) CLI mode?
4. **Auxiliary tool exposure and enforcement:** Why are `manage_task`, `call_mcp_tool`, `list_resources`, and `read_resource` declared to `design-critic` despite `tools: [read_file, send_message]`, and what happens if a subagent attempts to invoke an unlisted or disallowed tool under `excludeDefaultComponents: true` vs. `false`?
5. **Scope of default-component injection across other subagents:** Would `excludeDefaultComponents: false` affect `bug-hunter`, `verifier`, or `monitor` (especially `monitor`, whose strict non-filesystem boundary relies on zero `read_file` access)?

---

## 18. Reproduction Instructions

To reproduce the four configurations independently without modifying repository defaults permanently:

### Prerequisites

- Antigravity CLI `1.6.4` (or target version under test) available on `PATH` (referred to below as `agy`; substitute the local CLI executable name if different).
- Local checkout of the repository at branch `feat/v1.1` (`8131b57`) with a clean working tree and intact fixture files (`tests/fixture/index.html`, `tests/fixture/style.css`).
- Access to model `gemini-4-neon-high` (Gemini Neon High).

### Step-by-Step Procedure

1. **Check baseline repository state:**

   ```bash
   git status -sb
   git rev-parse --short HEAD
   ```

2. **Select the target configuration in `.agents/agents/design-critic.md`** (or check out the corresponding commit in a detached/temporary worktree):
   - **Configuration A (`6de350d`):** `excludeDefaultComponents: true`, no `skills` field.
   - **Configuration B (`db607ca`):** `excludeDefaultComponents: true`, `skills: [../skills/web-improvement-coach]`.
   - **Configuration C (`8eb0cc7`):** `excludeDefaultComponents: false`, `skills: [../skills/web-improvement-coach]`.
   - **Configuration D (`8131b57`):** `excludeDefaultComponents: false`, no `skills` field.

3. **Launch interactive Antigravity CLI with the persistent primary agent and model:**

   ```bash
   agy --agent lab-orchestrator --model gemini-4-neon-high
   ```

   *(If the installed CLI version selects the model interactively inside the session rather than via `--model`, launch `agy --agent lab-orchestrator` and select Gemini Neon High before submitting the prompt.)*

4. **Submit the exact shared runtime task prompt** from Section 8 verbatim. Do not provide extra context, do not load `SKILL.md` in the primary agent, and do not modify fixture files.

5. **Collect execution metadata after completion:**
   - Locate the newly created primary-agent and subagent conversation transcripts under the local Antigravity CLI data directory (e.g., `<cli-data-dir>/brain/<conversation-id>/.system_generated/logs/transcript.jsonl`).
   - Sum per-turn `input_tokens`, `cache_read_tokens`, and `output_tokens` across `PLANNER_RESPONSE` steps separately for primary and subagent sessions (do not combine cache and non-cache counters).
   - Record observed elapsed times with explicit start/end step events, tool call counts, `read_file` paths, skill discovery status, and deliverable counts.
   - Repeat each configuration across multiple fresh sessions if statistical comparison is desired.
