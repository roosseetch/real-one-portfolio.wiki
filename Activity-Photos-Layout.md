Approved 2026-10-14. Board items: list mosaic size and cropping, detail page missing images, carousel above the body (Project 2).



## Context

You reported three problems on dinahaman.com:

1. **The list photos are too big, and the thumbnails are cropped.** At 48rem and wider, `.activity-mosaic` has `aspect-ratio: 0.8` (`site/src/styles.css:1947`). That portrait box suits the landing page's two cards side by side. The /activities/ list has one 60rem card per row, though, so the box comes out about 960×1200 CSS px. Every cell also uses `object-fit: cover` (`styles.css:1157`), so a landscape photo in the 10.5rem side column shows only a narrow strip of itself.
2. **The detail page shows no images.** I checked the live record `vmxn49x185m9f2j3` ("From AI Pilots…"). It is `bodyFormat: "rich"` and has 3 images in `media`, but its article document `content/articles/vmxn49x185m9f2j3-k9cjbk2stkfj.json` contains **no figures**. For a rich record, `renderRecord` (`site/src/activity.ts:873`) treats *every* image as already placed in the text and passes none of them to the carousel. That assumption only holds when the editor's `publishArticle` built the media list from the document's figures. These images come from two other activities' folders, so this record was not built that way. The list page uses `media` directly, which is why the photos show up there.
3. **New layout rule:** the image or carousel goes under the title and summary, before the main text.

Your decisions: a 16:9 list mosaic with a ⅓-width side column, every thumbnail shown whole on the mat, and pictures that an article places in its own text stay out of the top carousel.

## Changes

### A. Size the list-page mosaic (`site/src/styles.css`)
- In the existing `@media (min-width: 48rem)` block, add a rule scoped to the full list only, so the landing preview (`.activity-preview`) and the single view stay as they are:
  `.activity-list:not(.activity-preview):not(.activity-single) .activity-mosaic { grid-template-columns: minmax(0, 2fr) minmax(0, 1fr); aspect-ratio: 16 / 9; }`
  That gives about 960×540, a 640px main plate and side cells of about 318×267.
- Phones (below 48rem) keep `aspect-ratio: 1.15` with the 5.5rem column.

### B. Show whole photos, not crops (`styles.css`)
- Change `.activity-mosaic-cell img` and `.carousel-thumb img` from `object-fit: cover` to `contain`. Both containers already carry `.plate`, so leftover space shows the `--mat` ground.
- The `.activity-mosaic-more` "+N" overlay still covers the whole cell.

### C. Sharp side cells now that they are wider (`site/src/activity.ts`, `mosaicImage` / `mediaMosaic`)
- The side cells grow from 168px to about 318px. The 320px thumbnail would blur on a 2× screen, so give them the derivative ladder too. Call `mosaicImage(item, "(max-width: 48rem) 5.5rem, 20rem")`; it already builds the WebP and AVIF srcsets through `derivativeSrcset` and `pictureFor`.
- Change the main plate's `sizes` from `60rem` to `40rem`, which is ⅔ of the card. That stops the browser from picking a bigger file than the plate needs. The cost is one rung too small on any card wider than 60rem, and no card is wider than that.

### D. Fix and reorder the detail view (`site/src/activity.ts`, `renderRecord` and `richArticle`)
- Order when the record is shown alone: heading → gold rule → summary → **carousel** → body text (paragraphs, Markdown prose or rich document) → tags. Listing cards stay as they are.
- **Markdown:** the placed set still comes from `placedMedia(record.body)`, which is synchronous. The carousel goes straight into the slot after the summary.
- **Rich with `options.doc`** (the editor preview): placed = media whose `src` is in `docFigures(doc)` (`site/src/rich-doc.ts:297`), not "every image".
- **Rich, fetched:** append an empty carousel slot after the summary. When the document arrives, fill the slot with the media not in `docFigures(cleaned.doc)`. If the fetch or `cleanDoc` fails, the page shows only the lead and no figures, so fill the slot with **all** media. To support this, `richArticle` gets a callback `onDoc(doc | null)` and calls it from both branches.
  - Why fill on arrival instead of rendering everything first: for a real editor article, every picture sits in the text. Rendering them all and then removing them would make the top of the page jump. The body text changes from lead to full document at that same moment anyway.
- Videos are never placed in the text, so they always land in the top carousel. That matches what happens today.
- Update the comment at `activity.ts:869-872`, which states the old assumption.

### E. Tests (`site/src/activity.test.ts`)
- A rich record whose document has no figures → the carousel renders all its images (a regression test for the live bug, using the fixture shape from line ~802).
- A rich record whose document places one of two images → the carousel holds only the other one.
- A rich document fetch that fails → the carousel holds all images.
- Single view order: `.media-carousel` comes after `.activity-summary` and before the first `.activity-body` or `.prose`.
- Mosaic side cells get a `srcset`, and the main plate's `sizes` is the new value.
- Change the existing assertions that expect the carousel after the prose (around line 752) to expect the new order.

## Process
- First, add one item per problem to GitHub Project 2: (1) list mosaic size and cropped thumbnails, (2) detail page missing images on rich records, (3) carousel above the body. Then publish this plan to the repo wiki.
- Branch `activity-photos-layout`, commits with `--no-gpg-sign`, then a PR, squash-merge and approval of the production gate (ship end to end). No profile or R2 publish is needed, because the change is code and CSS only.

## Verification
- `cd site && npx vitest run` and `npx tsc --noEmit`.
- Local browser: `cd site && VITE_CONTENT_BASE_URL=/fixtures npx vite dev --port 5178`, then on /activities/ measure `.activity-mosaic` with `getBoundingClientRect` (expect about 960×540 at desktop width), check that the side cells' `object-fit` is `contain`, and open a single-record slug to confirm the carousel sits between the summary and the body.
- After deploy, on the live site:
  - `https://dinahaman.com/activities/?v=from-ai-pilots-to-trusted-clinical-operations-my-day-2-refle` shows a 3-photo carousel under the summary.
  - The list mosaic measures 16:9.
  - The landing page's two-card preview looks unchanged apart from photos no longer being cropped.

## Note (not in scope)
- This live record's document has no figures. If anyone opens it with an editor **update** link and presses Publish, `publishArticle` (`worker/src/editor/publish.ts:131-167`) rebuilds `media` from the document's figures and would **drop all 3 photos**. I'll raise it as a separate board item rather than fix it here.
