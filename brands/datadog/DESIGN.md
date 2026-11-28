---
version: alpha
name: Datadog
description: "Design tokens observed on the public home page of datadoghq.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Datadog."
colors:
  primary: "#632CA6"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#212529"
  on-surface-variant: "#555555"
  surface-container: "#EEEEEE"
typography:
  headline-display:
    fontFamily: National
    fontSize: "68px"
    fontWeight: 600
    lineHeight: 1
  headline-lg:
    fontFamily: National
    fontSize: "36px"
    fontWeight: 600
    lineHeight: 1.11
  body-lg:
    fontFamily: National
    fontSize: "22px"
    fontWeight: 300
    lineHeight: 1.36
  label-md:
    fontFamily: National
    fontSize: "18px"
    fontWeight: 700
rounded:
  md: "4px"
spacing:
  container: "1342px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "16px 24px"
    height: "54px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#632CA6"
    rounded: "{rounded.md}"
    height: "54px"
---

# Datadog

Values measured on [datadoghq.com](https://datadoghq.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/datadog).

## Overview

A light page: #212529 text on #FFFFFF. One family, National, for headlines and body. The home page headline is 68px at weight 600. Some surfaces carry a shadow.

## Colors

- **Primary (#632CA6):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#212529):** page background and headline text. Contrast 15.4:1.
- **On-surface variant (#555555):** secondary text, 7.5:1 on the surface.
- **Surface container (#EEEEEE):** the second background, for bands and cards.

## Typography

Headline stack as served: `NationalWeb, Helvetica, Arial, sans-serif`.
National is Datadog's own or a licensed typeface. Without a license, use the page's own fallback (Helvetica, Arial, sans-serif) or an open family of similar width.

- **headline-display:** National 68px, weight 600, line height 1.
- **headline-lg:** National 36px, weight 600, line height 1.11.
- **body-lg:** National 22px, weight 300, line height 1.36.
- **label-md:** National 18px, weight 700.

## Layout

Content is held in a 1342px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(0, 0, 0, 0.07) 0px 0px 8px 8px`.

## Shapes

Radii in use: md 4px. The main button uses rounded.md.

## Motion

Links and buttons change state in 150ms (`ease-in-out`).

## Components

- **button-primary:** 54px tall, 16px 24px padding, 18px label at weight 700.
- **button-secondary:** outlined, #632CA6 border, 54px tall.

## Do's and Don'ts

- Do set headlines at weight 600.
- Do set the paragraph under the headline larger than body text: 22px, line height 1.36.
- Do keep #632CA6 for the main action on each screen.
- Don't round buttons past 4px.
- Don't copy the Datadog logo, illustrations, photos or wording, and don't present your product as made by or linked to Datadog.

---

Unofficial. Datadog is a trademark of its owner. These values describe how datadoghq.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
