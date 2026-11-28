---
version: alpha
name: HubSpot
description: "Design tokens observed on the public home page of hubspot.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with HubSpot."
colors:
  primary: "#1F1F1F"
  on-primary: "#FFFFFF"
  surface: "#FCFCFA"
  on-surface: "#1F1F1F"
  surface-container: "#FFFFFF"
  outline: "#F8F5EE"
typography:
  headline-display:
    fontFamily: HubSpot Serif
    fontSize: "65px"
    fontWeight: 300
    lineHeight: 1.2
  headline-lg:
    fontFamily: HubSpot Serif
    fontSize: "28px"
    fontWeight: 300
    lineHeight: 1.1
  body-lg:
    fontFamily: HubSpot Sans
    fontSize: "18px"
    fontWeight: 300
    lineHeight: 1.78
  label-md:
    fontFamily: HubSpot Sans
    fontSize: "14px"
    fontWeight: 500
rounded:
  sm: "4px"
  md: "8px"
  lg: "16px"
  full: "9999px"
spacing:
  container: "1220px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "8px 16px"
    height: "42px"
    typography: "{typography.label-md}"
---

# HubSpot

Values measured on [hubspot.com](https://hubspot.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/hubspot).

## Overview

A light page: #1F1F1F text on #FCFCFA. HubSpot Serif for headlines, HubSpot Sans for body text. The home page headline is 65px at weight 300. Some surfaces carry a shadow.

## Colors

- **Primary (#1F1F1F):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FCFCFA) and on-surface (#1F1F1F):** page background and headline text. Contrast 16.0:1.
- **Surface container (#FFFFFF):** the second background, for bands and cards.
- **Outline (#F8F5EE):** most common border colour.

## Typography

Headline stack as served: `HubSpot Serif, serif`.
HubSpot Serif is HubSpot's own or a licensed typeface. Without a license, use the page's own fallback (serif) or an open family of similar width.

- **headline-display:** HubSpot Serif 65px, weight 300, line height 1.2.
- **headline-lg:** HubSpot Serif 28px, weight 300, line height 1.1.
- **body-lg:** HubSpot Sans 18px, weight 300, line height 1.78.
- **label-md:** HubSpot Sans 14px, weight 500.

## Layout

Content is held in a 1220px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(33, 51, 67, 0.12) 0px 2px 4px 0px`.

## Shapes

Radii in use: sm 4px, md 8px, lg 16px, full 9999px. The main button uses rounded.md.

## Motion

Links and buttons change state in 300ms (`ease-in-out`).

## Components

- **button-primary:** 42px tall, 8px 16px padding, 14px label at weight 500.

## Do's and Don'ts

- Do set headlines at weight 300, not bold.
- Do set the paragraph under the headline larger than body text: 18px, line height 1.78.
- Do keep #1F1F1F for the main action on each screen.
- Don't round buttons past 8px.
- Don't copy the HubSpot logo, illustrations, photos or wording, and don't present your product as made by or linked to HubSpot.

---

Unofficial. HubSpot is a trademark of its owner. These values describe how hubspot.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
