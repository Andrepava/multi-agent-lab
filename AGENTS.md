# Multi-Agent Lab

## Purpose

This laboratory provides lightweight, reusable, platform-adaptable multi-agent workflows for website analysis and improvement.

The dedicated `lab-orchestrator` main agent acts as the orchestrator when selected; otherwise, the primary agent acts as the orchestrator when the user explicitly requests laboratory execution.

## Operating Rules

- Use the minimum number of agents necessary.
- Analyze only the files and context needed for the assigned task.
- Keep target projects read-only unless explicitly authorized otherwise.
- Do not allow recursive subagent delegation.
- Do not launch agents speculatively.
- Do not automatically retry failed tasks.
- Do not introduce external dependencies or services.
- Distinguish verified findings from assumptions.
- Report limitations and unresolved uncertainties.
- Stop and request user approval before expanding scope.

## Orchestration

Read `docs/orchestration.md` only when multi-agent execution is requested.

Do not automatically load historical prompts, research studies, architectural decision records, or validation records during normal laboratory execution.

Skills are reusable procedures, not independent agents.

## Version Control

Use English Conventional Commits.

Only perform repository changes explicitly authorized by the user.
