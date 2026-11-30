---
name: artifact-document
description: "Create, read, or edit Word documents (.docx) and Word templates (.dotx) with a python-docx generator script, then verify by rendering and reading every page."
version: 1.0.0
author: James Liu
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [artifacts, document, docx, word]
    related_skills: [artifact-testing, artifact-markdown]
---

# Word-Document Artifacts

## When to Use

Use this skill whenever the deliverable is a Word document or template
(`.docx` / `.dotx`): a new document, an edit to an existing one, content
extracted or reorganised from one, or find-and-replace inside one. Not
for PDFs, spreadsheets, or online documents.

## Shared Conventions

Resolve `$HERMES_HOME` from the environment; if unset, it defaults to
`~/.hermes`. Never hardcode a home path.

A deliverable lives at `<root>/deliverables/<slug>/<file>`, where `<root>`
is the session workspace root when in a project, otherwise
`$HERMES_HOME/deliverables/`. Always return the absolute path after
verifying the file exists. Never claim a file is delivered until it has
been verified. Secrets go only in `$HERMES_HOME/.env`, never in a
deliverable.

## Procedure

1. Generate the document with the `python-docx` library from a generator
   script. Keep the generator under `.src/` next to the deliverable: it
   is the editable source for future revisions, and the binary is always
   regenerated from it. Never hand-edit the `.docx` as the source of
   truth.
2. Set a non-empty `document.core_properties.title`, use a human-readable
   filename and a visible title inside the document.
3. Never fake structure: real numbering for lists (never a literal bullet
   character), real heading styles for anything a table of contents must
   see, a paragraph bottom border for a rule (never a one-row table), and
   separate paragraphs instead of newlines inside a run.
4. Run the generator with `terminal`, then confirm the `.docx` file
   exists at the deliverable path.

## Verification

Detect the renderer before generating: check `soffice` and `pdftoppm`
are installed and record which one is available. Do not generate first
and discover the renderer is missing at verification time.

Follow the artifact-testing skill before returning the path:

1. If LibreOffice is installed, render the document to PDF with
   headless LibreOffice (`soffice --headless --convert-to pdf`), then
   rasterise it with `pdftoppm` and read every page image.
2. If LibreOffice or `pdftoppm` is not installed, say so plainly and
   fall back to read-back plus a structure check (title set, heading
   styles used, list numbering real). Report two separate verdicts —
   content/structure and visual. A missing renderer means the verdict
   is "downgraded acceptance (content/structure only)". Never claim a
   visual check that did not happen.
3. Placeholder scan: search the document text for TODO, lorem,
   placeholder, `[insert`, `xxx` runs, and sample rows the user never
   asked for. Anything found is fixed, not shipped.

## Operating Rules

1. The generator script under `.src/` is the editable source; the binary
   is always regenerated from it.
2. Set `document.core_properties.title` on every document.
3. Real heading styles and real list numbering only; never a literal
   bullet character for a list.
4. Never return a path while a verification gate fails.
5. Never claim a visual check that did not happen.
6. Report content/structure and visual as separate verdicts; a missing
   renderer is downgraded acceptance, never a visual pass.
