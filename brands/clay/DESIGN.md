---
version: alpha
name: Clay
description: "Design tokens observed on the public home page of clay.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Clay."
colors:
  primary: "#CBD810"
  on-primary: "#000000"
  surface: "#FFFFFF"
  on-surface: "#000000"
  on-surface-variant: "#1B1A18"
  surface-container: "#F4F3F0"
  outline: "#F0F8FF"
typography:
  headline-display:
    fontFamily: Roobertvf
    fontSize: "88px"
    fontWeight: 575
    lineHeight: 1
    letterSpacing: "-0.04em"
  headline-lg:
    fontFamily: Roobertvf
    fontSize: "72px"
    fontWeight: 500
    lineHeight: 1
    letterSpacing: "-0.03em"
  headline-md:
    fontFamily: Roobertvf
    fontSize: "48px"
    fontWeight: 500
    lineHeight: 1
    letterSpacing: "-0.04em"
  body-lg:
    fontFamily: Roobertvf
    fontSize: "24px"
    fontWeight: 400
    lineHeight: 1.3
  label-md:
    fontFamily: Roobertvf
    fontSize: "18px"
    fontWeight: 500
rounded:
  sm: "12px"
  md: "14px"
  lg: "18px"
  xl: "24px"
  full: "9999px"
spacing:
  container: "1280px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "9px 18px"
    height: "47px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "#F3F2ED"
    textColor: "#000000"
    rounded: "{rounded.sm}"
    height: "39px"
---

# Clay

Values measured on [clay.com](https://clay.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/clay).

## Overview

A light page: #000000 text on #FFFFFF. One family, Roobertvf, for headlines and body. The home page headline is 88px at weight 575, tracked in to -0.04em. No drop shadow on the home page.

## Colors

- **Primary (#CBD810):** fill of the main call-to-action button, label in #000000.
- **Surface (#FFFFFF) and on-surface (#000000):** page background and headline text. Contrast 21.0:1.
- **On-surface variant (#1B1A18):** secondary text, 17.4:1 on the surface.
- **Surface container (#F4F3F0):** the second background, for bands and cards.
- **Outline (#F0F8FF):** most common border colour.

## Typography

Headline stack as served: `Roobertvf, Arial, sans-serif`.
Roobertvf is Clay's own or a licensed typeface. Without a license, use the page's own fallback (Arial, sans-serif) or an open family of similar width.

- **headline-display:** Roobertvf 88px, weight 575, line height 1, tracking -0.04em.
- **headline-lg:** Roobertvf 72px, weight 500, line height 1, tracking -0.03em.
- **headline-md:** Roobertvf 48px, weight 500, line height 1, tracking -0.04em.
- **body-lg:** Roobertvf 24px, weight 400, line height 1.3.
- **label-md:** Roobertvf 18px, weight 500.

## Layout

Content is held in a 1280px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 12px, md 14px, lg 18px, xl 24px, full 9999px. The main button uses rounded.sm.

## Motion

Links and buttons change state in 100ms (`ease-out`).

## Components

- **button-primary:** 47px tall, 9px 18px padding, 18px label at weight 500.
- **button-secondary:** filled #F3F2ED, 39px tall.

## Do's and Don'ts

- Do set headlines at weight 575.
- Do tighten large headlines (-0.04em at 88px); leave body text at its default tracking.
- Do set the paragraph under the headline larger than body text: 24px, line height 1.3.
- Do keep #CBD810 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't copy the Clay logo, illustrations, photos or wording, and don't present your product as made by or linked to Clay.

---

Unofficial. Clay is a trademark of its owner. These values describe how clay.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
