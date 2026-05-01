---
name: CineLoad Cinematic
colors:
  surface: '#131315'
  surface-dim: '#131315'
  surface-bright: '#39393b'
  surface-container-lowest: '#0e0e10'
  surface-container-low: '#1b1b1d'
  surface-container: '#1f1f21'
  surface-container-high: '#2a2a2c'
  surface-container-highest: '#353437'
  on-surface: '#e5e1e4'
  on-surface-variant: '#d7c3ae'
  inverse-surface: '#e5e1e4'
  inverse-on-surface: '#303032'
  outline: '#9f8e7a'
  outline-variant: '#524534'
  surface-tint: '#ffb955'
  primary: '#ffc880'
  on-primary: '#452b00'
  primary-container: '#f5a623'
  on-primary-container: '#644000'
  inverse-primary: '#835500'
  secondary: '#c6c6cb'
  on-secondary: '#2e3034'
  secondary-container: '#45474b'
  on-secondary-container: '#b4b5ba'
  tertiary: '#9bd9ff'
  on-tertiary: '#00344a'
  tertiary-container: '#3ac2ff'
  on-tertiary-container: '#004d6a'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffddb4'
  primary-fixed-dim: '#ffb955'
  on-primary-fixed: '#291800'
  on-primary-fixed-variant: '#633f00'
  secondary-fixed: '#e2e2e7'
  secondary-fixed-dim: '#c6c6cb'
  on-secondary-fixed: '#1a1c1f'
  on-secondary-fixed-variant: '#45474b'
  tertiary-fixed: '#c4e7ff'
  tertiary-fixed-dim: '#7cd0ff'
  on-tertiary-fixed: '#001e2c'
  on-tertiary-fixed-variant: '#004c69'
  background: '#131315'
  on-background: '#e5e1e4'
  surface-variant: '#353437'
typography:
  display-lg:
    fontFamily: Outfit
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  h1:
    fontFamily: Outfit
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
  h2:
    fontFamily: Outfit
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  h3:
    fontFamily: Outfit
    fontSize: 20px
    fontWeight: '500'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: '500'
    lineHeight: '1.2'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  gutter: 20px
  margin: 24px
---

## Brand & Style

The brand personality is premium, immersive, and high-performance, designed to evoke the feeling of a private screening room. The target audience consists of cinephiles and media collectors who value high-fidelity visuals and a frictionless downloading experience. 

The design style is **High-Contrast / Modern** with a cinematic lean. It utilizes a deep black foundation to let movie key art and metadata shine, creating a "theatrical" atmosphere. By combining sleek typography with subtle tactile elements—like soft elevation and warm amber accents—the UI feels both cutting-edge and inviting. The aesthetic prioritizes legibility and visual hierarchy to ensure the app remains functional even in low-light environments.

## Colors

The palette is anchored by a "True Dark" foundation. The deep black background (#0D0D0F) provides infinite depth, while tiered surfaces (#141416) and cards (#1C1C1F) create structural separation without breaking the immersion. 

The primary accent is a warm amber (#F5A623), used strategically for primary actions, progress indicators, and highlights to mimic the glow of a cinema projector. Typography relies on High-Contrast White (#F0F0F5) for primary information and a muted slate grey (#8A8A9A) for secondary metadata to maintain a clean visual hierarchy.

## Typography

This design system uses a dual-font strategy. **Outfit** is utilized for all headings and display text; its geometric nature and wide character set provide a modern, editorial feel that reflects high-end cinema branding. **Inter** is used for all UI elements, body copy, and data-heavy labels to ensure maximum legibility and functional clarity. Use tight letter spacing for large headlines to increase impact, and slight tracking for uppercase labels to improve readability at small scales.

## Layout & Spacing

The layout follows a **Fixed Grid** model for desktop and a **Fluid Grid** for mobile. On larger screens, content is centered within a 1280px container to prevent eye strain. A 4px baseline grid ensures vertical rhythm across all components.

Margins are set at 24px to provide "breathing room" against the dark background, while gutters of 20px keep content blocks distinct. Spacing between related items (like a movie title and its release year) should use `xs` (8px), while spacing between sections should use `xl` (32px) to maintain a clear narrative flow.

## Elevation & Depth

Visual hierarchy is achieved through **Tonal Layering** and **Soft Shadows**. In this design system, depth is communicated by shifting colors from the background (#0D0D0F) to the surface (#141416) and finally to the card level (#1C1C1F). 

Elevated components, such as active cards or dropdown menus, utilize a soft ambient shadow: `rgba(0,0,0,0.4)` with a 12px blur and 4px vertical offset. This creates a subtle lift that distinguishes interactive elements without relying on heavy borders. When a user interacts with a card, a slight scale-up (1.02x) combined with an intensified shadow provides tactile feedback.

## Shapes

The shape language is refined and varied to distinguish between content and utility. Movie posters and content containers use a 12px radius (`card_radius`) for a modern, soft-rectangle look. Interactive triggers like buttons use a slightly sharper 8px radius (`button_radius`) to appear more "clickable" and precise. Categories and metadata tags use a 24px pill shape (`chip_radius`) to contrast against the rectangular grid of movie posters.

## Components

- **Buttons**: Primary buttons are solid Amber (#F5A623) with black text for high visibility. Secondary buttons are outlined in #8A8A9A with #F0F0F5 text.
- **Chips**: Use the 24px pill radius. Background should be `rgba(255,255,255,0.05)` with a 1px border of `rgba(255,255,255,0.1)`.
- **Cards**: Utilize the 12px radius. Feature a subtle gradient overlay at the bottom to ensure white text is readable over movie posters.
- **Input Fields**: Background matches the Surface color (#141416) with an 8px radius. Use a 1px amber border only on focus.
- **Progress Bars**: Used for download tracking. The track is Surface (#141416) and the filler is a horizontal gradient of Amber (#F5A623) to a slightly lighter orange.
- **Lists**: Rows should be separated by a subtle divider using `rgba(255,255,255,0.05)` to maintain a sleek, unified look.
- **Glass Overlays**: For modal backgrounds, use a 10px backdrop blur with 60% opacity of the Background color (#0D0D0F).