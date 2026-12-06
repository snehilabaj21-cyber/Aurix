# Aurix design

The visual design of the app **as built**, taken from `css/aurix.css`, `index.html` and the scripts. Last checked: 2026-11-30, commit `901c166`.

[`DESIGN_GUIDELINES.md`](DESIGN_GUIDELINES.md) is the earlier reference, measured from pencildesign.co, and [`tokens.css`](tokens.css) holds its tokens. **The app does not load `tokens.css`** and went a different visual direction. Where they differ, this file describes the product. See "Relation to the original guidelines".

## 1. Direction

A dark jewelry studio: warm near-black surfaces, gold accent, serif headings and prices, and a lit 3D stage.

- **Product first.** The 3D model fills the studio. Marketplace images are rendered by the same engine.
- **One accent family.** Gold marks actions, selection and value. Green, amber and red are for status.
- **Quiet structure.** Depth comes from slightly different surfaces and 1px borders.
- **Dense tool, roomier pages.** Studio controls are compact; marketplace and account pages have more space.

## 2. Color

### Core tokens (`:root` in `css/aurix.css`)

| Token | Value | Use |
| --- | --- | --- |
| `--bg` | `#0e0d0c` | Page background |
| `--panel` | `#161412` | Header, controls, cards, menus, toasts |
| `--panel-2` | `#1d1a17` | Inputs, chips, nested surfaces, hover |
| `--line` | `#2c2823` | Borders and dividers |
| `--text` | `#ece6dc` | Primary text |
| `--muted` | `#9a9185` | Labels, hints, secondary text |
| `--gold` | `#c9a45c` | Primary buttons, selected borders, section labels |
| `--gold-2` | `#e6c77f` | Wordmark, headings, prices, focus ring, hover |
| `--ok` | `#6fbf8b` | Success, cast ready |
| `--warn` | `#e0b04a` | Warnings, notices |
| `--err` | `#e0675a` | Errors, liked state |

Text on gold is `#1a1408`. Selected chips use gold at 16% opacity. Overlays use `rgba(16,14,12,.78)` for 3D panels and `rgba(0,0,0,.72)` behind dialogs.

### Other surfaces

| Surface | Colors |
| --- | --- |
| 3D stage | Radial gradient `#3a352e` → `#1c1a17` (55%) → `#0e0d0c` |
| Sign-in form panel (light) | Background `#f3efe8`; text `#1a1408`; secondary `#6b6354`; labels `#3b3427`; borders `#d9d2c5`; link `#8a6a22`; white inputs |
| Sign-in brand panel | Dark gradient with soft gold glows and gold line art |
| Printed spec sheet | White, `#111` text, gray rules (`#ccc`, `#ddd`), issues `#8a2b20` |
| Marketplace thumbnails | Rendered on `#24201b` |

Metal and stone swatch colors come from `ALLOYS` and `TYPES` in the scripts.

## 3. Typography

| Token | Stack | Use |
| --- | --- | --- |
| `--sans` | Inter, system-ui, sans-serif | Interface and body text |
| `--serif` | Cormorant Garamond, Georgia, serif | Wordmark, titles, prices, totals, statistics |

Google Fonts loads Inter 400, 500, 600 and Cormorant Garamond 500, 600.

Base text is 13px with 1.45 line height.

| Role | Style |
| --- | --- |
| Wordmark | Serif 600, 26px, `.28em` spacing, `--gold-2`; a 10px uppercase descriptor beside it |
| Marketplace title | Serif 600, 48px / 1.1, `.04em` (36px at 860px and below) |
| Sign-in headline / form title | Serif 600, 40px / 1.12 and 34px / 1.1 |
| Seller page name | Serif 600, 40px |
| Large price | Serif 600, 34px |
| Dialog title | Serif 600, 24px |
| Dashboard figure | Serif 600, 30px |
| Section label | Sans 600, 11px, uppercase, `.16em`, gold |
| Chips, tables, notes | 11 to 12.5px |

Prices and changing numbers in lists and sliders mostly use tabular figures. Engraving previews use italic Cormorant Garamond.

3D lettering on pendants and plates uses separate Three.js typefaces: Block (Helvetiker Bold), Classic (Optimer Bold) and Serif (Gentilis Bold).

## 4. Layout

| Area | Layout |
| --- | --- |
| Header | Full width, at least 56px: wordmark, tabs, design actions, then export, cart and account |
| Studio | 360px scrolling controls panel and a flexible 3D stage |
| Stage overlays | Casting status top right (280px); estimate bottom left (260 to 340px); view buttons bottom right |
| Storefront view | Controls, casting status and cost breakdown hidden; estimate centred |
| Marketplace and account pages | Centred, 1320px maximum, padding 36px 24px 64px (account: 760px) |
| Design grid | `repeat(auto-fill, minmax(270px, 1fr))`, gaps 28px by 24px; 4:3 images |
| Sign-in | Full screen, two columns (1.1 : 1) |
| Listing dialog | Two columns, 860px maximum |

Spacing is set per component, mostly 4 to 24px. There are no spacing tokens.

### Responsive

| Width | Change |
| --- | --- |
| 861 to 1180px | Tighter header; wordmark descriptor hidden |
| 860px and below | One column, stage on top at 62vh; page scrolls; header collapses to a menu button; casting status hidden; sign-in and listing layouts stack |
| 520px and below | Cart rows wrap; toasts span the width |
| Print | The app and toasts are hidden so an open spec sheet prints alone |

These rules exist in CSS. There is no recorded device or browser test matrix. Because the casting status is hidden on narrow screens, phone users do not see warnings in the studio.

## 5. Shape and depth

| Radius | Used for |
| --- | --- |
| 4px | Notes, small tags |
| 6px | Menu items |
| 8px | Buttons, inputs, small cards and images |
| 10px | Shape tiles, menus, toasts, sign-in inputs, order groups |
| 12px | Dialogs, 3D overlays, dashboard and account cards |
| 14px | Marketplace images |
| 999px / 50% | Chips, search, badges / swatches, avatars, round close buttons |

Borders are 1px `--line`. Menus and toasts share one shadow, `0 14px 34px rgba(0,0,0,.55)`. 3D overlays add an 8px backdrop blur. Layers: header 30, menus 40, dialogs 50, sign-in 70, toasts 90.

## 6. Components

| Component | Behavior |
| --- | --- |
| Button | Transparent, 1px border, 8px 14px; border and text turn gold on hover |
| Primary button | Gold fill, dark text, 600; lighter gold on hover |
| Split export button | Primary "Export STL" with a menu: true size, spec sheet, studio photo. On phones the options show inline |
| Chip | Pill toggle; selected state has gold tint, border and text, set with `aria-pressed` |
| Shape tile | Five-column grid with an outline icon and 10px label |
| Swatch | 34px circle; selected state has a double gold ring |
| Slider row | 96px label, native range input with gold accent, 62px right-aligned value |
| Tab | Text with a 2px gold underline when selected |
| 3D overlay | Dark translucent panel with blur |
| Casting status | "Cast ready" or "Needs review" badge, score bar (green from 80, amber from 55, else red) and issue list |
| Marketplace card | 4:3 image; title overlay and 4% zoom on hover (overlay also on keyboard focus); maker initial, name, rating, price, like |
| Dialog | Centred card, 380px (wide 560px, shop 640px) |
| Toast | Bottom right, 3px status border and icon; up to four; success 4s, info 4.5s, error 7s; hover pauses |
| Status tag | Small uppercase tag for Featured, New and Draft |
| Empty and loading states | Centred muted text; shimmer on featured thumbnails |

The Stripe card form uses Stripe's `night` theme with Aurix colors and an 8px radius. Subscription checkout and billing pages are hosted by Stripe. Emails use a similar dark and gold layout with Helvetica and Georgia, with colors hard-coded in `emails.ts`.

### The 3D scene

Three.js with ACES filmic tone mapping (exposure 1.15), one hemisphere and two directional lights, soft shadows, and two environment maps painted in code: one for metal and a higher-contrast one for gems. Metals are fully metallic with 0.14 roughness. Gems use a mirrored inner layer and a transparent outer layer. This is a visual approximation, not optical simulation.

## 7. Imagery and icons

- Design images come from the engine. The app uses no stock photography.
- Icons are inline SVG (stone outlines, heart) and text characters (▾ ☰ × ✓ ★). There is no icon library.
- The logo is the word "AURIX" set in the serif face. There is no separate mark.

## 8. Motion

Transitions run about 150 to 300ms (buttons, chips, hover zoom, score bar, toasts). Loading shimmer repeats every 1.2s. The ring auto-rotates until the user drags it or turns it off.

`prefers-reduced-motion` only affects toasts. Auto-rotate, shimmer and hover zoom ignore it.

## 9. Voice

- Short, plain sentences in sentence case. Section labels and badges are uppercase by style.
- Buttons name the action: "Design it", "Save design", "Publish".
- Errors say what happened and what to do next.
- Say "estimated" for prices. Describe the assistant as rule-based.
- No emoji. A few success messages use exclamation marks.

## 10. Accessibility

**In place:** dark theme text contrast (calculated from the hex values: `--text` on `--panel` 14.8:1, `--muted` on `--panel` 5.9:1, `--gold` on `--panel` 7.8:1, dark text on gold 7.8:1); gold focus outlines on most controls; `aria-pressed` on toggles; labels or `aria-label` on most inputs; live regions for casting status and notifications; alt text on design images; Escape closes the export and account menus and several dialogs.

**Gaps:**

- The sign-up/sign-in link `#8a6a22` on `#f3efe8` is about 4.4:1, just under 4.5:1.
- Much secondary text is 10 to 12px.
- Some targets are under 44px on phones, such as chips and the 32px close button.
- Shape tiles rely on the browser's default focus style. Menu items show focus by color change only.
- Some control groups have labels not linked to a control.
- The main studio has no `h1`.
- Dialogs have no focus trap, and not every dialog closes with Escape.
- Reduced motion is only partly supported.
- No screen reader or automated accessibility test is recorded.
- There is no light theme.

## Relation to the original guidelines

| Topic | `DESIGN_GUIDELINES.md` | App today |
| --- | --- | --- |
| Theme | Light monochrome | Warm dark, with light sign-in panel and spec sheet |
| Accent | Blue `#4C6FFF`, used rarely | Gold, used throughout |
| Type | Inter only, 14 to 72px scale, tight tracking | Inter plus Cormorant Garamond, 13px base, wide tracking on wordmark and labels |
| Case | No uppercase | Uppercase section labels, tags and badges |
| Buttons | Borderless with layered shadows, hover lift | Bordered and flat, hover color change |
| Radius | 8 to 24px | Mostly 8 to 14px, plus pills |
| Layout | Marketing page: floating nav, hero, feature rows, CTA, footer, 80px rhythm | Application: header and studio, marketplace, dashboards; no marketing page |
| Breakpoints | 480, 768, 1024, 1280 | 520, 860, 1180 |
| Kept in spirit | Product-first imagery, 1px borders, short motion, sentence-case copy, accessibility goals | Partly met, as listed above |

## Changing the design

1. Use the tokens in section 2. Add a token before repeating a new color.
2. Reuse existing components and radii.
3. Give new controls hover, selected and visible focus states.
4. Check the layout above and below 860px, and check text contrast.
5. If colors change, update the Stripe form in `js/shop.js`, `emails.ts` and this file. Some values are hard-coded in `css/aurix.css`, `index.html` and the scripts.
