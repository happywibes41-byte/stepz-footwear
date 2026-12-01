---
name: STEPZ Underground
colors:
  surface: '#131316'
  surface-dim: '#131316'
  surface-bright: '#39393c'
  surface-container-lowest: '#0e0e11'
  surface-container-low: '#1b1b1e'
  surface-container: '#1f1f22'
  surface-container-high: '#2a2a2d'
  surface-container-highest: '#353438'
  on-surface: '#e5e1e6'
  on-surface-variant: '#e7bdb2'
  inverse-surface: '#e5e1e6'
  inverse-on-surface: '#303033'
  outline: '#ad887e'
  outline-variant: '#5d4038'
  surface-tint: '#ffb5a0'
  primary: '#ffb5a0'
  on-primary: '#601400'
  primary-container: '#ff5625'
  on-primary-container: '#541100'
  inverse-primary: '#b12d00'
  secondary: '#e9c349'
  on-secondary: '#3c2f00'
  secondary-container: '#af8d11'
  on-secondary-container: '#342800'
  tertiary: '#3de273'
  on-tertiary: '#003915'
  tertiary-container: '#00a74c'
  on-tertiary-container: '#003111'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffdbd1'
  primary-fixed-dim: '#ffb5a0'
  on-primary-fixed: '#3b0900'
  on-primary-fixed-variant: '#872000'
  secondary-fixed: '#ffe088'
  secondary-fixed-dim: '#e9c349'
  on-secondary-fixed: '#241a00'
  on-secondary-fixed-variant: '#574500'
  tertiary-fixed: '#66ff8e'
  tertiary-fixed-dim: '#3de273'
  on-tertiary-fixed: '#002109'
  on-tertiary-fixed-variant: '#005322'
  background: '#131316'
  on-background: '#e5e1e6'
  surface-variant: '#353438'
typography:
  display:
    fontFamily: Syne
    fontSize: 72px
    fontWeight: '800'
    lineHeight: 76px
    letterSpacing: -0.04em
  display-mobile:
    fontFamily: Syne
    fontSize: 40px
    fontWeight: '800'
    lineHeight: 44px
    letterSpacing: -0.03em
  headline-lg:
    fontFamily: Syne
    fontSize: 44px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Syne
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 32px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Syne
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 28px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '700'
    lineHeight: 24px
    letterSpacing: 0em
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
    letterSpacing: -0.01em
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
    letterSpacing: 0em
  label-lg:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.06em
  label-md:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: '600'
    lineHeight: 14px
    letterSpacing: 0.08em
  label-sm:
    fontFamily: Inter
    fontSize: 9px
    fontWeight: '700'
    lineHeight: 12px
    letterSpacing: 0.12em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  gutter: 1.25rem
  gutter-mobile: 0.75rem
  margin: 3rem
  margin-mobile: 1.25rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.5rem
---

## Brand & Style
This design system sets an uncompromising, high-voltage tone engineered for high-heat streetwear, drop-culture sneakers, and instant Gen Z mobile commerce. The aesthetic fuses **Tactile Brutalism** with **Dark Modernist Minimalism**: deep void-like black backdrops, razor-sharp typography scale, glowing hyper-saturated neon orange triggers, and refined brushed gold hallmarks signaling limited drops and authentication.

The emotional signature is kinetic, aspirational, and immediate—echoing the urgency of sneaker raffles, underground pop-ups, and frictionless direct-to-chat commerce. Visual density is paced intentionally: sparse, expansive negative space frames heavy photographic imagery of footwear, while dynamic hover interactions and glowing pill badges provide rapid feedback.

## Colors
The palette operates with strict hierarchical separation designed for high ambient contrast on OLED displays:

- **Primary (`#FF4500` / `#FF5E1A`):** Blazing neon orange reserved strictly for high-conversion actions: Primary CTAs, urgent drop counters, active sizing pills, and micro-glow highlights.
- **Secondary (`#D4AF37` / `#E5C07B`):** Muted brushed gold utilized for verified authentic stamps, limited edition tiers, member status, and price cross-outs.
- **Tertiary (`#25D366`):** Official WhatsApp green, optimized specifically for single-tap instant order and concierge checkout modules.
- **Neutral Core (`#0B0B0E` to `#141418`):** Matte obsidian background foundations. Elevated cards and surface layers transition into dark graphite (`#1A1A22`), keeping pure black (`#000000`) for absolute contrast borders.
- **Typography Neutrals:** High-visibility optical white (`#F4F4F6`) for primary text and muted silver-ash (`#8E8E98`) for specs, secondary descriptions, and metadata.

## Typography
Typography is paired to deliver high street credibility alongside transactional precision:

- **Display & Headlines (Syne):** Hyper-stylized, wide-stance, heavy-weight geometric letterforms. Used in all-caps or tight sentence case for campaign statements, product model names, and hype drops.
- **Body Content (Plus Jakarta Sans):** Highly legible, contemporary geometric sans delivering warm clarity for specifications, release notes, and shopping guarantees.
- **Labels, Badges, & Specs (Inter):** High-tracking, monospaced-feel utilitarian micro-type applied to inventory states, sneaker sizing grids, and cryptographic authenticity codes.

## Layout & Spacing
The storefront adopts a fluid 12-column grid on desktop screens scaling down to a continuous 4-column framework on mobile devices:

- **Edge Rhythm:** Desktop experiences use generous outer margins (`3rem`) to center focus on isolated product silhouettes. Mobile displays clamp margins to `1.25rem` to maximize horizontal real estate for multi-angle sneaker viewports.
- **Micro-Gaps:** Sizing selectors, swatch tiles, and thumbnail galleries lock into dense micro-spacing (`0.25rem` to `0.5rem`), conveying structural precision and utilitarian ergonomics.
- **Viewport Adjustments:** Horizontal scrolling carousels break outside screen boundaries on mobile, bleeding to edge with right-side peek cards that drive instinctive swipe behavior.

## Elevation & Depth
Depth avoids muddy diffuse dropshadows, leaning instead on **luminescent backlights** and **tactile structural outlines**:

- **Ground Zero (Base Layer):** `#0B0B0E` matte void.
- **Tier 1 (Surface Containers):** `#141418` cards equipped with a hairline border (`1px solid rgba(255, 255, 255, 0.08)`).
- **Tier 2 (Interactive Floating / Quick View):** `#1C1C24` backed by subtle orange ambient diffusion (`box-shadow: 0 12px 32px -8px rgba(255, 69, 0, 0.25)`).
- **Luminescent Accentuation:** Limited-edition badges and hero footwear silhouettes utilize back-stage radial gradients—an electric orange or brushed gold beam shining faintly from behind the shoe png to simulate high-end gallery spotlighting.

## Shapes
The structural language balances sharp, aggressive architectural containment with high-speed pill ergonomics:

- **Base Architecture (`roundedness: 1`):** Product containers, image viewports, and modal dialogs maintain crisp, slightly softened corners (`0.25rem` / `4px`). This structural sharpness preserves an industrial, techwear feel.
- **Pill Exceptions:** Interactive tags, size selectors, release badges, and primary action buttons utilize full capsule forms (`rounded-full` / `9999px`) to create high affordance and tactile contrast against the boxy grid.

## Components

### Buttons
- **Primary Purchase CTA:** Full pill capsule in high-vis neon orange (`#FF4500`), bold dark-slate typography (`#0B0B0E`), tracking `0.05em`. Active states compress downward (`scale: 0.98`) with an intense orange halo (`box-shadow: 0 0 24px rgba(255, 69, 0, 0.45)`).
- **Direct WhatsApp Commerce Button:** Pill-shaped, coated in vibrant green (`#25D366`), white bold text, paired with the WhatsApp icon. Positioned both within the product sticky rail and quick-buy actions for instant human-assisted checkout.
- **Secondary Ghost:** Translucent background with a `1px` high-contrast border (`rgba(255, 255, 255, 0.2)`) shifting to solid white hover with black text.

### Badges & Status Pills
- **Drop Status:** Ultra-compact pill badge with a pulsing status dot (`#FF4500` for "SOLD OUT SOON", `#25D366` for "IN STOCK").
- **Tier Label (Brushed Gold):** Subtle `#D4AF37` metallic fill with 15% opacity, a crisp golden border, and gold micro-type declaring "ARCHIVE" or "CERTIFIED AUTHENTIC".

### Product Cards & Hover Mechanics
- **Base State:** Matte `#141418` frame, razor-thin perimeter line, isolated footwear floating on transparent grounds.
- **Hover State:** Card shifts upward 4px, border tint highlights to primary orange (`rgba(255, 69, 0, 0.4)`), image zooms smoothly by 6%, and an instant "Quick WhatsApp Order" and "Size Rail" slides up from the card floor.

### Size Selectors & Inputs
- **Size Chips:** Square-proportioned micro-capsules (`rounded: 4px`). Out of stock items feature an angled slash line with dimmed text opacity (30%). Active size selected turns full neon orange fill with pitch-black font.
- **Search & Contact Fields:** Minimal dark input surfaces (`#1A1A22`), zero outer shadows, highlighted exclusively via a 1px neon orange outline upon focus.