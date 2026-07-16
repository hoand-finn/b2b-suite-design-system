# BSS B2B Suite — Design System

Single source of truth for the BSS B2B Suite visual system, structured for **Claude Design** import.

## Use with Claude Design
1. Push this repo to GitHub (public, or connect a private repo).
2. New Claude Design project -> during onboarding, point it at this repo URL (or upload the files).
   It reads `design-system-spec.json` -> `tokens/design-tokens.json` + `styles/tokens.css` +
   `components/**` and builds its internal design system.
3. Verify: prompt *"Generate a homepage hero for BSS B2B Suite"* -> output must use navy/blue,
   Plus Jakarta Sans + Inter + Space Mono, 1200px container, blue CTA (not generic defaults).
4. Generate pages with the prompts in `docs/claude-design-prompts.md`. Iterate to high fidelity.

## Structure
- `design-system-spec.json` - manifest (entry point).
- `tokens/design-tokens.json` - machine-readable tokens (colors, ramps, type, spacing, radius, elevation, gradients).
- `styles/tokens.css` - the same tokens as CSS variables + all component classes (single source CSS).
- `components/**` - component markup + per-component README (button, card, badge, stat, hero, nav, footer).
- `docs/DESIGN.md` - full style guide (rules, section library, Elementor specs).
- `docs/bss-design-system.html` - visual preview (open in a browser; toggle light/dark).
- `docs/claude-design-prompts.md` - ready-to-paste page prompts.
- `assets/logo/` - logo SVGs (dark-bg app-icon variant + light variant).

## Non-negotiables
- Navy `#163878` is the anchor; everything orbits it.
- Website UI = blue-led (`#2F5FD9`); marketing/logo assets = purple-led (`#784BE2`). One action color per surface.
- H1 navy - H2 situational - H3..H6 near-black `#182231`; dark theme headings white.
- Body only in Inter; numbers/eyebrows in Space Mono; never body copy in Plus Jakarta Sans / Space Mono.
- Shadows navy-tinted, never flat black. Footer always navy.

## Note
Claude Design outputs HTML/CSS (and can `/design-sync` to Claude Code). There is no direct export to
Elementor/WordPress - rebuild in Elementor using the Elementor spec boxes in `docs/bss-design-system.html`.
