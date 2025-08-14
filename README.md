# 4gk.us (Parking Page on Cloudflare Pages)

Static "no public services" landing page with aggressive bot blocking.

## Deploy to Cloudflare Pages
1. Create new GitHub repo `4gk-us` and push these files.
2. In Cloudflare Pages: **Create Project → Connect to GitHub → `4gk-us`**.
3. Build settings: **Framework preset** = None; **Build command** = (empty); **Build output directory** = `/`.
4. In Cloudflare DNS, map the apex `4gk.us` to the Pages project.
5. In SSL/TLS → Edge Certificates: enable **Always Use HTTPS**. (Optional) enable HSTS (without preload unless you intend to preload apex + subdomains).

## Files
- `index.html` — minimal static page.
- `robots.txt` — disallow all crawlers (explicit and wildcard).
- `_headers` — strict security headers and X-Robots-Tag.
- `_redirects` — return 404 for all non-root paths while serving the same page.
