---
version: alpha
name: Netlify
description: "Design tokens observed on the public home page of netlify.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Netlify."
colors:
  primary: "#01D4E5"
  on-primary: "#131619"
  surface: "#F7F6F4"
  on-surface: "#131619"
  on-surface-variant: "#56534C"
  surface-container: "#FFFFFF"
  outline: "#E7E5E0"
typography:
  headline-display:
    fontFamily: Systemia
    fontSize: "80px"
    fontWeight: 600
    lineHeight: 1
    letterSpacing: "-0.04em"
  headline-lg:
    fontFamily: Systemia
    fontSize: "60px"
    fontWeight: 600
    lineHeight: 1
    letterSpacing: "-0.04em"
  headline-md:
    fontFamily: Systemia
    fontSize: "32px"
    fontWeight: 600
    lineHeight: 1
    letterSpacing: "-0.02em"
  body-md:
    fontFamily: Systemia
    fontSize: "14px"
    fontWeight: 500
    lineHeight: 1.5
  label-md:
    fontFamily: Systemia
    fontSize: "15px"
    fontWeight: 500
rounded:
  sm: "11px"
  md: "16px"
  lg: "30px"
  xl: "360px"
spacing:
  container: "900px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.xl}"
    padding: "10px 17px"
    height: "39px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#131619"
    rounded: "{rounded.xl}"
    height: "39px"
---

# Netlify

Values measured on [netlify.com](https://netlify.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/netlify).

## Overview

A light page: #131619 text on #F7F6F4. One family, Systemia, for headlines and body. The home page headline is 80px at weight 600, tracked in to -0.04em. Some surfaces carry a shadow.

## Colors

- **Primary (#01D4E5):** fill of the main call-to-action button, label in #131619.
- **Surface (#F7F6F4) and on-surface (#131619):** page background and headline text. Contrast 16.8:1.
- **On-surface variant (#56534C):** secondary text, 7.1:1 on the surface.
- **Surface container (#FFFFFF):** the second background, for bands and cards.
- **Outline (#E7E5E0):** most common border colour.

## Typography

Headline stack as served: `Systemia, system-ui, Helvetica, sans-serif`.
Systemia is Netlify's own or a licensed typeface. Without a license, use the page's own fallback (system-ui, Helvetica, sans-serif) or an open family of similar width.

- **headline-display:** Systemia 80px, weight 600, line height 1, tracking -0.04em.
- **headline-lg:** Systemia 60px, weight 600, line height 1, tracking -0.04em.
- **headline-md:** Systemia 32px, weight 600, line height 1, tracking -0.02em.
- **body-md:** Systemia 14px, weight 500, line height 1.5.
- **label-md:** Systemia 15px, weight 500.

## Layout

Content is held in a 900px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(19, 22, 25, 0.06) 0px 10px 20px -5px`.

## Shapes

Radii in use: sm 11px, md 16px, lg 30px, xl 360px. The main button uses rounded.xl.

## Motion

Links and buttons change state in 200ms (`cubic-bezier(0.25, 0.1, 0.25, 1)`).

## Components

- **button-primary:** 39px tall, 10px 17px padding, 15px label at weight 500.
- **button-secondary:** outlined, #131619 border, 39px tall.

## Do's and Don'ts

- Do set headlines at weight 600.
- Do tighten large headlines (-0.04em at 80px); leave body text at its default tracking.
- Do keep body text at 14px with a 1.5 line height.
- Do keep #01D4E5 for the main action on each screen.
- Don't copy the Netlify logo, illustrations, photos or wording, and don't present your product as made by or linked to Netlify.

---

Unofficial. Netlify is a trademark of its owner. These values describe how netlify.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
