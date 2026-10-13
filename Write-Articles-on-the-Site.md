# Write and update articles on the site, from a link the bot hands out

## Context

Long, formatted articles can't be written in Telegram: rich formatting there needs
Premium (the screenshot), and the bot's pipeline treats a message as a note to
redraft. Today such an article is published by hand from a laptop (`record:publish`,
`bodyFormat: "markdown"`, PR #78), and to change it you edit Markdown, then unpublish
and republish it.

The goal: ask the bot for a link, open an editor page on the site, and write with
WYSIWYG formatting, a font picker and images inside the text, then publish.

- **New article:** the bot returns `<site>/admin/?key=crt_…`, valid for 4 hours.
- **Update:** you first choose which article, then the bot returns
  `<site>/admin/?key=upd_…`. It is valid for 4 hours and only for that article.

Decisions already made:
- **Fonts:** the 3 site fonts plus Playfair Display, Source Serif 4 and Inter.
- **Publishing:** the article goes live at once, and the bot confirms with the link.
- **Editor:** Tiptap (ProseMirror), loaded only on the admin page.

## Design

### Keys (Worker, `worker/src/editor/keys.ts`)
- The key is `crt_` or `upd_` followed by `randomId(32)` (about 160 bits).
- Only its SHA-256 is stored, at `drafts/editor-keys/<sha256>.json` in PRIVATE_BUCKET:
  `{kind, recordId, activityId, chatId, createdAt, expiresAt}`. Because it sits under
  the `drafts/` prefix, the existing `expire-drafts` lifecycle rule deletes it. No
  Terraform change is needed.
- Expiry (`createdAt + 4h`) is checked on every request. Within that window the key
  can be used repeatedly, so you can save, fix a typo and save again.
- A `crt_` key mints its `activityId` at creation, so images uploaded before the first
  publish already sit under `media/activity-<id>`. The first publish writes the new
  `recordId` into the key, and every later publish with it amends that article instead
  of creating a duplicate.
- An `upd_` key carries its `recordId`. Any request that names a different record is
  refused with 403.

### Telegram (`commands.ts`, `menu.ts`, new `worker/src/editor/telegram.ts`)
- **Entry points:** a new `write` command ("Write or update an article on the site")
  and a `🖋 Write on the site` button on its own keyboard row. `WELCOME` is updated.
- **First question:** an inline keyboard (`wr:` callback namespace) with
  *New article*, *Update an article* and *Cancel*.
- **New article:** the bot mints a `crt_` key and replies with the link and the time it
  expires.
- **Update:** reuses the chooser pattern from `publishing/edit-activity.ts`:
  - `loadRecords` with `CHOICES` buttons;
  - an id, slug or link can be typed instead, through a new
    `setPendingWriteTarget` in `drafts/pending.ts`;
  - the lookup uses `findByReference` across `ALL_CHUNKS`.

  It then mints an `upd_` key bound to that record.
- **Other bot flows:**
  - `edit-activity`: for a rich article, the "Body" field replies with an `upd_` link
    instead of offering a plain-text edit.
  - `delete-activity`: also deletes the article's document objects.
- After `deploy-worker`, re-register the bot commands with
  `scripts/set-telegram-webhook.ts`.

### Storage: the article document
- **New, import-free shared module, `rich-doc.ts`.** It holds the schema, the
  validator and the plain-text extraction. Placement follows the
  sharing-code-between-scripts-and-worker memory: no imports, imported with `.js`.
- **What the schema allows:**
  - Nodes: paragraph and heading 2–4 (both with alignment), bullet and ordered lists,
    blockquote, horizontal rule, hard break, and `image {media, alt, caption}`.
  - Marks: bold, italic, underline, strike, a link (https or mailto only), a font
    (from the 6-family allowlist) and a size (small, normal or large).
  - Anything else is rejected. The document is capped at 512 KB and has node-count
    and depth limits.
- **Where the full document lives.** It is stored as its own immutable object,
  `content/articles/<recordId>-<rand>.json`, cached as immutable like the chunks.
- **What the record carries:**
  - `bodyFormat: "rich"`;
  - `doc: "<rand>"`;
  - `media[]`, rebuilt from the document's images in their order;
  - `body`, a plain-text lead of about 3,000 characters cut at a paragraph break.

  Keeping the full document out of the record keeps the feed's chunks small: the feed
  never downloads an article's full text.
  - **Cost of that choice:** anything that reads `body` (a LinkedIn repost, the share
    preview, the Telegram preview) sees the lead, not the whole article.
- **Writes:**
  - New articles use `publishRecord`.
  - Updates use `amendRecord`. They write a new document object and repoint `doc`;
    the old object is left in place, the same way old chunks are.
- **Images dropped by an update:** their derivatives are deleted through
  `media/published.ts`, as the detach flow does.

### Images in the text (reusing the sanitisation pipeline; the Worker still never writes media)
1. `POST /editor/media` (image only, up to 20 MB) first checks the file type with
   `formats.ts` `sniff`.
2. The file is stored as an original in PRIVATE_BUCKET, and a one-file draft is created
   with `editor: {keyHash}` and the key's `activityId`.
3. `dispatchMediaProcessing` runs. GitHub Actions strips EXIF, makes the derivatives
   and calls back through the signed `media-processed` callback.
4. A new branch in `callbacks/media-processed.ts` handles editor drafts. It stores the
   processed URLs on the draft and stops there: nothing is published and no Telegram
   message is sent.
5. The page checks `GET /editor/media/:uploadId` every 5 seconds. Meanwhile it shows a
   "processing…" placeholder, then swaps in the real image. Publish stays disabled
   while any upload is still pending.

- **Expect about 1–2 minutes per image.** That is the cost of not letting the Worker
  write media.
- **Check before relying on it:** `process-media.yml` must not prune
  `media/activity-<id>` when several drafts share one activityId.

### Worker endpoints (`worker/src/editor/routes.ts`, wired in `index.ts`)
- **Endpoints:**
  - `GET /editor/session` returns `{kind, expiresAt, record?, doc?}`. When an `upd_`
    key opens an older article, it is converted into a document: a plain article from
    its paragraphs, a Markdown one through `parseProse`.
  - `POST /editor/media`
  - `GET /editor/media/:id`
  - `POST /editor/publish` takes `{title, summary, eventDate, tags, doc}` and returns
    `{url}`. After publishing, the bot sends the link to `chatId`.
- **Key handling:** the key travels as `Authorization: Bearer`, never in the API URL.
- **CORS:** only the exact SITE_BASE_URL origin is allowed. `contact/cors.ts`
  `guard`/`corsHeaders` are generalised to take the allowed methods and headers,
  rather than copied.
- **Server-side validation:** every image's `src` must point under
  `MEDIA_BASE_URL/media/activity-<activityId>/`.

### Site page (`site/admin/index.html`, `site/src/editor/*.ts`)
- **Route:** `routes.ts` gets `{id: "editor", path: "admin/", …}` with no navigation
  entry. `vite.config.ts` adds `robots noindex` and `referrer no-referrer` to that page
  only.
- **The key:** the page reads `?key=` once, then immediately calls
  `history.replaceState` to remove it from the address bar and history, and keeps it
  in `sessionStorage`.
- **Analytics:** the admin entry does not import `analytics.ts` or `main.ts`, so the
  key and the drafts never reach Amplitude.
- **Dependencies:** pinned `@tiptap/core`, `starter-kit`, `extension-underline`,
  `-link`, `-text-align`, `-text-style`, `-font-family`, `-placeholder`, and a custom
  image node. Vite splits bundles per entry, so the public pages download none of it.
- **What the page shows:**
  - title, summary, date and tags fields;
  - a toolbar with block type, bold/italic/underline/strike, lists, quote, rule, link,
    alignment, the font picker (6 families), size and image;
  - a Preview toggle drawn by the public renderer, so the preview matches the site
    exactly;
  - a local autosave per key (the per-viewer convenience pattern, guarded with
    try/catch);
  - an expiry countdown, and clear messages for an expired or invalid key.
- **Editing area:** it uses the `.prose` classes, so the WYSIWYG view matches the
  article page.

### Public rendering (`site/src/activity.ts`, new `site/src/rich.ts`)
- When `bodyFormat === "rich"`, the article page fetches the document from
  `CONTENT_BASE_URL`.
- `renderRich()` builds it with `createElement` and `textContent` only. Fonts are
  applied only from the allowlist map, and links get `rel="noopener nofollow"`. This
  keeps the no-HTML posture of `prose.ts`.
- Image nodes reuse `articleFigure`, and `placedMedia` keeps those images out of the
  carousel.
- Cards and excerpts keep working unchanged, because they read the plain-text `body`.

### Fonts (`site/src/fonts.ts`, `scripts/upload-fonts.ts`)
- Add `@font-face` entries for Playfair Display, Source Serif 4 and Inter (latin and
  latin-ext, not preloaded) and upload them to the media bucket's `fonts/` folder.
  `npm run fonts:check` verifies them.
- Add Lora at 700, so bold Lora is not synthesised.
- A browser downloads a face only when text uses it, so pages that don't use these
  fonts pay nothing.

## Tests
- **Worker:**
  - keys: minting, the 4-hour expiry, the bound `crt_` key, and an `upd_` key refused
    on another record;
  - the `rich-doc` validator: unknown nodes or marks, `javascript:` links, fonts off
    the allowlist, foreign image hosts, oversized documents;
  - CORS and method handling;
  - create, then publish again with the same `crt_` key (amends, does not duplicate);
  - the editor branch of `media-processed`;
  - the `/write` flow and the menu (extending `menu.test.ts`);
  - `edit-activity`'s rich body redirect.
- **Site (happy-dom):** `renderRich` output and its escaping; the editor removing the
  key from the URL.

## Verification
1. `npm test` in `worker/` and `site/`, plus typecheck and build.
2. Run the Worker and the site locally (`VITE_WORKER_BASE_URL` pointed at the local
   Worker) and test in a real browser through Claude in Chrome:
   - open a minted key and check the URL is stripped;
   - apply each kind of formatting;
   - pick fonts and check they render on the public page;
   - check that expired and wrong-record keys are refused.
3. Ship end to end:
   - create the board item and the wiki page;
   - branch, PR, squash-merge, then the production gate;
   - `fonts:upload` and `fonts:check`;
   - re-register the bot commands.
4. A live test that only you can do (from Telegram) once deployed: press
   `🖋 Write on the site`, then New article, write something with two fonts and one
   image, and publish. Then use Update on that article.
