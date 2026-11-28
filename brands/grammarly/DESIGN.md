---
version: alpha
name: Grammarly
description: "Design tokens observed on the public home page of grammarly.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Grammarly."
colors:
  primary: "#027E6F"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#0E101A"
  on-surface-variant: "#2E2E2E"
  surface-container: "#F5F5F5"
  outline: "#EBEBEB"
typography:
  headline-display:
    fontFamily: Matter
    fontSize: "46px"
    fontWeight: 670
    lineHeight: 1.09
    letterSpacing: "-0.01em"
  headline-lg:
    fontFamily: Matter
    fontSize: "36px"
    fontWeight: 670
    lineHeight: 1.11
    letterSpacing: "-0.01em"
  headline-md:
    fontFamily: Matter
    fontSize: "20px"
    fontWeight: 600
    lineHeight: 1.2
  body-lg:
    fontFamily: glyph
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.44
  label-md:
    fontFamily: Glyph
    fontSize: "14px"
    fontWeight: 400
rounded:
  sm: "4px"
  md: "6px"
  lg: "8px"
  full: "9999px"
spacing:
  container: "1280px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "8px"
    height: "34px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#4D536E"
    rounded: "{rounded.md}"
    height: "60px"
---

# Grammarly

Values measured on [grammarly.com](https://grammarly.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/grammarly).

## Overview

A light page: #0E101A text on #FFFFFF. Matter for headlines, glyph for body text. The home page headline is 46px at weight 670, tracked in to -0.01em. No drop shadow on the home page.

## Colors

- **Primary (#027E6F):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#0E101A):** page background and headline text. Contrast 19.0:1.
- **On-surface variant (#2E2E2E):** secondary text, 13.6:1 on the surface.
- **Surface container (#F5F5F5):** the second background, for bands and cards.
- **Outline (#EBEBEB):** most common border colour.

## Typography

Headline stack as served: `matter, sans-serif`.
Matter is Grammarly's own or a licensed typeface. Without a license, use the page's own fallback (sans-serif) or an open family of similar width.

- **headline-display:** Matter 46px, weight 670, line height 1.09, tracking -0.01em.
- **headline-lg:** Matter 36px, weight 670, line height 1.11, tracking -0.01em.
- **headline-md:** Matter 20px, weight 600, line height 1.2.
- **body-lg:** glyph 18px, weight 400, line height 1.44.
- **label-md:** Glyph 14px, weight 400.

## Layout

Content is held in a 1280px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 4px, md 6px, lg 8px, full 9999px. The main button uses rounded.md.

## Motion

Links and buttons change state in 200ms (`ease`).

## Components

- **button-primary:** 34px tall, 8px padding, 14px label at weight 400.
- **button-secondary:** outlined, #6D758D border, 60px tall.

## Do's and Don'ts

- Do set headlines at weight 670.
- Do tighten large headlines (-0.01em at 46px); leave body text at its default tracking.
- Do set the paragraph under the headline larger than body text: 18px, line height 1.44.
- Do keep #027E6F for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't round buttons past 6px.
- Don't copy the Grammarly logo, illustrations, photos or wording, and don't present your product as made by or linked to Grammarly.

---

Unofficial. Grammarly is a trademark of its owner. These values describe how grammarly.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
