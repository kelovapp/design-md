---
version: alpha
name: Craft
description: "Design tokens observed on the public home page of craft.do, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Craft."
colors:
  primary: "#030302"
  on-primary: "#FFFFFF"
  surface: "#FCF9F7"
  on-surface: "#030302"
  surface-container: "#FFFFFF"
  outline: "#E1E1E1"
typography:
  headline-display:
    fontFamily: Untitled Serif
    fontSize: "66px"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: "-0.03em"
  headline-lg:
    fontFamily: Untitled Serif
    fontSize: "46px"
    fontWeight: 400
    lineHeight: 1.22
    letterSpacing: "-0.03em"
  headline-md:
    fontFamily: Untitled Serif
    fontSize: "36px"
    fontWeight: 400
    lineHeight: 1.22
    letterSpacing: "-0.03em"
  body-lg:
    fontFamily: Untitled Serif
    fontSize: "20px"
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: "-0.03em"
  label-md:
    fontFamily: Untitled Sans
    fontSize: "16px"
    fontWeight: 500
rounded:
  sm: "8px"
  md: "16px"
  lg: "24px"
  xl: "32px"
  full: "9999px"
spacing:
  container: "1080px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    padding: "8px 14px"
    height: "36px"
    typography: "{typography.label-md}"
---

# Craft

Values measured on [craft.do](https://craft.do/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/craft).

## Overview

A light page: #030302 text on #FCF9F7. One family, Untitled Serif, for headlines and body. The home page headline is 66px at weight 400, tracked in to -0.03em. Some surfaces carry a shadow.

## Colors

- **Primary (#030302):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FCF9F7) and on-surface (#030302):** page background and headline text. Contrast 19.7:1.
- **Surface container (#FFFFFF):** the second background, for bands and cards.
- **Outline (#E1E1E1):** most common border colour.

## Typography

Headline stack as served: `Untitled Serif-d2ef79802246ca3a, Untitled Serif-d2ef79802246ca3a fallback: Times New Roman…`.
Untitled Serif is Craft's own or a licensed typeface. Without a license, use the page's own fallback (apple-system-ui-serif, ui-serif, Georgia) or an open family of similar width.

- **headline-display:** Untitled Serif 66px, weight 400, line height 1, tracking -0.03em.
- **headline-lg:** Untitled Serif 46px, weight 400, line height 1.22, tracking -0.03em.
- **headline-md:** Untitled Serif 36px, weight 400, line height 1.22, tracking -0.03em.
- **body-lg:** Untitled Serif 20px, weight 400, line height 1.4, tracking -0.03em.
- **label-md:** Untitled Sans 16px, weight 500.

## Layout

Content is held in a 1080px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(0, 0, 0, 0.01) 0px 50px 40px 0px, rgba(0, 0, 0, 0.02) 0px 50px 40px 0px, rgba(0, 0, 0, 0.05) 0px 20px 40px 0px, rgb`.

## Shapes

Radii in use: sm 8px, md 16px, lg 24px, xl 32px, full 9999px. The main button uses rounded.full.

## Motion

Links and buttons change state in 200ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 36px tall, 8px 14px padding, 16px label at weight 500.

## Do's and Don'ts

- Do set headlines at weight 400, not bold.
- Do tighten large headlines (-0.03em at 66px).
- Do set the paragraph under the headline larger than body text: 20px, line height 1.4.
- Do keep #030302 for the main action on each screen.
- Do use fully rounded (pill) buttons.
- Don't copy the Craft logo, illustrations, photos or wording, and don't present your product as made by or linked to Craft.

---

Unofficial. Craft is a trademark of its owner. These values describe how craft.do rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
