# Royal India (royalindiaqc.com) — Website & Order System Audit

**Audited:** July 30, 2026 · Desktop + mobile (375px) · Full order flow tested to the payment step
**Restaurant:** Royal India, 15 Rue Paiement, Sainte-Geneviève, QC H9H 2S6 · 514-696-9999

---

## TL;DR

The restaurant has no real website. royalindiaqc.com is a white-label online-ordering portal from "DI develop" (jQuery 2.2.2 / Foundation stack, ~2016 era — the footer still shows a Google+ icon). It has 4 pages (order, location, login, registration), an English-only interface in a francophone Quebec suburb, a desktop ordering flow that renders blank pages, and a hidden ~12% service fee that customers complain about in the site's own reviews. Meanwhile the food itself earns 5 stars everywhere — the product is strong; the web presence is the weakest part of the business.

---

## 1. Critical bugs (verified)

1. **Desktop ordering is effectively broken.** On a desktop viewport, every item page (e.g. /poulet-au-beurre-butter-chicken/) renders ~2,200px of blank white space before the product content. A customer clicking "Butter Chicken" lands on what looks like an empty page; "Add to cart" is 3+ screens down. The right sidebar also overflows off-screen horizontally. Verified twice on fresh loads.
2. **www.royalindiaqc.com does not resolve.** No DNS record — anyone typing "www." gets a browser error.
3. **Orphaned menu category.** "Biryani & Wraps" (Chicken Biryani $11, Veg Biryani $11, wraps $7) exists with products but is missing from the homepage category grid — biryani is one of the most-searched Indian dishes.
4. **Cart state inconsistency.** Header badge shows "Cart (1)" while the cart page says "Your cart is empty" (after the delivery-preference redirect).
5. **Delivery isn't actually orderable.** The meta description advertises "delivery or pickup," but the site only offers Pickup (15 min); the delivery URL bounces back with "Please choose products for pickup."

## 2. Order system teardown

**Flow:** category → item → cart → login wall → guest contact form → time → payment (4-step checkout).

- **Hidden fees anger customers.** $14.00 Butter Chicken → "Taxes and fees: $3.78". Quebec GST+QST is 14.975% ($2.10), so ~$1.68 (≈12%) is an undisclosed service fee with no breakdown (the ⓘ icon shows nothing). A **10% tip ($1.40) is auto-added** — total $19.18 for a $14 pickup order (+37%).
- **Proof of damage, in their own reviews** (Barbara, Oct 5, 2025): *"Just wondering why I was charged a service fee. It was a pick up and I ordered from you directly and not from a delivery service."*
- **Login wall friction.** After the cart, users hit a "Continue with Guest account / Facebook / Google / login" interstitial, then a contact form, before ever seeing times or payment.
- **No merchandising.** No spice-level choice surfaced (silently defaults to Mild), no add-ons (naan/rice/drink combos), cross-sell shows a single item (Masala Tea $2). No photos of real dishes — stock images labeled "Photo for Reference Only," with the platform's crowdsourced "Add picture" button on every item.

## 3. Content & language

- **English-only UI** — "Order Now," "Add to cart," "Review your order," checkout, everything. Only item names are bilingual. For a Sainte-Geneviève business this loses francophone customers and is a **Bill 96 / OQLF exposure** (lang="en", /fr/ serves the same English page, no hreflang).
- **Menu copy errors:** "Sauce tomatoes" (EN word in FR text), "intence" (×2), "aves os," "fraiches," "Poulet de poulet au beurre / Butter Chicken Poutine," trailing spaces, truncated descriptions ("…"), and a "Regular Poutine" described with jerk chicken — likely pasted from another restaurant on the same platform.
- **Category chaos:** poutines listed under "Classic Curries."

## 4. Design & UX

- Dated template look; carousel duplicates the same 6 best-sellers; huge dead whitespace on desktop (content column ~1,000px, rest empty).
- Footer Google+ icon (network shut down in 2019) — instantly signals an abandoned site.
- `user-scalable=no` viewport blocks pinch-zoom (accessibility violation).
- Multiple `<h1>`s per page, including a hidden leftover "The report has been successfully sent."
- No restaurant photos, no interior/team, no story, no dine-in info, no social links.

## 5. SEO & local presence

- **No structured data at all** — no Restaurant/LocalBusiness/Menu schema, no rich-result eligibility.
- **Fragmented identity across the web:** the site says "Royal India"; Uber Eats (4.5★, 380+ ratings) and DoorDash list "**New Royal India**"; the old domain royalindiamontreal.ca is dead but still indexed/linked from directories; a third ordering page exists at new-royal-india.res-menu.net; directories show "Nouveau Royal India."
- **Hours conflict:** site says opens 12pm most days; delivery apps say 4pm. Customers can't trust either.
- Sitemap includes junk (login, registration, password-recovery); auto-generated meta description names dishes not on the menu (Shahi Paneer, Lamb Vindaloo, Gulab Jamun).
- Dead legacy Universal Analytics (analytics.js) still loading alongside two GA4 tags.
- 32 on-site reviews (all 5★) plus strong TripAdvisor/Yelp sentiment — great raw material, badly showcased.

## 6. What "better" looks like (rebuild pitch)

**Positioning:** they don't have a website — they have a checkout page with hidden fees. Build the real website; keep (or replace) ordering deliberately.

1. **Bilingual FR-first site** (FR default, EN toggle) — homepage with real food/interior photography, story, menu, catering, contact/hours, Google reviews wall. Fixes Bill 96 and matches the neighbourhood.
2. **Fix the money leak:** either transparent direct ordering (Stripe, real fee breakdown, optional tip defaulting to 0 for pickup) or drop the portal and funnel to phone + Uber Eats/DoorDash while margins are renegotiated. Never show a $14 dish costing $19.18 for pickup again.
3. **Menu merchandising:** real photos of top 10 sellers, spice-level picker, naan/rice/drink add-ons, combos ("Butter Chicken + Garlic Naan + Rice"), feature the Butter Chicken Poutine ($9) as a signature hook, surface Biryani.
4. **Local SEO consolidation:** one name everywhere (decide Royal India vs New Royal India), Restaurant + Menu schema, unified hours, fix www, redirect/clean dead domains, reconcile Google Business Profile, embed real Google reviews.
5. **Quick wins even before rebuild:** fix www DNS, add Biryani to the homepage grid, correct the worst typos, disclose the service fee or fold it into prices, set tip default to 0% for pickup, remove auto-tip.

**Assets to leverage:** 4.5★/380+ on Uber Eats, 5★ site reviews, loyal regulars (per TripAdvisor), cheap prices vs. competitors — the story writes itself once the storefront matches the kitchen.
