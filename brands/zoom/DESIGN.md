---
version: alpha
name: Zoom
description: "Design tokens observed on the public home page of zoom.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Zoom."
colors:
  primary: "#0B5CFF"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#00053D"
  on-surface-variant: "#181819"
  surface-container: "#F3F8FF"
  outline: "#D1DEF2"
typography:
  headline-display:
    fontFamily: Newsreader
    fontSize: "54px"
    fontWeight: 500
    lineHeight: 1.12
  headline-lg:
    fontFamily: Newsreader
    fontSize: "46px"
    fontWeight: 400
    lineHeight: 1.14
    letterSpacing: "-0.03em"
  headline-md:
    fontFamily: Newsreader
    fontSize: "32px"
    fontWeight: 500
    lineHeight: 1.2
  body-lg:
    fontFamily: Inter
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: "-0.031em"
  label-md:
    fontFamily: Inter
    fontSize: "16px"
    fontWeight: 400
rounded:
  sm: "8px"
  md: "10px"
  lg: "12px"
  full: "9999px"
spacing:
  container: "1400px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "0px"
    padding: "8px 16px"
    height: "40px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#00053D"
    rounded: "{rounded.lg}"
    height: "46px"
---

# Zoom

Values measured on [zoom.com](https://zoom.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/zoom).

## Overview

A light page: #00053D text on #FFFFFF. Newsreader for headlines, Inter for body text. The home page headline is 54px at weight 500. Some surfaces carry a shadow.

## Colors

- **Primary (#0B5CFF):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#00053D):** page background and headline text. Contrast 19.3:1.
- **On-surface variant (#181819):** secondary text, 17.7:1 on the surface.
- **Surface container (#F3F8FF):** the second background, for bands and cards.
- **Outline (#D1DEF2):** most common border colour.

## Typography

Headline stack as served: `Newsreader, Helvetica, Arial, Noto Sans JP, Noto Sans KR, Noto Sans SC, Noto Sans TC, Noto…`.
Newsreader is Zoom's own or a licensed typeface. Without a license, use the page's own fallback (Helvetica, Arial, Noto Sans JP) or an open family of similar width.

- **headline-display:** Newsreader 54px, weight 500, line height 1.12.
- **headline-lg:** Newsreader 46px, weight 400, line height 1.14, tracking -0.03em.
- **headline-md:** Newsreader 32px, weight 500, line height 1.2.
- **body-lg:** Inter 18px, weight 400, line height 1.4, tracking -0.031em.
- **label-md:** Inter 16px, weight 400.

## Layout

Content is held in a 1400px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(0, 0, 0, 0.05) 0px 6px 80px 0px, rgba(0, 0, 0, 0.03) 0px 1.34px 17.869px 0px, rgba(0, 0, 0, 0.02) 0px 0.399px 5.32p`.

## Shapes

Radii in use: sm 8px, md 10px, lg 12px, full 9999px. The main button uses square corners.

## Motion

Links and buttons change state in 300ms (`ease`).

## Components

- **button-primary:** 40px tall, 8px 16px padding, 16px label at weight 400.
- **button-secondary:** outlined, #D1DEF2 border, 46px tall.

## Do's and Don'ts

- Do set headlines at weight 500, not bold.
- Do set the paragraph under the headline larger than body text: 18px, line height 1.4.
- Do keep #0B5CFF for the main action on each screen.
- Do keep buttons square-cornered.
- Don't copy the Zoom logo, illustrations, photos or wording, and don't present your product as made by or linked to Zoom.

---

Unofficial. Zoom is a trademark of its owner. These values describe how zoom.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
