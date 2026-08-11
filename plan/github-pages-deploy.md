# GitHub Pages Deploy — What Changed

## Decisions made (confirmed with you)

- Repo type: **user/org root site** — repo must be named exactly `Xiation.github.io`, site serves at the domain root (`https://Xiation.github.io/`), no `base` path needed. This matters because most internal links in this theme are hardcoded absolute paths (`/about`, `/projects`, etc) — a root site means those just work with zero code changes.
- Deploy method: **GitHub Actions**, auto-deploy on every push to `main`.

## Files changed

### `astro.config.ts`
- Removed `@astrojs/vercel` adapter import and usage.
- `output: 'server'` → `output: 'static'`. GitHub Pages only serves static files, no server runtime.
- `site: 'https://astro-pure.js.org'` (leftover from the theme template, never caught before) → `site: 'https://Xiation.github.io'`.

### `public/links.json` + `src/pages/links/index.astro`
Not something I set out to touch — the build broke when switching to static output, because static mode eagerly optimizes every remote image at build time (Vercel's adapter used to defer that to runtime, so this was never caught before). Root cause: `/links` was still 100% untouched theme demo content — real friend links (theme author's actual friends), including one avatar URL (`cravatar.cn`) that 404s via redirect. Cleaned to an empty/placeholder state, same treatment already applied earlier to `/about`, `/projects`, and the homepage.

### `.github/workflows/deploy.yml` (new)
Standard Astro → GitHub Pages workflow using the official `withastro/action`. Triggers on push to `main`, builds, and deploys via `actions/deploy-pages`.

### Git
- Repo wasn't initialized all session (`Is a git repository: false` since the very first turn). Ran `git init`, renamed default branch to `main` (workflow triggers on `main`).
- Checked `git status` before staging — confirmed no `.env`/secrets/`node_modules` got swept in.
- Made one initial commit with everything currently in the working tree.

## Bonus side effect

Pagefind (site search) now indexes all 17 pages — previously, under `output: 'server'`, it only indexed 3 (the project detail pages, which already had `prerender: true`). Static output means every page is prerendered by default, so search actually works site-wide now.

## What's NOT done yet — needs your GitHub account, can't do this myself

1. Create an empty GitHub repo named exactly `Xiation.github.io` (no README/gitignore/license — already have those locally).
2. In that repo: **Settings → Pages → Source → GitHub Actions** (not "Deploy from a branch").
3. Push:
   ```
   git remote add origin https://github.com/Xiation/Xiation.github.io.git
   git push -u origin main
   ```
4. Watch the **Actions** tab — once the workflow run finishes, site is live at `https://Xiation.github.io/`.

## Left over, cosmetic, not blocking

`README.md` / `README-zh-CN.md` at the project root are still the theme author's own README (npm badges, his docs links, etc). Doesn't affect the deployed site at all — only visible if someone opens the GitHub repo itself. Flagged, not fixed — say the word if you want it replaced.
