---
version: alpha
name: Sourcegraph
description: "Design tokens observed on the public home page of sourcegraph.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Sourcegraph."
colors:
  primary: "#F8F8F8"
  on-primary: "#020202"
  surface: "#020202"
  on-surface: "#EDEDED"
  on-surface-variant: "#A9A9A9"
  surface-container: "#0E0E0E"
  outline: "#202020"
typography:
  headline-display:
    fontFamily: Poly Sans
    fontSize: "64px"
    fontWeight: 500
    lineHeight: 1.1
    letterSpacing: "-0.031em"
  headline-lg:
    fontFamily: Poly Sans
    fontSize: "41.6px"
    fontWeight: 500
    lineHeight: 1.15
    letterSpacing: "-0.031em"
  body-md:
    fontFamily: Helvetica
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.25
  label-md:
    fontFamily: Helvetica
    fontSize: "16px"
    fontWeight: 700
rounded:
  sm: "4px"
  md: "8px"
  lg: "16px"
  full: "9999px"
spacing:
  container: "1152px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "8px 12px"
    height: "34px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "#F34E3F"
    textColor: "#FFFFFF"
    rounded: "{rounded.md}"
    height: "30px"
---

# Sourcegraph

Values measured on [sourcegraph.com](https://sourcegraph.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/sourcegraph).

## Overview

A dark page: #EDEDED text on #020202. Poly Sans for headlines, Helvetica for body text. The home page headline is 64px at weight 500, tracked in to -0.031em. Some surfaces carry a shadow.

## Colors

- **Primary (#F8F8F8):** fill of the main call-to-action button, label in #020202.
- **Surface (#020202) and on-surface (#EDEDED):** page background and headline text. Contrast 17.7:1.
- **On-surface variant (#A9A9A9):** secondary text, 8.8:1 on the surface.
- **Surface container (#0E0E0E):** the second background, for bands and cards.
- **Outline (#202020):** most common border colour.

## Typography

Headline stack as served: `Poly Sans, Arial, sans-serif`.
Poly Sans is Sourcegraph's own or a licensed typeface. Without a license, use the page's own fallback (Arial, sans-serif) or an open family of similar width.

- **headline-display:** Poly Sans 64px, weight 500, line height 1.1, tracking -0.031em.
- **headline-lg:** Poly Sans 41.6px, weight 500, line height 1.15, tracking -0.031em.
- **body-md:** Helvetica 16px, weight 400, line height 1.25.
- **label-md:** Helvetica 16px, weight 700.

## Layout

Content is held in a 1152px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(0, 0, 0, 0.15) 0px 4px 12px 0px`.

## Shapes

Radii in use: sm 4px, md 8px, lg 16px, full 9999px. The main button uses rounded.sm.

## Motion

Links and buttons change state in 200ms (`ease`).

## Components

- **button-primary:** 34px tall, 8px 12px padding, 16px label at weight 700.
- **button-secondary:** filled #F34E3F, 30px tall.

## Do's and Don'ts

- Do set headlines at weight 500, not bold.
- Do tighten large headlines (-0.031em at 64px); leave body text at its default tracking.
- Do keep body text at 16px with a 1.25 line height.
- Do keep #F8F8F8 for the main action on each screen.
- Don't round buttons past 4px.
- Don't copy the Sourcegraph logo, illustrations, photos or wording, and don't present your product as made by or linked to Sourcegraph.

---

Unofficial. Sourcegraph is a trademark of its owner. These values describe how sourcegraph.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
