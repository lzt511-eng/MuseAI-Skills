---
name: artifact-testing
description: "Verify a deliverable before returning it: render it fresh, look at what the user will see, and scan for leftover placeholders."
version: 1.0.0
author: James Liu
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [artifacts, verification, qa, testing]
    related_skills: [artifact-markdown, artifact-document]
---

# Artifact Verification

## When to Use

Use this skill whenever a build is about to return a file path, or a task
asks for validation, QA, or a visual check. Verify before delivering, not
after.

## Shared Conventions

Resolve `$HERMES_HOME` from the environment; if unset, it defaults to
`~/.hermes`. Never hardcode a home path.

A deliverable lives at `<root>/deliverables/<slug>/<file>`, where `<root>`
is the session workspace root when in a project, otherwise
`$HERMES_HOME/deliverables/`. Always return the absolute path after
verifying the file exists. Secrets go only in `$HERMES_HOME/.env`, never
in a deliverable.

## Procedure

Detect the renderer before verifying: check `soffice` and `pdftoppm`
first and record what is available. The verdict always reports two
separate lines — content/structure and visual. When a render tool is
missing, the verdict is "downgraded acceptance (content/structure
only)"; never write "visual pass" for a check that did not run.

The rule every kind shares: a deliverable is verified by looking at what
the user will see, freshly rendered, not by trusting the code that
produced it. Never return a path while a gate below fails.

### Gates by kind

- `md` / `csv`: parse it back. For markdown, read the finished file in
  full with `read_file`. For CSV, read it back with a Python `csv` read
  via `terminal` and confirm the rows and columns parse.
- `docx` / `pdf`: if LibreOffice is installed, render to PDF with
  headless LibreOffice (`soffice --headless --convert-to pdf`), then
  rasterise with `pdftoppm` and read every page image. If those tools
  are not installed, say so and fall back to read-back plus a structure
  check; never claim a visual check that did not happen.

### Then look

Read every rendered page image with fresh eyes. The generating context
sees what it expects, not what rendered. Check first for text overflow
or cut-off content, then overlaps, collisions, cramped or uneven
spacing, low-contrast text, and template decoration left behind.

### Placeholder scan

Before returning, search the deliverable's text for leftover scaffolding:
TODO, lorem, placeholder, `[insert`, `xxx` runs, and sample rows the user
never asked for. Anything found is fixed, not shipped.

## Operating Rules

1. Never return a path while a gate fails.
2. After 3 failed fix attempts, stop iterating: report the specific
   failure and ask the user for direction.
3. A deliverable is verified by looking at what the user will see,
   freshly rendered — not by trusting the code that produced it.
4. Never claim a visual check that did not happen. If a render tool is
   missing, say which one and what fallback check was done instead.
5. Fix placeholders; never ship them.
6. Report content/structure and visual as separate verdicts; a missing
   renderer means downgraded acceptance, never a visual pass.
