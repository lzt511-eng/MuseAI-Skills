---
name: artifact-markdown
description: "Build or revise a plain markdown (.md) deliverable such as notes, a README, meeting minutes, or documentation the user will edit or paste elsewhere."
version: 1.0.0
author: James Liu
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [artifacts, markdown, documents, writing]
    related_skills: [artifact-testing, artifact-document]
---

# Markdown Artifacts

## When to Use

Use this skill whenever the deliverable is a plain markdown file: notes,
a README, meeting minutes, documentation, or text the user will edit or
paste elsewhere.

## Shared Conventions

Resolve `$HERMES_HOME` from the environment; if unset, it defaults to
`~/.hermes`. Never hardcode a home path.

A deliverable lives at `<root>/deliverables/<slug>/<file>`, where `<root>`
is the session workspace root when in a project, otherwise
`$HERMES_HOME/deliverables/`. Always return the absolute path after
verifying the file exists. Never claim a file is delivered until it has
been read back. Secrets go only in `$HERMES_HOME/.env`, never in a
deliverable.

## Procedure

1. Decide the filename and the `<slug>` directory first. Use a short,
   human-readable slug; create the directory if it does not exist.
2. For a new file, compose the complete content and write it once with
   `write_file` (`write_file` replaces the whole file; it does not append).
   For an existing file, read the current content first and use `patch`
   for surgical changes so unrelated content is preserved.
3. Structure follows the content: real markdown headings, real list
   syntax, tables only where rows and columns genuinely align. Use
   emphasis sparingly and only where it helps the reader.
4. The file ships as the user's own text, so no build scaffolding, no
   HTML unless the user asked for it, and no trailing commentary that
   is not part of the document.

## Operating Rules

1. The file at `<root>/deliverables/<slug>/<file>.md` is the deliverable.
   There is no compile step.
2. Verify by reading the finished file back in full before returning
   its path. Check that the structure renders as intended and that no
   placeholder or scratch content remains.
3. Never return a path for a file you have not read back.
4. If the document is long, read it back in full anyway; do not verify
   from the draft in your head.
5. Follow the artifact-testing skill before delivering: no TODO, lorem,
   placeholder, `[insert`, `xxx` runs, or sample rows the user never
   asked for.
