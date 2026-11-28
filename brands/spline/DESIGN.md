---
version: alpha
name: Spline
description: "Design tokens observed on the public home page of spline.design, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Spline."
colors:
  primary: "#EEEEEE"
  on-primary: "#000000"
  surface: "#000000"
  on-surface: "#FFFFFF"
  on-surface-variant: "#8A8A8A"
  surface-container: "#1D1D1D"
  outline: "#2E2E2E"
typography:
  headline-display:
    fontFamily: Geist
    fontSize: "72px"
    fontWeight: 450
    lineHeight: 1.11
    letterSpacing: "-0.06em"
  headline-lg:
    fontFamily: Geist
    fontSize: "56px"
    fontWeight: 450
    lineHeight: 1.14
    letterSpacing: "-0.06em"
  headline-md:
    fontFamily: Geist
    fontSize: "24px"
    fontWeight: 450
    lineHeight: 1.25
    letterSpacing: "-0.05em"
  body-md:
    fontFamily: Geist
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.5
  label-md:
    fontFamily: Geist
    fontSize: "14px"
    fontWeight: 500
rounded:
  sm: "8px"
  md: "12px"
  lg: "14px"
  xl: "16px"
  full: "9999px"
spacing:
  container: "1416px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    padding: "14px"
    height: "34px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#EEEEEE"
    rounded: "{rounded.full}"
    height: "34px"
---

# Spline

Values measured on [spline.design](https://spline.design/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/spline).

## Overview

A dark page: #FFFFFF text on #000000. One family, Geist, for headlines and body. The home page headline is 72px at weight 450, tracked in to -0.06em. No drop shadow on the home page.

## Colors

- **Primary (#EEEEEE):** fill of the main call-to-action button, label in #000000.
- **Surface (#000000) and on-surface (#FFFFFF):** page background and headline text. Contrast 21.0:1.
- **On-surface variant (#8A8A8A):** secondary text, 6.1:1 on the surface.
- **Surface container (#1D1D1D):** the second background, for bands and cards.
- **Outline (#2E2E2E):** most common border colour.

## Typography

Headline stack as served: `Geist, Geist Fallback, Helvetica Neue, Arial, sans-serif`.

- **headline-display:** Geist 72px, weight 450, line height 1.11, tracking -0.06em.
- **headline-lg:** Geist 56px, weight 450, line height 1.14, tracking -0.06em.
- **headline-md:** Geist 24px, weight 450, line height 1.25, tracking -0.05em.
- **body-md:** Geist 16px, weight 400, line height 1.5.
- **label-md:** Geist 14px, weight 500.

## Layout

Content is held in a 1416px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 8px, md 12px, lg 14px, xl 16px, full 9999px. The main button uses rounded.full.

## Motion

Links and buttons change state in 200ms (`ease`).

## Components

- **button-primary:** 34px tall, 14px padding, 14px label at weight 500.
- **button-secondary:** outlined, #2E2E2E border, 34px tall.

## Do's and Don'ts

- Do set headlines at weight 450, not bold.
- Do tighten large headlines (-0.06em at 72px); leave body text at its default tracking.
- Do keep body text at 16px with a 1.5 line height.
- Do keep #EEEEEE for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Do use fully rounded (pill) buttons.
- Don't copy the Spline logo, illustrations, photos or wording, and don't present your product as made by or linked to Spline.

---

Unofficial. Spline is a trademark of its owner. These values describe how spline.design rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
