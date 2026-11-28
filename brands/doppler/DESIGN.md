---
version: alpha
name: Doppler
description: "Design tokens observed on the public home page of doppler.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Doppler."
colors:
  primary: "#00F575"
  on-primary: "#1C1624"
  surface: "#1C1624"
  on-surface: "#F1F0EC"
  on-surface-variant: "#D0C9C4"
  outline: "#55505B"
typography:
  headline-display:
    fontFamily: DopplerRepro
    fontSize: "48px"
    fontWeight: 450
    lineHeight: 1.2
    letterSpacing: "-0.02em"
  headline-lg:
    fontFamily: DopplerRepro
    fontSize: "32px"
    fontWeight: 450
    lineHeight: 1.2
    letterSpacing: "-0.02em"
  headline-md:
    fontFamily: DopplerRepro
    fontSize: "24px"
    fontWeight: 700
    lineHeight: 1.4
    letterSpacing: "-0.01em"
  body-lg:
    fontFamily: DopplerRepro
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: "-0.01em"
  label-md:
    fontFamily: DopplerRepro
    fontSize: "16px"
    fontWeight: 400
rounded:
  sm: "12px"
  md: "20px"
spacing:
  container: "1280px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "8px 12px"
    height: "32px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#F1F0EC"
    rounded: "{rounded.sm}"
    height: "33px"
---

# Doppler

Values measured on [doppler.com](https://doppler.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/doppler).

## Overview

A dark page: #F1F0EC text on #1C1624. One family, DopplerRepro, for headlines and body. The home page headline is 48px at weight 450, tracked in to -0.02em. No drop shadow on the home page.

## Colors

- **Primary (#00F575):** fill of the main call-to-action button, label in #1C1624.
- **Surface (#1C1624) and on-surface (#F1F0EC):** page background and headline text. Contrast 15.5:1.
- **On-surface variant (#D0C9C4):** secondary text, 10.8:1 on the surface.
- **Outline (#55505B):** most common border colour.

## Typography

Headline stack as served: `__DopplerRepro_a18e76, __DopplerRepro_Fallback_a18e76, sans-serif`.
DopplerRepro is Doppler's own or a licensed typeface. Without a license, use the page's own fallback (sans-serif) or an open family of similar width.

- **headline-display:** DopplerRepro 48px, weight 450, line height 1.2, tracking -0.02em.
- **headline-lg:** DopplerRepro 32px, weight 450, line height 1.2, tracking -0.02em.
- **headline-md:** DopplerRepro 24px, weight 700, line height 1.4, tracking -0.01em.
- **body-lg:** DopplerRepro 18px, weight 400, line height 1.4, tracking -0.01em.
- **label-md:** DopplerRepro 16px, weight 400.

## Layout

Content is held in a 1280px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 12px, md 20px. The main button uses rounded.sm.

## Motion

Links and buttons change state in 300ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 32px tall, 8px 12px padding, 16px label at weight 400.
- **button-secondary:** outlined, #F1F0EC border, 33px tall.

## Do's and Don'ts

- Do set headlines at weight 450, not bold.
- Do tighten large headlines (-0.02em at 48px).
- Do set the paragraph under the headline larger than body text: 18px, line height 1.4.
- Do keep #00F575 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't copy the Doppler logo, illustrations, photos or wording, and don't present your product as made by or linked to Doppler.

---

Unofficial. Doppler is a trademark of its owner. These values describe how doppler.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
