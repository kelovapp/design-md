---
version: alpha
name: Pitch
description: "Design tokens observed on the public home page of pitch.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Pitch."
colors:
  primary: "#5318EB"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#0C021C"
  on-surface-variant: "#363636"
  surface-container: "#EBE3FE"
typography:
  headline-display:
    fontFamily: Mark Pro
    fontSize: "180px"
    fontWeight: 700
    lineHeight: 0.8
    letterSpacing: "-0.04em"
  headline-md:
    fontFamily: Mark Pro
    fontSize: "28px"
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: "-0.02em"
  body-lg:
    fontFamily: Eina 03 Regular
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: "-0.02em"
  label-md:
    fontFamily: Mark Pro
    fontSize: "14px"
    fontWeight: 400
rounded:
  sm: "4px"
  md: "20px"
  lg: "30px"
  xl: "40px"
spacing:
  container: "1224px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "8px 16px"
    height: "36px"
    typography: "{typography.label-md}"
---

# Pitch

Values measured on [pitch.com](https://pitch.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/pitch).

## Overview

A light page: #0C021C text on #FFFFFF. Mark Pro for headlines, Eina 03 Regular for body text. The home page headline is 180px at weight 700, tracked in to -0.04em. Some surfaces carry a shadow.

## Colors

- **Primary (#5318EB):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#0C021C):** page background and headline text. Contrast 20.2:1.
- **On-surface variant (#363636):** secondary text, 12.1:1 on the surface.
- **Surface container (#EBE3FE):** the second background, for bands and cards.

## Typography

Headline stack as served: `Mark Pro Bold, Mark Pro Bold Placeholder, sans-serif`.
Mark Pro is Pitch's own or a licensed typeface. Without a license, use the page's own fallback (Mark Pro Bold Placeholder, sans-serif) or an open family of similar width.

- **headline-display:** Mark Pro 180px, weight 700, line height 0.8, tracking -0.04em.
- **headline-md:** Mark Pro 28px, weight 700, line height 1.2, tracking -0.02em.
- **body-lg:** Eina 03 Regular 18px, weight 400, line height 1.6, tracking -0.02em.
- **label-md:** Mark Pro 14px, weight 400.

## Layout

Content is held in a 1224px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(198, 165, 255, 0.35) 0px 20px 60px -20px`.

## Shapes

Radii in use: sm 4px, md 20px, lg 30px, xl 40px. The main button uses rounded.sm.

## Motion

Links and buttons change state in 150ms (`ease`).

## Components

- **button-primary:** 36px tall, 8px 16px padding, 14px label at weight 400.

## Do's and Don'ts

- Do set headlines at weight 700.
- Do tighten large headlines (-0.04em at 180px).
- Do set the paragraph under the headline larger than body text: 18px, line height 1.6.
- Do keep #5318EB for the main action on each screen.
- Don't round buttons past 4px.
- Don't copy the Pitch logo, illustrations, photos or wording, and don't present your product as made by or linked to Pitch.

---

Unofficial. Pitch is a trademark of its owner. These values describe how pitch.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
