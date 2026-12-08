# Penston Studio — Claude Notes

## Project Overview

Static HTML/CSS website for [penston.studio](https://penston.studio), the personal site and portfolio of George Penston. No build tools, frameworks, or package managers — just plain HTML, CSS, and one vanilla JS file.

## Structure

```
/
├── index.html              # Studio homepage (portfolio/about)
├── markedly/
│   └── index.html          # Markedly app landing page
├── pour-over/
│   └── index.html          # Pour Over for Raindrop landing page
├── assets/
│   ├── style.css           # Shared styles for all pages (palette, type, shape rules ported from gpenston.com 2026-10-29)
│   ├── site.js             # Mode toggle, click sound, smooth anchors
│   │                        # (theme-color values here and in each page <head> must match --bg-primary)
│   ├── reveal.js           # Scroll-reveal runtime — identical copy in gpenston-portfolio
│   └── ...                 # Favicons, app icons, product screenshots
├── docs/
│   └── design-system.md    # Full design system reference — read this first
├── scripts/                # Tooling; .vercelignore'd, not deployed
│   ├── og-card.html        # 1200×630 share-card template
│   ├── generate-og-cards.mjs
│   └── test-motion.mjs     # Reveal/entrance/view-transition checks, both sites
├── robots.txt
└── sitemap.xml
```

**This repo is public.** Internal plans, briefs and exploration mocks live in the private gpenston-portfolio repo under `docs/penston-studio/` (moved there 2026-12-03, including the studio's `next-session-plan.md`). Don't add plans, notes or personal details here.

## SEO and machine-readable bits

- **Sitemap:** `sitemap.xml` lists every indexable page by hand. **Add a new product page here when you create it** (Pour Over was missing until 2026-10-30). `/notes/` is deliberately left out and carries `noindex, nofollow`; `robots.txt` does not `Disallow` it, because a crawler blocked by robots.txt never sees the noindex.
- **Structured data:** JSON-LD in each page's `<head>`. Home has `Person` (shared `@id` with gpenston.com) + `WebSite`; Markedly and Pour Over each have a `SoftwareApplication` + `BreadcrumbList`. Keep names, descriptions and prices in step with the visible copy.
- **`llms.txt`:** hand-written map of the site at the root. Update it when a project is added.
- **`404.html`:** branded not-found page (Vercel serves it for any unknown path), so it uses absolute `/assets/...` paths and carries `noindex`.
- **Icons:** every page links the SVG favicon, 32px and 16px PNGs and an apple-touch-icon; `vercel.json` rewrites `/favicon.ico` to the 32px PNG for crawlers that ask for it directly.

## Share Cards (Open Graph)

Every page previews with a real 1200×630 bureau card in `assets/og-*.png`: `og-studio`, `og-markedly`, `og-pour-over`, and `og-notes` (shared by both notes pages). Before Aug 2026 every page pointed `og:image` at a 200×200 favicon with `twitter:card: summary`, so sharing a link produced a tiny icon or nothing — while gpenston.com, which generates a proper card, previewed fine.

Regenerate with `node scripts/generate-og-cards.mjs` after changing a card's wording or adding a page, then commit the PNGs. Cards carry explicit `og:image:width`/`height` and `twitter:card: summary_large_image` — a 1200×630 image in a `summary` slot just gets cropped back to a square.

**Two constraints worth not undoing:**

- **No `package.json`.** Playwright is borrowed from a sibling checkout (`../gpenston-portfolio/node_modules`, override with `PLAYWRIGHT_FROM`). Adding a `package.json` here would make Vercel stop treating this as static files and start looking for a build.
- **The template copies the palette rather than linking `style.css`.** It renders from `file://` where the site's relative paths don't resolve, and a share card should be frozen anyway — every platform that scrapes it caches it, so it must not silently change when the site's CSS does. If the dark palette moves, update `scripts/og-card.html` by hand and re-render. The cards carry no kicker, chapter numeral or D-DIN since 2026-10-29. With no `package.json` here, point the generator at any Playwright install with `PLAYWRIGHT_FROM=$(npm root -g)`.

## Markedly Page Section Order

`markedly/index.html` sections, in order: Why Markdown, What it does, Supported formats, Works with, Privacy, Tips and FAQ, Support. **Sections are no longer numbered** (the `data-num` / `01–07` scheme and its "keep contiguous" rule were removed 2026-10-29), so adding or removing one needs no renumbering. Anchors (`#privacy`, `#faq`, `#support`) are linked from the top nav (`.page-util-links`), so update both together. Each section is `<section class="section-block">` with an `h2.section-label`. The Tips and FAQ section reuses the existing `.privacy-content` (`h3`/`p`) pattern rather than a new component; there's no dedicated FAQ/accordion CSS.

**Keep "Supported formats" in sync with the app.** The format-tag grid must match what Markedly's app actually supports — it previously advertised `XLS` after that format was dropped in the app (v1.1), which meant the site promised something that would fail. When Markedly's own format support changes (see the Markedly repo's `CLAUDE.md`/`ROADMAP.md`), check this grid too.

## Style & Design Tokens

Defined in `assets/style.css`. Default mode is **dark**. See `docs/design-system.md` for the full token reference. Key values:

- **Accent**: `#eb5a00` in both modes (fills, rings, icons). Small orange *text* uses `--accent-text`: rust `#b23f00` (hover `#963500`) in light, the accent itself in dark. Never `--accent` for body-sized text in light (3.50:1).
- **Cool teal**: `--accent-cool` `#7aa9a3` in both modes for fills and graphics; teal *text* (the headline `<em>`, the OCR chip) uses `--accent-cool-text`: `#20716d` (hover `#045e5a`) in light, `#759d98` (hover `#95b8b3`) in dark (tuned 2026-12-03 at George's ask: more vibrant in light, a step softer in dark; was `#3d6b68` / `#7aa9a3`). `--accent-hover` is a fill hover, `#d94f00` in both modes, never text. **Every color token now has the same value on gpenston.com** (2026-12-03: dark `--text-primary` `#ececec`, the teal text token added here, the portfolio's light `--accent-hover` and teal text moved to these values). Keep it that way.
- **Pour Over accent override**: amber `#f0a830` (dark); light is darkened to fill `#b87a00` / text `#8a5a00` / hover `#6e4500` to clear AA on white.
- **Backgrounds (dark)**: `#0a0a0a` primary · `#141414` secondary · `#1c1c1c` tertiary — neutral, no warm tint. Text `#ececec`.
- **Backgrounds (light)**: `#ffffff` primary · `#f6f6f5` secondary · `#ececea` tertiary — flat white. Both palettes ported from gpenston-portfolio 2026-10-29 (the greige and warm bone-on-black are gone). See `DESIGN.md` + `docs/design-system.md` §2.
- **Fonts (two families, ported from gpenston.com 2026-10-31)**: Archivo — headings at width 115 and tiny labels at width 88 (was 75 until 2026-11-02, matching gpenston.com; 1–3 word chips and file types, uppercase, 600, 0.09em); Hanken Grotesk — body, nav, buttons, footer, sentence case. **The rule (2026-11-01): Archivo is the display face, short and big and few: h1s, the hero lockup, short section headings (`.section-label`: Projects, Tips and FAQ, Privacy policy), short poster statements (8 words or fewer: `.big-h2`, closing CTA), the wordmark and product names. Everything h3 and below, and anything sentence-length, is Hanken via `--font-heading`** (project names, feature and callout headings, FAQ questions, privacy sub-headings, citations). The pullquote is Hanken 600. **Metadata sizes: 14px for dates and secondary lines, 13px for labels and chips, and 13px is the floor** (`npm run audit:type -- --serve ../penston-studio --pages /,...` in the portfolio repo checks it; the studio's sitemap lists only three pages, so pass `--pages`). The home hero leads with "Penston Studio" (h1) and a small "George Penston" byline, and the home bar carries no wordmark: since 2026-12-08 it shows the GP mark and the product switcher from first paint, like gpenston.com's bar (see `docs/design-system.md` §5). Archivo's width is `font-stretch`, set once on `<html>` and overridden by labels (`--display-stretch`, `--label-stretch`). Martian Mono is gone; `--mono` is a system stack for real code only. **D-DIN Condensed was removed 2026-10-29** along with the numerals it styled. The OG cards (`scripts/og-card.html`) use Archivo 800 at width 115.
- **Shape**: radius tiers 4px (content and media) / 8px (controls: nav links, toggle, chips) / full (pills). Navigation is 8px rects, actions are pills. Two button tiers only: solid ink primary, hairline tertiary. **Button labels start with a verb** ("View full portfolio", "View on GitHub", "Fork and set up"). Image edges are an inset `--image-outline`, not a border.
- **Joining words (2026-11-02, revised 2026-11-08 to match gpenston.com):** "and" is the default in anything a parser, screen reader or search snippet reads as data (alt text, meta text, JSON-LD, `llms.txt`, running prose). **On screen, a short display string shows `+` where the data says "and"**, written by hand in this static HTML: `Tips <span aria-hidden="true">+</span><span class="sr-only"> and</span> FAQ`, so screen readers still hear "and" and a copy of the HTML source stays readable. Used now on the Markedly "Tips + FAQ" `h2`, the "Drag + drop" and "Shortcuts + Services" `h3`s, and the "Drag + drop" plate caption (its `alt` stays "Drag and drop"). Leave "and" as "and" in verb pairs ("Fork and go", "Fork and set up", "Small and considered"), comma lists, and prose. `&` only inside a proper name or a quoted UI label ("Privacy & Security" is the macOS pane's own name). No slash joining two skills or features. `.sr-only` in `assets/style.css` carries the hidden text.
- **Removed 2026-10-29, don't reintroduce:** eyebrows/kickers, section numbering, chapter numerals, plate/figure numbers, the drawn section rule, hairline dividers, and arrows on internal buttons. (A button that leaves the site, "View full portfolio", carries the up-right arrow: `.pill-btn-out`, trailing padding 14px, `aria-label` says it opens in a new tab.)
- Icons are inline SVG from [Remixicon](https://remixicon.com/) (paths on its 24px grid), wrapped in `<i class="ri-icon ..." aria-hidden="true">` so size still comes from `font-size` and colour from `currentColor`. **No icon font and no CDN** (2026-11-01: the font's stylesheet blocked first paint and shipped 175 KB for about twenty glyphs). To add one, copy its `<path>` from the `remixicon` npm package.
- **Fonts are self-hosted** (`assets/fonts/`, latin subset, `@font-face` at the top of `style.css`, Archivo and Hanken preloaded in each page's `<head>`). No Google Fonts `@import`. `vercel.json` serves `/assets/fonts/*` as immutable for a year, so rename a font file if you replace it. Small app icons use 128px WebP (`*-icon-128.webp`); the 256px PNGs stay for large uses and structured data.
- **Product screenshots are WebP, lazy, and sized (2026-11-19).** Markedly shipped 9.6 MB and Pour Over 5.1 MB of PNG screenshots, and the Markedly page downloaded both the light and dark copy of every shot because `display:none` does not stop an `<img>` loading. Now: every screenshot in `markedly/` and `pour-over/` is a `.webp` (quality 84, `cwebp -q 84 -m 6 -sharp_yuv`) with `width`/`height` attributes (no layout shift), `loading="lazy"` and `decoding="async"`. **The lazy attribute is what keeps the hidden theme's copy from downloading**, so never drop it from a `shot-dark`/`shot-light` pair. The three small Markedly plates also carry a 700w variant (`*-700.webp`) with `srcset` and `sizes="(max-width: 600px) 100vw, 261px"`. Sizes: Markedly shots 1400 wide, Pour Over desktop shot 1600, Pour Over phone shots 540 (they show inside a 180px frame). The original PNGs stay in `assets/` as the source art but are not referenced; re-export from them with `cwebp` (add `-resize <w> 0` for a smaller width) and update the `width`/`height` if the aspect changes. Measure in WebKit by counting image responses per theme (expect only the active theme's shots): Markedly is now about 255 KB and Pour Over about 420 KB.

## Mode Toggle

A Dieter Rams-style I/O sliding switch. State is driven entirely by `[data-mode="dark"|"light"]` on `<html>`. Persisted in `localStorage['ps_mode']`; falls back to `prefers-color-scheme`. A synchronous inline script in `<head>` sets the attribute before paint to prevent FOUC.

## Content Guidelines

- Copy should be concise and confident — not marketing-fluffy
- Use curly/smart quotes (`'` `"`) not straight quotes
- Tone: professional but personal, maker-focused
- First-person maker voice only — never second-person marketing ("You'll love…")
- See `docs/design-system.md` §1 for full voice & tone guidance

## Deployment

Hosted at `penston.studio` via **Vercel** (migrated from GitHub Pages, June 2026). Deploy from `main` branch — Vercel auto-deploys on push, preview URLs on every branch. `vercel.json` at root sets `cleanUrls` and `trailingSlash: true` to preserve directory-style URLs (`/markedly/`, `/pour-over/`). `www.penston.studio` 308-redirects to the bare apex via Vercel domain config.

## Git Workflow

- Feature branches: `claude/<description>-<sessionId>`
- Push to branch, open PR, merge to `main` to deploy

## Sister Site

**gpenston-portfolio** (gpenston.com, `~/Projects/gpenston-portfolio`, github.com/gpenston/gpenston-portfolio) is the sibling portfolio site — **Next.js 16 + React 19 + Tailwind v4**, no animation library (not Framer/HTML). Design rules now flow from the portfolio's 2026-10-29 de-slop pass, which this site adopted the same week: its `CLAUDE.md` sections (Design Tokens, Fonts, Shape system, Interaction feel, Line-height by role, Text wrapping) are the reference, and `app/globals.css` is the implementation. This repo's `DESIGN.md` + `docs/design-system.md` record the studio's version.

Shared DNA (keep in sync both ways): the flat-white and neutral near-black palettes, the orange (+ cool-teal) accents with a rust text shade in light, the 880px container, the two-family type system (Archivo headings and narrow labels, Hanken body and chrome), the radius tiers and button tiers, and no eyebrows/numbering/dividers. Sibling-distinct by design: content structure and per-site ornament (this site's worn graph-paper texture and atmosphere rays vs. the portfolio's dot-grid/registration-ticks), the Pour Over amber override, and the work-tile pull-back hover, which has no equivalent here because this site has no cover images. **When you change tokens, the type system, or a shared component here, mirror it in the portfolio and update both CLAUDE.md files the same session** — they've drifted before.

**Flowing back from the portfolio (2026-08-07).** Its editorial polish pass adopted two devices from here — `.section-label::after`'s growing hairline and `.big-h2`'s poster-scale statement type — so those were shared DNA in both directions until 2026-10-29, when the drawn rule and the numerals were removed from both. Two rules it established are worth applying here too if this site ever drifts the same way: **mono is chrome at 1–3 words, never phrases** (set a sentence in Martian Mono at 11px/0.1em+ and the page reads as a spec sheet), and **arrows belong only on a primary CTA, an external link, or a directional pager** — everywhere else a drawn underline on hover carries the affordance without the chrome.

**Shared DNA — page entrance + scroll-reveal (unified 2026-09-24).** Both sites run one runtime: `assets/reveal.js` here and `public/reveal.js` in the portfolio, **byte-identical, so edit both together**. Both also use the same CSS contract: `main` fades up 8px/360ms in pure CSS, `[data-reveal]` fades up 24px/600ms at 64px inside the viewport, and hidden states are gated on `html.js` and written as `:not([data-revealed])`. A 3s `<head>` failsafe shows everything if the runtime never arrives. Under reduced motion both sites keep the fades and drop the movement. The only page-navigation view transition here is on `.product-switcher`, which reproduces the portfolio's cross-fading active nav pill. Details are in `docs/design-system.md` §6. **After any change to it, run `node scripts/test-motion.mjs`** (checks both live sites in Chromium + WebKit, plus `reveal.js` parity; pass `--studio-url`/`--portfolio-url` for local servers).

**Deliberate divergence — mode-wipe duration.** This site stays at 680ms; the portfolio runs 540ms. Easing and direction are still identical, so they remain siblings.

**Why this site's mode wipe was always the faster one.** The portfolio's dropped ~92% of its frames on iOS Safari because its page texture applied `filter: url(...)` (feTurbulence + feDisplacementMap) to a fixed, full-viewport layer, which re-evaluates on every repaint. This site never had that problem because its worn graph-paper layer uses a **`mask-image` data URI** — rasterized once at decode, then just tiled. The portfolio has since been rebuilt the same way, baking its displacement inside the tiled SVG rather than filtering the layer.

Keep it that way here: **the texture effects belong inside the image, not in a CSS `filter` on the layer.** And measure this class of change in WebKit — it was invisible in desktop Chromium, where an earlier pass measured a clean 60fps and wrongly concluded there was nothing wrong.

**Cross-site theme handshake (2026-07-21):** outbound links between the two sites carry the active mode as a `?theme=dark|light` query param (set on click in `assets/site.js`'s `wire()`), and each site's FOUC-prevention `<head>` script reads/strips it on load before applying its own stored/OS-fallback logic. No shared cookie or backend — just the param on links that already existed. Full mechanism documented in `docs/design-system.md` §13; the portfolio's mirror-image implementation lives in `lib/cross-site-theme.ts` + `app/layout.tsx`.
