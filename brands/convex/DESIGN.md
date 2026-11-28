---
version: alpha
name: Convex
description: "Design tokens observed on the public home page of convex.dev, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Convex."
colors:
  primary: "#F3B01C"
  on-primary: "#141414"
  surface: "#F6EEDB"
  on-surface: "#141414"
  on-surface-variant: "#4F4F52"
  surface-container: "#FAF4E9"
  outline: "#C1CDD1"
typography:
  headline-display:
    fontFamily: Neue Haas Grotesk Display
    fontSize: "60px"
    fontWeight: 900
    lineHeight: 0.85
    letterSpacing: "-0.04em"
  headline-md:
    fontFamily: gtAmerica
    fontSize: "20px"
    fontWeight: 500
    lineHeight: 1.5
  body-md:
    fontFamily: gtAmerica
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.25
  label-md:
    fontFamily: gtAmerica
    fontSize: "14px"
    fontWeight: 500
rounded:
  sm: "4px"
  md: "6px"
  lg: "8px"
  xl: "16px"
  full: "9999px"
spacing:
  container: "1536px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    padding: "6px 10px"
    height: "28px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#FFFFFF"
    rounded: "{rounded.full}"
    height: "46px"
---

# Convex

Values measured on [convex.dev](https://convex.dev/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/convex).

## Overview

A light page: #141414 text on #F6EEDB. Neue Haas Grotesk Display for headlines, gtAmerica for body text. The home page headline is 60px at weight 900, tracked in to -0.04em. Some surfaces carry a shadow.

## Colors

- **Primary (#F3B01C):** fill of the main call-to-action button, label in #141414.
- **Surface (#F6EEDB) and on-surface (#141414):** page background and headline text. Contrast 15.9:1.
- **On-surface variant (#4F4F52):** secondary text, 7.1:1 on the surface.
- **Surface container (#FAF4E9):** the second background, for bands and cards.
- **Outline (#C1CDD1):** most common border colour.

## Typography

Headline stack as served: `neue-haas-grotesk-display, gtAmerica, sans-serif`.
Neue Haas Grotesk Display is Convex's own or a licensed typeface. Without a license, use the page's own fallback (gtAmerica, sans-serif) or an open family of similar width.

- **headline-display:** Neue Haas Grotesk Display 60px, weight 900, line height 0.85, tracking -0.04em.
- **headline-md:** gtAmerica 20px, weight 500, line height 1.5.
- **body-md:** gtAmerica 14px, weight 400, line height 1.25.
- **label-md:** gtAmerica 14px, weight 500.

## Layout

Content is held in a 1536px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(0, 0, 0, 0.1) 0px 4px 6px -1px, rgba(0, 0, 0, 0.1) 0px 2px 4px -2px`.

## Shapes

Radii in use: sm 4px, md 6px, lg 8px, xl 16px, full 9999px. The main button uses rounded.full.

## Motion

Links and buttons change state in 150ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 28px tall, 6px 10px padding, 14px label at weight 500.
- **button-secondary:** outlined, #FFFFFF border, 46px tall.

## Do's and Don'ts

- Do set headlines at weight 900.
- Do tighten large headlines (-0.04em at 60px); leave body text at its default tracking.
- Do keep body text at 14px with a 1.25 line height.
- Do keep #F3B01C for the main action on each screen.
- Do use fully rounded (pill) buttons.
- Don't copy the Convex logo, illustrations, photos or wording, and don't present your product as made by or linked to Convex.

---

Unofficial. Convex is a trademark of its owner. These values describe how convex.dev rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
