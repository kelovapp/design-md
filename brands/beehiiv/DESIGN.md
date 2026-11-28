---
version: alpha
name: beehiiv
description: "Design tokens observed on the public home page of beehiiv.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with beehiiv."
colors:
  primary: "#FFFFFF"
  on-primary: "#060419"
  surface: "#060419"
  on-surface: "#FFFFFF"
  on-surface-variant: "#DDDCE8"
  outline: "#0B0D2A"
typography:
  headline-display:
    fontFamily: Clash Grotesk
    fontSize: "60px"
    fontWeight: 700
    lineHeight: 1
  headline-lg:
    fontFamily: Clash Grotesk
    fontSize: "48px"
    fontWeight: 700
    lineHeight: 1
  headline-md:
    fontFamily: SatoshiFont
    fontSize: "24px"
    fontWeight: 700
    lineHeight: 1.33
  body-lg:
    fontFamily: SatoshiFont
    fontSize: "20px"
    fontWeight: 500
    lineHeight: 1.4
  label-md:
    fontFamily: SatoshiFont
    fontSize: "14px"
    fontWeight: 600
rounded:
  sm: "6px"
  md: "8px"
  lg: "12px"
  full: "9999px"
spacing:
  container: "1280px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "8px 12px"
    height: "36px"
    typography: "{typography.label-md}"
---

# beehiiv

Values measured on [beehiiv.com](https://beehiiv.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/beehiiv).

## Overview

A dark page: #FFFFFF text on #060419. Clash Grotesk for headlines, SatoshiFont for body text. The home page headline is 60px at weight 700. No drop shadow on the home page.

## Colors

- **Primary (#FFFFFF):** fill of the main call-to-action button, label in #060419.
- **Surface (#060419) and on-surface (#FFFFFF):** page background and headline text. Contrast 20.2:1.
- **On-surface variant (#DDDCE8):** secondary text, 14.9:1 on the surface.
- **Outline (#0B0D2A):** most common border colour.

## Typography

Headline stack as served: `ClashGroteskFont, ClashGroteskFont Fallback, sans-serif`.
Clash Grotesk is beehiiv's own or a licensed typeface. Without a license, use the page's own fallback (sans-serif) or an open family of similar width.

- **headline-display:** Clash Grotesk 60px, weight 700, line height 1.
- **headline-lg:** Clash Grotesk 48px, weight 700, line height 1.
- **headline-md:** SatoshiFont 24px, weight 700, line height 1.33.
- **body-lg:** SatoshiFont 20px, weight 500, line height 1.4.
- **label-md:** SatoshiFont 14px, weight 600.

## Layout

Content is held in a 1280px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 6px, md 8px, lg 12px, full 9999px. The main button uses rounded.sm.

## Motion

Links and buttons change state in 150ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 36px tall, 8px 12px padding, 14px label at weight 600.

## Do's and Don'ts

- Do set headlines at weight 700.
- Do set the paragraph under the headline larger than body text: 20px, line height 1.4.
- Do keep #FFFFFF for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't round buttons past 6px.
- Don't copy the beehiiv logo, illustrations, photos or wording, and don't present your product as made by or linked to beehiiv.

---

Unofficial. beehiiv is a trademark of its owner. These values describe how beehiiv.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
