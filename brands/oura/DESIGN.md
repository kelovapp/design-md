---
version: alpha
name: Oura
description: "Design tokens observed on the public home page of ouraring.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Oura."
colors:
  primary: "#2A72DE"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#4A4741"
  on-surface-variant: "#838280"
  surface-container: "#F7F1E8"
typography:
  headline-display:
    fontFamily: Editorial New
    fontSize: "80px"
    fontWeight: 300
    lineHeight: 1.1
    letterSpacing: "-0.05em"
  headline-lg:
    fontFamily: Editorial New
    fontSize: "68px"
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: "-0.03em"
  headline-md:
    fontFamily: AkkuratLL
    fontSize: "40px"
    fontWeight: 300
    lineHeight: 1
  body-md:
    fontFamily: AkkuratLL
    fontSize: "14px"
    fontWeight: 700
    lineHeight: 1.5
  label-md:
    fontFamily: AkkuratLL
    fontSize: "16px"
    fontWeight: 700
rounded:
  sm: "4px"
  md: "8px"
  full: "9999px"
spacing:
  container: "1440px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    padding: "12px 24px"
    height: "48px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "#4A4741"
    textColor: "#F7F1E8"
    rounded: "{rounded.full}"
    height: "48px"
  input-field:
    backgroundColor: "#4A4741"
    rounded: "12px"
    height: "40px"
---

# Oura

Values measured on [ouraring.com](https://ouraring.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/oura).

## Overview

A light page: #4A4741 text on #FFFFFF. Editorial New for headlines, AkkuratLL for body text. The home page headline is 80px at weight 300, tracked in to -0.05em. No drop shadow on the home page.

## Colors

- **Primary (#2A72DE):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#4A4741):** page background and headline text. Contrast 9.3:1.
- **On-surface variant (#838280):** secondary text, 3.8:1 on the surface.
- **Surface container (#F7F1E8):** the second background, for bands and cards.

## Typography

Headline stack as served: `Editorial New, serif`.
Editorial New is Oura's own or a licensed typeface. Without a license, use the page's own fallback (serif) or an open family of similar width.

- **headline-display:** Editorial New 80px, weight 300, line height 1.1, tracking -0.05em.
- **headline-lg:** Editorial New 68px, weight 400, line height 1.1, tracking -0.03em.
- **headline-md:** AkkuratLL 40px, weight 300, line height 1.
- **body-md:** AkkuratLL 14px, weight 700, line height 1.5.
- **label-md:** AkkuratLL 16px, weight 700.

## Layout

Content is held in a 1440px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands, not shadows.

## Shapes

Radii in use: sm 4px, md 8px, full 9999px. The main button uses rounded.full.

## Motion

Links and buttons change state in 150ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 48px tall, 12px 24px padding, 16px label at weight 700.
- **button-secondary:** filled #4A4741, 48px tall.
- **input-field:** 40px tall, no border.

## Do's and Don'ts

- Do set headlines at weight 300, not bold.
- Do tighten large headlines (-0.05em at 80px); leave body text at its default tracking.
- Do keep body text at 14px with a 1.5 line height.
- Do keep #2A72DE for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Do use fully rounded (pill) buttons.
- Don't copy the Oura logo, illustrations, photos or wording, and don't present your product as made by or linked to Oura.

---

Unofficial. Oura is a trademark of its owner. These values describe how ouraring.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
