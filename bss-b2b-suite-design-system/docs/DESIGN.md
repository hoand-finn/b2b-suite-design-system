---
name: BSS-B2B-Suite-Design-System
version: 1.0
description: >
  Design system for BSS B2B Suite — a wholesale/B2B app suite on Shopify targeting
  international (US/English) B2B merchants. The system runs on ONE token set expressed as
  TWO themes: a Light theme (default — white canvas, navy ink, single blue CTA voltage;
  institutional trust, high readability) and a Dark theme (cinematic deep-navy canvas, white
  text, blue+glow accents; premium hero / case-study surfaces). Type pairs Plus Jakarta Sans
  (display/headings) with Inter (body) and Space Mono (eyebrows + numeric/tabular data).
  Buttons are medium-radius; cards sit on hairline borders with navy-tinted soft shadows; the
  product-UI mockup card is the signature component. Built to be applied consistently in
  Elementor across landing / home / case-study / use-case pages, and to seed multi-platform
  graphics (website, Shopify in-app banner, email, social).

# — machine-readable mirror of the prose tables below; prose is authoritative —
# Values marked in the prose are DERIVED / PROPOSED (not yet extracted from a live source),
# safe to use as defaults but confirm against the site stylesheet and update in one place.

colors:
  # Brand & accent
  primary: "#2F5FD9"          # Brand Blue — the single CTA voltage + links
  primary-press: "#234BB0"    # press-darken of primary
  primary-glow: "#4C8DFF"     # highlight / hover lift / glow / secondary UI state
  primary-soft: "#E4ECFB"     # pale-blue soft tag / badge background (= b100)
  navy: "#163878"             # Primary Navy — H1, gradient dark-end, shadow tint (= b800)
  accent-purple: "#784BE2"    # secondary accent + marketing/logo-adjacent action color (matches logo)
  purple-glow: "#A78BFA"      # lighter purple for accents on dark (AA 6:1 on canvas-night)
  # Surface — light theme
  canvas: "#FFFFFF"
  canvas-soft: "#F4F6FA"      # page body / feature bands (= n50)
  canvas-soft-2: "#EDF1F8"    # inset regions, hover fills (= n100)
  hairline: "#E1E7F2"         # 1px card/table borders (= n200)
  hairline-strong: "#C7D2E6"  # stronger divider / input border (= n300)
  # Surface — dark theme (= brand navy, darkened: same hue ~218°)
  canvas-night: "#0C1F3F"     # deep-navy page floor (navy at L15%)
  canvas-night-elevated: "#132A54" # elevated dark card (navy at L20%)
  hairline-dark: "rgba(255,255,255,0.12)" # dividers on dark
  # Text
  ink: "#163878"              # H1 / brand-emphasis headings on light (Navy)
  ink-strong: "#182231"       # H3–H6 (+ H2 default) near-black navy — AA 16:1
  ink-body: "#33425C"         # default body copy on light (= n-ish, AA 10:1)
  ink-muted: "#586880"        # captions, helper, table labels — AA 5.7:1
  on-dark: "#FFFFFF"
  on-dark-muted: "#AEBAD0"    # secondary text on dark — AA 8.4:1
  on-primary: "#FFFFFF"
  # Semantic — solid (fill/dot/icon) · soft (bg) · text (AA-safe on white & soft)
  success: "#1F9D64"          # solid
  success-soft: "#E2F5EC"
  success-text: "#157A4C"     # AA 5.4:1 on white, 4.7:1 on soft
  warning: "#E5A200"          # solid (amber — NEVER text on white)
  warning-soft: "#FBF0D6"
  warning-text: "#8A6300"     # AA 5.4:1 on white
  error: "#DC3B3B"            # solid
  error-soft: "#FBE4E4"
  error-text: "#C62B2B"       # AA 5.6:1 on white
  info: "#2F5FD9"             # = primary
  # Neutral ramp (navy-tinted, hue ~218°)
  n50: "#F4F6FA"; n100: "#EDF1F8"; n200: "#E1E7F2"; n300: "#C7D2E6"; n400: "#9DAAC2"
  n500: "#748097"; n600: "#586880"; n700: "#3D4A61"; n800: "#29344A"; n900: "#182231"
  # Blue tint ramp (tags, selected, chart fills)
  b50: "#EEF3FD"; b100: "#E4ECFB"; b200: "#C9D8F7"; b300: "#9DBEF1"; b400: "#4C8DFF"
  b500: "#2F5FD9"; b600: "#234BB0"; b700: "#1C3C8C"; b800: "#163878"; b900: "#0F2A5C"
  # Data-viz categorical (colorblind-safe, Okabe–Ito-anchored). Sequential = b100→b800.
  dv: ["#2F5FD9","#784BE2","#009E73","#E69F00","#56B4E9","#D55E00"]

typography:
  display-xxl: { family: "Plus Jakarta Sans", size: 56px, weight: 700, lineHeight: 1.05, letterSpacing: "-1.2px" }
  display-xl:  { family: "Plus Jakarta Sans", size: 44px, weight: 700, lineHeight: 1.08, letterSpacing: "-0.9px" }
  display-lg:  { family: "Plus Jakarta Sans", size: 36px, weight: 700, lineHeight: 1.12, letterSpacing: "-0.6px" }
  display-md:  { family: "Plus Jakarta Sans", size: 28px, weight: 600, lineHeight: 1.2,  letterSpacing: "-0.4px" }
  heading-lg:  { family: "Plus Jakarta Sans", size: 24px, weight: 600, lineHeight: 1.25, letterSpacing: "-0.3px" }
  heading-md:  { family: "Plus Jakarta Sans", size: 20px, weight: 600, lineHeight: 1.3,  letterSpacing: "-0.2px" }
  heading-sm:  { family: "Plus Jakarta Sans", size: 18px, weight: 600, lineHeight: 1.35, letterSpacing: "0" }
  body-lg:     { family: "Inter", size: 18px, weight: 400, lineHeight: 1.6, letterSpacing: "0" }
  body-md:     { family: "Inter", size: 16px, weight: 400, lineHeight: 1.6, letterSpacing: "0" }   # default body
  body-sm:     { family: "Inter", size: 14px, weight: 400, lineHeight: 1.55, letterSpacing: "0" }
  eyebrow:     { family: "Space Mono", size: 13px, weight: 400, lineHeight: 1.2, letterSpacing: "0.08em", transform: uppercase }
  data:        { family: "Space Mono", size: 16px, weight: 400, lineHeight: 1.2, letterSpacing: "0" }  # metrics, prices, counts
  caption:     { family: "Inter", size: 13px, weight: 400, lineHeight: 1.5, letterSpacing: "0" }
  button:      { family: "Plus Jakarta Sans", size: 16px, weight: 600, lineHeight: 1.0, letterSpacing: "0" }

radius:
  sm: 4px
  md: 8px
  lg: 12px
  xl: 24px
  pill: 9999px

spacing:  # strict 4px grid
  "1": 4px
  "2": 8px
  "3": 12px
  "4": 16px
  "6": 24px
  "8": 32px
  "12": 48px
  "16": 64px
  "24": 96px
  "32": 128px

elevation:  # navy-tinted, never flat black
  e1: "0 1px 2px rgba(22,56,120,0.06), 0 1px 3px rgba(22,56,120,0.10)"
  e2: "0 4px 12px rgba(22,56,120,0.10), 0 2px 4px rgba(22,56,120,0.06)"
  e3: "0 16px 40px rgba(22,56,120,0.16), 0 4px 10px rgba(22,56,120,0.08)"
  glow: "0 0 0 1px rgba(76,141,255,0.35), 0 8px 30px rgba(47,95,217,0.28)"  # on dark / focus

components:
  button-primary:   { bg: "{primary}", text: "{on-primary}", type: "{button}", radius: "{md}", padding: "12px 24px", hover: "{primary-glow}", press: "{primary-press}" }
  button-secondary: { bg: "{canvas}", text: "{primary}", border: "1px {primary}", type: "{button}", radius: "{md}", padding: "12px 24px" }
  button-ghost:     { bg: "transparent", text: "{ink}", type: "{button}", radius: "{md}", padding: "12px 20px" }
  button-on-dark:   { bg: "{on-dark}", text: "{navy}", type: "{button}", radius: "{md}", padding: "12px 24px" }
  card-feature:     { bg: "{canvas}", border: "1px {hairline}", radius: "{lg}", padding: "32px", shadow: "{e1}" }
  card-pricing:     { bg: "{canvas}", border: "1px {hairline}", radius: "{lg}", padding: "32px" }
  card-pricing-featured: { bg: "{navy}", text: "{on-dark}", radius: "{lg}", padding: "32px", shadow: "{e2}" }
  card-product-ui:  { bg: "{canvas}", radius: "{xl}", padding: "0", shadow: "{e3}" }  # the mockup frame
  card-testimonial: { bg: "{canvas-soft}", border: "1px {hairline}", radius: "{lg}", padding: "32px" }
  card-usecase:     { bg: "{canvas}", border: "1px {hairline}", radius: "{lg}", padding: "24px", hover: "{canvas-soft-2}" }
  stat-block:       { bg: "transparent", type: "{data}", valueType: "{display-lg}" }
  input-text:       { bg: "{canvas}", text: "{ink-body}", type: "{body-md}", border: "1px {hairline-strong}", radius: "{md}", padding: "12px 16px", focusBorder: "{primary}" }
  badge-soft:       { bg: "{primary-soft}", text: "{navy}", type: "{eyebrow}", radius: "{pill}", padding: "4px 12px" }
  nav-light:        { bg: "{canvas}", text: "{ink}", height: 72px, padding: "0 32px" }
  nav-dark:         { bg: "{canvas-night}", text: "{on-dark}", height: 72px, padding: "0 32px" }
  footer:           { bg: "{navy}", text: "{on-dark-muted}", type: "{body-sm}", padding: "64px 32px" }
---

## Overview

BSS B2B Suite's visual language is built for **trust at B2B scale**: a US/English wholesale-merchant
audience deciding whether to run their pricing, ordering, and account-gating on your apps. The
system borrows the most-trusted patterns from institutional SaaS/fintech — a mostly-white canvas,
one confident blue as the only "voltage" color, editorial spacing, and product-UI mockups that let
the actual Shopify admin experience do the arguing — while keeping BSS's own navy/blue/purple
identity and the Plus Jakarta Sans + Inter + Space Mono type pairing.

The whole system is ONE token set rendered as **two themes**:

- **Light theme (default)** — white / `canvas-soft` bands, navy headings, `ink-body` copy, a single
  Brand Blue CTA. Use for home, product landing pages, use-case pages, documentation, pricing, and
  the majority of marketing. This is the readable, high-trust default.
- **Dark theme** — deep-navy `canvas-night` floor, white text, blue + glow accents, product-UI
  mockup cards floating on `e3`/`glow` depth. Use for cinematic hero sections, case studies, launch
  / "flagship" pages, and any surface where you want premium weight rather than plain readability.

Both themes share identical type, spacing, radius, and component geometry — only surface + text
roles flip. A page picks ONE theme for its hero and holds it; you may still alternate bands within a
page (see Section Library), but you never mix light-nav and dark-nav in the same viewport.

**Key characteristics**
- Single blue CTA voltage (`primary` `#2F5FD9`): one filled primary button per band. Navy and purple
  are structural/accent, never competing filled CTAs.
- Navy (`#163878`) is the brand's structural ink: headings on light, the dark-tier / featured fill,
  the footer, and the tint inside every shadow. Shadows are never flat black.
- Plus Jakarta Sans display at 600–700 with negative tracking for confident, modern headlines; Inter
  for calm, legible body; Space Mono for eyebrows and any number that matters (prices, tiers, stats)
  — the mono numerics are BSS's quiet "we're a data/commerce tool" signal.
- Product-UI mockup card (faux Shopify B2B admin / storefront) is the signature component — pair
  every major feature claim with a rendered product surface.
- Medium-radius buttons (`8px`) and `12px` cards; a `24px` frame only on product-UI mockups; pills
  reserved for tags/badges.
- Multi-platform reach: the same tokens + three named graphic styles drive website, Shopify in-app
  banners, email, and social with no re-derivation.

> **On the palette:** brand hues (navy `#163878`, blue `#2F5FD9`, glow `#4C8DFF`, purple `#784BE2`)
> and `canvas-soft #F4F6FA` are extracted from the live BSS site. The functional scales — neutral
> ramp, blue tint ramp, semantic (solid/soft/text), dark-theme surfaces, and the data-viz palette —
> are now **confirmed and WCAG-AA contrast-checked** (see the ratios noted inline). Dark-theme
> surfaces are the brand navy darkened on the same hue (~218°). Change any value in ONE place (this
> frontmatter / the Elementor Globals) and it propagates.

---

## Themes: Light & Dark role mapping

Same tokens, flipped roles. When building a section, first pick the theme, then read the column.

| Role | Light theme | Dark theme |
|---|---|---|
| Page / band canvas | `canvas` `#FFFFFF` or `canvas-soft` `#F4F6FA` | `canvas-night` `#0C1F3F` |
| Elevated card surface | `canvas` on `canvas-soft` band | `canvas-night-elevated` `#132A54` |
| Heading text | `navy` `#163878` | `on-dark` `#FFFFFF` |
| Body text | `ink-body` `#33425C` | `on-dark` at ~90% / `on-dark-muted` `#AEBAD0` |
| Muted / caption | `ink-muted` `#586880` | `on-dark-muted` `#AEBAD0` |
| Primary CTA | filled `primary`, white text | filled `primary`, white text (unchanged) |
| Secondary CTA | outline `primary` on white | `button-on-dark` (white fill, navy text) |
| Hairline / divider | `hairline` `#E1E7F2` | `hairline-dark` `rgba(255,255,255,.12)` |
| Depth cue | soft navy-tinted `e1`/`e2` shadow | `glow` ring + `e3`, or lighter elevated surface |
| Eyebrow / label | `primary` or `navy` on soft bg | `primary-glow` `#4C8DFF` |

**Rule:** the Brand Blue primary CTA is theme-invariant — it's filled `#2F5FD9` with white text on
both themes, so the one action a user must take always looks identical everywhere.

---

## Colors

> **Accent by surface — navy `#163878` is the anchor.** Navy is the identity/structure color; every
> other color orbits it. Which accent *leads* depends on the surface:
> - **Website / in-app UI → blue-led.** Primary CTA, links, focus = `primary #2F5FD9`. Blue is the
>   same hue family as navy (219° vs 223°, same saturation, just lighter), so a blue action reads as
>   "navy activated" and reinforces the anchor rather than competing with it. Purple stays a sparing
>   accent here.
> - **Marketing / logo-adjacent → purple-led.** Action/accent = `accent-purple #784BE2` (the logo is
>   navy + purple; blue is absent from it). Navy is the field, blue is support. Applies to App Store
>   banners, social, email headers, and promo/price-callout cards. Use `purple-glow #A78BFA` for
>   purple accents on dark surfaces.
> - **Always:** one action color per surface — never blue and purple filled CTAs competing in the
>   same viewport. Purple fill + white text = AA 5.4:1; blue fill + white = 5.6:1.

### Brand & accent
- **Brand Blue** (`primary` `#2F5FD9`) — the single CTA voltage; filled primary buttons, active
  links, focus rings, key data highlights. Appears sparingly: ideally one filled primary per band.
- **Brand Blue Press** (`primary-press` `#234BB0`) — pressed/active state of the primary.
- **Glow Blue** (`primary-glow` `#4C8DFF`) — hover lift, glows, focus halos, eyebrow color on dark,
  secondary chart series.
- **Soft Blue** (`primary-soft` `#E4ECFB`) — pale fill for badges, soft tags, selected states.
- **Navy** (`navy` `#163878`) — structural ink: headings on light, featured/dark-tier card fill,
  footer background, gradient dark-end, and the tint color inside all shadows. Never pure black.
- **Accent Purple** (`accent-purple` `#784BE2`) — sparing secondary accent: gradient co-stop with
  blue, category/tag differentiation, decorative graphic accents. Never a competing filled CTA.

### Surface — light
- **Canvas** (`#FFFFFF`) — cards, primary page background.
- **Canvas Soft** (`#F4F6FA`) — page body and alternating feature bands; the "resting" surface.
- **Canvas Soft 2** (`#EDF1F8`) — inset regions, table zebra, card hover fills.
- **Hairline** (`#E1E7F2`) — 1px borders on cards and tables.
- **Hairline Strong** (`#C7D2E6`) — input borders, stronger dividers.

### Surface — dark
- **Canvas Night** (`#0C1F3F`) — deep-navy page floor for dark heroes / case-study surfaces.
- **Canvas Night Elevated** (`#132A54`) — floating cards and mockup chrome on dark.
- **Hairline Dark** (`rgba(255,255,255,0.12)`) — dividers and card edges on dark.

### Text
- **Ink** (`#163878`) — H1 and brand-emphasis headings on light (same as Navy).
- **Ink Strong** (`#182231`) — near-black navy for H3–H6 (and H2 by default). AA 16:1 on white.
- **Ink Body** (`#33425C`) — default paragraph copy on light. Deep slate-navy, softer than the
  brand navy for long-form legibility. AA 10:1.
- **Ink Muted** (`#586880`) — captions, helper text, table labels, metadata. AA 5.7:1 (the earlier
  `#6B7A93` failed at 4.35:1).
- **On Dark** (`#FFFFFF`) / **On Dark Muted** (`#AEBAD0`) — text on dark surfaces.
- **On Primary** (`#FFFFFF`) — text on blue / navy fills.

### Semantic (app UI · charts · reports · status)
Reserved for status, data-viz, and report deliverables — NOT decorative on marketing pages. Each has
three roles: **solid** (fills / dots / icons), **soft** (tint background), **text** (AA-safe on white
and on its own soft bg). Never use a solid as text — amber especially fails (`#E5A200` = 2.2:1).
- **Success** — solid `#1F9D64` / soft `#E2F5EC` / text `#157A4C` — paid, active, growth, positive.
- **Warning** — solid `#E5A200` / soft `#FBF0D6` / text `#8A6300` — pending, attention.
- **Error** — solid `#DC3B3B` / soft `#FBE4E4` / text `#C62B2B` — failed, blocked, negative.
- **Info** — `#2F5FD9` (= primary) / soft `#E4ECFB`.

### Neutral ramp & blue tint ramp
- **Neutral** (navy-tinted, hue ~218°): `n50 #F4F6FA · n100 #EDF1F8 · n200 #E1E7F2 · n300 #C7D2E6 ·
  n400 #9DAAC2 · n500 #748097 · n600 #586880 · n700 #3D4A61 · n800 #29344A · n900 #182231`. Use for
  backgrounds, borders, dividers, disabled, table zebra, and the text tiers above.
- **Blue tint** (tags, selected, chart fills): `b50 #EEF3FD · b100 #E4ECFB · b200 #C9D8F7 ·
  b300 #9DBEF1 · b400 #4C8DFF · b500 #2F5FD9 · b600 #234BB0 · b700 #1C3C8C · b800 #163878 · b900 #0F2A5C`.

### Data-viz palette
Categorical (colorblind-safe, Okabe–Ito-anchored, brand-led): `#2F5FD9 · #784BE2 · #009E73 ·
#E69F00 · #56B4E9 · #D55E00`. Sequential/heatmap: blue ramp `b100 → b800`. Diverging:
`b700 ↔ n200 ↔ #C62B2B`.

---

## Typography

### Families
- **Plus Jakarta Sans** — all display + headings + button labels. Weights 600 (semibold) and 700
  (bold). Confident, modern, geometric — the brand's headline voice.
- **Inter** — all body, captions, UI copy. Weight 400 (regular) and 500 (medium) for emphasis.
- **Space Mono** — eyebrows/kickers (uppercase, tracked) and any numeric that carries meaning
  (prices, tier counts, %, stats, table figures). This is the brand's data signature.

### Hierarchy

| Token | Font | Size | Weight | Line-height | Tracking | Use |
|---|---|---|---|---|---|---|
| `display-xxl` | Plus Jakarta Sans | 56 | 700 | 1.05 | -1.2px | Hero H1 |
| `display-xl` | Plus Jakarta Sans | 44 | 700 | 1.08 | -0.9px | Section opener H2 |
| `display-lg` | Plus Jakarta Sans | 36 | 700 | 1.12 | -0.6px | Sub-hero / big stat value |
| `display-md` | Plus Jakarta Sans | 28 | 600 | 1.2 | -0.4px | Card / feature title |
| `heading-lg` | Plus Jakarta Sans | 24 | 600 | 1.25 | -0.3px | Pricing tier name |
| `heading-md` | Plus Jakarta Sans | 20 | 600 | 1.3 | -0.2px | Sub-heading |
| `heading-sm` | Plus Jakarta Sans | 18 | 600 | 1.35 | 0 | Mini-label / list head |
| `body-lg` | Inter | 18 | 400 | 1.6 | 0 | Hero subhead / lead |
| `body-md` | Inter | 16 | 400 | 1.6 | 0 | **Default body** |
| `body-sm` | Inter | 14 | 400 | 1.55 | 0 | Dense UI / footnote body |
| `eyebrow` | Space Mono | 13 | 400 | 1.2 | 0.08em, UPPERCASE | Section kicker above H2 |
| `data` | Space Mono | 16 | 400 | 1.2 | 0 | Prices, counts, table figures |
| `caption` | Inter | 13 | 400 | 1.5 | 0 | Helper, labels, legal |
| `button` | Plus Jakarta Sans | 16 | 600 | 1.0 | 0 | Button label |

### Principles
- **Heading color.** H1 = brand navy `#163878`. H2 = situational — brand navy for brand emphasis,
  otherwise near-black `ink-strong #182231`. H3–H6 = near-black `#182231` only, never brand navy.
  On the dark theme all headings are white. (Rationale: reserving navy for H1/emphasis keeps the
  brand color scarce and lets the deep near-black carry the bulk of the reading hierarchy.)
- **Two-tone headline (optional).** For promo cards / cinematic heroes, split a display headline
  across two lines and set the second line in `primary` (light) or `primary-glow` (dark) for
  emphasis. This is the one place blue appears in a heading — still the single accent voltage.
- **PJS carries authority, Inter carries the reading.** Never set long paragraphs in Plus Jakarta
  Sans, and never set an H1 in Inter.
- **Negative tracking on display only.** -1.2px at 56 scaling to 0 by 18px. Body stays at 0.
- **Space Mono for meaning, not decoration.** Use it for every eyebrow and every meaningful number
  (a "$500 minimum", "3 pricing tiers", "40% fewer review cycles"). Do NOT set body copy in mono.
- **One eyebrow per section**, above the H2, in `eyebrow` style — this is BSS's per-section "voice
  marker". It doubles as the visual rhythm cue between bands.

### Web-font loading
All three are on Google Fonts (`Plus Jakarta Sans`, `Inter`, `Space Mono`) — load 400/600/700 for
PJS, 400/500 for Inter, 400 for Space Mono. In Elementor, set these as the Global Fonts (Primary =
Plus Jakarta Sans, Secondary/Text = Inter, Accent = Space Mono) so every widget inherits them.

---

## Layout & Spacing

### Grid
- **Base unit: 4px.** Every margin, padding, and gap is a multiple of 4 via the spacing tokens
  (`4 · 8 · 12 · 16 · 24 · 32 · 48 · 64 · 96 · 128`).
- **Container:** center content at **max 1200px** with 24px side gutters (16px on mobile). Heroes,
  dark bands, and full-bleed photography extend edge-to-edge; their inner content still respects the
  1200px container.
- **Column grid:** 12-column, 24px gutter. Feature grids run 3-up (desktop) → 2-up (tablet) → 1-up
  (mobile). Split sections (text + image) are 6/6 or 7/5.

### Section rhythm (vertical)
- **Section padding:** `96px` top/bottom on marketing bands (`spacing.24`), tightening to `64px`
  (`spacing.16`) on dense/comparison/pricing sections.
- **Inside a section:** eyebrow → H2 gap `16px`; H2 → subhead `16px`; header block → content grid
  `48px`; card internal padding `32px` (feature) / `24px` (compact/use-case).
- **Alternate band surfaces** to create rhythm: `canvas` → `canvas-soft` → `canvas` … and drop in a
  single dark band (`canvas-night`) as a deliberate accent, not every other section.

### Whitespace philosophy
Generous and even. Trust reads as room to breathe: never crowd a headline against its CTA, never
let cards touch the container edge. When in doubt, step UP one spacing token, not down.

---

## Elevation & Depth

Navy-tinted, soft, layered — never flat black, never a single hard drop-shadow.

| Level | Value | Use |
|---|---|---|
| `e1` | `0 1px 2px rgba(22,56,120,.06), 0 1px 3px rgba(22,56,120,.10)` | Resting cards on light |
| `e2` | `0 4px 12px rgba(22,56,120,.10), 0 2px 4px rgba(22,56,120,.06)` | Hover lift, floating panels, featured pricing |
| `e3` | `0 16px 40px rgba(22,56,120,.16), 0 4px 10px rgba(22,56,120,.08)` | Product-UI mockup cards |
| `glow` | `0 0 0 1px rgba(76,141,255,.35), 0 8px 30px rgba(47,95,217,.28)` | Focus rings; mockup lift on dark |

**Depth cues by theme:** on **light**, depth = navy-tinted shadow + hairline border. On **dark**,
depth = a lighter elevated surface (`canvas-night-elevated`) + a subtle `glow`; avoid heavy black
shadows on dark (they disappear). Cards on light always carry a `1px hairline` even with a shadow so
the edge stays crisp.

---

## Shapes

### Radius scale (5 values — canonical)
| Token | Value | Use |
|---|---|---|
| `sm` | 4px | Tags, inline chips, table chrome |
| `md` | 8px | **Buttons**, inputs, small cards, alerts |
| `lg` | 12px | Feature / pricing / testimonial / use-case cards |
| `xl` | 24px | Product-UI mockup frames, large media containers |
| `pill` | 9999px | Badges, tag pills, avatar rings |

### Imagery geometry
- **Product-UI mockups** are the hero medium: faux Shopify B2B admin / storefront rendered inside a
  `24px` (`xl`) frame with `e3` shadow (light) or `glow` (dark). Prefer a rendered UI card over stock
  photography.
- **Photography** (merchant / lifestyle) appears inset at 16:9 or 4:3 inside `lg` corners, no
  shadow, when a human/warehouse/commerce context helps.
- **Logos** (merchant/partner strips) render monochrome `ink-muted` at even optical size on
  `canvas-soft`.

---

## Components

States are documented as Default → Hover → Press/Active → Focus → Disabled where relevant.

### Buttons
**`button-primary`** — the dominant CTA. Fill `primary`, text white, `button` type, radius `md`,
padding `12px 24px`. Hover → `primary-glow`; Press → `primary-press`; Focus → `glow` ring; Disabled
→ 40% opacity. Theme-invariant (identical on light and dark).

**`button-secondary`** — outline alt on light. White fill, `primary` text, `1px primary` border,
same geometry. Hover → `primary-soft` fill.

**`button-ghost`** — low-emphasis. Transparent, `ink` text, no border; hover → `canvas-soft-2`.

**`button-on-dark`** — the secondary action on dark surfaces. White fill, `navy` text, same
geometry. (On dark, primary stays the blue fill; this is the quieter second action.)

> One filled primary per band. If two CTAs sit together, the second is `secondary` (light) or
> `on-dark` (dark) — never two blue fills competing.

### Cards
- **`card-feature`** — white, `1px hairline`, `lg` radius, `32px` pad, `e1`. Icon (see Glass & Glow)
  → `heading-md` title → `body-md`. Hover lifts to `e2`.
- **`card-pricing`** — white, `1px hairline`, `lg`, `32px`. Tier name `heading-lg`, price in `data`
  + `display-lg` value, feature list `body-sm`, CTA pinned bottom.
- **`card-pricing-featured`** — the recommended tier, filled `navy` with white text (polarity flip).
  Same structure, `e2`. This is the brand's featured-tier signature.
- **`card-product-ui`** — the mockup frame: `xl` radius, `e3` (light) / `glow` (dark), no padding
  (the UI fills it). The single most important marketing component.
- **`card-testimonial`** — `canvas-soft`, `1px hairline`, `lg`, `32px`. Quote `body-lg`, then avatar
  + name `heading-sm` + role `caption`.
- **`card-usecase`** — compact, white, `1px hairline`, `lg`, `24px`, hover `canvas-soft-2`. Eyebrow
  tag → `heading-sm` → 2-line `body-sm` → text link. Used in use-case / solution grids.
- **`stat-block`** — no container; big `display-lg` value in Space Mono `data` weighting, `caption`
  label under. Used in metric bands ("500+ merchants", "40% fewer review cycles").
- **`icon-stat-card`** — white card (`lg`, `1px hairline`, `e1`) with a 40×40 soft-blue icon tile
  (`rgba(47,95,217,.12)`, radius 10, icon `primary`), a Space Mono number, and a Space Mono uppercase
  label. Used in 2×2 or 4-up proof grids and inside the CTA+stat band.
- **`promo-card`** (dark) — `canvas-night`, `xl` radius, dotted-grid texture (top-right,
  `primary-glow` dots), split layout: left = eyebrow pill + a two-tone headline (white + one
  `primary-glow` accent line) + `sub` + a row of dot `tagpill`s + primary CTA; right = a frosted
  `glass` panel with a big Space Mono price/number, a `primary-glow` caption, divider, and outline
  `chip2` mini-tags. The strongest single marketing/price-callout unit on dark.

### Inputs & forms
**`input-text`** — white, `ink-body` text, `body-md`, `1px hairline-strong` border, `md` radius,
`12px 16px` pad. Focus → border `primary` + `glow` ring. Label above in `caption`; error border
`error` with `caption` message in `error`.

### Navigation
- **`nav-light`** — `canvas`, `ink` links, 72px tall, `0 32px`. Left logo, center/left links, right:
  a `button-ghost` (e.g. "Log in") + `button-primary` ("Start free trial"). Sticky, gains `e1` +
  slight blur on scroll.
- **`nav-dark`** — `canvas-night`, white links, otherwise identical; used when the hero is dark.

### Pills, tags, badges
**`badge-soft`** — `primary-soft` fill, `navy` text, `eyebrow` type, `pill`, `4px 12px`. Category
tags, "New", plan labels. Purple variant (`accent-purple` on a pale purple fill) differentiates a
second taxonomy.

### Data table
Header row `caption` uppercase `ink-muted` on `canvas-soft`; cells `body-sm` / numeric cells in
`data` (Space Mono); `1px hairline` row dividers; zebra via `canvas-soft-2`. Used in comparison and
pricing-matrix sections and in report deliverables.

### Footer
**`footer`** — `navy` background, `on-dark-muted` text, `body-sm`, `64px 32px`. 4–5 link columns +
logo + a compact legal row. The navy footer closes every page consistently across both themes.

---

## Section Library (Elementor)

The repeatable band vocabulary that gives every page "section stability". Build each as a reusable
Elementor **Section/Container template**; a page is an ordered stack of these. Each entry notes its
default theme and structure. Keep the SAME section skeleton across pages — only content changes.

| # | Section | Theme | Structure & rules |
|---|---|---|---|
| S1 | **Top nav** | matches hero | `nav-light` / `nav-dark`. Sticky, 72px. |
| S2 | **Hero — standard** | Light | Eyebrow → `display-xxl` H1 → `body-lg` subhead → primary + secondary CTA, right/below a `card-product-ui`. 96px pad. |
| S3 | **Hero — cinematic** | Dark | Full-bleed `canvas-night`, centered or left `display-xxl` white, one primary CTA, a `card-product-ui` floating on `glow`. For flagship / case-study intros. |
| S4 | **Logo strip** | Light (`canvas-soft`) | "Trusted by" `eyebrow` + monochrome merchant logos, single row. 48px pad. |
| S5 | **Feature grid (3-up)** | Light | Eyebrow → H2 → 3 `card-feature` (icon + title + body). Alternates surface with neighboring bands. |
| S6 | **Feature split** | Light or Dark | 6/6 (or 7/5) text + `card-product-ui`. Alternate image side band-to-band. Eyebrow + `display-lg` + bullets + text link. |
| S7 | **Metric / proof band** | Dark accent | 3–4 `stat-block` in a row on `canvas-night`. The single dark accent band on an otherwise-light page. |
| S8 | **How-it-works / steps** | Light | Numbered 3–4 step row, Space Mono step numbers, connector line in `hairline-strong`. |
| S9 | **Use-case grid** | Light | Eyebrow → H2 → 2×N `card-usecase`. Powers the "use case" page and home solution grid. |
| S10 | **Comparison / pricing matrix** | Light | Data table (native B2B vs BSS, or plan tiers). 64px pad, tighter rhythm. |
| S11 | **Pricing tiers** | Light | 3-up `card-pricing` with one `card-pricing-featured` (navy). |
| S12 | **Testimonial / case-study quote** | Light or Dark | `card-testimonial` single or 2-up; on dark for case-study pages. |
| S13 | **Case-study body** | Light | Split intro (Challenge / Solution / Result), `stat-block` result row, inline `card-product-ui`. Reuses S6+S7. |
| S14 | **CTA band** | Dark | `canvas-night`, centered `display-xl` white + one primary CTA. Pre-footer, closes the argument. |
| S14b | **CTA + stat grid band** | Light or Dark | Bordered `xl` container with faint grid texture; left = status pill + H3 + text + primary/secondary CTA, right = 2×2 `icon-stat-card`. Combines proof + CTA in one band. |
| S15 | **Footer** | Navy | `footer`. Always last, always navy, both themes. |

**Page recipes**
- **Home:** S1 · S2 · S4 · S5 · S6 · S7 · S9 · S12 · S14 · S15
- **Product landing:** S1 · S2 · S4 · S6(×2–3, alternating) · S10 · S11 · S12 · S14 · S15
- **Use-case page:** S1 · S2(light) · S8 · S9 · S6 · S7 · S14 · S15
- **Case study:** S1 · S3(dark) · S13 · S7 · S12(dark) · S14 · S15

**Elementor implementation notes**
- Create Global Colors mapped to the tokens above (name them exactly: `primary`, `navy`,
  `primary-glow`, `accent-purple`, `canvas-soft`, `ink`, `ink-body`, `ink-muted`, semantic set).
- Create Global Fonts: Primary = Plus Jakarta Sans, Text = Inter, Accent = Space Mono.
- Save each section as a Template and each card as a Global Widget so a token change propagates.
- Set container max-width 1200px, default section padding 96px (mobile 48px) in the Layout defaults.

---

## Graphic Styles (multi-platform)

Three named, reusable styles cover website, Shopify in-app banner, email, and social from the same
tokens — pick by *what the asset needs to do*, not by platform. All three obey the color, type,
radius, and shadow tokens above; they differ in treatment.

### 1. Glass & Glow  *(hero visuals · feature icons · social key-art)*
Extends the existing `bss-glass-icon` formula to full compositions: a `navy → primary` gradient
field, frosted-glass panels/icons (translucent white, subtle blur, color-bleed edge), and a
`primary-glow` halo. High-craft, premium, "flagship". Best on **dark** backgrounds.
- **Use for:** hero/product key-art, feature-icon sets, launch social posts, App Store feature
  banner, LinkedIn cover-style graphics.
- **Recipe:** `canvas-night` base → soft navy→blue radial gradient → glass panel (`rgba(255,255,255,.08)`,
  1px `rgba(255,255,255,.18)` edge, blur) → glowing icon/number in `primary-glow` → `display` text
  in white. One accent-purple bleed allowed.

### 2. Blueprint Grid  *(explainers · diagrams · email · docs)*
Technical, calm, schematic: a faint dotted/line grid (`hairline` on `canvas`), thin navy line-art,
Space Mono labels, blue call-out arrows. Communicates *how a B2B mechanic works* (tiered pricing,
quote → order flow, account gating) without photography. Best on **light**.
- **Use for:** how-it-works diagrams, comparison visuals, email illustrations, documentation figures,
  carousel "explainer" slides.
- **Recipe:** `canvas` or `canvas-soft` → 24px dotted grid at low opacity → 1.5px navy strokes →
  nodes as `sm`/`md` boxes with `eyebrow` labels → `primary` arrows/highlights → one `success` or
  `error` accent only where a state is shown.

### 3. Product-UI Composite  *(proof · conversion · retargeting)*
The Coinbase/Stripe-style faux-admin card: a clean rendered slice of the Shopify B2B admin or
wholesale storefront inside a `card-product-ui` frame, optionally with a second smaller card
overlapping. Shows the real thing. Works on **light** (`e3`) or **dark** (`glow`).
- **Use for:** feature bands, App Store screenshots framing, conversion/retargeting social, "see it
  in action" email, case-study result visuals.
- **Recipe:** `card-product-ui` frame → rendered UI (real screenshots or faithful mock) → optional
  floating `badge-soft` call-out → keep chrome minimal so the UI reads.

### Platform × style matrix
| Platform | Default style | Notes / spec |
|---|---|---|
| Website hero | Glass & Glow (dark) or Product-UI (light) | 1200px container; product-UI as `card-product-ui`. |
| Website feature/explainer | Blueprint Grid / Product-UI | Alternate to keep rhythm. |
| Shopify in-app banner | Product-UI or Glass & Glow | Small, high-contrast; ONE message + one CTA; navy/blue, legible at small size; safe-area padding `16px`. |
| Email | Blueprint Grid / Product-UI | Light only; web-safe fallback fonts (Arial/Helvetica) since PJS/Inter may not load; keep < 600px width; images with alt text. |
| Social (LinkedIn/X) | Glass & Glow / Product-UI | 1200×628 (link) or 1080×1080 (square); big `display` hook; eyebrow tag; logo lockup bottom-left. |

**Cross-platform rules**
- The brand name in every published asset is **"BSS B2B Suite"** (not "BSS Commerce").
- One message + one CTA per graphic. Blue is the only voltage; navy/purple are structure/accent.
- Space Mono for the number/stat if the asset has one; PJS for the hook; never body-length mono.
- Email can't rely on custom fonts or CSS shadows — approximate with web-safe fonts and flat navy
  fills; keep the `md`/`lg` radius via image assets, not live CSS, where needed.

---

## Do's and Don'ts

### Do
- Keep ONE filled blue primary CTA per band; make it identical on light and dark.
- Set an `eyebrow` (Space Mono, uppercase) above every H2 — it's the section voice marker and rhythm cue.
- Pair every major feature claim with a `card-product-ui` mockup.
- Use Space Mono for meaningful numbers (prices, tiers, %, counts) everywhere they appear.
- Alternate `canvas` / `canvas-soft` bands and drop in a single dark accent band for rhythm.
- Tint every shadow with navy (`rgba(22,56,120,α)`); keep them soft and layered.
- Hold one theme per hero; close every page with the navy footer.

### Don't
- Don't introduce a second filled CTA color — navy and purple are never filled primary buttons.
- Don't set body copy in Plus Jakarta Sans or in Space Mono.
- Don't use pure-black text or pure-black shadows anywhere.
- Don't put semantic colors (success/warning/error) on marketing bands as decoration — they mean status.
- Don't mix light-nav and dark-nav in one viewport, or blend a light and dark canvas within one band.
- Don't crowd headline↔CTA or card↔container edge; step spacing UP, not down.
- Don't render display headings above 700 weight or without negative tracking.
- Don't call the product "BSS Commerce" in any published deliverable — it's "BSS B2B Suite".

---

## Responsive Behavior

| Breakpoint | Width | Key changes |
|---|---|---|
| Wide | ≥ 1440px | Content caps at 1200px; heroes full-bleed; product-UI mockups at full composition. |
| Desktop | 1024–1440px | Default; feature grids 3-up; pricing 3-up; split sections 6/6 or 7/5. |
| Tablet | 768–1023px | Feature grids 2-up; pricing 2-up; splits stack image-under-text; section pad 96→64px. |
| Mobile | < 768px | Everything 1-up; nav → hamburger; `display-xxl` steps 56→36px; side gutters 16px; section pad 48px. |

- **Type step-down:** display `56 → 44 → 36`; H2 `44 → 32 → 26`; body stays 16 (never below 14).
- **Touch targets:** buttons/inputs ≥ 44px tall on mobile via padding; nav items ≥ 44px.
- **Product-UI mockups** simplify to a single primary panel on mobile; overlap compositions are
  desktop-only.
- **Dark bands** keep their navy floor on mobile (don't collapse to light) so the rhythm survives.

---

## Agent / Elementor Prompt Guide

**Quick color reference:** primary `#2F5FD9` · navy `#163878` · glow `#4C8DFF` · purple `#784BE2`
· canvas `#FFFFFF` · canvas-soft `#F4F6FA` · dark canvas `#0C1F3F` · body ink `#33425C` · muted
`#586880`. Success `#1F9D64` · warning `#E5A200` · error `#DC3B3B`.

**Fonts:** Plus Jakarta Sans (display/headings, 600–700) · Inter (body, 400–500) · Space Mono
(eyebrows + numbers).

**Ready-to-use prompts**
- *"Build a light-theme product landing hero (S2): eyebrow in Space Mono uppercase, `display-xxl`
  H1 in navy, `body-lg` subhead in ink-body, a filled Brand Blue primary CTA + outline secondary,
  and a `card-product-ui` mockup on the right with `e3` shadow. 96px section padding, 1200px
  container."*
- *"Create a dark cinematic case-study hero (S3) on `canvas-night` with white `display-xxl`, one blue
  CTA, and a product-UI mockup floating on a `glow` shadow."*
- *"Lay out a 3-up feature grid (S5): eyebrow + `display-xl` H2, three `card-feature` (glass icon,
  `heading-md` title, `body-md`), white cards with hairline + `e1`, hover to `e2`."*
- *"Design a Glass & Glow social key-art, 1080×1080: navy→blue gradient, a frosted-glass panel with
  a glowing Space Mono stat, PJS hook, 'BSS B2B Suite' logo lockup bottom-left."*
- *"Make a Blueprint Grid explainer of the wholesale quote→order flow for email: light canvas,
  dotted grid, navy line-art nodes with Space Mono labels, blue arrows, < 600px wide, web-safe font
  fallback."*

**Iteration rules**
1. Change any token in ONE place (the frontmatter / Elementor Global) — never hardcode a hex.
2. Reference components and sections by name (`card-product-ui`, `S5 feature grid`).
3. Pick a theme first, then map roles from the Themes table.
4. Confirm every value against the live site stylesheet when available, then update here once.
