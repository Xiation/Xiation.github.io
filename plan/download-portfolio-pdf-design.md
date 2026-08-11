# Download Portfolio as PDF — Design

## Context

User wants a "Download Portfolio" button on the homepage that lets visitors save the portfolio
content as a PDF. This is explicitly separate from a possible future "Download CV" button — this
feature is about the *portfolio* (bio + all project write-ups), not a resume/CV document.

Three implementation approaches were discussed:

- **A — Print-to-PDF via browser native print** (chosen for now): dedicated printable page +
  `window.print()`, user picks "Save as PDF" in the browser's print dialog. Real text (selectable,
  searchable), zero new dependencies, no CI impact.
- **B — Client-side PDF library** (html2canvas + jsPDF): true one-click download, but renders
  content as a screenshot-in-PDF — text isn't real text, quality/pagination is unreliable for a
  text-heavy portfolio. Rejected.
- **C — Build-time Puppeteer-generated PDF** (deferred, long-term): best quality (true 1-click
  download + real text), but adds a headless-Chromium dependency to CI, which is currently fragile
  (already broke 3 times over Node/Bun version mismatches). Revisit once the deploy pipeline is
  more battle-tested.

## Approach (A)

### New page: `src/pages/portfolio-print.astro`

- Standalone page — its own bare `<html>`/`<head>`/`<body>`, **not** wrapped in `BaseLayout`
  (skips site `Header`/`Footer`/nav entirely, since none of that belongs on a printed page).
  Reuses `global.css`/`app.css` imports for consistent typography/color tokens on-screen; a
  `@media print` block overrides colors to print-safe (dark backgrounds → white, foreground →
  black) since the site is dark-mode-first.
- `prerender = true` (static, same as project detail pages).
- Content, in order:
  1. Name + tagline (from `config.author`/`config.description`)
  2. About paragraph (same text as homepage's About section — duplicated, see trade-off below)
  3. Education card (same content as homepage)
  4. Skills lists (same content as homepage)
  5. All projects, looped from the `projects` content collection sorted by `order`: title,
     description, tech stack, links **rendered as visible text URLs** (e.g. `GitHub:
     https://github.com/...`) since a printed page can't be clicked, then the full rendered
     markdown body (`<Content />`) for each project.
- On page load, a small inline script calls `window.print()` automatically — since reaching this
  page always starts from a user click (the homepage button), auto-triggering print is not treated
  as an unwanted popup by browsers.

### Homepage button

- Added to `src/pages/index.astro`, inside the existing hero `<Label>` row (same row as
  "Yogyakarta, Indonesia" / "Github Profile" / "LinkedIn Profile", right below the name/photo,
  above all page content) — a 4th `<Label as='a' href='/portfolio-print' target='_blank'>` with a
  download icon.

### Known trade-off: content duplication

Homepage's About/Education/Skills text is hardcoded directly in `index.astro`, not sourced from a
shared data file. The print page will duplicate that same text rather than share a single source.
If the homepage bio is edited later, the print page needs a manual matching edit — it won't
auto-sync. Accepted for now to ship faster; flagged as a good candidate to fix whenever option C
(build-time generation) gets revisited, since that rework is a natural point to also extract
shared content into one data source.

## Verification

- `bun run build` — confirm no errors, confirm `portfolio-print` page appears as prerendered
  static output (matches existing `projects/[slug]` pages).
- `bun dev` — click the homepage button, confirm it opens `/portfolio-print` in a new tab and the
  browser's print dialog appears automatically.
- Manually inspect the print preview: site chrome (header/footer/nav) is absent, dark-mode colors
  are overridden to print-safe light colors, project links show as plain text URLs, content reads
  top-to-bottom without obviously broken page breaks.
