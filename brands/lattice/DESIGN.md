---
version: alpha
name: Lattice
description: "Design tokens observed on the public home page of lattice.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Lattice."
colors:
  primary: "#027653"
  on-primary: "#C4F7CA"
  surface: "#FFFFFF"
  on-surface: "#1A1F2E"
  on-surface-variant: "#50565D"
  surface-container: "#E2F5FE"
typography:
  headline-display:
    fontFamily: Matter
    fontSize: "72.2px"
    fontWeight: 500
    lineHeight: 0.9
    letterSpacing: "-0.024em"
  headline-lg:
    fontFamily: Matter
    fontSize: "46.9px"
    fontWeight: 500
    lineHeight: 0.9
    letterSpacing: "-0.024em"
  headline-md:
    fontFamily: Matter
    fontSize: "21.7px"
    fontWeight: 500
    lineHeight: 1.1
    letterSpacing: "-0.024em"
  body-lg:
    fontFamily: Matter
    fontSize: "21.7px"
    fontWeight: 400
    lineHeight: 1.3
  label-md:
    fontFamily: Matter
    fontSize: "14.4px"
    fontWeight: 500
rounded:
  sm: "13px"
  md: "14px"
  lg: "22px"
  xl: "29px"
  full: "9999px"
spacing:
  container: "1299px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "12px"
    padding: "10px 17px"
    height: "38px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "#C4F7CA"
    textColor: "#027653"
    rounded: "{rounded.sm}"
    height: "45px"
---

# Lattice

Values measured on [lattice.com](https://lattice.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/lattice).

## Overview

A light page: #1A1F2E text on #FFFFFF. One family, Matter, for headlines and body. The home page headline is 72.2px at weight 500, tracked in to -0.024em. Some surfaces carry a shadow.

## Colors

- **Primary (#027653):** fill of the main call-to-action button, label in #C4F7CA.
- **Surface (#FFFFFF) and on-surface (#1A1F2E):** page background and headline text. Contrast 16.4:1.
- **On-surface variant (#50565D):** secondary text, 7.4:1 on the surface.
- **Surface container (#E2F5FE):** the second background, for bands and cards.

## Typography

Headline stack as served: `Matter, sans-serif`.
Matter is Lattice's own or a licensed typeface. Without a license, use the page's own fallback (sans-serif) or an open family of similar width.

- **headline-display:** Matter 72.2px, weight 500, line height 0.9, tracking -0.024em.
- **headline-lg:** Matter 46.9px, weight 500, line height 0.9, tracking -0.024em.
- **headline-md:** Matter 21.7px, weight 500, line height 1.1, tracking -0.024em.
- **body-lg:** Matter 21.7px, weight 400, line height 1.3.
- **label-md:** Matter 14.4px, weight 500.

## Layout

Content is held in a 1299px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(0, 0, 0, 0) 0px 64px 64px -32px, rgba(0, 0, 0, 0) 0px 32px 32px -16px, rgba(0, 0, 0, 0) 0px 16px 16px -8px, color(s`.

## Shapes

Radii in use: sm 13px, md 14px, lg 22px, xl 29px, full 9999px. The main button uses 12px.

## Motion

Links and buttons change state in 300ms (`cubic-bezier(0.165, 0.84, 0.44, 1)`).

## Components

- **button-primary:** 38px tall, 10px 17px padding, 14.4384px label at weight 500.
- **button-secondary:** filled #C4F7CA, 45px tall.

## Do's and Don'ts

- Do set headlines at weight 500, not bold.
- Do tighten large headlines (-0.024em at 72.2px); leave body text at its default tracking.
- Do set the paragraph under the headline larger than body text: 21.7px, line height 1.3.
- Do keep #027653 for the main action on each screen.
- Don't copy the Lattice logo, illustrations, photos or wording, and don't present your product as made by or linked to Lattice.

---

Unofficial. Lattice is a trademark of its owner. These values describe how lattice.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
