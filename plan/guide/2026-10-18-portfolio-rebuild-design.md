# Portfolio Rebuild: Design Spec

Date: 2026-10-18
Owner: Abyan Raditya Raka Pasha
Status: draft, awaiting owner review

Source documents (read these for detail, this spec only records the build design):
- `plan/guide/portfolio-rebuild-context.md` (decisions, constraints, content inventory, section 13 decision log)
- `plan/guide/portfolio-design-system.md` (tokens, typography, components, component CSS, mobile rules)
- `plan/guide/case-study-framework.md` (structure and quality gate for each project page)
- `plan/guide/portfolio-fix-checklist_en.md` (fixes for the current Astro site, not for the rebuild)

## 1. Goal and scope

Replace the current Astro Theme Pure portfolio (`xiation.github.io`) with a new site built from scratch, based on the approved wireframes and design system. The site exists to make a technical reader contact Abyan. Target roles and writing rules are in the context document, section 1 and 2.

In scope: the new site (landing, projects index, case study pages, redirects, 404), content migration from the old site, content checks.

Out of scope: fixes on the old site (checklist A to E, done separately because the old site is used for internship applications now), analytics, a contact form, a blog, search, RSS.

## 2. Decisions already made

| Topic | Decision |
|---|---|
| Stack | Next.js (App Router, TypeScript), `output: 'export'`, static files on GitHub Pages |
| Repo | New separate repo (working name `portfolio-next`), local development |
| Old site | Stays live and is kept updated. Swap happens in one commit to `Xiation.github.io` |
| Timing | Start now, in stages |
| Landing structure | One scroll: Hero, Focus cards, About, Projects, Experience, Skills, Contact, Footer |
| Role label | "Software Engineer", system oriented for real-time, hardware-adjacent systems |
| Styling | Design system tokens as CSS variables, component CSS from design system section 11, no Tailwind, no UI library |

## 3. Architecture

- Next.js App Router, all pages are Server Components that render at build time.
- `next.config`: `output: 'export'`, `images: { unoptimized: true }`, `trailingSlash: true`.
- Client JavaScript only where needed: the filter chips on `/projects`, and a theme toggle if the owner wants one (open question). Nav menu, Experience rows, and decision and result layouts work without JavaScript (`details` and `summary`, CSS-switched forms).
- Fonts: Inter (400, 500, 600, 700) and IBM Plex Mono (400, 500), loaded with `next/font` or the Google Fonts link from design system section 2.
- Themes: `data-theme="light"` and `data-theme="dark"` on `<html>`, same token names in both. The design system does not define a toggle or a default, see open questions.
- Images: compressed to WebP before commit, with explicit width and height. GIF or video under 5 MB each.

### Routes

| Route | Content |
|---|---|
| `/` | Landing, all sections |
| `/projects` | Project grid with filter chips (All, Backend, Real-time, Vision, Hardware, Web, In progress) and the closing CTA band |
| `/projects/[slug]` | Case study. Existing slugs kept: `vision-livestitch`, `warehouse-system`, `web-gis-rejoagung`, `colorimetry`, `tail-sitter-gcs`, `cv-auv`. New: `swarm-uav-base-station` |
| `/about` | Redirect to the About anchor on `/` (meta-refresh stub, GitHub Pages has no server redirects) |
| `/links` | Meta-refresh stub to the Contact anchor, retiring the old Links page |
| `404` | Not-found page in the same layout |

Also generated at build: per-page title and description, Open Graph and Twitter card with a real social image (name plus claim), canonical URL, `sitemap.xml`, `robots.txt`, favicon.

## 4. Content model

### Project files: `content/projects/<slug>.md`

Frontmatter follows `case-study-framework.md`, plus fields the design system needs:

```yaml
title: ""            # "<Project>: <short descriptor>"
summary: ""          # one sentence
role: ""
team: ""
timeline: ""
status: ""           # done | in-development | cleanup
year: ""
tags: []             # filter tags: Backend, Real-time, Vision, Hardware, Web, In progress
cover: ""            # image path, empty renders the dashed slot
links:
  - type: github | demo
    href: ""
stack:
  - name: ""
    use: ""          # what the tool is used for, required
architecture: []     # up to 5 boxes: name, one-line description
decisions:           # 2 to 4 rows
  - decision: ""
    alternative: ""
    why: ""
    tradeoff: ""
results:
  - metric: ""
    value: ""
    condition: ""    # device, input; a value without a condition is invalid
    comparison: ""
```

The markdown body holds the prose sections: Problem, Constraints, My role and scope, Approach, Hardest problem, Failure handling, What I would change, Credits.

Why structured data for architecture, decisions, and results: the design system renders decisions as a table on desktop and as cards on mobile, and results with the condition inside the Value cell on mobile. One data source feeds both forms, so they cannot drift apart.

In-progress and confidential projects use the short format from the framework: status sentence, role, stack that may be mentioned, one clause on why it is not public, no implementation detail.

### Data files

- `content/experience.yaml`: role, organization, type, period, a few expandable lines, newest first.
- `content/skills.yaml`: group, item, `project` (slug). An item whose `project` does not exist on the site fails the content check.
- `content/site.yaml`: hero headline and subline, About text, Education and Research cards, email, GitHub, LinkedIn, availability line and date, CV path, and the `projects` list.

### Project order and visibility

Order lives in one place: the `projects` list in `content/site.yaml`, an ordered list of slugs. There is no `order` or `featured` field in the project files.

- List position is display order. The first entry is the featured (large) card.
- A project file whose slug is not in the list is a draft: it gets no page link, no card, and no sitemap entry. This lets Abyan scaffold many mini projects without publishing them.
- The landing page shows the top entries of the list (plus the in-progress row for entries whose `status` is not `done`). `/projects` shows the whole list.
- The build warns about project files missing from the list and fails on a listed slug that has no file.

Planned starting order (Warehouse vs coloGAMA and Web GIS at position 4 still need owner confirmation): `vision-livestitch`, `warehouse-system`, `colorimetry`, `web-gis-rejoagung`, `swarm-uav-base-station`, `tail-sitter-gcs`, `cv-auv`.

Why a list and not an `order` field per file: inserting a project at position 2 would mean renumbering other files, and Abyan expects to add many mini projects over time.

### Empty fields

A missing value renders as an amber chip in brackets (for example `[ROLE]`), and a missing image renders as the dashed slot with `role="img"` and an `aria-label`. The site never shows a guessed number, date, or permission. This is required by the design system and the context document ("Do not invent").

## 5. Components

Class names and CSS come from design system section 11 (the `p-` classes). Fix the corrupted first line of that CSS block (a truncated `@import`) when copying it.

- Layout: Container, Nav with MobileNav (`details`), Footer.
- Landing: Hero (availability pill, wave SVG, two buttons), FocusCards (three, no icons), About (3 to 4 sentences plus Education and Research cards), FeaturedProject, ProjectCard (regular and draft), InProgressRow, ExperienceList (`details` and `summary`), SkillsGrid, ContactTerminal (JSON-style card), CtaBand.
- Case study: HeaderBento, ScopeBlock (the one dark block), StackCard, ArchFlow, DecisionsTable with DecisionCards, ResultsTable, Credits, prev and next links.
- Primitives: Button, Chip (tag, filter, amber, availability), SectionHeader, Slot (dashed placeholder), Amber.

Rules carried from the design system: borders instead of shadows, no gradients, no icons, no hover scale, hover changes color only, solid 2px focus outline, one breakpoint at 640px, body text never below 15px.

## 6. Content migration

- The six project files in the old repo (`src/content/projects/`) are rewritten into the new format. Only facts already present in the old file or in the context document are used. Everything else becomes an amber field.
- `swarm-uav-base-station` is a new file (status: in active development, source not public).
- Images from `plan/images/` (cologama, GIS, SWARM, TAIL-SIT, WMS) are reviewed for fitness, then converted to WebP.
- Corrections applied during migration (context document section 8): "modular monolith" instead of "microservices", no MongoDB or Laravel claims, no AWS or Docker as skills, no unprovable adjectives, English text for Web GIS.
- Patent and NDA limits stay: Tail-Sitter GCS and AUV pages stay high level, no weights or datasets, simulation footage labeled "Recorded in simulation".

## 7. Order of work

1. New repo, tokens, fonts, layout shell (Container, Nav, Footer).
2. Landing sections one by one, with placeholder content.
3. `/projects` and the case study template, starting with VISION-LIVESTITCH as the reference page.
4. The remaining project pages.
5. Checks (section 8), then replace the content of `Xiation.github.io` in one commit and adjust the deploy workflow.

Each stage is reviewed in the browser before the next one starts. The thesis proposal and the ASAH bootcamp keep priority, so stages are small and independent.

## 8. Verification (definition of done for the swap)

- `build` succeeds with no type or lint errors.
- A `check:content` script fails the build if any amber chip, dashed slot, "EXAMPLE" label, or skills item without a valid project tag remains. It runs only for the release build, so development can use placeholders.
- Search the output and repo for these strings, all must return zero: `YOUR_USERNAME`, `portofolio`, `Stay hungry`, `astro-pure`, `Microservices`, `MongoDB` (unless true), `Laravel` (unless labeled learning), `Enterprise-Grade`, `under construction`.
- No em dashes in public text.
- Every link works. Old URLs listed in section 3 resolve or redirect.
- Layout checked at 375px and 1280px, light and dark.
- Lighthouse results (performance, accessibility, SEO) recorded for Home and one case study.
- Every case study passes the quality gate in `case-study-framework.md`.
- Stranger test: within 30 seconds a visitor can say what Abyan is and how to contact him.

## 9. Open questions for Abyan

Not blocking the start of the build, but needed before the swap:

1. Nav items: "Projects, About, Contact, CV" (context document) or with "Home" (design system).
2. Final hero headline and supporting line, in Abyan's own words.
3. Light or dark as the default, and whether a theme toggle exists.
4. Hero image: current avatar, new portrait, or a real hardware photo.
5. Contact: `mailto` only (default) or a form. Standalone Contact page or landing section only (default).
6. Which CV file the CV button opens, and who keeps it in sync.
7. Experience details: periods for both STECHOQ internships, one-line outcomes, split or merge, the SAUVC year.
8. Whether Flyrank, ASAH, or AWS re/Start appear anywhere.
9. Analytics (default none) and custom domain (default stay on `xiation.github.io`).
10. Skills: confirm tools per project (context document section 6).
11. The 11 open decisions in section F of the fix checklist, as they apply to content.

## 10. Risks

- Content is the bottleneck, not the shell. A new shell with thin case studies repeats the current problem. Mitigation: VISION-LIVESTITCH is built first and fully, as the reference.
- Time competes with the thesis proposal and ASAH. Mitigation: staged work, old site stays usable.
- Next.js static export ships more JavaScript than about ten static pages need. Mitigation: Server Components only, client code limited to the filter and the optional theme toggle.
- The design system and the context document disagree in places (section 13 of the context document lists them). Mitigation: the context document wins where it is newer, and the design system is updated when the build starts.
