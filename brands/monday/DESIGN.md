---
version: alpha
name: monday.com
description: "Design tokens observed on the public home page of monday.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with monday.com."
colors:
  primary: "#6161FF"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#000000"
  on-surface-variant: "#7C7B7B"
  surface-container: "#F3F4F5"
  outline: "#F3F4F5"
typography:
  headline-display:
    fontFamily: Poppins
    fontSize: "56px"
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: "-0.04em"
  headline-lg:
    fontFamily: Poppins
    fontSize: "56px"
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: "-0.03em"
  headline-md:
    fontFamily: Poppins
    fontSize: "28px"
    fontWeight: 400
    lineHeight: 1.3
  body-md:
    fontFamily: Poppins
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.6
  label-md:
    fontFamily: Poppins
    fontSize: "13px"
    fontWeight: 300
rounded:
  sm: "24px"
  md: "28px"
  lg: "32px"
  xl: "160px"
  full: "9999px"
spacing:
  container: "1104px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.xl}"
    padding: "12px 16px"
    height: "42px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#6161FF"
    rounded: "80px"
    height: "40px"
---

# monday.com

Values measured on [monday.com](https://monday.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/monday).

## Overview

A light page: #000000 text on #FFFFFF. One family, Poppins, for headlines and body. The home page headline is 56px at weight 400, tracked in to -0.04em. Some surfaces carry a shadow.

## Colors

- **Primary (#6161FF):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#000000):** page background and headline text. Contrast 21.0:1.
- **On-surface variant (#7C7B7B):** secondary text, 4.2:1 on the surface.
- **Surface container (#F3F4F5):** the second background, for bands and cards.
- **Outline (#F3F4F5):** most common border colour.

## Typography

Headline stack as served: `Poppins, Arial, sans-serif`.

- **headline-display:** Poppins 56px, weight 400, line height 1.2, tracking -0.04em.
- **headline-lg:** Poppins 56px, weight 400, line height 1.2, tracking -0.03em.
- **headline-md:** Poppins 28px, weight 400, line height 1.3.
- **body-md:** Poppins 17px, weight 400, line height 1.6.
- **label-md:** Poppins 13px, weight 300.

## Layout

Content is held in a 1104px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(0, 0, 0, 0.1) 0px 1.5px 8px 0px`.

## Shapes

Radii in use: sm 24px, md 28px, lg 32px, xl 160px, full 9999px. The main button uses rounded.xl.

## Motion

Links and buttons change state in 250ms (`ease`).

## Components

- **button-primary:** 42px tall, 12px 16px padding, 13px label at weight 300.
- **button-secondary:** outlined, #6161FF border, 40px tall.

## Do's and Don'ts

- Do set headlines at weight 400, not bold.
- Do tighten large headlines (-0.04em at 56px); leave body text at its default tracking.
- Do keep body text at 17px with a 1.6 line height.
- Do keep #6161FF for the main action on each screen.
- Don't copy the monday.com logo, illustrations, photos or wording, and don't present your product as made by or linked to monday.com.

---

Unofficial. monday.com is a trademark of its owner. These values describe how monday.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
