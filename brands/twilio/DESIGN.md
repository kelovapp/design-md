---
version: alpha
name: Twilio
description: "Design tokens observed on the public home page of twilio.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Twilio."
colors:
  primary: "#1866EE"
  on-primary: "#FFFFFF"
  surface: "#000D25"
  on-surface: "#FFFFFF"
  on-surface-variant: "#CACDD8"
  surface-container: "#000000"
typography:
  headline-display:
    fontFamily: Whitney
    fontSize: "56px"
    fontWeight: 700
    lineHeight: 1.18
    letterSpacing: "-0.03em"
  headline-lg:
    fontFamily: Whitney
    fontSize: "40px"
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: "-0.02em"
  headline-md:
    fontFamily: Whitney
    fontSize: "20px"
    fontWeight: 600
    lineHeight: 1.6
    letterSpacing: "-0.02em"
  body-md:
    fontFamily: Whitney
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.75
  label-md:
    fontFamily: Whitney
    fontSize: "16px"
    fontWeight: 500
rounded:
  sm: "2px"
  md: "20px"
  lg: "50px"
spacing:
  container: "1200px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.lg}"
    padding: "6px 24px"
    height: "36px"
    typography: "{typography.label-md}"
---

# Twilio

Values measured on [twilio.com](https://twilio.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/twilio).

## Overview

A dark page: #FFFFFF text on #000D25. One family, Whitney, for headlines and body. The home page headline is 56px at weight 700, tracked in to -0.03em. No drop shadow on the home page.

## Colors

- **Primary (#1866EE):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#000D25) and on-surface (#FFFFFF):** page background and headline text. Contrast 19.4:1.
- **On-surface variant (#CACDD8):** secondary text, 12.2:1 on the surface.
- **Surface container (#000000):** the second background, for bands and cards.

## Typography

Headline stack as served: `Whitney SSm, helvetica, arial, sans-serif`.
Whitney is Twilio's own or a licensed typeface. Without a license, use the page's own fallback (helvetica, arial, sans-serif) or an open family of similar width.

- **headline-display:** Whitney 56px, weight 700, line height 1.18, tracking -0.03em.
- **headline-lg:** Whitney 40px, weight 700, line height 1.3, tracking -0.02em.
- **headline-md:** Whitney 20px, weight 600, line height 1.6, tracking -0.02em.
- **body-md:** Whitney 16px, weight 400, line height 1.75.
- **label-md:** Whitney 16px, weight 500.

## Layout

Content is held in a 1200px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands, not shadows.

## Shapes

Radii in use: sm 2px, md 20px, lg 50px. The main button uses rounded.lg.

## Motion

Links and buttons change state in 300ms (`ease-in-out`).

## Components

- **button-primary:** 36px tall, 6px 24px padding, 16px label at weight 500.

## Do's and Don'ts

- Do set headlines at weight 700.
- Do tighten large headlines (-0.03em at 56px); leave body text at its default tracking.
- Do keep body text at 16px with a 1.75 line height.
- Do keep #1866EE for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't copy the Twilio logo, illustrations, photos or wording, and don't present your product as made by or linked to Twilio.

---

Unofficial. Twilio is a trademark of its owner. These values describe how twilio.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
