# BAXORA

Static cashback website. No build step, backend or database.

| File | Purpose |
|---|---|
| `index.html` | The whole site: pages, styles, scripts, icons, fonts |
| `vercel.json` | Direct page URLs and security headers |
| `og.png` | Social-sharing image (platforms need a real image file) |
| `robots.txt`, `sitemap.xml` | Search engines |

## Before going live
1. Edit `SITE` near the top of the script in `index.html` with genuine business details.
   Until `email` or `formEndpoint` is set, **the contact form cannot reach you**.
2. Add real offers to `OFFERS`. Only offers with `merchant` and `rate` show; expired ones are hidden.
3. Have a lawyer review the four policy pages, including whether the e-commerce grievance rules apply to you.
4. Keep `launched: false` until accounts, tracking and withdrawals actually work. At launch, also
   rewrite the "not open yet" wording in the policies and publish the withdrawal conditions.

This site does not track purchases, hold balances or pay anyone. Those need a backend
and affiliate-network integration. An offer link records sales only if it is your
network's tracking link, and it cannot attribute them to individual users by itself.

## Deploy on Vercel
- Dashboard: Add New > Project, import a Git repository containing these files
  (or run `npx vercel --prod` inside this folder). Framework preset: **Other**.
  Leave build command and output directory empty.
- Domain: Project > Settings > Domains, add `baxora.in` and `www.baxora.in`,
  set the DNS records Vercel shows, and redirect `www` to the apex. HTTPS is issued automatically.
- Using a different domain? Replace `https://baxora.in` in `index.html`, `robots.txt` and `sitemap.xml`.

## After deploying
Open `/offers` and `/privacy` directly and refresh, check `/og.png` loads,
submit the contact form, and confirm the browser console is clean.

## Fonts
Bitter and DM Sans (SIL Open Font License 1.1), subset and embedded.
