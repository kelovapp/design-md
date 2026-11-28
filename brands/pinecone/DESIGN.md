---
version: alpha
name: Pinecone
description: "Design tokens observed on the public home page of pinecone.io, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Pinecone."
colors:
  primary: "#1C17FF"
  on-primary: "#FFFFFF"
  surface: "#FBFBFC"
  on-surface: "#1C1917"
  on-surface-variant: "#57534E"
  surface-container: "#FFFFFF"
  outline: "#E7E5E4"
typography:
  headline-display:
    fontFamily: GT Planar
    fontSize: "44px"
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: "-0.02em"
  headline-lg:
    fontFamily: GT Planar
    fontSize: "32px"
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: "-0.019em"
  headline-md:
    fontFamily: GT Planar
    fontSize: "20px"
    fontWeight: 700
    lineHeight: 1.4
  body-md:
    fontFamily: Helvetica
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.25
  label-md:
    fontFamily: Helvetica
    fontSize: "16px"
    fontWeight: 700
rounded:
  md: "4px"
spacing:
  container: "1184px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "8px 12px"
    height: "34px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#1C1917"
    rounded: "0px"
    height: "39px"
  input-field:
    backgroundColor: "#FBFBFC"
    rounded: "0px"
    height: "46px"
---

# Pinecone

Values measured on [pinecone.io](https://pinecone.io/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/pinecone).

## Overview

A light page: #1C1917 text on #FBFBFC. GT Planar for headlines, Helvetica for body text. The home page headline is 44px at weight 700, tracked in to -0.02em. Some surfaces carry a shadow.

## Colors

- **Primary (#1C17FF):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FBFBFC) and on-surface (#1C1917):** page background and headline text. Contrast 16.9:1.
- **On-surface variant (#57534E):** secondary text, 7.4:1 on the surface.
- **Surface container (#FFFFFF):** the second background, for bands and cards.
- **Outline (#E7E5E4):** most common border colour.

## Typography

Headline stack as served: `gtPlanar, gtPlanar Fallback`.
GT Planar is Pinecone's own or a licensed typeface. Without a license, use the page's own fallback or an open family of similar width.

- **headline-display:** GT Planar 44px, weight 700, line height 1.1, tracking -0.02em.
- **headline-lg:** GT Planar 32px, weight 700, line height 1.2, tracking -0.019em.
- **headline-md:** GT Planar 20px, weight 700, line height 1.4.
- **body-md:** Helvetica 16px, weight 400, line height 1.25.
- **label-md:** Helvetica 16px, weight 700.

## Layout

Content is held in a 1184px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(0, 0, 0, 0.1) 0px 8px 32px 0px, rgba(0, 0, 0, 0.06) 0px 2px 8px 0px`.

## Shapes

Radii in use: md 4px. The main button uses rounded.md.

## Motion

Links and buttons change state in 150ms (`ease-out`).

## Components

- **button-primary:** 34px tall, 8px 12px padding, 16px label at weight 700.
- **button-secondary:** outlined, #E7E5E4 border, 39px tall.
- **input-field:** 46px tall, 1px border in #E7E5E4.

## Do's and Don'ts

- Do set headlines at weight 700.
- Do tighten large headlines (-0.02em at 44px); leave body text at its default tracking.
- Do keep body text at 16px with a 1.25 line height.
- Do keep #1C17FF for the main action on each screen.
- Don't round buttons past 4px.
- Don't copy the Pinecone logo, illustrations, photos or wording, and don't present your product as made by or linked to Pinecone.

---

Unofficial. Pinecone is a trademark of its owner. These values describe how pinecone.io rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
