---
version: alpha
name: Liveblocks
description: "Design tokens observed on the public home page of liveblocks.io, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Liveblocks."
colors:
  primary: "#FFFFFF"
  on-primary: "#000000"
  surface: "#000000"
  on-surface: "#FFFFFF"
  on-surface-variant: "#918D8D"
  surface-container: "#100F0F"
typography:
  headline-display:
    fontFamily: Suisse Intl
    fontSize: "60px"
    fontWeight: 500
    lineHeight: 1.1
    letterSpacing: "-0.02em"
  headline-lg:
    fontFamily: Suisse Intl
    fontSize: "52px"
    fontWeight: 500
    lineHeight: 1.1
    letterSpacing: "-0.02em"
  body-md:
    fontFamily: Suisse Intl
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.43
  label-md:
    fontFamily: Suisse Intl
    fontSize: "14px"
    fontWeight: 500
rounded:
  sm: "4px"
  md: "6px"
  lg: "8px"
spacing:
  container: "1280px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "14px"
    height: "36px"
    typography: "{typography.label-md}"
---

# Liveblocks

Values measured on [liveblocks.io](https://liveblocks.io/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/liveblocks).

## Overview

A dark page: #FFFFFF text on #000000. One family, Suisse Intl, for headlines and body. The home page headline is 60px at weight 500, tracked in to -0.02em. No drop shadow on the home page.

## Colors

- **Primary (#FFFFFF):** fill of the main call-to-action button, label in #000000.
- **Surface (#000000) and on-surface (#FFFFFF):** page background and headline text. Contrast 21.0:1.
- **On-surface variant (#918D8D):** secondary text, 6.4:1 on the surface.
- **Surface container (#100F0F):** the second background, for bands and cards.

## Typography

Headline stack as served: `suisse, suisse Fallback, -apple-system, system-ui, Segoe UI, Roboto, Oxygen, Ubuntu, Canta…`.
Suisse Intl is Liveblocks's own or a licensed typeface. Without a license, use the page's own fallback (-apple-system, system-ui, Segoe UI) or an open family of similar width.

- **headline-display:** Suisse Intl 60px, weight 500, line height 1.1, tracking -0.02em.
- **headline-lg:** Suisse Intl 52px, weight 500, line height 1.1, tracking -0.02em.
- **body-md:** Suisse Intl 14px, weight 400, line height 1.43.
- **label-md:** Suisse Intl 14px, weight 500.

## Layout

Content is held in a 1280px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands, not shadows.

## Shapes

Radii in use: sm 4px, md 6px, lg 8px. The main button uses rounded.md.

## Motion

Links and buttons change state in 300ms (`cubic-bezier(0, 0, 0.2, 1)`).

## Components

- **button-primary:** 36px tall, 14px padding, 14px label at weight 500.

## Do's and Don'ts

- Do set headlines at weight 500, not bold.
- Do tighten large headlines (-0.02em at 60px); leave body text at its default tracking.
- Do keep body text at 14px with a 1.43 line height.
- Do keep #FFFFFF for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't round buttons past 6px.
- Don't copy the Liveblocks logo, illustrations, photos or wording, and don't present your product as made by or linked to Liveblocks.

---

Unofficial. Liveblocks is a trademark of its owner. These values describe how liveblocks.io rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
