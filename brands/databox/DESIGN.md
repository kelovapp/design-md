---
version: alpha
name: Databox
description: "Design tokens observed on the public home page of databox.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Databox."
colors:
  primary: "#212123"
  on-primary: "#FAFAFC"
  surface: "#FAFAF9"
  on-surface: "#2B2C2F"
  on-surface-variant: "#757677"
  outline: "#EEEEF0"
typography:
  headline-display:
    fontFamily: IBM Plex Serif
    fontSize: "56px"
    fontWeight: 500
    lineHeight: 1.14
    letterSpacing: "-0.018em"
  headline-lg:
    fontFamily: IBM Plex Serif
    fontSize: "44px"
    fontWeight: 500
    lineHeight: 1.09
    letterSpacing: "-0.011em"
  body-lg:
    fontFamily: Geist
    fontSize: "20px"
    fontWeight: 400
    lineHeight: 1.4
  label-md:
    fontFamily: Geist
    fontSize: "14px"
    fontWeight: 500
rounded:
  sm: "8px"
  md: "12px"
  lg: "16px"
  xl: "20px"
  full: "9999px"
spacing:
  container: "1280px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "8px 12px"
    height: "36px"
    typography: "{typography.label-md}"
---

# Databox

Values measured on [databox.com](https://databox.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/databox).

## Overview

A light page: #2B2C2F text on #FAFAF9. IBM Plex Serif for headlines, Geist for body text. The home page headline is 56px at weight 500, tracked in to -0.018em. No drop shadow on the home page.

## Colors

- **Primary (#212123):** fill of the main call-to-action button, label in #FAFAFC.
- **Surface (#FAFAF9) and on-surface (#2B2C2F):** page background and headline text. Contrast 13.4:1.
- **On-surface variant (#757677):** secondary text, 4.4:1 on the surface.
- **Outline (#EEEEF0):** most common border colour.

## Typography

Headline stack as served: `IBM Plex Serif, IBM Plex Serif Fallback, ui-serif, Georgia, serif`.
IBM Plex Serif is Databox's own or a licensed typeface. Without a license, use the page's own fallback (ui-serif, Georgia, serif) or an open family of similar width.

- **headline-display:** IBM Plex Serif 56px, weight 500, line height 1.14, tracking -0.018em.
- **headline-lg:** IBM Plex Serif 44px, weight 500, line height 1.09, tracking -0.011em.
- **body-lg:** Geist 20px, weight 400, line height 1.4.
- **label-md:** Geist 14px, weight 500.

## Layout

Content is held in a 1280px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 8px, md 12px, lg 16px, xl 20px, full 9999px. The main button uses rounded.sm.

## Motion

Links and buttons change state in 150ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 36px tall, 8px 12px padding, 14px label at weight 500.

## Do's and Don'ts

- Do set headlines at weight 500, not bold.
- Do tighten large headlines (-0.018em at 56px); leave body text at its default tracking.
- Do set the paragraph under the headline larger than body text: 20px, line height 1.4.
- Do keep #212123 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't round buttons past 8px.
- Don't copy the Databox logo, illustrations, photos or wording, and don't present your product as made by or linked to Databox.

---

Unofficial. Databox is a trademark of its owner. These values describe how databox.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
