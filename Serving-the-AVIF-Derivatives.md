# Serve the AVIFs, and replace the uploaders with Rust

## Context

The sanitiser encodes an AVIF beside every WebP, `process-media.yml:362` uploads
them, and **nothing on the site ever requests one**. Both emission paths write a
bare `<img>` with a `.webp` source; there is no `<picture>` element anywhere. So
every AVIF is encoded, uploaded, stored and paid for, and never served.

Measured against the live buckets today:

| | WebP | AVIF | |
|---|---|---|---|
| `stqtt88b5h4a1wdt-320` | 32.9 KB | 16.5 KB | −50% |
| `stqtt88b5h4a1wdt-667` | 105.5 KB | 52.9 KB | −50% |
| `hobby-jogging-1080` | 427.2 KB | **absent** | — |
| `hobby-stretching-1600` | 178.3 KB | **absent** | — |
| `hero-991` | 58.0 KB | **absent** | — |

Two different situations, and the second is where the bytes are. Activity media
has AVIFs in the bucket at every width the WebP exists at. Profile media has
none at all — `scripts/upload-media.py:36` filters uploads to `.webp`/`.png`, so
the sanitiser's profile AVIFs are encoded locally and dropped. `hobby-jogging-1080`
alone (which a retina desktop picks, given `sizes: 40rem`) is three times the
entire live activity media set.

Media is served straight off an R2 custom domain (`infrastructure/main/domains.tf:13`),
so there is no `Accept` negotiation available: this has to be a client-side
`<picture>`. And a `<source type="image/avif">` whose file 404s renders a **broken
image** — the browser does not fall back to the `<img>`. So the change is only
safe if the AVIF is guaranteed present, which is what Part 2 is for.

Alongside it, the two uploaders become one Rust binary. See "On the Rust rewrite
and speed" below for what that does and does not buy.

---

## Part 1 — Serve the AVIFs

### `site/src/picture.ts` (new, no imports)

Two exports:

- `avifFrom(url)` — swaps a trailing `.webp` for `.avif`; returns `null` for
  anything else, so a `.png` or an unrecognised URL can never produce a source.
- `pictureFor(img, avifSrcset, sizes?)` — returns a `<picture>` containing
  `<source type="image/avif" srcset=… sizes=…>` followed by `img`, or returns
  `img` untouched when `avifSrcset` is null.

`loading` and `decoding` stay on the `<img>` and are never copied to the wrapper
or the source — they govern the whole `<picture>` from there, and moving them is
what would break the hobby-tab fix and the carousel's eager/lazy test.

### `site/src/activity.ts`

- `derivativeSrcset(src, extension?)` (`activity.ts:445`) gains an optional second
  argument overriding the extension it reads out of the filename. Existing
  single-argument calls and the six pinned tests at `activity.test.ts:477-516`
  are unaffected.
- Wrap at three sites: `mosaicImage` (`:336`), `slideMedia` (`:483`), and the
  filmstrip thumb (`:618`). The filmstrip deliberately has no WebP srcset
  (`activity.test.ts:606` pins `srcset === null` on the img); its AVIF source
  carries a single URL, not a ladder.
- `slideMedia` returns `HTMLElement` already, so returning a `<picture>`
  type-checks at `slideZoom` (`:503`) and the slide append (`:571`).

### `site/src/lightbox.ts`

- Wrap the full-screen img (`:73`). One AVIF URL, no ladder, matching the
  existing no-srcset decision documented at `lightbox.ts:74-77`.
- `show()` must rebuild or retarget the `<source>` as well as `img.src`, or
  arrow-stepping would leave the AVIF pointing at the previous photograph.
- Add `picture` to the dismiss guard at `lightbox.ts:169`
  (`target?.closest("img, button, figcaption")`) — belt and braces alongside the
  `display: contents` rule below.
- The neighbour prefetch (`:127`) should fetch the AVIF when the browser can use
  one. Add a module-level cached probe (`img.decode()` on a 1-pixel AVIF data
  URI) and choose the URL from it. A wrong answer costs one wasted prefetch of a
  neighbour that may never be opened; it can never produce a broken image.

### `site/src/sections.ts`

- `PUBLISHED_WIDTHS` (`:28`) becomes one table carrying both facts per reference:
  `Record<string, { widths: number[]; avif: boolean }>`. `mediaSlot` (`:38`)
  emits the AVIF source only when `avif` is true. Profile media is published by
  hand, so this is the gate that stops a future sixth photo published without an
  AVIF from rendering as a broken image. The README recipe gains a line saying to
  set it.
- `brandMark` (`:83`) is **not** wrapped. It is a PNG, it is typed
  `HTMLImageElement` and consumed as one at `shell.ts:65`, and its
  `error → img.remove()` handler (`:95`) would leave an orphan `<picture>` in the
  flex `.brand` row, rendering as a stray `0.875rem` gap beside the wordmark.
- `og:image` (`head.ts:65`) stays WebP. Scraper AVIF support is uneven and the
  tag is not on the rendering path.

### `site/src/styles.css` — the one rule that matters

```css
picture { display: contents; }
```

`<picture>` is `display: inline` with auto height by default, which severs every
`height: 100%` / `max-height: 100%` chain on the page: `.hero-plate .media-photo`
(`:508`), `.hobby-plate .media-photo` (`:906`), `.activity-mosaic-cell img`
(`:1130`), `.carousel-thumb img` (`:1389`), and worst of all `.lightbox-figure img`
(`:1471`), where the comment at `:1441-1447` records the exact bug — a 1280px
photograph running off the bottom of the screen — that an auto-height ancestor
already caused once. It would also reintroduce the shrink-wrapped `0x0`
`.carousel-zoom` documented at `:1408-1412`, which stopped Chrome fetching the
lazy image at all.

`display: contents` makes the wrapper generate no box, so the `<img>` remains the
direct layout child of `.hero-plate`, `.carousel-slide`, `.lightbox-figure` and
the rest, and every one of those chains resolves exactly as it does today. It is
also why the wrapper can never become a click target in the lightbox.

Selector matching needs no other change: every image rule in the file is a
descendant selector, and no `>` combinator or structural pseudo-class touches an
image.

---

## Part 2 — Make the AVIF a guarantee

### `sanitizer/src/image.rs`

At the `rayon::join` (`:395`):

- **Stop writing AVIF for `Role::Poster`.** A `<video poster>` takes a single URL
  and can never use a `<picture>`, so poster AVIFs are unfetchable by
  construction. Skipping them drops four rav1e encodes per video — the most
  expensive thing in the pipeline, and the largest single GA saving in this
  whole change.
- For `Role::Image`, an AVIF failure becomes a **hard failure** pushed onto
  `failures` rather than a note on `skipped_formats`. Update the doc comment at
  `:393-394` and the crate comment at `lib.rs:31-33`, which currently describe
  AVIF as a bonus.

### `.github/workflows/process-media.yml`

Inside `check_widths` (`:262`), for every WebP found, require the matching
`.avif` — but only for `role=image`, so the `-poster` call site skips it.
Report the missing width with the same `::error::` shape as its neighbours.

### Backfill

There is exactly one live record, and it has AVIFs at both its widths. No
backfill is needed. Confirm with a HEAD sweep before merging (see Verification).

---

## Part 3 — Publish the profile AVIFs

Re-sanitise the five sources in `private-inputs/` (`main_foto.jpeg`,
`hobby_jogging.jpeg`, `hobby_jym.jpeg`, `hobby_stretching.jpeg`,
`hobby_ballet.jpeg`) with the existing container recipe at `README.md:329`, then
upload with the new Rust binary — which, unlike the Python it replaces, accepts
`.avif`. Set `avif: true` for the five ids in `sections.ts`.

Names are unchanged and the objects are new keys, so the week-long profile cache
(`max-age=604800`) is not in the way — a `.avif` at an existing stem has never
been served.

---

## Part 4 — The Rust uploader

### Placement: a second `[[bin]]` in the sanitiser crate

`sanitizer/Cargo.toml` already has an explicit `[[bin]]`/`[lib]` split, and
`clap`, `anyhow`, `serde`, `serde_json`, `rayon` and `kamadak-exif` are already
dependencies. A separate crate would need its own release tag and its own
`workflow_contract.rs` equivalent; the cold-path `cargo build --release` in
`process-media.yml:134` already pays for rav1e because it needs the sanitiser
anyway, so a second small bin adds seconds to a path that is already minutes.

New dependencies, all small and fast to compile: `ureq` (rustls) for HTTP, plus
`hmac`/`sha2`/`hex` for SigV4. `rayon` (present) drives concurrent PUTs.

### One binary, two credential paths

As chosen: bearer token when `CLOUDFLARE_API_TOKEN` is set, S3 SigV4 otherwise.
Each caller keeps the credential it already holds, so no new secret is
provisioned and the workflow's write-only media key stays scoped exactly as it is.

- **Token path** — `PUT /accounts/{id}/r2/buckets/{bucket}/objects/{key}` with
  the account discovered via `GET /accounts`, as `upload-media.py:39` and
  `upload-fonts.ts:49` both do. Fix the missing `encodeURIComponent` on the key
  that the Python has and `upload-fonts.ts:88` does not.
- **S3 path** — SigV4 against `AWS_ENDPOINT_URL_S3` / `AWS_REGION`, already set
  at `process-media.yml:61-62`.

### Content type and cache control per call, not per pass

One walk of the directory, a content type per file extension
(`.webp`/`.avif`/`.png`/`.mp4`), concurrent PUTs. This is what collapses the
three sequential `aws s3 cp --recursive` passes at `process-media.yml:361-363`
into one. `--cache-control` becomes a flag: `immutable` for activity
derivatives, one week for profile media.

Move the stray-file guard (`:365-372`) **into** the binary and run it *before*
uploading. Today it runs after, so a stray file fails the job only once the good
files are already public.

### Collapse three divergent metadata checks into one

The forbidden-tag list exists three times today and the three do not agree:

- `image.rs:175-180` (`FORBIDDEN`) — 8 tags, including `HostComputer` by number
- `process-media.yml:210` (exiftool) — the same 8
- `upload-media.py:30` (`BLOCKED_TAGS`) — **5**; missing `Copyright`,
  `ImageDescription`, `HostComputer`

Promote `identifying_tags` (`image.rs:189`) to `pub` and have the uploader call
it. That gives one list, removes the narrowest of the three, and removes
`exiftool` from the local publishing path — the one host tool `README.md:338`
calls out. The workflow's own exiftool verify step (`:210`) stays: it is a
deliberately independent oracle, and it also covers MP4 atoms that
`kamadak-exif` does not read.

### Contracts that must be updated

- `scripts/check-media-workflow.ts:31-33` pins `UPLOAD_STEP = "upload"` and
  `CHECKS_BEFORE_UPLOAD`. Keep `id: upload` on the replaced step.
- `sanitizer/tests/workflow_contract.rs:85-120` asserts the binary name and that
  every flag the workflow passes exists in `--help`. Add the equivalent for the
  new binary.
- `build-sanitizer.yml:74-96` uploads one asset to the release; add the second.
  `process-media.yml:120` downloads by `--pattern sanitize-media`; add a second
  download and keep the run-it-to-check-it fallback.
- `README.md:300-360` — new command, `.avif` accepted, exiftool no longer needed.

### On the Rust rewrite and speed — what it actually buys

Worth being straight about, because the framing that prompted it was off in two
ways.

`scripts/upload-media.py` does not run on GitHub Actions. Nothing in
`.github/workflows/` invokes it; it is a manual local step (`README.md:333`) and
the only Python in the repo. And the AWS CLI it would replace on GA is
**preinstalled** on `ubuntu-latest` — no install step exists — so removing it
saves no setup time. The GA saving from the uploader itself is three CLI process
startups plus sequential transfers becoming one concurrent pass: **seconds, not
minutes.**

The real GA saving in this plan is Part 2's poster change — four skipped rav1e
encodes per video. The uploader's durable wins are dependency removal (no AWS
CLI, no Python, no host exiftool) and collapsing the three forbidden-tag lists
into one.

---

## Files

**New:** `site/src/picture.ts`, `site/src/picture.test.ts`,
`sanitizer/src/bin/upload-media.rs` (+ its module(s))

**Modified:**
`site/src/activity.ts`, `site/src/lightbox.ts`, `site/src/sections.ts`,
`site/src/styles.css`, and their `.test.ts` siblings ·
`sanitizer/src/image.rs`, `sanitizer/src/lib.rs`, `sanitizer/Cargo.toml`,
`sanitizer/tests/workflow_contract.rs` ·
`.github/workflows/process-media.yml`, `.github/workflows/build-sanitizer.yml` ·
`scripts/check-media-workflow.ts` · `README.md`

**Deleted:** `scripts/upload-media.py`

---

## Verification

**Rust** — `cargo fmt --check`, `cargo clippy --all-targets --locked -- -D warnings`,
`cargo test --locked`, all inside the container
(`podman build -t media-sanitizer-dev sanitizer/`), matching `check-media.yml:80-90`.
New tests: poster runs write no AVIF; an image run with a failed AVIF reports a
failure rather than a skip; the uploader picks the right content type per
extension; the stray guard rejects before any PUT.

**Site** — `npm test --prefix site` and `npm run typecheck --prefix site`.
New tests: `avifFrom` returns null for `.png` and for an unrecognised URL;
`pictureFor` returns the img unchanged when given null; `loading`/`decoding` stay
on the img; the AVIF srcset ladder matches the WebP one width for width.

**Browser — required, not optional.** Run locally per the media-bucket recipe and
check in a real browser, because two of these are bug classes that have already
shipped to production once each:

1. **Hobby tabs.** Open each of the four tabs and confirm the photograph loads.
   `sections.ts:376` flips `loading` to `eager` on an img that is now inside a
   `<picture>`; the DOM query survives, but whether the browser starts the fetch
   on that flip must be seen, not assumed. This is exactly bug #73.
2. **Lightbox.** Open a photograph, confirm it fits the viewport and does not run
   off the bottom, arrow to a neighbour and confirm the AVIF source retargets,
   and confirm a click on the black ground still dismisses while a click on the
   photograph does not.
3. **DevTools Network** — confirm `image/avif` is what is actually fetched for
   the hero, a hobby plate, a mosaic cell, a carousel plate and the lightbox, and
   that no `.webp` is fetched alongside it.
4. Confirm `.carousel-zoom` has a non-zero box and the mosaic `+N` badge still
   sits over its cell.

**Live buckets** — before merging, HEAD-sweep the one published record's
derivatives to confirm an AVIF exists at every WebP width; after publishing,
confirm the five profile AVIFs return 200 with `content-type: image/avif`.

**End to end** — send a photo through the Telegram pipeline on a branch and
confirm the run's upload step, the completeness check, and the published record.

---

## Out of scope

- Video posters stay WebP, and stop being encoded as AVIF at all.
- `og:image` stays WebP.
- `brandMark` and the favicons stay PNG.
- No change to the record schema or the Worker's callback contract — the AVIF URL
  is derived from the WebP URL, not stored.
