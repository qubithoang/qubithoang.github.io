# HoangTD SEO update

## Files
- `index.html`: English homepage, canonical `/`, hreflang links, metadata and JSON-LD.
- `vi/index.html`: Vietnamese homepage at `/vi/`.
- `sitemap.xml`: lists both language URLs with reciprocal hreflang.
- `robots.txt`: allows crawling and advertises the sitemap.
- `favicon.svg`, `assets/og-hoangtd.png`, `assets/apple-touch-icon.png`: brand assets.

## Deploy
Upload the contents of this folder to the document root of `hoangtd.site`, preserving the `vi/` and `assets/` directories.

Expected URLs:
- https://hoangtd.site/
- https://hoangtd.site/vi/
- https://hoangtd.site/robots.txt
- https://hoangtd.site/sitemap.xml

The language switch now navigates between crawlable URLs; it no longer swaps text only in client-side state.

## Important
- Keep HTTPS and the non-www hostname as the canonical host. Configure server redirects from HTTP and `www` to `https://hoangtd.site/`.
- After deployment, verify both page URLs and sitemap in Google Search Console.
- No GitHub/LinkedIn `sameAs` links were added because the source package did not contain verified profile URLs.
- Detailed project case studies were not invented; they need verified architecture, implementation and outcome details.
