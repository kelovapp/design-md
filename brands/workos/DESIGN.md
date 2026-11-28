---
version: alpha
name: WorkOS
description: "Design tokens observed on the public home page of workos.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with WorkOS."
colors:
  primary: "#6363F1"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#29363D"
  on-surface-variant: "#656B8A"
  surface-container: "#F9F9FB"
  outline: "#E8EAED"
typography:
  headline-display:
    fontFamily: Untitled Sans
    fontSize: "80px"
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: "-0.07em"
  headline-lg:
    fontFamily: Untitled Sans
    fontSize: "28px"
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: "-0.05em"
  body-lg:
    fontFamily: Untitled Sans
    fontSize: "19px"
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: "-0.01em"
  label-md:
    fontFamily: Untitled Sans
    fontSize: "16px"
    fontWeight: 500
rounded:
  sm: "4px"
  md: "7px"
  lg: "16px"
  xl: "100px"
spacing:
  container: "1200px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.xl}"
    padding: "12px 24px"
    height: "43px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#6363F1"
    rounded: "{rounded.xl}"
    height: "35px"
---

# WorkOS

Values measured on [workos.com](https://workos.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/workos).

## Overview

A light page: #29363D text on #FFFFFF. One family, Untitled Sans, for headlines and body. The home page headline is 80px at weight 500, tracked in to -0.07em. No drop shadow on the home page.

## Colors

- **Primary (#6363F1):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#29363D):** page background and headline text. Contrast 12.4:1.
- **On-surface variant (#656B8A):** secondary text, 5.2:1 on the surface.
- **Surface container (#F9F9FB):** the second background, for bands and cards.
- **Outline (#E8EAED):** most common border colour.

## Typography

Headline stack as served: `Untitled Sans, Untitled Fallback, Arial, sans-serif`.
Untitled Sans is WorkOS's own or a licensed typeface. Without a license, use the page's own fallback (Arial, sans-serif) or an open family of similar width.

- **headline-display:** Untitled Sans 80px, weight 500, line height 1.05, tracking -0.07em.
- **headline-lg:** Untitled Sans 28px, weight 500, line height 1.2, tracking -0.05em.
- **body-lg:** Untitled Sans 19px, weight 400, line height 1.6, tracking -0.01em.
- **label-md:** Untitled Sans 16px, weight 500.

## Layout

Content is held in a 1200px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 4px, md 7px, lg 16px, xl 100px. The main button uses rounded.xl.

## Motion

Links and buttons change state in 150ms (`ease`).

## Components

- **button-primary:** 43px tall, 12px 24px padding, 16px label at weight 500.
- **button-secondary:** outlined, #E8EAED border, 35px tall.

## Do's and Don'ts

- Do set headlines at weight 500, not bold.
- Do tighten large headlines (-0.07em at 80px).
- Do set the paragraph under the headline larger than body text: 19px, line height 1.6.
- Do keep #6363F1 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't copy the WorkOS logo, illustrations, photos or wording, and don't present your product as made by or linked to WorkOS.

---

Unofficial. WorkOS is a trademark of its owner. These values describe how workos.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
