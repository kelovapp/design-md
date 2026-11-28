---
version: alpha
name: Semrush
description: "Design tokens observed on the public home page of semrush.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Semrush."
colors:
  primary: "#C190FF"
  on-primary: "#181E15"
  surface: "#FFFFFF"
  on-surface: "#181E15"
  on-surface-variant: "#6C6E79"
  surface-container: "#F3F6F6"
typography:
  headline-display:
    fontFamily: Lazzer
    fontSize: "84px"
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: "-0.04em"
  headline-lg:
    fontFamily: Lazzer
    fontSize: "40px"
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: "-0.04em"
  body-lg:
    fontFamily: Lazzer
    fontSize: "18px"
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: "-0.02em"
  label-md:
    fontFamily: Lazzer
    fontSize: "16px"
    fontWeight: 600
rounded:
  sm: "5px"
  md: "12px"
  lg: "18px"
  xl: "100px"
spacing:
  container: "1440px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.xl}"
    padding: "32px"
    height: "60px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#181E15"
    rounded: "{rounded.xl}"
    height: "50px"
---

# Semrush

Values measured on [semrush.com](https://semrush.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/semrush).

## Overview

A light page: #181E15 text on #FFFFFF. One family, Lazzer, for headlines and body. The home page headline is 84px at weight 600, tracked in to -0.04em. Some surfaces carry a shadow.

## Colors

- **Primary (#C190FF):** fill of the main call-to-action button, label in #181E15.
- **Surface (#FFFFFF) and on-surface (#181E15):** page background and headline text. Contrast 17.0:1.
- **On-surface variant (#6C6E79):** secondary text, 5.1:1 on the surface.
- **Surface container (#F3F6F6):** the second background, for bands and cards.

## Typography

Headline stack as served: `Lazzer, sans-serif`.
Lazzer is Semrush's own or a licensed typeface. Without a license, use the page's own fallback (sans-serif) or an open family of similar width.

- **headline-display:** Lazzer 84px, weight 600, line height 1.1, tracking -0.04em.
- **headline-lg:** Lazzer 40px, weight 600, line height 1.2, tracking -0.04em.
- **body-lg:** Lazzer 18px, weight 500, line height 1.5, tracking -0.02em.
- **label-md:** Lazzer 16px, weight 600.

## Layout

Content is held in a 1440px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(0, 0, 0, 0.05) 0px 2px 12px 0px`.

## Shapes

Radii in use: sm 5px, md 12px, lg 18px, xl 100px. The main button uses rounded.xl.

## Motion

Links and buttons change state in 200ms (`ease-in-out`).

## Components

- **button-primary:** 60px tall, 32px padding, 16px label at weight 600.
- **button-secondary:** outlined, #181E15 border, 50px tall.

## Do's and Don'ts

- Do set headlines at weight 600.
- Do tighten large headlines (-0.04em at 84px).
- Do set the paragraph under the headline larger than body text: 18px, line height 1.5.
- Do keep #C190FF for the main action on each screen.
- Don't copy the Semrush logo, illustrations, photos or wording, and don't present your product as made by or linked to Semrush.

---

Unofficial. Semrush is a trademark of its owner. These values describe how semrush.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
