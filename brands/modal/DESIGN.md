---
version: alpha
name: Modal
description: "Design tokens observed on the public home page of modal.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Modal."
colors:
  primary: "#E3E5E1"
  on-primary: "#10120F"
  surface: "#040804"
  on-surface: "#E3E5E1"
  on-surface-variant: "#A8ABA6"
  surface-container: "#10120F"
typography:
  headline-display:
    fontFamily: ABC Diatype
    fontSize: "60px"
    fontWeight: 500
    lineHeight: 1
    letterSpacing: "-0.01em"
  headline-lg:
    fontFamily: ABC Diatype
    fontSize: "38px"
    fontWeight: 500
    lineHeight: 1.16
    letterSpacing: "-0.01em"
  body-lg:
    fontFamily: ABC Diatype
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.33
  label-md:
    fontFamily: ABC Diatype
    fontSize: "15px"
    fontWeight: 500
rounded:
  sm: "7px"
  md: "10px"
  lg: "48px"
spacing:
  container: "1546px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.lg}"
    padding: "4px 12px"
    height: "32px"
    typography: "{typography.label-md}"
---

# Modal

Values measured on [modal.com](https://modal.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/modal).

## Overview

A dark page: #E3E5E1 text on #040804. One family, ABC Diatype, for headlines and body. The home page headline is 60px at weight 500, tracked in to -0.01em. Some surfaces carry a shadow.

## Colors

- **Primary (#E3E5E1):** fill of the main call-to-action button, label in #10120F.
- **Surface (#040804) and on-surface (#E3E5E1):** page background and headline text. Contrast 15.9:1.
- **On-surface variant (#A8ABA6):** secondary text, 8.7:1 on the surface.
- **Surface container (#10120F):** the second background, for bands and cards.

## Typography

Headline stack as served: `ABC Diatype, ABC Diatype Fallback, Arial, ui-sans-serif, system-ui, sans-serif`.
ABC Diatype is Modal's own or a licensed typeface. Without a license, use the page's own fallback (Arial, ui-sans-serif, system-ui) or an open family of similar width.

- **headline-display:** ABC Diatype 60px, weight 500, line height 1, tracking -0.01em.
- **headline-lg:** ABC Diatype 38px, weight 500, line height 1.16, tracking -0.01em.
- **body-lg:** ABC Diatype 18px, weight 400, line height 1.33.
- **label-md:** ABC Diatype 15px, weight 500.

## Layout

Content is held in a 1546px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgb(127, 238, 100) 0px 0px 8px 0px`.

## Shapes

Radii in use: sm 7px, md 10px, lg 48px. The main button uses rounded.lg.

## Motion

Links and buttons change state in 150ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 32px tall, 4px 12px padding, 15px label at weight 500.

## Do's and Don'ts

- Do set headlines at weight 500, not bold.
- Do tighten large headlines (-0.01em at 60px); leave body text at its default tracking.
- Do set the paragraph under the headline larger than body text: 18px, line height 1.33.
- Do keep #E3E5E1 for the main action on each screen.
- Don't copy the Modal logo, illustrations, photos or wording, and don't present your product as made by or linked to Modal.

---

Unofficial. Modal is a trademark of its owner. These values describe how modal.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
