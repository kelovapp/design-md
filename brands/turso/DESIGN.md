---
version: alpha
name: Turso
description: "Design tokens observed on the public home page of turso.tech, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Turso."
colors:
  primary: "#4FF8D2"
  on-primary: "#000000"
  surface: "#0D1318"
  on-surface: "#FFFFFF"
  on-surface-variant: "#C5CACE"
  outline: "#3A4E5C"
typography:
  headline-display:
    fontFamily: Inter
    fontSize: "60px"
    fontWeight: 800
    lineHeight: 1
    letterSpacing: "-0.025em"
  headline-lg:
    fontFamily: Inter
    fontSize: "36px"
    fontWeight: 700
    lineHeight: 1.11
    letterSpacing: "-0.025em"
  headline-md:
    fontFamily: Inter
    fontSize: "20px"
    fontWeight: 600
    lineHeight: 1.4
  body-lg:
    fontFamily: Inter
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.78
  label-md:
    fontFamily: Inter
    fontSize: "14px"
    fontWeight: 600
rounded:
  sm: "8px"
  md: "12px"
  lg: "16px"
  full: "9999px"
spacing:
  container: "1280px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    padding: "12px 24px"
    height: "44px"
    typography: "{typography.label-md}"
---

# Turso

Values measured on [turso.tech](https://turso.tech/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/turso).

## Overview

A dark page: #FFFFFF text on #0D1318. One family, Inter, for headlines and body. The home page headline is 60px at weight 800, tracked in to -0.025em. No drop shadow on the home page.

## Colors

- **Primary (#4FF8D2):** fill of the main call-to-action button, label in #000000.
- **Surface (#0D1318) and on-surface (#FFFFFF):** page background and headline text. Contrast 18.7:1.
- **On-surface variant (#C5CACE):** secondary text, 11.3:1 on the surface.
- **Outline (#3A4E5C):** most common border colour.

## Typography

Headline stack as served: `__Inter_d8ebd1, __Inter_Fallback_d8ebd1`.

- **headline-display:** Inter 60px, weight 800, line height 1, tracking -0.025em.
- **headline-lg:** Inter 36px, weight 700, line height 1.11, tracking -0.025em.
- **headline-md:** Inter 20px, weight 600, line height 1.4.
- **body-lg:** Inter 18px, weight 400, line height 1.78.
- **label-md:** Inter 14px, weight 600.

## Layout

Content is held in a 1280px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 8px, md 12px, lg 16px, full 9999px. The main button uses rounded.full.

## Motion

Links and buttons change state in 150ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 44px tall, 12px 24px padding, 14px label at weight 600.

## Do's and Don'ts

- Do set headlines at weight 800.
- Do tighten large headlines (-0.025em at 60px); leave body text at its default tracking.
- Do set the paragraph under the headline larger than body text: 18px, line height 1.78.
- Do keep #4FF8D2 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Do use fully rounded (pill) buttons.
- Don't copy the Turso logo, illustrations, photos or wording, and don't present your product as made by or linked to Turso.

---

Unofficial. Turso is a trademark of its owner. These values describe how turso.tech rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
