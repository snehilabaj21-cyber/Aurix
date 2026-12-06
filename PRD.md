# Aurix PRD

Last updated: 2026-12-06. Describes the code on the `main` branch (commit `901c166`) plus the later change of the subscription to $59.99 a month.

## Overview

Aurix is a browser-based jewelry design studio with a design marketplace. A user designs a **ring, pendant or name plate** with controls or a short text prompt, sees an estimated price, metal weight and casting check as the design changes, and can save it, export it, or list it for sale. Buyers pay for listed designs by card, and a $59.99/month subscription unlocks STL export.

The front end is static HTML, CSS and JavaScript (Three.js). The backend is Supabase (accounts, database, two Edge Functions), with Stripe for payments and SendGrid for email.

- **Live site:** https://aurix-seven-vert.vercel.app
- **Visual design:** see [`design.md`](design.md).

Aurix started from a guide modelled on AI jewelry design platforms such as Pencil. It uses its own name, copy and interface.

## Current status

| Area | Status |
| --- | --- |
| Design studio | Built. Prices and weights are estimates |
| Prompt assistant | Built. **Rule-based keyword matching, not an AI model** |
| Accounts, saved designs, marketplace, seller dashboard | Built |
| Card payments and subscription | Run in **Stripe test mode** only; no real money has moved. A card payment, the webhook delivery and a subscribe-then-export flow succeeded. On 2026-12-06 a $59.99/month test subscription was bought and then cancelled in Stripe's billing portal (cancels at the end of the period). Whether Aurix's own record updates after a cancel has not been checked |
| Email | Code and database triggers built. Delivery through SendGrid is not confirmed |
| Seller payouts | **Do not exist** |
| Craftsman or manufacturer marketplace | **Does not exist.** Aurix does not connect buyers to anyone who makes the piece |
| Physical orders, production and shipping | Do not exist. A purchase gives access to a digital design |
| Casting validation | Photos (Dec 2026) show Aurix ring designs printed as blue resin wax models, with a resin-printer slicer open beside the studio. Aurix designs have also been cast and made into rings for real clients (Dec 2026) |

On 2026-11-29 the Supabase project address did not resolve. On 2026-11-30 it resolved, the live site returned HTTP 200, and the payment function reported that it was configured with a test publishable key. The live `index.html`, stylesheet and six of the scripts checked matched this code. Sign-in, orders and payments were not re-tested end to end on that date.

## Goals and non-goals

**Goals**

- A first-time user reaches a design they like within 2 minutes, using a prompt or the controls.
- Every change updates the 3D model, estimated price and casting check right away.
- Exported STL files become usable for wax printing and casting (working for real client rings).
- A designer can publish a design, sell access to it and see their sales.

**Non-goals (current version)**

- Earrings, chain or band bracelets, and other jewelry types. "Name plate" is a bar with a jump ring at each end for a separate chain.
- Free-form sculpting or CAD modelling beyond the parametric options.
- Live market pricing for metals or stones.
- A generative AI or language-model assistant.
- Manufacturing, shipping, or a craftsman marketplace.
- Paying sellers.

## Target users and use cases

These are intended users. They are not validated customer segments.

| User | Need | Use in the current product |
| --- | --- | --- |
| Independent jewelry designer | Fast concepts without professional CAD software | Design from a prompt or controls, save, export STL (subscription), list the design |
| Jeweler or bench goldsmith | An early check before quoting | Read casting warnings, print the spec sheet |
| Design buyer | A ready-made starting point | Browse, buy by card, open the design in the studio |
| Storefront shopper or owner | A simple customer view | Storefront view with price and share link. Its "Add to bag" button is a demo stub |

## Features

### Design studio

| ID | Feature | What the code does |
| --- | --- | --- |
| F1 | Product types | Ring, pendant, name plate |
| F2 | Prompt assistant | Matches keywords and patterns for product, stone, cut, carat, metal, head style, halo, pavé, band profile, thin or bold, east-west stone, ring size, quoted engraving text, and pendant or plate options. Applies what it matched, writes a templated explanation, and offers preset variations (4 for rings, 4 for pendants, 3 for name plates). Runs in the browser with no model or network call |
| F3 | Stone | 10 cuts (round, oval, emerald, princess, cushion, pear, radiant, marquise, heart, asscher); 10 stone types; 0.3 to 5.0 ct; color D to I (white diamond only); clarity FL to SI1. Size per carat depends on cut and stone density |
| F4 | Ring setting | 4-prong, 6-prong, double claw, compass or bezel; prong diameter 0.4 to 1.6 mm; no, hidden or classic halo; no, half or full shank pavé; stone rotation -90° to 90° |
| F5 | Ring band | D-shape, comfort fit, flat or knife edge; thickness 0.6 to 3.0 mm; width 1.4 to 8.0 mm; US size 3 to 13; inside engraving up to 24 characters (preview only) |
| F6 | Pendant | Outline in any of the 10 shapes; height 14 to 45 mm; thickness 0.9 to 3.0 mm; bezel-set stone (optional halo) or raised lettering; loop bail or none |
| F7 | Name plate | Up to 20 characters; typefaces Block, Classic or Serif (none is a script face); rounded, pill or square plate; height 6 to 18 mm; thickness 0.9 to 2.6 mm; letter height 2.5 to 9 mm; relief 0.4 to 1.6 mm; jump rings at both ends or none. Width follows the text |
| F8 | Metals | 14K and 18K yellow gold, 14K and 18K white gold, 14K rose gold, Platinum 950, Sterling 925 |
| F9 | 3D view | Drag to rotate, scroll or pinch to zoom, auto-rotate, and focus-on-stone (rings) |
| F10 | Price estimate | Retail estimate and wholesale breakdown (see "Pricing") with metal weight in g and dwt |
| F11 | Casting check | Rule-based errors and warnings, a 0 to 100 score, and "Cast ready" at 80 or more with no errors |

Casting check rules:

- **Rings:** band thickness (error under 0.85 mm, warning under 1.3 mm), prong diameter against carat (bezels excluded), pavé on a band narrower than 2.0 mm, pavé on a knife edge, and a stone over 3 ct on a shank under 1.8 mm.
- **Pendants and name plates:** metal thickness, letter height and relief, plate too short for the letters, plate longer than 50 mm, missing text, typeface not loaded, stone that does not fit the pendant, and thin bezel wall.

The check reads settings and a few measurements. It does not analyze wall thickness or overlaps across the whole mesh.

### Outputs and sharing

| ID | Feature | What the code does |
| --- | --- | --- |
| F12 | STL export | Binary STL in mm, Z-up, as casting master (scaled up 1.8% to 2.8% by alloy) or true size. Each metal solid is checked for closed, consistently wound, outward-facing geometry, and export stops if a check fails. Needs sign-in and an active subscription |
| F13 | Spec sheet | Printable job sheet with three views, job number, alloy, weight, dimensions, casting check, wholesale estimate and sign-off lines |
| F14 | Studio photo | 3840 × 2160 transparent PNG |
| F15 | Share link | **Copy link** (shown in storefront view) stores product, pendant outline and height, stone on or off, text, typeface, plate shape, cut, stone, carat, metal, head, halo, pavé, band profile, ring size and rotation. It **omits** color, clarity, band thickness and width, prong diameter, engraving, bail, pendant thickness, letter height and relief, and plate height, thickness and loops |
| F16 | Storefront view | Hides the design controls, casting status and cost breakdown. Also opens with `?mode=store`. **Add to bag only shows a demo message.** Embedding in another site has not been tested |

What the STL does **not** contain:

- Center stones and the small halo and pavé stones. No stone seats or holes are cut for the small stones.
- Engraving, which is an image drawn on the 3D preview.
- A single merged solid. Parts are separate, overlapping closed solids. Metal weight adds each part's volume, so overlaps are counted more than once.

### Accounts and marketplace

| ID | Feature | What the code does |
| --- | --- | --- |
| F17 | Accounts | Email and password sign-up, sign-in, sign-out and password reset. No email confirmation |
| F18 | Saved designs | Name, save, reopen and delete |
| F19 | Private profile | Optional name, phone and mailing address, readable only by the owner (and copied to an order if the buyer chooses to share) |
| F20 | Browse | Search, filter by product, sort, like, and public seller pages |
| F21 | Featured designs | 7 built-in sample designs with sample maker names, rendered by the studio engine. They are not from real sellers, and the marketplace's design count includes them. Likes on them are stored in the browser |
| F22 | Publish | Publish the open design or save a draft, with a title, seller name, description and price from $1 to $100,000 |
| F23 | Cart and checkout | 1 to 20 designs, paid on an on-page Stripe card form. One copy of each design per buyer; no buying your own |
| F24 | Orders | Order history and "Open in studio". Featured designs show as delivered at once; others wait until the seller marks them delivered, although the buyer can open the design right away |
| F25 | Contact sharing | Off by default. A buyer can share saved contact details with the sellers in one order |
| F26 | Seller dashboard | Listing, like, sale, delivery and revenue totals; 14-day sales and likes chart; public name and bio; edit, publish and remove listings; mark orders delivered |
| F27 | Reviews | 1 to 5 stars and a comment, once per design, only by a buyer (enforced by the database) |
| F28 | Subscription | $59.99/month for new subscriptions through Stripe Checkout (earlier ones keep their original price); manage or cancel in Stripe's billing portal. `active` and `trialing` unlock export |
| F29 | Email | Welcome, order confirmation, new sale, delivery and new review through SendGrid; password reset through Supabase Auth with SMTP set up separately. Does nothing until SendGrid is configured |

If the listings table is missing, the marketplace falls back to a demo that stores listings in the browser.

## Pricing

Three different amounts appear in the product.

1. **Studio estimate** of what the physical piece might retail for. It is `wholesale × 2.15`, where wholesale is:
   - metal: weight × placeholder metal rate × purity × 1.06;
   - casting and finishing: 15% of metal cost + $95;
   - center stone: placeholder price by stone type and carat, adjusted for clarity and cut, and for color on white diamonds;
   - small stones: $20.50 each, including labor;
   - setting, lettering and assembly labor: fixed amounts by product and options.

   All rates are hard-coded placeholders in `js/pricing-engine.js`, not market data or supplier quotes.
2. **Listing price** of a digital design, chosen by the seller. The publish form suggests about 2% of the studio estimate. Featured designs cost $8 to $38.
3. **Subscription**, $59.99/month, for STL export.

## Data, payments and security

| Table | Contents | Access |
| --- | --- | --- |
| `designs` | Saved designs | Owner only |
| `listings`, `listing_likes` | Marketplace listings and likes | Published listings and likes are public; drafts and changes are owner only |
| `orders`, `order_items` | Purchases, with a snapshot of each design | Buyer; the seller can read their own sold items and update delivery status |
| `profiles` | Public seller name and bio | Public read; owner edits |
| `account_details` | Private contact details | Owner only |
| `reviews` | Ratings and comments | Public read; only a buyer can add one |
| `checkouts`, `email_log` | Payment and email bookkeeping | Server only |
| `subscriptions` | Stripe subscription status | User reads own row; only the server writes |

- The server prices every cart from the database (featured prices are listed in the SQL). The browser cannot set a price.
- An order is created only after Stripe reports the payment as succeeded and the amount matches. The browser and the Stripe webhook can both finish a checkout; a row lock is designed to prevent a duplicate order. Simultaneous reports have not been tested.
- A paid checkout that cannot become an order is marked `needs_review` for manual handling.
- Card details go to Stripe, not to Aurix.
- Row-level security controls database access. The Supabase publishable key in the browser code is meant to be public.

## Known limits

- **STL paywall:** the file is built in the browser and the subscription is checked there, so a skilled user can bypass it.
- **Paid designs are not protected:** the settings of every published listing are publicly readable from the database. "Open in studio" is limited only by the interface.
- **Money:** payments go to the one Stripe account that Aurix is set up with. Seller revenue on the dashboard is a total of what buyers paid, not money owed or sent. There are no payouts, platform fees, taxes, refunds or dispute handling.
- **Prompt assistant:** it matches text patterns and does not understand meaning. For example, "a ring with no diamond" selects diamond, and "something" matches "thin" and slims the band. Requests for other jewelry types are not refused; matching terms are applied to the current product.
- **Outdated email text:** the email template says "This is a demo store: no payment is taken" and calls sales "Demo revenue".
- **Dependencies:** needs WebGL and a network connection for Three.js, typefaces, Google Fonts, Supabase and Stripe.
- **Quality:** no automated tests in the repo, no analytics, and no recorded browser or device test matrix.

## Technical approach

| Layer | Files |
| --- | --- |
| Interface | `index.html`, `css/aurix.css`, `js/ui-controller.js` |
| Design logic | `js/ai-designer.js`, `js/gemstones.js`, `js/pricing-engine.js` |
| 3D and outputs | `js/cad-engine.js` (Three.js 0.152.2), `js/stl-exporter.js`, `js/spec-sheet.js` |
| Marketplace and accounts | `js/cloud.js` (all Supabase calls), `js/marketplace.js`, `js/shop.js`, `js/seller.js`, `js/account.js` |
| Backend | `supabase/migrations/` (Postgres schema, row-level security, functions, triggers), `supabase/functions/stripe-checkout`, `supabase/functions/send-email` |

- No build step. The site is hosted on Vercel. Libraries load from CDNs.
- 1 scene unit is 1 mm. A ring lies in the XY plane with its head on +Y; pendants and plates face +Z.
- Weight is computed from mesh volume and alloy density.
- One configuration object (`CADStudio.DEFAULTS`) drives the model, estimate, check and saved designs.

## Success metrics (proposed)

No analytics exist, so there are no baselines or results.

| Metric | Target |
| --- | --- |
| Time from first visit to a configured design | Under 2 minutes for the median user |
| Sessions that use the prompt assistant | At least 40% |
| Sessions ending in save, publish, purchase or export | At least 25% |
| Exported designs flagged Cast ready | At least 90% |
| Frame rate on a mid-range laptop | 30 fps or better |

## Milestones

1. **Done:** ring studio, prompt assistant, price estimate, casting check, STL, spec sheet.
2. **Done:** pendants and name plates, accounts, saved designs, marketplace, seller tools.
3. **Done in test mode:** card payments and subscription.
4. **Next, proposed:** validate casting across more designs and products; confirm email delivery; check that Aurix's subscription record updates after a cancel; enforce paid access on the server; test phones and browsers.
5. **Before real money:** activate Stripe live mode (keys, webhook, billing portal), add refund and dispute handling, decide on and build seller payouts, and replace placeholder prices or label them clearly.

## Risks

- Placeholder estimates may be read as real quotes.
- Casting has worked for rings; STL files may still fail in printing or casting, and "Cast ready" could be over-trusted.
- Selling designs without payouts is not workable for real sellers.
- Weak access control lets people use paid designs and export without paying.
- Demand and willingness to pay for the $59.99 plan are not established.

## Open questions

- [ ] Who is the primary buyer: independent designers, jewelers or storefront owners?
- [ ] Is $59.99/month for STL export the right price and unit?
- [ ] What share of a design sale does a seller get, and how are they paid?
- [ ] Should the prompt assistant stay rule-based or move to a language model?
- [ ] Should Aurix connect designs to manufacturers?
