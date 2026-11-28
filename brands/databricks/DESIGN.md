---
version: alpha
name: Databricks
description: "Design tokens observed on the public home page of databricks.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Databricks."
colors:
  primary: "#EB1600"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#1B3139"
  surface-container: "#EEEDE9"
typography:
  headline-display:
    fontFamily: DM Sans
    fontSize: "56px"
    fontWeight: 500
    lineHeight: 1.21
  headline-lg:
    fontFamily: DM Sans
    fontSize: "40px"
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: "-0.01em"
  headline-md:
    fontFamily: DM Sans
    fontSize: "32px"
    fontWeight: 500
    lineHeight: 1.25
  body-lg:
    fontFamily: DM Sans
    fontSize: "24px"
    fontWeight: 400
    lineHeight: 1.33
  label-md:
    fontFamily: DM Sans
    fontSize: "16px"
    fontWeight: 500
rounded:
  md: "20px"
spacing:
  container: "1312px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "0px"
    padding: "12px 12px"
    height: "40px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "#1B3139"
    textColor: "#FFFFFF"
    rounded: "0px"
    height: "40px"
---

# Databricks

Values measured on [databricks.com](https://databricks.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/databricks).

## Overview

A light page: #1B3139 text on #FFFFFF. One family, DM Sans, for headlines and body. The home page headline is 56px at weight 500. No drop shadow on the home page.

## Colors

- **Primary (#EB1600):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#1B3139):** page background and headline text. Contrast 13.6:1.
- **Surface container (#EEEDE9):** the second background, for bands and cards.

## Typography

Headline stack as served: `DM Sans, sans-serif`.

- **headline-display:** DM Sans 56px, weight 500, line height 1.21.
- **headline-lg:** DM Sans 40px, weight 500, line height 1.2, tracking -0.01em.
- **headline-md:** DM Sans 32px, weight 500, line height 1.25.
- **body-lg:** DM Sans 24px, weight 400, line height 1.33.
- **label-md:** DM Sans 16px, weight 500.

## Layout

Content is held in a 1312px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands, not shadows.

## Shapes

Radii in use: md 20px. The main button uses square corners.

## Motion

Links and buttons change state in 200ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 40px tall, 12px 12px padding, 16px label at weight 500.
- **button-secondary:** filled #1B3139, 40px tall.

## Do's and Don'ts

- Do set headlines at weight 500, not bold.
- Do set the paragraph under the headline larger than body text: 24px, line height 1.33.
- Do keep #EB1600 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Do keep buttons square-cornered.
- Don't copy the Databricks logo, illustrations, photos or wording, and don't present your product as made by or linked to Databricks.

---

Unofficial. Databricks is a trademark of its owner. These values describe how databricks.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
