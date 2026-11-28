---
version: alpha
name: Trello
description: "Design tokens observed on the public home page of trello.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Trello."
colors:
  primary: "#0065FF"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#091E42"
  surface-container: "#F4F5F7"
  outline: "#DFE1E6"
typography:
  headline-display:
    fontFamily: Charlie Display
    fontSize: "48px"
    fontWeight: 500
    lineHeight: 1.25
  headline-lg:
    fontFamily: Charlie Display
    fontSize: "36px"
    fontWeight: 500
    lineHeight: 1.33
  body-md:
    fontFamily: Charlie Text
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.5
  label-md:
    fontFamily: Charlie Text
    fontSize: "19.2px"
    fontWeight: 400
rounded:
  sm: "5px"
  md: "8px"
spacing:
  container: "1140px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "0px"
    padding: "8px 24px"
    height: "60px"
    typography: "{typography.label-md}"
  input-field:
    backgroundColor: "#FFFFFF"
    rounded: "{rounded.sm}"
    height: "50px"
---

# Trello

Values measured on [trello.com](https://trello.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/trello).

## Overview

A light page: #091E42 text on #FFFFFF. Charlie Display for headlines, Charlie Text for body text. The home page headline is 48px at weight 500. Some surfaces carry a shadow.

## Colors

- **Primary (#0065FF):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#091E42):** page background and headline text. Contrast 16.5:1.
- **Surface container (#F4F5F7):** the second background, for bands and cards.
- **Outline (#DFE1E6):** most common border colour.

## Typography

Headline stack as served: `Charlie Display, sans-serif`.
Charlie Display is Trello's own or a licensed typeface. Without a license, use the page's own fallback (sans-serif) or an open family of similar width.

- **headline-display:** Charlie Display 48px, weight 500, line height 1.25.
- **headline-lg:** Charlie Display 36px, weight 500, line height 1.33.
- **body-md:** Charlie Text 16px, weight 400, line height 1.5.
- **label-md:** Charlie Text 19.2px, weight 400.

## Layout

Content is held in a 1140px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(9, 30, 66, 0.15) 0px 8px 16px 0px`.

## Shapes

Radii in use: sm 5px, md 8px. The main button uses square corners.

## Motion

Links and buttons change state in 250ms (`ease-out`).

## Components

- **button-primary:** 60px tall, 8px 24px padding, 19.2px label at weight 400.
- **input-field:** 50px tall, 1px border in #DFE1E6.

## Do's and Don'ts

- Do set headlines at weight 500, not bold.
- Do keep body text at 16px with a 1.5 line height.
- Do keep #0065FF for the main action on each screen.
- Do keep buttons square-cornered.
- Don't copy the Trello logo, illustrations, photos or wording, and don't present your product as made by or linked to Trello.

---

Unofficial. Trello is a trademark of its owner. These values describe how trello.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
