---
version: alpha
name: Cursor
description: "Design tokens observed on the public home page of cursor.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Cursor."
colors:
  primary: "#26251E"
  on-primary: "#F7F7F4"
  surface: "#F7F7F4"
  on-surface: "#26251E"
  surface-container: "#F2F1ED"
  outline: "#F2F1ED"
typography:
  headline-display:
    fontFamily: CursorGothic
    fontSize: "26px"
    fontWeight: 400
    lineHeight: 1.25
    letterSpacing: "-0.012em"
  headline-md:
    fontFamily: CursorGothic
    fontSize: "22px"
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: "-0.005em"
  body-md:
    fontFamily: EB Garamond
    fontSize: "17.3px"
    fontWeight: 400
    lineHeight: 1.35
  label-md:
    fontFamily: CursorGothic
    fontSize: "16px"
    fontWeight: 400
rounded:
  sm: "4px"
  md: "8px"
  lg: "10px"
  full: "9999px"
spacing:
  container: "1300px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    padding: "12px 22px"
    height: "43px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "#E6E5E0"
    textColor: "#26251E"
    rounded: "{rounded.full}"
    height: "43px"
---

# Cursor

Values measured on [cursor.com](https://cursor.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/cursor).

## Overview

A light page: #26251E text on #F7F7F4. CursorGothic for headlines, EB Garamond for body text. The home page headline is 26px at weight 400, tracked in to -0.012em. Some surfaces carry a shadow.

## Colors

- **Primary (#26251E):** fill of the main call-to-action button, label in #F7F7F4.
- **Surface (#F7F7F4) and on-surface (#26251E):** page background and headline text. Contrast 14.3:1.
- **Surface container (#F2F1ED):** the second background, for bands and cards.
- **Outline (#F2F1ED):** most common border colour.

## Typography

Headline stack as served: `CursorGothic, CursorGothic Fallback, system-ui, Helvetica Neue, Helvetica, Arial, sans-ser…`.
CursorGothic is Cursor's own or a licensed typeface. Without a license, use the page's own fallback (system-ui, Helvetica Neue, Helvetica) or an open family of similar width.

- **headline-display:** CursorGothic 26px, weight 400, line height 1.25, tracking -0.012em.
- **headline-md:** CursorGothic 22px, weight 400, line height 1.3, tracking -0.005em.
- **body-md:** EB Garamond 17.3px, weight 400, line height 1.35.
- **label-md:** CursorGothic 16px, weight 400.

## Layout

Content is held in a 1300px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(0, 0, 0, 0.14) 0px 28px 70px 0px, rgba(0, 0, 0, 0.1) 0px 14px 32px 0px, oklab(0.263084 -0.00230259 0.0124794 / 0.1)`.

## Shapes

Radii in use: sm 4px, md 8px, lg 10px, full 9999px. The main button uses rounded.full.

## Motion

Links and buttons change state in 150ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 43px tall, 12px 22px padding, 16px label at weight 400.
- **button-secondary:** filled #E6E5E0, 43px tall.

## Do's and Don'ts

- Do set headlines at weight 400, not bold.
- Do tighten large headlines (-0.012em at 26px); leave body text at its default tracking.
- Do keep body text at 17.3px with a 1.35 line height.
- Do keep #26251E for the main action on each screen.
- Do use fully rounded (pill) buttons.
- Don't copy the Cursor logo, illustrations, photos or wording, and don't present your product as made by or linked to Cursor.

---

Unofficial. Cursor is a trademark of its owner. These values describe how cursor.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
