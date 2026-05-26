---
name: Clinical Precision & Human Warmth
colors:
  surface: '#f8f9ff'
  surface-dim: '#cbdbf5'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e5eeff'
  surface-container-high: '#dce9ff'
  surface-container-highest: '#d3e4fe'
  on-surface: '#0b1c30'
  on-surface-variant: '#43474f'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#747781'
  outline-variant: '#c4c6d1'
  surface-tint: '#3e5e95'
  primary: '#00193c'
  on-primary: '#ffffff'
  primary-container: '#002d62'
  on-primary-container: '#7796d1'
  inverse-primary: '#abc7ff'
  secondary: '#006a63'
  on-secondary: '#ffffff'
  secondary-container: '#79f7ea'
  on-secondary-container: '#007169'
  tertiary: '#131b1f'
  on-tertiary: '#ffffff'
  tertiary-container: '#273034'
  on-tertiary-container: '#8e989d'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d7e2ff'
  primary-fixed-dim: '#abc7ff'
  on-primary-fixed: '#001b3f'
  on-primary-fixed-variant: '#24467c'
  secondary-fixed: '#79f7ea'
  secondary-fixed-dim: '#5adace'
  on-secondary-fixed: '#00201d'
  on-secondary-fixed-variant: '#00504a'
  tertiary-fixed: '#dbe4ea'
  tertiary-fixed-dim: '#bfc8ce'
  on-tertiary-fixed: '#141d21'
  on-tertiary-fixed-variant: '#3f484d'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
typography:
  headline-xl:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Manrope
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Manrope
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Manrope
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  caption:
    fontFamily: Manrope
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1200px
  gutter: 24px
  margin-mobile: 16px
  section-gap-lg: 80px
  section-gap-sm: 40px
---

## Brand & Style

This design system is built for a premium dental healthcare experience that balances clinical excellence with a welcoming, family-oriented atmosphere. The aesthetic follows a **Corporate / Modern** approach with **Minimalist** influences, prioritizing clarity, white space, and an uncompromising sense of hygiene.

The visual narrative avoids the coldness of traditional medical environments by using soft shape language and a refreshing accent palette. It aims to evoke a feeling of "calm confidence"—reassuring patients through structural stability while providing a modern, frictionless digital experience.

## Colors

The palette is anchored by **Deep Navy**, representing authority, tradition, and medical expertise. This is contrasted against **Pure White** backgrounds to maximize the perception of cleanliness and sterility.

**Mint Turquoise** serves as the primary action color, providing a fresh, energetic contrast that feels modern and approachable. A **Soft Sky Blue** (tertiary) is used for subtle background containers to soften the interface, while a neutral Slate Grey handles secondary information and supporting text.

## Typography

The typography strategy uses two complementary sans-serifs. **Plus Jakarta Sans** is used for headlines; its soft, rounded terminals provide an optimistic and friendly "human" touch to the brand. 

**Manrope** is the workhorse for body copy and UI elements. Its geometric but highly legible structure ensures that medical information is easy to digest and professional. We use generous line-heights to maintain a feeling of airiness and prevent information density from feeling overwhelming to patients.

## Layout & Spacing

The design system utilizes a **12-column fluid grid** for desktop and a **4-column grid** for mobile. We lean heavily into a "Center-Focused" layout philosophy, ensuring that important health information is never lost in the periphery.

Spacing follows an 8px rhythmic scale. Large section gaps (80px+) are used to separate different service areas, reinforcing the "Minimalist" brand pillar by allowing the content to breathe. Margins are kept wide on desktop to create a premium, editorial feel that differentiates the clinic from cluttered, budget-oriented competitors.

## Elevation & Depth

To maintain a sense of clinical "flatness" and honesty, we avoid heavy shadows. Instead, we use **Tonal Layers** and **Soft Ambient Shadows**.

- **Level 1 (Surface):** Pure White (#FFFFFF) for the main background.
- **Level 2 (Containers):** Soft Sky Blue (#F0F9FF) with no shadow, used to group related content like dental service lists.
- **Level 3 (Floating):** Used only for primary cards and modals. These utilize an ultra-diffused shadow (15% opacity of the Navy primary color) with a 20px blur to make them feel like they are gently resting on the surface.

This approach creates depth without adding visual "noise" or "dirt" to the clean interface.

## Shapes

Shape language is intentionally **Rounded (Level 2)**. In a dental context, sharp corners can subconsciously trigger anxiety related to "needles" or "sharp tools." 

By using a 0.5rem (8px) base radius for standard components and up to 1.5rem (24px) for larger cards, we create a "Friendly Professionalism." Buttons and interaction points use slightly more pronounced curves to feel tactile and safe to click.

## Components

### Buttons
Primary buttons use a solid Navy background with white text for maximum authority. Secondary "Appointment" buttons use the Mint Turquoise to stand out. All buttons feature a subtle hover state that increases the shadow diffusion rather than changing the color drastically.

### Input Fields
Fields are designed with a "Hygienic" look: white backgrounds, light grey borders, and a Mint Turquoise focus ring. Labels are always visible above the field in the `label-md` style to ensure accessibility.

### Cards
Service and Doctor cards use a Level 2 roundedness with a very thin (1px) border in a light sky-blue shade. This replaces heavy shadows to keep the UI looking "light."

### Special Components: "Trust Badges"
Small chips or labels used to display certifications or years of experience. These should use the Tertiary Blue background with Navy text to remain subtle but informative.

### Appointment Calendar
The calendar interface should be high-contrast, using the Navy color for selected dates and the Mint color for "Available" slots, ensuring patients can quickly identify their next visit.