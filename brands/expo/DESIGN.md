---
version: alpha
name: Expo
description: "Design tokens observed on the public home page of expo.dev, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Expo."
colors:
  primary: "#000000"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#1C2024"
  on-surface-variant: "#60646C"
  surface-container: "#F9F9FB"
  outline: "#E0E1E6"
typography:
  headline-display:
    fontFamily: Inter
    fontSize: "48px"
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: "-0.025em"
  headline-lg:
    fontFamily: Inter
    fontSize: "32px"
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: "-0.016em"
  body-md:
    fontFamily: Inter
    fontSize: "16px"
    fontWeight: 500
    lineHeight: 1.4
  label-md:
    fontFamily: Inter
    fontSize: "14px"
    fontWeight: 500
rounded:
  sm: "16px"
  md: "32px"
  lg: "36px"
  xl: "40px"
  full: "9999px"
spacing:
  container: "1328px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.lg}"
    padding: "16px"
    height: "36px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#1C2024"
    rounded: "{rounded.lg}"
    height: "36px"
---

# Expo

Values measured on [expo.dev](https://expo.dev/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/expo).

## Overview

A light page: #1C2024 text on #FFFFFF. One family, Inter, for headlines and body. The home page headline is 48px at weight 600, tracked in to -0.025em. No drop shadow on the home page.

## Colors

- **Primary (#000000):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#1C2024):** page background and headline text. Contrast 16.4:1.
- **On-surface variant (#60646C):** secondary text, 5.9:1 on the surface.
- **Surface container (#F9F9FB):** the second background, for bands and cards.
- **Outline (#E0E1E6):** most common border colour.

## Typography

Headline stack as served: `Inter, -apple-system, system-ui, sans-serif`.

- **headline-display:** Inter 48px, weight 600, line height 1.1, tracking -0.025em.
- **headline-lg:** Inter 32px, weight 600, line height 1.1, tracking -0.016em.
- **body-md:** Inter 16px, weight 500, line height 1.4.
- **label-md:** Inter 14px, weight 500.

## Layout

Content is held in a 1328px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 16px, md 32px, lg 36px, xl 40px, full 9999px. The main button uses rounded.lg.

## Motion

Links and buttons change state in 150ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 36px tall, 16px padding, 14px label at weight 500.
- **button-secondary:** outlined, #D9D9E0 border, 36px tall.

## Do's and Don'ts

- Do set headlines at weight 600.
- Do tighten large headlines (-0.025em at 48px); leave body text at its default tracking.
- Do keep body text at 16px with a 1.4 line height.
- Do keep #000000 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't copy the Expo logo, illustrations, photos or wording, and don't present your product as made by or linked to Expo.

---

Unofficial. Expo is a trademark of its owner. These values describe how expo.dev rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
