# Deploying napocalypsesolutions.com

The site is a single self-contained file: `index.html`. No build step, no dependencies.
Pick ONE host below. Both are free. **Do not stack them** — DNS can only point at one.

Current Porkbun DNS (set at purchase / email forwarding — leave the MX/TXT records alone in both options):

- `ALIAS  @   -> uixie.porkbun.com` (Porkbun parking/Link-in-Bio) — **replace this**
- `CNAME  *   -> uixie.porkbun.com` — **replace or delete this**
- `MX     @   -> fwd1.porkbun.com` (priority 10) — **KEEP** (email forwarding)
- `MX     @   -> fwd2.porkbun.com` (priority 20) — **KEEP**
- `TXT    @   -> v=spf1 include:_spf.porkbun.com ~all` — **KEEP**

---

## Option A — GitHub Pages (recommended: repo already in the GrimFG workflow)

1. Create a repo (e.g. `napocalypse-site`) and push `index.html` to the default branch root.
2. Repo → Settings → Pages → Source: **Deploy from a branch**, branch `main`, folder `/ (root)`. Save.
3. Under "Custom domain", enter `napocalypsesolutions.com` and save. This creates a `CNAME` file in the repo — keep it.
4. In Porkbun (Domain Management → DNS Records for napocalypsesolutions.com):
   - Delete the existing `ALIAS @ -> uixie.porkbun.com` and `CNAME * -> uixie.porkbun.com`.
   - Add these four A records for the apex (`@`):
     - `A  @  185.199.108.153`
     - `A  @  185.199.109.153`
     - `A  @  185.199.110.153`
     - `A  @  185.199.111.153`
   - Add: `CNAME  www  <github-username>.github.io` (e.g. `grimfg.github.io`).
   - Leave MX and TXT records untouched.
5. Back in GitHub Pages settings, once DNS propagates (up to a few hours), tick **Enforce HTTPS**.

## Option B — Cloudflare Pages

1. Cloudflare dashboard → Workers & Pages → Create → Pages → Upload assets.
2. Name the project (e.g. `napocalypse-solutions`), upload `index.html`, deploy.
3. Pages project → Custom domains → Set up a custom domain → `napocalypsesolutions.com`.
   - Easiest path: transfer DNS to Cloudflare (change nameservers at Porkbun to the two Cloudflare assigns). Cloudflare then creates the records automatically — **but re-add the email records after transfer**:
     - `MX  @  fwd1.porkbun.com` (priority 10)
     - `MX  @  fwd2.porkbun.com` (priority 20)
     - `TXT @  v=spf1 include:_spf.porkbun.com ~all`
   - If keeping Porkbun DNS instead: delete `ALIAS @ -> uixie.porkbun.com` and `CNAME * -> uixie.porkbun.com`, then add:
     - `ALIAS  @    -> <project>.pages.dev`
     - `CNAME  www  -> <project>.pages.dev`
4. HTTPS is automatic on Cloudflare Pages.

---

## After either deploy

- Browse `https://napocalypsesolutions.com` and `https://www.napocalypsesolutions.com` — both should load the one-pager.
- Send a test email to `support@napocalypsesolutions.com` and confirm it lands in the Yahoo inbox (verifies MX survived).
- The Porkbun free trial hosted inbox (expires 2027-01-14) is unrelated — leave it unconfigured; forwarding is the live setup.

*Prepared Dec 30, 2026. Nothing has been deployed and no DNS has been changed yet.*
