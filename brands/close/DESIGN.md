---
version: alpha
name: Close
description: "Design tokens observed on the public home page of close.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Close."
colors:
  primary: "#1463FF"
  on-primary: "#FFFFFF"
  surface: "#EEF0F6"
  on-surface: "#0F0D1F"
  on-surface-variant: "#2E2E2E"
  surface-container: "#FFFFFF"
  outline: "#E0E3EB"
typography:
  headline-display:
    fontFamily: Innovator Grotesk
    fontSize: "60px"
    fontWeight: 600
    lineHeight: 1.07
    letterSpacing: "-0.025em"
  headline-md:
    fontFamily: Innovator Grotesk
    fontSize: "40px"
    fontWeight: 600
    lineHeight: 1.07
    letterSpacing: "-0.025em"
  body-md:
    fontFamily: Innovator Grotesk
    fontSize: "14px"
    fontWeight: 500
    lineHeight: 1.45
  label-md:
    fontFamily: Innovator Grotesk
    fontSize: "16px"
    fontWeight: 600
rounded:
  sm: "6px"
  md: "8px"
  lg: "10px"
  xl: "12px"
  full: "9999px"
spacing:
  container: "1280px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "14px"
    padding: "18px"
    height: "44px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#0F0D1F"
    rounded: "18px"
    height: "58px"
---

# Close

Values measured on [close.com](https://close.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/close).

## Overview

A light page: #0F0D1F text on #EEF0F6. One family, Innovator Grotesk, for headlines and body. The home page headline is 60px at weight 600, tracked in to -0.025em. Some surfaces carry a shadow.

## Colors

- **Primary (#1463FF):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#EEF0F6) and on-surface (#0F0D1F):** page background and headline text. Contrast 16.8:1.
- **On-surface variant (#2E2E2E):** secondary text, 11.9:1 on the surface.
- **Surface container (#FFFFFF):** the second background, for bands and cards.
- **Outline (#E0E3EB):** most common border colour.

## Typography

Headline stack as served: `InnovatorGroteskVF, Innovatorgroteskvf Vf, Innovator Grotesk, Inter, -apple-system, system…`.
Innovator Grotesk is Close's own or a licensed typeface. Without a license, use the page's own fallback (Innovatorgroteskvf Vf, Innovator Grotesk, Inter) or an open family of similar width.

- **headline-display:** Innovator Grotesk 60px, weight 600, line height 1.07, tracking -0.025em.
- **headline-md:** Innovator Grotesk 40px, weight 600, line height 1.07, tracking -0.025em.
- **body-md:** Innovator Grotesk 14px, weight 500, line height 1.45.
- **label-md:** Innovator Grotesk 16px, weight 600.

## Layout

Content is held in a 1280px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `color(srgb 0.0235294 0.0627451 0.160784 / 0.14) 0px -10px 30px 0px`.

## Shapes

Radii in use: sm 6px, md 8px, lg 10px, xl 12px, full 9999px. The main button uses 14px.

## Motion

Links and buttons change state in 200ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 44px tall, 18px padding, 16px label at weight 600.
- **button-secondary:** outlined, #1463FF border, 58px tall.

## Do's and Don'ts

- Do set headlines at weight 600.
- Do tighten large headlines (-0.025em at 60px); leave body text at its default tracking.
- Do keep body text at 14px with a 1.45 line height.
- Do keep #1463FF for the main action on each screen.
- Don't copy the Close logo, illustrations, photos or wording, and don't present your product as made by or linked to Close.

---

Unofficial. Close is a trademark of its owner. These values describe how close.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
