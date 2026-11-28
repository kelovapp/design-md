---
version: alpha
name: Temporal
description: "Design tokens observed on the public home page of temporal.io, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Temporal."
colors:
  primary: "#4E21B6"
  on-primary: "#FFFFFF"
  surface: "#141414"
  on-surface: "#F8FAFC"
  on-surface-variant: "#CACBF9"
  surface-container: "#000000"
  outline: "#243349"
typography:
  headline-display:
    fontFamily: Aeonik
    fontSize: "64px"
    fontWeight: 300
    lineHeight: 1.1
  headline-lg:
    fontFamily: Aeonik
    fontSize: "48px"
    fontWeight: 300
    lineHeight: 1.1
    letterSpacing: "0.01em"
  body-md:
    fontFamily: Aeonik
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.43
  label-md:
    fontFamily: Noto Sans Mono
    fontSize: "14px"
    fontWeight: 400
rounded:
  full: "9999px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    padding: "6px 16px"
    height: "32px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "#1E293B"
    textColor: "#CACBF9"
    rounded: "{rounded.full}"
    height: "32px"
  input-field:
    backgroundColor: "#FFFFFF"
    rounded: "0px"
    height: "40px"
omitted:
  - section: spacing
    reason: No content width could be read on the home page.
---

# Temporal

Values measured on [temporal.io](https://temporal.io/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/temporal).

## Overview

A dark page: #F8FAFC text on #141414. One family, Aeonik, for headlines and body. The home page headline is 64px at weight 300. No drop shadow on the home page.

## Colors

- **Primary (#4E21B6):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#141414) and on-surface (#F8FAFC):** page background and headline text. Contrast 17.6:1.
- **On-surface variant (#CACBF9):** secondary text, 11.8:1 on the surface.
- **Surface container (#000000):** the second background, for bands and cards.
- **Outline (#243349):** most common border colour.

## Typography

Headline stack as served: `Aeonik, ui-sans-serif, system-ui, sans-serif, Apple Color Emoji, Segoe UI Emoji, Segoe UI …`.
Aeonik is Temporal's own or a licensed typeface. Without a license, use the page's own fallback (ui-sans-serif, system-ui, sans-serif) or an open family of similar width.

- **headline-display:** Aeonik 64px, weight 300, line height 1.1.
- **headline-lg:** Aeonik 48px, weight 300, line height 1.1, tracking 0.01em.
- **body-md:** Aeonik 14px, weight 400, line height 1.43.
- **label-md:** Noto Sans Mono 14px, weight 400.

## Layout

No fixed content width was found; the page runs to the viewport edges.

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: full 9999px. The main button uses rounded.full.

## Motion

Links and buttons change state in 150ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 32px tall, 6px 16px padding, 14px label at weight 400.
- **button-secondary:** filled #1E293B, 32px tall.
- **input-field:** 40px tall, no border.

## Do's and Don'ts

- Do set headlines at weight 300, not bold.
- Do keep body text at 14px with a 1.43 line height.
- Do keep #4E21B6 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Do use fully rounded (pill) buttons.
- Don't copy the Temporal logo, illustrations, photos or wording, and don't present your product as made by or linked to Temporal.

---

Unofficial. Temporal is a trademark of its owner. These values describe how temporal.io rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
