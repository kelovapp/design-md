---
version: alpha
name: Replicate
description: "Design tokens observed on the public home page of replicate.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Replicate."
colors:
  primary: "#000000"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#202020"
  on-surface-variant: "#646464"
  surface-container: "#F9F9F9"
typography:
  headline-display:
    fontFamily: Basier Square
    fontSize: "24px"
    fontWeight: 400
    lineHeight: 1.33
  body-md:
    fontFamily: Basier Square
    fontSize: "16px"
    fontWeight: 600
    lineHeight: 1.5
  label-md:
    fontFamily: Basier Square
    fontSize: "18px"
    fontWeight: 400
rounded:
  md: "2px"
  full: "9999px"
spacing:
  container: "1280px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "0px"
    padding: "12px 16px"
    height: "54px"
    typography: "{typography.label-md}"
  input-field:
    backgroundColor: "{colors.surface}"
    rounded: "0px"
    height: "34px"
---

# Replicate

Values measured on [replicate.com](https://replicate.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/replicate).

## Overview

A light page: #202020 text on #FFFFFF. One family, Basier Square, for headlines and body. The home page headline is 24px at weight 400. No drop shadow on the home page.

## Colors

- **Primary (#000000):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#202020):** page background and headline text. Contrast 16.3:1.
- **On-surface variant (#646464):** secondary text, 5.9:1 on the surface.
- **Surface container (#F9F9F9):** the second background, for bands and cards.

## Typography

Headline stack as served: `basier-square, ui-sans-serif, system-ui, -apple-system, system-ui, Segoe UI, Roboto, Noto …`.
Basier Square is Replicate's own or a licensed typeface. Without a license, use the page's own fallback (ui-sans-serif, system-ui, -apple-system) or an open family of similar width.

- **headline-display:** Basier Square 24px, weight 400, line height 1.33.
- **body-md:** Basier Square 16px, weight 600, line height 1.5.
- **label-md:** Basier Square 18px, weight 400.

## Layout

Content is held in a 1280px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands, not shadows.

## Shapes

Radii in use: md 2px, full 9999px. The main button uses square corners.

## Motion

Links and buttons change state in 150ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 54px tall, 12px 16px padding, 18px label at weight 400.
- **input-field:** 34px tall, 1px border.

## Do's and Don'ts

- Do set headlines at weight 400, not bold.
- Do keep body text at 16px with a 1.5 line height.
- Do keep #000000 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Do keep buttons square-cornered.
- Don't copy the Replicate logo, illustrations, photos or wording, and don't present your product as made by or linked to Replicate.

---

Unofficial. Replicate is a trademark of its owner. These values describe how replicate.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
