# BSS B2B Suite — Claude Design prompts

Four ready-to-paste prompts: Homepage (Light / Dark) and Product page — Wholesale Pricing (Light /
Dark). All are website pages, so they are **blue-led** (primary CTA/links/focus = Brand Blue); purple
is decorative accent only.

## How to use
1. **Import the design system once per project** (onboarding or `/design-sync`): upload
   `bss-design-system.html` (token + components), `DESIGN.md` (style guide), and the logo SVGs.
2. Paste **§0 context** once at the start of the project (or rely on the import), then paste the
   page prompt you want.
3. Iterate with chat for big changes, inline comments for local tweaks.
4. **Review after generate:** blue is the only action color per surface; check text contrast
   (WCAG AA); on dark, product-UI mockups must be framed (window chrome + soft glow) so light
   screenshots don't glare.

---

## §0 — Design-system context (paste once)

```
Use the imported BSS B2B Suite design system. Brand: a wholesale/B2B app suite on Shopify for
international (US/English) B2B merchants. Products: B2B Wholesale Pricing, B2B Lock/Login/Password,
B2B Order & Quote.

TOKENS
- Anchor: Navy #163878 (identity/structure). Every other color orbits it.
- Blue #2F5FD9 = the single action color (primary buttons, links, focus). Glow blue #4C8DFF for
  hover/glow. Purple #784BE2 = decorative accent only (sparing); purple-glow #A78BFA for purple
  accents on dark. One filled action color per band — never blue + purple CTAs competing.
- Surfaces: light = #FFFFFF / soft #F4F6FA; dark = navy canvas #0C1F3F / elevated card #132A54.
- Text (light): H1 = navy #163878; H2 situational; H3–H6 = near-black #182231; body #33425C;
  muted #586880. On dark: all headings + body white, muted #AEBAD0.
- Semantic (status/data only, not decoration): success #1F9D64, warning #E5A200, error #DC3B3B.

TYPE: Plus Jakarta Sans (display/headings, weight 600–800, tight negative tracking on display),
Inter (body 16px, line-height 1.6), Space Mono (eyebrows UPPERCASE +0.08em, and every meaningful
number: prices, tiers, %, counts).

LAYOUT: 4px spacing grid; centered 1200px container; section padding 96px (64 tablet / 48 mobile);
radius 8 buttons/inputs, 12 cards, 24 product-UI mockups, 9999 pills; shadows are navy-tinted, soft,
layered — never flat black.

SIGNATURE COMPONENTS: framed product-UI mockup of the Shopify B2B admin / storefront (radius 24 +
soft navy shadow on light, or a glow on dark) — pair every major feature claim with one. Feature
cards with a glass icon tile. Icon-stat cards (soft-blue icon tile + Space Mono number + mono
label). Pricing cards with the recommended tier filled navy. Testimonial cards. Status pills.
One eyebrow (Space Mono uppercase) above every H2.

RULES: one filled blue primary CTA per band; never body copy in Plus Jakarta Sans or Space Mono;
never pure-black text/shadows; close every page with a navy footer; the blue CTA looks identical on
light and dark.
```

---

## §1 — Homepage · LIGHT

```
Design the BSS B2B Suite homepage, LIGHT theme (white/soft canvas, navy headings, blue CTAs), with
two deliberate dark accent bands for rhythm. Full page, top to bottom:

1. Sticky top nav (72px): logo left; links Products / Pricing / Use cases; right = "Log in" ghost +
   "Start free trial" blue primary.
2. Hero (2-col, 55/45): eyebrow "WHOLESALE ON SHOPIFY"; H1 "Sell to businesses the way B2B buyers
   expect."; body "Tiered wholesale pricing, gated storefronts, and quote-to-order — one suite that
   turns your Shopify store into a proper B2B channel."; buttons "Start free trial" (blue) + "See how
   it works" (outline); trust row "★★★★★ 4.8 on the Shopify App Store · 500+ wholesale merchants".
   Right: framed product-UI mockup of a Shopify admin volume-pricing table (Retail 1+ $24.00 /
   Wholesale 25+ $18.50 -23% / Distributor 100+ $14.90 -38%).
3. Logo strip on soft canvas: "TRUSTED BY WHOLESALE & B2B MERCHANTS" + 5 monochrome merchant logos.
4. Feature grid, 3-up: the three apps as cards with glass icons — "B2B Wholesale Pricing" (volume
   breaks & customer-group prices), "B2B Lock, Login & Password" (gate the storefront, hide prices
   until login), "B2B Order & Quote" (request-a-quote → draft orders). Each: title + 2-line body +
   text link.
5. Feature split (text + framed mockup): deep-dive Wholesale Pricing — "Set the right price for every
   buyer." with 3 checkmark bullets and a blue CTA; mockup = a wholesale price list with quantity
   breaks.
6. Metric band — DARK ACCENT (navy #163878 band, white text): 4 icon-stat cards "500+ wholesale
   merchants / 40% fewer manual review cycles / 2.3× avg B2B order value / 4.8★ App Store".
7. Use-case grid, 4 compact cards: Manufacturers / Distributors / B2B + DTC / Membership.
8. Testimonials, 2-up quote cards (merchant name + result).
9. CTA band — DARK (navy canvas, centered): "Turn your Shopify store into a B2B channel." + blue
   "Start free trial" + white "Book a demo".
10. Footer: navy, 4 columns (brand blurb + Products / Resources / Company), legal row.

Keep blue as the only action color; purple only as a subtle gradient/decorative accent. Eyebrow in
Space Mono above every section H2. Numbers in Space Mono.
```

---

## §2 — Homepage · DARK

```
Design the BSS B2B Suite homepage, DARK theme (Shopify-style cinematic), navy canvas #0C1F3F
throughout, white headings/body, elevated cards #132A54. Keep the blue #2F5FD9 CTA unchanged. Same
section stack as the light homepage:

1. Dark sticky nav (navy, white links) + blue "Start free trial".
2. Cinematic hero: eyebrow in glow-blue "WHOLESALE ON SHOPIFY"; large white H1 "Sell to businesses
   the way B2B buyers expect."; body in light gray; blue primary + white-outline secondary. Right:
   framed product-UI mockup of the Shopify volume-pricing table, floating on a soft glow (window
   chrome so the light screenshot reads on dark). Subtle navy→blue radial gradient behind the hero;
   one restrained purple bleed allowed.
3. Logo strip: monochrome white/gray merchant logos on navy.
4. Feature grid 3-up: the three apps, dark elevated cards (#132A54) with glass icons + glow.
5. Feature split: Wholesale Pricing deep-dive, framed mockup on glow, blue CTA.
6. Metric band: 4 icon-stat cards; on dark, use a slightly lighter elevated band (#132A54) so it
   still reads as a distinct section; Space Mono numbers in white, glow-blue accents.
7. Use-case grid: 4 dark cards, hover lifts to a lighter navy.
8. Testimonials 2-up on elevated dark cards.
9. CTA band: full navy, centered white headline "Turn your Shopify store into a B2B channel." + blue
   CTA + white-outline "Book a demo".
10. Footer: navy (already dark), white headings, muted #AEBAD0 links.

Rules for dark: depth = lighter elevated surfaces + soft glow, not black drop-shadows; all
product-UI mockups are framed; blue stays the single action color; purple only as a decorative
gradient co-stop. Never place a light-nav next to a dark band.
```

---

## §3 — Product page (Wholesale Pricing) · LIGHT

```
Design the BSS B2B Suite "Wholesale Pricing" product landing page, LIGHT theme (blue-led). Full page:

1. Sticky nav (same as homepage).
2. Hero (2-col): eyebrow "B2B WHOLESALE PRICING"; H1 "Set the right price for every buyer."; body
   "Give each customer group its own price list and quantity breaks — buyers see their price the
   moment they log in. No duplicate catalogs, no manual codes."; blue "Start free trial" + outline
   "See it in action". Right: framed Shopify-admin mockup of volume-pricing rules (25–99 $18.50
   -23% / 100–499 $16.20 -33% / 500+ $14.90 -38%).
3. Logo strip.
4. Feature split A (text left, mockup right): "Quantity breaks & volume discounts" + 3 bullets +
   mockup of a tiered price table.
5. Feature split B (mockup left, text right): "Per customer-group price lists" — Retail / Wholesale /
   Distributor groups; mockup of a customer-group selector.
6. Feature split C (text left, mockup right): "Percentage or fixed-amount off" + mockup of a discount
   rule editor.
7. How-it-works, 4 numbered steps (Space Mono numbers): Install → Create groups & price lists →
   Assign products → Buyers see their price at login.
8. Comparison table — "Native Shopify B2B vs BSS B2B Suite": rows = Quantity-break pricing on any
   plan / Hide prices until login / Works on Basic & Shopify plans / Customer-group price lists;
   BSS column header filled navy with checkmarks, native column with crosses.
9. Pricing, 3 tiers (Starter $19 / Growth $49 / Scale $99) — Growth is the featured tier, filled
   navy, with a "Most popular" pill; each tier has a checkmark feature list + CTA.
10. Testimonial (single or 2-up).
11. CTA band — DARK: "Price every buyer right, automatically." + blue "Start free trial".
12. Footer (navy).

Blue is the only action color; Space Mono for every price/quantity/percentage; eyebrow above each H2.
```

*Swap content to build the Lock/Login or Order & Quote pages on the same skeleton:*
*Lock/Login → hero "Show wholesale only to approved buyers"; features = hide prices until login /
password-protect pages / manual account approval; mockup = a gated storefront "Log in to see
wholesale pricing".*
*Order & Quote → hero "Turn quote requests into finished orders"; features = request-a-quote /
draft orders / bulk order forms; mockup = a "Request a quote — Draft" panel or the Auto-Convert-Quote
email flow.*

---

## §4 — Product page (Wholesale Pricing) · DARK

```
Design the BSS B2B Suite "Wholesale Pricing" product page, DARK theme. Navy canvas #0C1F3F, white
text, elevated cards #132A54, blue #2F5FD9 CTA unchanged. Same 12-section stack as §3, adapted:

- Dark nav + blue CTA.
- Cinematic hero on navy with a navy→blue radial gradient; white H1 "Set the right price for every
  buyer."; framed volume-pricing mockup floating on a glow.
- Feature splits A/B/C: alternate sides; each framed mockup sits on a glow; body text in light gray,
  checkmark bullets in success green.
- How-it-works: 4 steps, glow-blue step numbers.
- Comparison table on an elevated dark surface (#132A54), hairlines in white 12% opacity; BSS column
  still filled a brighter navy/blue to stand out; checkmarks in success green, crosses muted.
- Pricing: 3 dark elevated cards; the featured Growth tier gets a blue-glow ring instead of the navy
  fill (since the whole page is already navy); "Most popular" pill in soft blue.
- CTA band: full navy, blue CTA.
- Footer: navy.

Depth = lighter elevated surfaces + soft glow (no black shadows); every mockup framed; blue is the
single action color; purple only as a decorative gradient accent.
```

---

## §5 — Use cases page · LIGHT

```
Design the BSS B2B Suite "Use cases" overview page, LIGHT theme (blue-led). Full page:

1. Sticky nav (same as homepage).
2. Hero (2-col or text-forward): eyebrow "WHO IT'S FOR"; H1 "One suite, many B2B models."; body
   "However you sell to businesses — wholesale, distribution, or trade-only — BSS B2B Suite adapts
   your Shopify store to fit."; blue "Start free trial" + outline "Talk to sales". Optional right: a
   light Blueprint-Grid illustration (dotted grid, navy line-art) or a small framed mockup.
3. Logo strip (optional).
4. Use-case grid — 4 compact cards, each = soft category label + H4 + 2-line body + text link:
   - Manufacturers — "Sell direct to retail buyers": volume pricing & MOQs.
   - Distributors — "Tiered price lists per account": different prices per partner, one catalog.
   - B2B + DTC — "One store, two audiences": gate wholesale while the retail storefront stays public.
   - Membership / trade-only — "Approved buyers only": login-gated catalogs.
5. How-it-works, 4 numbered steps (Space Mono numbers): pick a model → set groups & prices → gate
   access → take quotes & orders.
6. Feature split (text + framed mockup): one scenario deep-dive, e.g. "B2B + DTC on one store" with a
   mockup of a gated wholesale catalog.
7. Proof band — DARK ACCENT (navy): 4 icon-stat cards (500+ merchants / 2.3× avg order / 3 apps /
   4.8★).
8. Testimonial (single).
9. CTA band — DARK: "Find your B2B model on BSS." + blue "Start free trial".
10. Footer (navy).

Blue-only action; eyebrow above each H2; Space Mono numbers. Each use-case card can be templated into
its own dedicated scenario page using the product-page skeleton (§3).
```

---

## §6 — Case study page · DARK hero + LIGHT body

```
Design a BSS B2B Suite case study page. DARK cinematic hero, then LIGHT body (the one page type where
dark leads the hero). Full page:

1. Nav: dark/transparent over the hero, then switches to a light solid sticky nav once scrolled past
   the hero. Blue CTA.
2. Cinematic hero — DARK (navy canvas #0C1F3F with a navy→blue radial gradient): eyebrow in glow-blue
   "CASE STUDY · ALDERGROVE"; large white H1 "From retail-only to a full B2B channel."; one-line
   white subhead; a single blue "Start free trial" CTA; right = a framed product-UI mockup (their
   wholesale catalog / pricing) floating on a glow. One restrained purple bleed allowed.
   ---- everything below switches to LIGHT ----
3. At-a-glance strip (light): company one-liner + 3 quick facts (Industry / What they sell / Apps
   used) as small Space Mono labels.
4. Case-study body (light), 3 columns: Challenge / Solution / Result — each a Space Mono kicker + a
   short paragraph. Solution names the apps used (Wholesale Pricing + Lock/Login + Order & Quote).
5. Result metric band — DARK ACCENT (navy): 4 icon-stat cards "+62% B2B revenue in 6 months / −11h
   manual order entry per week / 3 days to launch wholesale / 1 store, two audiences".
6. Inline feature split (light): a before→after or workflow, with a framed mockup.
7. Testimonial — DARK band: a large pull-quote card on navy with the client's name/role and a glow
   accent.
8. CTA band — DARK: "Turn your store into a B2B channel." + blue "Start free trial" + white "Book a
   demo".
9. Footer (navy).

Rules: never show a light-nav over the dark hero (nav is dark there, then flips light for the body);
blue is the only action color; all mockups framed; Space Mono numbers; navy footer.
```

---

## Notes
- **Contrast to verify after generation:** muted text ≥ 4.5:1; on dark, body text is white/90% and
  muted is #AEBAD0; the featured-pricing "navy fill" trick from light doesn't work on a navy page —
  use a blue-glow ring instead (already in §4).
- **Product-UI mockups are the hero medium.** If Claude Design renders a bare screenshot, ask it to
  "frame the mockup in a browser/admin window with a soft navy shadow (light) or glow (dark), radius
  24px."
- **Theme choice:** per the page-type decision, homepage + product pages can go light-base or
  dark-led (both provided). Blog / archive / resources / contact stay light — don't prompt those dark.
- **Handoff:** once a direction is locked, export HTML or hand off to Claude Code; then rebuild in
  Elementor using the ⚙ Elementor specs in `bss-design-system.html`.
```
