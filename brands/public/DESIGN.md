---
version: alpha
name: Public
description: "Design tokens observed on the public home page of public.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Public."
colors:
  primary: "#000000"
  on-primary: "#FFFFFF"
  accent: "#0027B3"
  surface: "#FFFFFF"
  on-surface: "#000000"
  outline: "#DCE2EA"
typography:
  headline-display:
    fontFamily: Denton
    fontSize: "48px"
    fontWeight: 300
    lineHeight: 1.12
  headline-md:
    fontFamily: Invest Pro
    fontSize: "24px"
    fontWeight: 400
    lineHeight: 1.17
  body-md:
    fontFamily: Invest Pro
    fontSize: "14px"
    fontWeight: 500
    lineHeight: 1.29
  label-md:
    fontFamily: Invest Pro
    fontSize: "14px"
    fontWeight: 400
rounded:
  sm: "4px"
  md: "6px"
  lg: "16px"
  full: "9999px"
spacing:
  container: "1344px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    padding: "16px"
    height: "42px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#000000"
    rounded: "{rounded.full}"
    height: "42px"
  link:
    textColor: "{colors.accent}"
---

# Public

Values measured on [public.com](https://public.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/public).

## Overview

A light page: #000000 text on #FFFFFF. Denton for headlines, Invest Pro for body text. The home page headline is 48px at weight 300. No drop shadow on the home page.

## Colors

- **Primary (#000000):** fill of the main call-to-action button, label in #FFFFFF.
- **Accent (#0027B3):** colour of inline links.
- **Surface (#FFFFFF) and on-surface (#000000):** page background and headline text. Contrast 21.0:1.
- **Outline (#DCE2EA):** most common border colour.

## Typography

Headline stack as served: `Denton, Times New Roman, serif`.
Denton is Public's own or a licensed typeface. Without a license, use the page's own fallback (Times New Roman, serif) or an open family of similar width.

- **headline-display:** Denton 48px, weight 300, line height 1.12.
- **headline-md:** Invest Pro 24px, weight 400, line height 1.17.
- **body-md:** Invest Pro 14px, weight 500, line height 1.29.
- **label-md:** Invest Pro 14px, weight 400.

## Layout

Content is held in a 1344px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 4px, md 6px, lg 16px, full 9999px. The main button uses rounded.full.

## Motion

Links and buttons change state in 100ms (`ease-in-out`).

## Components

- **button-primary:** 42px tall, 16px padding, 14px label at weight 400.
- **button-secondary:** outlined, #DCE2EA border, 42px tall.

## Do's and Don'ts

- Do set headlines at weight 300, not bold.
- Do keep body text at 14px with a 1.29 line height.
- Do keep #000000 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Do use fully rounded (pill) buttons.
- Don't copy the Public logo, illustrations, photos or wording, and don't present your product as made by or linked to Public.

---

Unofficial. Public is a trademark of its owner. These values describe how public.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
