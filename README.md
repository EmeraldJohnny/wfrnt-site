# Wild Frontier, LLC. (`wfrnt.com`)

Static single-page corporate website covering **IT & Software Consulting** and **Music Publishing Administration**.

## Files

- `index.html` — Self-contained responsive single-page website (English)
- `CNAME` — Custom domain configuration for GitHub Pages (`www.wfrnt.com`)
- `.nojekyll` — Disables Jekyll processing on GitHub Pages
- `robots.txt` — Search engine crawl rules
- `sitemap.xml` — Sitemap for search engines

## Before Publishing

1. **Email Address**: `index.html` currently uses `contact@wfrnt.com` (to reduce direct inbox spam).
   - Either create `contact@wfrnt.com` as an alias in Google Workspace Admin Console (`Directory > Users > Add alternate emails`), **or**
   - Replace all 3 occurrences of `contact@wfrnt.com` in `index.html` with your preferred email address.
2. **Establishment Year / Copy**: Confirm `Est. 2012` (based on domain registration year) and review service descriptions.
3. **Optional Link**: The `DailyDebits` callout links to `https://www.dailydebits.com/`. Remove or edit that block in `#consulting` if you prefer not to cross-link it.

## Deploy with GitHub Pages

1. Create a new GitHub repository (e.g., `wfrnt-site`, public for free GitHub Pages).
2. Upload all files in this folder to the repository root (`main` branch).
   ```bash
   git init
   git add .
   git commit -m "Initial wfrnt.com website"
   git branch -M main
   git remote add origin https://github.com/<YOUR_USERNAME>/wfrnt-site.git
   git push -u origin main
   ```
3. In GitHub: **Settings > Pages > Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: `main`, Folder: `/ (root)` → **Save**
4. Confirm **Custom domain** shows `www.wfrnt.com` (picked up automatically from `CNAME`) and check **Enforce HTTPS** once DNS propagates.

## DNS Settings (Enom via Google Admin Console)

> **Important:** Do **not** modify or delete `MX`, `SPF`, `DKIM`, or `DMARC` TXT records — doing so will disrupt `@wfrnt.com` email delivery in Google Workspace.

Update **only** the Web (`CNAME` and `A`) records:

| Type | Host / Name | Value | Purpose |
| :--- | :--- | :--- | :--- |
| `CNAME` | `www` | `<YOUR_USERNAME>.github.io.` | Points `www.wfrnt.com` to GitHub Pages |
| `A` | `@` | `185.199.108.153` | Apex domain `wfrnt.com` → GitHub Pages (redirects to `www`) |
| `A` | `@` | `185.199.109.153` | Apex domain fallback |
| `A` | `@` | `185.199.110.153` | Apex domain fallback |
| `A` | `@` | `185.199.111.153` | Apex domain fallback |

Optional IPv6 (`AAAA`) records (recommended if Enom DNS supports them):
`2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`

*(Save `www.wfrnt.com` in GitHub Settings > Pages **before** switching DNS to prevent unclaimed subdomain takeover, and remove any conflicting old `A` records for `@` or old `CNAME` for `www` pointing to `ghs.googlehosted.com`.)*

## Alternative: Deploy via Cloudflare Pages (Connected to GitHub)

If you want faster global CDN caching, preview URLs for every commit, and easy apex domain handling:

1. Push this folder to GitHub (private repository is fine on Cloudflare Pages free tier).
2. In Cloudflare Dashboard: **Workers & Pages > Create > Pages > Connect to Git**.
3. Select the repository (`Framework preset`: None, `Build command`: blank, `Build output directory`: `/`).
4. Add custom domains `wfrnt.com` and `www.wfrnt.com`, then follow the displayed DNS instructions.
