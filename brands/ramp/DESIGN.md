---
version: alpha
name: Ramp
description: "Design tokens observed on the public home page of ramp.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Ramp."
colors:
  primary: "#2B2E35"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#4A5568"
  surface-container: "#F7FAFC"
typography:
  headline-display:
    fontFamily: Lausanne
    fontSize: "64px"
    fontWeight: 400
    lineHeight: 1
  headline-lg:
    fontFamily: Lausanne
    fontSize: "28px"
    fontWeight: 400
    lineHeight: 1.14
  headline-md:
    fontFamily: Lausanne
    fontSize: "24px"
    fontWeight: 400
    lineHeight: 1.17
  body-md:
    fontFamily: Lausanne
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.43
  label-md:
    fontFamily: Inter
    fontSize: "14px"
    fontWeight: 600
rounded:
  sm: "6px"
  md: "8px"
  lg: "12px"
  xl: "16px"
  full: "9999px"
spacing:
  container: "1440px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "8px 16px"
    height: "36px"
    typography: "{typography.label-md}"
---

# Ramp

Values measured on [ramp.com](https://ramp.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/ramp).

## Overview

A light page: #4A5568 text on #FFFFFF. One family, Lausanne, for headlines and body. The home page headline is 64px at weight 400. No drop shadow on the home page.

## Colors

- **Primary (#2B2E35):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#4A5568):** page background and headline text. Contrast 7.5:1.
- **Surface container (#F7FAFC):** the second background, for bands and cards.

## Typography

Headline stack as served: `Lausanne, Arial, sans-serif`.
Lausanne is Ramp's own or a licensed typeface. Without a license, use the page's own fallback (Arial, sans-serif) or an open family of similar width.

- **headline-display:** Lausanne 64px, weight 400, line height 1.
- **headline-lg:** Lausanne 28px, weight 400, line height 1.14.
- **headline-md:** Lausanne 24px, weight 400, line height 1.17.
- **body-md:** Lausanne 14px, weight 400, line height 1.43.
- **label-md:** Inter 14px, weight 600.

## Layout

Content is held in a 1440px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands, not shadows.

## Shapes

Radii in use: sm 6px, md 8px, lg 12px, xl 16px, full 9999px. The main button uses rounded.sm.

## Motion

Links and buttons change state in 300ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 36px tall, 8px 16px padding, 14px label at weight 600.

## Do's and Don'ts

- Do set headlines at weight 400, not bold.
- Do keep body text at 14px with a 1.43 line height.
- Do keep #2B2E35 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't round buttons past 6px.
- Don't copy the Ramp logo, illustrations, photos or wording, and don't present your product as made by or linked to Ramp.

---

Unofficial. Ramp is a trademark of its owner. These values describe how ramp.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
