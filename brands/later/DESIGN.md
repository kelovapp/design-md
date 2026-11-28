---
version: alpha
name: Later
description: "Design tokens observed on the public home page of later.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Later."
colors:
  primary: "#FE3F00"
  on-primary: "#F8F2EA"
  surface: "#FFFFFF"
  on-surface: "#000000"
  surface-container: "#F8F2EA"
  outline: "#F8F2EA"
typography:
  headline-display:
    fontFamily: Super X sans Display
    fontSize: "80.4px"
    fontWeight: 900
    lineHeight: 1
    letterSpacing: "0.005em"
  headline-md:
    fontFamily: Super X sans Display
    fontSize: "70px"
    fontWeight: 900
    lineHeight: 1.25
    letterSpacing: "0.005em"
  body-lg:
    fontFamily: Inter Tight
    fontSize: "24px"
    fontWeight: 400
    lineHeight: 1.5
  label-md:
    fontFamily: Inter Tight
    fontSize: "16px"
    fontWeight: 400
spacing:
  container: "1200px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "0px"
    padding: "12px 24px"
    height: "55px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "#000000"
    textColor: "#F8F2EA"
    rounded: "0px"
    height: "47px"
omitted:
  - section: rounded
    reason: "Square corners: no radius was read on filled or bordered elements."
---

# Later

Values measured on [later.com](https://later.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/later).

## Overview

A light page: #000000 text on #FFFFFF. Super X sans Display for headlines, Inter Tight for body text. The home page headline is 80.4px at weight 900. Some surfaces carry a shadow.

## Colors

- **Primary (#FE3F00):** fill of the main call-to-action button, label in #F8F2EA.
- **Surface (#FFFFFF) and on-surface (#000000):** page background and headline text. Contrast 21.0:1.
- **Surface container (#F8F2EA):** the second background, for bands and cards.
- **Outline (#F8F2EA):** most common border colour.

## Typography

Headline stack as served: `Super X sans Display, Helvetica Neue, Helvetica, Arial, sans-serif`.
Super X sans Display is Later's own or a licensed typeface. Without a license, use the page's own fallback (Helvetica Neue, Helvetica, Arial) or an open family of similar width.

- **headline-display:** Super X sans Display 80.4px, weight 900, line height 1, tracking 0.005em.
- **headline-md:** Super X sans Display 70px, weight 900, line height 1.25, tracking 0.005em.
- **body-lg:** Inter Tight 24px, weight 400, line height 1.5.
- **label-md:** Inter Tight 16px, weight 400.

## Layout

Content is held in a 1200px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(0, 0, 0, 0.25) 0px 5px 15px 0px`.

## Shapes

Corners are square.

## Motion

Links and buttons change state in 200ms (`ease`).

## Components

- **button-primary:** 55px tall, 12px 24px padding, 16px label at weight 400.
- **button-secondary:** outlined, #000000 border, 47px tall.

## Do's and Don'ts

- Do set headlines at weight 900.
- Do set the paragraph under the headline larger than body text: 24px, line height 1.5.
- Do keep #FE3F00 for the main action on each screen.
- Do keep buttons square-cornered.
- Don't copy the Later logo, illustrations, photos or wording, and don't present your product as made by or linked to Later.

---

Unofficial. Later is a trademark of its owner. These values describe how later.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
