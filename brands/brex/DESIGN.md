---
version: alpha
name: Brex
description: "Design tokens observed on the public home page of brex.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Brex."
colors:
  primary: "#FF3D00"
  on-primary: "#FCFCFD"
  surface: "#FFFFFF"
  on-surface: "#15191E"
  on-surface-variant: "#60646C"
  surface-container: "#F3F3F7"
typography:
  headline-display:
    fontFamily: Inter
    fontSize: "72px"
    fontWeight: 600
    lineHeight: 1
    letterSpacing: "-0.02em"
  headline-lg:
    fontFamily: Inter
    fontSize: "20px"
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: "-0.02em"
  body-sm:
    fontFamily: Inter
    fontSize: "12px"
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: "-0.02em"
  label-md:
    fontFamily: Inter
    fontSize: "14px"
    fontWeight: 400
rounded:
  sm: "6px"
  md: "10px"
  lg: "12px"
  full: "9999px"
spacing:
  container: "1600px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "12px"
    height: "36px"
    typography: "{typography.label-md}"
---

# Brex

Values measured on [brex.com](https://brex.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/brex).

## Overview

A light page: #15191E text on #FFFFFF. One family, Inter, for headlines and body. The home page headline is 72px at weight 600, tracked in to -0.02em. Some surfaces carry a shadow.

## Colors

- **Primary (#FF3D00):** fill of the main call-to-action button, label in #FCFCFD.
- **Surface (#FFFFFF) and on-surface (#15191E):** page background and headline text. Contrast 17.7:1.
- **On-surface variant (#60646C):** secondary text, 5.9:1 on the surface.
- **Surface container (#F3F3F7):** the second background, for bands and cards.

## Typography

Headline stack as served: `inter, Inter Display Fallback, inter, inter Fallback, sans-serif`.

- **headline-display:** Inter 72px, weight 600, line height 1, tracking -0.02em.
- **headline-lg:** Inter 20px, weight 400, line height 1.2, tracking -0.02em.
- **body-sm:** Inter 12px, weight 400, line height 1.5, tracking -0.02em.
- **label-md:** Inter 14px, weight 400.

## Layout

Content is held in a 1600px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(66, 87, 138, 0.15) 0px 1px 0px 0px`.

## Shapes

Radii in use: sm 6px, md 10px, lg 12px, full 9999px. The main button uses rounded.md.

## Motion

Links and buttons change state in 500ms (`ease`).

## Components

- **button-primary:** 36px tall, 12px padding, 14px label at weight 400.

## Do's and Don'ts

- Do set headlines at weight 600.
- Do tighten large headlines (-0.02em at 72px).
- Do keep #FF3D00 for the main action on each screen.
- Don't copy the Brex logo, illustrations, photos or wording, and don't present your product as made by or linked to Brex.

---

Unofficial. Brex is a trademark of its owner. These values describe how brex.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
