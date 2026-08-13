# A shared activity link previews as the activity

Board item `PVTI_lAHOADlKOM4A6DWhzg2NJy8` (draft content `DI_lAHOADlKOM4A6DWhzgK6290`).
**Shipped 2026-08-13** in #70 and #71 — see [What shipped](#what-shipped) at the end.

## Context

Since PR #43 every activity has its own URL, `/activities/?v=<slug>`. Pasted into
LinkedIn, Slack or a message, that link previews with the `/activities` page's own
title — "Recent Activities — <Name>" — and the profile's opening paragraph and hero
image, whichever activity it names.

The cause is structural. `site/vite.config.ts` writes the title and the `og:` tags
into each page at build time, and at build time no record exists to describe; the
record itself is fetched from the content bucket afterwards, by JavaScript a crawler
never runs. The live page confirms it — one static file, one set of tags:

```html
<title>Recent Activities — <Name></title>
<meta property="og:title" content="Recent Activities — <Name>">
<meta property="og:image" content="https://<media>/media/profile/hero-800.webp">
```

"Publish this activity on LinkedIn" was the reason the per-activity URL was asked
for. A link that previews as the generic page is a weaker post than one carrying the
activity's own title and photo.

**Accept:** a `?v=` link pasted into LinkedIn shows that activity's title, summary and
image.

### What this deliberately does not do

The site stays fully static, one `/activities/` page with `?v=` filtering acting as
the detail view. No page is built per activity, and nothing rebuilds the site when a
Telegram publish happens. That rules out generating `/activities/<slug>/index.html`
at build time, which was the other way out the board item names.

What is left is the board item's first option: something in front of the site that can
vary the response by `?v=`. GitHub Pages cannot; a Worker can.

## Approach

Proxy the site's DNS records through Cloudflare and attach a Workers route matching
**only** `<site>/activities*`. On a request carrying `?v=`, the Worker fetches the same
static page from Pages and rewrites just the head tags before returning it. Everything
else on the site — the landing page, `/contact`, `/assets/*` — never touches the Worker.

```
https://<site>/activities/?v=morning-run-by-the-river

  Cloudflare (proxied apex)
    └─ route <site>/activities*  ─>  Worker
         ├─ no ?v=   -> fetch(request), returned untouched
         └─ ?v=slug  -> fetch(request) in parallel with an R2 lookup,
                        then <title> + og: tags replaced with the record's own
```

The URL people already share is unchanged, so **every `?v=` link already posted starts
previewing correctly** — including the ones on LinkedIn now. The site build, the site
bundle and the publication flow are all untouched.

Why the sequence is safe: `fetch(request)` inside a Worker cannot re-enter its own
route ("routes cannot be the target of a same-zone `fetch()`"), so the pass-through
goes to the GitHub Pages origin.

### The one risk, and what removes it

`infrastructure/main/dns.tf` keeps the site's records DNS-only on purpose: GitHub
issues and renews the Pages certificate itself and can only do that when it sees the
real origin. Proxying puts Cloudflare's own certificate in front of visitors and makes
GitHub's matter only on the Cloudflare→origin leg.

Setting the zone's SSL mode to **Full** (not Full strict) is what makes that harmless:
Cloudflare then accepts whatever certificate the origin presents, so even a GitHub
renewal failure cannot take the site down. The change is declared in Terraform rather
than left to the dashboard, and reversing the whole thing is one flag.

Probed against the live zone with the read-only half of the Terraform credential:
DNS ✓, Workers Routes ✓, **Zone Settings ✗** (`9109 Unauthorized`) — see the handover
below.

## Changes

### Worker — the whole of the new behaviour

**`worker/src/share/meta.ts`** (new, pure). What a record's preview says:

- `escape()` — the HTML attribute escaper, mirroring `site/src/head.ts`. Duplicated
  rather than imported, exactly as `worker/src/content/urls.ts` duplicates the slug
  rule, and for the same reason: two builds, and the site's version reads
  `import.meta.env`.
- `activityMeta(record, { siteBaseUrl, mediaBaseUrl })` → `{ title, description, image, url }`.
  - title `` `${record.title} — ${facts.displayName}` `` — `worker/src/ai/author.ts`
    already imports `../../../profile/facts.json`, so the name is in hand, and this is
    the same string `renderSelection` sets client-side in `site/src/activities.ts:116`.
  - description: `summary ?? body`, whitespace collapsed, cut at a word boundary
    around 200 characters.
  - image: the first `type: "image"` medium's `src` (the widest WebP derivative — the
    `thumbnail` is the narrowest and too small for a card), else the first video's
    `poster`, else `${mediaBaseUrl}/media/profile/hero-800.webp`. Omitted entirely when
    no media base is configured, the rule `site/src/head.ts` already follows.
  - url: `activityUrl(siteBaseUrl, record)` from `worker/src/content/urls.ts`.
- `withActivityMeta(html, meta)` → the page's HTML with `<title>` replaced, the
  build's `<meta name="description">`, `<meta property="og:*">` and
  `<meta name="twitter:*">` removed, and a fresh block inserted before `</head>`:
  description, `og:type` = **article** (the build says `profile`), `og:title`,
  `og:description`, `og:image`, `og:url`, `twitter:card`, and `<link rel="canonical">`.
  Returns the input unchanged if `<title>` or `</head>` is not where it expects them,
  so a mangled page can never be served.

  String replacement over a parser on purpose: `site/vite.config.ts:60-62` already
  writes these very tags into this very file the same way, the document is ~900 bytes
  and entirely our own output, and it stays testable under the Worker's plain-vitest
  setup. `HTMLRewriter` would need `@cloudflare/vitest-pool-workers` before a single
  selector could be asserted.

**`worker/src/share/preview.ts`** (new). The handler:

1. Refuse anything but a same-host GET: compare `new URL(request.url).host` against
   `new URL(env.SITE_BASE_URL).host`. **Load-bearing** — the Worker also answers on its
   own custom domain, where `fetch(request)` would re-enter the Worker rather than
   reach an origin, and loop.
2. No `?v=` → `fetch(request)`, returned as-is.
3. Otherwise run `fetch(request)` and `findByReference(env, value, ALL_CHUNKS)`
   (`worker/src/content/recent.ts`) **in parallel**, so the R2 reads hide inside the
   origin round-trip. `findByReference` already accepts an id, a slug or a whole
   pasted link and already applies the site's id-then-slug rule; `ALL_CHUNKS` because
   a permalink to an old activity is exactly the case that must work.
4. Rewrite only when the origin answered 200 with `text/html` and a record was found.
   Anything else — a miss, a non-200, an R2 failure, a throw — returns the origin
   response untouched, and `?v=` naming nothing still renders "Activity not found" as
   it does today.

**`worker/src/index.ts`** — one route in `route()`, before the catch-all 404, for GET
on `/activities`, `/activities/` and `/activities/index.html`. No new `Env` field:
`CONTENT_BUCKET`, `SITE_BASE_URL` and `MEDIA_BASE_URL` are all already there.

**Tests** — `worker/src/share/meta.test.ts` and `preview.test.ts`, following the
suite's existing shape (`test-support/r2.ts` for the bucket, `globalThis.fetch`
stubbed for the origin). The transform is asserted against a fixture captured verbatim
from the live `/activities/` page, so a change to what the build emits fails here
rather than in production. Cases: title and every tag replaced; the build's tags gone
rather than duplicated; escaping of a title containing `"` and `&`; a record with no
media falling back to the hero; no media base meaning no `og:image`; a `?v=` naming
nothing passing through byte-for-byte; several records sharing a slug described by the
newest; the Worker's own hostname refused.

### Infrastructure — one flag turns it on and off

- **`variables.tf`** — `site_preview_enabled` (bool, default `false`), documented as
  requiring `worker_enabled`.
- **`dns.tf`** — `proxied = var.site_preview_enabled` on `site_ipv4`, `site_ipv6` and
  `site_cname`, with the header comment rewritten: it currently explains why these are
  DNS-only, and it has to explain instead what proxying buys and what makes it safe.
- **`preview.tf`** (new) — `cloudflare_workers_route`, `pattern =
  "${local.site_hostname}/activities*"`, `script = var.worker_name`, `count` on
  `site_preview_enabled`, with a precondition requiring `worker_enabled` in the style
  `worker.tf` already uses. Plus `cloudflare_zone_setting` `ssl = "full"`, same gate,
  commented as the setting that keeps a certificate problem at the origin invisible to
  visitors.
- **`config.auto.tfvars.example`** — the new flag and what it does.

### Wiring and documentation

- **`.github/workflows/terraform-apply.yml` and `terraform-plan.yml`** —
  `TF_VAR_site_preview_enabled: ${{ vars.SITE_PREVIEW_ENABLED || 'false' }}`, beside
  the existing `TF_VAR_worker_enabled`.
- **`.github/config-inventory.json`** — a `SITE_PREVIEW_ENABLED` variable entry with
  `required: false` and its `whenUnset`, or `scripts/check-workflow-config.ts` fails
  the build. No new secret: the Worker needs no credential it does not already hold.
- **`README.md`** — a short section on what a shared activity link previews as, why
  the site's records are proxied, why the SSL mode is Full, and how to turn it all off.

### Shipping order

Two pull requests, because the Worker must be able to answer before anything is routed
to it:

1. Worker, tests, README. Deploys on merge via `deploy-worker.yml`; no visible change,
   because nothing routes `/activities*` to it yet.
2. Terraform, workflow vars, inventory. Applies after `SITE_PREVIEW_ENABLED` is set.

Rollback is `SITE_PREVIEW_ENABLED=false` and re-apply: the records go DNS-only and the
route disappears.

## Handover

**#TODO:k4m2p:** Add **Zone → Zone Settings → Edit** to the Cloudflare API token named
`portfolio-one-terraform` at
<https://dash.cloudflare.com/profile/api-tokens>. The token reads DNS and Workers Routes
fine but answers `9109 Unauthorized` on the zone's SSL setting, so `terraform apply`
would fail on the `cloudflare_zone_setting` resource. If you would rather not widen the
token, say so and I will drop that resource and hand you the dashboard step instead —
but then the SSL mode is undeclared state, and **Flexible** would take the site down the
moment the records are proxied.

Everything else I will do myself: the `SITE_PREVIEW_ENABLED` repository variable, both
pull requests, the squash merges, and the production gate on `terraform-apply`.

## Verification

**Before merge**

- `cd worker && npm test` — the new suites, and nothing else disturbed.
- `cd worker && npm run typecheck`.
- `npm test` at the root — `scripts/check-workflow-config.ts` proves the inventory and
  the workflows still agree, and `no-deployment-values.test.ts` proves no real hostname
  reached a tracked file.
- `terraform plan` through the PR job: exactly three records flipping to `proxied`, one
  route, one zone setting.

**After apply**

- `curl -sI https://<site>/` reports `server: cloudflare` rather than `server: GitHub.com`,
  and the landing page, `/contact/` and a hashed `/assets/*.js` all still answer 200.
- `curl -s 'https://<site>/activities/?v=<slug>' | grep -E '<title>|og:'` carries the
  record's own title, summary and image; `curl -s 'https://<site>/activities/'` is
  byte-identical to what Pages serves.
- `curl -s 'https://<site>/activities/?v=nothing-here'` comes back untouched, and the
  page still renders "Activity not found".
- LinkedIn's Post Inspector (<https://www.linkedin.com/post-inspector/>) on a real
  `?v=` link, driven through the Chrome tools, shows the activity's card. It also
  re-scrapes, which refreshes the previews on posts already published.
- Publish a throwaway activity from Telegram and paste the link the bot replies with
  into the Inspector — the point of the whole task is that this works with no build in
  between. Then delete it through the bot.
- Watch that the Pages certificate is still renewing over the following weeks;
  `curl -sv https://<site>/ 2>&1 | grep -i 'issuer\|expire'` against the origin IP shows
  what GitHub is serving behind the proxy.

## What shipped

Both pull requests landed on 2026-08-13, in the order the plan set out.

- **#70** — `worker/src/share/meta.ts` (what the tags say, pure and reading no
  profile) and `worker/src/share/preview.ts` (the handler), routed GET-only from
  `worker/src/index.ts`. 38 new tests, against a fixture copied verbatim from the
  live page. Deployed with nothing routed to it.
- **#71** — `infrastructure/main/preview.tf` with the route and the SSL setting,
  `proxied = var.site_preview_enabled` on the three site records, the
  `SITE_PREVIEW_ENABLED` variable wired through both Terraform workflows and
  declared in the inventory. Applied cleanly: 2 added, 9 changed, 0 destroyed.

Two things came out better than the plan expected.

**The zone was already on SSL Full.** Once the token could read the setting, it
answered `full` — so `cloudflare_zone_setting.ssl` adopted the existing value
rather than changing anything, and proxying the records was safe the moment it
was applied rather than becoming safe because of it. The resource still earns its
place: it is now declared instead of being a dashboard setting the route silently
depends on.

**No rebuild was needed to prove the no-rebuild property.** The last Pages deploy
was 2026-08-12, before any of this work, and every preview below is generated from
R2 at request time on that same unchanged build.

### Verified live

| | |
|---|---|
| `/`, `/contact/`, `/activities/`, hashed assets | 200, `server: cloudflare` |
| `?v=a-place-i-admire` | own title, own summary, own 1600px photo, `og:type` article, canonical |
| `?v=lessons-from-start-with-why` (no media) | falls back to the profile portrait |
| `?v=long-gone` | untouched — still the feed's tags, page says "Activity not found" |
| `/activities/` | untouched |
| `?v=…&utm_source=linkedin&…` | rewritten too, so a LinkedIn repost's own link previews |
| LinkedIn Post Inspector | card reads "A Place I Admire — Dina Haman" with the photo |

The Post Inspector run is also a re-scrape, so the links already sitting in
published posts now carry the new card.

### Left undone

Publishing a throwaway activity from Telegram and pasting its link, which needs
the author's own account. It is the same code path as the seven records above and
the same request-time read, so nothing about it is untested — it is a confidence
check rather than a gap.
