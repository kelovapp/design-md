---
version: alpha
name: Airtable
description: "Design tokens observed on the public home page of airtable.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Airtable."
colors:
  primary: "#181D26"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#333840"
  surface-container: "#F0F6FF"
  outline: "#E0E2E6"
typography:
  headline-display:
    fontFamily: Archivo
    fontSize: "40px"
    fontWeight: 400
    lineHeight: 1.2
  headline-md:
    fontFamily: Archivo
    fontSize: "24px"
    fontWeight: 400
    lineHeight: 1.35
    letterSpacing: "0.005em"
  body-md:
    fontFamily: Archivo
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.35
    letterSpacing: "0.01em"
  label-md:
    fontFamily: Archivo
    fontSize: "16px"
    fontWeight: 500
rounded:
  sm: "12px"
  md: "16px"
  lg: "24px"
  xl: "32px"
spacing:
  container: "1536px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "16px 24px"
    height: "55px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#181D26"
    rounded: "{rounded.sm}"
    height: "55px"
---

# Airtable

Values measured on [airtable.com](https://airtable.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/airtable).

## Overview

A light page: #333840 text on #FFFFFF. One family, Archivo, for headlines and body. The home page headline is 40px at weight 400. Some surfaces carry a shadow.

## Colors

- **Primary (#181D26):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#333840):** page background and headline text. Contrast 11.8:1.
- **Surface container (#F0F6FF):** the second background, for bands and cards.
- **Outline (#E0E2E6):** most common border colour.

## Typography

Headline stack as served: `Archivo, -apple-system, system-ui, Segoe UI, Roboto, Oxygen, Ubuntu, Cantarell, Fira Sans,…`.

- **headline-display:** Archivo 40px, weight 400, line height 1.2.
- **headline-md:** Archivo 24px, weight 400, line height 1.35, tracking 0.005em.
- **body-md:** Archivo 16px, weight 400, line height 1.35, tracking 0.01em.
- **label-md:** Archivo 16px, weight 500.

## Layout

Content is held in a 1536px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(0, 0, 0, 0.32) 0px 0px 1px 0px, rgba(0, 0, 0, 0.08) 0px 0px 2px 0px, rgba(45, 127, 249, 0.28) 0px 1px 3px 0px, rgba`.

## Shapes

Radii in use: sm 12px, md 16px, lg 24px, xl 32px. The main button uses rounded.sm.

## Motion

Links and buttons change state in 150ms (`ease-in`).

## Components

- **button-primary:** 55px tall, 16px 24px padding, 16px label at weight 500.
- **button-secondary:** outlined, #181D26 border, 55px tall.

## Do's and Don'ts

- Do set headlines at weight 400, not bold.
- Do keep body text at 16px with a 1.35 line height.
- Do keep #181D26 for the main action on each screen.
- Don't copy the Airtable logo, illustrations, photos or wording, and don't present your product as made by or linked to Airtable.

---

Unofficial. Airtable is a trademark of its owner. These values describe how airtable.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
