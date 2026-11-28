---
version: alpha
name: Mux
description: "Design tokens observed on the public home page of mux.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Mux."
colors:
  primary: "#E2E4DD"
  on-primary: "#000000"
  surface: "#FFFFFF"
  on-surface: "#000000"
  on-surface-variant: "#828C97"
  surface-container: "#E2E4DD"
typography:
  headline-display:
    fontFamily: Rotonto
    fontSize: "66px"
    fontWeight: 400
    lineHeight: 1.15
    letterSpacing: "0.02em"
  headline-md:
    fontFamily: Aeonik
    fontSize: "21px"
    fontWeight: 700
    lineHeight: 1.15
  body-lg:
    fontFamily: Aeonik
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: "0.02em"
  label-md:
    fontFamily: JetBrainsMono
    fontSize: "14px"
    fontWeight: 400
rounded:
  sm: "2px"
  md: "14px"
  lg: "28px"
  xl: "112px"
  full: "9999px"
spacing:
  container: "1384px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "0px"
    padding: "14px 28px"
    height: "42px"
    typography: "{typography.label-md}"
---

# Mux

Values measured on [mux.com](https://mux.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/mux).

## Overview

A light page: #000000 text on #FFFFFF. Rotonto for headlines, Aeonik for body text. The home page headline is 66px at weight 400. No drop shadow on the home page.

## Colors

- **Primary (#E2E4DD):** fill of the main call-to-action button, label in #000000.
- **Surface (#FFFFFF) and on-surface (#000000):** page background and headline text. Contrast 21.0:1.
- **On-surface variant (#828C97):** secondary text, 3.4:1 on the surface.
- **Surface container (#E2E4DD):** the second background, for bands and cards.

## Typography

Headline stack as served: `Rotonto, Rotonto Fallback, Helvetica, sans-serif`.
Rotonto is Mux's own or a licensed typeface. Without a license, use the page's own fallback (Helvetica, sans-serif) or an open family of similar width.

- **headline-display:** Rotonto 66px, weight 400, line height 1.15, tracking 0.02em.
- **headline-md:** Aeonik 21px, weight 700, line height 1.15.
- **body-lg:** Aeonik 18px, weight 400, line height 1.5, tracking 0.02em.
- **label-md:** JetBrainsMono 14px, weight 400.

## Layout

Content is held in a 1384px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands, not shadows.

## Shapes

Radii in use: sm 2px, md 14px, lg 28px, xl 112px, full 9999px. The main button uses square corners.

## Motion

Links and buttons change state in 150ms (`cubic-bezier(0, 0, 0.2, 1)`).

## Components

- **button-primary:** 42px tall, 14px 28px padding, 14px label at weight 400.

## Do's and Don'ts

- Do set headlines at weight 400, not bold.
- Do set the paragraph under the headline larger than body text: 18px, line height 1.5.
- Do keep #E2E4DD for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Do keep buttons square-cornered.
- Don't copy the Mux logo, illustrations, photos or wording, and don't present your product as made by or linked to Mux.

---

Unofficial. Mux is a trademark of its owner. These values describe how mux.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
