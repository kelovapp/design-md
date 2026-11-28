---
version: alpha
name: Warp
description: "Design tokens observed on the public home page of warp.dev, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Warp."
colors:
  primary: "#EDF872"
  on-primary: "#000000"
  surface: "#FFFFFF"
  on-surface: "#1A1522"
  on-surface-variant: "#838383"
  surface-container: "#FBF9FE"
  outline: "#BABABA"
typography:
  headline-display:
    fontFamily: Azeret Mono
    fontSize: "54px"
    fontWeight: 400
    lineHeight: 1.18
  headline-lg:
    fontFamily: Azeret Mono
    fontSize: "34px"
    fontWeight: 400
    lineHeight: 1.18
  body-md:
    fontFamily: Matter
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.5
  label-md:
    fontFamily: Azeret Mono
    fontSize: "12px"
    fontWeight: 500
rounded:
  sm: "4px"
  md: "6px"
  full: "9999px"
spacing:
  container: "1180px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    padding: "6px 16px"
    height: "31px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#1A1522"
    rounded: "{rounded.full}"
    height: "31px"
---

# Warp

Values measured on [warp.dev](https://warp.dev/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/warp).

## Overview

A light page: #1A1522 text on #FFFFFF. Azeret Mono for headlines, Matter for body text. The home page headline is 54px at weight 400. No drop shadow on the home page.

## Colors

- **Primary (#EDF872):** fill of the main call-to-action button, label in #000000.
- **Surface (#FFFFFF) and on-surface (#1A1522):** page background and headline text. Contrast 17.9:1.
- **On-surface variant (#838383):** secondary text, 3.8:1 on the surface.
- **Surface container (#FBF9FE):** the second background, for bands and cards.
- **Outline (#BABABA):** most common border colour.

## Typography

Headline stack as served: `azeretSemiMono, azeretSemiMono Fallback, Azeret SemiMono, ui-monospace, monospace`.
Azeret Mono is Warp's own or a licensed typeface. Without a license, use the page's own fallback (Azeret SemiMono, ui-monospace, monospace) or an open family of similar width.

- **headline-display:** Azeret Mono 54px, weight 400, line height 1.18.
- **headline-lg:** Azeret Mono 34px, weight 400, line height 1.18.
- **body-md:** Matter 14px, weight 400, line height 1.5.
- **label-md:** Azeret Mono 12px, weight 500.

## Layout

Content is held in a 1180px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 4px, md 6px, full 9999px. The main button uses rounded.full.

## Motion

Links and buttons change state in 300ms (`ease`).

## Components

- **button-primary:** 31px tall, 6px 16px padding, 12px label at weight 500.
- **button-secondary:** outlined, #1A1522 border, 31px tall.

## Do's and Don'ts

- Do set headlines at weight 400, not bold.
- Do keep body text at 14px with a 1.5 line height.
- Do keep #EDF872 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Do use fully rounded (pill) buttons.
- Don't copy the Warp logo, illustrations, photos or wording, and don't present your product as made by or linked to Warp.

---

Unofficial. Warp is a trademark of its owner. These values describe how warp.dev rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
