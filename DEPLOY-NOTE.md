# DEPLOY NOTE — Website V2 (original style, whole pie) — Dec 11, 2026

**Status: BUILD COMPLETE. Awaiting the independent checker's pass, then ONE deploy per Matthew's direct order (Dec 11, ~4:22 a.m.: "finish the site and get it live"). This note's commit is the package tip.**

## The package

- Working copy: `~/workspace/website-v2-build`, branch `v2-original-style`
- Base: `144a06f` (current origin/main tip = the original site)
- Commits above base:
  - `59af5a7` — v2 build: original gold/brown style + logo, real finished photos, verified facts, Store + Videos nav, header/footer socials, no emoji icons
  - `8371054` — fix pass: honest build-out video captions, localized product images, deck card crop
  - `70ad5b2` — scope expansion: Why Choose a Union Company section, Google Reviews footer link on all pages
  - plus this note's commit (docs only, no site files)
- Diff vs base: 33 files (17 HTML pages, videos + posters, new/localized images, this note)
- `fo-verify_9_o1ii.html` (FlexOffers verification) is in the package, byte-untouched.

## Deploy mechanics (per ~/workspace/your_files/Deploy-Runbook-Dec10.md)

1. `git fetch origin` in the source repo; confirm `origin/main` is still `144a06f366d5f874286f0f15ab69b8d809dde232`. **If it has moved, STOP** and re-check before pushing.
2. The v2 line is a clean fast-forward from `144a06f` — push the package to `origin/main` (GitHub `Testen55/getitrightrenos`). Do NOT merge the source repo's local main (it carries the rejected rebuild).
3. **ONE push = ONE Netlify production deploy** (site golden-frangipane-81c15e, ~15 credits). No fix-up re-deploys without Matthew's word. Netlify console, if needed: Google sign-in as getitrightrenos@gmail.com only.
4. Post-deploy QC before anything is announced: live homepage + products at phone width and desktop (compare against `~/workspace/your_files/website-v2-preview-dec11/`), Store link resolves to the Shopify storefront, Google Reviews link opens the review dialog, homepage videos play in place, Terrace shows $4,799.99, `getitrightrenos.ca/fo-verify_9_o1ii.html` returns the verification page.

## Flags the checker must rule on

- **Consultation card-payment conflict:** the Dec 9 fix package (Register A14 / Sales Script) removed the consultation fee's Square button — fee by Interac e-Transfer only — but that package was never deployed, and the v2 brief directed that the card buttons be kept with amount context. The build follows the brief: products page carries 10× "Pay consultation fee by card" + 4× "Pay for this product by card", and the contact page states the fee ($150–$500 + HST) is paid in advance by Interac e-Transfer. Rule on which governs before deploy.
- **WSIB is NOT claimed anywhere on the site** — it appears nowhere on the original site, so per the invent-nothing rule it was left out of the Why Choose a Union Company section (signatory + insurance-in-writing + everything-in-writing only). Matthew can confirm and it can be added in a later deploy.
- **Google review link:** `https://g.page/r/Cfauv-p6A1O6ECE/review` is the company's own link, carried on the original site; a fetch on Dec 11 confirms it redirects to a Google Maps place page with the reviews dialog open. The business name on the Maps page itself could not be read by text fetch — confirm visually in the checker pass.
- Header social links are hidden at phone width by the original design's own responsive rule (same as its call pill); footer socials show at every width.
