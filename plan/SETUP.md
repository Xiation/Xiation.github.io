# Setup Instructions — Astro Portfolio (Pure Theme, trimmed, no blog)

Run these from `/home/abyan/Documents/my_playground/my-porto-astro` unless noted. Copy-paste in order.

## 0. Prereqs

Need `bun` installed. Check:

```bash
bun --version
```

If missing: `curl -fsSL https://bun.sh/install | bash`

## 1. Scaffold theme into a temp folder, then merge

Current directory already has `node_modules`/`package-lock.json`/`package.json` from a bare `astro` install — degit needs an empty target, so scaffold into a temp subfolder first.

```bash
cd /home/abyan/Documents/my_playground/my-porto-astro
bunx degit cworld1/astro-theme-pure _pure-tmp
```

Remove the old bare-astro artifacts, then move the scaffolded files up:

```bash
rm -rf node_modules package-lock.json package.json
shopt -s dotglob
mv _pure-tmp/* .
rmdir _pure-tmp
shopt -u dotglob
```

## 2. Install dependencies

```bash
bun install
```

## 3. Remove blog-dependent & unrequested sections

```bash
rm -rf src/pages/blog src/pages/archives src/pages/tags src/pages/docs
rm -rf src/content/blog src/content/docs
rm -f src/pages/rss.xml.ts
```

## 4. Trim `src/content.config.ts`

Replace the whole file with:

```ts
import { defineCollection } from 'astro:content'

export const collections = {}
```

(This drops the `blog`/`docs` collection schemas entirely since those content dirs no longer exist.)

## 5. Edit `src/site.config.ts`

Open the file and apply these changes:

**a) Trim `header.menu`** — find:

```ts
header: {
  menu: [
    { title: 'Blog', link: '/blog' },
    { title: 'Docs', link: '/docs' },
    { title: 'Projects', link: '/projects' },
    { title: 'Links', link: '/links' },
    { title: 'About', link: '/about' }
  ]
},
```

replace with:

```ts
header: {
  menu: [
    { title: 'Projects', link: '/projects' },
    { title: 'Links', link: '/links' },
    { title: 'About', link: '/about' }
  ]
},
```

**b) Placeholder site info** — find:

```ts
title: 'Astro Theme Pure',
author: 'Pure Lab',
description: 'Stay hungry, stay foolish',
```

replace with:

```ts
title: 'YOUR NAME', // TODO: replace with your name/site title
author: 'YOUR NAME', // TODO
description: 'YOUR TAGLINE', // TODO: short bio/tagline
```

**c) Footer social placeholders** — find:

```ts
social: [
  { icon: 'github', label: 'GitHub', href: 'https://github.com/cworld1/astro-theme-pure' },
  { icon: 'rss', label: 'RSS', href: '/rss.xml' }
]
```

replace with (drop RSS entry — no blog/feed anymore):

```ts
social: [
  { icon: 'github', label: 'GitHub', href: 'https://github.com/YOUR_USERNAME' }, // TODO
  { icon: 'link', label: 'LinkedIn', href: 'https://linkedin.com/in/YOUR_USERNAME' }, // TODO — theme has no dedicated linkedin icon, use generic 'link'
  { icon: 'email', label: 'Email', href: 'mailto:YOUR_EMAIL@example.com' } // TODO
]
```

`icon` is a strict union type (`node_modules/astro-pure/libs/icons.ts`) — valid values: `github`, `gitlab`, `discord`, `youtube`, `instagram`, `x`, `telegram`, `rss`, `email`, `reddit`, `bluesky`, `tiktok`, `weibo`, `steam`, `bilibili`, `zhihu`, `coolapk`, `netease`, `link`, `qrcode`, `copyright`, `alipay`, plus a few UI icons (`menu`, `search`, `sun`, `moon`, etc). No `linkedin` or `mail` — that's what threw the TS error.

**d) Remove blog-specific content option** — around line 95-96, inside `content: { ... }`:

```ts
/** Blog page size for pagination (optional) */
blogPageSize: 8,
```

delete that line.

**e) Clear demo `logbook`** — around line 109-116, inside `integ.links`:

```ts
logbook: [
  { date: '2025-03-16', content: 'Is there a leakage?' },
  { date: '2025-03-16', content: 'A leakage of what?' },
  { date: '2025-03-16', content: 'I have a full seat of water, like, full of water!' },
  { date: '2025-03-16', content: 'Must be the water.' },
  { date: '2025-03-16', content: "Let's add that to the words of wisdom." }
],
```

replace with:

```ts
logbook: [], // TODO: optional short update log for the /links page
```

## 6. Placeholder homepage/about content

### `src/pages/index.astro`

1. **Delete the blog-dependent code** (blog collection was removed in step 3-4, this will error otherwise): the `PostPreview`, `getBlogCollection`, `sortMDByDate` imports (~lines 4-6), `MAX_POSTS`/`allPosts`/`allPostsByDate` (~lines 18-20), and the whole `{allPostsByDate.length > 0 && (<Section title='Posts'>...)}` block (~lines 86-99).
2. Delete the **"Get Template"** promo banner block (~lines 60-73) — that's the theme's own CTA, not yours.
3. `<Label title='Somewhere'>` (~line 46) — put your real city/country.
4. The **"Source code"** `<Label>` (~lines 49-56) points at the theme repo — point at your own repo or delete the whole label.
5. **About** section (~lines 77-84) — replace the Lorem ipsum tagline + paragraph with your real one-liner + bio.
6. **Education** `<Card>` (~lines 130-148) — replace `heading`/`subheading`/`date`/`href` with your actual school.
7. **Website List** section (~lines 150-177) — replace the 3 `ProjectCard` placeholders with real projects (keep the "More projects" card pointing at `/projects`).
8. **Certifications** section (~lines 179-187) — replace or delete if you have none.
9. `languages`/`frontend`/`backend` arrays (~lines 14-16) — swap in your real stack.

### `src/pages/about/index.astro`

1. Intro bio, motto, `Spoiler` joke line, "Sponsor Me" button (~lines 17-26) — rewrite or delete each.
2. **Hobbies** list (~lines 29-38) — replace items.
3. **Tools** section (~lines 40-156, four `ToolSection` blocks) — swap in tools you actually use, or delete the whole block including its `<h2 id='tools'>` and the `ToolSection` import.
4. **Social Networks** section (~lines 158-190) — `Substats` calls a live API per platform (e.g. `api: 'github/cworld1'`) for follower counts. Point it at your own accounts, or delete the section — this is the one part with an external runtime dependency.
5. **Gossips** section (~lines 192-198) — theme's joke section, delete.
6. **About Blog** section (~lines 200-249) — theme's own site-history writeup, replace with your own or delete.
7. **Whatever `<h2>` sections you delete, also delete the matching entry in the `headings` array** (~lines 7-13) — it drives the on-page table of contents; a stale entry links to nothing.

Keep the existing layout structure/components — only swap the text content and avatar image path (`theme.logo.src` in `site.config.ts`, default `/src/assets/avatar.png` — replace that file with your own photo).

## 7. Placeholder projects content

Open `src/pages/projects/index.astro` (or its data source, check for a `projects` array/data file in that folder). Clear demo entries, leave **one** placeholder entry as a template:

```ts
{
  title: 'YOUR PROJECT NAME', // TODO
  description: 'One-line description of what it does.', // TODO
  link: 'https://github.com/YOUR_USERNAME/your-project', // TODO
  image: '/src/assets/your-project-thumb.png' // TODO, optional
}
```

## 8. Placeholder links content

Open `src/pages/links/index.astro`. Clear demo friend-links, leave one placeholder entry as a template (format mirrors the `projects` entry above — name, description/tagline, url, optional avatar).

## 9. Verify

```bash
bun dev
```

Open the printed local URL (typically `http://localhost:4321`). Check:
- Nav shows only Projects / Links / About / Search — no Blog/Docs
- No 404s clicking through each nav item
- Search page loads (Pagefind index builds on `build`, not `dev` — see next step)

Then:

```bash
bun run build
```

Confirms no dangling references to the removed `blog`/`docs` collections and that Pagefind indexing completes clean.

```bash
bun preview
```

Final visual check of the production build.

## Not covered here (per plan, out of scope for this pass)

- Real personal content — fill in all `TODO` markers above
- Deployment config (`site`/`base` in `astro.config.ts`, GitHub Pages Actions workflow) — revisit once target decided
- Blog re-introduction — restore `src/pages/blog/`, `src/content/blog/`, and the `blog` collection in `content.config.ts` from the [upstream theme](https://github.com/cworld1/astro-theme-pure) if you change your mind later
