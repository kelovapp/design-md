---
version: alpha
name: Rive
description: "Design tokens observed on the public home page of rive.app, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Rive."
colors:
  primary: "#FFFFFF"
  on-primary: "#000000"
  surface: "#000000"
  on-surface: "#FFFFFF"
  on-surface-variant: "#999999"
  surface-container: "#0E0E0E"
typography:
  headline-display:
    fontFamily: Orbitron
    fontSize: "48px"
    fontWeight: 900
    lineHeight: 1.02
    letterSpacing: "-0.03em"
  headline-lg:
    fontFamily: Orbitron
    fontSize: "24px"
    fontWeight: 700
    lineHeight: 1.4
  body-md:
    fontFamily: Inter
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.5
  label-md:
    fontFamily: PragmataPro VF Variable Regular
    fontSize: "13px"
    fontWeight: 500
rounded:
  sm: "2px"
  md: "4px"
  lg: "10px"
spacing:
  container: "1200px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "12px 18px"
    height: "44px"
    typography: "{typography.label-md}"
---

# Rive

Values measured on [rive.app](https://rive.app/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/rive).

## Overview

A dark page: #FFFFFF text on #000000. Orbitron for headlines, Inter for body text. The home page headline is 48px at weight 900, tracked in to -0.03em. No drop shadow on the home page.

## Colors

- **Primary (#FFFFFF):** fill of the main call-to-action button, label in #000000.
- **Surface (#000000) and on-surface (#FFFFFF):** page background and headline text. Contrast 21.0:1.
- **On-surface variant (#999999):** secondary text, 7.4:1 on the surface.
- **Surface container (#0E0E0E):** the second background, for bands and cards.

## Typography

Headline stack as served: `Orbitron, Orbitron Placeholder, sans-serif`.
Orbitron is Rive's own or a licensed typeface. Without a license, use the page's own fallback (Orbitron Placeholder, sans-serif) or an open family of similar width.

- **headline-display:** Orbitron 48px, weight 900, line height 1.02, tracking -0.03em.
- **headline-lg:** Orbitron 24px, weight 700, line height 1.4.
- **body-md:** Inter 16px, weight 400, line height 1.5.
- **label-md:** PragmataPro VF Variable Regular 13px, weight 500.

## Layout

Content is held in a 1200px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands, not shadows.

## Shapes

Radii in use: sm 2px, md 4px, lg 10px. The main button uses rounded.md.

## Motion

Links and buttons change state in 150ms (`ease`).

## Components

- **button-primary:** 44px tall, 12px 18px padding, 13px label at weight 500.

## Do's and Don'ts

- Do set headlines at weight 900.
- Do tighten large headlines (-0.03em at 48px); leave body text at its default tracking.
- Do keep body text at 16px with a 1.5 line height.
- Do keep #FFFFFF for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't round buttons past 4px.
- Don't copy the Rive logo, illustrations, photos or wording, and don't present your product as made by or linked to Rive.

---

Unofficial. Rive is a trademark of its owner. These values describe how rive.app rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
