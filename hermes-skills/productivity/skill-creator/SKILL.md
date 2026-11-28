---
name: skill-creator
description: "Create or update a Hermes skill: its description, structure, instructions, and supporting files, so Hermes can grow a new capability cleanly."
version: 1.0.0
author: James Liu
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [skills, authoring, meta]
    related_skills: [self-awareness]
---

# Skill Creator

## When to Use

Use this skill when the user asks Hermes to learn a new capability, or
when an existing skill needs to be created, updated, or split. The result
is a skill that is easy to trigger, concise to load, and backed by
references or helper files only when they materially improve reliability.

## Shared Conventions

Resolve `$HERMES_HOME` from the environment; if unset, it defaults to
`~/.hermes`. Never hardcode a home path.

Skills live at `$HERMES_HOME/skills/<category>/<name>/SKILL.md`. No
registration or build step is needed; a new skill appears in
`hermes skills list` after it is written. Secrets go only in
`$HERMES_HOME/.env`, never in a skill file. Never edit
`$HERMES_HOME/state.db` directly.

Hermes tools you may name in a skill: `read_file`, `write_file`, `patch`,
`search_files`, `terminal`. Do not name tools Hermes does not have, and
do not copy tool names or paths from another agent runtime.

## Procedure

1. Clarify first: what capability should the skill add, what trigger
   phrases would call for it, and where should it live
   (`$HERMES_HOME/skills/<category>/<name>/`)?
2. Choose a narrow scope. Prefer one clear job per skill. Split
   unrelated jobs into separate skills.
3. Plan the file layout before writing:
   - Keep only the operational core in `SKILL.md`.
   - Put bulky docs, examples, or schemas in `references/`.
   - Put templates or output assets in `assets/` only when the final
     output uses them.
4. Draft the frontmatter. Required: `name` (kebab-case) and
   `description` (one line: what it does and when it should trigger).
   Also set `version`, `author`, `license`, `platforms`, and a
   `metadata.hermes` block with `tags` and `related_skills`.
5. Draft the body with these sections:
   - `## When to Use`
   - `## Procedure`
   - `## Operating Rules`
   - Add a `## Shared Conventions` section when the skill touches
     memory, goals, deliverables, or secrets, using the same wording as
     the other Hermes skills so the conventions stay identical.
   - Keep examples short and directly executable.
6. Trim aggressively. Remove long API docs, schema dumps, and setup
   essays from `SKILL.md`. If a detail is useful but not needed on
   every trigger, move it to `references/`.
7. Sanity-check the result:
   - The description says what the skill does and when it should trigger.
   - The body tells Hermes what to do next; it does not explain the
     whole domain.
   - Commands, paths, and auth flows match real Hermes behaviour.
   - No tool names, paths, or runtime concepts from another agent
     runtime remain.
8. Verify with `terminal`: run `hermes skills list` and confirm the new
   or updated skill appears.

## Operating Rules

1. Preserve working commands and repo conventions; do not invent
   binaries, paths, or auth flows.
2. Prefer minimal frontmatter and on-demand loading. Only add metadata
   the skill actually needs.
3. Give auth its own section instead of burying it in operating rules.
   Credentials are collected through the provider's own connect flow,
   never by writing a secret into a file.
4. Create `references/` only when it materially shortens `SKILL.md`;
   avoid duplicating the same guidance in both places.
5. If you create or edit Python helpers, compile them with
   `python3 -m py_compile` on the helper files before reporting success.
6. One clear job per skill. If a draft tries to do two jobs, split it.
