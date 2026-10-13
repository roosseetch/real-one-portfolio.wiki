# Reusable Static Portfolio — wiki

- **[Implementation Plan](Implementation-Plan)** — context, architecture decisions, the phase-by-phase task breakdown with acceptance criteria and dependencies, risks, open questions, and the end-to-end verification list.
- **[Implement the Classical Design](Implement-the-Classical-Design)** — the approved plan for rebuilding the site on the Claude Design "Classical" system: fonts on R2 with a Google Fonts fallback, the new palette, and the section-by-section rework of all three pages.
- **[Activity Link Previews](Activity-Link-Previews)** — why a shared `/activities/?v=` link previewed as the whole page, and the Worker route in front of the site that makes it preview as the activity.
- **[Body Text Sizing and Hobby Copy](Body-Text-Sizing-and-Hobby-Copy)** — the approved plan for reading About, Activities and Experience at one body size, and for replacing the hobby descriptions with the authored copy from the Claude Design project.
- **[Full-Size Photographs and the Lightbox](Full-Size-Photographs-and-the-Lightbox)** — why site photographs read worse than the same photograph in Telegram, the full-screen viewer on black, and the masthead monogram's divider.
- **[Serving the AVIF Derivatives](Serving-the-AVIF-Derivatives)** — why every AVIF the pipeline writes was encoded, uploaded and never fetched, the `<picture>` rework across both emission paths, and the Rust binary that replaces the Python and AWS-CLI uploaders.
- **[Write Articles on the Site](Write-Articles-on-the-Site)** — the approved plan for an `/admin/` editor reached through a 4-hour `crt_`/`upd_` link from the bot: Tiptap with fonts and in-text images, articles stored as validated JSON documents, images still sanitised by GitHub Actions.

Task status is not kept here. What is planned, in progress and done lives on the project board, and the repository's README covers deployment and day-to-day operation.
