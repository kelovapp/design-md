---
version: alpha
name: Raycast
description: "Design tokens observed on the public home page of raycast.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Raycast."
colors:
  primary: "#E6E6E6"
  on-primary: "#2F3031"
  surface: "#07080A"
  on-surface: "#FFFFFF"
  on-surface-variant: "#6A6B6C"
  outline: "#2F3031"
typography:
  headline-display:
    fontFamily: Inter
    fontSize: "64px"
    fontWeight: 600
    lineHeight: 1.1
  headline-lg:
    fontFamily: Inter
    fontSize: "20px"
    fontWeight: 500
    letterSpacing: "0.01em"
  body-lg:
    fontFamily: Inter
    fontSize: "18px"
    fontWeight: 400
    letterSpacing: "0.011em"
  label-md:
    fontFamily: Inter
    fontSize: "14px"
    fontWeight: 500
rounded:
  sm: "6px"
  md: "8px"
  lg: "12px"
  xl: "16px"
  full: "9999px"
spacing:
  container: "1204px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "8px 12px"
    height: "36px"
    typography: "{typography.label-md}"
---

# Raycast

Values measured on [raycast.com](https://raycast.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/raycast).

## Overview

A dark page: #FFFFFF text on #07080A. One family, Inter, for headlines and body. The home page headline is 64px at weight 600. No drop shadow on the home page.

## Colors

- **Primary (#E6E6E6):** fill of the main call-to-action button, label in #2F3031.
- **Surface (#07080A) and on-surface (#FFFFFF):** page background and headline text. Contrast 20.0:1.
- **On-surface variant (#6A6B6C):** secondary text, 3.8:1 on the surface.
- **Outline (#2F3031):** most common border colour.

## Typography

Headline stack as served: `Inter, Inter Fallback, sans-serif`.

- **headline-display:** Inter 64px, weight 600, line height 1.1.
- **headline-lg:** Inter 20px, weight 500, tracking 0.01em.
- **body-lg:** Inter 18px, weight 400, tracking 0.011em.
- **label-md:** Inter 14px, weight 500.

## Layout

Content is held in a 1204px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 6px, md 8px, lg 12px, xl 16px, full 9999px. The main button uses rounded.md.

## Motion

Links and buttons change state in 300ms (`ease`).

## Components

- **button-primary:** 36px tall, 8px 12px padding, 14px label at weight 500.

## Do's and Don'ts

- Do set headlines at weight 600.
- Do set the paragraph under the headline larger than body text: 18px.
- Do keep #E6E6E6 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't round buttons past 8px.
- Don't copy the Raycast logo, illustrations, photos or wording, and don't present your product as made by or linked to Raycast.

---

Unofficial. Raycast is a trademark of its owner. These values describe how raycast.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
