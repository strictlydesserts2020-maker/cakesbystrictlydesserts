# Cakes by Strictly Desserts

Single-file website for **Cakes by Strictly Desserts** — luxury custom cakes in Anna Nagar, Chennai. Browse categories, add to cart, customise a cake, and order via WhatsApp.

## Files

| File | What it is | Needed for |
|------|-----------|------------|
| `index.html` | The whole website (HTML + CSS + JS in one file) | Everything |
| `_headers` | Security headers config | Netlify / Cloudflare Pages |
| `vercel.json` | Security headers config | Vercel |
| `robots.txt` | Tells search engines what to crawl | SEO |
| `sitemap.xml` | Lists pages for search engines | SEO |
| `.gitignore` | Files Git should ignore | Housekeeping |

You can run the site by just opening `index.html` in a browser — there is no build step and no server needed.

## Upload to GitHub

1. Create a new repository on github.com (e.g. `cakes-by-strictly-desserts`). Leave it empty (no README).
2. On the repo page, click **Add file -> Upload files**.
3. Drag in ALL the files from this folder (`index.html`, `_headers`, `vercel.json`, `robots.txt`, `sitemap.xml`, `.gitignore`, `README.md`).
4. Click **Commit changes**.

## Hosting — pick ONE

### Option A: Cloudflare Pages or Netlify (recommended)
These honor the `_headers` file, so ALL the security protections (CSP, clickjacking, HSTS) are active.
- **Cloudflare Pages:** dash.cloudflare.com -> Pages -> Connect to Git -> pick your repo -> Build command: *(leave blank)* -> Output directory: `/` -> Deploy.
- **Netlify:** app.netlify.com -> Add new site -> Import from Git -> pick your repo -> Deploy (no build settings needed).

### Option B: Vercel
Honors `vercel.json`. vercel.com -> Add New Project -> import the repo -> Deploy (Framework preset: **Other**).

### Option C: GitHub Pages (simplest, but weaker)
Repo **Settings -> Pages -> Source: Deploy from a branch -> `main` / root -> Save.**
Note: GitHub Pages does NOT support custom headers, so `_headers`/`vercel.json` are ignored there. The in-page meta CSP still applies, but `X-Frame-Options` and HSTS will not. Fine for a quick preview; use Option A/B before taking real orders.

## Before you go live — update these

Open `index.html`, `robots.txt`, and `sitemap.xml` and replace `https://cakesbystrictlydesserts.com/` with your real domain (or your `username.github.io/repo/` URL). In `index.html` the lines to update are the `canonical`, `og:url`, `og:image`, and the `url`/`image` inside the JSON-LD block near the top.

## Good to know
- Orders are sent as a pre-filled WhatsApp message to **+91 72990 47979** — you confirm and take payment manually. There is no online payment yet.
- The "Local editor" (visit `#manage-sd`) edits category tiles on YOUR device only; changes are not published to visitors. To manage products/categories for real, you'll need a backend (Supabase + Next.js recommended).
