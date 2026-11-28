---
version: alpha
name: DigitalOcean
description: "Design tokens observed on the public home page of digitalocean.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with DigitalOcean."
colors:
  primary: "#6FE0ED"
  on-primary: "#000000"
  surface: "#000000"
  on-surface: "#F4F5F5"
  on-surface-variant: "#6F908C"
  outline: "#1F403E"
typography:
  headline-display:
    fontFamily: Plus Jakarta Sans
    fontSize: "48px"
    fontWeight: 800
    lineHeight: 1.17
    letterSpacing: "-0.021em"
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: "36px"
    fontWeight: 800
    lineHeight: 1.33
    letterSpacing: "-0.028em"
  body-md:
    fontFamily: Inter
    fontSize: "14px"
    fontWeight: 500
    lineHeight: 1.43
  label-md:
    fontFamily: Inter
    fontSize: "16px"
    fontWeight: 500
rounded:
  sm: "4px"
  md: "8px"
  lg: "16px"
  full: "9999px"
spacing:
  container: "1168px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    padding: "8px 16px"
    height: "40px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#F4F5F5"
    rounded: "{rounded.full}"
    height: "40px"
---

# DigitalOcean

Values measured on [digitalocean.com](https://digitalocean.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/digitalocean).

## Overview

A dark page: #F4F5F5 text on #000000. Plus Jakarta Sans for headlines, Inter for body text. The home page headline is 48px at weight 800, tracked in to -0.021em. Some surfaces carry a shadow.

## Colors

- **Primary (#6FE0ED):** fill of the main call-to-action button, label in #000000.
- **Surface (#000000) and on-surface (#F4F5F5):** page background and headline text. Contrast 19.2:1.
- **On-surface variant (#6F908C):** secondary text, 6.0:1 on the surface.
- **Outline (#1F403E):** most common border colour.

## Typography

Headline stack as served: `Plus Jakarta Sans, system-ui, sans-serif`.

- **headline-display:** Plus Jakarta Sans 48px, weight 800, line height 1.17, tracking -0.021em.
- **headline-lg:** Plus Jakarta Sans 36px, weight 800, line height 1.33, tracking -0.028em.
- **body-md:** Inter 14px, weight 500, line height 1.43.
- **label-md:** Inter 16px, weight 500.

## Layout

Content is held in a 1168px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgb(244, 245, 245) 0px 0px 6px 0px`.

## Shapes

Radii in use: sm 4px, md 8px, lg 16px, full 9999px. The main button uses rounded.full.

## Motion

Links and buttons change state in 300ms (`ease-in-out`).

## Components

- **button-primary:** 40px tall, 8px 16px padding, 16px label at weight 500.
- **button-secondary:** outlined, #F4F5F5 border, 40px tall.

## Do's and Don'ts

- Do set headlines at weight 800.
- Do tighten large headlines (-0.021em at 48px); leave body text at its default tracking.
- Do keep body text at 14px with a 1.43 line height.
- Do keep #6FE0ED for the main action on each screen.
- Do use fully rounded (pill) buttons.
- Don't copy the DigitalOcean logo, illustrations, photos or wording, and don't present your product as made by or linked to DigitalOcean.

---

Unofficial. DigitalOcean is a trademark of its owner. These values describe how digitalocean.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
