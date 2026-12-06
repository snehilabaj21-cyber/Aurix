# CLAUDE.md

Guidance for AI coding assistants working in this repository.

## What this is

Aurix is a browser-based design studio for rings, pendants and name plates, with a marketplace for digital designs. It is a course project. Read [`PRD.md`](PRD.md) for features, status and limits, and [`design.md`](design.md) before changing the interface.

Live site: https://aurix-seven-vert.vercel.app

The project owner does not write code. Explain steps in plain language, one at a time, with commands that can be run exactly as written (no unexplained placeholders).

## Run it

```powershell
powershell -File serve.ps1
```

Open http://localhost:8080. In the Claude desktop app, start the `aurix` server from `.claude/launch.json`.

- There is no build step, package.json, test suite or linter.
- Serve over HTTP; do not open `index.html` as a file.
- **A local run uses the live Supabase project.** Sign-ups, listings, likes and orders made on localhost are real records.

## Layout

| Path | Contents |
| --- | --- |
| `index.html` | All markup, modals, and the script loader |
| `css/aurix.css` | All app styles |
| `js/gemstones.js` | `GemstoneLibrary`: cuts, stone types, gem geometry |
| `js/pricing-engine.js` | `PricingEngine`: alloys, placeholder rates, estimate, casting rules |
| `js/stl-exporter.js` | `STLExporter`: volume, mesh check, binary STL |
| `js/cad-engine.js` | `CADStudio`: Three.js scene, ring, pendant and plate builders, captures |
| `js/ai-designer.js` | `AurixAI`: rule-based prompt parser, explanation text, variations |
| `js/spec-sheet.js` | `SpecSheet`: printable job sheet |
| `js/cloud.js` | `AurixCloud`: the Supabase client and its data calls |
| `js/marketplace.js` | `AurixMarketplace`: browse, publish, reviews, view routing |
| `js/shop.js` | `AurixShop`: cart, Stripe card form, orders |
| `js/seller.js` | `AurixSeller`: seller dashboard |
| `js/account.js` | `AurixAccount`: private profile page |
| `js/ui-controller.js` | Studio controls, toasts, sign-in, subscription, export, URL parameters; starts the other modules |
| `supabase/migrations/` | Database schema, row-level security, functions, triggers |
| `supabase/functions/` | `stripe-checkout` and `send-email` (Deno, TypeScript) |
| `tokens.css`, `DESIGN_GUIDELINES.md` | Early design reference. The app does **not** load `tokens.css` |
| `BUILD_GUIDE.md` | The original guide. Historical; it does not describe the current code |
| `research/` | Market research and build logs |

## How the code fits together

- Plain scripts that share globals, not ES modules. An inline module in `index.html` loads Three.js, sets `window.THREE`, then loads the scripts **in the order listed in its `scripts` array**. Add new files to that array after their dependencies.
- Supabase JS loads from a CDN `<script>` tag. Stripe.js loads only when checkout opens.
- `CADStudio.DEFAULTS` defines the design configuration. Change it with `studio.updateConfig(partial)`; `studio.onBuild(metrics)` refreshes the price and casting panel. In `ui-controller.js`, call `sync()` after a change so the controls match.
- `AurixMarketplace.show(view)` switches between `studio`, `market`, `sell` and `account` using `body[data-view]` and the URL hash. Modules listen for the `aurix:view` and `aurix:listings-changed` events.
- `body[data-product]` and `body[data-pstone]`, with the `.only-*` classes, control which studio controls show.
- Units are millimetres. Only meshes tagged `userData.metal` count toward weight and STL.

When adding a design setting, update `DEFAULTS`, the control in `index.html`, its wiring and `sync()`, and, if it should be shared by link, both the Copy link and URL-reading code in `ui-controller.js`. Old saved designs and listings will not have the new key, so merge them over `DEFAULTS`.

## Keep these in step

| If you change | Also change |
| --- | --- |
| `FEATURED` in `js/marketplace.js` (IDs, titles, sellers, prices) | The list inside `prepare_checkout()`, using a **new** migration |
| `PLAN_CENTS` in `stripe-checkout` | `PLAN_KEY` (so Stripe creates a new price) and the "$59.99" text in `index.html` |
| The live site address | `SITES` in `stripe-checkout`, `SITE_URL` for `send-email`, `supabase/config.toml`, `README.md`, and the `send-email` default |
| The Supabase project | URL and publishable key in `js/cloud.js`, and the URL and anon key in the email migration's `notify_email()` (replace the function in a new migration) |
| Colors in `css/aurix.css` | The Stripe form `appearance` in `js/shop.js`, email colors in `emails.ts`, and `design.md` |

## Rules for the backend

- Never edit a migration that has been applied. Add a new file named `YYYYMMDDHHMMSS_description.sql`.
- Every file in `supabase/migrations/` gets applied by a database push. Do not leave a migration there if it must wait for a later step. This once disabled ordering before payments worked.
- A database push can target a local database. Check the target before running it, and confirm with the owner before changing the live project.
- Keep row-level security on for new tables.
- Never trust the browser for prices, payment status or subscription status. Orders and subscription rows are written by server code only.
- `stripe-checkout` must be deployed with `--no-verify-jwt` because Stripe's webhook has no Supabase login. The function checks the user token or webhook signature itself. Do not remove those checks.
- `send-email` accepts only an event name and record ID, looks up recipients itself and sends each email once. Keep it that way.
- Secrets (`STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `SENDGRID_API_KEY`, the service role key) belong in Supabase secrets only. Never put them in a file, commit, log or chat. The Supabase publishable and anon keys and the Stripe publishable key are public by design.
- Stripe is in **test mode**. Do not switch to live keys unless the owner asks.
- A restricted Stripe key needs permission for subscriptions, checkout, prices, customers and the billing portal as well as payments.

## Code conventions

- Match the compact style of the surrounding file: two-space indent, semicolons, one module object per file.
- Escape user text before putting it in `innerHTML`, or use `textContent`. Accept thumbnails only in the JPEG data-URL form (`safeImg`).
- Network calls need an error message the user can see; slow loads should time out.
- Supabase auth callbacks must not block (see `onAuth` in `cloud.js`). The client intentionally runs without the cross-tab auth lock.

## Check your work

No automated tests exist, so run the app and check what you changed.

- Look at the 3D result. "No console errors" does not show that parts fit; prongs once passed through stones in a build that ran cleanly.
- Test geometry changes across all 10 cuts, several head styles, stone rotation and extreme sizes.
- After mesh changes, run the STL export check for all three products. It does not detect separate parts that cut into each other.
- Test payment changes by running a Stripe test-mode payment and reading the function logs. Reading the code is not enough.
- Check narrow screens (860px and below).
- Say what you tested and what you did not.

## Be accurate about the product

Do not describe Aurix as doing more than it does, in code, interface text or documents:

- The prompt assistant is rule-based. It is not an AI model.
- There is no craftsman or manufacturer marketplace. The marketplace sells digital designs.
- There are no seller payouts, refunds or dispute handling.
- Payments have run in Stripe test mode only.
- Prices and weights are estimates built on placeholder rates.
- STL files have been printed as resin wax models (photos), and Aurix designs have been cast and made into rings for real clients.
- The STL subscription check is in the browser and can be bypassed.

## Git and deployment

- Do not commit or push without asking.
- The folder may be shared with other work sessions. Stage only the files you changed.
- Work is on `main`. As of 2026-11-30 the GitHub default branch is `design-guidelines`, which does not include the latest payment commits on `main`.
- Hosting is Vercel. A GitHub push has not updated the live site; it was deployed directly with the Vercel CLI. Ask before deploying.
- On the owner's Windows machine, PowerShell blocked `npm`'s script launcher. Use `npx.cmd`. Installing the Supabase CLI with `npm install -g` is not supported.
