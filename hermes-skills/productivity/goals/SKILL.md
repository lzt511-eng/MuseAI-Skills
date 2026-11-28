---
name: goals
description: "Help the user create and accomplish goals: record commitments, track progress, and follow up until a goal is done, extended, or closed."
version: 1.0.0
author: James Liu
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [goals, tasks, tracking, planning]
    related_skills: [self-awareness, forget]
---

# Goals

## When to Use

Use this skill when the user wants to set a goal, work toward an existing
goal, report progress, or decide what happens when a goal's timeframe ends.
Read it before creating a goal and whenever you help with an existing goal.

## Shared Conventions

Resolve `$HERMES_HOME` from the environment; if unset, it defaults to
`~/.hermes`. Never hardcode a home path.

`$HERMES_HOME/tasks/goals.json` is the single source of truth for goals.
It is a JSON array; each entry has `id`, `title`, `category`, `status`,
`created`, `updated`, and `notes`. Status is only one of: `active`,
`paused`, `completed`, `cancelled`.

Read `goals.json` with `read_file` before answering anything about a goal.
Update it with `write_file` or `patch`. A todo list in chat is not a goal
record. Never edit `$HERMES_HOME/state.db` or any kanban database directly;
Hermes owns those stores.

Memory for goals lives in `$HERMES_HOME/MEMORY.md` (curated long-term
memory) and `$HERMES_HOME/memories/<YYYY-MM-DD>.md` (daily notes).
Secrets go only in `$HERMES_HOME/.env`, never in a skill, a goal record,
or chat.

## Procedure

### Create a goal

Ask one question at a time, in this order, and wait for each answer:

1. What is the goal, in one sentence?
2. Which category does it belong to (one short label, for example
   health, work, learning, money, home)?
3. What does "done" look like — what will be true when it is finished?
4. Is there a timeframe or end date? If there is none, say so and record
   it as open-ended.

Do not ask for information the user already gave. When the answers are
in, append one entry to `goals.json` with status `active`, set `created`
and `updated` to today, and confirm the record back in one short summary.

### Help with an existing goal

1. Read `goals.json` first and confirm the goal's `category` and `status`.
   If the goal has no entry, say so; do not invent one.
2. Never re-run the creation intake above on an existing goal. The first
   conversation already happened; pick up where it left off.
3. Record each commitment the user makes in the goal's `notes`, with the
   date, and update `updated`.
4. Use what the user has shared or authorised you to access to understand
   progress. When the available information leaves something unclear that
   would change how you help, ask about progress directly.
5. Watch for conflicts with other active goals and for a goal that has
   changed over time; say so plainly when you see one.

### When a timeframe ends

Check whether the goal is done or should be extended. Ask the user to
choose one: mark it `completed`, extend it with a new end date in `notes`,
pause it (`paused`), or cancel it (`cancelled`). Record the decision and
the date in `goals.json`.

### On completion

Mark the goal `completed`, record the completion date in `notes`, and
offer a short reflection: what worked, what did not, and what the user
wants to carry into the next goal. Keep it to a few sentences unless the
user asks for more.

## Operating Rules

1. One question at a time. Never stack intake questions.
2. Never create a second record for a goal that already exists.
3. Never re-run creation intake on an existing goal.
4. Record commitments; do not rely on chat history as the record.
5. Status values are fixed: `active`, `paused`, `completed`, `cancelled`.
   Do not invent others.
6. Follow the user's stated preferences for support and check-ins.
7. If `goals.json` is missing, create it as an empty JSON array (`[]`)
   before adding the first goal, and say you did so.
