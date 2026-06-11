---
name: L'Amour Eternal
colors:
  surface: '#fbf9f5'
  surface-dim: '#dbdad6'
  surface-bright: '#fbf9f5'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3ef'
  surface-container: '#efeeea'
  surface-container-high: '#eae8e4'
  surface-container-highest: '#e4e2de'
  on-surface: '#1b1c1a'
  on-surface-variant: '#5a403c'
  inverse-surface: '#30312e'
  inverse-on-surface: '#f2f0ed'
  outline: '#8e706b'
  outline-variant: '#e3beb8'
  surface-tint: '#b52619'
  primary: '#610000'
  on-primary: '#ffffff'
  primary-container: '#8b0000'
  on-primary-container: '#ff907f'
  inverse-primary: '#ffb4a8'
  secondary: '#70585b'
  on-secondary: '#ffffff'
  secondary-container: '#f8d8db'
  on-secondary-container: '#755d5f'
  tertiary: '#735c00'
  on-tertiary: '#ffffff'
  tertiary-container: '#cca730'
  on-tertiary-container: '#4f3e00'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdad4'
  primary-fixed-dim: '#ffb4a8'
  on-primary-fixed: '#410000'
  on-primary-fixed-variant: '#920703'
  secondary-fixed: '#fbdbde'
  secondary-fixed-dim: '#debfc2'
  on-secondary-fixed: '#281719'
  on-secondary-fixed-variant: '#574144'
  tertiary-fixed: '#ffe088'
  tertiary-fixed-dim: '#e9c349'
  on-tertiary-fixed: '#241a00'
  on-tertiary-fixed-variant: '#574500'
  background: '#fbf9f5'
  on-background: '#1b1c1a'
  surface-variant: '#e4e2de'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 64px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.0'
    letterSpacing: 0.08em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  container-max: 1200px
  gutter: 24px
---

## Brand & Style
The brand personality is romantic, sophisticated, and deeply emotive. This design system is crafted to evoke a sense of intimacy and timeless elegance, specifically targeting users looking for premium gift experiences, romantic dining, or luxury event planning. 

The aesthetic style is **Modern Romanticism**. It blends classical editorial elegance with contemporary softness. We avoid the "kitsch" often associated with the holiday by prioritizing high-quality whitespace, refined serif typography, and subtle tactile metaphors. The UI should feel like a high-end invitation: tactile, thoughtful, and warm.

## Colors
The color palette is built on a foundation of "Cream" (#FFFDF9) to provide a warmer, more antique feel than pure white. 

- **Primary (Deep Red):** Used for primary actions, critical brand moments, and high-level headings. It represents passion and depth.
- **Secondary (Soft Pink/Blush):** Used for background surfaces, subtle highlights, and secondary UI elements to soften the visual impact.
- **Tertiary (Gold Accents):** Reserved for decorative flourishes, dividers, and "premium" status indicators. Use sparingly to maintain its impact.
- **Neutral (Charcoal Rose):** Used for body text and icons to ensure legibility while maintaining the warm color temperature of the system.

## Typography
The typography system relies on the high-contrast elegance of **Playfair Display** for all display and headline roles. This serif typeface brings an editorial, luxury feel to the interface. 

For body text and functional UI labels, **Plus Jakarta Sans** is used. Its slightly rounded terminals and open apertures provide excellent readability and a friendly, modern counterpoint to the formal serif. 

**Usage Notes:**
- Use `display-lg` for hero sections with tight letter spacing.
- `label-sm` should always be uppercase with generous letter spacing to act as a "brow" or "kicker" above headlines.
- Avoid using the serif for blocks of text longer than three lines; switch to the sans-serif for optimal legibility.

## Layout & Spacing
The layout follows a **Fluid Grid** model with generous margins to reinforce the premium brand positioning. 

- **Desktop:** 12-column grid with 24px gutters and 80px side margins.
- **Mobile:** 4-column grid with 16px gutters and 20px side margins.

The spacing rhythm is based on an 8px scale. For romantic storytelling components (like hero sections or photo galleries), use `xl` (80px) vertical padding to create a sense of breath and focus. Information-dense areas like checkout or forms should compress to `md` (24px) spacing.

## Elevation & Depth
This design system uses **Tonal Layers** combined with **Ambient Shadows** to create a soft, inviting depth. 

- **Surfaces:** Use subtle blush tints (#FADADD at 10-20% opacity) for cards and containers rather than pure white.
- **Shadows:** Shadows should be highly diffused and tinted with the primary red color (e.g., `rgba(139, 0, 0, 0.08)`). This "Warm Shadow" approach prevents the UI from looking clinical or cold.
- **Dividers:** Use delicate 1px lines in Gold (#D4AF37) or thin horizontal "tapered" rules that fade out at the edges for a classic stationery feel.

## Shapes
The shape language is defined by **Rounded (Level 2)** geometry. This choice avoids the aggression of sharp corners while maintaining enough structure to feel professional rather than overly "bubbly."

- **Standard Elements:** 0.5rem (8px) radius for buttons and inputs.
- **Large Cards/Containers:** 1rem (16px) radius for a softer, more pillowed appearance.
- **Motifs:** Incorporate heart motifs sparingly as decorative icons or background watermarks. They should be stylized and thin-stroked, matching the weight of the typography.

## Components
- **Buttons:** Primary buttons use the Deep Red background with White text. Secondary buttons should be Gold-outlined with a Cream background. All buttons feature a subtle transition that increases shadow diffusion on hover.
- **Input Fields:** Use "Stationery Style" inputs—bottom borders only or very light blush-tinted backgrounds with 8px rounded corners. The focus state should be a subtle Gold glow.
- **Cards:** Cards should utilize a Cream (#FFFDF9) surface with a 1px Blush border and an ambient warm shadow.
- **Chips/Badges:** Use Soft Blush backgrounds with Deep Red text for "New," "Popular," or "Sold Out" tags.
- **Dividers:** Incorporate a small, stylized heart icon in the center of a horizontal Gold line for editorial breaks.
- **Imagery:** Photos should have slightly softened corners (16px) and a warm-toned filter to maintain consistency with the Cream/Gold palette.