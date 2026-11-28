---
version: alpha
name: Krea
description: "Design tokens observed on the public home page of krea.ai, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Krea."
colors:
  primary: "#FFFFFF"
  on-primary: "#000000"
  surface: "#000000"
  on-surface: "#FFFFFF"
  on-surface-variant: "#737373"
  outline: "#262626"
typography:
  headline-display:
    fontFamily: Suisse Intl
    fontSize: "60px"
    fontWeight: 400
    lineHeight: 1.05
  headline-md:
    fontFamily: Suisse Intl
    fontSize: "24px"
    fontWeight: 600
    lineHeight: 1.33
  body-md:
    fontFamily: Suisse Intl
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.43
  label-md:
    fontFamily: Suisse Intl
    fontSize: "14px"
    fontWeight: 450
rounded:
  sm: "8px"
  md: "14px"
  lg: "16px"
  xl: "32px"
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
    backgroundColor: "#262626"
    textColor: "#FFFFFF"
    rounded: "{rounded.full}"
    height: "36px"
---

# Krea

Values measured on [krea.ai](https://krea.ai/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/krea).

## Overview

A dark page: #FFFFFF text on #000000. One family, Suisse Intl, for headlines and body. The home page headline is 60px at weight 400. Some surfaces carry a shadow.

## Colors

- **Primary (#FFFFFF):** fill of the main call-to-action button, label in #000000.
- **Surface (#000000) and on-surface (#FFFFFF):** page background and headline text. Contrast 21.0:1.
- **On-surface variant (#737373):** secondary text, 4.4:1 on the surface.
- **Outline (#262626):** most common border colour.

## Typography

Headline stack as served: `Suisse Intl, ui-sans-serif, system-ui, sans-serif, Apple Color Emoji, Segoe UI Emoji, Sego…`.
Suisse Intl is Krea's own or a licensed typeface. Without a license, use the page's own fallback (ui-sans-serif, system-ui, sans-serif) or an open family of similar width.

- **headline-display:** Suisse Intl 60px, weight 400, line height 1.05.
- **headline-md:** Suisse Intl 24px, weight 600, line height 1.33.
- **body-md:** Suisse Intl 14px, weight 400, line height 1.43.
- **label-md:** Suisse Intl 14px, weight 450.

## Layout

Content is held in a 1536px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(0, 0, 0, 0.2) 0px 9px 8px 0px, rgba(0, 0, 0, 0.2) 0px 6px 4px -1px`.

## Shapes

Radii in use: sm 8px, md 14px, lg 16px, xl 32px, full 9999px. The main button uses rounded.full.

## Motion

Links and buttons change state in 150ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 36px tall, 8px 16px padding, 14px label at weight 450.
- **button-secondary:** filled #262626, 36px tall.

## Do's and Don'ts

- Do set headlines at weight 400, not bold.
- Do keep body text at 14px with a 1.43 line height.
- Do keep #FFFFFF for the main action on each screen.
- Do use fully rounded (pill) buttons.
- Don't copy the Krea logo, illustrations, photos or wording, and don't present your product as made by or linked to Krea.

---

Unofficial. Krea is a trademark of its owner. These values describe how krea.ai rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
