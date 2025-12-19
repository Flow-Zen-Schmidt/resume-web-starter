# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## What this repo is
A minimal, static one-page résumé site (no build step, no JS tooling). The site is just `index.html` + `styles.css` and can be served by any static file server.

## Common commands
### Run locally (recommended)
From the repo root:
```sh
python3 -m http.server 8000
```
Then open `http://localhost:8000`.

### “Build”, lint, tests
There is currently:
- No build step
- No linter configuration
- No test harness

## Code structure (big picture)
### HTML entrypoint
- `index.html` is the single page.
- It is structured as a typical document:
  - `<header>`: name/title + contact links
  - `<main>`: multiple `<section>` blocks (Summary, Experience, Projects, Skills, Education)
  - `<footer>`: print/PDF hint
- Reusable “row” patterns are expressed via classes:
  - `.section` wraps each resume section
  - `.item` + `.item-header` represent entries (jobs/projects/education)
  - Lists use `.bullets` (ul) and `.skills` (ul)

### Styling
- `styles.css` is the only stylesheet.
- Theme/design is driven by CSS custom properties in `:root` (colors, typography, layout constants).
- Layout is mobile-first, with a single responsive breakpoint at `@media (min-width: 720px)` to switch the header into a two-column layout.
- Print/PDF output is intentionally supported via `@media print` rules (font sizing, link styling, page-break avoidance for `.section`).

## Common edits
- Content changes: edit `index.html`.
- Visual tweaks: edit `styles.css` (start with `:root` variables for global changes).
- Metadata: update `<title>` and the `<meta name="description">` in `index.html`.

## README notes to preserve
The README documents:
- Local preview via `python3 -m http.server 8000`
- Customization by editing `index.html` / `styles.css`
- Print-friendly PDF export via browser Print → Save as PDF
- Possible deployment targets: GitHub Pages / Netlify / Vercel
