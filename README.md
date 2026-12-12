# BeiCheck MVP — launch package

This is a lightweight, responsive static website prototype for BeiCheck.

## Included
- `index.html`: working responsive website.
- `products-template.csv`: starter content-management template.
- `LAUNCH-CHECKLIST.md`: publishing and quality-control steps.

## Important launch status
This version is a functional prototype, not a live affiliate store. The catalogue entries are editorial guide examples. It contains:
- no live merchant prices,
- no verified merchant inventory,
- no affiliate tracking links,
- no payment processing,
- no claim of current product availability.

Do not present demo entries as verified offers. Add partner links only after approval and test each link.

## Preview locally
1. Extract the ZIP.
2. Open `index.html` in Chrome on your laptop.
3. Test search, category filters, region selector, details and compare.
4. You can also open the same file on a phone after transferring it.

## Free publishing option
A static site can be published using a free static-hosting service such as GitHub Pages, subject to the provider's current terms and account eligibility. You will need a GitHub account and a public repository:
1. Create a repository named `beicheck`.
2. Upload `index.html`.
3. Open repository Settings → Pages.
4. Choose deployment from the main branch and root folder.
5. Save and wait for the published URL.
6. Test the URL on both phone and laptop.

Do not spend money on a domain or hosting yet. A free hosted subdomain is sufficient for validation.

## Before public launch
- Replace the placeholder email `hello@beicheck.example`.
- Add a real privacy notice and contact route appropriate to your operation.
- Add a clear affiliate disclosure before adding affiliate links.
- Check affiliate programme age, country, traffic and payout requirements with a parent/guardian.
- Add only original, accurate editorial content.
- Record source and last-checked date for factual product claims.
- Do not scrape sites or copy restricted product feeds.
- Do not add prices unless the source, region and date are recorded.

## Updating the catalogue
The prototype catalogue is in the JavaScript `catalogue` array inside `index.html`.
Each entry has:
`id, name, category, icon, region, summary, best, check, type`.
The CSV is a planning template; editing the CSV alone will not update the site.
