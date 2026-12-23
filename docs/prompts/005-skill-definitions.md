# LAB-005 — Portable Skill Definitions

## Objective

Create the two reusable Agent Skills required by Multi-Agent Lab V1.0.

## Preflight

Verify:

- Current branch: `main`.
- Current HEAD: `67952a5`.
- Clean working tree.

Stop if the baseline does not match.

## Skill definitions

Create `.agents/skills/web-improvement-coach/SKILL.md`:

```markdown
---
name: web-improvement-coach
description: Suggests three practical, prioritized improvements to a website. Use when explicitly requested to improve website quality, accessibility, usability, maintainability, or presentation.
---

# Objective

Identify three concrete, actionable improvements that provide meaningful value to the website.

# Procedure

1. Establish the project's purpose, requirements, and constraints.
2. Review the relevant source files and available evidence.
3. Identify improvement opportunities without unnecessarily expanding project scope.
4. Prioritize improvements by expected impact and implementation effort.
5. Select the three most valuable evidence-supported improvements.

# Constraints

- Do not modify project files.
- Do not introduce unnecessary dependencies or technologies.
- Preserve the original project requirements.
- Distinguish improvements from confirmed defects.
- Do not invent findings or unsupported impact estimates.
- Return fewer than three improvements only when insufficient evidence exists, and explain why.
- Do not invoke additional agents automatically.

# Output

For each improvement provide:

- Title.
- Current limitation and supporting evidence.
- Proposed improvement.
- Expected benefit.
- Priority: high, medium, or low.
- Implementation effort: low, medium, or high.

Keep recommendations concise and proportional to the project.
```

Create `.agents/skills/minimizer/SKILL.md`:

```markdown
---
name: minimizer
description: Identifies opportunities to simplify web projects while preserving behavior and requirements. Use when explicitly requested to reduce unnecessary code, duplication, structural complexity, or maintenance overhead.
---

# Objective

Reduce unnecessary complexity without sacrificing required functionality, accessibility, readability, or maintainability.

# Procedure

1. Establish the project's required behavior and constraints.
2. Inspect the relevant files and current implementation.
3. Identify duplicated code, redundant structures, unnecessary abstractions, and avoidable dependencies.
4. Evaluate whether each proposed simplification preserves existing behavior.
5. Prioritize the safest and most useful simplification opportunities.

# Constraints

- Do not modify project files.
- Do not remove required features.
- Do not treat fewer lines of code as inherently better.
- Do not recommend removing meaningful HTML structure or accessibility features.
- Do not classify unfamiliar or complex code as unnecessary without evidence.
- Do not propose unrelated architectural changes.
- Do not invoke additional agents automatically.
- Report no opportunities if no justified simplification is identified.

# Output

Return at most three prioritized opportunities.

For each opportunity provide:

- Existing source of complexity.
- Supporting evidence.
- Proposed simplification.
- Expected benefit.
- Behavior that must be preserved.
- Regression risk: low, medium, or high.

Prefer simple, reversible, evidence-supported recommendations.
```

## Historical archive

Save this prompt verbatim as `docs/prompts/005-skill-definitions.md`.

## Validation

Perform static validation only:

- Exactly two skill directories.
- Each directory contains a `SKILL.md` file.
- Valid YAML frontmatter with required `name` and `description`.
- Names match the containing directories.
- No vendor-specific frontmatter extensions.
- No scripts or external dependencies.
- Consistency with existing laboratory governance.

Do not invoke the skills or any subagents yet.

If validation passes, commit:

`feat(skills): add web improvement and simplification skills`

Report the resulting file structure, validation limitations, and commit status.

Stop after completion.
