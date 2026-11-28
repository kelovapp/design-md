---
version: alpha
name: Redis
description: "Design tokens observed on the public home page of redis.io, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Redis."
colors:
  primary: "#351D22"
  on-primary: "#FFFFFF"
  accent: "#FF4438"
  surface: "#091A23"
  on-surface: "#FFFFFF"
  on-surface-variant: "#B9C2C6"
  surface-container: "#000000"
  outline: "#163341"
typography:
  headline-display:
    fontFamily: primaryFont
    fontSize: "100px"
    fontWeight: 400
    lineHeight: 0.85
    letterSpacing: "-0.01em"
  headline-lg:
    fontFamily: Space Grotesk
    fontSize: "32px"
    fontWeight: 500
    lineHeight: 1.2
  body-md:
    fontFamily: Space Grotesk
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.6
  label-md:
    fontFamily: Space Grotesk
    fontSize: "14px"
    fontWeight: 500
rounded:
  sm: "4px"
  md: "5px"
  lg: "10px"
  xl: "200px"
spacing:
  container: "1280px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.xl}"
    padding: "1px 1px"
    height: "35px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#B9C2C6"
    rounded: "{rounded.sm}"
    height: "43px"
  link:
    textColor: "{colors.accent}"
---

# Redis

Values measured on [redis.io](https://redis.io/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/redis).

## Overview

A dark page: #FFFFFF text on #091A23. primaryFont for headlines, Space Grotesk for body text. The home page headline is 100px at weight 400, tracked in to -0.01em. No drop shadow on the home page.

## Colors

- **Primary (#351D22):** fill of the main call-to-action button, label in #FFFFFF.
- **Accent (#FF4438):** colour of inline links.
- **Surface (#091A23) and on-surface (#FFFFFF):** page background and headline text. Contrast 17.7:1.
- **On-surface variant (#B9C2C6):** secondary text, 9.8:1 on the surface.
- **Surface container (#000000):** the second background, for bands and cards.
- **Outline (#163341):** most common border colour.

## Typography

Headline stack as served: `primaryFont, primaryFont Fallback, sans-serif`.
primaryFont is Redis's own or a licensed typeface. Without a license, use the page's own fallback (sans-serif) or an open family of similar width.

- **headline-display:** primaryFont 100px, weight 400, line height 0.85, tracking -0.01em.
- **headline-lg:** Space Grotesk 32px, weight 500, line height 1.2.
- **body-md:** Space Grotesk 14px, weight 400, line height 1.6.
- **label-md:** Space Grotesk 14px, weight 500.

## Layout

Content is held in a 1280px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 4px, md 5px, lg 10px, xl 200px. The main button uses rounded.xl.

## Motion

Links and buttons change state in 200ms (`ease`).

## Components

- **button-primary:** 35px tall, 1px 1px padding, 14px label at weight 500.
- **button-secondary:** outlined, #163341 border, 43px tall.

## Do's and Don'ts

- Do set headlines at weight 400, not bold.
- Do tighten large headlines (-0.01em at 100px); leave body text at its default tracking.
- Do keep body text at 14px with a 1.6 line height.
- Do keep #351D22 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't copy the Redis logo, illustrations, photos or wording, and don't present your product as made by or linked to Redis.

---

Unofficial. Redis is a trademark of its owner. These values describe how redis.io rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
