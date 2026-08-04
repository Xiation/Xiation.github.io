# Astro Portfolio — Pure Theme Scaffold

## Context

Directory currently holds only a bare Astro install (`astro@^7.0.7` in `package.json`, `node_modules`, lockfile — no `src/`, no config). User wants a personal web portfolio matching the look/structure of https://lexciese.github.io/, which itself runs on the **Pure** Astro theme (`cworld1/astro-theme-pure`, npm package `astro-pure`, UnoCSS + Pagefind search + RSS + OG image gen).

Confirmed via research:
- Reference site footer credits "Astro & Pure theme powered".
- Nav: Blog · Projects · Links · About · Search (no Docs).
- Theme's `src/site.config.ts` centrally controls title/author/nav menu/footer/social links; `src/content/` holds `blog`, `docs`, (theme also supports `projects`, `links` as page-level, not content-collection, data).
- `src/pages/` contains: `about/`, `archives/`, `blog/`, `docs/`, `links/`, `projects/`, `search/`, `tags/`, `terms/`, plus `index.astro`, `rss.xml.ts`, `robots.txt.ts`.

User decisions:
- **Use the Pure theme as a template** (degit clone, strip demo content, fully editable afterward — not a locked-in dependency).
- **Trimmed sections, no blog**: Home/About, Projects, Links, About(dup of home? — treat About as its own page per theme structure), Search. No blog posts, so also drop blog-dependent pages (`archives`, `tags`) and the unrequested `docs` section.
- **Package manager: bun** (matches theme's documented/tested workflow).
- **Deploy target: undecided** — skip deploy config (no `site`/`base` in `astro.config.ts` beyond default, no CI workflow) for this pass.
- **Content: placeholders now** — scaffold with clearly marked placeholder copy; user fills in real name/bio/projects/links later.

## Approach

1. **Scaffold via degit** — pull `cworld1/astro-theme-pure` template into the current directory (preserving existing `package.json`'s astro dependency isn't necessary; the template brings its own `package.json` which will replace it — confirm with user before overwrite since it changes the dependency set significantly, e.g. adds UnoCSS, astro-pure package, etc).
   ```
   bunx degit cworld1/astro-theme-pure my-porto-astro-tmp
   ```
   then merge contents into this directory (since directory is non-empty with `node_modules`/`package-lock.json`, degit needs an empty target or `--force`; plan: scaffold into a temp subfolder, move files up, remove old `node_modules`/`package-lock.json`, then `bun install`).

2. **Install dependencies with bun**:
   ```
   bun install
   ```

3. **Remove blog-dependent & unrequested sections**:
   - Delete `src/pages/blog/`, `src/pages/archives/`, `src/pages/tags/`, `src/pages/docs/`
   - Delete `src/content/blog/`, `src/content/docs/`
   - Update `src/content.config.ts` to drop the removed collections
   - Delete `src/pages/rss.xml.ts` (RSS is blog-specific) — or keep only if user wants it later
   - Keep `src/pages/about/`, `src/pages/links/`, `src/pages/projects/`, `src/pages/search/`, `src/pages/terms/`, `index.astro`, `robots.txt.ts`

4. **Edit `src/site.config.ts`**:
   - `header.menu`: trim to `[{ title: 'Projects', link: '/projects' }, { title: 'Links', link: '/links' }, { title: 'About', link: '/about' }]`
   - `title`, `author`, `description`, `favicon`, `logo`: replace with placeholder markers (e.g. `'YOUR NAME'`, `'YOUR TAGLINE'`) so they're easy to grep-and-fill later
   - `footer.social`: placeholder entries for GitHub/LinkedIn/Email etc., `credits: true` kept (attribution to theme, standard practice)
   - Remove blog-specific `content.blogPageSize` option
   - Remove `integ.links.logbook` demo data (theme's fake quote log) — replace with empty array or clearly marked placeholder

5. **Edit `src/pages/index.astro` / `src/pages/about/`** — replace demo bio/intro text with placeholder blocks (`<!-- TODO: replace with your bio -->`) and structural sections (about, experience, education, skills) matching what the reference site shows, but empty/placeholder values.

6. **Edit `src/pages/projects/`** — clear demo project entries, leave one placeholder project entry as a template for the format.

7. **Edit `src/pages/links/`** — clear demo friend-links/logbook content, leave structure with placeholder entry.

8. **Verify build**:
   ```
   bun dev
   ```
   Load `http://localhost:4321` (or theme's configured port), click through Home/Projects/Links/About/Search, confirm no broken links from removed sections (nav, footer, any internal `<a href="/blog">` etc. leftover in components), confirm Pagefind search still builds (`bun run build` — verify no errors after collection removal).

## Files to modify (representative, not exhaustive)

- `astro.config.ts` — verify integrations list doesn't reference removed content
- `src/site.config.ts` — nav, author, social, footer (see step 4)
- `src/content.config.ts` — remove `blog`/`docs` collection schemas
- `src/pages/index.astro`, `src/pages/about/index.astro` — placeholder bio content
- `src/pages/projects/index.astro` (or `.astro` + data source) — placeholder project
- `src/pages/links/index.astro` — placeholder links
- Delete: `src/pages/blog/`, `src/pages/archives/`, `src/pages/tags/`, `src/pages/docs/`, `src/content/blog/`, `src/content/docs/`, `src/pages/rss.xml.ts`

## Verification

- `bun install` completes clean
- `bun dev` starts, all nav links (Projects/Links/About/Search) load without 404
- `bun run build` completes clean (confirms Pagefind indexing + no dangling references to removed blog/docs collections)
- Manual click-through in browser confirms layout visually matches reference site's minimalist structure (header w/ avatar+name+socials, nav bar, content sections, footer with theme credit)

## Not in scope for this pass

- Real personal content (name, bio, actual projects, actual links) — user fills in later
- Deployment config/CI workflow — revisit once target decided
- Blog re-introduction — can be added back later by restoring theme's blog pages/collection if user changes mind
