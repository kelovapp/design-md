---
version: alpha
name: Neon
description: "Design tokens observed on the public home page of neon.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Neon."
colors:
  primary: "#FFFFFF"
  on-primary: "#000000"
  surface: "#000000"
  on-surface: "#FFFFFF"
  on-surface-variant: "#94979E"
  surface-container: "#111315"
  outline: "#303236"
typography:
  headline-display:
    fontFamily: Inter
    fontSize: "56px"
    fontWeight: 400
    lineHeight: 1.13
    letterSpacing: "-0.04em"
  headline-lg:
    fontFamily: Inter
    fontSize: "44px"
    fontWeight: 400
    lineHeight: 1.13
    letterSpacing: "-0.04em"
  body-md:
    fontFamily: Inter
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.25
    letterSpacing: "-0.02em"
  label-md:
    fontFamily: Inter
    fontSize: "14px"
    fontWeight: 500
rounded:
  full: "9999px"
spacing:
  container: "1600px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    padding: "18px"
    height: "36px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#FFFFFF"
    rounded: "{rounded.full}"
    height: "36px"
---

# Neon

Values measured on [neon.com](https://neon.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/neon).

## Overview

A dark page: #FFFFFF text on #000000. One family, Inter, for headlines and body. The home page headline is 56px at weight 400, tracked in to -0.04em. No drop shadow on the home page.

## Colors

- **Primary (#FFFFFF):** fill of the main call-to-action button, label in #000000.
- **Surface (#000000) and on-surface (#FFFFFF):** page background and headline text. Contrast 21.0:1.
- **On-surface variant (#94979E):** secondary text, 7.2:1 on the surface.
- **Surface container (#111315):** the second background, for bands and cards.
- **Outline (#303236):** most common border colour.

## Typography

Headline stack as served: `Inter, Inter Fallback, ui-sans-serif, system-ui, sans-serif, Apple Color Emoji, Segoe UI E…`.

- **headline-display:** Inter 56px, weight 400, line height 1.13, tracking -0.04em.
- **headline-lg:** Inter 44px, weight 400, line height 1.13, tracking -0.04em.
- **body-md:** Inter 15px, weight 400, line height 1.25, tracking -0.02em.
- **label-md:** Inter 14px, weight 500.

## Layout

Content is held in a 1600px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: full 9999px. The main button uses rounded.full.

## Motion

Links and buttons change state in 200ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 36px tall, 18px padding, 14px label at weight 500.
- **button-secondary:** outlined, #61646B border, 36px tall.

## Do's and Don'ts

- Do set headlines at weight 400, not bold.
- Do tighten large headlines (-0.04em at 56px).
- Do keep body text at 15px with a 1.25 line height.
- Do keep #FFFFFF for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Do use fully rounded (pill) buttons.
- Don't copy the Neon logo, illustrations, photos or wording, and don't present your product as made by or linked to Neon.

---

Unofficial. Neon is a trademark of its owner. These values describe how neon.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
