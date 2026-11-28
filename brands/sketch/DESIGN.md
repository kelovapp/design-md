---
version: alpha
name: Sketch
description: "Design tokens observed on the public home page of sketch.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Sketch."
colors:
  primary: "#151515"
  on-primary: "#FFFFFF"
  accent: "#0000EE"
  surface: "#F5F5F5"
  on-surface: "#212123"
  on-surface-variant: "#5C5C5C"
  surface-container: "#FFFFFF"
typography:
  headline-display:
    fontFamily: Reckless
    fontSize: "76px"
    fontWeight: 500
    lineHeight: 1
    letterSpacing: "-0.02em"
  headline-lg:
    fontFamily: Reckless
    fontSize: "44px"
    fontWeight: 500
    lineHeight: 1.09
    letterSpacing: "-0.023em"
  body-lg:
    fontFamily: Inter
    fontSize: "24px"
    fontWeight: 400
    lineHeight: 1.33
  label-md:
    fontFamily: Inter
    fontSize: "16px"
    fontWeight: 600
rounded:
  sm: "20px"
  md: "24px"
  full: "9999px"
spacing:
  container: "1400px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "11px 24px"
    height: "47px"
    typography: "{typography.label-md}"
  link:
    textColor: "{colors.accent}"
  input-field:
    backgroundColor: "#F9F9F9"
    rounded: "16px"
    height: "48px"
---

# Sketch

Values measured on [sketch.com](https://sketch.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/sketch).

## Overview

A light page: #212123 text on #F5F5F5. Reckless for headlines, Inter for body text. The home page headline is 76px at weight 500, tracked in to -0.02em. Some surfaces carry a shadow.

## Colors

- **Primary (#151515):** fill of the main call-to-action button, label in #FFFFFF.
- **Accent (#0000EE):** colour of inline links.
- **Surface (#F5F5F5) and on-surface (#212123):** page background and headline text. Contrast 14.7:1.
- **On-surface variant (#5C5C5C):** secondary text, 6.1:1 on the surface.
- **Surface container (#FFFFFF):** the second background, for bands and cards.

## Typography

Headline stack as served: `Reckless, serif`.
Reckless is Sketch's own or a licensed typeface. Without a license, use the page's own fallback (serif) or an open family of similar width.

- **headline-display:** Reckless 76px, weight 500, line height 1, tracking -0.02em.
- **headline-lg:** Reckless 44px, weight 500, line height 1.09, tracking -0.023em.
- **body-lg:** Inter 24px, weight 400, line height 1.33.
- **label-md:** Inter 16px, weight 600.

## Layout

Content is held in a 1400px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(0, 0, 0, 0.2) 0px 1px 3px 0px`.

## Shapes

Radii in use: sm 20px, md 24px, full 9999px. The main button uses rounded.md.

## Motion

Links and buttons change state in 125ms (`cubic-bezier(0.455, 0.03, 0.515, 0.955)`).

## Components

- **button-primary:** 47px tall, 11px 24px padding, 16px label at weight 600.
- **input-field:** 48px tall, no border.

## Do's and Don'ts

- Do set headlines at weight 500, not bold.
- Do tighten large headlines (-0.02em at 76px); leave body text at its default tracking.
- Do set the paragraph under the headline larger than body text: 24px, line height 1.33.
- Do keep #151515 for the main action on each screen.
- Don't copy the Sketch logo, illustrations, photos or wording, and don't present your product as made by or linked to Sketch.

---

Unofficial. Sketch is a trademark of its owner. These values describe how sketch.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
