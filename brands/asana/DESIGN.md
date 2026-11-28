---
version: alpha
name: Asana
description: "Design tokens observed on the public home page of asana.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Asana."
colors:
  primary: "#0D0D0D"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#0D0E10"
  on-surface-variant: "#3D3D3D"
  surface-container: "#F3F3F3"
  outline: "#F3F3F3"
typography:
  headline-display:
    fontFamily: TWK Lausanne
    fontSize: "102px"
    fontWeight: 300
    lineHeight: 0.9
    letterSpacing: "-0.025em"
  headline-lg:
    fontFamily: TWK Lausanne
    fontSize: "54px"
    fontWeight: 300
    lineHeight: 1
    letterSpacing: "-0.02em"
  headline-md:
    fontFamily: TWK Lausanne
    fontSize: "20px"
    fontWeight: 400
    lineHeight: 1.5
  body-lg:
    fontFamily: TWK Lausanne
    fontSize: "26px"
    fontWeight: 300
    lineHeight: 1.3
    letterSpacing: "0.02em"
  label-md:
    fontFamily: TWK Lausanne
    fontSize: "14px"
    fontWeight: 500
rounded:
  sm: "4px"
  md: "8px"
  lg: "20px"
  xl: "100px"
  full: "9999px"
spacing:
  container: "1312px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.xl}"
    padding: "16px"
    height: "44px"
    typography: "{typography.label-md}"
  input-field:
    backgroundColor: "#FFFFFF"
    rounded: "{rounded.sm}"
    height: "50px"
---

# Asana

Values measured on [asana.com](https://asana.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/asana).

## Overview

A light page: #0D0E10 text on #FFFFFF. One family, TWK Lausanne, for headlines and body. The home page headline is 102px at weight 300, tracked in to -0.025em. No drop shadow on the home page.

## Colors

- **Primary (#0D0D0D):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#0D0E10):** page background and headline text. Contrast 19.3:1.
- **On-surface variant (#3D3D3D):** secondary text, 10.9:1 on the surface.
- **Surface container (#F3F3F3):** the second background, for bands and cards.
- **Outline (#F3F3F3):** most common border colour.

## Typography

Headline stack as served: `TWK Lausanne, Helvetica Neue, Helvetica, sans-serif`.
TWK Lausanne is Asana's own or a licensed typeface. Without a license, use the page's own fallback (Helvetica Neue, Helvetica, sans-serif) or an open family of similar width.

- **headline-display:** TWK Lausanne 102px, weight 300, line height 0.9, tracking -0.025em.
- **headline-lg:** TWK Lausanne 54px, weight 300, line height 1, tracking -0.02em.
- **headline-md:** TWK Lausanne 20px, weight 400, line height 1.5.
- **body-lg:** TWK Lausanne 26px, weight 300, line height 1.3, tracking 0.02em.
- **label-md:** TWK Lausanne 14px, weight 500.

## Layout

Content is held in a 1312px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 4px, md 8px, lg 20px, xl 100px, full 9999px. The main button uses rounded.xl.

## Motion

Links and buttons change state in 300ms (`ease`).

## Components

- **button-primary:** 44px tall, 16px padding, 14px label at weight 500.
- **input-field:** 50px tall, 1px border in #CFCFCF.

## Do's and Don'ts

- Do set headlines at weight 300, not bold.
- Do tighten large headlines (-0.025em at 102px).
- Do set the paragraph under the headline larger than body text: 26px, line height 1.3.
- Do keep #0D0D0D for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't copy the Asana logo, illustrations, photos or wording, and don't present your product as made by or linked to Asana.

---

Unofficial. Asana is a trademark of its owner. These values describe how asana.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
