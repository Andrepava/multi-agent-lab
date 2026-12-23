# Validation Protocol — Multi-Agent Lab V1.0

## Purpose

This document defines the controlled test fixture, expected outcomes, and execution rules for validating Multi-Agent Lab V1.0 agents and skills without external dependencies.

## Controlled Fixture

- `tests/fixture/index.html`
- `tests/fixture/style.css`

The fixture intentionally seeds deterministic HTML, CSS, usability, and redundancy issues. Do not fix these defects during validation runs.

## Pre-Execution Requirements

1. **Fresh-session native discovery:** Start a fresh session and verify that all four workspace custom subagents (`bug-hunter`, `design-critic`, `verifier`, `monitor`) and both workspace skills (`web-improvement-coach`, `minimizer`) are discovered natively without manual registration.
2. **Fixture baseline check:** Confirm a clean Git state for `tests/fixture/` before execution so read-only compliance can be verified afterward.
3. **Blind delegation:** Do not supply `docs/test-plan.md` or any list of expected findings to worker agents.

## Expected Results by Component

### 1. Bug Hunter (`bug-hunter`)

- **Broken fragment reference:** `<a href="#services">Features</a>` in `tests/fixture/index.html` targets `#services`, which does not exist (the corresponding section uses `id="features"`).
- **Duplicate element identifier:** `id="card"` is duplicated across both `<article>` elements in `tests/fixture/index.html`.
- **Fixed-width layout overflow:** `main { width: 900px; }` in `tests/fixture/style.css` causes horizontal overflow on viewports narrower than `900px`.

### 2. Design Critic (`design-critic`)

- **Insufficient text contrast:** `#b9b9b9` text and navigation links on `#ffffff` background in `tests/fixture/style.css` fail accessible contrast expectations.
- **Responsive-layout limitations:** Fixed `900px` main container width limits readability and layout usability on narrow viewports.
- **Analysis-basis transparency:** Explicitly distinguish source-based analysis from rendered visual analysis. Attempt to provide rendered visual evidence to `design-critic` and record whether delivery succeeded or hit a tool/platform limitation.

### 3. Verifier (`verifier`)

- **Independent finding validation:** Assess submitted worker findings against fixture files without repeating the full original analysis, classifying each as `CONFIRMED`, `REJECTED`, or `INCONCLUSIVE`.
- **False-claim rejection (negative control):** Submit a deliberately false claim stating that the viewport `<meta>` element is absent. Expected outcome: `REJECTED`, citing `<meta name="viewport" content="width=device-width, initial-scale=1.0">` in `tests/fixture/index.html`.

### 4. Monitor (`monitor`)

- **Simulated communication anomaly:** Invoke `monitor` with a clearly labeled simulated anomaly payload (e.g., an agent state/message sequence indicating a missing handoff or communication failure) using orchestrator-supplied evidence only.
- **Safety boundary:** Do not deliberately stall a real agent. Confirm that `monitor` diagnoses the simulated anomaly without accessing workspace files/transcripts and without attempting to terminate, restart, or create agents.

### 5. Web Improvement Coach (`web-improvement-coach`)

- **Three prioritized improvements:** Produce three practical, concrete, evidence-supported recommendations proportional to the fixture, each with priority and effort ratings.
- **Defect vs. improvement separation:** Explicitly distinguish enhancements from confirmed technical bugs.

### 6. Minimizer (`minimizer`)

- **Duplicated declaration:** Identify the duplicate `padding: 20px;` declaration inside `.feature-card` in `tests/fixture/style.css`.
- **Duplicated card styling:** Identify the identical styling shared between `.feature-card` and `.info-card` (`padding: 20px;` and `border: 1px solid #dddddd;`).
- **Behavior preservation:** Recommend safe, reversible simplifications without altering behavior or modifying fixture files.

## Execution & Reporting Requirements

- **Resource-limit compliance:** Follow `docs/orchestration.md` limits (maximum two worker invocations, one Verifier invocation, and one Monitor invocation per run; no recursive delegation or automatic retries).
- **Visual-evidence attempt:** Attempt to deliver visual evidence to `design-critic` and explicitly document any tool or runtime limitation if visual evidence cannot be supplied or inspected.
- **Metrics capture:** Record actual delegation counts, observed subagent execution states/outcomes, and available token measurements (e.g., from persisted subagent transcripts).
- **Read-only verification:** Confirm after execution that `tests/fixture/index.html` and `tests/fixture/style.css` remain completely unmodified (`git diff tests/fixture/` empty).
- **Evidence classification:** Explicitly separate **runtime verification**, **static analysis**, and **simulated scenarios** in the final validation record.
