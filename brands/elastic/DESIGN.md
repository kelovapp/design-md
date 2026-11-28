---
version: alpha
name: Elastic
description: "Design tokens observed on the public home page of elastic.co, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Elastic."
colors:
  primary: "#0B64DD"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#1C1E23"
  on-surface-variant: "#343741"
  outline: "#DCE2EA"
typography:
  headline-display:
    fontFamily: Geist Mono
    fontSize: "64px"
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: "-0.02em"
  headline-lg:
    fontFamily: Geist Mono
    fontSize: "32px"
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: "-0.02em"
  headline-md:
    fontFamily: Geist Mono
    fontSize: "20px"
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: "-0.018em"
  body-md:
    fontFamily: Inter
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1
  label-md:
    fontFamily: MierB
    fontSize: "16px"
    fontWeight: 600
rounded:
  md: "4px"
spacing:
  container: "1280px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "8px 24px"
    height: "44px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#0B64DD"
    rounded: "{rounded.md}"
    height: "44px"
---

# Elastic

Values measured on [elastic.co](https://elastic.co/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/elastic).

## Overview

A light page: #1C1E23 text on #FFFFFF. Geist Mono for headlines, Inter for body text. The home page headline is 64px at weight 500, tracked in to -0.02em. Some surfaces carry a shadow.

## Colors

- **Primary (#0B64DD):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#1C1E23):** page background and headline text. Contrast 16.7:1.
- **On-surface variant (#343741):** secondary text, 11.9:1 on the surface.
- **Outline (#DCE2EA):** most common border colour.

## Typography

Headline stack as served: `Geist Mono, monospace`.

- **headline-display:** Geist Mono 64px, weight 500, line height 1.2, tracking -0.02em.
- **headline-lg:** Geist Mono 32px, weight 500, line height 1.2, tracking -0.02em.
- **headline-md:** Geist Mono 20px, weight 500, line height 1.2, tracking -0.018em.
- **body-md:** Inter 14px, weight 400, line height 1.
- **label-md:** MierB 16px, weight 600.

## Layout

Content is held in a 1280px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(0, 0, 0, 0.13) 0px 4px 20px 0px`.

## Shapes

Radii in use: md 4px. The main button uses rounded.md.

## Motion

Links and buttons change state in 150ms (`ease`).

## Components

- **button-primary:** 44px tall, 8px 24px padding, 16px label at weight 600.
- **button-secondary:** outlined, #0B64DD border, 44px tall.

## Do's and Don'ts

- Do set headlines at weight 500, not bold.
- Do tighten large headlines (-0.02em at 64px); leave body text at its default tracking.
- Do keep body text at 14px with a 1 line height.
- Do keep #0B64DD for the main action on each screen.
- Don't round buttons past 4px.
- Don't copy the Elastic logo, illustrations, photos or wording, and don't present your product as made by or linked to Elastic.

---

Unofficial. Elastic is a trademark of its owner. These values describe how elastic.co rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
