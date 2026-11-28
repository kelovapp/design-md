---
version: alpha
name: Peloton
description: "Design tokens observed on the public home page of onepeloton.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Peloton."
colors:
  primary: "#DF1C2F"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#181A1D"
  on-surface-variant: "#65666A"
  surface-container: "#F5F7F9"
  outline: "#E4E6E7"
typography:
  headline-display:
    fontFamily: Inter
    fontSize: "48px"
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: "-0.004em"
  body-md:
    fontFamily: Inter
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.71
  label-md:
    fontFamily: Inter
    fontSize: "16px"
    fontWeight: 500
rounded:
  sm: "4px"
  md: "8px"
  lg: "18px"
  xl: "19px"
  full: "9999px"
spacing:
  container: "1224px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "28px"
    padding: "22px"
    height: "56px"
    typography: "{typography.label-md}"
  input-field:
    backgroundColor: "#FFFFFF"
    rounded: "2px"
    height: "50px"
---

# Peloton

Values measured on [onepeloton.com](https://onepeloton.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/peloton).

## Overview

A light page: #181A1D text on #FFFFFF. One family, Inter, for headlines and body. The home page headline is 48px at weight 600, tracked in to -0.004em. No drop shadow on the home page.

## Colors

- **Primary (#DF1C2F):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#181A1D):** page background and headline text. Contrast 17.4:1.
- **On-surface variant (#65666A):** secondary text, 5.7:1 on the surface.
- **Surface container (#F5F7F9):** the second background, for bands and cards.
- **Outline (#E4E6E7):** most common border colour.

## Typography

Headline stack as served: `Inter, sans-serif`.

- **headline-display:** Inter 48px, weight 600, line height 1.3, tracking -0.004em.
- **body-md:** Inter 14px, weight 400, line height 1.71.
- **label-md:** Inter 16px, weight 500.

## Layout

Content is held in a 1224px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 4px, md 8px, lg 18px, xl 19px, full 9999px. The main button uses 28px.

## Motion

Links and buttons change state in 150ms (`ease-in-out`).

## Components

- **button-primary:** 56px tall, 22px padding, 16px label at weight 500.
- **input-field:** 50px tall, 1px border in #888B93.

## Do's and Don'ts

- Do set headlines at weight 600.
- Do tighten large headlines (-0.004em at 48px); leave body text at its default tracking.
- Do keep body text at 14px with a 1.71 line height.
- Do keep #DF1C2F for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't copy the Peloton logo, illustrations, photos or wording, and don't present your product as made by or linked to Peloton.

---

Unofficial. Peloton is a trademark of its owner. These values describe how onepeloton.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
