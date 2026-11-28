---
version: alpha
name: Intercom
description: "Design tokens observed on the public home page of intercom.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Intercom."
colors:
  primary: "#111111"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#111111"
  surface-container: "#FAF9F6"
  outline: "#D3CEC6"
typography:
  headline-display:
    fontFamily: Saans
    fontSize: "64px"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: "-0.037em"
  headline-lg:
    fontFamily: Saans
    fontSize: "24px"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: "-0.02em"
  headline-md:
    fontFamily: Saans
    fontSize: "20px"
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: "-0.01em"
  body-md:
    fontFamily: Serrif
    fontSize: "16px"
    fontWeight: 300
    lineHeight: 1.4
    letterSpacing: "-0.01em"
  label-md:
    fontFamily: Saans
    fontSize: "14px"
    fontWeight: 400
rounded:
  md: "4px"
spacing:
  container: "1600px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "12px"
    height: "40px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#000000"
    rounded: "{rounded.md}"
    height: "40px"
---

# Intercom

Values measured on [intercom.com](https://intercom.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/intercom).

## Overview

A light page: #111111 text on #FFFFFF. Saans for headlines, Serrif for body text. The home page headline is 64px at weight 400, tracked in to -0.037em. No drop shadow on the home page.

## Colors

- **Primary (#111111):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#111111):** page background and headline text. Contrast 18.9:1.
- **Surface container (#FAF9F6):** the second background, for bands and cards.
- **Outline (#D3CEC6):** most common border colour.

## Typography

Headline stack as served: `Saans, Saans Fallback, Hiragino Kaku Gothic ProN, Hiragino Sans, Yu Gothic UI, Yu Gothic, …`.
Saans is Intercom's own or a licensed typeface. Without a license, use the page's own fallback (Hiragino Kaku Gothic ProN, Hiragino Sans, Yu Gothic UI) or an open family of similar width.

- **headline-display:** Saans 64px, weight 400, line height 1, tracking -0.037em.
- **headline-lg:** Saans 24px, weight 400, line height 1, tracking -0.02em.
- **headline-md:** Saans 20px, weight 400, line height 1.2, tracking -0.01em.
- **body-md:** Serrif 16px, weight 300, line height 1.4, tracking -0.01em.
- **label-md:** Saans 14px, weight 400.

## Layout

Content is held in a 1600px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: md 4px. The main button uses rounded.md.

## Motion

Links and buttons change state in 200ms (`ease-out`).

## Components

- **button-primary:** 40px tall, 12px padding, 14px label at weight 400.
- **button-secondary:** outlined, #000000 border, 40px tall.

## Do's and Don'ts

- Do set headlines at weight 400, not bold.
- Do tighten large headlines (-0.037em at 64px).
- Do keep body text at 16px with a 1.4 line height.
- Do keep #111111 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't round buttons past 4px.
- Don't copy the Intercom logo, illustrations, photos or wording, and don't present your product as made by or linked to Intercom.

---

Unofficial. Intercom is a trademark of its owner. These values describe how intercom.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
