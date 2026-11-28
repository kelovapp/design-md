---
version: alpha
name: Together AI
description: "Design tokens observed on the public home page of together.ai, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Together AI."
colors:
  primary: "#000000"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#000000"
typography:
  headline-display:
    fontFamily: The Future
    fontSize: "64px"
    fontWeight: 500
    lineHeight: 1.1
    letterSpacing: "-0.03em"
  headline-lg:
    fontFamily: The Future
    fontSize: "40px"
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: "-0.02em"
  body-md:
    fontFamily: The Future
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.4
  label-md:
    fontFamily: PP Neue Montreal Mono
    fontSize: "16px"
    fontWeight: 500
rounded:
  sm: "4px"
  md: "8px"
spacing:
  container: "1440px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "8px 16px"
    height: "32px"
    typography: "{typography.label-md}"
---

# Together AI

Values measured on [together.ai](https://together.ai/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/together).

## Overview

A light page: #000000 text on #FFFFFF. One family, The Future, for headlines and body. The home page headline is 64px at weight 500, tracked in to -0.03em. Some surfaces carry a shadow.

## Colors

- **Primary (#000000):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#000000):** page background and headline text. Contrast 21.0:1.

## Typography

Headline stack as served: `The Future, Arial, sans-serif`.
The Future is Together AI's own or a licensed typeface. Without a license, use the page's own fallback (Arial, sans-serif) or an open family of similar width.

- **headline-display:** The Future 64px, weight 500, line height 1.1, tracking -0.03em.
- **headline-lg:** The Future 40px, weight 500, line height 1.2, tracking -0.02em.
- **body-md:** The Future 14px, weight 400, line height 1.4.
- **label-md:** PP Neue Montreal Mono 16px, weight 500.

## Layout

Content is held in a 1440px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(1, 1, 32, 0.1) -10px 0px 75px 0px`.

## Shapes

Radii in use: sm 4px, md 8px. The main button uses rounded.sm.

## Motion

Links and buttons change state in 450ms (`ease`).

## Components

- **button-primary:** 32px tall, 8px 16px padding, 16px label at weight 500.

## Do's and Don'ts

- Do set headlines at weight 500, not bold.
- Do tighten large headlines (-0.03em at 64px); leave body text at its default tracking.
- Do keep body text at 14px with a 1.4 line height.
- Do keep #000000 for the main action on each screen.
- Don't round buttons past 4px.
- Don't copy the Together AI logo, illustrations, photos or wording, and don't present your product as made by or linked to Together AI.

---

Unofficial. Together AI is a trademark of its owner. These values describe how together.ai rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
