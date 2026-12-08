# ggvizuals.com

Static site for GGVizuals, hosted on Cloudflare Pages.

## Deploy on Cloudflare Pages
1. Cloudflare dashboard → Workers & Pages → Create → Pages → Connect to Git → pick this repo.
2. Framework preset: **None**. Build command: *(leave empty)*. Build output directory: `/`.
3. Deploy, then add `ggvizuals.com` under the project's **Custom domains** tab.

## Files
- `index.html` – the site
- `404.html` – not-found page (Cloudflare serves it automatically)
- `_headers` – security and caching headers
- `_redirects` – URL redirects
- `robots.txt`, `sitemap.xml` – SEO
- `Photos and Videos/` – media used by the page (add it to the repo)

Note: Cloudflare Pages rejects any single file over 25 MiB, so compress large videos or host them elsewhere (e.g. Cloudflare Stream / R2).
