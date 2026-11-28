---
version: alpha
name: GitHub
description: "Design tokens observed on the public home page of github.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with GitHub."
colors:
  primary: "#08872B"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#000000"
  on-surface-variant: "#58635B"
  surface-container: "#F2F5F3"
  outline: "#D2D9D4"
typography:
  headline-display:
    fontFamily: Mona Sans
    fontSize: "56px"
    fontWeight: 440
    lineHeight: 1.1
  headline-lg:
    fontFamily: Mona Sans
    fontSize: "40px"
    fontWeight: 460
    lineHeight: 1.2
  headline-md:
    fontFamily: Mona Sans
    fontSize: "28px"
    fontWeight: 400
    lineHeight: 1.35
  body-lg:
    fontFamily: Mona Sans
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: "0.01em"
  label-md:
    fontFamily: Mona Sans VF
    fontSize: "14px"
    fontWeight: 400
rounded:
  sm: "6px"
  md: "8px"
  full: "9999px"
spacing:
  container: "1376px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "6px 20px"
    height: "43px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#58635B"
    rounded: "{rounded.sm}"
    height: "36px"
---

# GitHub

Values measured on [github.com](https://github.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/github).

## Overview

A light page: #000000 text on #FFFFFF. One family, Mona Sans, for headlines and body. The home page headline is 56px at weight 440. No drop shadow on the home page.

## Colors

- **Primary (#08872B):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#000000):** page background and headline text. Contrast 21.0:1.
- **On-surface variant (#58635B):** secondary text, 6.3:1 on the surface.
- **Surface container (#F2F5F3):** the second background, for bands and cards.
- **Outline (#D2D9D4):** most common border colour.

## Typography

Headline stack as served: `Mona Sans, MonaSansFallback, -apple-system, system-ui, Segoe UI, Helvetica, Arial, sans-se…`.
Mona Sans is GitHub's own or a licensed typeface. Without a license, use the page's own fallback (-apple-system, system-ui, Segoe UI) or an open family of similar width.

- **headline-display:** Mona Sans 56px, weight 440, line height 1.1.
- **headline-lg:** Mona Sans 40px, weight 460, line height 1.2.
- **headline-md:** Mona Sans 28px, weight 400, line height 1.35.
- **body-lg:** Mona Sans 18px, weight 400, line height 1.5, tracking 0.01em.
- **label-md:** Mona Sans VF 14px, weight 400.

## Layout

Content is held in a 1376px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 6px, md 8px, full 9999px. The main button uses rounded.sm.

## Motion

Links and buttons change state in 200ms (`ease`).

## Components

- **button-primary:** 43px tall, 6px 20px padding, 14px label at weight 400.
- **button-secondary:** outlined, #B6BFB8 border, 36px tall.

## Do's and Don'ts

- Do set headlines at weight 440, not bold.
- Do set the paragraph under the headline larger than body text: 18px, line height 1.5.
- Do keep #08872B for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't round buttons past 6px.
- Don't copy the GitHub logo, illustrations, photos or wording, and don't present your product as made by or linked to GitHub.

---

Unofficial. GitHub is a trademark of its owner. These values describe how github.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
