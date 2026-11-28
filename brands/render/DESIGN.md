---
version: alpha
name: Render
description: "Design tokens observed on the public home page of render.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Render."
colors:
  primary: "#0D0D0D"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#0D0D0D"
  on-surface-variant: "#4D4D4D"
  surface-container: "#EFEFFF"
  outline: "#E3E3E3"
typography:
  headline-display:
    fontFamily: PP Neue Montreal
    fontSize: "80px"
    fontWeight: 500
    lineHeight: 1
    letterSpacing: "-0.03em"
  headline-lg:
    fontFamily: PP Neue Montreal
    fontSize: "64px"
    fontWeight: 500
    lineHeight: 1.06
    letterSpacing: "-0.03em"
  headline-md:
    fontFamily: PP Neue Montreal
    fontSize: "32px"
    fontWeight: 500
    lineHeight: 1.13
    letterSpacing: "-0.02em"
  body-md:
    fontFamily: PP Neue Montreal
    fontSize: "14px"
    fontWeight: 500
    lineHeight: 1.38
    letterSpacing: "-0.01em"
  label-md:
    fontFamily: PP Neue Montreal
    fontSize: "14px"
    fontWeight: 500
rounded:
  sm: "2px"
  md: "4px"
spacing:
  container: "1440px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "12px"
    height: "36px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#0D0D0D"
    rounded: "{rounded.sm}"
    height: "36px"
---

# Render

Values measured on [render.com](https://render.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/render).

## Overview

A light page: #0D0D0D text on #FFFFFF. One family, PP Neue Montreal, for headlines and body. The home page headline is 80px at weight 500, tracked in to -0.03em. Some surfaces carry a shadow.

## Colors

- **Primary (#0D0D0D):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#0D0D0D):** page background and headline text. Contrast 19.4:1.
- **On-surface variant (#4D4D4D):** secondary text, 8.5:1 on the surface.
- **Surface container (#EFEFFF):** the second background, for bands and cards.
- **Outline (#E3E3E3):** most common border colour.

## Typography

Headline stack as served: `PPNeueMontreal, PPNeueMontreal Fallback, sans-serif`.
PP Neue Montreal is Render's own or a licensed typeface. Without a license, use the page's own fallback (sans-serif) or an open family of similar width.

- **headline-display:** PP Neue Montreal 80px, weight 500, line height 1, tracking -0.03em.
- **headline-lg:** PP Neue Montreal 64px, weight 500, line height 1.06, tracking -0.03em.
- **headline-md:** PP Neue Montreal 32px, weight 500, line height 1.13, tracking -0.02em.
- **body-md:** PP Neue Montreal 14px, weight 500, line height 1.38, tracking -0.01em.
- **label-md:** PP Neue Montreal 14px, weight 500.

## Layout

Content is held in a 1440px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `color(srgb 0 0 0 / 0.05) 0px 1px 1px 0px, color(srgb 0 0 0 / 0.22) 0px 10px 12px 0px`.

## Shapes

Radii in use: sm 2px, md 4px. The main button uses rounded.sm.

## Motion

Links and buttons change state in 150ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 36px tall, 12px padding, 14px label at weight 500.
- **button-secondary:** outlined, #0D0D0D border, 36px tall.

## Do's and Don'ts

- Do set headlines at weight 500, not bold.
- Do tighten large headlines (-0.03em at 80px).
- Do keep body text at 14px with a 1.38 line height.
- Do keep #0D0D0D for the main action on each screen.
- Don't round buttons past 2px.
- Don't copy the Render logo, illustrations, photos or wording, and don't present your product as made by or linked to Render.

---

Unofficial. Render is a trademark of its owner. These values describe how render.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
