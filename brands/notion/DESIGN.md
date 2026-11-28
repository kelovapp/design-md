---
version: alpha
name: Notion
description: "Design tokens observed on the public home page of notion.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Notion."
colors:
  primary: "#000000"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#000000"
  on-surface-variant: "#6F6E69"
  surface-container: "#F6F5F4"
typography:
  headline-display:
    fontFamily: Die Grotesk
    fontSize: "80px"
    fontWeight: 500
    lineHeight: 1
  headline-lg:
    fontFamily: system-ui
    fontSize: "40px"
    fontWeight: 750
    lineHeight: 1.2
  body-lg:
    fontFamily: Die Grotesk
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.56
  label-md:
    fontFamily: Die Grotesk
    fontSize: "16px"
    fontWeight: 500
rounded:
  sm: "6px"
  md: "12px"
  lg: "16px"
  full: "9999px"
spacing:
  container: "1100px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    padding: "6px 23px"
    height: "44px"
    typography: "{typography.label-md}"
---

# Notion

Values measured on [notion.com](https://notion.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/notion).

## Overview

A light page: #000000 text on #FFFFFF. One family, Die Grotesk, for headlines and body. The home page headline is 80px at weight 500. Some surfaces carry a shadow.

## Colors

- **Primary (#000000):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#000000):** page background and headline text. Contrast 21.0:1.
- **On-surface variant (#6F6E69):** secondary text, 5.1:1 on the surface.
- **Surface container (#F6F5F4):** the second background, for bands and cards.

## Typography

Headline stack as served: `Die Grotesk, Inter, -apple-system, system-ui, Segoe UI, Helvetica, Apple Color Emoji, Aria…`.
Die Grotesk is Notion's own or a licensed typeface. Without a license, use the page's own fallback (Inter, -apple-system, system-ui) or an open family of similar width.

- **headline-display:** Die Grotesk 80px, weight 500, line height 1.
- **headline-lg:** system-ui 40px, weight 750, line height 1.2.
- **body-lg:** Die Grotesk 18px, weight 400, line height 1.56.
- **label-md:** Die Grotesk 16px, weight 500.

## Layout

Content is held in a 1100px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(0, 0, 0, 0.01) 0px 0.175px 1.041px 0px, rgba(0, 0, 0, 0.02) 0px 0.8px 2.925px 0px, rgba(0, 0, 0, 0.027) 0px 2.025px`.

## Shapes

Radii in use: sm 6px, md 12px, lg 16px, full 9999px. The main button uses rounded.full.

## Motion

Links and buttons change state in 200ms (`cubic-bezier(0.42, 0, 1, 1)`).

## Components

- **button-primary:** 44px tall, 6px 23px padding, 16px label at weight 500.

## Do's and Don'ts

- Do set headlines at weight 500, not bold.
- Do set the paragraph under the headline larger than body text: 18px, line height 1.56.
- Do keep #000000 for the main action on each screen.
- Do use fully rounded (pill) buttons.
- Don't copy the Notion logo, illustrations, photos or wording, and don't present your product as made by or linked to Notion.

---

Unofficial. Notion is a trademark of its owner. These values describe how notion.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
