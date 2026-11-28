---
version: alpha
name: Jasper
description: "Design tokens observed on the public home page of jasper.ai, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Jasper."
colors:
  primary: "#00063D"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#00063D"
typography:
  headline-display:
    fontFamily: Feature
    fontSize: "88px"
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: "-0.045em"
  headline-lg:
    fontFamily: Feature
    fontSize: "32px"
    fontWeight: 400
    lineHeight: 1.25
    letterSpacing: "-0.031em"
  body-lg:
    fontFamily: ABC ROM
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: "-0.014em"
  label-md:
    fontFamily: ABC ROM
    fontSize: "18px"
    fontWeight: 500
spacing:
  container: "1480px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "0px"
    padding: "12px 18px"
    height: "48px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#00063D"
    rounded: "0px"
    height: "48px"
omitted:
  - section: rounded
    reason: "Square corners: no radius was read on filled or bordered elements."
---

# Jasper

Values measured on [jasper.ai](https://jasper.ai/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/jasper).

## Overview

A light page: #00063D text on #FFFFFF. Feature for headlines, ABC ROM for body text. The home page headline is 88px at weight 400, tracked in to -0.045em. Some surfaces carry a shadow.

## Colors

- **Primary (#00063D):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#00063D):** page background and headline text. Contrast 19.2:1.

## Typography

Headline stack as served: `Feature, Georgia, sans-serif`.
Feature is Jasper's own or a licensed typeface. Without a license, use the page's own fallback (Georgia, sans-serif) or an open family of similar width.

- **headline-display:** Feature 88px, weight 400, line height 1.1, tracking -0.045em.
- **headline-lg:** Feature 32px, weight 400, line height 1.25, tracking -0.031em.
- **body-lg:** ABC ROM 18px, weight 400, line height 1.4, tracking -0.014em.
- **label-md:** ABC ROM 18px, weight 500.

## Layout

Content is held in a 1480px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgb(0, 6, 61) 24px 24px 0px 0px`.

## Shapes

Corners are square.

## Motion

Links and buttons change state in 200ms (`ease`).

## Components

- **button-primary:** 48px tall, 12px 18px padding, 18px label at weight 500.
- **button-secondary:** outlined, #00063D border, 48px tall.

## Do's and Don'ts

- Do set headlines at weight 400, not bold.
- Do tighten large headlines (-0.045em at 88px).
- Do set the paragraph under the headline larger than body text: 18px, line height 1.4.
- Do keep #00063D for the main action on each screen.
- Do keep buttons square-cornered.
- Don't copy the Jasper logo, illustrations, photos or wording, and don't present your product as made by or linked to Jasper.

---

Unofficial. Jasper is a trademark of its owner. These values describe how jasper.ai rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
