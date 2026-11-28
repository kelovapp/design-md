---
version: alpha
name: Proton
description: "Design tokens observed on the public home page of proton.me, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Proton."
colors:
  primary: "#6D4AFF"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#372580"
typography:
  headline-display:
    fontFamily: Proton Serif
    fontSize: "60px"
    fontWeight: 400
    lineHeight: 1.06
    letterSpacing: "-0.04em"
  headline-lg:
    fontFamily: Proton Serif
    fontSize: "36px"
    fontWeight: 400
    lineHeight: 1.16
    letterSpacing: "-0.04em"
  body-md:
    fontFamily: ProtonSans
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.63
  label-md:
    fontFamily: ProtonSans
    fontSize: "14px"
    fontWeight: 600
rounded:
  md: "6px"
  full: "9999px"
spacing:
  container: "1280px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    padding: "4px 12px"
    height: "30px"
    typography: "{typography.label-md}"
---

# Proton

Values measured on [proton.me](https://proton.me/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/proton).

## Overview

A light page: #372580 text on #FFFFFF. Proton Serif for headlines, ProtonSans for body text. The home page headline is 60px at weight 400, tracked in to -0.04em. No drop shadow on the home page.

## Colors

- **Primary (#6D4AFF):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#372580):** page background and headline text. Contrast 12.1:1.

## Typography

Headline stack as served: `ProtonSerif, ProtonSerifFallback, ProtonScript, ui-serif, Georgia, Cambria, Times New Roma…`.
Proton Serif is Proton's own or a licensed typeface. Without a license, use the page's own fallback (ProtonScript, ui-serif, Georgia) or an open family of similar width.

- **headline-display:** Proton Serif 60px, weight 400, line height 1.06, tracking -0.04em.
- **headline-lg:** Proton Serif 36px, weight 400, line height 1.16, tracking -0.04em.
- **body-md:** ProtonSans 16px, weight 400, line height 1.63.
- **label-md:** ProtonSans 14px, weight 600.

## Layout

Content is held in a 1280px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands, not shadows.

## Shapes

Radii in use: md 6px, full 9999px. The main button uses rounded.full.

## Motion

Links and buttons change state in 150ms (`ease-out`).

## Components

- **button-primary:** 30px tall, 4px 12px padding, 14px label at weight 600.

## Do's and Don'ts

- Do set headlines at weight 400, not bold.
- Do tighten large headlines (-0.04em at 60px); leave body text at its default tracking.
- Do keep body text at 16px with a 1.63 line height.
- Do keep #6D4AFF for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Do use fully rounded (pill) buttons.
- Don't copy the Proton logo, illustrations, photos or wording, and don't present your product as made by or linked to Proton.

---

Unofficial. Proton is a trademark of its owner. These values describe how proton.me rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
