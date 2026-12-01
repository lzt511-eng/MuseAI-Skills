---
name: artifact-dashboard
description: "Build a self-contained hosted web dashboard page from real data files, serve it on a port or embed it in a website, then verify by rendering it."
version: 1.0.0
author: James Liu
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [artifacts, dashboard, html, web]
    related_skills: [artifact-testing, artifact-markdown]
---

# Web Dashboard Artifacts

## When to Use

Use this skill whenever the deliverable is a dashboard or progress
board as a web page: a new board, a refresh of an existing one, or a
compact view of the same numbers. Not for Word documents, Markdown
reports, or anything that stays a file nobody opens in a browser.

## Shared Conventions

Resolve `$HERMES_HOME` from the environment; if unset, it defaults to
`~/.hermes`. Never hardcode a home path.

A deliverable lives at `<root>/deliverables/<slug>/`, where `<root>` is
the session workspace root when in a project, otherwise
`$HERMES_HOME/deliverables/`. The page is `index.html`; its generator
lives in `.src/generate.py` next to it. Always return the absolute path
and the URL after verifying the page renders. Never claim a page is
delivered until it has been verified. Secrets go only in
`$HERMES_HOME/.env`, never in a deliverable.

## Procedure

1. Read the data first. The numbers come from real files the user
   already keeps: a JSON ledger, a Markdown table, a progress file.
   Use `search_files` to find the source, `read_file` to read it, and
   record the source path and the snapshot date. Never invent a
   number, never copy a number from a chat summary when the file is
   available.
2. Write a generator script (`.src/generate.py`) that reads the data
   files and emits one self-contained `index.html`: all CSS and
   JavaScript inline, no external fonts, no CDN links, no remote
   images. System fonts only, so the page renders the same offline.
   The generator is the editable source; the HTML is always
   regenerated from it. Never hand-edit `index.html` as the source of
   truth.
3. Put the snapshot date and the data source in the page footer, so a
   stale board says so on its face. Regenerate the page whenever the
   data changes; a refresh is one run of the generator.
4. Serve the page on a port with `terminal`:
   `python3 -m http.server <port> --directory <dir> --bind 127.0.0.1`
   for local use. Check the port is free first; on collision pick
   another port and say so. For phone or LAN access, bind `0.0.0.0`
   and give the machine's LAN address instead of localhost. Start it
   in the foreground by default; only use `nohup` to keep it running
   when the user asks for it to stay up.
5. To embed the board in a website, copy `index.html` into the site's
   static directory, or drop this iframe into a page:
   `<iframe src="<url>/index.html" style="width:100%;border:0">`.
   The page needs no backend, so plain static hosting works.
6. Optionally build a compact view (`index-compact.html`) from the
   same generator: the headline numbers and the next item only, for
   embedding in a narrow slot.

## Verification

Follow the artifact-testing skill before returning the path or URL:

1. Detect the renderer before generating: check `chromium`,
   `google-chrome`, or `chromium-browser` is installed and record
   which one is available. Do not generate first and discover the
   renderer is missing at verification time.
2. If a headless browser is installed, render the page to a screenshot
   (`chromium --headless --screenshot=<file> --window-size=1280,900
   <url>`) and read the image: check the headline numbers match the
   source files, no text overflows its card, and nothing renders
   blank. Repeat at a phone width (`--window-size=390,844`).
3. If no headless browser is installed, say so plainly and fall back
   to read-back plus a structure check (numbers match the source,
   footer carries the snapshot date, no external URLs in the file).
   Report two separate verdicts — content/structure and visual. A
   missing renderer means the verdict is "downgraded acceptance
   (content/structure only)". Never claim a visual check that did not
   happen.
4. Placeholder scan: search the generated HTML for TODO, lorem,
   placeholder, `[insert`, and sample rows the user never asked for.
   Anything found is fixed, not shipped.

## Operating Rules

1. The generator script under `.src/` is the editable source; the HTML
   is always regenerated from it.
2. Every number comes from a named source file; the footer shows the
   snapshot date and the source.
3. Self-contained page only: inline CSS/JS, system fonts, no external
   dependencies, no secrets.
4. Check the port is free before serving; never silently take a port
   another service uses.
5. Never return a path or URL while a verification gate fails.
6. Never claim a visual check that did not happen.
7. Report content/structure and visual as separate verdicts; a missing
   renderer is downgraded acceptance, never a visual pass.
