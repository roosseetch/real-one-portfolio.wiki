# Implement the "Classical" design across the portfolio site

## Context

`site/` renders a warm, rounded, system-font layout whose tokens come from
`profile/design.json` and whose content comes from the other `profile/*.json`
files. A different design has since been authored and approved in Claude Design
(project `92f6f447…`, design system **Classical**), and it is meant to become
the site's real appearance.

Classical is an editorial, book-like system: Cormorant Garamond display headings
over Lora body text, justified prose, hairline rules, gold applied as *stroke*
rather than fill, and photographs matted as tipped-in plates. It is a different
page from the one that exists now — not a re-skin. The design project's own
`CLAUDE.md` records each section as locked by decision (turns 6–14).

The goal is to build that design across all three pages while keeping the two
properties the codebase was built around: **content comes from the profile
files**, and **images and brand art come from R2, never from the repository**
(spec §1).

## Decisions taken

| Question | Decision |
| --- | --- |
| Scope | Whole site — landing page, `/activities`, `/contact`. |
| Photographs | Stay on the media pipeline; `mediaSlot()` and the existing refs are unchanged. The design's bundled JPEGs are stand-ins. |
| Fonts | Cormorant Garamond + Lora, served from **R2**, with a pinned Google Fonts fallback in the same `src:` list. |
| Font location | `fonts/` prefix in the existing **media** bucket — its custom domain, CORS rule and cache ruleset already exist, and the browser already opens a connection to that host for the hero image. |
| Fallback | CSS `src:` list, R2 first and `fonts.gstatic.com` second, plus a CI check that fails if a pinned URL stops resolving. No JS. |
| Header mark | `${MEDIA_BASE}/media/profile/mark.png`, exactly as `head.ts` already serves the favicon. No logo art in the repo. |
| Grain texture | Generated, as an `feTurbulence` SVG data-URI in CSS. It is a texture, not brand art, so nothing needs hosting. |
| Hobby copy | Extend the hobby schema with `headline`; seed the design's approved drafts. |
| Contrast | **Keep the design's exact hexes.** |
| New components | All four land: mobile nav, activities mosaic, hobbies tab rail, activity media carousel. |

### Two consequences that must not be papered over

**1. The AA claim has to change.** `profile/design.json` claims
`accessibility.minContrast: "AA"`. With the design's greys kept, `#a99f92`
(2.39:1) and `#8a8177` (3.51:1) carry real small text — activity dates, inactive
hobby tabs, "(optional)" hints, the © line — below 4.5:1. `minContrast` is a
free-form string in `profile/schemas/design.schema.json`, so no schema change is
needed; set it to something true, e.g. `"AA for body copy and primary text;
secondary metadata sits below AA by design"`.

Verified fine and unchanged: `#8a6314` gold text on `#f8f4f4` = **4.97:1** ✓,
`#121110` ink ✓. `#c58f1e` is 2.63:1, but the design only ever uses it for 1px
rules, borders and underlines — never as text. Keep that discipline.

**2. The Google Fonts fallback is a third-party request.** When R2 is
unreachable, `fonts.gstatic.com` receives the visitor's IP and user agent. This
site otherwise avoids that deliberately — `sections.ts:235` draws the LinkedIn
mark inline rather than let a CDN "tell LinkedIn about every visitor". The
fallback fires only when R2 fails, but it is a real change in posture for an
EU/CH audience, and `design.json`'s `typographyDirection` currently says "no
external font services", which stops being true. Update that string too.

## The design, section by section

Read from `Dina Haman - Landing Page.dc.html` (desktop, 1280px artboard),
`Dina Haman - Landing Page (Mobile).dc.html` (390px) and
`Dina Haman - Inner Pages -Mobile-.dc.html` (contact, activities list, activity
detail). The artboards are fixed-width; **the build is fluid** — take the two
widths as the ends of a range, not as the only two states.

- **Header** — mark + letterspaced `DINA HAMAN` wordmark, uppercase 0.22em nav,
  gold underline on the current item, hairline rule beneath. Below 48rem it
  collapses to a 44px hamburger and an expanding panel.
- **Hero** — full-bleed warm gradient (`#f6dc93` → white) with a radial gold
  bloom and the grain overlay; portrait plate offset left; `Hi, I'm Dina.` at
  Cormorant 300/98px; a 96px gold rule; the intro paragraph justified.
  **The design has no CTA buttons** — "Discover my story" and "See recent
  activities" are gone; the nav carries that job. Following the design.
- **About** — 300px heading column + prose column, gap 88px; lead paragraph
  19px, second 16px, both justified with `hyphens: auto`.
- **Activities** — moved *above* Experience. Two preview cards; each is a media
  mosaic (main plate + two stacked thumbs, `+N` overlay on the last), then a
  96px date column beside title and excerpt. "View all activities →" at the
  section head on desktop, at the foot on mobile.
- **Experience** — a **dual-track timeline** merging `facts.experience` (filled
  ink square, left) and `facts.education` (hollow gold circle, right) against a
  centre spine, with a legend. Below 48rem it folds to one left spine.
- **Hobbies** — 50/50 split: kicker, display headline, prose, and a named tab
  rail (Ballet / Jogging / Gym / Stretching); photo at `object-fit: contain`.
  No arrows. Replaces the scroll-snap carousel.
- **Footer** — one ranged-left line: "Let's stay connected" → /contact, the
  LinkedIn glyph, and `© <year> · <location>` at the right.
- **Contact** — underlined-input fields (Name / Email / Company / Telephone /
  Message), a live `0 / 300` counter on Message, the Turnstile box, an outlined
  Send, and the code step in a gold left-ruled panel.
- **Activity detail** — long-arrow "All activities" link, date, title, gold
  rule, summary at 17.5px, justified body, then the media carousel: one plate,
  ruled long-arrow prev/next, `01 / 05` counter, scrollable filmstrip, caption.
  Tags as outlined gold chips. Older/Newer links at the foot.

## Plan

### 1. Fonts on R2

**Which faces.** Cormorant Garamond **300** and **400**, Lora **400**, latin +
latin-ext, woff2. Those are the only weights the artboards use — Classical's own
sheet loads 400/600, but every heading in these boards sets 300 or 400, so
shipping 600 would be dead weight.

**Upload.** Into the media bucket under `fonts/`, using the same `aws s3 cp`
pattern and the same `R2_MEDIA_RW_*` credentials as
`.github/workflows/process-media.yml:353`, with `--content-type font/woff2` and
a `--cache-control` of `public, max-age=31536000, immutable` (the filenames
carry the version, and `cache.tf` already makes the edge respect origin
`Cache-Control` on that hostname). One-off, so a small documented script rather
than a workflow — this is not a per-publication step.

**Injection — this is the part with a real constraint.** `styles.css` is a
static file; Vite does *not* substitute `import.meta.env` inside CSS, and
`@font-face` descriptors cannot read a `var()`. So the `@font-face` block cannot
live in the stylesheet with a configurable host.

Emit it from the build instead, reusing machinery that already exists for this
exact problem: `vite.config.ts:56` already reads
`process.env.VITE_MEDIA_BASE_URL` and hands it to `headTags()` in
`site/src/head.ts`, which builds the `og:image` and favicon tags from it and
**drops them entirely when no media base is configured**. Extend `headTags()`
to also return the `@font-face` `<style>` block and the two `<link rel="preload">`
tags for the faces above the fold. Benefits: the faces are discovered in the
initial HTML rather than after a CSS round trip, and `head.test.ts` already
tests this function without needing a profile.

```
src: url("${mediaBase}/fonts/lora-400.woff2") format("woff2"),
     url("https://fonts.gstatic.com/s/lora/v35/….woff2") format("woff2");
```

The browser's font machinery walks that list and falls through on a failed
fetch, so failover needs no JavaScript. With no media base configured (a local
`npm run dev`), emit the gstatic source alone — which is what makes the design
render locally without a bucket.

**Guarding the pins.** Pinned gstatic URLs can rot silently, and only in the
path nobody exercises. Add `scripts/check-fonts.ts` + an `npm run fonts:check`
in the style of the existing `config:check` / `media:check`: HEAD each pinned
URL and each R2 URL, fail on anything that is not 200. Wire it into
`.github/workflows/check-config.yml`.

**Host allowlist.** `scripts/no-deployment-values.test.ts` fails on any host in
tracked source that is not in its `ALLOWED` set. Add `fonts.gstatic.com` there,
with a comment saying why, as the LinkedIn and Cloudflare entries already do.

### 2. Tokens

- Rewrite `profile/design.json`: `palette` → `accent #c58f1e`,
  `background #f8f4f4`, `text #121110`, `surface #fffefb`, `muted #4a453f`;
  update `paletteInspiration`, `typographyDirection` (see consequence 2) and
  `minContrast` (consequence 1). `applyDesignTokens()` in `shell.ts` already
  writes exactly these five — **no new token goes through design.json**.
- The design needs more than five colours (`#8a6314` gold text, `#8a8177` and
  `#a99f92` greys, `#ece8e1` plate mat, `#6b6560`, the hero gradient stops).
  Define those in `styles.css`'s `:root` as derived tokens, and keep that block
  a faithful mirror of `design.json` for the pre-JS paint — **the two change
  together.**

### 3. Stylesheet

Rewrite `site/src/styles.css`. Load-bearing rules that must survive, each the
residue of a real bug:

- `.form-field[hidden] { display: none }`, kept strictly more specific than
  `.form-field` — `src/styles.test.ts` asserts exactly this.
- `.media-photo` keeps `height: auto` so aspect-ratio drives it.
- Hobby and activity plates keep `object-fit: contain` (cover cropped the ballet
  portrait).
- `.activity-media video` keeps an explicit width and background.
- `.activity-body` keeps `white-space: pre-line`.
- `.skip-link` stays clipped rather than offscreen, and focusable.
- The LinkedIn link keeps ≥44px of tap target.
- The `prefers-reduced-motion` block stays.

New: the plate grade (`filter: sepia(.2) saturate(.85) contrast(1.05)`), the
grain data-URI, the hero gradient, the uppercase-letterspaced label style, and
`font-feature-settings: "tnum"` on every figure that stands as a number (dates,
counters, the `+N` overlay) — never on running prose, which keeps Lora's text
figures.

### 4. Profile data

- `profile/portfolio.json` — reorder `landingPageOrder` to
  `hero, about, activity, experience, hobbies, footer`; set `navigation` to
  `Home, About, Activities, Experience, Hobbies`; retitle `activity` →
  "Activities" and `experience` → "Experience". Nav labels are matched
  positionally against that order in `renderNav()`, so the two arrays must stay
  in step. **No renderer change is needed for the reorder** — `main.ts` walks
  the array.
- `profile/facts.json` + `profile/schemas/facts.schema.json` — add an optional
  `headline` to `hobbies[]` (the schema sets `additionalProperties: false`, so
  it rejects the field until the schema is updated) and lengthen each
  `description` to the approved draft.
- Keep the nav's "Activities" entry pointing at `/activities/` via the existing
  `landingSectionId` mechanism in `routes.ts` rather than at the landing
  section. That mechanism exists to stop the menu growing two near-identical
  items, and the design's own "View all activities →" already leads there.

### 5. Landing-page renderers — `site/src/sections.ts`

- `renderHero` — gradient band, offset portrait plate, display h1, gold rule,
  justified intro. Drops `hero-actions`. Intro stays
  `personality.aboutText.split("\n\n")[0]`.
- `renderAbout` — two-column heading/prose split; first paragraph takes the lead
  size.
- `renderExperience` — **rewritten** as the dual-track timeline. Merge
  `facts.experience` and `facts.education` into one list sorted newest-first.
  The date shapes differ: experience carries `start`/`end` as `YYYY-MM`,
  education carries `year` only — so education milestones render as a bare year.
  The artboards' "December 2018 / April 2013" months are not in the profile and
  must not be invented. Reuse the existing `formatDate()`.
- `renderHobbies` — **rewritten** as a tablist: rail buttons with `role="tab"` /
  `aria-selected` / `aria-controls`, panels with `role="tabpanel"`, arrow-key
  roving tabindex. The current carousel's keyboard handling and labelling are
  the reference for what must not regress.
- `renderFooter` — one line: contact link, `linkedInLink()` unchanged, and
  `© <year> · <facts.location>`. **`facts.location` is "Aargau, Switzerland"**;
  the artboards say "Basel, Switzerland", which is placeholder — the profile
  wins. Drops the current `footer-name` / `footer-headline` lines.
- The header mark renders from `${MEDIA_BASE}/media/profile/mark.png` and is
  omitted when no media base is configured, leaving the wordmark — the same
  degradation `headTags()` already applies to the favicon.

### 6. Chrome — `site/src/shell.ts`

`renderNav()` gains the mark, the wordmark, and the mobile disclosure: a
`<button aria-expanded aria-controls>` toggling the panel, Esc to close, focus
returned to the button, and the button hidden above the breakpoint. Existing
`aria-current="page"` behaviour and label sourcing stay as they are.

### 7. Activities — `site/src/activity.ts`, `site/src/activities.ts`

- A shared `mediaMosaic(record)` helper: main plate plus up to two thumbnails,
  `+N` overlay when `record.media.length > 3`. Must degrade to one image, and to
  none — fixtures and real records vary. `ActivityMedia[]` already exists on the
  record type; no data-model change.
- Restyle date, title, excerpt, "Read more", outlined gold tag chips, the sort
  control and the skeleton.
- Detail page: **new media carousel** replacing the stacked figures — one plate,
  ruled long-arrow prev/next, `NN / NN` counter, a filmstrip of buttons with
  `aria-current`, caption below, video items keeping poster and `preload="none"`.
  Build it on the same principle as the current hobbies carousel: scroll-snap
  does the paging so touch works without JS, and the buttons drive that same
  scroll, keeping one source of truth for position. Arrows disabled at the ends;
  single-media records skip the chrome entirely.

### 8. Contact — `site/src/contact-form.ts`

Restyle to underlined inputs, uppercase labels, outlined Send, gold left-ruled
code panel. Add the `0 / 300` live counter on Message (`aria-live="polite"`,
bound to the existing `LIMITS.message.max`). Labels shorten to
Name / Email / Company / Telephone / Message.

The DOM contract must not move: `contact-form.test.ts` is 852 lines. Spot-checked
— it asserts status *text*, not label text, so the relabel is safe and the
counter is additive.

### 9. Tests

Run the suites rather than bending them. Where a test breaks because the DOM
genuinely changed (the carousel → tablist rewrite will), update it to the new
structure and say so. Where it breaks because a guard was dropped, restore the
guard.

## Files

**Rewritten:** `site/src/styles.css`, `site/src/sections.ts`
**Reworked:** `site/src/shell.ts`, `site/src/head.ts`, `site/src/activity.ts`, `site/src/activities.ts`, `site/src/contact-form.ts`
**Edited:** `profile/design.json`, `profile/portfolio.json`, `profile/facts.json`, `profile/schemas/facts.schema.json`, `scripts/no-deployment-values.test.ts`, `.github/workflows/check-config.yml`, `package.json`
**New:** `scripts/check-fonts.ts`, a documented one-off font-upload script
**Likely updated:** `site/src/head.test.ts`, `site/src/activities.test.ts`, `site/src/activity.test.ts`, `site/src/social.test.ts`

No new Terraform: the media bucket, its custom domain, its CORS rule and the
cache ruleset all already exist and already cover a `fonts/` prefix.

## Verification

1. `npm run validate:profile` at the repo root — catches the schema change and
   any profile/schema drift first.
2. `npm run fonts:check` — every pinned gstatic URL and every R2 font URL
   returns 200.
3. `cd site && npm run typecheck && npm test`, then `npm test` at the root
   (scripts + worker + site). The root suite includes
   `no-deployment-values.test.ts`, which will fail until `fonts.gstatic.com` is
   allowlisted.
4. Real browser, not happy-dom — it stubs too much to trust for layout:
   `cd site && VITE_CONTENT_BASE_URL=/fixtures npm run dev`
   - landing page beside the desktop artboard, then at 390px beside the mobile one;
   - drag across 48rem: the timeline folds, the nav collapses, and nothing
     scrolls horizontally at any width;
   - `/activities`, and a single-activity permalink for the carousel, filmstrip
     and counter;
   - `/contact` — needs `VITE_WORKER_BASE_URL` and `VITE_TURNSTILE_SITE_KEY`
     set or the form does not render at all.
5. Font sourcing, in DevTools → Network filtered to `Font`:
   - with `VITE_MEDIA_BASE_URL` set, every face comes from the media host and
     **nothing** comes from `fonts.gstatic.com`;
   - block the media host in DevTools and reload — the faces still arrive, now
     from gstatic. That is the fallback path, and it is the only way to know it
     works.
   - Note CORS: `cors.tf` allows only the site hostname and the apex, so on
     `localhost` the R2 fetch is blocked and the fallback carries the page. That
     is expected locally, and is why step 5's first check needs a real build.
6. Keyboard pass: skip link → mark → nav → hamburger (Esc closes, focus returns)
   → hobby tab rail (arrow keys) → carousel arrows and filmstrip → form fields.
   Focus visible throughout; Classical's ring is 2px accent at 2px offset.
7. Toggle `prefers-reduced-motion`; animation and smooth scroll stop.
8. Confirm `lang="en"` on all three `index.html` files — `hyphens: auto` does
   nothing without it, and the design justifies most of its prose.
9. `npm run build` in `site/` — all three entries still emit.

## Process

Per standing preference: open an item on GitHub Project 2 before starting, and
publish this plan to the repo wiki once approved. Given the size, implement in
passes, each independently reviewable:

1. Fonts on R2 (upload, `head.ts` injection, `fonts:check`, allowlist)
2. Tokens + stylesheet shell
3. Header / hero / about / footer
4. Experience timeline
5. Hobbies tab rail
6. Activities mosaic + list
7. Activity media carousel
8. Contact
