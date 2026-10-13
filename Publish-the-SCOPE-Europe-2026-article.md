# Publish Dina's SCOPE Europe 2026 article as a formatted activity

## Context

Dina emailed a long article (`~/Downloads/Gmail - FW_ WEBSITE.html`, about 22k characters) about three
pre-conference workshops at SCOPE Europe 2026, along with an infographic (`~/Downloads/Infographic.png`,
1024×1536). It should become a new activity on the site, with the infographic inside the article,
custom formatting and better fonts.

Right now an activity body is plain text. `paragraphsOf()` in `site/src/activity.ts:213` splits it on
blank lines into `<p>`s, so the article's headings, lists, poll results and R2→R3 comparisons would
all come out as flat paragraphs. Records are immutable JSON chunks in the R2 content bucket. They are
normally published from Telegram, but that path can't carry an article this long or keep the author's
exact text, so this one is published by hand.

**Decisions made:** a Markdown subset in `body`, switched on per record with `bodyFormat: "markdown"`,
plus one new display typeface for the article.

## 1. Markdown subset renderer: new `site/src/prose.ts`

- An import-free parser that turns a body into a list of blocks, plus a renderer that builds DOM with
  `el()` and `textContent` (never `innerHTML`). Anything it doesn't recognise stays as literal text.
- Grammar:
  - `## ` → h2 and `### ` → h3. The record title is the page's h1.
  - A blank line separates paragraphs.
  - `- ` makes a bulleted list and `1. ` a numbered list.
  - `> ` makes a pull quote.
  - `---` makes an ornamental section break.
  - `![alt](media:N)` makes an inline figure.
  - Inline `**strong**` and `*em*` work. An unmatched `*` stays literal.
- Two presentation rules, both done in the renderer:
  - An h2 shaped like `Workshop 1: Title` gets the prefix split into a small-caps eyebrow `<span>`. This only happens when the prefix is 20 characters or fewer.
  - A paragraph that is all `*…*` right after an h2 gets the class `prose-deck`, which renders it as an italic subtitle.
- A list where every item is 40 characters or fewer gets `prose-list--short`, which flows it into 2 columns at 48rem and wider.

## 2. Wiring in `site/src/activity.ts`

- `ActivityRecord` gains `bodyFormat?: "markdown"`. Records without it render exactly as today, so an
  AI-written body with a line starting `- ` never changes.
- `textOf()` and the listing excerpt use **plain text** from the parsed paragraphs, with markup removed
  and headings and lists skipped. Listing cards and the landing-page teaser stay prose-only.
- On the single-record page (`!listing`), a markdown record renders as `<div class="prose">` in place
  of the body paragraphs.
- Figure blocks reuse `slideMedia()`. Each one is wrapped in a button that calls the existing
  `openLightbox(photos, i)`, because the infographic's small text needs the full-size view. Media
  placed inline is **left out of `mediaCarousel()`**, so the infographic doesn't appear twice. It
  stays in `media[]`, so the listing mosaic still uses it as the card picture.
- `worker/src/content/records.ts`: `PublicRecord` gains the optional `bodyFormat`, as a type only. Every
  rewrite in the Worker already copies the record with `...record` (`edit-fields.ts:192-200`,
  `attach-record.ts:110`), so the field survives edits, attachments and deletions.

## 3. Article typeface: Fraunces

- **Why Fraunces:** it's a variable font with an optical-size axis, and its italic is excellent for
  pull quotes. It sits well over Lora, and it doesn't compete with Cormorant, which still sets the
  record's h1 title.
- **`site/src/fonts.ts`:**
  - `FontFace` gains `style: "normal" | "italic"`. Existing entries are `normal`.
  - `fontFaceStyle()` emits `font-style`.
  - Four entries are added: roman and italic, each in latin and latin-ext, with `preload: false`.
  - Weights are copied from Google's css2 file URLs at implementation time.
- **Only the article loads it.** A browser fetches a face only when rendered text uses it, and only the
  `.prose` h2, h3, deck, quote, drop cap and numerals use `--font-article`. Every other page stays at
  0 extra bytes. I'll measure the real woff2 sizes and report them.
- **Bucket and profile:**
  - `npm run fonts:upload <media-bucket>`, then `npm run fonts:check`, **before** the merge, so the
    deploy never falls back to Google.
  - Update `typographyDirection` in `private-inputs/profile/design.json` to mention Fraunces, then run
    `npm run profile:publish`.

## 4. Styles in `site/src/styles.css`, as a new `.prose` block next to `.activity-single`

- **Measure and body:** a 42rem reading measure, and justified Lora with hyphens, matching
  `.activity-single .activity-body`. A Fraunces drop cap on the first paragraph.
- **h2:** a gold hairline above it, the gold small-caps eyebrow, and Fraunces at `--size-subhead`.
  `.prose-deck` is Fraunces italic in `--ink-lead`.
- **Lists:** bullets are gold en-dash markers. Numbered lists use gold Fraunces numerals with tabular
  figures.
- **Pull quote:** Fraunces italic at about 1.4× size, with a gold left rule and no quotation-mark
  glyph clutter.
- **Section break:** `---` renders as a centred gold ornament.
- **Figure:** full card width, with the caption in `--meta`, and a zoom cursor on hover.
- **Mobile:** checked at 390px for no horizontal overflow, since an earlier change hit a 3px overflow
  bug.

## 5. Hand-publishing script: `scripts/publish-record.ts`

- Pull what is shared with `scripts/unpublish-record.ts` into `scripts/content-bucket.ts`: the
  manifest types, `readJson` over `CONTENT_BASE_URL`, `put()` through `npx wrangler r2 object put`,
  and `randomChunkId`. Both scripts then import it.
- Usage: `publish-record.ts <record.json> [--id <id>]`. The script:
  - checks the record's shape;
  - takes `--id` when media was already uploaded under that id, and otherwise mints a 16-character
    Crockford id the way `randomId` does;
  - stamps `publishedAt`;
  - appends to the latest chunk if it holds fewer than 10 records, otherwise starts a new chunk
    (the same arithmetic as `nextManifest`);
  - writes the chunk **first** and the manifest **last**.
- It assumes nobody else is writing at the same time, just as unpublish does.
- The pure manifest arithmetic is exported and unit-tested.

## 6. Article content: `private-inputs/activities/scope-europe-2026.json`

This file is gitignored and is the source of the record.

- **title:** "SCOPE Europe 2026: What AI, Connected Data and ICH E6(R3) Mean for the Future of Study
  Start-Up"
- **eventDate:** `2026-10-12`. The dateline is dropped from the body because the card shows the date.
- **summary:** written by me, since the email has none. Draft: *"Three pre-conference workshops in
  Barcelona on AI-enabled clinical intelligence, connected data and ICH E6(R3), and what they mean for
  Study Start-Up."*
- **body:** Dina's text **word for word**. The only changes are structural:
  - Workshop titles become `## Workshop N: …` with the italic deck.
  - Sub-sections become `###`.
  - Bullets become lists, and poll results become a list such as "Connected data platforms — 14 votes".
  - The "one consistent message", "biggest challenge" and E6(R3) key-message lines become pull quotes.
  - `---` goes between workshops.
  - The infographic goes in as `![…](media:0)` after the intro's key message.
- **tags:** match the casing of the live feed's existing tags, for example Conference, Clinical
  Research, AI.
- **media[0]:** the infographic.
  - alt: a description of its three workshop panels.
  - caption: "The three pre-conference workshops at a glance."
- **One correction to the source:** the heading says "4 practical opportunities" and four are listed,
  but the next sentence says "I see five". I'll change it to "four".
- **Kept as written:** the infographic numbers the workshops 4 / 2 / 3, while the email numbers them
  1 / 2 / 3. The text keeps the email's numbering.

## 7. Infographic media

- Sanitise the image with the pipeline's own binary, through podman, using a mapping
  `{ "<mediaId>": { "file": "Infographic.png", "type": "image" } }` and `--widths 1600,1200,800,320`.
  The ladder clamps at 1024, so it produces 320, 800 and 1024 in both WebP and AVIF.
- Upload with `upload-media --prefix media/activity-<id>`, using the default immutable cache.
- The record's `src` is the 1024px WebP and its `thumbnail` the 320px one, so `derivativeSrcset()`
  rebuilds the ladder.

## Ship order

The project rules are: work tracked on the board, ship end to end, and plans published to the wiki.

1. Add a Project 2 board item. Publish this plan to the repo wiki.
2. Branch. Do steps 1–5 with tests. Open a PR and get CI green.
3. Run `fonts:upload` and `fonts:check`.
4. Squash-merge, approve the production gate, and confirm the Pages deploy.
5. Sanitise and upload the infographic, then `publish-record.ts`. The site goes first so it never shows
   raw `##` from a deploy that predates this change.
6. Update `design.json` and run `profile:publish`.

## Verification

- **Unit tests:**
  - `prose.test.ts`: the grammar; `<script>` stays text; an unmatched `*` stays literal; `media:N` out of
    range is dropped.
  - `activity.test.ts`:
    - a markdown record renders h2, ul, blockquote and figure on the single page;
    - its excerpt has no markup;
    - a record without `bodyFormat` that has `- ` lines is unchanged;
    - the inline figure is left out of the carousel and opens the lightbox.
  - `fonts.test.ts`: the italic face emits `font-style: italic`, and Fraunces is never preloaded.
  - The publish-record manifest arithmetic.
- **Locally:** `npm test` and `npm run typecheck`.
- **Before merging:** the article in a scratch copy of the fixture bucket, served with
  `VITE_CONTENT_BASE_URL` pointing there. Check it in Chrome at desktop and 390px: headings, lists,
  pull quotes, the figure and its lightbox, no overflow, and that Fraunces is fetched only on the
  article page.
- **In production:**
  - the card is at the top of the feed and the landing teaser;
  - `/activities/?v=<slug>` renders the article;
  - fonts come from R2, not Google;
  - the AVIF is served.
