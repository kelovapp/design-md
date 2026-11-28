---
version: alpha
name: Miro
description: "Design tokens observed on the public home page of miro.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Miro."
colors:
  primary: "#FDE050"
  on-primary: "#1C1C1E"
  surface: "#FBFAF7"
  on-surface: "#000000"
  on-surface-variant: "#666666"
  surface-container: "#FFFFFF"
  outline: "#C7CAD5"
typography:
  headline-display:
    fontFamily: Apris Regular
    fontSize: "56px"
    fontWeight: 400
    lineHeight: 1.1
  headline-lg:
    fontFamily: Roobert PRO Regular
    fontSize: "36px"
    fontWeight: 400
    lineHeight: 1.15
  headline-md:
    fontFamily: Roobert PRO Regular
    fontSize: "24px"
    fontWeight: 400
    lineHeight: 1.19
  body-lg:
    fontFamily: Roobert PRO Regular
    fontSize: "20px"
    fontWeight: 400
    lineHeight: 1.5
  label-md:
    fontFamily: Roobert PRO
    fontSize: "16px"
    fontWeight: 900
rounded:
  sm: "8px"
  md: "20px"
  lg: "32px"
  xl: "40px"
  full: "9999px"
spacing:
  container: "1200px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "8px 12px"
    height: "40px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#1C1C1E"
    rounded: "{rounded.sm}"
    height: "38px"
  input-field:
    backgroundColor: "#FFFFFF"
    rounded: "{rounded.sm}"
    height: "48px"
---

# Miro

Values measured on [miro.com](https://miro.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/miro).

## Overview

A light page: #000000 text on #FBFAF7. Apris Regular for headlines, Roobert PRO Regular for body text. The home page headline is 56px at weight 400. Some surfaces carry a shadow.

## Colors

- **Primary (#FDE050):** fill of the main call-to-action button, label in #1C1C1E.
- **Surface (#FBFAF7) and on-surface (#000000):** page background and headline text. Contrast 20.1:1.
- **On-surface variant (#666666):** secondary text, 5.5:1 on the surface.
- **Surface container (#FFFFFF):** the second background, for bands and cards.
- **Outline (#C7CAD5):** most common border colour.

## Typography

Headline stack as served: `Apris Regular, Apris Regular Placeholder, sans-serif`.
Apris Regular is Miro's own or a licensed typeface. Without a license, use the page's own fallback (Apris Regular Placeholder, sans-serif) or an open family of similar width.

- **headline-display:** Apris Regular 56px, weight 400, line height 1.1.
- **headline-lg:** Roobert PRO Regular 36px, weight 400, line height 1.15.
- **headline-md:** Roobert PRO Regular 24px, weight 400, line height 1.19.
- **body-lg:** Roobert PRO Regular 20px, weight 400, line height 1.5.
- **label-md:** Roobert PRO 16px, weight 900.

## Layout

Content is held in a 1200px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(0, 0, 0, 0.12) 0px 2px 8px 0px`.

## Shapes

Radii in use: sm 8px, md 20px, lg 32px, xl 40px, full 9999px. The main button uses rounded.sm.

## Motion

Links and buttons change state in 150ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 40px tall, 8px 12px padding, 16px label at weight 900.
- **button-secondary:** outlined, #C7CAD5 border, 38px tall.
- **input-field:** 48px tall, 1px border in #E9EAEF.

## Do's and Don'ts

- Do set headlines at weight 400, not bold.
- Do set the paragraph under the headline larger than body text: 20px, line height 1.5.
- Do keep #FDE050 for the main action on each screen.
- Don't round buttons past 8px.
- Don't copy the Miro logo, illustrations, photos or wording, and don't present your product as made by or linked to Miro.

---

Unofficial. Miro is a trademark of its owner. These values describe how miro.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
