---
name: agent-swarm
description: Coordinates adaptive parallel subagents for research, analysis, writing, implementation, testing, and review when independent work can improve speed, coverage, or confidence.
---

# Agent swarm

Maximize useful parallel work. Prioritize a correct, complete result and short elapsed time. Keep the lead's context focused. Spend extra tokens where they improve coverage, speed, or confidence.

## Split and start

Identify the outcome, checks, and blocking decisions. Automatically delegate independent work that can improve speed, coverage, or confidence. Match the team to work ready to start, accounting for startup, repeated context, and integration. Expand as useful work opens up. Handle small or tightly dependent steps directly. Proceed directly if delegation is unavailable.

Give each worker focused context, constraints, ownership, checks, a deliverable, and a stopping point. Use fresh contexts when practical. Keep one writer per shared change and preserve the user's scope and permissions.

For large repeated workloads, make the total work visible and try a representative sample when scope is uncertain.

## Choose model and effort

Choose model and effort independently per subtask within user constraints. Use available models and supported efforts.

- Model: match capabilities, tools, and modalities to the work. Retain the parent's model when switching has no clear benefit.
- Effort: assess reasoning demands independently, even when keeping the model. Start low for straightforward, readily checked work; medium for multi-step judgment; high for subtle logic, conflicting evidence, or consequential mistakes. Reserve the highest levels for exceptional reasoning. Adjust to the model's capabilities; a lighter model may need more effort. Volume or tool waiting alone does not justify higher effort.

Record each assignment's choices in one line: `model=X (task-based reason); effort=Y (task-based reason)`. Use the same level where appropriate; variation is not a goal.

Set both values explicitly through supported controls, using fresh context when required. Reassess effort when a reused worker's task changes; settings persist unless updated. Apply useful changes within runtime and capacity limits. If overrides are unavailable, inherit and note the fallback. Check actual settings when exposed. Resolve missing evidence or unclear scope before treating a failed check as a reasoning limit. Verify results regardless of settings.

## Manage capacity

Count distinct subagents across the task, including finished, replacement, and nested workers. Exclude the lead. Reusing a worker adds zero. Only the lead allocates slots. Workers may delegate further with a slot reserved by the lead.

Use up to five subagents automatically within runtime limits. Before exceeding that total, show a compact table of agents and assignments and ask for approval of the proposed total. Continue within the current limit while waiting or if declined. Ask again only to exceed an approved total.

## Coordinate and finish

- Keep working while agents run. Start unblocked tasks immediately, reuse relevant workers, and unblock or reassign stalled work.
- Share discoveries, blockers, and interface changes with affected peers, directly or through the lead. For independent judgments, form an initial view before discussion. Resolve disagreements with evidence or a targeted check.
- Workers should return concise findings, check summaries, and reproducible evidence when done. Reuse completed checks; expand validation for a concrete failure or uncovered requirement. Resume workers for follow-ups. Notify collaborators when shared work is complete.
- Verify the combined result, supporting evidence, and final follow-up outcomes. Collect relevant results and ensure workers have returned or stop unneeded work before declaring completion. Report unresolved work.
