---
version: alpha
name: Squarespace
description: "Design tokens observed on the public home page of squarespace.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Squarespace."
colors:
  primary: "#FFFFFF"
  on-primary: "#000000"
  surface: "#000000"
  on-surface: "#FFFFFF"
  on-surface-variant: "#DDDDDD"
typography:
  headline-display:
    fontFamily: Clarkson
    fontSize: "64px"
    fontWeight: 300
    lineHeight: 1.04
    letterSpacing: "-0.06em"
  headline-lg:
    fontFamily: Clarkson
    fontSize: "40px"
    fontWeight: 400
    lineHeight: 1.08
    letterSpacing: "-0.04em"
  headline-md:
    fontFamily: Clarkson Serif
    fontSize: "26px"
    fontWeight: 400
    lineHeight: 1.08
    letterSpacing: "-0.02em"
  body-md:
    fontFamily: Clarkson
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.4
  label-md:
    fontFamily: Clarkson
    fontSize: "14px"
    fontWeight: 500
rounded:
  sm: "3px"
  md: "4px"
  lg: "8px"
  xl: "30px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "24px 24px"
    height: "48px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "#313131"
    textColor: "#FFFFFF"
    rounded: "0px"
    height: "55px"
  input-field:
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.lg}"
    height: "62px"
omitted:
  - section: spacing
    reason: No content width could be read on the home page.
---

# Squarespace

Values measured on [squarespace.com](https://squarespace.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/squarespace).

## Overview

A dark page: #FFFFFF text on #000000. One family, Clarkson, for headlines and body. The home page headline is 64px at weight 300, tracked in to -0.06em. No drop shadow on the home page.

## Colors

- **Primary (#FFFFFF):** fill of the main call-to-action button, label in #000000.
- **Surface (#000000) and on-surface (#FFFFFF):** page background and headline text. Contrast 21.0:1.
- **On-surface variant (#DDDDDD):** secondary text, 15.5:1 on the surface.

## Typography

Headline stack as served: `Clarkson, Helvetica, sans-serif`.
Clarkson is Squarespace's own or a licensed typeface. Without a license, use the page's own fallback (Helvetica, sans-serif) or an open family of similar width.

- **headline-display:** Clarkson 64px, weight 300, line height 1.04, tracking -0.06em.
- **headline-lg:** Clarkson 40px, weight 400, line height 1.08, tracking -0.04em.
- **headline-md:** Clarkson Serif 26px, weight 400, line height 1.08, tracking -0.02em.
- **body-md:** Clarkson 15px, weight 400, line height 1.4.
- **label-md:** Clarkson 14px, weight 500.

## Layout

No fixed content width was found; the page runs to the viewport edges.

## Elevation & Depth

Flat. Hierarchy comes from background bands, not shadows.

## Shapes

Radii in use: sm 3px, md 4px, lg 8px, xl 30px. The main button uses rounded.md.

## Motion

Links and buttons change state in 300ms (`ease`).

## Components

- **button-primary:** 48px tall, 24px 24px padding, 14px label at weight 500.
- **button-secondary:** filled #313131, 55px tall.
- **input-field:** 62px tall, 20px border.

## Do's and Don'ts

- Do set headlines at weight 300, not bold.
- Do tighten large headlines (-0.06em at 64px); leave body text at its default tracking.
- Do keep body text at 15px with a 1.4 line height.
- Do keep #FFFFFF for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't round buttons past 4px.
- Don't copy the Squarespace logo, illustrations, photos or wording, and don't present your product as made by or linked to Squarespace.

---

Unofficial. Squarespace is a trademark of its owner. These values describe how squarespace.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
