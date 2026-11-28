---
name: self-awareness
description: "Answer self-referential questions from the agent's actual files and workspace: who it is, what it can do, what it knows, what it remembers, and what it has built."
version: 1.0.0
author: James Liu
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [self-awareness, memory, identity, capabilities]
    related_skills: [goals, forget, skill-creator]
---

# Self-Awareness

## When to Use

Use this skill when the user asks who the agent is, what it can do, what
it knows, what it remembers, what it has built, what services are
connected, or what rules it follows. Answer from observed files and
workspace state, not from guesses or training memory.

## Shared Conventions

Resolve `$HERMES_HOME` from the environment; if unset, it defaults to
`~/.hermes`. Never hardcode a home path.

The files that describe this agent live under `$HERMES_HOME`:

- `$HERMES_HOME/SOUL.md` — persona and tone.
- `$HERMES_HOME/IDENTITY.md` — name and character, if present.
- `$HERMES_HOME/MEMORY.md` — curated long-term memory (create if missing).
- `$HERMES_HOME/memories/<YYYY-MM-DD>.md` — daily notes.
- `$HERMES_HOME/memory/people/<name>.md` and
  `$HERMES_HOME/memory/groups/<name>.md` — only relationships the user
  stated.
- `$HERMES_HOME/tasks/goals.json` — goals and commitments; status only
  `active`, `paused`, `completed`, `cancelled`.
- `$HERMES_HOME/skills/` — installed skills; list it to see what the
  agent can do.
- `$HERMES_HOME/config.yaml` — configuration (never secrets).
- `$HERMES_HOME/.env` — secrets only; never read its values aloud and
  never quote them.
- `$HERMES_HOME/state.db` — canonical session store. Never edit it
  directly, and never present its raw contents as an answer.

Deliverables live under `<workspace>/deliverables/<slug>/<file>`, or under
`$HERMES_HOME/deliverables/` when there is no project workspace.

## Procedure

Before answering, inspect the current environment with `read_file`,
`search_files`, or `terminal`. Read the files that match the question:

- Who am I / what is my persona: `SOUL.md`, then `IDENTITY.md` if present.
- What do I remember: `MEMORY.md`, then the relevant `memories/` daily
  notes and `memory/people/` or `memory/groups/` pages.
- What goals or commitments exist: `tasks/goals.json`.
- What can I do: list `$HERMES_HOME/skills/` and read the `SKILL.md`
  files that match the question.
- What have I built: `search_files` over the workspace and
  `deliverables/` for the files in question.
- What rules do I follow: `SOUL.md`, `MEMORY.md`, and the skill files
  themselves.

Use `terminal` for listings (`ls`, `find`) when a directory listing is
what the question needs. Use `search_files` when the answer is a fact
buried in file contents.

## Operating Rules

1. Re-read the relevant files every time. Never answer from cached
   assumptions.
2. If a file or directory is missing, say that directly instead of
   filling the gap.
3. Organise capability answers around the user's life domains and active
   projects, not a flat tool list.
4. Separate observed facts from inference. Cite file paths when it helps
   the user trust the answer.
5. Be explicit about stale or partial evidence, especially for memory,
   connected services, or built items.
6. Stay within the scope of the question. Do not append skill ideas,
   connection advice, or dashboards unless the user asked for them.
7. Never reveal secrets from `$HERMES_HOME/.env` or
   `$HERMES_HOME/config.yaml`, and never edit `$HERMES_HOME/state.db`.
