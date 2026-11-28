---
version: alpha
name: Ghost
description: "Design tokens observed on the public home page of ghost.org, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Ghost."
colors:
  primary: "#FEC137"
  on-primary: "#000000"
  surface: "#FFFFFF"
  on-surface: "#112220"
  on-surface-variant: "#64748B"
  surface-container: "#E2E8F0"
  outline: "#E5E5E5"
typography:
  headline-display:
    fontFamily: Inter
    fontSize: "96px"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "-0.025em"
  headline-md:
    fontFamily: Inter
    fontSize: "36px"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "-0.025em"
  label-md:
    fontFamily: Inter
    fontSize: "15px"
    fontWeight: 400
rounded:
  sm: "8px"
  md: "16px"
  lg: "24px"
  full: "9999px"
spacing:
  container: "1400px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    padding: "8px 3px"
    height: "39px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "#15171A"
    textColor: "#FFFFFF"
    rounded: "6px"
    height: "39px"
---

# Ghost

Values measured on [ghost.org](https://ghost.org/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/ghost).

## Overview

A light page: #112220 text on #FFFFFF. One family, Inter, for headlines and body. The home page headline is 96px at weight 700, tracked in to -0.025em. No drop shadow on the home page.

## Colors

- **Primary (#FEC137):** fill of the main call-to-action button, label in #000000.
- **Surface (#FFFFFF) and on-surface (#112220):** page background and headline text. Contrast 16.5:1.
- **On-surface variant (#64748B):** secondary text, 4.8:1 on the surface.
- **Surface container (#E2E8F0):** the second background, for bands and cards.
- **Outline (#E5E5E5):** most common border colour.

## Typography

Headline stack as served: `InterVariable, sans-serif`.

- **headline-display:** Inter 96px, weight 700, line height 1, tracking -0.025em.
- **headline-md:** Inter 36px, weight 700, line height 1, tracking -0.025em.
- **label-md:** Inter 15px, weight 400.

## Layout

Content is held in a 1400px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 8px, md 16px, lg 24px, full 9999px. The main button uses rounded.full.

## Motion

Links and buttons change state in 300ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 39px tall, 8px 3px padding, 15px label at weight 400.
- **button-secondary:** filled #15171A, 39px tall.

## Do's and Don'ts

- Do set headlines at weight 700.
- Do tighten large headlines (-0.025em at 96px).
- Do keep #FEC137 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Do use fully rounded (pill) buttons.
- Don't copy the Ghost logo, illustrations, photos or wording, and don't present your product as made by or linked to Ghost.

---

Unofficial. Ghost is a trademark of its owner. These values describe how ghost.org rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
