---
version: alpha
name: Granola
description: "Design tokens observed on the public home page of granola.ai, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Granola."
colors:
  primary: "#5B6F00"
  on-primary: "#FCFCF8"
  surface: "#FFFFFF"
  on-surface: "#292929"
  on-surface-variant: "#72726E"
  surface-container: "#F7F7F2"
  outline: "#DEDEDE"
typography:
  headline-display:
    fontFamily: Quadrant
    fontSize: "86.4px"
    fontWeight: 400
    lineHeight: 0.93
    letterSpacing: "-0.02em"
  headline-lg:
    fontFamily: Quadrant
    fontSize: "48px"
    fontWeight: 400
    lineHeight: 1
  headline-md:
    fontFamily: Quadrant
    fontSize: "24px"
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: "-0.01em"
  body-md:
    fontFamily: melange
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1.23
    letterSpacing: "0.01em"
  label-md:
    fontFamily: melange
    fontSize: "16px"
    fontWeight: 430
rounded:
  sm: "4px"
  md: "8px"
  lg: "16px"
  xl: "24px"
  full: "9999px"
spacing:
  container: "1280px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    padding: "9px 24px"
    height: "56px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "#D7D7D7"
    textColor: "#000000"
    rounded: "64px"
    height: "36px"
---

# Granola

Values measured on [granola.ai](https://granola.ai/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/granola).

## Overview

A light page: #292929 text on #FFFFFF. Quadrant for headlines, melange for body text. The home page headline is 86.4px at weight 400, tracked in to -0.02em. Some surfaces carry a shadow.

## Colors

- **Primary (#5B6F00):** fill of the main call-to-action button, label in #FCFCF8.
- **Surface (#FFFFFF) and on-surface (#292929):** page background and headline text. Contrast 14.5:1.
- **On-surface variant (#72726E):** secondary text, 4.8:1 on the surface.
- **Surface container (#F7F7F2):** the second background, for bands and cards.
- **Outline (#DEDEDE):** most common border colour.

## Typography

Headline stack as served: `quadrant, quadrant Fallback`.
Quadrant is Granola's own or a licensed typeface. Without a license, use the page's own fallback or an open family of similar width.

- **headline-display:** Quadrant 86.4px, weight 400, line height 0.93, tracking -0.02em.
- **headline-lg:** Quadrant 48px, weight 400, line height 1.
- **headline-md:** Quadrant 24px, weight 400, line height 1.05, tracking -0.01em.
- **body-md:** melange 13px, weight 400, line height 1.23, tracking 0.01em.
- **label-md:** melange 16px, weight 430.

## Layout

Content is held in a 1280px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(0, 0, 0, 0.15) 0px 8px 48px 0px`.

## Shapes

Radii in use: sm 4px, md 8px, lg 16px, xl 24px, full 9999px. The main button uses rounded.full.

## Motion

Links and buttons change state in 150ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 56px tall, 9px 24px padding, 16px label at weight 430.
- **button-secondary:** filled #D7D7D7, 36px tall.

## Do's and Don'ts

- Do set headlines at weight 400, not bold.
- Do tighten large headlines (-0.02em at 86.4px).
- Do keep body text at 13px with a 1.23 line height.
- Do keep #5B6F00 for the main action on each screen.
- Do use fully rounded (pill) buttons.
- Don't copy the Granola logo, illustrations, photos or wording, and don't present your product as made by or linked to Granola.

---

Unofficial. Granola is a trademark of its owner. These values describe how granola.ai rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
