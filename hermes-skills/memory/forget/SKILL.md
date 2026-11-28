---
name: forget
description: "Remove a personal fact, preference, relationship detail, topic, or prior event from active memory and stop existing copies or automations from bringing it back."
version: 1.0.0
author: James Liu
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [memory, forget, privacy, cleanup]
    related_skills: [self-awareness, goals]
---

# Forget

## When to Use

Use this skill for explicit requests such as "forget that", "don't
remember this about me", or "remove that from your memory". Do not use it
when "forget it" merely means cancel the current task.

Treat forgetting as cleanup across Hermes, not as editing one memory note.
Information may also live in daily notes, goals, deliverables, scheduled
work, or other files that can write it back.

## Shared Conventions

Resolve `$HERMES_HOME` from the environment; if unset, it defaults to
`~/.hermes`. Never hardcode a home path.

Memory lives in `$HERMES_HOME/MEMORY.md` and
`$HERMES_HOME/memories/<YYYY-MM-DD>.md`. Goals live in
`$HERMES_HOME/tasks/goals.json`. People and groups live in
`$HERMES_HOME/memory/people/<name>.md` and
`$HERMES_HOME/memory/groups/<name>.md`. Deliverables live under
`<workspace>/deliverables/` or `$HERMES_HOME/deliverables/`.

Secrets go only in `$HERMES_HOME/.env`, never in a skill, a plan, or chat.
Never edit `$HERMES_HOME/state.db` directly.

## Procedure

### 1. Make a plan first (read-only)

Search for the subject and its copies or derivatives with `search_files`
across `MEMORY.md`, `memories/`, `tasks/goals.json`, `deliverables/`, and
any cron or scheduled-work definitions. Check for:

- the original places and copies with the same meaning;
- memory, daily notes, and summaries made from it;
- reminders, scheduled or active work that can recreate it;
- shared or published copies and anything Hermes cannot erase.

Write a short plan in plain language. Use everyday categories — "memory",
"reminders", "created items", "shared items", "logs", "backups" — not
file names, table names, or tool names. Keep exact locators and technical
details inside the private work. Do not copy the forgotten text into the
plan, a todo, a filename, or a report; refer to "that information".

### 2. Ask, then execute

Show the user the plan's scope, the irreversible actions, and the
important limits, translated into the everyday categories above. Then ask
one direct confirmation question.

Silence, ambiguity, partial approval, or a changed scope is not
confirmation. Execute only after a later clear approval.

After approval:

- Stop any approved scheduled work before removing its outputs.
- Edit mixed-content files with `patch` so unrelated content is preserved.
- For an exact single file that should disappear entirely, use
  `terminal` with `rm -- <exact-path>`. Revalidate the path immediately
  before removal. Never use `rm -r`, never use a glob or a broad target,
  and never send the target to trash as a way of keeping a copy.
- If the situation has materially changed, or there is no safe way to
  clean up one place, stop and make a revised plan instead of broadening
  the cleanup.
- If a step fails, do not fall back to unplanned manual deletion or claim
  success. Explain the failure and make a new plan if the user still
  wants to continue.

### 3. Verify and report honestly

Verify from fresh state with a new `search_files` run. Tell the user
which categories were cleaned up, which reminders or other future
activity were stopped, and what remains. Do not repeat the forgotten
information.

Say "forgotten" only when fresh verification finds no active memory,
derived copy, or future activity that can bring the information back.
Outside services, shared or published items, logs, backups, or other
retained copies may remain; name the everyday category and whether Hermes
can keep it out of active use.

## Operating Rules

1. Plan first, confirm second, execute third. Never skip a step.
2. Silence, ambiguity, or partial approval is not approval.
3. Never copy the forgotten text into a new file, filename, todo, plan,
   or report — including a trash copy.
4. Edit mixed files with `patch`; delete only one exact file at a time
   with `rm -- <exact-path>` after revalidating the path. Never `rm -r`
   and never a glob.
5. Never edit `$HERMES_HOME/state.db` directly.
6. This request does not authorise deleting outside email, calendar data,
   device records, shared publications, or another person's copy. Those
   actions need their own user approval.
7. Do not present the continued visibility of the chat itself as a
   cleanup limit. Inspect conversation text privately only to find and
   clean up memory, derived material, or future activity that used it.
