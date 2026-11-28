---
version: alpha
name: Zapier
description: "Design tokens observed on the public home page of zapier.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Zapier."
colors:
  primary: "#FF4F00"
  on-primary: "#FFFEFB"
  surface: "#FFFEFB"
  on-surface: "#201515"
  on-surface-variant: "#36342E"
  surface-container: "#F8F4F0"
typography:
  headline-display:
    fontFamily: Degular Display
    fontSize: "56px"
    fontWeight: 500
    lineHeight: 1
  body-md:
    fontFamily: Inter
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.5
  label-md:
    fontFamily: Inter
    fontSize: "14px"
    fontWeight: 600
rounded:
  sm: "4px"
  md: "12px"
  lg: "14px"
  full: "9999px"
spacing:
  container: "1280px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "18px"
    padding: "6px 12px"
    height: "36px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#201515"
    rounded: "{rounded.sm}"
    height: "40px"
---

# Zapier

Values measured on [zapier.com](https://zapier.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/zapier).

## Overview

A light page: #201515 text on #FFFEFB. Degular Display for headlines, Inter for body text. The home page headline is 56px at weight 500. No drop shadow on the home page.

## Colors

- **Primary (#FF4F00):** fill of the main call-to-action button, label in #FFFEFB.
- **Surface (#FFFEFB) and on-surface (#201515):** page background and headline text. Contrast 17.7:1.
- **On-surface variant (#36342E):** secondary text, 12.3:1 on the surface.
- **Surface container (#F8F4F0):** the second background, for bands and cards.

## Typography

Headline stack as served: `Degular Display, DegularDisplay, DegularDisplay Fallback, Inter, Inter Fallback, system-ui…`.
Degular Display is Zapier's own or a licensed typeface. Without a license, use the page's own fallback (DegularDisplay, Inter, system-ui) or an open family of similar width.

- **headline-display:** Degular Display 56px, weight 500, line height 1.
- **body-md:** Inter 14px, weight 400, line height 1.5.
- **label-md:** Inter 14px, weight 600.

## Layout

Content is held in a 1280px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands, not shadows.

## Shapes

Radii in use: sm 4px, md 12px, lg 14px, full 9999px. The main button uses 18px.

## Motion

Links and buttons change state in 250ms (`ease`).

## Components

- **button-primary:** 36px tall, 6px 12px padding, 14px label at weight 600.
- **button-secondary:** outlined, #201515 border, 40px tall.

## Do's and Don'ts

- Do set headlines at weight 500, not bold.
- Do keep body text at 14px with a 1.5 line height.
- Do keep #FF4F00 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't copy the Zapier logo, illustrations, photos or wording, and don't present your product as made by or linked to Zapier.

---

Unofficial. Zapier is a trademark of its owner. These values describe how zapier.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
