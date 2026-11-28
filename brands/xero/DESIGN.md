---
version: alpha
name: Xero
description: "Design tokens observed on the public home page of xero.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Xero."
colors:
  primary: "#50DCAA"
  on-primary: "#000856"
  surface: "#FFFFFF"
  on-surface: "#000856"
  outline: "#D6DADE"
typography:
  headline-display:
    fontFamily: National 2
    fontSize: "51.6px"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "-0.019em"
  headline-lg:
    fontFamily: National 2
    fontSize: "42px"
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: "-0.02em"
  headline-md:
    fontFamily: National 2
    fontSize: "22px"
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: "-0.02em"
  body-lg:
    fontFamily: National 2
    fontSize: "27.6px"
    fontWeight: 400
    lineHeight: 1.2
  label-md:
    fontFamily: National 2
    fontSize: "15px"
    fontWeight: 500
rounded:
  sm: "6px"
  md: "12px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "14px"
    height: "36px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#000856"
    rounded: "{rounded.sm}"
    height: "36px"
omitted:
  - section: spacing
    reason: No content width could be read on the home page.
---

# Xero

Values measured on [xero.com](https://xero.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/xero).

## Overview

A light page: #000856 text on #FFFFFF. One family, National 2, for headlines and body. The home page headline is 51.6px at weight 700, tracked in to -0.019em. No drop shadow on the home page.

## Colors

- **Primary (#50DCAA):** fill of the main call-to-action button, label in #000856.
- **Surface (#FFFFFF) and on-surface (#000856):** page background and headline text. Contrast 18.0:1.
- **Outline (#D6DADE):** most common border colour.

## Typography

Headline stack as served: `National2, Helvetica Neue, Helvetica, Arial, sans-serif`.
National 2 is Xero's own or a licensed typeface. Without a license, use the page's own fallback (Helvetica Neue, Helvetica, Arial) or an open family of similar width.

- **headline-display:** National 2 51.6px, weight 700, line height 1, tracking -0.019em.
- **headline-lg:** National 2 42px, weight 700, line height 1.15, tracking -0.02em.
- **headline-md:** National 2 22px, weight 700, line height 1.15, tracking -0.02em.
- **body-lg:** National 2 27.6px, weight 400, line height 1.2.
- **label-md:** National 2 15px, weight 500.

## Layout

No fixed content width was found; the page runs to the viewport edges.

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 6px, md 12px. The main button uses rounded.sm.

## Motion

Links and buttons change state in 100ms (`ease`).

## Components

- **button-primary:** 36px tall, 14px padding, 15px label at weight 500.
- **button-secondary:** outlined, #E1E2E5 border, 36px tall.

## Do's and Don'ts

- Do set headlines at weight 700.
- Do tighten large headlines (-0.019em at 51.6px); leave body text at its default tracking.
- Do set the paragraph under the headline larger than body text: 27.6px, line height 1.2.
- Do keep #50DCAA for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't round buttons past 6px.
- Don't copy the Xero logo, illustrations, photos or wording, and don't present your product as made by or linked to Xero.

---

Unofficial. Xero is a trademark of its owner. These values describe how xero.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
