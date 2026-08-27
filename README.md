# White Local SEO UK Build

This package contains the UK country build requested in the supplied brief.

## Included

- Homepage
- About
- Contact
- 9 service pages
- Topical Authority
- Industry mother page with 22 supplied industries
- Location mother page with 8 supplied UK cities
- Blog index
- CTA hook review file
- Primary keyword research summary
- Automated HTML audit report

## Intentionally not fabricated

1. The deployed satellite domain was not supplied. Canonical and `og:url` values are therefore omitted. A production sitemap and robots sitemap line cannot be finalised honestly without that domain.
2. The brief says there are five supporting blog titles, but the five titles are not present in the uploaded text. Those posts are therefore not invented.
3. No UK street address, postcode, awards, certifications, client names, review links, or guaranteed outcomes were invented.

## Route note

Industry and city cards use the exact supplied child slugs. Those child content pages were not listed among the 16 top-level HTML pages to build, so this package does not fabricate them.


## Folder-based routing update

All public page links now use clean root-relative folder URLs. Physical pages use nested `index.html` files.
The package includes UK city and industry child pages so the linked grids resolve without intentional 404s.
Before deployment, replace every `{{SITE_ROOT}}` token with the deployed satellite origin.
See `route-inventory.txt`, `routing-audit-summary.txt`, and `routing-audit.json`.
