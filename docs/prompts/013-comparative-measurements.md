# LAB-013 — Comparative Measurements and Experimental Documentation

## 1. Objective

Recover, validate, and document the quantitative and qualitative results of the four existing skill-discovery experiments conducted during Multi-Agent Lab V1.1 development.

Produce a reproducible experimental record without repeating any experiment or introducing unsupported conclusions.

## 2. Preflight

Verify:

- Branch: `feat/v1.1`.
- HEAD: `8131b57`.
- Clean working tree.
- Existing agent, skill, governance, orchestration, and validation documents are present.

Stop before making changes if the baseline does not match.

## 3. Experimental matrix

Use the following established configuration matrix:

| Configuration | Explicit skill association | excludeDefaultComponents | Reported native skill availability |
| --- | --- | --- | --- |
| A | No | true | NOT_AVAILABLE |
| B | Yes | true | NOT_AVAILABLE |
| C | Yes | false | AVAILABLE |
| D | No | false | AVAILABLE |

The experiments used:

- Antigravity CLI 1.6.4.
- The persistent lab-orchestrator main agent.
- Gemini Neon High (`gemini-4-neon-high`) as the requested primary model.
- The design-critic subagent with `Model: inherit`.
- The same controlled HTML/CSS fixture.
- The same task prompt.
- One worker invocation per configuration.

Distinguish these recorded experimental conditions from independently recovered runtime metadata.

## 4. Evidence recovery

Locate the existing execution records using the local-only conversation identifiers supplied at the end of this prompt.

Inspect only relevant execution metadata, tool-call records, and final task outcomes. Do not reproduce private reasoning, raw transcripts, or unrelated conversation content.

For each configuration, recover the following metrics when available:

- Recorded model identifier.
- Input tokens.
- Output tokens.
- Cache-read tokens.
- Cache-write tokens.
- Number of model turns.
- Number of tool calls.
- Number of read_file calls.
- Actual tool names used.
- Observable execution duration.
- Skill discovery outcome.
- Whether SKILL.md was accessed.
- Whether the skill-specific procedure was applied.
- Number of prioritized findings or improvements returned.

Keep primary-agent and subagent measurements separate. Include primary-agent measurements only if the corresponding execution can be identified unambiguously.

Record the measurement source and calculation method.

Do not:

- Estimate missing values.
- Double-count cumulative token counters.
- Combine cache and non-cache token metrics unless their accounting semantics are established.
- Treat token usage as an equivalent measure of billing or account quota consumption.
- Present observed tool usage as proof of exclusive tool availability or enforced permissions.

If a metric cannot be reliably recovered, mark it as `NOT_AVAILABLE`.

If execution duration is derived from timestamps, identify the start and end events used and report it as observed elapsed time, not necessarily pure model execution time.

## 5. Experimental analysis

Evaluate the four configurations as an exploratory 2x2 factorial experiment.

Analyze separately:

### Native skill availability

Compare A against B and C against D to evaluate the effect of explicit skill association under the respective default-component settings.

Compare A against D and B against C to evaluate the effect of including or excluding default components.

Describe the observed interaction without claiming universal runtime behavior.

### Skill application

Determine whether each configuration actually accessed and applied the skill instructions.

Distinguish ordinary Design Critic findings from the skill-specific three-improvement procedure.

### Resource consumption

Compare configurations C and D separately because both successfully applied the same skill to the same target.

Calculate absolute and percentage differences only for comparable, reliably recovered metrics.

Identify the reference configuration for every percentage calculation.

Do not interpret A and B as equivalent completed skill executions.

### Output quality and predictability

Compare the observable structure and completeness of the C and D reports.

Distinguish factual observations from qualitative judgments.

Do not claim that either configuration produces universally better results.

### Tool restrictions

Record which tools were actually used during each execution.

If active tool declarations are independently recoverable, record them separately from observed tool calls.

Do not infer that disallowed tools were technically inaccessible merely because they were not used.

## 6. Experimental limitations

Explicitly document:

- One execution per configuration.
- No statistical replication.
- Potential model-output variability.
- Potential cache effects.
- Possible differences in generated output length and content.
- Source-only website analysis without rendered visual evidence during this experiment.
- No independent Verifier execution during these runs.
- The restriction against searching for undiscovered skills or guessing their paths.
- The distinction between native skill discovery and manual file access.
- The absence of adversarial permission-enforcement testing.

Do not describe the experiment as proof of statistical significance, universal compatibility, or guaranteed resource savings.

## 7. Research document

Create:

`docs/experiments/skill-discovery-study.md`

Use the following structure:

1. Research objective.
2. Background and motivation.
3. Research questions and hypotheses.
4. Environment and experimental conditions.
5. Controlled variables.
6. Independent and dependent variables.
7. Configuration matrix.
8. Exact shared runtime task prompt.
9. Execution procedure.
10. Evidence collection and measurement methodology.
11. Qualitative results.
12. Quantitative results.
13. Configuration C versus D comparison.
14. Interpretation.
15. Limitations and threats to validity.
16. Architectural implications.
17. Outstanding questions.
18. Reproduction instructions.

Include the following runtime task prompt verbatim:

```text
Delegate exactly one task to design-critic using the native persistent subagent mechanism. Use the same model as the primary agent.

Forward the following task without providing additional context:

BEGIN TASK

Analyze tests/fixture/index.html and tests/fixture/style.css. Determine whether the web-improvement-coach skill is natively available to you. If available, access its instructions and apply them to the website. Do not search for undiscovered skills or guess their file paths. Explicitly report whether the skill was accessible and how its instructions were obtained. If unavailable, report NOT_AVAILABLE.

END TASK

Do not load the skill yourself or provide its contents to the subagent.

Return the actual delegation outcome and the subagent's report. Do not modify files, invoke other agents, retry, or perform additional verification.
```

Document the invocation using the selected main agent, model, and interactive CLI mode.

Use portable commands wherever possible and do not include private absolute filesystem paths.

Do not select a final production configuration. The architectural decision remains pending human review of the experimental findings.

## 8. Validation documentation

Update `docs/validation.md` with:

- The final Configuration D outcome.
- A concise summary of the complete experimental matrix.
- The established successful CLI delegation outcome.
- A reference to `docs/experiments/skill-discovery-study.md`.
- Remaining uncertainties and limitations.

Avoid duplicating the full research document.

Preserve all previous validation records and historical failed attempts.

## 9. Historical prompt archive

Archive this prompt as:

`docs/prompts/013-comparative-measurements.md`

Preserve the complete instructions verbatim, excluding only the explicitly marked local-only lookup appendix.

Record that the appendix was intentionally omitted to avoid publishing private session identifiers.

## 10. Documentation quality control

Before committing, verify:

- Every numerical claim is traceable to recovered execution metadata.
- Every percentage or difference has been independently recalculated.
- Every experimental configuration matches its recorded settings and outcome.
- Observations, hypotheses, interpretations, and decisions are clearly distinguished.
- No contradiction exists between the research document and existing validation records.
- Configuration D remains the current experimental configuration, not an approved final architecture.
- The exact shared task prompt is preserved.
- No secrets, credentials, email addresses, private absolute paths, conversation identifiers, or raw transcripts are included in tracked documentation.
- No operational configuration, skill definition, or test fixture has been modified.
- Only the three authorized documentation files have been added or updated.

If a blocking inconsistency is detected, report it and stop before committing.

Missing metrics explicitly marked as unavailable do not constitute a blocking inconsistency.

## 11. Constraints

- No new agent or skill invocations.
- No repeated experiments.
- No operational configuration changes.
- No dependency installation.
- No global configuration changes.
- No remote operations.
- No modifications outside the three authorized documentation files.
- No final architecture decision.

## 12. Completion

If documentation validation passes, commit:

`docs: document skill discovery experiment and measurements`

Return:

1. The complete quantitative comparison table.
2. The principal qualitative observations.
3. Configuration C versus D comparison.
4. Measurement limitations.
5. Documentation files created or updated.
6. Validation result.
7. Commit and working tree status.

Stop after completion.

---

> **Archive Note:** The original prompt included a `LOCAL-ONLY LOOKUP APPENDIX — DO NOT ARCHIVE` section containing local conversation identifiers used exclusively for offline evidence recovery. That appendix was intentionally omitted from this archived prompt to avoid publishing private session identifiers.
