---
version: alpha
name: Coda
description: "Design tokens observed on the public home page of coda.io, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Coda."
colors:
  primary: "#141413"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#292827"
  on-surface-variant: "#73716D"
  surface-container: "#FCFAF7"
  outline: "#DEDBD5"
typography:
  headline-display:
    fontFamily: Calibre
    fontSize: "72px"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "-0.045em"
  headline-lg:
    fontFamily: Calibre
    fontSize: "38px"
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: "-0.025em"
  body-lg:
    fontFamily: Inter
    fontSize: "22px"
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: "-0.03em"
  label-md:
    fontFamily: Inter
    fontSize: "16px"
    fontWeight: 600
rounded:
  sm: "4px"
  md: "8px"
  lg: "10px"
  xl: "12px"
spacing:
  container: "1200px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "8px 12px"
    height: "40px"
    typography: "{typography.label-md}"
---

# Coda

Values measured on [coda.io](https://coda.io/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/coda).

## Overview

A light page: #292827 text on #FFFFFF. Calibre for headlines, Inter for body text. The home page headline is 72px at weight 700, tracked in to -0.045em. Some surfaces carry a shadow.

## Colors

- **Primary (#141413):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#292827):** page background and headline text. Contrast 14.7:1.
- **On-surface variant (#73716D):** secondary text, 4.9:1 on the surface.
- **Surface container (#FCFAF7):** the second background, for bands and cards.
- **Outline (#DEDBD5):** most common border colour.

## Typography

Headline stack as served: `Calibre-R, sans-serif`.
Calibre is Coda's own or a licensed typeface. Without a license, use the page's own fallback (sans-serif) or an open family of similar width.

- **headline-display:** Calibre 72px, weight 700, line height 1, tracking -0.045em.
- **headline-lg:** Calibre 38px, weight 700, line height 1.1, tracking -0.025em.
- **body-lg:** Inter 22px, weight 400, line height 1.55, tracking -0.03em.
- **label-md:** Inter 16px, weight 600.

## Layout

Content is held in a 1200px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(0, 0, 0, 0.06) 0px 12px 24px -5px, rgba(0, 0, 0, 0.06) 0px 5px 10px -6px`.

## Shapes

Radii in use: sm 4px, md 8px, lg 10px, xl 12px. The main button uses rounded.md.

## Motion

Links and buttons change state in 150ms (`ease`).

## Components

- **button-primary:** 40px tall, 8px 12px padding, 16px label at weight 600.

## Do's and Don'ts

- Do set headlines at weight 700.
- Do tighten large headlines (-0.045em at 72px).
- Do set the paragraph under the headline larger than body text: 22px, line height 1.55.
- Do keep #141413 for the main action on each screen.
- Don't round buttons past 8px.
- Don't copy the Coda logo, illustrations, photos or wording, and don't present your product as made by or linked to Coda.

---

Unofficial. Coda is a trademark of its owner. These values describe how coda.io rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
