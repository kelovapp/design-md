---
version: alpha
name: Clerk
description: "Design tokens observed on the public home page of clerk.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Clerk."
colors:
  primary: "#42434D"
  on-primary: "#FFFFFF"
  surface: "#F7F7F8"
  on-surface: "#131316"
  on-surface-variant: "#5E5F6E"
  surface-container: "#FFFFFF"
  outline: "#D9D9DE"
typography:
  headline-display:
    fontFamily: Geist
    fontSize: "56px"
    fontWeight: 700
    lineHeight: 1.14
    letterSpacing: "-0.035em"
  body-lg:
    fontFamily: Geist
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.55
  label-md:
    fontFamily: Geist
    fontSize: "13px"
    fontWeight: 500
rounded:
  sm: "4px"
  md: "6px"
  lg: "8px"
  xl: "16px"
  full: "9999px"
spacing:
  container: "1264px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "12px"
    height: "30px"
    typography: "{typography.label-md}"
---

# Clerk

Values measured on [clerk.com](https://clerk.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/clerk).

## Overview

A light page: #131316 text on #F7F7F8. One family, Geist, for headlines and body. The home page headline is 56px at weight 700, tracked in to -0.035em. No drop shadow on the home page.

## Colors

- **Primary (#42434D):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#F7F7F8) and on-surface (#131316):** page background and headline text. Contrast 17.3:1.
- **On-surface variant (#5E5F6E):** secondary text, 5.9:1 on the surface.
- **Surface container (#FFFFFF):** the second background, for bands and cards.
- **Outline (#D9D9DE):** most common border colour.

## Typography

Headline stack as served: `geistNumbers, suisse, suisse Fallback`.

- **headline-display:** Geist 56px, weight 700, line height 1.14, tracking -0.035em.
- **body-lg:** Geist 18px, weight 400, line height 1.55.
- **label-md:** Geist 13px, weight 500.

## Layout

Content is held in a 1264px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 4px, md 6px, lg 8px, xl 16px, full 9999px. The main button uses rounded.md.

## Motion

Links and buttons change state in 300ms (`cubic-bezier(0.4, 0.36, 0, 1)`).

## Components

- **button-primary:** 30px tall, 12px padding, 13px label at weight 500.

## Do's and Don'ts

- Do set headlines at weight 700.
- Do tighten large headlines (-0.035em at 56px); leave body text at its default tracking.
- Do set the paragraph under the headline larger than body text: 18px, line height 1.55.
- Do keep #42434D for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't round buttons past 6px.
- Don't copy the Clerk logo, illustrations, photos or wording, and don't present your product as made by or linked to Clerk.

---

Unofficial. Clerk is a trademark of its owner. These values describe how clerk.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
