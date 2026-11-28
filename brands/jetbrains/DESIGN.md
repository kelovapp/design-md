---
version: alpha
name: JetBrains
description: "Design tokens observed on the public home page of jetbrains.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with JetBrains."
colors:
  primary: "#19191C"
  on-primary: "#FFFFFF"
  accent: "#0000EE"
  surface: "#000000"
  on-surface: "#FFFFFF"
  surface-container: "#19191C"
typography:
  headline-display:
    fontFamily: JetBrains Sans
    fontSize: "29px"
    fontWeight: 300
    lineHeight: 1.34
  body-lg:
    fontFamily: JetBrains Sans
    fontSize: "20px"
    fontWeight: 400
    lineHeight: 1.4
  label-md:
    fontFamily: JetBrains Sans
    fontSize: "16px"
    fontWeight: 400
rounded:
  sm: "4px"
  md: "6px"
  lg: "8px"
  xl: "24px"
spacing:
  container: "1276px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "20px"
    padding: "8px 24px"
    height: "40px"
    typography: "{typography.label-md}"
  link:
    textColor: "{colors.accent}"
---

# JetBrains

Values measured on [jetbrains.com](https://jetbrains.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/jetbrains).

## Overview

A dark page: #FFFFFF text on #000000. One family, JetBrains Sans, for headlines and body. The home page headline is 29px at weight 300. No drop shadow on the home page.

## Colors

- **Primary (#19191C):** fill of the main call-to-action button, label in #FFFFFF.
- **Accent (#0000EE):** colour of inline links.
- **Surface (#000000) and on-surface (#FFFFFF):** page background and headline text. Contrast 21.0:1.
- **Surface container (#19191C):** the second background, for bands and cards.

## Typography

Headline stack as served: `JetBrains Sans, Inter, system-ui, -apple-system, system-ui, Segoe UI, Roboto, Oxygen, Ubun…`.
JetBrains Sans is JetBrains's own or a licensed typeface. Without a license, use the page's own fallback (Inter, system-ui, -apple-system) or an open family of similar width.

- **headline-display:** JetBrains Sans 29px, weight 300, line height 1.34.
- **body-lg:** JetBrains Sans 20px, weight 400, line height 1.4.
- **label-md:** JetBrains Sans 16px, weight 400.

## Layout

Content is held in a 1276px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands, not shadows.

## Shapes

Radii in use: sm 4px, md 6px, lg 8px, xl 24px. The main button uses 20px.

## Motion

Links and buttons change state in 100ms (`ease`).

## Components

- **button-primary:** 40px tall, 8px 24px padding, 16px label at weight 400.

## Do's and Don'ts

- Do set headlines at weight 300, not bold.
- Do set the paragraph under the headline larger than body text: 20px, line height 1.4.
- Do keep #19191C for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't copy the JetBrains logo, illustrations, photos or wording, and don't present your product as made by or linked to JetBrains.

---

Unofficial. JetBrains is a trademark of its owner. These values describe how jetbrains.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
