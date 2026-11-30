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

Use the current `delegate_task` tool directly. Each task accepts `goal`,
`context`, and `output_schema`; do not pass `role` or `background` fields,
and do not assume a worker can delegate further. The parent agent owns
fan-out, batching, collection, and retries. Respect the tool's task-count
and runtime concurrency limits. For more inputs than fit in one call,
process successive batches, persist each batch's results to a JSON/CSV file
in the workspace, and aggregate/count them programmatically.

## Procedure

### 1. Prepare the inputs

Deduplicate and normalize the input list before delegating. Each element
is one independent item. Define a minimal output schema with explicit
required fields and allowed types; avoid optional or free-form fields
unless the user asked for them.

### 2. Fan out from the parent agent

Use one `delegate_task` batch with one task per independent input, each
with a self-contained `goal`, relevant `context`, and the shared
`output_schema`. Do not use unsupported `role` or `background` fields,
and do not ask workers to delegate. Keep each worker scoped to its own
input. If the inputs exceed the tool's per-call limit, run successive
batches and save each batch result to a workspace JSON/CSV file.

### 3. Collect and normalize

Normalize successful and failed results to this final object shape:

- `total`
- `success_count`
- `failure_count`
- `results`
- `failures`
- `notes`

Aggregate multi-batch results programmatically, deduplicate if needed,
and verify the counts against the normalized input count. Do not rely
on mental tallying.

Do not report coverage, `success_count`, or any waiting status as if
it were a result until every delegated subtask has returned (or its
one retry is done). While any subtask is still pending, the run is
"incomplete": say which inputs are outstanding and do not state a
coverage figure. Never report full coverage from a partial set, and
never present an interim "waiting" note as the final result.

### 4. Retry failures once, only if it matters

If completeness matters and some inputs failed, retry only the failed
inputs once, when feasible. Do not rerun successful inputs. Update the
persisted result set and recount after retries.

### 5. Report coverage

In the final response, report coverage (`success_count/total`) and any
unresolved gaps. A result set without a coverage line is incomplete.

## Operating Rules

1. The parent agent owns orchestration; workers do not re-delegate.
2. Use one worker per independent input, scoped to that input only.
3. Deduplicate and normalize inputs before delegation.
4. Use only the current tool's supported task fields: `goal`, `context`,
   and `output_schema`; respect per-call and runtime limits.
5. Persist multi-batch results and aggregate/count them programmatically.
6. Retry only failed inputs, once, and only when completeness matters.
7. Always report verified coverage and unresolved failures.
8. Never report coverage until every subtask has returned; a pending
   run is "incomplete" with the outstanding inputs named.
