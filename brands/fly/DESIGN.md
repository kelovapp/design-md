---
version: alpha
name: Fly.io
description: "Design tokens observed on the public home page of fly.io, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Fly.io."
colors:
  primary: "#7C3AED"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#281950"
  on-surface-variant: "#373953"
  surface-container: "#F1F2F9"
  outline: "#E4DEF7"
typography:
  headline-display:
    fontFamily: Mackinac
    fontSize: "52px"
    fontWeight: 500
    lineHeight: 1.15
    letterSpacing: "-0.03em"
  headline-lg:
    fontFamily: Mackinac
    fontSize: "44px"
    fontWeight: 500
    lineHeight: 1.08
    letterSpacing: "-0.025em"
  headline-md:
    fontFamily: Mackinac
    fontSize: "26px"
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: "-0.025em"
  body-md:
    fontFamily: Fricolage Grotesque
    fontSize: "14.5px"
    fontWeight: 325
    lineHeight: 1.63
  label-md:
    fontFamily: Fricolage Grotesque
    fontSize: "14.5px"
    fontWeight: 450
rounded:
  sm: "6px"
  md: "8px"
  lg: "24px"
  full: "9999px"
spacing:
  container: "1200px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "6px 12px"
    height: "36px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "#E1E4EF"
    textColor: "#202237"
    rounded: "{rounded.sm}"
    height: "36px"
  input-field:
    backgroundColor: "#22183C"
    rounded: "{rounded.md}"
    height: "40px"
---

# Fly.io

Values measured on [fly.io](https://fly.io/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/fly).

## Overview

A light page: #281950 text on #FFFFFF. Mackinac for headlines, Fricolage Grotesque for body text. The home page headline is 52px at weight 500, tracked in to -0.03em. No drop shadow on the home page.

## Colors

- **Primary (#7C3AED):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#281950):** page background and headline text. Contrast 15.6:1.
- **On-surface variant (#373953):** secondary text, 11.2:1 on the surface.
- **Surface container (#F1F2F9):** the second background, for bands and cards.
- **Outline (#E4DEF7):** most common border colour.

## Typography

Headline stack as served: `Mackinac, ui-serif, Georgia, Cambria, Times New Roman, Times, serif`.
Mackinac is Fly.io's own or a licensed typeface. Without a license, use the page's own fallback (ui-serif, Georgia, Cambria) or an open family of similar width.

- **headline-display:** Mackinac 52px, weight 500, line height 1.15, tracking -0.03em.
- **headline-lg:** Mackinac 44px, weight 500, line height 1.08, tracking -0.025em.
- **headline-md:** Mackinac 26px, weight 500, line height 1.25, tracking -0.025em.
- **body-md:** Fricolage Grotesque 14.5px, weight 325, line height 1.63.
- **label-md:** Fricolage Grotesque 14.5px, weight 450.

## Layout

Content is held in a 1200px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 6px, md 8px, lg 24px, full 9999px. The main button uses rounded.sm.

## Motion

Links and buttons change state in 150ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 36px tall, 6px 12px padding, 14.5px label at weight 450.
- **button-secondary:** filled #E1E4EF, 36px tall.
- **input-field:** 40px tall, 1px border in #42385F.

## Do's and Don'ts

- Do set headlines at weight 500, not bold.
- Do tighten large headlines (-0.03em at 52px); leave body text at its default tracking.
- Do keep body text at 14.5px with a 1.63 line height.
- Do keep #7C3AED for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't round buttons past 6px.
- Don't copy the Fly.io logo, illustrations, photos or wording, and don't present your product as made by or linked to Fly.io.

---

Unofficial. Fly.io is a trademark of its owner. These values describe how fly.io rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
