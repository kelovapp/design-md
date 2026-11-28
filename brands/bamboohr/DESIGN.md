---
version: alpha
name: BambooHR
description: "Design tokens observed on the public home page of bamboohr.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with BambooHR."
colors:
  primary: "#73C41D"
  on-primary: "#38312F"
  surface: "#FFFFFF"
  on-surface: "#38312F"
  on-surface-variant: "#58524F"
  outline: "#C6C2BF"
typography:
  headline-display:
    fontFamily: Fields
    fontSize: "56px"
    fontWeight: 700
    lineHeight: 1.14
  headline-lg:
    fontFamily: Fields
    fontSize: "36px"
    fontWeight: 700
    lineHeight: 1.28
  headline-md:
    fontFamily: Fields
    fontSize: "32px"
    fontWeight: 700
    lineHeight: 1.44
  body-md:
    fontFamily: Inter
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.5
  label-md:
    fontFamily: Inter
    fontSize: "16px"
    fontWeight: 700
rounded:
  sm: "8px"
  md: "16px"
  lg: "24px"
  xl: "100px"
spacing:
  container: "1468px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.xl}"
    padding: "18px 40px"
    height: "56px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#2E7918"
    rounded: "{rounded.xl}"
    height: "38px"
---

# BambooHR

Values measured on [bamboohr.com](https://bamboohr.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/bamboohr).

## Overview

A light page: #38312F text on #FFFFFF. Fields for headlines, Inter for body text. The home page headline is 56px at weight 700. Some surfaces carry a shadow.

## Colors

- **Primary (#73C41D):** fill of the main call-to-action button, label in #38312F.
- **Surface (#FFFFFF) and on-surface (#38312F):** page background and headline text. Contrast 12.7:1.
- **On-surface variant (#58524F):** secondary text, 7.7:1 on the surface.
- **Outline (#C6C2BF):** most common border colour.

## Typography

Headline stack as served: `Fields, Lato, fields-fallback, georgia`.
Fields is BambooHR's own or a licensed typeface. Without a license, use the page's own fallback (Lato, georgia) or an open family of similar width.

- **headline-display:** Fields 56px, weight 700, line height 1.14.
- **headline-lg:** Fields 36px, weight 700, line height 1.28.
- **headline-md:** Fields 32px, weight 700, line height 1.44.
- **body-md:** Inter 16px, weight 400, line height 1.5.
- **label-md:** Inter 16px, weight 700.

## Layout

Content is held in a 1468px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(0, 0, 0, 0.12) 0px 4px 20px 0px`.

## Shapes

Radii in use: sm 8px, md 16px, lg 24px, xl 100px. The main button uses rounded.xl.

## Motion

Links and buttons change state in 200ms (`ease-in-out`).

## Components

- **button-primary:** 56px tall, 18px 40px padding, 16px label at weight 700.
- **button-secondary:** outlined, #2E7918 border, 38px tall.

## Do's and Don'ts

- Do set headlines at weight 700.
- Do keep body text at 16px with a 1.5 line height.
- Do keep #73C41D for the main action on each screen.
- Don't copy the BambooHR logo, illustrations, photos or wording, and don't present your product as made by or linked to BambooHR.

---

Unofficial. BambooHR is a trademark of its owner. These values describe how bamboohr.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
