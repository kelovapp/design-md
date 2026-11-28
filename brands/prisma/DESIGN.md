---
version: alpha
name: Prisma
description: "Design tokens observed on the public home page of prisma.io, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Prisma."
colors:
  primary: "#151515"
  on-primary: "#F9FAF5"
  surface: "#FFFFFF"
  on-surface: "#151515"
  on-surface-variant: "#646567"
  surface-container: "#DCFDFF"
  outline: "#B3F4F9"
typography:
  headline-display:
    fontFamily: Sora
    fontSize: "62px"
    fontWeight: 500
    lineHeight: 1.06
  headline-lg:
    fontFamily: Sora
    fontSize: "48px"
    fontWeight: 500
    lineHeight: 1.1
  headline-md:
    fontFamily: Sora
    fontSize: "30px"
    fontWeight: 500
    lineHeight: 1.2
  body-lg:
    fontFamily: Inter
    fontSize: "18px"
    fontWeight: 380
    lineHeight: 1.63
  label-md:
    fontFamily: Inter
    fontSize: "14px"
    fontWeight: 600
rounded:
  sm: "8px"
  md: "10px"
  lg: "14px"
  xl: "18px"
  full: "9999px"
spacing:
  container: "1536px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    padding: "8px 16px"
    height: "36px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#3A3B3C"
    rounded: "{rounded.full}"
    height: "48px"
---

# Prisma

Values measured on [prisma.io](https://prisma.io/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/prisma).

## Overview

A light page: #151515 text on #FFFFFF. Sora for headlines, Inter for body text. The home page headline is 62px at weight 500. No drop shadow on the home page.

## Colors

- **Primary (#151515):** fill of the main call-to-action button, label in #F9FAF5.
- **Surface (#FFFFFF) and on-surface (#151515):** page background and headline text. Contrast 18.3:1.
- **On-surface variant (#646567):** secondary text, 5.8:1 on the surface.
- **Surface container (#DCFDFF):** the second background, for bands and cards.
- **Outline (#B3F4F9):** most common border colour.

## Typography

Headline stack as served: `Sora, Sora Fallback`.

- **headline-display:** Sora 62px, weight 500, line height 1.06.
- **headline-lg:** Sora 48px, weight 500, line height 1.1.
- **headline-md:** Sora 30px, weight 500, line height 1.2.
- **body-lg:** Inter 18px, weight 380, line height 1.63.
- **label-md:** Inter 14px, weight 600.

## Layout

Content is held in a 1536px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 8px, md 10px, lg 14px, xl 18px, full 9999px. The main button uses rounded.full.

## Motion

Links and buttons change state in 150ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 36px tall, 8px 16px padding, 14px label at weight 600.
- **button-secondary:** outlined, #646567 border, 48px tall.

## Do's and Don'ts

- Do set headlines at weight 500, not bold.
- Do set the paragraph under the headline larger than body text: 18px, line height 1.63.
- Do keep #151515 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Do use fully rounded (pill) buttons.
- Don't copy the Prisma logo, illustrations, photos or wording, and don't present your product as made by or linked to Prisma.

---

Unofficial. Prisma is a trademark of its owner. These values describe how prisma.io rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
