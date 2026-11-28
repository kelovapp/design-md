---
version: alpha
name: Make
description: "Design tokens observed on the public home page of make.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Make."
colors:
  primary: "#8F4BD2"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#342237"
  on-surface-variant: "#69586C"
  outline: "#DAD4DA"
typography:
  headline-display:
    fontFamily: Satoshi
    fontSize: "60px"
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: "-0.02em"
  headline-md:
    fontFamily: Satoshi
    fontSize: "24px"
    fontWeight: 500
    lineHeight: 1.33
  body-lg:
    fontFamily: Satoshi
    fontSize: "20px"
    fontWeight: 400
    lineHeight: 1.5
  label-md:
    fontFamily: Satoshi
    fontSize: "16px"
    fontWeight: 400
rounded:
  sm: "8px"
  md: "12px"
  full: "9999px"
spacing:
  container: "1200px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "10px 18px"
    height: "47px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#69586C"
    rounded: "{rounded.sm}"
    height: "47px"
---

# Make

Values measured on [make.com](https://make.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/make).

## Overview

A light page: #342237 text on #FFFFFF. One family, Satoshi, for headlines and body. The home page headline is 60px at weight 500, tracked in to -0.02em. Some surfaces carry a shadow.

## Colors

- **Primary (#8F4BD2):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#342237):** page background and headline text. Contrast 14.7:1.
- **On-surface variant (#69586C):** secondary text, 6.5:1 on the surface.
- **Outline (#DAD4DA):** most common border colour.

## Typography

Headline stack as served: `Satoshi, Arial, sans-serif`.
Satoshi is Make's own or a licensed typeface. Without a license, use the page's own fallback (Arial, sans-serif) or an open family of similar width.

- **headline-display:** Satoshi 60px, weight 500, line height 1.2, tracking -0.02em.
- **headline-md:** Satoshi 24px, weight 500, line height 1.33.
- **body-lg:** Satoshi 20px, weight 400, line height 1.5.
- **label-md:** Satoshi 16px, weight 400.

## Layout

Content is held in a 1200px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(0, 0, 0, 0.1) 0px 1px 2px 0px, rgba(0, 0, 0, 0.1) 0px 3px 3px 0px, rgba(0, 0, 0, 0.05) 1px 8px 5px 0px, rgba(0, 0, `.

## Shapes

Radii in use: sm 8px, md 12px, full 9999px. The main button uses rounded.sm.

## Motion

Links and buttons change state in 300ms (`ease`).

## Components

- **button-primary:** 47px tall, 10px 18px padding, 16px label at weight 400.
- **button-secondary:** outlined, #DAD4DA border, 47px tall.

## Do's and Don'ts

- Do set headlines at weight 500, not bold.
- Do tighten large headlines (-0.02em at 60px); leave body text at its default tracking.
- Do set the paragraph under the headline larger than body text: 20px, line height 1.5.
- Do keep #8F4BD2 for the main action on each screen.
- Don't round buttons past 8px.
- Don't copy the Make logo, illustrations, photos or wording, and don't present your product as made by or linked to Make.

---

Unofficial. Make is a trademark of its owner. These values describe how make.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
