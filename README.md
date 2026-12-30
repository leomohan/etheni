# THENI (தேனீ) — Phase 1 restoration build

A lightweight, static HTML/CSS/JavaScript website prepared for Cloudflare Pages.

## Current build scope

This is the first working restoration build, not a declaration that the archive is complete. It includes:

- A warm, colourful, light-only honeybee literary identity.
- The newly generated Theni banner logo at `assets/images/theni-logo-banner.png`.
- Responsive homepage and navigation.
- Six planned literary categories.
- Archive browsing, category filtering and client-side search.
- Individual article pages driven by `data/articles.json`.
- Source links and explicit recovery-status labels.
- A recovery-status page and a historical timeline page.
- Tamil Unicode content and Noto Tamil font loading with system fallbacks.

## Important content-fidelity note

The current catalogue contains 45 records: 7 full-text recoveries, 6 partial-text recoveries, 1 linked-content-pending record, 14 poems whose text remains unavailable, and 17 Amazon-published novel records. These statuses are intentionally explicit; do not promote an entry to full recovery until its complete ending and author credit have been verified against the source.

The Wix archive is the authoritative historical source. The owner confirms that material formerly represented on Google Sites was recreated in Wix, so Google Sites is retained as provenance rather than treated as a separate recovery target. See `data/recovery-inventory.csv` for the current recovery register.

## Local preview

Because the site loads JSON with `fetch()`, preview it through a local HTTP server rather than opening `index.html` directly.

With Python 3:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Cloudflare Pages deployment

This is a plain static site; no build command is required.

1. Create or select a Cloudflare Pages project.
2. Upload the contents of this folder, or connect the Git repository containing it.
3. For direct upload, use the folder containing `index.html` as the site root.
4. For Git integration, set the build command to blank and the output directory to `/` (or the repository root, depending on the project layout).
5. Deploy and test the homepage, archive, article pages and recovery page.

No server-side runtime or Node build step is required.

## Content data model

`data/articles.json` is the canonical article catalogue. Each record includes:

- `id`, `title`, optional `subtitle`
- `author`
- `category` and `legacySection`
- `source` and `sourceUrl`
- `status`
- optional `body`, `featured`, and `notes`

Supported status values currently used:

- `full_text_recovered`
- `partial_text_recovered`
- `metadata_and_partial_text_recovered`
- `links_recovered_content_pending`
- `link_only_source_unavailable`

Preserve original spelling, punctuation, author attribution and paragraph sequence. Do not silently normalize Tamil text. When duplicate candidates are found, compare the complete source text before merging. If content differs, retain both versions and document the relationship.

## Next restoration tasks

1. Exhaustively crawl every Wix navigation destination and all nested article links.
2. Recover all individual Google Sites poetry, story, film-review and novel destinations.
3. Recover images and other original assets where accessible and establish their provenance.
4. Compare article bodies to identify exact duplicates and variant editions.
5. Complete the inventory and update each recovery status.
6. Run Tamil rendering, link, keyboard navigation and mobile layout checks.

## Project principle

Restore faithfully first. Phase 2 expansion is out of scope for this build.


## Restoration update — current pass

- Public brand: **e-Theni**; original magazine identity: **தேனீ**.
- Added partial, source-derived excerpts for ten Wix articles. These are explicitly labelled as excerpts and are not presented as complete works.
- Expanded the poetry index into 14 individually tracked poem records, preserving the titles and author attributions shown on the original Wix poetry page.
- The linked Classic Google Sites poetry URLs currently return inaccessible errors through the available retrieval route. Their text remains unrecovered and has not been fabricated.
- Continue checking the original Wix and Google Sites sources, including linked novel and film-review material, before declaring restoration complete.


## Restoration update — 29 December 2026

This update adds the newly recovered Wix story **உறைந்த உறவுகள்**, the original About-page historical text, the legacy recommended-links directory, and all 15 titles listed on the original novel page. The novel records are catalogue entries only: linked Google Docs could not be read in this pass, and external publication records are not treated as recovered full text.

New data files: `data/about-original.json` and `data/legacy-links.json`. The master recovery register remains `data/recovery-inventory.csv`. All recovered content remains subject to final line-by-line comparison with the original source.


Branding: public brand is **e-Theni**, tagline **இனிய தமிழ் இலக்கிய வலைதளம்**. The approved honeybee-reading-a-book artwork remains unchanged as the master logo.

## Novel catalogue update

The `நாவல்கள்` section uses the Amazon Kindle links supplied in `Tamil Novels.xlsx` as the current publication destinations; the obsolete Google Books URLs have been replaced. The catalogue contains the 15 titles from the historical Wix novel list plus the two additional titles in the spreadsheet. The listing for `மண் வாசம் மாறாத விளையாட்டுகள் வாழ்வியல் நெறிகள்` is retained with its spreadsheet genre value (`General`). These are publication links, not manuscript-text recovery records.


## Restoration operating decisions — 30 December 2026

- The Wix archive (`https://maakimo.wixsite.com/etheni/`) is the authoritative source for historical content. The owner confirms that material formerly represented on Google Sites was recreated in Wix; Google Sites is historical provenance, not a separate recovery target.
- Novels are catalogue/publication records linked to the Amazon editions supplied by the owner. They are not manuscript-text recovery tasks.
- Historical film reviews are intentionally not being restored because they have aged. The `திரைப்பட விமர்சனம்` category now displays a fresh editorial message for forthcoming reviews of recent films.
- The `புதிய படைப்புகள்` landing page is available at `new-writing.html`. New work by the site owner is credited as **மோகன் கிருட்டிணமூர்த்தி**. Guest work requires explicit contributor permission and confirmed attribution. No unpublished manuscript content has been fabricated or added.
- The recovery-status page and its navigation links remain visible until restoration acceptance criteria are met. Remove the navigation link only after 100% restoration and final QA.
