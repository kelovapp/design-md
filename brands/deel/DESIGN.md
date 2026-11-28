---
version: alpha
name: Deel
description: "Design tokens observed on the public home page of deel.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Deel."
colors:
  primary: "#201148"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#1B1B1B"
  surface-container: "#FFFBF4"
typography:
  headline-display:
    fontFamily: Bagoss Condensed
    fontSize: "60px"
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: "-0.003em"
  headline-lg:
    fontFamily: Bagoss Condensed
    fontSize: "44px"
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: "-0.005em"
  headline-md:
    fontFamily: Bagoss Condensed
    fontSize: "24px"
    fontWeight: 500
    lineHeight: 1.15
  body-sm:
    fontFamily: Inter
    fontSize: "12px"
    fontWeight: 700
    lineHeight: 1.7
    letterSpacing: "0.06em"
  label-md:
    fontFamily: BagossStandardVF
    fontSize: "16px"
    fontWeight: 500
rounded:
  sm: "12px"
  md: "16px"
  lg: "24px"
  xl: "200px"
  full: "9999px"
spacing:
  container: "1440px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.xl}"
    padding: "12px 16px"
    height: "51px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "#1B1B1B"
    textColor: "#FFFFFF"
    rounded: "{rounded.xl}"
    height: "40px"
  input-field:
    backgroundColor: "#FFFFFF"
    rounded: "{rounded.xl}"
    height: "60px"
---

# Deel

Values measured on [deel.com](https://deel.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/deel).

## Overview

A light page: #1B1B1B text on #FFFFFF. Bagoss Condensed for headlines, Inter for body text. The home page headline is 60px at weight 500, tracked in to -0.003em. No drop shadow on the home page.

## Colors

- **Primary (#201148):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#1B1B1B):** page background and headline text. Contrast 17.2:1.
- **Surface container (#FFFBF4):** the second background, for bands and cards.

## Typography

Headline stack as served: `BagossCondensedFont, BagossCondensedFont Fallback, Arial, Helvetica, sans-serif`.
Bagoss Condensed is Deel's own or a licensed typeface. Without a license, use the page's own fallback (Arial, Helvetica, sans-serif) or an open family of similar width.

- **headline-display:** Bagoss Condensed 60px, weight 500, line height 1.05, tracking -0.003em.
- **headline-lg:** Bagoss Condensed 44px, weight 500, line height 1.05, tracking -0.005em.
- **headline-md:** Bagoss Condensed 24px, weight 500, line height 1.15.
- **body-sm:** Inter 12px, weight 700, line height 1.7, tracking 0.06em.
- **label-md:** BagossStandardVF 16px, weight 500.

## Layout

Content is held in a 1440px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands, not shadows.

## Shapes

Radii in use: sm 12px, md 16px, lg 24px, xl 200px, full 9999px. The main button uses rounded.xl.

## Motion

Links and buttons change state in 100ms (`ease-in-out`).

## Components

- **button-primary:** 51px tall, 12px 16px padding, 16px label at weight 500.
- **button-secondary:** filled #1B1B1B, 40px tall.
- **input-field:** 60px tall, 2px border.

## Do's and Don'ts

- Do set headlines at weight 500, not bold.
- Do tighten large headlines (-0.003em at 60px).
- Do keep #201148 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't copy the Deel logo, illustrations, photos or wording, and don't present your product as made by or linked to Deel.

---

Unofficial. Deel is a trademark of its owner. These values describe how deel.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
