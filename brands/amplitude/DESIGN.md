---
version: alpha
name: Amplitude
description: "Design tokens observed on the public home page of amplitude.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Amplitude."
colors:
  primary: "#000000"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#000000"
  on-surface-variant: "#333333"
  surface-container: "#F5F7FA"
  outline: "#E2E4E9"
typography:
  headline-display:
    fontFamily: Twemoji Country Flags
    fontSize: "72px"
    fontWeight: 600
    lineHeight: 1
    letterSpacing: "-0.014em"
  headline-md:
    fontFamily: Twemoji Country Flags
    fontSize: "22px"
    fontWeight: 600
    lineHeight: 1.09
    letterSpacing: "-0.023em"
  body-md:
    fontFamily: ibm plex sans
    fontSize: "14.4px"
    fontWeight: 400
    lineHeight: 1.5
  label-md:
    fontFamily: Twemoji Country Flags
    fontSize: "16px"
    fontWeight: 600
rounded:
  sm: "4px"
  md: "6px"
  lg: "8px"
  full: "9999px"
spacing:
  container: "1140px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    padding: "16px"
    height: "40px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#000000"
    rounded: "{rounded.full}"
    height: "48px"
---

# Amplitude

Values measured on [amplitude.com](https://amplitude.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/amplitude).

## Overview

A light page: #000000 text on #FFFFFF. Twemoji Country Flags for headlines, ibm plex sans for body text. The home page headline is 72px at weight 600, tracked in to -0.014em. Some surfaces carry a shadow.

## Colors

- **Primary (#000000):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#000000):** page background and headline text. Contrast 21.0:1.
- **On-surface variant (#333333):** secondary text, 12.6:1 on the surface.
- **Surface container (#F5F7FA):** the second background, for bands and cards.
- **Outline (#E2E4E9):** most common border colour.

## Typography

Headline stack as served: `Twemoji Country Flags, Gellix, Arial, ui-sans-serif, system-ui, sans-serif, Apple Color Em…`.
Twemoji Country Flags is Amplitude's own or a licensed typeface. Without a license, use the page's own fallback (Gellix, Arial, ui-sans-serif) or an open family of similar width.

- **headline-display:** Twemoji Country Flags 72px, weight 600, line height 1, tracking -0.014em.
- **headline-md:** Twemoji Country Flags 22px, weight 600, line height 1.09, tracking -0.023em.
- **body-md:** ibm plex sans 14.4px, weight 400, line height 1.5.
- **label-md:** Twemoji Country Flags 16px, weight 600.

## Layout

Content is held in a 1140px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(0, 0, 0, 0.35) 0px 5px 15px 0px`.

## Shapes

Radii in use: sm 4px, md 6px, lg 8px, full 9999px. The main button uses rounded.full.

## Motion

Links and buttons change state in 300ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 40px tall, 16px padding, 16px label at weight 600.
- **button-secondary:** outlined, #000000 border, 48px tall.

## Do's and Don'ts

- Do set headlines at weight 600.
- Do tighten large headlines (-0.014em at 72px); leave body text at its default tracking.
- Do keep body text at 14.4px with a 1.5 line height.
- Do keep #000000 for the main action on each screen.
- Do use fully rounded (pill) buttons.
- Don't copy the Amplitude logo, illustrations, photos or wording, and don't present your product as made by or linked to Amplitude.

---

Unofficial. Amplitude is a trademark of its owner. These values describe how amplitude.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
