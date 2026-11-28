---
version: alpha
name: Dropbox
description: "Design tokens observed on the public home page of dropbox.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Dropbox."
colors:
  primary: "#0061FE"
  on-primary: "#F7F5F2"
  surface: "#FFFFFF"
  on-surface: "#1E1919"
  surface-container: "#F7F5F2"
  outline: "#F7F5F2"
typography:
  headline-display:
    fontFamily: Sharp Grotesk
    fontSize: "40px"
    fontWeight: 500
    lineHeight: 1.2
  headline-lg:
    fontFamily: Atlas Grotesk Web
    fontSize: "20px"
    fontWeight: 500
    lineHeight: 1.2
  body-lg:
    fontFamily: Atlas Grotesk Web
    fontSize: "20px"
    fontWeight: 400
    lineHeight: 1.5
  label-md:
    fontFamily: Times
    fontSize: "16px"
    fontWeight: 400
rounded:
  sm: "12px"
  md: "16px"
spacing:
  container: "1344px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "12px"
    height: "40px"
    typography: "{typography.label-md}"
---

# Dropbox

Values measured on [dropbox.com](https://dropbox.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/dropbox).

## Overview

A light page: #1E1919 text on #FFFFFF. Sharp Grotesk for headlines, Atlas Grotesk Web for body text. The home page headline is 40px at weight 500. Some surfaces carry a shadow.

## Colors

- **Primary (#0061FE):** fill of the main call-to-action button, label in #F7F5F2.
- **Surface (#FFFFFF) and on-surface (#1E1919):** page background and headline text. Contrast 17.4:1.
- **Surface container (#F7F5F2):** the second background, for bands and cards.
- **Outline (#F7F5F2):** most common border colour.

## Typography

Headline stack as served: `Sharp Grotesk, SharpGrotesk, Sharp Grotesk KR, Sharp Grotesk Thai, Atlas Grotesk Web, Atla…`.
Sharp Grotesk is Dropbox's own or a licensed typeface. Without a license, use the page's own fallback (SharpGrotesk, Sharp Grotesk KR, Sharp Grotesk Thai) or an open family of similar width.

- **headline-display:** Sharp Grotesk 40px, weight 500, line height 1.2.
- **headline-lg:** Atlas Grotesk Web 20px, weight 500, line height 1.2.
- **body-lg:** Atlas Grotesk Web 20px, weight 400, line height 1.5.
- **label-md:** Times 16px, weight 400.

## Layout

Content is held in a 1344px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(0, 0, 0, 0.1) 0px 16px 32px 0px`.

## Shapes

Radii in use: sm 12px, md 16px. The main button uses rounded.sm.

## Motion

Links and buttons change state in 100ms (`cubic-bezier(0.4, 0, 0.6, 1)`).

## Components

- **button-primary:** 40px tall, 12px padding, 16px label at weight 400.

## Do's and Don'ts

- Do set headlines at weight 500, not bold.
- Do set the paragraph under the headline larger than body text: 20px, line height 1.5.
- Do keep #0061FE for the main action on each screen.
- Don't copy the Dropbox logo, illustrations, photos or wording, and don't present your product as made by or linked to Dropbox.

---

Unofficial. Dropbox is a trademark of its owner. These values describe how dropbox.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
