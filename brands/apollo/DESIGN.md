---
version: alpha
name: Apollo
description: "Design tokens observed on the public home page of apollo.io, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Apollo."
colors:
  primary: "#EBF212"
  on-primary: "#000000"
  surface: "#FFFFFF"
  on-surface: "#000000"
  on-surface-variant: "#736F6C"
  surface-container: "#EDEBE8"
  outline: "#E4E5D9"
typography:
  headline-display:
    fontFamily: Season Mix
    fontSize: "72px"
    fontWeight: 550
    lineHeight: 1
    letterSpacing: "-0.01em"
  headline-md:
    fontFamily: Season Mix
    fontSize: "64px"
    fontWeight: 550
    lineHeight: 1.05
    letterSpacing: "-0.01em"
  body-sm:
    fontFamily: abcDiatype
    fontSize: "12px"
    fontWeight: 400
    lineHeight: 1.3
  label-md:
    fontFamily: soehne
    fontSize: "18px"
    fontWeight: 400
rounded:
  sm: "6px"
  md: "8px"
  lg: "16px"
  xl: "27px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "16px"
    height: "40px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#000000"
    rounded: "{rounded.md}"
    height: "40px"
omitted:
  - section: spacing
    reason: No content width could be read on the home page.
---

# Apollo

Values measured on [apollo.io](https://apollo.io/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/apollo).

## Overview

A light page: #000000 text on #FFFFFF. Season Mix for headlines, abcDiatype for body text. The home page headline is 72px at weight 550, tracked in to -0.01em. No drop shadow on the home page.

## Colors

- **Primary (#EBF212):** fill of the main call-to-action button, label in #000000.
- **Surface (#FFFFFF) and on-surface (#000000):** page background and headline text. Contrast 21.0:1.
- **On-surface variant (#736F6C):** secondary text, 5.0:1 on the surface.
- **Surface container (#EDEBE8):** the second background, for bands and cards.
- **Outline (#E4E5D9):** most common border colour.

## Typography

Headline stack as served: `seasonMix, seasonMix Fallback`.
Season Mix is Apollo's own or a licensed typeface. Without a license, use the page's own fallback or an open family of similar width.

- **headline-display:** Season Mix 72px, weight 550, line height 1, tracking -0.01em.
- **headline-md:** Season Mix 64px, weight 550, line height 1.05, tracking -0.01em.
- **body-sm:** abcDiatype 12px, weight 400, line height 1.3.
- **label-md:** soehne 18px, weight 400.

## Layout

No fixed content width was found; the page runs to the viewport edges.

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 6px, md 8px, lg 16px, xl 27px. The main button uses rounded.md.

## Motion

Links and buttons change state in 150ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 40px tall, 16px padding, 18px label at weight 400.
- **button-secondary:** outlined, #000000 border, 40px tall.

## Do's and Don'ts

- Do set headlines at weight 550.
- Do tighten large headlines (-0.01em at 72px).
- Do keep #EBF212 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't round buttons past 8px.
- Don't copy the Apollo logo, illustrations, photos or wording, and don't present your product as made by or linked to Apollo.

---

Unofficial. Apollo is a trademark of its owner. These values describe how apollo.io rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
