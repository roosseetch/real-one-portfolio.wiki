# Full-size photographs, a lightbox, and a visible logo divider

## Context

Photographs on the site look markedly worse than the same photograph in
Telegram. Investigation found three independent causes, only one of which is
about compression:

1. **The detail page serves the 320px thumbnail.** `site/src/activity.ts:440`
   sets `img.src = media.thumbnail ?? media.src`. `thumbnail` is the *narrowest*
   derivative — the jq at `.github/workflows/process-media.yml:477` defines it as
   `narrowest("image")`. Measured against real published files in
   `private-inputs/activity-backup-2026-09-02/media/`, that is a **320×427,
   24 KiB** file being stretched into a plate that renders around 555–660 CSS px
   wide. The 960px and 1600px derivatives exist in R2 and the detail page never
   requests them. This is the dominant defect.
2. **A print grade is filtered over every photo.** `site/src/styles.css:417`
   applies `filter: sepia(0.2) saturate(0.85) contrast(1.05)` to `.plate img`
   and `.media-photo`. Telegram shows the photo untouched.
3. **The re-encode is conservative.** `sanitizer/src/lib.rs:34-35` pins
   `WEBP_QUALITY = 82.0` and `AVIF_QUALITY = 60.0` — a second compression
   generation on top of Telegram's own.

Separately, clicking a photograph on an activity detail page does nothing, and
the `|` in the masthead monogram is invisible in practice. The live
`media/profile/mark.png` is 730×430 with the divider baked in as a **2px** rule
at `rgb(182,130,53)`, columns 348–349, rows 14–413. `.brand-mark`
(`styles.css:287`) renders that 730px image at `clamp(2.375rem, …, 3.25rem)` =
38–52 CSS px, so the rule lands at **0.10–0.14px** — a faint smear, at 0.92
opacity.

Outcome: photographs render at their published resolution and true colour, a
click opens them full-screen on black, newly published photos are encoded at
visually lossless quality, and the monogram's divider reads as a rule.

**Decisions taken (confirmed):** keep the re-encode pipeline (it is what strips
metadata) and raise its quality rather than adding an original-bytes passthrough;
remove the print grade everywhere, not just in the lightbox; make the logo
divider both thicker and darker.

---

## Change 1 — the detail plate loads the full-size photograph

`site/src/activity.ts`, `slideMedia()` (`:420-445`).

- Point the plate at `media.src` (the widest derivative) instead of
  `media.thumbnail`.
- Add a derived `srcset`. The intermediate widths are not stored on the record,
  but they are derivable from `src` alone: the sanitiser clamps each requested
  width to the source and dedupes (`sanitizer/src/image.rs:343-349`), so given a
  widest width `W` parsed out of the `…-{W}.webp` filename, the set that exists
  is exactly `[320, 800, 1200, 1600].filter(w => w < W)` plus `W`. Add a
  `DERIVATIVE_WIDTHS` constant with a comment naming the other two copies of the
  ladder (`process-media.yml:71` and `sanitizer/src/main.rs:26`).
- `sizes`: the plate is height-clamped (`.carousel-slide`,
  `styles.css:1296-1301`, `height: clamp(18.75rem, 12.9rem + 24vw, 26rem)`) with
  `object-fit: contain`, so it never renders wider than roughly 700px.
  `"(max-width: 48rem) 100vw, 46rem"` — the same shape `site/src/sections.ts:50`
  already uses for profile media.
- Leave `mosaicImage()` (`:330-345`) and the filmstrip thumbs (`:533-541`) on
  `thumbnail` — 6rem×4rem buttons and small mosaic cells are what the 320px file
  is for.

Reuse `sections.ts:45-50` as the pattern; do not invent a second srcset idiom.

## Change 2 — a full-screen lightbox on black

New module `site/src/lightbox.ts`, wired from `mediaCarousel()` in
`site/src/activity.ts`. Nothing like this exists anywhere in the site today —
no `<dialog>`, `showModal`, `role="dialog"` or `aria-modal` in the source — so
this is greenfield.

- `openLightbox(media: ActivityMedia[], index: number)` builds a
  `<dialog class="lightbox">` and calls `showModal()`. Native `<dialog>` gives
  the focus trap, Escape-to-close and `::backdrop` for free rather than
  hand-rolling them.
- The image uses `media.src` at `sizes="100vw"`, `object-fit: contain`, and
  **no** print-grade filter.
- Chrome: prev/next reusing the existing `longArrow()`
  (`activity.ts:389`, already exported); a counter reusing `counterText()`
  (`activity.ts:414` — currently module-private, export it); the item's caption
  under the image in light-on-black.
- Dismissal: Escape (native), a close button, and a click on the backdrop area.
  A click on the image itself must not close it.
- Arrow keys move between items, mirroring the carousel's own handler
  (`activity.ts:583-589`).
- **Images only.** A video slide already carries `controls`; a click there must
  keep hitting the play button, so only non-video slides become clickable.

Wiring: in `mediaCarousel()` (`:481-489`), wrap a non-video slide's `<img>` in a
`<button class="carousel-zoom">` with an `aria-label` naming the item
("View photo 2 full size"), so keyboard users reach it. `querySelector("img")`
still resolves through the button, so the assertions in
`site/src/activity.test.ts` at `:391`, `:423` and `:457` are unaffected.

CSS in `site/src/styles.css` beside the carousel block (~line 1408):
`.lightbox`, `.lightbox::backdrop { background: #000 }`, transparent dialog
filling the viewport with zero padding and no border, `.carousel-zoom`
(`display: grid; place-items: center; width/height 100%; background: none;
border: 0; padding: 0; cursor: zoom-in`).

## Change 3 — remove the print grade

`site/src/styles.css:415-421` — delete the
`filter: sepia(0.2) saturate(0.85) contrast(1.05)` rule on `.plate img,
.media-photo` and its explanatory comment. This also changes the hero portrait,
the hobby photographs and the activity listing mosaic, which is the intended
reading of "keep it the same as Telegram". No test asserts this filter
(`site/src/styles.test.ts` has no reference to it).

## Change 4 — visually lossless encoding for new photographs

`sanitizer/src/lib.rs:34-35`:

- `WEBP_QUALITY: 82.0 → 95.0`
- `AVIF_QUALITY: 60.0 → 80.0`

**Bump `version` in `sanitizer/Cargo.toml` from `1.1.0` to `1.2.0`.** This is
load-bearing, not bookkeeping: `process-media.yml:118-119` resolves the release
tag from that exact version and downloads a prebuilt binary. Without a bump the
workflow keeps fetching `sanitizer-v1.1.0` with q82 compiled in and the change
silently does nothing. After merge, `build-sanitizer.yml` publishes
`sanitizer-v1.2.0` on push to `main` under `sanitizer/**`; in the window before
that, `process-media.yml:130-137` falls back to building from source with a
warning, which is the designed behaviour.

Update any size or byte-count expectations in `sanitizer/tests/images.rs` that
the higher quality moves.

Expect the widest WebP to grow roughly 2–3× (the measured 1600px file is
243 KiB today). No change to the widths, the decoy EXIF, or the privacy model —
removal is still by re-encode.

## Change 5 — a divider that reads as a rule

Two parts, one asset and one rule.

**The asset.** Edit the live `media/profile/mark.png` in place, changing only
the divider's pixels: replace columns 348–349 with columns **344–353** (10px,
centred on the same axis), rows 14–413, filled with **`#8f6420`** at full alpha.
At the rendered 38–52px that is ≈0.5–0.7 CSS px — a clean hairline instead of a
0.14px smear. Everything else in the image is untouched.

Use ImageMagick, which the repo already depends on for the favicon recipe
(`README.md:351-355`), and finish with `-strip`: `scripts/upload-media.py:45-48`
shells out to exiftool and refuses any file carrying `Software`, `Artist` and
friends, so an unstripped write would be rejected at upload.

Publish with the documented command —
`CLOUDFLARE_API_TOKEN=… python3 scripts/upload-media.py <work-dir> dina-portfolio-media media/profile`
(`README.md:315-355`). The script does no transformation; it is an exiftool gate
plus a PUT.

**The rule.** `site/src/styles.css:287-292` — `.brand-mark` opacity `0.92 → 1`.

Two consequences to handle:

- `mark.png` is uploaded at a stable key with `Cache-Control: public,
  max-age=604800` (`upload-media.py:28`). Overwriting it needs a Cloudflare
  cache purge for `https://media.dinahaman.com/media/profile/mark.png`, and a
  hard refresh to see it in a browser that already holds the old copy.
- Check whether `favicon-32.png` / `favicon-180.png` were cropped from a region
  that includes the divider (`README.md:351-355` crops "a square around the
  mark"). If so they need regenerating from the new source with the same recipe.

---

## What this does and does not fix

- Changes 1 and 3 are pure site changes and improve **every already-published
  photograph** the moment Pages deploys. Together they are the bulk of the
  visible gap against Telegram.
- Change 4 only affects **photographs published from now on**. Activity
  originals are deleted from the private bucket on the draft-retention lifecycle
  (`infrastructure/main/lifecycle.tf:85-98`), so already-published activity
  photos cannot be re-encoded — there is nothing left to re-encode them from.
- **Flagged, out of scope:** nothing on the site ever requests the AVIF files.
  `slideMedia()` and `sections.ts` both emit a bare `<img>` with a `.webp`
  source; there is no `<picture>` element anywhere. Every AVIF the sanitiser
  writes is encoded, uploaded and stored unused. Raising `AVIF_QUALITY` is
  therefore currently invisible; wiring up `<picture>` with an AVIF source would
  be a real quality-per-byte win and is worth a separate change.
- **Optional, not included:** the profile and hobby photographs are published by
  hand from sources still on disk (`private-inputs/*.jpeg`, 738–1600px). Unlike
  activity photos they *can* be re-encoded at q95. It costs a sanitiser run, an
  `upload-media.py` publish and a cache purge, and the filenames are unchanged
  because `PUBLISHED_WIDTHS` (`sections.ts:28-34`) already matches each source's
  width. Say the word and it goes in.

---

## Verification

Tests (`site/src/activity.test.ts` conventions — `*.test.ts` colocated, happy-dom,
`VITE_MEDIA_BASE_URL` preset in `site/vitest.config.ts`):

- The carousel plate's `img.src` is the widest derivative, not the thumbnail,
  and its `srcset` lists only widths at or below the source.
- A record whose widest derivative is 960px derives `320w, 800w, 960w` and does
  **not** claim a 1200 or 1600 that was never written.
- The filmstrip and the listing mosaic still use `thumbnail`.
- A non-video slide carries a `.carousel-zoom` button with a label; a video
  slide does not.
- `openLightbox` builds a dialog holding the widest source and the item's
  caption, and arrow handling moves the index.
- Guard `showModal` behind a feature check — happy-dom stubs native dialog
  behaviour the way it stubs `reportValidity`, so modality, `::backdrop` and
  Escape must be confirmed in a real browser, not asserted in vitest.

Commands:

```
npm --prefix site test          # site suite
npm --prefix site run typecheck
npm test                        # scripts + worker + site
npm run test:media              # cargo test in podman, for the sanitizer change
```

Browser, via Chrome MCP against `npm --prefix site run dev` (needs `site/.env`
with `VITE_CONTENT_BASE_URL` and `VITE_MEDIA_BASE_URL`, or every photo falls
back to a placeholder div):

- An activity detail page with several photographs — confirm the network panel
  requests the 960/1600px file and no longer the 320px one, and that the plate
  is sharp.
- Click a photograph: full-screen on black, correct item, caption present,
  arrows move, Escape and backdrop-click close, focus returns to the button.
- Confirm colours match the Telegram original with the print grade gone.
- The masthead at both ends of the `clamp` (narrow and wide viewport) — the
  divider is a visible rule. Screenshots crop the viewport at 1254×624, so read
  the masthead at the top of the page rather than scrolling to it.

End to end, per the standing rule that deploy means live: branch, PR,
squash-merge, approve the production gate. The sanitiser and logo changes then
need `build-sanitizer.yml` to publish `sanitizer-v1.2.0`, the `upload-media.py`
publish of the new `mark.png`, and the cache purge — in that order.
