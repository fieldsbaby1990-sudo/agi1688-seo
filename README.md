# AGI1688 Guides (seo.agi1688.com)

Static editorial site of **AGI1688** (agi1688.com) — plain-English guides on AI comic generators, all-in-one AI platforms, Claude models and AI writing. Hosted on GitHub Pages at `https://seo.agi1688.com/`.

## Structure

- `index.html` — home + guide index (CollectionPage JSON-LD)
- `/<topic>/index.html` — one guide per directory, self-canonical
- `about/` — who publishes this site, disclosure, contact
- `methodology/` — how sources, prices and updates are verified
- `robots.txt`, `sitemap.xml`, `llms.txt`, `feed.xml`, `404.html`
- `CNAME` — `seo.agi1688.com` (do not edit)
- `a8f3c2e1d4b74f6a9c0e5d2b1f8a7c6e.txt` — IndexNow key (do not edit)

## Publishing

1. Edit pages on a branch and open a PR; never push directly to `main` for large changes.
2. Merging to `main` deploys automatically via GitHub Pages (CNAME → `fieldsbaby1990-sudo.github.io`).
3. After deploying changed URLs, notify search engines:
   `curl "https://api.indexnow.org/indexnow?url=https://seo.agi1688.com/about/&key=a8f3c2e1d4b74f6a9c0e5d2b1f8a7c6e"`
4. Submit `https://seo.agi1688.com/sitemap.xml` in Google Search Console (domain property) and Bing Webmaster Tools.

## Content rules

- Brand: **AGI1688** (`AI Model Hub` only as an alternate name in Organization JSON-LD). Titles end with `| AGI1688`. Author is **AGI1688 Editorial Team**.
- Numbers: say **220+ AI models** (matches the live Model Square "220 models enabled"). Never mix 221+/500+ into copy.
- Prices: only official list prices, checked against the provider's official docs on the date shown on the page; every pricing guide lists its sources with an access date.
- Free claims: AGI1688 offers free trial credit for new users; do not claim "no credit card" or "unlimited free".
- Structured data: one `Organization` (`https://agi1688.com/#organization`), one editorial `Organization` (`https://seo.agi1688.com/#organization`), `WebSite`, `Article`, `BreadcrumbList`, `FAQPage` (must match visible Q&A). No fake `aggregateRating`.
- New pages must be added to `sitemap.xml`, `llms.txt` and the home index.
- No paid rankings, no fabricated benchmarks, no near-duplicate fan-out pages.

## Contact

Corrections: open an issue in this repository. Product: https://agi1688.com/
