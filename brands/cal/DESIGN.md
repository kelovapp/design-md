---
version: alpha
name: Cal.com
description: "Design tokens observed on the public home page of cal.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Cal.com."
colors:
  primary: "#242424"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#242424"
  on-surface-variant: "#6A6E78"
  surface-container: "#F3F4F6"
  outline: "#E5E7EB"
typography:
  headline-display:
    fontFamily: Cal Sans
    fontSize: "80px"
    fontWeight: 700
    lineHeight: 1.08
    letterSpacing: "-0.01em"
  headline-lg:
    fontFamily: Cal Sans
    fontSize: "56px"
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: "-0.01em"
  body-lg:
    fontFamily: Cal Sans
    fontSize: "20px"
    fontWeight: 500
    lineHeight: 1.4
  label-md:
    fontFamily: Cal Sans
    fontSize: "14px"
    fontWeight: 500
rounded:
  sm: "8px"
  md: "10px"
  lg: "12px"
  xl: "22px"
  full: "9999px"
spacing:
  container: "1320px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.lg}"
    padding: "1px 14px"
    height: "36px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#242424"
    rounded: "{rounded.sm}"
    height: "32px"
---

# Cal.com

Values measured on [cal.com](https://cal.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/cal).

## Overview

A light page: #242424 text on #FFFFFF. One family, Cal Sans, for headlines and body. The home page headline is 80px at weight 700, tracked in to -0.01em. No drop shadow on the home page.

## Colors

- **Primary (#242424):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#242424):** page background and headline text. Contrast 15.5:1.
- **On-surface variant (#6A6E78):** secondary text, 5.1:1 on the surface.
- **Surface container (#F3F4F6):** the second background, for bands and cards.
- **Outline (#E5E7EB):** most common border colour.

## Typography

Headline stack as served: `calSans, calSans Fallback, system-ui, sans-serif`.
Cal Sans is Cal.com's own or a licensed typeface. Without a license, use the page's own fallback (system-ui, sans-serif) or an open family of similar width.

- **headline-display:** Cal Sans 80px, weight 700, line height 1.08, tracking -0.01em.
- **headline-lg:** Cal Sans 56px, weight 700, line height 1.05, tracking -0.01em.
- **body-lg:** Cal Sans 20px, weight 500, line height 1.4.
- **label-md:** Cal Sans 14px, weight 500.

## Layout

Content is held in a 1320px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 8px, md 10px, lg 12px, xl 22px, full 9999px. The main button uses rounded.lg.

## Motion

Links and buttons change state in 150ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 36px tall, 1px 14px padding, 14px label at weight 500.
- **button-secondary:** outlined, #E5E7EB border, 32px tall.

## Do's and Don'ts

- Do set headlines at weight 700.
- Do tighten large headlines (-0.01em at 80px); leave body text at its default tracking.
- Do set the paragraph under the headline larger than body text: 20px, line height 1.4.
- Do keep #242424 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't copy the Cal.com logo, illustrations, photos or wording, and don't present your product as made by or linked to Cal.com.

---

Unofficial. Cal.com is a trademark of its owner. These values describe how cal.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
