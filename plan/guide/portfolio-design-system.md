# Portfolio Design System

Design system for Abyan Raditya's portfolio site. Written so a coding agent (Claude Code) can build pages from it without seeing the design canvas. Light and dark themes share identical token names.

## 0. How to use this file

- Build with the CSS custom properties in section 3. Never hard-code a hex in a component; reference a token.
- Switch theme with `data-theme="light"` or `data-theme="dark"` on `<html>`. Same token names in both.
- Section 6 has each component's markup and rules. Section 11 is the full component CSS, ready to paste.
- Everything here was extracted from the approved wireframes: the MAIN (LIGHT) and MAIN (DARK) boards for desktop, and the FINAL boards on Page 3 of the canvas for desktop and mobile (375px). Where this file says "not specified", the design did not decide it. Ask Abyan, do not invent.
- Mobile rules are in section 5.1 and the mobile components are 6.18 to 6.20. There is one breakpoint, 640px.
- Content is placeholder in several places (amber chips). See section 9.

Source of truth for visuals (open in a browser, owner access only):
- Design canvas (wireframes, light and dark): https://claude.ai/artifact/5F9autUBJCaXNGrTWNQQcX
- Design system artifact (live previews): https://claude.ai/artifact/1XRxjFErRWzAPGLsGgwJp2

## 1. Principles

1. Warm neutral page, navy ink, one mono voice for labels and navigation, one amber flag for unfinished content.
2. Borders, not shadows. There are no shadows anywhere.
3. Pills for anything small and clickable (nav, buttons, chips). Cards are 16px, project cards 20px.
4. Dark is a remap of the same layout, not a restyle. Only color values change.
5. Honest content: no unprovable numbers, no skill bars, no emoji, no icon library.
6. Role label is "System Engineer" on every page. This is deliberate (covers robotics software, vision apps, AI work). Do not change it to Backend Engineer or AI Engineer.
7. Mobile is the same page in one column: same content, same order, same tokens, one breakpoint (640px). Only layout, heading sizes and a few paddings change.

## 2. Fonts

| Role | Family | Weights | Source |
|---|---|---|---|
| Text and headings (`--font-sans`) | Inter | 400, 500, 600, 700 | Google Fonts |
| Labels, nav, chips, tables headers, code (`--font-mono`) | IBM Plex Mono | 400, 500 | Google Fonts |

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500&family=Inter:wght@400;500;600;700&display=swap">
```

Fallbacks: `"Inter", system-ui, sans-serif` and `"IBM Plex Mono", ui-monospace, monospace`. There are no local font files.

## 3. Color tokens


| Token | Light | Dark | Use |
|---|---|---|---|
| `bg` | `#f2f2ef` | `#0a0b10` | Page background behind every section. Body text on it is text, text-soft or text-muted (all above 6:1 in both themes). |
| `surface` | `#ffffff` | `#11121a` | Card, table wrapper, terminal body, availability pill and inactive filter chip fill. Text, text-soft and text-muted read on it above 6.8:1 in both themes. |
| `surface-subtle` | `#f7f7f4` | `#0f1017` | Timeline cards, in-progress (dashed) cards, portrait slot and the dashed legend swatch. A step below surface so it reads as unfinished or secondary. |
| `surface-deep` | `#fafaf8` | `#0c0d13` | Large section container that holds a row of cards (experience timeline). Barely different from bg on purpose; the 1px border does the separating. |
| `surface-soft` | `#ebebe6` | `#1a1b25` | Tag pills, active nav pill, image placeholder fill, terminal title bar and status bar. Text and text-muted read on it above 6:1 in both themes. |
| `border` | `#dcdcd6` | `#23242e` | Default 1px hairline: cards, nav underline, table rows, footer rule, timeline rail. Decorative only (1.2 to 1.4:1 against its grounds), so never the only cue for state. |
| `border-strong` | `#a9a9a1` | `#3a3b48` | Dashed placeholder outlines, active nav pill outline, line numbers in the terminal. Decorative: 1.7 to 2.4:1, below the 3:1 floor for meaningful marks, so pair it with a label (dashed slots always carry text). |
| `border-featured` | `#1c1d20` | `#5a5b6c` | Border of the featured project card and architecture boxes. Light theme is 15:1 on bg; dark theme is 2.95:1 on bg, just under 3:1, kept exact from the design. |
| `text` | `#1c1d20` | `#f2f2f5` | Headings, body copy and card titles on bg, surface and surface-soft. 15:1 or higher on bg and surface in both themes. |
| `text-soft` | `#3b3c42` | `#c4c5cf` | Sublines, lead paragraphs and card descriptions on bg and surface. 9.2:1 or higher in both themes. |
| `text-muted` | `#55565c` | `#9b9ca8` | Secondary copy, nav links, mono labels, table headers and meta lines on bg, surface and surface-soft. 6.1:1 or higher in both themes. |
| `text-faint` | `#8a8a82` | `#6b6c78` | Punctuation in the terminal, arrows in flow diagrams, the GET label. Below 4.5:1 in both themes (2.9 to 3.8:1), so never use it for copy a reader needs. |
| `action` | `#1f2430` | `#f2f2f5` | Fill of the primary button, the CV pill, the active filter chip. Inverts in dark so the main action stays the highest-contrast fill. Pair with on-action. |
| `on-action` | `#ffffff` | `#0a0b10` | Text on action. 15.5:1 light, 17.6:1 dark. |
| `block` | `#1f2430` | `#161824` | Fill of the dark block: Role and scope card and the closing CTA band. Stays a dark surface in both themes (a step above bg in dark, bordered by block-border). |
| `block-border` | `#1f2430` | `#23242e` | 1px border of the dark block. Same as block in light so no edge shows; hairline in dark. |
| `on-block` | `#f4f4f1` | `#f2f2f5` | Headings and values on block. 14:1 light, 15.8:1 dark. |
| `on-block-muted` | `#c9cad1` | `#c9cad1` | Row labels and block headings on block. 9.5:1 light, 10.8:1 dark. |
| `block-button` | `#ffffff` | `#f2f2f5` | Fill of the primary button when it sits on a block. Pair with on-block-button. |
| `on-block-button` | `#1f2430` | `#0a0b10` | Text on block-button. |
| `amber-bg` | `#fdf0d9` | `#2a2010` | Fill of the amber chip: content that still needs the author's input. Never ship a published page with an amber chip left. |
| `amber-border` | `#e8c88f` | `#6b4f1c` | 1px border of the amber chip and the amber legend swatch. Decorative; amber-text carries the meaning. |
| `amber-text` | `#7a3b00` | `#f0c57a` | Text inside the amber chip. 7.6:1 light, 9.9:1 dark on amber-bg. |
| `success` | `#1f9d6b` | `#3ddc97` | The availability dot only. 3.1 to 3.5:1 light, 10+:1 dark. Always beside a text label ('Open to roles'), never the sole cue. |

### 3.1 CSS custom properties (paste into the global stylesheet)

```css
:root,
[data-theme="light"] {
  --bg: #f2f2ef;
  --surface: #ffffff;
  --surface-subtle: #f7f7f4;
  --surface-deep: #fafaf8;
  --surface-soft: #ebebe6;
  --border: #dcdcd6;
  --border-strong: #a9a9a1;
  --border-featured: #1c1d20;
  --text: #1c1d20;
  --text-soft: #3b3c42;
  --text-muted: #55565c;
  --text-faint: #8a8a82;
  --action: #1f2430;
  --on-action: #ffffff;
  --block: #1f2430;
  --block-border: #1f2430;
  --on-block: #f4f4f1;
  --on-block-muted: #c9cad1;
  --block-button: #ffffff;
  --on-block-button: #1f2430;
  --amber-bg: #fdf0d9;
  --amber-border: #e8c88f;
  --amber-text: #7a3b00;
  --success: #1f9d6b;
}

[data-theme="dark"] {
  --bg: #0a0b10;
  --surface: #11121a;
  --surface-subtle: #0f1017;
  --surface-deep: #0c0d13;
  --surface-soft: #1a1b25;
  --border: #23242e;
  --border-strong: #3a3b48;
  --border-featured: #5a5b6c;
  --text: #f2f2f5;
  --text-soft: #c4c5cf;
  --text-muted: #9b9ca8;
  --text-faint: #6b6c78;
  --action: #f2f2f5;
  --on-action: #0a0b10;
  --block: #161824;
  --block-border: #23242e;
  --on-block: #f2f2f5;
  --on-block-muted: #c9cad1;
  --block-button: #f2f2f5;
  --on-block-button: #0a0b10;
  --amber-bg: #2a2010;
  --amber-border: #6b4f1c;
  --amber-text: #f0c57a;
  --success: #3ddc97;
}

:root {
  --space-2: 2px;
  --space-4: 4px;
  --space-6: 6px;
  --space-8: 8px;
  --space-10: 10px;
  --space-12: 12px;
  --space-14: 14px;
  --space-16: 16px;
  --space-18: 18px;
  --space-20: 20px;
  --space-24: 24px;
  --space-28: 28px;
  --space-32: 32px;
  --space-36: 36px;
  --space-40: 40px;
  --space-48: 48px;
  --space-72: 72px;
  --gutter: 24px;
  --gutter-mobile: 16px;
  --container: 1160px;
  --measure-sm: 460px;
  --measure-md: 620px;
  --measure-lg: 720px;
  --radius-xs: 3px;
  --radius-sm: 5px;
  --radius-md: 6px;
  --radius-box: 10px;
  --radius-slot: 12px;
  --radius-inner: 14px;
  --radius-card: 16px;
  --radius-lg: 20px;
  --radius-xl: 24px;
  --radius-pill: 999px;
  --radius-round: 50%;
  --border-hairline: 1px;
  --border-dashed: 2px;
  --wave-opacity: 0.05;
  --bp-mobile: 640px;
  --font-sans: "Inter", system-ui, sans-serif;
  --font-mono: "IBM Plex Mono", ui-monospace, monospace;
}
```

`--bp-mobile` only documents the breakpoint. A custom property cannot be used inside a media query, so write `640px` there.

### 3.2 Surface order and text order

- Grounds, deepest to shallowest in the light theme: `bg` (page), `surface-deep` (large section box), `surface-subtle` (draft and secondary cards), `surface` (cards), `surface-soft` (pills, bars, image slots).
- Text, strongest to weakest: `text`, `text-soft`, `text-muted`, `text-faint`. Use `text-faint` only for punctuation and arrows.
- `action` / `on-action` is the one high-contrast fill. It is navy in light and near-white in dark. Never hard-code it as navy.
- `block` is the one dark surface per page. In dark theme it is a bordered step above `bg`.

### 3.3 Contrast, honestly

Pairs that pass: `text`, `text-soft`, `text-muted` on `bg`, `surface`, `surface-soft` (muted is 6.1:1 or higher in both themes), `on-action` on `action` (15.5 and 17.6), `on-block` on `block`, `amber-text` on `amber-bg` (7.6 and 9.9).

Pairs that miss and are kept exact from the design:

| Token | Ratio on its grounds | Rule |
|---|---|---|
| `text-faint` | 2.9 to 3.8 (below 4.5) | Punctuation, arrows, the GET label only. Never copy a reader needs. |
| `border-strong` | 1.7 to 2.4 (below 3) | Dashed outlines and active nav outline. Always paired with a label or a fill. |
| `border` | 1.2 to 1.4 | Decorative hairlines only. |
| `border-featured` (dark) | 2.95 on `bg` | Just under 3:1. Light theme is 15:1. |
| `success` (light) | 3.1 to 3.5 | Availability dot only, always beside the words. |

If the team wants these to pass, change the values and keep names. Do not do it silently.

## 4. Typography


| Style | Family | Size / line | Weight | Letter spacing | Use |
|---|---|---|---|---|---|
| `hero` | sans | 76px / 1.02 | 600 | -0.035em | Landing hero heading, once per site. |
| `heading-1` | sans | 56px / 1.04 | 600 | -0.035em | Page H1 on Projects. |
| `heading-1-md` | sans | 48px / 1.08 | 600 | -0.03em | Page H1 on About. |
| `heading-1-sm` | sans | 44px / 1.08 | 600 | -0.02em | Case study title. |
| `heading-2-xl` | sans | 38px / 1.12 | 600 | -0.02em | Contact heading. |
| `heading-2-lg` | sans | 34px / 1.15 | 600 | -0.02em | Section box heading. |
| `heading-2` | sans | 32px / 1.15 | 600 | -0.01em | Default section heading. |
| `heading-2-sm` | sans | 30px / 1.15 | 600 | -0.02em | CTA band heading. |
| `project-title` | sans | 26px / 1.2 | 700 | 0 | Featured project card title. |
| `subline` | sans | 22px / 1.35 | 400 | 0 | Hero subline. |
| `card-title-lg` | sans | 20px / 1.25 | 700 | -0.01em | Project card title. |
| `card-title` | sans | 18px / 1.3 | 700 | 0 | Focus card and timeline card title. |
| `lead` | sans | 17px / 1.7 | 400 | 0 | About page paragraphs. |
| `body-lg` | sans | 16px / 1.6 | 400 | 0 | Hero intro and supporting paragraphs. |
| `body` | sans | 15px / 1.55 | 400 | 0 | Card descriptions, table cells, skill rows. |
| `button` | sans | 15px / 1.55 | 500 | 0 | Button label (Inter, not mono). |
| `body-sm` | sans | 14px / 1.5 | 400 | 0 | Timeline bullets and footer note. |
| `caption` | sans | 13px / 1.5 | 400 | 0 | Project meta line. |
| `label` | mono | 12px / 1.5 | 400 | 0.16em | Section label, always written as // LABEL and uppercase. |
| `label-sm` | mono | 12px / 1.5 | 400 | 0.08em | Card label and table caption. |
| `nav` | mono | 12px / 1.5 | 400 | 0.14em | Nav links and footer links, uppercase. |
| `chip` | mono | 11px / 1.5 | 400 | 0.1em | Tag pill, uppercase. |
| `chip-filter` | mono | 12px / 1.5 | 400 | 0.1em | Filter chip, uppercase. |
| `amber` | mono | 12px / 18px | 400 | 0 | Amber chip text. |
| `amber-sm` | mono | 11px / 16px | 400 | 0 | Small amber chip text. |
| `th` | mono | 12px / 1.5 | 500 | 0.06em | Table header cell, uppercase. |
| `code` | mono | 13px / 1.8 | 400 | 0 | Terminal lines. |
| `hero-mobile` | sans | 44px / 1.02 | 600 | -0.035em | Hero heading at 640px and below. Replaces hero (76px). |
| `heading-1-mobile` | sans | 36px / 1.04 | 600 | -0.035em | Projects H1 on mobile. Replaces heading-1 (56px). |
| `heading-1-md-mobile` | sans | 34px / 1.08 | 600 | -0.03em | About H1 on mobile. Replaces heading-1-md (48px). |
| `heading-1-sm-mobile` | sans | 30px / 1.08 | 600 | -0.02em | Case study title on mobile. Replaces heading-1-sm (44px). |
| `heading-2-xl-mobile` | sans | 28px / 1.12 | 600 | -0.02em | Contact heading on mobile. Replaces heading-2-xl (38px). |
| `heading-2-mobile` | sans | 26px / 1.15 | 600 | -0.01em | Section headings on mobile. Replaces heading-2 (32px) and heading-2-lg (34px). |
| `heading-2-sm-mobile` | sans | 24px / 1.15 | 600 | -0.02em | CTA band heading on mobile. Replaces heading-2-sm (30px). |
| `project-title-mobile` | sans | 22px / 1.2 | 700 | 0 | Featured project title on mobile. Replaces project-title (26px). |
| `subline-mobile` | sans | 18px / 1.35 | 400 | 0 | Hero subline on mobile. Replaces subline (22px). |

Rules:
- Headings are weight 600 with negative tracking. Card titles are weight 700. Buttons are Inter 500, not mono.
- Mono labels are uppercase through CSS (`text-transform: uppercase`), written in source as `// Projects`, `// 01`, `// Backend`.
- Body text color on pages is `text-soft` for paragraphs and `text-muted` for secondary lines.
- The last group in the table (`*-mobile`) holds the mobile sizes. Each one replaces its desktop size at 640px and below; line height, weight and tracking stay the same. Body text and mono labels do not shrink, and body text is never below 15px. Section 5.1 has the mapping.

## 5. Spacing, radius, borders, layout, responsive


### Spacing

| Token | Value | Use |
|---|---|---|
| `space-2` | 2px | Gap between nav links. |
| `space-4` | 4px | Tight gap inside a label stack. |
| `space-6` | 6px | Gap between a section label and its heading. |
| `space-8` | 8px | Chip padding (horizontal), gap in rows of chips and card text stacks. |
| `space-10` | 10px | Gap inside project card body, skills card rows. |
| `space-12` | 12px | Default gap between buttons and inner card elements; project card inset. |
| `space-14` | 14px | Gap inside featured and project cards. |
| `space-16` | 16px | Timeline grid gap, nav link horizontal padding, footer row gap. |
| `space-18` | 18px | Timeline card padding, filter chip horizontal padding. |
| `space-20` | 20px | Gap between cards in a row or grid, and between page sections. |
| `space-24` | 24px | Card padding, page gutter, button horizontal padding. |
| `space-28` | 28px | Padding of wide cards, featured card and table wrapper. |
| `space-32` | 32px | Section box padding, contact block top padding. |
| `space-36` | 36px | CTA band padding. |
| `space-40` | 40px | Gap between the contact copy and the terminal. |
| `space-48` | 48px | Hero top and bottom padding on mobile. |
| `space-72` | 72px | Page bottom padding and hero vertical padding. |
| `gutter` | 24px | Horizontal page padding inside the container. |
| `gutter-mobile` | 16px | Container side padding at 640px and below. |
| `container` | 1160px | Max width of the page container, centered. |
| `measure-sm` | 460px | Max width of short supporting copy next to a terminal. |
| `measure-md` | 620px | Max width of hero intro and body paragraphs. |
| `measure-lg` | 720px | Max width of the hero subline. |

### Radius

| Token | Value | Use |
|---|---|---|
| `radius-xs` | 3px | Legend swatches. |
| `radius-sm` | 5px | Small amber chip inside cards and the terminal. |
| `radius-md` | 6px | Amber chip. |
| `radius-box` | 10px | Architecture flow boxes. |
| `radius-slot` | 12px | Dashed placeholder in the featured card. |
| `radius-inner` | 14px | Dashed placeholder inside project cards, timeline cards and the terminal. |
| `radius-card` | 16px | Default card, table wrapper, dark block. |
| `radius-lg` | 20px | Project card and CTA band. |
| `radius-xl` | 24px | Section box and portrait slot. |
| `radius-pill` | 999px | Buttons, nav pills, filter chips, tag pills, availability pill. |
| `radius-round` | 50% | Status dots and timeline dots. |

### Other

| Token | Value | Use |
|---|---|---|
| `border-hairline` | 1px | Default border on cards, nav, tables, chips. |
| `border-dashed` | 2px | Dashed placeholder outline for an asset that is still missing. |
| `wave-opacity` | 0.05 | Stroke opacity of the hero wave lines, drawn in text. |
| `bp-mobile` | 640px | The only breakpoint. At this width and below, the mobile rules apply (max-width: 640px). Not usable inside var(); write the number in the media query. |

Layout:
- One centered container: `max-width: var(--container)` (1160px), `padding: 0 var(--gutter)` (24px), children stacked with `gap: 20px`. Page bottom padding 72px.
- Rows of cards use `display:flex; flex-wrap:wrap; gap:20px` with `flex: 1 1 300px` per card (three across on desktop). The project grid is `repeat(auto-fill, minmax(320px, 1fr))` with 20px gap.
- No box shadows. No gradients. No motion or hover scale. Hover changes color only.
- Focus: solid 2px `text` outline, 2px offset, on every interactive element.

### 5.1 Responsive (mobile)

One breakpoint: `bp-mobile`, 640px. At 640px and below the mobile rules apply (`@media (max-width: 640px)`, the block near the end of section 11). Above it the desktop layout applies. There is no tablet layout: between 641px and the container width, rows wrap on their own (`flex-wrap`, `auto-fill`). Design and check at 375px. Light and dark are identical on mobile.

| Area | Desktop | 640px and below |
|---|---|---|
| Container gutter | 24px (`gutter`) | 16px (`gutter-mobile`) |
| Hero heading | 76px (`hero`) | 44px (`hero-mobile`) |
| Hero subline | 22px | 18px (`subline-mobile`) |
| Hero padding and height | 72px top and bottom, 560px minimum height | 48px (`space-48`), no minimum height |
| Projects H1 | 56px (`heading-1`) | 36px |
| About H1 | 48px (`heading-1-md`) | 34px |
| Case study title | 44px (`heading-1-sm`) | 30px |
| Contact heading | 38px (`heading-2-xl`) | 28px |
| Section headings | 32px and 34px | 26px (`heading-2-mobile`) |
| CTA band heading | 30px | 24px (`heading-2-sm-mobile`) |
| Featured project title | 26px | 22px (`project-title-mobile`) |
| Section box padding | 32px | 20px |
| Wide and featured card padding | 28px | 20px |
| CTA band padding | 36px | 24px |
| Table wrapper padding | 28px | 20px |
| Two-column split gap (`p-split`) | 40px | 24px |
| 3-column grids (`p-grid-3`, `p-tl-grid`) | 3 columns | 1 column |
| Project grid | `auto-fill`, `minmax(320px, 1fr)` | 1 column |
| Timeline rail | shown | hidden |
| Architecture flow | row with → arrows | column with ↓ arrows |
| Nav | link row | hamburger and panel (6.18) |
| Key decisions | table | stacked cards (6.19) |
| Results | 4-column table | scrolling table, condition inside Value (6.20) |

Unchanged on mobile: body text (15 to 17px), mono labels, buttons, chips, radius, borders and color. Regular card padding (24px), the dark scope card, the terminal text (13px) and the footer (it wraps) keep their desktop values.

How to apply it:
- Put `p-container` on the page column. It carries the gutter.
- Write the desktop styles first. The mobile block overrides them. Do not add a second breakpoint without asking.
- The parts that change shape (nav, decisions, results) are rendered in both forms and CSS shows one, so no JavaScript is needed. Keep both forms in sync, or generate both from the same data.
- `p-phone` and `p-phone-cap` exist only for design-system previews, to show 375px on a wide screen. Do not use them on a real page.
- The design-system artifact has a MobileLayout preview that shows these rules at 375px.

## 6. Components

Each entry: what it is, the rules, then markup using the `p-` classes from section 11. Provide real content; never ship an amber chip.

### 6.1 Nav
Wordmark left (`abyan` over `raditya.`, Inter 700, 15px, line-height 1, the dot in `text-muted`), links right in `nav` style, CV pill last (`action` on `on-action`, 6px left margin). Same four links on every page: Home, About, Projects, Contact. Current page link gets `is-active` (1px `border-strong`, `surface-soft` fill, `text`). Underline below the whole bar: 1px `border`. Put the mobile menu from 6.18 inside the same `<nav>`; CSS shows the links above 640px and the menu at 640px and below.

```html
<nav class="p-nav" aria-label="Main">
  <span class="p-wordmark">abyan<br>raditya<i>.</i></span>
  <span class="p-nav-links">
    <a class="p-nav-link is-active" href="/">Home</a>
    <a class="p-nav-link" href="/about">About</a>
    <a class="p-nav-link" href="/projects">Projects</a>
    <a class="p-nav-link" href="#contact">Contact</a>
    <a class="p-nav-link p-nav-link--cv" href="/cv.pdf">CV</a>
  </span>
</nav>
```

### 6.2 Button
Inter 15px/500, padding 12px 24px, pill. Primary: `action`/`on-action`. Secondary: `surface` fill, 1px `border-strong`, `text`. On a dark block: `block-button`/`on-block-button`, and an outline version with 1px `on-block`. One primary action per view, and that action is contact.

```html
<a class="p-btn p-btn--primary" href="#contact">Get in Touch</a>
<a class="p-btn p-btn--secondary" href="/cv.pdf">Download CV</a>
```

### 6.3 Chip (four kinds, never mixed in one row)
- Tag pill `p-chip`: names a project's kind (Real-time, Backend). `p-chip--tag` is the borderless 12px variant used in featured cards.
- Filter chip `p-chip-filter`: active is `is-active` (`action` fill). Filters by the tag on the card.
- Amber chip `p-amber` (`p-amber--sm` inside cards): marks content the author still has to supply, written in capitals and brackets, for example `[KEY RESULT]`. Remove all before publishing.
- Availability pill `p-avail` with `p-dot`: "Open to roles from [date]". The dot never appears without the words.

```html
<span class="p-chip">Real-time</span>
<a class="p-chip-filter is-active" href="#">All</a>
<span class="p-amber">[DATE]</span>
<span class="p-avail"><span class="p-dot"></span>Open to roles from 2026-12-01</span>
```

### 6.4 Section header
`// Label` (mono `label`, `text-muted`), `h2` at `heading-2` (32px), optional right-aligned mono aside. 6px between label and heading.

```html
<div class="p-sec-head">
  <div><span class="p-label">// Projects</span><h2>Featured Projects</h2></div>
  <span class="p-sec-aside">Published projects first.</span>
</div>
```

### 6.5 Hero
Centered. Availability pill, `hero` heading "Hi, I'm Abyan", subline "System Engineer for real-time, hardware-adjacent systems." (`subline`, max 720px), a two-sentence paragraph (`body-lg`, `text-muted`, max 620px), two buttons. Background `bg` with 14 wave lines (`stroke: var(--text)`, opacity `var(--wave-opacity)` = 0.05). The wave is texture; do not raise the opacity. The current hero copy is a draft, marked amber in the wireframe: Abyan rewrites it in his own voice. On mobile the heading is 44px, the subline 18px, vertical padding 48px, and the minimum height is dropped (5.1).

```html
<section class="p-hero">
  <svg aria-hidden="true" viewBox="0 0 1300 560" preserveAspectRatio="none">
    <!-- 14 paths: M-100 {60+34i} C 200 {34i}, 420 {130+34i}, 700 {60+34i} S 1100 {-10+34i}, 1400 {70+34i} ; fill none ; stroke var(--text) ; stroke-opacity var(--wave-opacity) -->
  </svg>
  <span class="p-avail">...</span>
  <h1>Hi, I'm Abyan</h1>
  <p class="p-subline">System Engineer for real-time, hardware-adjacent systems.</p>
  <p class="p-intro">I build backend services that run next to hardware. ...</p>
  <div class="p-row" style="justify-content:center">
    <a class="p-btn p-btn--primary" href="#contact">Get in Touch</a>
    <a class="p-btn p-btn--secondary" href="/cv.pdf">Download CV</a>
  </div>
</section>
```

### 6.6 Focus card
Three statements under the hero, equal width (`p-grid-3`, one column at 640px and below): `// 01` label, title (`card-title`), one sentence. No icon, no link. Current copy: "Fullstack, backend first", "AI as an enabler in applications", "Perception through computer vision".

```html
<div class="p-grid-3">
  <section class="p-card"><span class="p-label p-label--sm">// 01</span><b class="p-card-title">Fullstack, backend first</b><span class="p-card-text">APIs, data models, auth, and the services that keep a system running.</span></section>
  ...
</div>
```

### 6.7 Featured project card
One per page. Border `border-featured`. Top row: `p-chip--tag` kind plus "Case study →". 240px cover slot (`p-slot--feature`), `project-title` (26px/700), description, one key result with its measurement condition. Beside it on desktop: two stacked regular cards (`p-card` with `card-title-lg`). Below: one wide card and one dashed draft card.

```html
<a class="p-card p-card--featured" href="/projects/vision-livestitch">
  <span class="p-card-head"><span class="p-chip p-chip--tag">Featured · Real-time · Vision</span><span class="p-sec-aside">Case study →</span></span>
  <div class="p-slot p-slot--feature" role="img" aria-label="Output mosaic"><span class="p-label">Cover</span><b>Output mosaic or short GIF</b></div>
  <b class="p-card-title p-card-title--xl">VISION-LIVESTITCH</b>
  <span class="p-card-text p-card-text--soft">Real-time aerial image stitching for live drone-to-ground-station orthomosaic transmission.</span>
  <span class="p-amber">[KEY RESULT WITH CONDITION]</span>
</a>
```

### 6.8 Project card (Projects page grid)
200px inset cover, tag + year, `card-title-lg`, meta line (type and role), description, mono link "View detail →". In-progress projects use `p-pcard--draft` (dashed, `surface-subtle`) and the link "View status →". Grid class `p-grid-projects` (one column at 640px and below).

```html
<a class="p-pcard" href="/projects/warehouse">
  <div class="p-slot" role="img" aria-label="Screenshot or ERD"><span class="p-label">Cover</span><b>Screenshot or ERD</b><span>Dashboard view or data model</span></div>
  <div class="p-pcard-body">
    <div class="p-card-head"><span class="p-chip">Backend</span><span class="p-amber p-amber--sm">[YEAR]</span></div>
    <b class="p-card-title p-card-title--lg">Warehouse Management System</b>
    <span class="p-meta">Team bootcamp project · <span class="p-amber p-amber--sm">[ROLE]</span></span>
    <span class="p-desc">Auth, routes, and database design for stock operations.</span>
    <span class="p-link-detail">View detail →</span>
  </div>
</a>
```

### 6.9 Placeholder (dashed slot)
`surface-soft` fill, 2px dashed `border-strong`, a mono `Cover` / `Image slot` kind, a bold line saying what replaces it. Radius follows the container (12px featured, 14px project card, 24px portrait 4:5). Always `role="img"` plus `aria-label`. Replace with a real image from a real run and keep the radius.

### 6.10 Experience timeline (About page)
Large box `p-section-box` (`surface-deep`, 1px `border`, 24px radius, 32px padding): `// Experience timeline` label, `heading-2-lg`, one line, a rail (1px line, 10px `text` dots, one per role), then role cards (`surface-subtle`, 14px radius): period in mono, title, organization, up to two bullets. Newest first. Concise on purpose; the case studies carry detail. It lives on the About page, not on the landing page. On mobile the cards stack (`p-tl-grid`), the rail is hidden and the box padding is 20px.

### 6.11 Skills card
`p-card` with `// Group` label, rows of bold tool plus the project that used it in `text-muted`. A tool with no project tag does not belong. Groups: Backend, Vision and ML, Infra and deploy, Frontend (last on purpose), Hardware and edge, and a dashed "Learning (optional)" card for AWS. No bars, no percentages.

### 6.12 Terminal (contact card)
JSON response drawn as a contact card, beside "Let's talk about your system." Built only from page tokens: body `surface`, bars `surface-soft`, 1px `border`, 14px radius. Keys `text-muted`, strings `text`, punctuation and prompt `text-faint`, line numbers `border-strong`. No green, blue or amber syntax colors. Tab has a 2px `text` top border; status bar reads `200 OK` and `application/json`. Text is `code` (13px, line-height 1.8). Fields: name, role ("System Engineer"), focus, status, email, linkedin, github. Not a real terminal: no cursor, no typing animation.

### 6.13 Dark block
The one dark surface per page. Role and scope card on case studies (16px radius, 24px padding, rows of label and amber/real value) and the closing CTA band on list pages (20px radius, 36px padding, `heading-2-sm`, "Want to talk through any of these?", two buttons using the block button styles). Never place a `surface` card inside a block. On mobile the CTA band uses 24px padding and a 24px heading; the scope card does not change.

### 6.14 Data table (case studies)
Wrapper `p-table-wrap` (`surface`, 16px radius, 28px padding) with a mono caption ("Key decisions", "Results"). Header cells mono 12px/500, `text-muted`, 1px `text` underline (the only high-contrast rule on the page). Rows divided by 1px `border`. Columns: Decision, Alternative, Why, Tradeoff accepted. The last column is always the tradeoff. Wide tables scroll inside the wrapper (min width 680px). On mobile Key decisions becomes stacked cards (6.19) and Results keeps a scrolling table with the condition inside the Value cell (6.20); wrapper padding is 20px.

### 6.15 Architecture flow
Boxes with 1px `border-featured`, 10px radius, 14px padding, bold name plus `text-muted` line, joined by `→` in `text-faint` (decorative, `aria-hidden`). Five boxes at most. At 640px and below the boxes stack in one column and the arrows become ↓ (CSS swaps the character; the arrow stays `aria-hidden`). Sits inside the `p-table-wrap` shell.

### 6.16 Footer
Top rule 1px `border`, 24px padding-top. Left: `abyan.` bold plus "Copyright 2026 Abyan Raditya Raka Pasha. Real links only." in `body-sm` `text-muted`. Right: three mono links (GitHub, LinkedIn, Email; on inner pages "Back to home" replaces one). Do not publish a footer link that goes nowhere. On mobile it wraps: the note first, then the links. No rule change.

### 6.17 Legend (wireframe only)
Explains the two draft markers: dashed swatch = asset still missing, amber swatch = needs author input. Remove it from the published site. If any dashed slot or amber chip is still visible, the page is not done.

### 6.18 Mobile nav
Shown at 640px and below, in place of the link row. Wordmark on the left, a 44px round button on the right (`radius-pill`, 1px `border-strong`, `surface-soft` fill, three 16 by 2px bars in `text`; an X when open, no animation). The panel drops under the bar, full width, 8px gap, `surface`, 1px `border`, `radius-card`, padding 8px, rows 2px apart. Rows use the `nav` style at about 44px tall; the current page is a `surface-soft` pill with a 1px `border-strong`; CV is a full-width `action` pill with 6px above it. It overlays the page and does not push content. Same four links and CV as desktop. It is `<details>` and `<summary>`, no JavaScript. Limits: it does not close on an outside click or after a link tap on a single-page app. Add a few lines of script only if needed, and keep the markup.

```html
<nav class="p-nav" aria-label="Main">
  <span class="p-wordmark">abyan<br>raditya<i>.</i></span>
  <span class="p-nav-links"><!-- desktop links from 6.1 --></span>
  <details class="p-mnav">
    <summary aria-label="Menu"><span class="p-mbar"></span><span class="p-mbar"></span><span class="p-mbar"></span></summary>
    <div class="p-mpanel">
      <a class="p-mlink is-active" href="/">Home</a>
      <a class="p-mlink" href="/about">About</a>
      <a class="p-mlink" href="/projects">Projects</a>
      <a class="p-mlink" href="#contact">Contact</a>
      <a class="p-mlink p-mlink--cv" href="/cv.pdf">CV</a>
    </div>
  </details>
</nav>
```

### 6.19 Decision cards (Key decisions on mobile)
One card per decision, shown at 640px and below. The table is hidden at the same time. Card: `surface-subtle`, 1px `border`, `radius-inner`, padding 16px, 12px between rows. The decision is the title (16px, 600). Each other column becomes a row: a mono 11px label (0.08em, uppercase, `text-muted`) over a 15px value. Alternative and Why values are `text-muted`; the tradeoff stays in `text`, or an amber chip while unwritten. Render the table and the cards inside the same `p-table-wrap`; CSS shows one.

```html
<section class="p-table-wrap">
  <h2>Key decisions</h2>
  <table class="p-table p-table--decisions" style="min-width:680px"> ... </table>
  <div class="p-decisions">
    <div class="p-decision">
      <div class="p-decision-title">Affine transform first, homography fallback when affine fails</div>
      <div class="p-decision-row"><span class="p-decision-label">Alternative</span><div class="p-decision-value is-muted">Always homography, or global optimization</div></div>
      <div class="p-decision-row"><span class="p-decision-label">Why</span><div class="p-decision-value is-muted">Fast, stable computation for constant camera angle changes</div></div>
      <div class="p-decision-row"><span class="p-decision-label">Tradeoff accepted</span><div class="p-decision-value"><span class="p-amber p-amber--sm">[WHAT ACCURACY IS GIVEN UP]</span></div></div>
    </div>
  </div>
</section>
```

### 6.20 Results table (mobile form)
Above 640px: four columns, Metric, Value, How it was measured, Comparison. At 640px and below the "How it was measured" column is hidden and its content shows inside the Value cell: value chip, a mono 11px `Measured on` label (`p-cond-label`), then the condition chip, 6px apart. The Value header reads "Value and condition". Widths: Metric 130px, Value at least 190px, table minimum 520px. Comparison sits past the right edge and scrolls in. A hint line, `Swipe for comparison →` (`p-swipe-hint`, mono 11px, `text-muted`), shows above the table on mobile only. The scroll belongs to the inner `p-scroll` div so the title and hint stay still. The condition is in the markup twice; keep both in sync. A value without its condition is not a result.

```html
<section class="p-table-wrap">
  <h2>Results</h2>
  <span class="p-swipe-hint">Swipe for comparison →</span>
  <div class="p-scroll">
    <table class="p-table p-table--results" style="min-width:640px">
      <thead><tr>
        <th scope="col">Metric</th>
        <th scope="col"><span class="p-hd-desktop">Value</span><span class="p-hd-mobile">Value and condition</span></th>
        <th scope="col" class="p-col-measured">How it was measured</th>
        <th scope="col">Comparison</th>
      </tr></thead>
      <tbody><tr>
        <td>Stitch time per frame</td>
        <td><div class="p-result-cell">
          <span class="p-amber p-amber--sm">[VALUE]</span>
          <span class="p-cond-inline"><span class="p-cond-label">Measured on</span><span class="p-amber p-amber--sm">[DEVICE, RESOLUTION]</span></span>
        </div></td>
        <td class="p-col-measured"><span class="p-amber p-amber--sm">[DEVICE, RESOLUTION]</span></td>
        <td class="is-muted">Optional</td>
      </tr></tbody>
    </table>
  </div>
</section>
```

## 7. Pages

Order of sections as designed. Page container, nav and footer are shared.

**Landing**: Nav, Hero, three Focus cards, Featured Projects (featured card, two stacked cards, a wide card, a dashed in-progress row), Skills ("The Architecture", grouped, project-tagged), Contact ("Let's talk about your system." beside the Terminal), Footer. About is its own page, not a landing section.

**About**: Nav, H1 "About Abyan" (`heading-1-md`) with three short paragraphs (`lead`) beside a 4:5 portrait slot, Experience timeline, Education and Research cards, a closing CTA ("Want to talk it through?", 28px heading), Footer. Three paragraphs maximum, in Abyan's own voice.

**Projects**: Nav, H1 "Systems I've built" (`heading-1`, 56px), filter chips (All, Backend, Real-time, Vision, Hardware, Web, In progress), grid of project cards, dark CTA band, Footer. Filters are static in the wireframe; implement as filtering by the card's tag.

**Project case study**: Nav, "← All projects" link, header card (tags, year, `heading-1-sm` title, summary), Role and scope dark block next to a Stack card, Architecture flow, Key decisions table, results and the rest of the case-study framework, Footer. The section order and rules for case studies live in `case-study-framework.md` in the same project. This file defines how it looks, not what it must say.

### 7.1 Mobile page notes

Same sections in the same order, in one column. A two-column row stacks with its first item on top: About text above the portrait, Contact text above the terminal, Role and scope above Stack on case studies. The hamburger replaces the link row on every page. The three focus cards stack. The Projects filter chips wrap onto several rows. The About experience cards stack and the rail is hidden.

### 7.2 Final wireframe boards (Page 3 of the canvas)

Light and dark, same names in both:
- Desktop, 1280px wide: Landing (3052px tall), About (1727), Projects (2245), Project case study (3425).
- Mobile, 375px wide: Landing (5912), About (3370), Projects (4545), Project case study (6390), and Landing with the menu open (760, cropped to the header and menu).

These are wireframes with placeholder content. Amber chips and dashed slots mean the content is not ready.

## 8. Content rules

- First person, plain and direct. Say what was measured, not what sounds impressive.
- No em dashes anywhere. Use a comma, a period or "and".
- Headings in sentence case. Buttons are short title-case phrases ("Get in Touch", "Download CV").
- A result is stated only with its condition (device, input). If it cannot be proven, show an amber chip, not a number.
- No emoji, no exclamation marks, no AI-sounding phrasing in public text (READMEs, portfolio write-ups).
- Call the section "Projects", not "Work". Do not mention AWS or Docker as skills unless used; AWS may appear only as labeled learning.
- Patent-sensitive and NDA work (Tail-Sitter GCS, the AUV research) stays high level.

## 9. Open content (amber in the wireframes)

Periods, roles and years per project and job, key results with conditions, email and profile URLs, availability date, portrait, tools per project, hero and About copy (drafts), what is actually built in the in-progress projects. These need Abyan's input. Do not fill them with plausible guesses.

## 10. Do and do not

- Do use tokens for every color, radius and spacing value. Do not introduce a new hex.
- Do keep light and dark token names identical. Do not add theme-specific component CSS beyond token values.
- Do use one primary button per view. Do not add icons, shadows, gradients, hover scale, or animation.
- Do keep dashed slots until a real asset exists. Do not leave a blank gray box without a label.
- Do not use `text-faint`, `border`, or `border-strong` as the only carrier of meaning.
- Do not recolor the terminal with syntax colors.
- Do keep the breakpoint at 640px. Do not add another without asking.
- Do not shrink body text or mono labels on mobile, and do not hide the navigation; use the hamburger.
- Do render the nav, decisions and results in both forms and let CSS pick one. Do not build separate mobile pages.

## 11. Component CSS (paste after the token block)

Loads after the variables in section 3.1. Class names use the `p-` prefix. The last two blocks are the mobile rules (`@media (max-width: 640px)`) and a preview-only copy of the same rules under `.p-phone`. A production page can drop the `.p-phone` block and the `.p-phone` and `.p-phone-cap` rules.

```css

500&family=Inter:wght@400;500;600;700&display=swap");

/* Portfolio design system: component styles. Every value reads from tokens.css. */
body{margin:0}
.p-pane{background:var(--bg);color:var(--text);font-family:var(--font-sans);font-size:16px;line-height:1.55;padding:24px;box-sizing:border-box}
.p-pane *{box-sizing:border-box}
.p-pair{display:grid;grid-template-columns:1fr 1fr}
.p-pair--stack{grid-template-columns:1fr}
.p-theme{font-family:var(--font-mono);font-size:11px;letter-spacing:.12em;text-transform:uppercase;color:var(--text-muted);margin:0 0 16px}
.p-col{display:flex;flex-direction:column;gap:20px}
.p-row{display:flex;flex-wrap:wrap;gap:12px;align-items:center}
.p-mono{font-family:var(--font-mono)}

/* Nav */
.p-nav{display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:8px;border-bottom:1px solid var(--border);padding:12px 0 16px}
.p-wordmark{font-weight:700;font-size:15px;line-height:1;letter-spacing:-.02em;color:var(--text)}
.p-wordmark i{font-style:normal;color:var(--text-muted)}
.p-nav-links{display:flex;flex-wrap:wrap;align-items:center;gap:2px}
.p-nav-link{font-family:var(--font-mono);font-size:12px;letter-spacing:.14em;text-transform:uppercase;padding:9px 16px;border-radius:999px;border:1px solid transparent;color:var(--text-muted);text-decoration:none}
.p-nav-link.is-active{border-color:var(--border-strong);background:var(--surface-soft);color:var(--text)}
.p-nav-link--cv{background:var(--action);color:var(--on-action);margin-left:6px}

/* Buttons */
.p-btn{display:inline-block;font-family:var(--font-sans);font-size:15px;font-weight:500;line-height:1.55;padding:12px 24px;border-radius:999px;border:1px solid transparent;text-decoration:none;cursor:pointer}
.p-btn--primary{background:var(--action);color:var(--on-action)}
.p-btn--secondary{background:var(--surface);color:var(--text);border-color:var(--border-strong)}
.p-btn--on-block{background:var(--block-button);color:var(--on-block-button)}
.p-btn--on-block-outline{background:transparent;color:var(--on-block);border-color:var(--on-block)}
.p-btn:focus-visible,.p-nav-link:focus-visible,.p-chip-filter:focus-visible{outline:2px solid var(--text);outline-offset:2px}
.p-link-detail{font-family:var(--font-mono);font-size:12px;letter-spacing:.12em;text-transform:uppercase;color:var(--text)}

/* Chips and labels */
.p-chip{display:inline-block;font-family:var(--font-mono);font-size:11px;letter-spacing:.1em;text-transform:uppercase;padding:3px 10px;border-radius:999px;background:var(--surface-soft);border:1px solid var(--border);color:var(--text)}
.p-chip--tag{font-size:12px;letter-spacing:.06em;padding:2px 10px;border:0}
.p-chip-filter{display:inline-block;text-decoration:none;font-family:var(--font-mono);font-size:12px;letter-spacing:.1em;text-transform:uppercase;padding:9px 18px;border-radius:999px;background:var(--surface);border:1px solid var(--border);color:var(--text-muted)}
.p-chip-filter.is-active{background:var(--action);border-color:var(--action);color:var(--on-action)}
.p-amber{display:inline-block;font-family:var(--font-mono);font-size:12px;line-height:18px;padding:2px 8px;border-radius:6px;background:var(--amber-bg);border:1px solid var(--amber-border);color:var(--amber-text)}
.p-amber--sm{font-size:11px;line-height:16px;padding:1px 7px;border-radius:5px}
.p-avail{display:inline-flex;flex-wrap:wrap;align-items:center;justify-content:center;gap:8px;padding:6px 14px;border-radius:999px;border:1px solid var(--border);background:var(--surface);font-family:var(--font-mono);font-size:11px;letter-spacing:.16em;text-transform:uppercase;color:var(--text-soft)}
.p-dot{width:6px;height:6px;border-radius:50%;background:var(--success);display:inline-block}
.p-label{font-family:var(--font-mono);font-size:12px;letter-spacing:.16em;text-transform:uppercase;color:var(--text-muted)}
.p-label--sm{letter-spacing:.08em}

/* Section header */
.p-sec-head{display:flex;flex-wrap:wrap;align-items:baseline;justify-content:space-between;gap:12px}
.p-sec-head h2{margin:6px 0 0;font-size:32px;line-height:1.15;font-weight:600;letter-spacing:-.01em;color:var(--text)}
.p-sec-aside{font-family:var(--font-mono);font-size:12px;color:var(--text-muted)}

/* Hero */
.p-hero{position:relative;overflow:hidden;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;gap:22px;padding:72px 24px;min-height:560px}
.p-hero svg{position:absolute;inset:0;width:100%;height:100%;pointer-events:none}
.p-hero>*:not(svg){position:relative}
.p-hero h1{margin:0;font-size:76px;line-height:1.02;font-weight:600;letter-spacing:-.035em}
.p-hero .p-subline{margin:0;font-size:22px;line-height:1.35;color:var(--text-soft);max-width:720px}
.p-hero .p-intro{margin:0;font-size:16px;line-height:1.6;color:var(--text-muted);max-width:620px}

/* Cards */
.p-card{background:var(--surface);border:1px solid var(--border);border-radius:16px;padding:24px;display:flex;flex-direction:column;gap:8px;text-decoration:none;color:var(--text)}
.p-card--wide{padding:28px;gap:14px}
.p-card--featured{border-color:var(--border-featured);padding:28px;gap:14px}
.p-card--draft{background:var(--surface-subtle);border:1px dashed var(--border-strong);padding:22px}
.p-card-title{font-size:18px;font-weight:700;line-height:1.3}
.p-card-title--lg{font-size:20px;line-height:1.25;letter-spacing:-.01em}
.p-card-title--xl{font-size:26px;line-height:1.2}
.p-card-text{color:var(--text-muted);font-size:15px}
.p-card-text--soft{color:var(--text-soft)}
.p-card-head{display:flex;flex-wrap:wrap;gap:8px;align-items:center;justify-content:space-between}
.p-grid-3{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:20px}
.p-grid-projects{display:grid;grid-template-columns:repeat(auto-fill,minmax(320px,1fr));gap:20px}

/* Project card (grid) */
.p-pcard{background:var(--surface);border:1px solid var(--border);border-radius:20px;padding:12px 12px 20px;display:flex;flex-direction:column;gap:14px;color:var(--text);text-decoration:none;min-width:0}
.p-pcard--draft{background:var(--surface-subtle);border-style:dashed;border-color:var(--border-strong)}
.p-pcard-body{padding:0 8px;display:flex;flex-direction:column;gap:10px;flex:1}
.p-pcard-body .p-meta{font-size:13px;color:var(--text-muted);line-height:1.5}
.p-pcard-body .p-desc{font-size:15px;color:var(--text-soft);line-height:1.55;flex:1}

/* Placeholder */
.p-slot{height:200px;background:var(--surface-soft);border:2px dashed var(--border-strong);border-radius:14px;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;gap:4px;color:var(--text-muted);padding:12px}
.p-slot--feature{height:240px;border-radius:12px;gap:6px;padding:16px}
.p-slot--portrait{height:auto;aspect-ratio:4/5;border-radius:24px;background:var(--surface-subtle);gap:6px;padding:16px;max-width:360px}
.p-slot b{font-size:15px;color:var(--text)}
.p-slot span{font-size:13px}
.p-slot .p-label{font-size:11px;letter-spacing:.12em}

/* Experience timeline */
.p-section-box{border:1px solid var(--border);border-radius:24px;padding:32px;background:var(--surface-deep);display:flex;flex-direction:column;gap:20px}
.p-section-box h2{margin:0;font-size:34px;line-height:1.15;font-weight:600;letter-spacing:-.02em}
.p-section-box p{margin:0;color:var(--text-soft);max-width:640px}
.p-rail{position:relative;display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:16px;margin-top:8px}
.p-rail::before{content:"";position:absolute;left:0;right:0;top:5px;height:1px;background:var(--border)}
.p-rail span{position:relative;display:flex;justify-content:center}
.p-rail i{width:10px;height:10px;border-radius:50%;background:var(--text);display:block}
.p-tl-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:16px}
.p-tl-card{border:1px solid var(--border);background:var(--surface-subtle);border-radius:14px;padding:18px;display:flex;flex-direction:column;gap:8px}
.p-tl-card .p-label{letter-spacing:.14em}
.p-tl-card b{font-size:18px;line-height:1.3}
.p-tl-card .p-org{font-size:14px;color:var(--text-muted)}
.p-tl-card ul{margin:6px 0 0;padding-left:18px;font-size:14px;color:var(--text-soft);line-height:1.5}
.p-tl-card li{margin:0 0 6px}

/* Skills */
.p-skill{font-size:15px}
.p-skill span{color:var(--text-muted)}

/* Terminal */
.p-term{background:var(--surface);color:var(--text);border-radius:14px;overflow:hidden;border:1px solid var(--border);max-width:520px}
.p-term-bar{display:flex;align-items:flex-end;justify-content:space-between;gap:8px;background:var(--surface-soft);padding:0 14px;border-bottom:1px solid var(--border)}
.p-term-tab{font-family:var(--font-mono);font-size:12px;color:var(--text);padding:10px 14px;background:var(--surface);border-top:2px solid var(--text)}
.p-term-verb{font-family:var(--font-mono);font-size:11px;letter-spacing:.12em;text-transform:uppercase;color:var(--text-faint);padding:10px 0}
.p-term-body{padding:18px 20px;font-family:var(--font-mono);font-size:13px;line-height:1.8;overflow-x:auto}
.p-term-body div{white-space:pre-wrap;word-break:break-word}
.p-ln{color:var(--border-strong);width:22px;display:inline-block;text-align:right;margin-right:16px;user-select:none}
.p-k{color:var(--text-muted)}.p-p{color:var(--text-faint)}.p-s{color:var(--text)}
.p-term-body a{color:var(--text);text-decoration:underline}
.p-term-status{display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:8px;background:var(--surface-soft);border-top:1px solid var(--border);padding:8px 16px;font-family:var(--font-mono);font-size:11px;letter-spacing:.08em;color:var(--text-muted)}
.p-term-status i{width:7px;height:7px;border-radius:50%;background:var(--text);display:inline-block;margin-right:8px}

/* Dark block (scope card, CTA band) */
.p-block{background:var(--block);border:1px solid var(--block-border);color:var(--on-block);border-radius:16px;padding:24px;display:flex;flex-direction:column;gap:12px}
.p-block .p-label{color:var(--on-block-muted);letter-spacing:.08em;font-weight:500}
.p-block-row{display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:8px}
.p-block-row>span:first-child{color:var(--on-block-muted)}
.p-cta{background:var(--block);border:1px solid var(--block-border);color:var(--on-block);border-radius:20px;padding:36px;display:flex;flex-wrap:wrap;gap:20px;align-items:center;justify-content:space-between}
.p-cta h2{margin:0;font-size:30px;line-height:1.15;font-weight:600;letter-spacing:-.02em}

/* Table */
.p-table-wrap{background:var(--surface);border:1px solid var(--border);border-radius:16px;padding:28px;display:flex;flex-direction:column;gap:16px;overflow-x:auto}
.p-table-wrap h2{margin:0;font-family:var(--font-mono);font-size:12px;font-weight:500;letter-spacing:.08em;text-transform:uppercase;color:var(--text-muted)}
.p-table{width:100%;min-width:560px;border-collapse:collapse;font-size:15px;line-height:1.5}
.p-table th{text-align:left;padding:10px 16px 10px 0;font-family:var(--font-mono);font-size:12px;font-weight:500;letter-spacing:.06em;text-transform:uppercase;color:var(--text-muted);border-bottom:1px solid var(--text)}
.p-table td{padding:14px 16px 14px 0;vertical-align:top;border-bottom:1px solid var(--border)}
.p-table td.is-muted{color:var(--text-muted)}

/* Architecture flow */
.p-flow{display:flex;flex-wrap:wrap;gap:12px;align-items:stretch}
.p-flow-box{flex:1 1 150px;min-width:0;border:1px solid var(--text);border-radius:10px;padding:14px;font-size:14px;line-height:1.45}
.p-flow-box span{color:var(--text-muted)}
.p-flow-arrow{align-self:center;color:var(--text-faint);font-size:20px}

/* Footer */
.p-footer{display:flex;flex-wrap:wrap;gap:12px 24px;justify-content:space-between;align-items:center;border-top:1px solid var(--border);padding:24px 0 0}
.p-footer-note{font-size:14px;color:var(--text-muted)}
.p-footer-note b{color:var(--text)}
.p-footer-links{font-family:var(--font-mono);font-size:12px;letter-spacing:.14em;text-transform:uppercase;color:var(--text-muted);display:flex;gap:20px}

/* Legend */
.p-legend{display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:12px}
.p-legend-items{font-family:var(--font-mono);font-size:12px;color:var(--text-muted);display:flex;flex-wrap:wrap;align-items:center;gap:16px}
.p-legend-items span{display:inline-flex;align-items:center;gap:6px}
.p-swatch{width:20px;height:12px;border-radius:3px;display:inline-block}
.p-swatch--dashed{border:2px dashed var(--border-strong);background:var(--surface-subtle)}
.p-swatch--amber{border:1px solid var(--amber-border);background:var(--amber-bg)}

/* ===== Responsive: layout helpers and mobile-only components (always defined) ===== */
.p-container{max-width:var(--container,1160px);margin:0 auto;padding:0 var(--gutter,24px);box-sizing:border-box}
.p-split{display:flex;flex-wrap:wrap;gap:40px;align-items:center}
.p-split--top{align-items:flex-start}
.p-split>*{flex:1 1 400px;min-width:0}
.p-h1{margin:0;font-size:56px;line-height:1.04;font-weight:600;letter-spacing:-.035em}
.p-h1--md{font-size:48px;line-height:1.08;letter-spacing:-.03em}
.p-h1--sm{font-size:44px;line-height:1.08;letter-spacing:-.02em}
.p-h2-xl{margin:0;font-size:38px;line-height:1.12;font-weight:600;letter-spacing:-.02em}

/* Let grid panes shrink so wide tables scroll instead of widening the preview */
.p-pair>*{min-width:0}

/* Mobile nav: hidden above 640px, shown at 640px and below. Pure HTML: <details> + <summary>. */
.p-mnav{display:none}
.p-mnav summary{list-style:none;cursor:pointer;width:44px;height:44px;border-radius:999px;border:1px solid var(--border-strong);background:var(--surface-soft);display:flex;flex-direction:column;align-items:center;justify-content:center;gap:4px;outline:none}
.p-mnav summary::-webkit-details-marker{display:none}
.p-mnav summary:focus-visible{outline:2px solid var(--text);outline-offset:2px}
.p-mbar{display:block;width:16px;height:2px;border-radius:2px;background:var(--text);transition:none}
.p-mnav[open] .p-mbar:nth-child(1){transform:translateY(6px) rotate(45deg)}
.p-mnav[open] .p-mbar:nth-child(2){opacity:0}
.p-mnav[open] .p-mbar:nth-child(3){transform:translateY(-6px) rotate(-45deg)}
.p-mpanel{position:absolute;left:0;right:0;top:100%;margin-top:8px;z-index:5;background:var(--surface);border:1px solid var(--border);border-radius:16px;padding:8px;box-sizing:border-box;display:flex;flex-direction:column;gap:2px}
.p-mlink{display:block;font-family:var(--font-mono);font-size:12px;letter-spacing:.14em;text-transform:uppercase;padding:13px 16px;border:1px solid transparent;border-radius:999px;color:var(--text-muted);text-decoration:none}
.p-mlink.is-active{border-color:var(--border-strong);background:var(--surface-soft);color:var(--text)}
.p-mlink--cv{text-align:center;margin-top:6px;background:var(--action);color:var(--on-action)}
.p-mlink:focus-visible{outline:2px solid var(--text);outline-offset:2px}

/* Decision cards: the mobile form of the Key decisions table. Hidden above 640px. */
.p-decisions{display:none;flex-direction:column;gap:12px}
.p-decision{border:1px solid var(--border);background:var(--surface-subtle);border-radius:14px;padding:16px;display:flex;flex-direction:column;gap:12px}
.p-decision-title{font-size:16px;line-height:1.4;font-weight:600;color:var(--text)}
.p-decision-row{display:flex;flex-direction:column;gap:4px}
.p-decision-label{font-family:var(--font-mono);font-size:11px;letter-spacing:.08em;text-transform:uppercase;color:var(--text-muted)}
.p-decision-value{font-size:15px;line-height:1.5;color:var(--text)}
.p-decision-value.is-muted{color:var(--text-muted)}

/* Results table: Value cell carries the measurement condition on mobile. */
.p-swipe-hint{display:none;font-family:var(--font-mono);font-size:11px;letter-spacing:.06em;color:var(--text-muted)}
.p-result-cell{display:flex;flex-direction:column;gap:6px;align-items:flex-start}
.p-cond-inline{display:none;flex-direction:column;gap:6px;align-items:flex-start}
.p-cond-label{font-family:var(--font-mono);font-size:11px;letter-spacing:.08em;text-transform:uppercase;color:var(--text-muted)}
.p-hd-mobile{display:none}

.p-scroll{overflow-x:auto}

/* Preview frame only. Never use in production pages. */
.p-phone{position:relative;width:375px;max-width:100%;margin:0 auto;box-sizing:border-box;background:var(--bg);border:1px solid var(--border-strong);border-radius:16px;padding:0 16px 20px;overflow:hidden}
.p-phone *{box-sizing:border-box}
.p-phone-cap{font-family:var(--font-mono);font-size:11px;letter-spacing:.12em;text-transform:uppercase;color:var(--text-muted);margin:0 0 10px;text-align:center}

/* Mobile rules. One breakpoint: 640px (token bp-mobile). Same rules apply inside .p-phone so previews do not depend on the viewport. */
@media (max-width:640px){
  .p-container{padding:0 16px}
  .p-hero{min-height:0;padding:48px 0}
  .p-hero h1{font-size:44px}
  .p-hero .p-subline{font-size:18px}
  .p-h1{font-size:36px}
  .p-h1--md{font-size:34px}
  .p-h1--sm{font-size:30px}
  .p-h2-xl{font-size:28px}
  .p-sec-head h2{font-size:26px}
  .p-section-box h2{font-size:26px}
  .p-cta h2{font-size:24px}
  .p-card-title--xl{font-size:22px}
  .p-section-box{padding:20px}
  .p-card--wide,.p-card--featured{padding:20px}
  .p-cta{padding:24px}
  .p-table-wrap{padding:20px}
  .p-split{gap:24px}
  .p-grid-3{grid-template-columns:1fr}
  .p-grid-projects{grid-template-columns:1fr}
  .p-rail{display:none}
  .p-tl-grid{grid-template-columns:1fr}
  .p-nav{position:relative;flex-wrap:nowrap}
  .p-nav-links{display:none}
  .p-mnav{display:block}
  .p-flow{flex-direction:column;flex-wrap:nowrap}
  .p-flow-box{flex:0 0 auto}
  .p-flow-arrow{font-size:0;line-height:1;text-align:center}
  .p-flow-arrow::after{content:"\2193";font-size:20px}
  .p-table--decisions{display:none}
  .p-decisions{display:flex}
  .p-table--results{min-width:520px}
  .p-table--results th:first-child,.p-table--results td:first-child{width:130px;min-width:130px}
  .p-table--results th:nth-child(2),.p-table--results td:nth-child(2){min-width:190px}
  .p-table--results .p-col-measured{display:none}
  .p-table--results .p-hd-desktop{display:none}
  .p-table--results .p-hd-mobile{display:inline}
  .p-table--results .p-cond-inline{display:flex}
  .p-swipe-hint{display:block}
}

/* Same mobile rules, forced on inside the preview frame */
.p-phone .p-container{padding:0 16px}
.p-phone .p-hero{min-height:0;padding:48px 0}
.p-phone .p-hero h1{font-size:44px}
.p-phone .p-hero .p-subline{font-size:18px}
.p-phone .p-h1{font-size:36px}
.p-phone .p-h1--md{font-size:34px}
.p-phone .p-h1--sm{font-size:30px}
.p-phone .p-h2-xl{font-size:28px}
.p-phone .p-sec-head h2{font-size:26px}
.p-phone .p-section-box h2{font-size:26px}
.p-phone .p-cta h2{font-size:24px}
.p-phone .p-card-title--xl{font-size:22px}
.p-phone .p-section-box{padding:20px}
.p-phone .p-card--wide,.p-phone .p-card--featured{padding:20px}
.p-phone .p-cta{padding:24px}
.p-phone .p-table-wrap{padding:20px}
.p-phone .p-split{gap:24px}
.p-phone .p-grid-3{grid-template-columns:1fr}
.p-phone .p-grid-projects{grid-template-columns:1fr}
.p-phone .p-rail{display:none}
.p-phone .p-tl-grid{grid-template-columns:1fr}
.p-phone .p-nav{position:relative;flex-wrap:nowrap}
.p-phone .p-nav-links{display:none}
.p-phone .p-mnav{display:block}
.p-phone .p-flow{flex-direction:column;flex-wrap:nowrap}
.p-phone .p-flow-box{flex:0 0 auto}
.p-phone .p-flow-arrow{font-size:0;line-height:1;text-align:center}
.p-phone .p-flow-arrow::after{content:"\2193";font-size:20px}
.p-phone .p-table--decisions{display:none}
.p-phone .p-decisions{display:flex}
.p-phone .p-table--results{min-width:520px}
.p-phone .p-table--results th:first-child,.p-phone .p-table--results td:first-child{width:130px;min-width:130px}
.p-phone .p-table--results th:nth-child(2),.p-phone .p-table--results td:nth-child(2){min-width:190px}
.p-phone .p-table--results .p-col-measured{display:none}
.p-phone .p-table--results .p-hd-desktop{display:none}
.p-phone .p-table--results .p-hd-mobile{display:inline}
.p-phone .p-table--results .p-cond-inline{display:flex}
.p-phone .p-swipe-hint{display:block}
```

## 12. Not covered (decide before building)

- Breakpoints other than 640px. Tablet widths (641px to about 900px) rely on wrapping and were not designed or reviewed. Landscape phones were not considered.
- Hamburger behavior beyond the markup: closing on an outside click or after a link tap, Escape to close, a focus trap, any open or close animation. `<details>` gives the basic version only.
- Touch targets: filter chips (about 37px tall) and footer links (text only) are under 44px on mobile. Kept as designed.
- Terminal on mobile: long JSON lines wrap and the wrapped part returns to the left edge, under the line numbers. It reads fine but is not tidy. Options are a hanging indent or a horizontal scroll. Not decided.
- The About closing CTA heading is 28px in the wireframe, while `heading-2-sm` (the Projects CTA band) is 30px. On mobile both are 24px. Decide whether to unify them on desktop.
- Hover and active states beyond color change; the one global rule in the wireframes is links soften to `text-muted` on hover.
- Form elements, toasts, modals, pagination: the design has none.
- Logo or favicon: none supplied. The wordmark is set in type.
- A concise Experience list on the landing page was discussed but is not in the current wireframe.
- Image treatment for real project covers (aspect ratio, cropping) beyond the 200px and 240px slot heights.
