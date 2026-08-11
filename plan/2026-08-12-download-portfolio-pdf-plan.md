# Download Portfolio as PDF Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a "Download Portfolio" button to the homepage that opens a dedicated printable page (bio + all project write-ups) and auto-triggers the browser's print dialog, so the visitor can save it as a PDF.

**Architecture:** A new standalone Astro page (`src/pages/portfolio-print.astro`, no site header/footer/nav) renders the homepage's bio/education/skills content plus every entry from the `projects` content collection (title, description, tech stack, links as plain text, full markdown body). A small inline script auto-calls `window.print()` on load. The homepage gets a new `<Label>` link to this page, in the existing hero row, opening in a new tab.

**Tech Stack:** Astro (content collections API: `getCollection`, `render`), existing `astro-pure` UI primitives (`Label`, `Icon`), existing `app.css` design tokens (for consistent light-mode typography via the `.prose` class).

## Global Constraints

- No test framework exists in this project (no Jest/Vitest/Playwright configured) — verification is done via `bun run build` (must exit 0, no type errors) and manual `bun dev` + `curl`/browser checks against specific rendered strings, matching every prior task in this project's history. Do not attempt to add a test framework as part of this plan.
- Follow the codebase's existing Astro/UnoCSS utility-class conventions (e.g. `text-xl font-medium` for section headings, matching `src/components/home/Section.astro`) rather than inventing new custom CSS where a utility class already covers it.
- The print page must NOT import `src/assets/styles/global.css` (page-transition animations, irrelevant here) and must NOT include `ThemeProvider` (which toggles the `.dark` class) — the print page must always render in light mode regardless of the visitor's site-wide theme preference.
- Package manager is `bun` (`bun run build`, `bun dev`) per this project's established tooling.

---

### Task 1: Create the printable portfolio page

**Files:**
- Create: `src/pages/portfolio-print.astro`

**Interfaces:**
- Consumes: `astro:content` (`getCollection('projects')`, `render(entry)`) — `projects` collection schema (from `src/content.config.ts`): `{ title: string, description: string, techStack: string[], links: { type: 'github'|'site'|'confidential', href: string }[], status: 'done'|'in-progress', order: number }`. `@/site-config` default export (`config.author`, `config.description`, `config.locale.lang`). `@/components/BaseHead.astro` (props: `title`, `description`).
- Produces: A prerendered route at `/portfolio-print` with `id='print-now'` on a manual fallback print button, and `id='portfolio-print-root'` on the main content wrapper (used by Task 2's verification only as a landmark, not consumed programmatically by other tasks).

- [ ] **Step 1: Write the page**

Create `src/pages/portfolio-print.astro` with this exact content:

```astro
---
import { getCollection, render } from 'astro:content'

import BaseHead from '@/components/BaseHead.astro'
import config from '@/site-config'

import '@/assets/styles/app.css'

export const prerender = true

const projectEntries = (await getCollection('projects')).sort(
  (a, b) => a.data.order - b.data.order
)
const projects = await Promise.all(
  projectEntries.map(async (entry) => {
    const { Content } = await render(entry)
    return { entry, Content }
  })
)

const languages = ['Python', 'JavaScript', 'TypeScript']
const backend = ['FastAPI', 'Node.js', 'Express.js', 'Laravel']
const frontend = ['Vue.js', 'React']
const cvAi = ['YOLO', 'PyTorch', 'OpenCV']
const systems = [
  'ROS',
  'Git / GitLab CI-CD',
  'Linux',
  'Jetson Orin Nano',
  'Pixhawk 4',
  'Raspberry Pi',
  'Nginx'
]

const linkLabels: Record<string, string> = {
  github: 'GitHub',
  site: 'Visit Site',
  confidential: 'Visit Site'
}
---

<html lang={config.locale.lang}>
  <head>
    <BaseHead title='Portfolio' description={config.description} />
  </head>
  <body class='bg-background text-foreground'>
    <main id='portfolio-print-root' class='mx-auto max-w-3xl px-8 py-10'>
      <button
        type='button'
        id='print-now'
        class='no-print mb-8 rounded-lg border px-4 py-2 text-sm'
      >
        Print / Save as PDF
      </button>

      <h1 class='text-3xl font-medium'>{config.author}</h1>
      <p class='mt-1 mb-8 text-muted-foreground'>{config.description}</p>

      <section class='mb-8'>
        <h2 class='mb-2 text-xl font-medium'>About</h2>
        <p>
          Final-year Electronics and Instrumentation student at Universitas Gadjah Mada with a
          strong focus on high-performance software engineering, computer vision, and systems
          architecture. Proven ability to build scalable backend systems, develop responsive
          full-stack web applications, and optimize real-time data processing for autonomous
          platforms.
        </p>
      </section>

      <section class='mb-8'>
        <h2 class='mb-2 text-xl font-medium'>Education</h2>
        <p>
          <strong>Universitas Gadjah Mada</strong> — Electronics and Instrumentation, final-year,
          focus on Software Engineering, Computer Vision, and Systems Architecture (2023 - 2027)
        </p>
      </section>

      <section class='mb-8'>
        <h2 class='mb-2 text-xl font-medium'>Skills</h2>
        <p><strong>Languages:</strong> {languages.join(', ')}</p>
        <p><strong>Backend:</strong> {backend.join(', ')}</p>
        <p><strong>Frontend:</strong> {frontend.join(', ')}</p>
        <p><strong>Computer Vision &amp; AI:</strong> {cvAi.join(', ')}</p>
        <p><strong>Systems &amp; Tools:</strong> {systems.join(', ')}</p>
      </section>

      <section>
        <h2 class='mb-4 text-xl font-medium'>Projects</h2>
        {
          projects.map(({ entry, Content }) => (
            <article class='project-entry mb-8'>
              <h3 class='font-medium'>{entry.data.title}</h3>
              <p class='text-muted-foreground'>{entry.data.description}</p>
              {entry.data.techStack.length > 0 && (
                <p class='mt-1'>
                  <strong>Tech stack:</strong> {entry.data.techStack.join(', ')}
                </p>
              )}
              {entry.data.links.map((link) => (
                <p class='mt-1'>
                  <strong>{linkLabels[link.type] ?? link.type}:</strong>{' '}
                  {link.type === 'confidential'
                    ? 'Confidential / in progress — no public link yet'
                    : link.href}
                </p>
              ))}
              <div class='prose mt-3'>
                <Content />
              </div>
            </article>
          ))
        }
      </section>
    </main>

    <script is:inline>
      window.addEventListener('load', () => window.print())
      document.getElementById('print-now')?.addEventListener('click', () => window.print())
    </script>

    <style>
      .project-entry {
        page-break-inside: avoid;
      }
      @media print {
        .no-print {
          display: none !important;
        }
        @page {
          margin: 2cm;
        }
      }
    </style>
  </body>
</html>
```

- [ ] **Step 2: Verify the build**

Run: `bun run build`
Expected: exits with code 0, no TypeScript/Astro errors. Look for a line indicating `/portfolio-print/index.html` was generated among the build output paths.

- [ ] **Step 3: Verify the rendered content**

Run:
```bash
bun dev --port 4322 &
sleep 4
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:4322/portfolio-print
curl -s http://localhost:4322/portfolio-print | grep -o "Final-year Electronics and Instrumentation"
curl -s http://localhost:4322/portfolio-print | grep -o "Web GIS Desa Rejoagung"
curl -s http://localhost:4322/portfolio-print | grep -o "Confidential / in progress"
kill %1
```
Expected: first command prints `200`; each `grep -o` prints back the matched string (confirms About text, at least one project title, and the confidential-link fallback text all render).

- [ ] **Step 4: Commit**

```bash
git add src/pages/portfolio-print.astro
git commit -m "$(cat <<'EOF'
Add printable portfolio page for PDF export

Standalone page (no site chrome) combining homepage bio/education/skills
with every project's full write-up, auto-triggers window.print() on load
so visitors can Save as PDF from the browser's native print dialog.
EOF
)"
```

---

### Task 2: Add the homepage "Download Portfolio" button

**Files:**
- Modify: `src/pages/index.astro:44-69` (the hero `<Label>` row, right after the existing "LinkedIn Profile" `<Label>` and before the row's closing `</div>`)

**Interfaces:**
- Consumes: `Label`, `Icon` from `astro-pure/user` (already imported in this file at line 4 — no new import needed for `Label`/`Icon`).
- Produces: nothing consumed by later tasks — this is the last task in the plan.

- [ ] **Step 1: Add the button**

In `src/pages/index.astro`, find this existing block (currently ending the hero label row):

```astro
          <Label
            title='LinkedIn Profile'
            as='a'
            href='https://www.linkedin.com/in/abyanradit'
            target='_blank'
          >
            <svg
              class='size-5'
              slot='icon'
              viewBox='0 0 24 24'
              fill='currentColor'
              aria-hidden='true'
            >
              <path
                d='M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433c-1.144 0-2.063-.926-2.063-2.065 0-1.138.92-2.063 2.063-2.063 1.14 0 2.064.925 2.064 2.063 0 1.139-.925 2.065-2.064 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z'
              ></path>
            </svg>
          </Label>
        </div>
```

Replace it with (adds one new `<Label>` right before the closing `</div>`):

```astro
          <Label
            title='LinkedIn Profile'
            as='a'
            href='https://www.linkedin.com/in/abyanradit'
            target='_blank'
          >
            <svg
              class='size-5'
              slot='icon'
              viewBox='0 0 24 24'
              fill='currentColor'
              aria-hidden='true'
            >
              <path
                d='M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433c-1.144 0-2.063-.926-2.063-2.065 0-1.138.92-2.063 2.063-2.063 1.14 0 2.064.925 2.064 2.063 0 1.139-.925 2.065-2.064 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z'
              ></path>
            </svg>
          </Label>
          <Label
            title='Download Portfolio'
            as='a'
            href='/portfolio-print'
            target='_blank'
          >
            <Icon name='package' class='size-5' slot='icon' />
          </Label>
        </div>
```

(`Icon name='package'` reuses an icon already confirmed available in the theme's icon set — see `projectIconSet` in `src/components/projects/ProjectSection.astro:32` where `release: 'package'` is used — no new icon dependency needed.)

- [ ] **Step 2: Verify the build**

Run: `bun run build`
Expected: exits with code 0, no errors.

- [ ] **Step 3: Verify the button renders and links correctly**

Run:
```bash
bun dev --port 4322 &
sleep 4
curl -s http://localhost:4322/ | grep -o 'href="/portfolio-print"'
curl -s http://localhost:4322/ | grep -o 'Download Portfolio'
kill %1
```
Expected: both `grep -o` commands print back their matched string.

- [ ] **Step 4: Manual browser check**

Run `bun dev`, open the homepage in a browser, confirm:
- The "Download Portfolio" label appears in the hero row after LinkedIn, with a package/box icon.
- Clicking it opens `/portfolio-print` in a new tab.
- The new tab's browser print dialog opens automatically.
- In the print preview: no site header/footer/search bar is visible, colors are light (white background, dark text) regardless of the homepage's current theme, all project write-ups appear in full, and links show as plain-text URLs (or the confidential fallback text) rather than clickable elements.
- The on-page "Print / Save as PDF" button (visible only on screen, hidden when actually printing) works as a manual retry if the dialog was dismissed.

- [ ] **Step 5: Commit**

```bash
git add src/pages/index.astro
git commit -m "$(cat <<'EOF'
Add Download Portfolio button to homepage hero

Links to /portfolio-print, which auto-opens the browser's print dialog
so visitors can save the portfolio (bio + all project write-ups) as a PDF.
EOF
)"
```

---

## Self-Review

**Spec coverage:**
- Standalone print page, no site chrome — Task 1 Step 1 ✓ (no `Header`/`Footer`, no `BaseLayout`).
- Content = bio + education + skills + all projects (title, description, tech stack, links-as-text, full write-up) — Task 1 Step 1 ✓.
- Links rendered as visible text URLs — Task 1 Step 1 ✓ (including the `confidential` special case, which has no real URL).
- Auto-trigger print dialog on load — Task 1 Step 1 ✓ (`window.addEventListener('load', ...)`).
- Button placed in hero row near photo/name — Task 2 Step 1 ✓.
- Known content-duplication trade-off — inherent in Task 1 Step 1 duplicating the About/Education/Skills text from `index.astro`; not a task to "fix" per the design doc (explicitly deferred).

**Placeholder scan:** No TBD/TODO markers; all code blocks are complete and copy-pasteable as-is.

**Type consistency:** `linkLabels` keys/shape identical between Task 1 (`portfolio-print.astro`) and the existing `src/pages/projects/[slug].astro` (`github`, `site`, `confidential` → same three keys, same fallback pattern `linkLabels[link.type] ?? link.type`). `projects` collection field names (`title`, `description`, `techStack`, `links`, `order`) match `src/content.config.ts` exactly, verified by reading the file directly before writing this plan.
