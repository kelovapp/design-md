---
version: alpha
name: Railway
description: "Design tokens observed on the public home page of railway.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Railway."
colors:
  primary: "#59497A"
  on-primary: "#FFFFFF"
  surface: "#13111C"
  on-surface: "#FFFFFF"
  on-surface-variant: "#DCDCE0"
  outline: "#33323E"
typography:
  headline-display:
    fontFamily: IBM Plex Serif
    fontSize: "54px"
    fontWeight: 500
    lineHeight: 1.12
    letterSpacing: "-0.036em"
  headline-lg:
    fontFamily: IBM Plex Serif
    fontSize: "36px"
    fontWeight: 400
    lineHeight: 1.33
    letterSpacing: "-0.02em"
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
  sm: "4px"
  md: "8px"
  lg: "16px"
spacing:
  container: "1160px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "8px 12px"
    height: "34px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "#291839"
    textColor: "#F7F7F8"
    rounded: "{rounded.md}"
    height: "32px"
---

# Railway

Values measured on [railway.com](https://railway.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/railway).

## Overview

A dark page: #FFFFFF text on #13111C. IBM Plex Serif for headlines, Helvetica for body text. The home page headline is 54px at weight 500, tracked in to -0.036em. Some surfaces carry a shadow.

## Colors

- **Primary (#59497A):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#13111C) and on-surface (#FFFFFF):** page background and headline text. Contrast 18.7:1.
- **On-surface variant (#DCDCE0):** secondary text, 13.7:1 on the surface.
- **Outline (#33323E):** most common border colour.

## Typography

Headline stack as served: `IBM Plex Serif, Georgia, Cambria, Times New Roman, serif, ui-serif, Georgia, Cambria, Time…`.
IBM Plex Serif is Railway's own or a licensed typeface. Without a license, use the page's own fallback (Georgia, Cambria, Times New Roman) or an open family of similar width.

- **headline-display:** IBM Plex Serif 54px, weight 500, line height 1.12, tracking -0.036em.
- **headline-lg:** IBM Plex Serif 36px, weight 400, line height 1.33, tracking -0.02em.
- **body-md:** Helvetica 16px, weight 400, line height 1.25.
- **label-md:** Helvetica 16px, weight 700.

## Layout

Content is held in a 1160px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(65, 78, 166, 0.1) 0px -12px 127px 0px, rgba(65, 78, 166, 0.07) 0px -4.38px 46.357px 0px, rgba(65, 78, 166, 0.06) 0p`.

## Shapes

Radii in use: sm 4px, md 8px, lg 16px. The main button uses rounded.sm.

## Motion

Links and buttons change state in 200ms (`ease-out`).

## Components

- **button-primary:** 34px tall, 8px 12px padding, 16px label at weight 700.
- **button-secondary:** filled #291839, 32px tall.

## Do's and Don'ts

- Do set headlines at weight 500, not bold.
- Do tighten large headlines (-0.036em at 54px); leave body text at its default tracking.
- Do keep body text at 16px with a 1.25 line height.
- Do keep #59497A for the main action on each screen.
- Don't round buttons past 4px.
- Don't copy the Railway logo, illustrations, photos or wording, and don't present your product as made by or linked to Railway.

---

Unofficial. Railway is a trademark of its owner. These values describe how railway.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
