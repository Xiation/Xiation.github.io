# Portfolio Rebuild: Context Document

Owner: Abyan Raditya Raka Pasha
Last updated: 2026-10-18 (stack, location, timing and role label decided in a brainstorming session; see section 13)
Status: planning. Stack chosen (Next.js static export, new separate repo). No build started. Low-fidelity wireframes exist for the landing page and one case study page (see section 5). A design system exists in `portfolio-design-system.md`.

How to use this document: read all of it before proposing or building anything. Do not invent facts, numbers, or permissions. Anything marked OPEN is a decision that belongs to Abyan. Where this document gives an opinion, it says so.

Related files: `portfolio-fix-checklist.md` and `portfolio-fix-checklist_en.md` (detailed fixes for the current site), `case-study-framework.md` (structure for each project page), `portfolio-design-system.md` (tokens, typography, components, component CSS, mobile rules; the visual source of truth for the build).

Wireframes: a private Claude Design artifact with two boards, "Landing page" and "Case study page" (VISION-LIVESTITCH): https://claude.ai/artifact/5F9autUBJCaXNGrTWNQQcX . Dashed boxes are missing assets. Amber chips need Abyan's input. The wireframes fix structure and order, not final copy, colors, or fonts.

---

## 1. Owner and goal

Abyan is a final-year Electronics and Instrumentation student at Universitas Gadjah Mada (UGM), moving from hardware-centric robotics and IoT work into software engineering: backend, cloud architecture, and AI application engineering.

The portfolio exists to turn a technical reader into someone who contacts him. The link goes into job applications and LinkedIn.

**Target roles:** Robotics Application Software Engineer at Movel AI, Software Research Engineer at Formulatrix, AI Application Engineer at GDP Labs Indonesia, or any remote Software Engineer role in AI implementation or application.

**Audience:** engineers and technical leads at those kinds of companies. Assume 30 to 60 seconds of attention on the landing page, then a deeper read only if the claim lands.

**Other commitments that limit capacity:** thesis proposal in Computer Vision (priority), ASAH AI Engineering bootcamp (capstone Oct to Dec, a 6-person team, Abyan exposes an ML model as an API), and the Flyrank AI internship assignments.

**Flyrank context:** this work is also part of an 8-week portfolio build assignment series from the Flyrank AI internship. Week 1 (sitemap sketch, configured Claude Project, pressure-test prompt and output) is covered. The later weekly briefs are not known to this document. Before building, check each brief for required tools, formats, and deliverables. OPEN: ask Abyan whether any brief constrains the stack or the tools.

## 2. Locked decisions

**Claim:** backend engineer with real-time, hardware-adjacent systems depth. Computer vision is an enabling layer, not the main identity. Focus: fullstack with a backend focus, AI as an enabler in applications, computer vision as a perception enabler for systems.

**Role label (Abyan's decision, 2026-10-18):** "Software Engineer", with the system and real-time, hardware-adjacent orientation carried by the subline and the projects, not by the label. Abyan's own wording: "Software Engineer, system oriented for real-time, hardware-adjacent systems". This replaces "System Engineer" (design system principle 6) and "Backend engineer" (claim wording above and in the checklist) as the visible label. The backend-first claim in the paragraph above stays as the content strategy. The design system file still says "System Engineer" in principle 6, section 6.5 and the terminal card; update those when the build starts.

**The one action:** the visitor contacts Abyan directly. GitHub and LinkedIn are supporting proof, not the destination.

**Target structure (revised after the wireframe round, 2026-10-09).** The landing page is one scroll with these sections, in this order. The nav is: Projects, About, Contact, plus a CV button.

| Section | Job |
|---|---|
| Hero | States the claim in one headline and one supporting line, with a Contact button as the one action and a secondary "See the projects" link. No "welcome to my portfolio". |
| Three focus cards | Fullstack with backend first; AI as an enabler in applications; perception through computer vision. One short line each. |
| About | Short pivot story, placed above Projects by Abyan's decision. 3 to 4 sentences, plus small Education and Research cards. No comparative claims. |
| Projects ("Featured Projects") | The proof. VISION-LIVESTITCH as a large featured card, then Warehouse, coloGAMA, and Web GIS. Below them, a quieter "In progress, code not public yet" row (Swarm UAV base station, Tail-Sitter GCS, AUV vision) in the short format. |
| Experience | A concise list, not job descriptions. Each row shows role, organization, type, and period. Clicking a row expands a few lines. Newest first. |
| Skills | Grouped by role (Backend, Vision and ML, Infra and deploy, Hardware and edge, Frontend last). Each item names the project that used it. |
| Contact | The action. Email shown as text plus `mailto:`, GitHub and LinkedIn as "verify the work". |
| Footer | Name and real links only. |

Each project card links to a case study page that follows `case-study-framework.md`. No blog and no testimonials. The nav item was renamed from "Work" to "Projects", and the case study back link reads "All projects". Wherever this document or the checklist still says "Work", read "Projects".

**Changes to earlier decisions, and who made them**
- **Skills section is now included (Abyan's decision).** The earlier rule was no Skills list at all. Abyan wants a visible tech stack list. Claude's recommendation, which Abyan accepted: place it below Projects and Experience; group by role with Frontend last so it does not dilute the backend claim; list only tools actually used in a project shown on the site; name the project next to each item; cap it at roughly 8 to 12 items. Cost: a Skills list is the weakest evidence on the page when items have no project attached, so the project tags are required, not optional.
- **About above Projects (Abyan's decision).** Claude's recommendation was About below Projects so proof appears earlier, because the hero and focus cards already state who he is. Abyan chose About first. Tradeoff accepted: Projects start one block lower on the first scroll. A middle option (one line under the hero, full About lower down) was offered and not taken.
- **Experience section added (Abyan's decision).** Modeled on the "where I've worked" list on the secondary reference. It must stay concise. It is not a place for job descriptions.

**Reference claim wording (agreed shape, final wording needs Abyan):** "When a system needs to understand its environment, I build the vision pipeline that makes that possible (detection, segmentation, real-time stitching) and the backend that turns it into something the rest of the system can act on."

**Hero copy, current draft only (needs Abyan's rewrite in his own voice).** Headline: "Backend systems for real-time, hardware-adjacent work." Supporting line: "Where a system needs perception, I give it the ability to see and to understand events. Computer vision is the enabling layer, not the headline." This follows Abyan's own framing: "where perception is needed, I enable the system the ability to see and to provide event understanding".

**Writing rules:** direct, no em dashes, no marketing or AI-sounding phrasing, no comparative claims, accuracy over impressive. Abyan prefers to undersell a claim he cannot fully back up over overselling it. Never write a number, date, or technical claim he has not confirmed.

## 3. Why a rebuild, and what is actually known

**Current site:** Astro v6.2.1 with the Astro Theme Pure theme, hosted on GitHub Pages at https://xiation.github.io/. It is already linked from his resume and applications.

**What Abyan said:** he does not like using Astro and is thinking of building a new site from scratch. He has not said what specifically he dislikes. OPEN: ask.

**What the audit of the current site found, and where the cause sits:**
- Template leftovers: the Links page contains demo content, About has "About Blog" boilerplate and a GitHub followers widget. Cause: the theme.
- Generic meta description ("Stay hungry, stay foolish") and a default-looking social card. Cause: unconfigured theme.
- Navigation (Projects, Links, About, Search) does not match the sitemap the claim needs. Cause: theme defaults.
- Home page has no claim and no Contact action. Cause: content and structure, not the framework.

**Worth keeping:** project content is already markdown with frontmatter (title, description, techStack, links, status, order). Dark and light themes work. Project pages and live URLs exist.

**Important:** most of what is wrong comes from the theme and from content decisions, not from Astro itself. A rebuild fixes them, and so would removing the theme.

## 4. Stack decision (DECIDED 2026-10-18: Next.js static export)

**Decision (Abyan, 2026-10-18):** Next.js (App Router, TypeScript) with `output: 'export'`, in a new separate repo. Abyan leans to Next.js and asked for Claude's view. Claude recommended Next.js over Nuxt, with these reasons: Abyan already shipped a Next.js 16 static export (Web GIS), while Nuxt means learning a new framework (he has not touched it) under thesis, ASAH and internship-application pressure; Nuxt adds no evidence for the backend claim; every option here ends as static files on GitHub Pages. Abyan rates his React and Vue skills as about equal and average.

**What this decision costs, to plan around:**
- Static export has no image optimization. Set `images.unoptimized`, and compress images to WebP before committing, with explicit dimensions.
- GitHub Pages needs `trailingSlash` and no server features (no redirects, no ISR, no route handlers at runtime).
- Markdown stays the content format. Parse it with `gray-matter` plus a remark pipeline (or `next-mdx-remote`), so content survives a future stack change.
- Next.js is heavier than about 10 static pages need. Keep client JavaScript near zero: no client components except where unavoidable (theme toggle if added).

**Why not the others (kept for the record):** Astro without the theme is the cheapest, but Abyan does not want to stay on Astro. Plain HTML, CSS and JS has the highest templating cost. A Vue/Nuxt build is a learning project with no benefit to the claim.

Options considered:

| Option | What it is | Advantages | Cost |
|---|---|---|---|
| A. Astro without the theme | Own layouts and components, content collections reuse the existing markdown | Lowest effort, keeps the content as is, static output, works on GitHub Pages | Does not help if the dislike is Astro itself |
| B. Plain HTML, CSS, JS | No framework. Optionally a small script that renders markdown to HTML | Total control, nothing to fight, very fast, easy to explain | You hand-roll templating for 7+ project pages, meta tags, sitemap. Each new project needs a build step or manual copy |
| C. Next.js static export | React and TypeScript. Abyan already shipped a Next.js 16 static export (Web GIS) | Familiar, component reuse | Heavier than needed for about 10 mostly static pages, more JavaScript shipped |
| D. Another framework (SvelteKit, Vite + React, etc.) | n/a | Only worthwhile if he wants to learn it | Learning cost with no benefit to the claim |

**Considerations:**
- The portfolio proves a backend claim. A novel frontend is not evidence of that claim, though a weak or broken frontend does hurt credibility.
- Time: a from-scratch rebuild in October to December competes with the thesis proposal and ASAH, which per his plan do not move. His plan puts portfolio assembly (BIMA, thesis, Flyrank pulled together) in January onward, after those pieces have landed.
- Content is the real bottleneck. The top three case studies lack numbers, diagrams, and screenshots. A new shell with thin content reproduces the same problem.
- The wireframed layout needs no framework features. It is static sections, an expandable list, and markdown-driven project pages, all achievable in options A, B, or C.

**Claude's earlier read (superseded 2026-10-18 by the decision above):** do checklist items A, B, and C on the current site now, and plan the rebuild for December to January. The checklist part still stands. The timing changed: the build starts now, in stages (section 7).

## 5. Requirements regardless of stack

**Functional**
- Pages: Landing (single scroll, sections in section 2, confirmed by Abyan on 2026-10-18; About and Experience live on the landing page, not on a separate About page), Projects index with filter chips, one page per case study, About (a landing section; `/about` stays as a redirect to the anchor for URL stability), Contact (a landing section; a standalone page is OPEN), 404.
- Navigation: Projects, About, Contact, CV button. The CV button needs a current PDF kept in sync with the site. OPEN: which CV file.
- Hero with the claim and a Contact button. A Contact call to action also sits at the bottom of every case study.
- Case studies follow `case-study-framework.md`.
- Experience list: use native `details` and `summary` (or an equivalent accessible disclosure) so rows expand without JavaScript, work with the keyboard, and print or crawl with content present.
- Contact: email visible as text plus a `mailto:` link, GitHub, LinkedIn. No contact form by default. A form on static hosting needs a third-party service and adds spam handling. Add one only if Abyan wants it.

**Non-functional**
- Static output. Hosting: GitHub Pages at `xiation.github.io` (the URL already used on the resume). Custom domain is OPEN.
- Responsive from 360 px wide. Light and dark mode.
- Accessible: semantic HTML, alt text, sufficient contrast, keyboard navigation.
- Fast: optimized images (WebP, explicit dimensions), GIF or video under 5 MB each.
- SEO and sharing: per-page title and description, Open Graph and Twitter card with a real social image (name plus claim), canonical URL, `sitemap.xml`, `robots.txt`, favicon.
- No leftover template content. RSS, Search, and a Terms page only if justified.
- Analytics: OPEN (default none).

**URL stability.** Existing links may already be in applications. Keep these paths:
- `/projects/vision-livestitch`, `/projects/warehouse-system`, `/projects/web-gis-rejoagung`, `/projects/colorimetry`, `/projects/tail-sitter-gcs`, `/projects/cv-auv`, `/about`, `/projects`
- Add `/projects/swarm-uav-base-station` (new)
- `/links` is retired. GitHub Pages has no server redirects, so leave a small meta-refresh stub that points to Contact.

**Content authoring.** Keep markdown plus frontmatter as the content format so content survives any stack change. Schema is in `case-study-framework.md`. Experience entries and skill groups can be a small data file (for example YAML or JSON) so they are edited without touching layout.

### Design direction and wireframe notes

**References (take principles only, never code, text, photos, or identity):**
- Main reference: geraldmanurung.site. Take: terminal-style `//` section labels, a confident single-column rhythm, clear hierarchy. Avoid: statistics that cannot be proven, which would contradict the "no claim bigger than the evidence" rule.
- Secondary reference: mrizqi.25hourslab.site. Take: clean and minimal bento cards, the case study page layout (header block with role and stack, problem, visuals, results), and the concise "where I've worked" list with expandable rows.

**Wireframe conventions to carry into the build**
- The wireframes were low fidelity on purpose (IBM Plex Sans and Mono, grayscale, one dark accent block per page). The visual layer is now defined in `portfolio-design-system.md`: Inter for text, IBM Plex Mono for labels and code, warm neutral light theme and a dark remap with identical token names, navy ink, borders instead of shadows, one 640px breakpoint. Imagery (hero image, project covers) is still OPEN.
- Landing page: hero with an image slot (portrait or a real hardware photo, OPEN which), three focus cards, About with small Education and Research cards, Featured Projects as one large card plus stacked cards, a quieter dashed in-progress row, Experience rows, Skills grid, and a dark Contact band.
- Case study page (VISION-LIVESTITCH): header bento (title, summary, key result, buttons "Ask about this work" and "View repo", a Role, Team, Timeline, Status card, and a Stack card with what each tool is used for), Problem and Constraints, a large visual, Architecture row, Key decisions table (decision, alternative, why, tradeoff accepted), Failure handling and What I would change, Results table with measurement conditions plus two visuals, Credits, a closing Contact band, and previous or next links.
- Wireframe placeholders marked "EXAMPLE" on project card titles are temporary labels. Remove them from any real build.

## 6. Content inventory

Order below is the recommended target order. The order of positions 2 and 3, and Web GIS at position 4, still need Abyan's confirmation. The wireframe currently shows Warehouse before coloGAMA and Web GIS last among the published projects, which is a placeholder for that decision, not the decision itself.

| # | Project | Status | Link | Permission | Needed before publishing |
|---|---|---|---|---|---|
| 1 | VISION-LIVESTITCH | Published | github.com/BIMA-TAIL-SITTER/VISION-LIVESTITCH | BIMA publication confirmed OK by Abyan | Measured numbers with conditions, mosaic image, flow diagram, problem-first opening, tradeoff sentence. Say "modular monolith". No case study text exists yet; the wireframe and the skeleton in `case-study-framework.md` are the starting point |
| 2 | Warehouse Management System | Published | gitlab.com/bootcamp-stechoq/warehouse-system-cihuy | Team bootcamp project | ERD (7 tables), module or route map, auth rationale, audit trail modeling, screenshots, role statement |
| 3 | coloGAMA | Published | github.com/jakditstudio/coloGAMA | Solo project | 91% accuracy and 25 s report (from the resume, with measurement method), Nginx and systemd details, hardware photo, UI screenshots, sample PDF |
| 4 | Web GIS Desa Rejoagung | Published, live | petarejoagung.com | Joint project (KKN-PPM Geodesy and IT team) | English text, screenshots, verified impact numbers, role statement |
| 5 | Swarm UAV base station | In active development | none | BIMA OK. Code not public | Status text. The 56 ms figure only if measured on the current build with known conditions |
| 6 | Tail-Sitter GCS | Core built, in cleanup and integration | none | Patent not filed: high level only | Status text. Confirm "core is built" is true |
| 7 | AUV vision | Private repo under NDA | pending | Supervising lecturer OK for a clean, separate repo. Weights and dataset excluded. Team, competition, campus names OK | Written confirmation, clean repo, README, GIF from simulation labeled as such, FPS with conditions |

**Experience entries (for the Experience section; source is Abyan's profile, nothing else is assumed)**

| Entry | Type | Known facts | Missing, needed from Abyan |
|---|---|---|---|
| Software Developer Intern, PT STECHOQ Robotika Indonesia | Internship (two internships, shown as one row) | UAV and drone research projects; backend and computer vision work | Both periods, what he owned, one outcome, whether to split into two rows, which project above it links to |
| Head Division of Vision Programmer, Gadjah Mada Robotic Team, Humanoid Soccer | Team lead | Aug 2024 to Sep 2025; led a 2 to 3 person vision team on ball, object, and field detection; Juara Harapan Regional, Kontes Robot Indonesia (KRI) 2024, Humanoid Soccer sub-competition | One line on what the team shipped |
| Head Programmer, international AUV team, SAUVC (Sanya, China) | Team lead | Autonomous underwater vehicle competition; the research is under NDA, so keep it at team and role level | Year, scope in one line |

Not included yet, by design: the Flyrank AI virtual internship, the ASAH bootcamp, and the AWS re/Start program. They are in progress or learning programs, not work experience. OPEN: whether any of them appears, and where.

**Skills grid (draft from what the live site already states)**

| Group | Items with project | Missing |
|---|---|---|
| Backend | Python, FastAPI, Sockets (VISION-LIVESTITCH) | Warehouse framework and database (see section 8: MongoDB vs PostgreSQL conflict) |
| Vision and ML | OpenCV with SIFT (VISION-LIVESTITCH) | AUV model framework, only if that repo becomes public |
| Infra and deploy | Nginx, systemd (coloGAMA) | GitLab CI/CD (which project?), Docker only if a project uses it |
| Hardware and edge | none confirmed | Boards, sensors, protocols used in coloGAMA and the UAV work |
| Frontend (last) | none confirmed | Web GIS map library and framework, if any |

Rule: only tools demonstrated in a project on the site, each tagged with that project. Do not add AWS or Docker yet (see section 8). The wireframe includes an optional "Learning" box where AWS could sit; given the AWS remediation note in section 8, treat that box as not approved until Abyan decides.

## 7. Constraints and sequencing

**Update 2026-10-18 (Abyan's decision):** the build starts now and proceeds in small stages. The old Astro site stays live and is also kept up to date, because Abyan will use it for internship applications in the near term. The new site is built in a separate repo (working name `portfolio-next`) and developed locally. When ready, the content of `Xiation.github.io` is replaced in one commit and the deploy workflow is adjusted. The phases below still apply, but Phase 3 (build) now overlaps with Phases 0 to 2 instead of waiting for the content freeze. Content that is not ready renders as amber chips and dashed slots, as the design system defines.

**Capacity (from Abyan's plan, last updated 2026-09-21):**
- October: ASAH becomes primary once scope lands, thesis proposal to a presentable state.
- November: thesis exam prep is protected time. BIMA wraps and gets written up before it closes.
- December: thesis shifts to Pi pipeline work, ASAH capstone and MLOps class, BIMA write-up finalized if not done.
- January onward: portfolio write-up assembly, AWS remediation exercise, Flyrank core capstone.
- The thesis proposal and ASAH do not move. The rebuild must not displace them.

**Suggested phases**
0. **Now (hours):** fix items A, B, C of the checklist on the current site.
1. **Decide:** answer the open questions in section 10 and the checklist's section F.
2. **Content freeze before any build:** produce the assets for the top three case studies (numbers, diagrams, screenshots), and fill the amber items in the wireframes (Experience details, skills tags, hero copy). Do not build the new shell first.
3. **Build:** in a new repo or branch. The old site stays live until the new one is ready.
4. **QA and swap:** run the checklist's section G, then replace the live content.

**Revisit triggers.** The Swarm UAV base station and Tail-Sitter GCS entries are placeholders until those projects are tidy. Reminders are scheduled in the originating session for 2026-11-02 and 2026-12-07 at 09:00 WIB. When a project is tidy, update its entry (status sentence, what may now be public, numbers and screenshots).

## 8. Source data inconsistencies to resolve before copy is written

- "Microservices" on the site vs "Modular monolith" in the source file for VISION-LIVESTITCH. The components are one codebase, so use "modular monolith".
- "MEVN (MongoDB)" on About and the resume, vs PostgreSQL and Sequelize in the Warehouse project.
- Laravel listed as a backend skill, while Abyan's own profile says he is not proficient yet.
- AWS re/Start dates: the resume says "Jul 2023 - Present", his profile says Jul 2026 to Sep 2026, and his plan records it as finished on 18 Sep. His plan also says the AWS badge should not be shown until the AWS remediation exercise is done, because the bootcamp was completed by running labs without real understanding. Do not present AWS as a skill yet.
- Docker appears on the resume but in no case study read so far. Add only if a project demonstrably uses it.
- Resume figures to verify against the repos before they appear on the site: 30+ routes, 7-table ERD, 20+ endpoints, 91% color accuracy, 25 s report, 56 ms per frame, about 80 ms orthomosaic frames, 20+ FPS on Jetson Orin Nano, 70% average accuracy for palm tree detection.
- The two STECHOQ internships have no dates in the sources read so far, and the SAUVC year is unknown. Experience rows need them confirmed.

## 9. Do not

- Do not publish or describe patent-pending internals of the Tail-Sitter GCS.
- Do not publish AUV weights, datasets, or the original repo history.
- Do not invent metrics, dates, roles, or permissions.
- Do not add a Skills list that lacks project tags, and do not list tools that no project on the site uses.
- Do not use em dashes, comparative claims, or marketing adjectives.
- Do not present simulation footage as real competition footage.
- Do not copy code, text, photos, or identity from the design references. Principles only.
- Do not use statistics or counters that cannot be proven from his own data.

## 10. Open questions for Abyan

Answered on 2026-10-18 (see section 13): 1 (dislike covers template, content and framework, so "all of it"), 2 (Next.js static export), 3 (start now, in stages), the hero role label, and the landing structure. Still open below.

1. ~~What specifically do you dislike about Astro?~~ Answered: template, content depth and the framework itself.
2. ~~Which stack option?~~ Answered: Next.js static export.
3. ~~When should the rebuild happen?~~ Answered: start now, in stages, old site stays live and updated.
4. Visual direction: fonts, colors, and light and dark tokens are defined in the design system. Still open: light or dark default (and whether a theme toggle exists; the design system does not define one), and the hero image.
5. Contact: `mailto` only, or a form? Is Contact its own page or only a landing section?
6. Analytics: none, or something specific?
7. Hosting and URL: stay on `xiation.github.io`, or add a custom domain?
8. Light and dark mode both, or one?
9. English only for all public text?
10. Hero image slot: current avatar, a new portrait, or a real hardware photo or mosaic?
11. Do any later Flyrank weekly briefs constrain tools, stack, or format?
12. The 11 open decisions in section F of the checklist.
13. Hero headline and supporting line: your own wording to replace the draft.
14. Experience: periods for both STECHOQ internships, one-line outcomes per row, split or merge the internship row, SAUVC year.
15. Should Flyrank, ASAH, or AWS re/Start appear anywhere (Experience, Skills as "learning", or nowhere)?
16. A status line in the hero such as "open to roles from [date]": include it, and with what date?
17. Which CV file does the CV button open, and who keeps it in sync?
18. Skills: confirm the tools per project for the amber items in section 6.

## 11. Definition of done

Use section G of the checklist, plus:
- Every case study passes the quality gate in `case-study-framework.md`.
- All old URLs listed in section 5 still resolve or point to the right place.
- No amber placeholder text, "EXAMPLE" label, or dashed asset box remains on any page.
- Every item in Skills carries a project tag that exists on the site.
- Lighthouse results recorded for Home and one case study (performance, accessibility, SEO). Targets are Abyan's call.
- A stranger test passes: within 30 seconds they can say what Abyan is and how to contact him.

## 12. Suggested first message for the build session

> I am Abyan. I want to rebuild my portfolio. Read `portfolio-rebuild-context.md` fully, then `case-study-framework.md` and `portfolio-fix-checklist_en.md`. Open the wireframe artifact linked at the top of the context document and treat its section order as the structure to build. Do not start building. First list the open decisions from section 10 that you need answered, tell me what you recommend and what each option costs, and ask me one batch of questions.

## 13. Decision log, 2026-10-18 (brainstorming session)

**Decided by Abyan**

| Topic | Decision | Note |
|---|---|---|
| What is lacking | All of it: template, content depth, and the framework | Content is still the bottleneck (section 4) |
| Stack | Next.js (App Router, TypeScript), `output: 'export'` | Chosen over Nuxt and over Astro without the theme (section 4) |
| Location | New separate repo (working name `portfolio-next`), local dev | Old Astro repo stays untouched by the build |
| Timing | Start now, in stages. Old site stays live and gets updated for internship applications | Swap happens in one commit when ready |
| Landing structure | One scroll: Hero, Focus, About, Projects, Experience, Skills, Contact, Footer | Matches section 2 |
| Role label | "Software Engineer", system oriented for real-time, hardware-adjacent systems | Replaces "System Engineer" and "Backend engineer" as the visible label |

**Proposed in the design discussion, shown to Abyan, accepted ("lumayan bener")**
- Tokens from the design system become CSS variables in a global stylesheet. Component CSS from design system section 11 (`p-` classes) is used as written. No Tailwind, no UI library.
- Content: `content/projects/*.md` with the current frontmatter (title, description, techStack, links, status, order). Experience, skills, and hero and contact text live in small YAML files.
- Routes: `/`, `/projects`, `/projects/[slug]` (existing slugs kept), `/about` as a redirect to the landing anchor, `/links` as a meta-refresh stub to Contact, `404`.

**Conflicts found between the documents, and how they are handled**
1. Landing structure: the design system (sections 6.10, 7) puts About and the Experience timeline on a separate About page, and its section 12 says a landing Experience list is not in the wireframe. The context doc (section 2) is newer. Abyan confirmed the one-scroll landing, so the context doc wins. Design system sections 6.10 and 7 need updating when the build starts: the timeline component becomes the concise expandable Experience list (native `details` and `summary`).
2. Nav: context doc says Projects, About, Contact, CV. Design system 6.1 and 6.18 add Home. Not yet confirmed.
3. Role label: see section 2. The design system still reads "System Engineer".
4. Hero headline: the design system draft is "Hi, I'm Abyan", the context doc draft is "Backend systems for real-time, hardware-adjacent work." Both are drafts. Abyan writes the final one.
5. The checklist still says "Work". Read it as "Projects". The checklist items A to E target the old Astro site and stay valid for it.
6. Design system section 11: the first line of the CSS block is corrupted (`500&family=Inter...`, a truncated `@import`). Replace it with a normal font link or `next/font`, with the families and weights from design system section 2.

**Not yet read by the session that wrote this log:** `case-study-framework.md`, `plan/case_study/project_cs.md`, and `plan/guide/Portfolio wireframes.html`. Read them before building the case study page.

**Next steps**
1. Finish the brainstorming design (components and data, migration, content checklist), then write the spec and an implementation plan.
2. Do checklist A, B, C on the old site in parallel, since it is the site used for applications now.
3. Create the new repo and port tokens and the shared layout first (nav, footer, container), then the landing sections, then the case study template.
