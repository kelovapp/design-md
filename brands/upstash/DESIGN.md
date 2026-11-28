---
version: alpha
name: Upstash
description: "Design tokens observed on the public home page of upstash.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Upstash."
colors:
  primary: "#000000"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#022C22"
  surface-container: "#ECFDF5"
typography:
  headline-display:
    fontFamily: Inter Tight
    fontSize: "128px"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "-0.025em"
  headline-lg:
    fontFamily: Inter
    fontSize: "24px"
    fontWeight: 500
    lineHeight: 1.33
  body-lg:
    fontFamily: Inter
    fontSize: "24px"
    fontWeight: 400
    lineHeight: 1.33
  label-md:
    fontFamily: Inter
    fontSize: "13px"
    fontWeight: 400
rounded:
  sm: "8px"
  md: "16px"
  lg: "35px"
  full: "9999px"
spacing:
  container: "1280px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "0px"
    padding: "20px"
    height: "32px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#022C22"
    rounded: "12px"
    height: "44px"
---

# Upstash

Values measured on [upstash.com](https://upstash.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/upstash).

## Overview

A light page: #022C22 text on #FFFFFF. Inter Tight for headlines, Inter for body text. The home page headline is 128px at weight 700, tracked in to -0.025em. No drop shadow on the home page.

## Colors

- **Primary (#000000):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#022C22):** page background and headline text. Contrast 15.2:1.
- **Surface container (#ECFDF5):** the second background, for bands and cards.

## Typography

Headline stack as served: `Inter Tight, Inter Tight Fallback`.

- **headline-display:** Inter Tight 128px, weight 700, line height 1, tracking -0.025em.
- **headline-lg:** Inter 24px, weight 500, line height 1.33.
- **body-lg:** Inter 24px, weight 400, line height 1.33.
- **label-md:** Inter 13px, weight 400.

## Layout

Content is held in a 1280px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands, not shadows.

## Shapes

Radii in use: sm 8px, md 16px, lg 35px, full 9999px. The main button uses square corners.

## Motion

Links and buttons change state in 150ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 32px tall, 20px padding, 13px label at weight 400.
- **button-secondary:** outlined, #10B981 border, 44px tall.

## Do's and Don'ts

- Do set headlines at weight 700.
- Do tighten large headlines (-0.025em at 128px); leave body text at its default tracking.
- Do set the paragraph under the headline larger than body text: 24px, line height 1.33.
- Do keep #000000 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Do keep buttons square-cornered.
- Don't copy the Upstash logo, illustrations, photos or wording, and don't present your product as made by or linked to Upstash.

---

Unofficial. Upstash is a trademark of its owner. These values describe how upstash.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
