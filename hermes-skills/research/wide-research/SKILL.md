---
name: wide-research
description: "Coordinate broad parallel research across many independent inputs with a shared output schema: one orchestrator delegate fans out one leaf worker per input and returns a single normalized result set with coverage and failures."
version: 1.0.0
author: James Liu
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [research, parallel, delegation, coordinator, coverage]
    related_skills: [goals]
---

# Wide Research

## When to Use

Use this skill when a task splits into many independent subtasks that
should all return the same structured fields — for example, one
company, person, or topic per input. The user may ask for "wide
research", "parallel research", or high-volume lookup and screening.

Do not use this workflow for single-item tasks, or when subtasks depend
on each other. Dependent work is ordinary sequential work, not wide
research.

## Shared Conventions

Resolve `$HERMES_HOME` from the environment; if unset, it defaults to
`~/.hermes`. Never hardcode a home path.

Delegation uses `delegate_task`. One call with `tasks=[{goal, ...}, ...]`
runs children in parallel, capped by
`delegation.max_concurrent_children` (default 3). A child with
`background=true` returns a handle immediately and its result re-enters
the conversation as a new turn when it finishes.

Roles: `leaf` (default) cannot re-delegate; `orchestrator` can spawn its
own workers, bounded by `delegation.max_spawn_depth`.

A backgrounded child is process-local: if the parent process exits, the
child is lost. Work that must outlive the process goes through `cronjob`
or `terminal(background=True, notify_on_complete=True)`, or a separate
`hermes` process for a long autonomous mission.

## Procedure

### 1. Prepare the inputs

Deduplicate and normalize the input list before delegating. Each element
is one independent item. Define the output schema first: minimal and
explicit required fields with allowed types. Avoid optional or free-form
fields unless the user asked for them.

### 2. Tell the user it has started

Reply immediately that wide research has started, with the input count.
Do not block the user on completion.

### 3. Delegate one orchestrator

Use exactly one orchestrator delegate for the overall operation
(`delegate_task` with role `orchestrator`). Never fan out multiple
sibling root-level delegates for one user goal.

Manager input contract — give the orchestrator all five, in writing:

- `operation_brief`: one concise sentence.
- `inputs`: one independent item per element.
- `output_schema`: required fields and allowed types.
- `worker_prompt_template`: per-input instructions.
- `completion_format`: exact JSON object shape for the final response.

### 4. The orchestrator fans out leaf workers

The orchestrator assigns one leaf worker per input, via batch
`delegate_task`, and keeps each worker scoped to its own item only. A
leaf worker never re-delegates and never reads another input's item.

### 5. Collect one normalized result set

Manager output contract — the final response has exactly these fields:

- `total`
- `success_count`
- `failure_count`
- `results`
- `failures`
- `notes`

### 6. Retry failures once, only if it matters

If completeness matters and some inputs failed, retry only the failed
inputs, once, when feasible. Do not re-run the inputs that already
succeeded.

### 7. Report coverage, always

In the final user-facing output, always report coverage
(`success_count/total`) and the unresolved gaps. A result set without a
coverage line is incomplete.

## Operating Rules

1. One manager coordinator for one user goal; never fan out multiple
   sibling root-level delegates.
2. One worker per input; each worker stays scoped to its own item.
3. Deduplicate and normalize inputs before any delegation.
4. Keep the output schema minimal and explicit; no optional or free-form
   fields unless the user asked.
5. Reply that research has started immediately; do not block on
   completion. For long runs, delegate in the background and let the
   result re-enter as a new turn.
6. Retry only failed inputs, once, and only when completeness matters.
7. Always report coverage and unresolved gaps in the final output.
8. Never use a backgrounded child for work that must survive the parent
   process; use `cronjob`, a backgrounded `terminal` call with
   notification, or a separate `hermes` process instead.
