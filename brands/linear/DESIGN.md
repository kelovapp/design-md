---
version: alpha
name: Linear
description: "Design tokens observed on the public home page of linear.app, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Linear."
colors:
  primary: "#E5E5E6"
  on-primary: "#08090A"
  surface: "#08090A"
  on-surface: "#F7F8F8"
  on-surface-variant: "#8A8F98"
  surface-container: "#101112"
  outline: "#23252A"
typography:
  headline-display:
    fontFamily: Inter
    fontSize: "64px"
    fontWeight: 510
    lineHeight: 1
    letterSpacing: "-0.022em"
  headline-lg:
    fontFamily: Inter
    fontSize: "48px"
    fontWeight: 510
    lineHeight: 1
    letterSpacing: "-0.022em"
  headline-md:
    fontFamily: Inter
    fontSize: "20px"
    fontWeight: 590
    lineHeight: 1.33
    letterSpacing: "-0.012em"
  body-md:
    fontFamily: Inter
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: "-0.011em"
  label-md:
    fontFamily: Inter
    fontSize: "13px"
    fontWeight: 510
rounded:
  sm: "4px"
  md: "8px"
  lg: "9px"
  xl: "12px"
  full: "9999px"
spacing:
  container: "1436px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    padding: "12px"
    height: "32px"
    typography: "{typography.label-md}"
---

# Linear

Values measured on [linear.app](https://linear.app/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/linear).

## Overview

A dark page: #F7F8F8 text on #08090A. One family, Inter, for headlines and body. The home page headline is 64px at weight 510, tracked in to -0.022em. Some surfaces carry a shadow.

## Colors

- **Primary (#E5E5E6):** fill of the main call-to-action button, label in #08090A.
- **Surface (#08090A) and on-surface (#F7F8F8):** page background and headline text. Contrast 18.7:1.
- **On-surface variant (#8A8F98):** secondary text, 6.1:1 on the surface.
- **Surface container (#101112):** the second background, for bands and cards.
- **Outline (#23252A):** most common border colour.

## Typography

Headline stack as served: `Inter Variable, SF Pro Display, -apple-system, system-ui, Segoe UI, Roboto, Oxygen, Ubuntu…`.

- **headline-display:** Inter 64px, weight 510, line height 1, tracking -0.022em.
- **headline-lg:** Inter 48px, weight 510, line height 1, tracking -0.022em.
- **headline-md:** Inter 20px, weight 590, line height 1.33, tracking -0.012em.
- **body-md:** Inter 15px, weight 400, line height 1.6, tracking -0.011em.
- **label-md:** Inter 13px, weight 510.

## Layout

Content is held in a 1436px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(0, 0, 0, 0.25) 0px 2px 32px 0px`.

## Shapes

Radii in use: sm 4px, md 8px, lg 9px, xl 12px, full 9999px. The main button uses rounded.full.

## Motion

Links and buttons change state in 100ms (`ease`).

## Components

- **button-primary:** 32px tall, 12px padding, 13px label at weight 510.

## Do's and Don'ts

- Do set headlines at weight 510.
- Do tighten large headlines (-0.022em at 64px).
- Do keep body text at 15px with a 1.6 line height.
- Do keep #E5E5E6 for the main action on each screen.
- Do use fully rounded (pill) buttons.
- Don't copy the Linear logo, illustrations, photos or wording, and don't present your product as made by or linked to Linear.

---

Unofficial. Linear is a trademark of its owner. These values describe how linear.app rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
