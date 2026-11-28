---
version: alpha
name: Vercel
description: "Design tokens observed on the public home page of vercel.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Vercel."
colors:
  primary: "#171717"
  on-primary: "#FFFFFF"
  surface: "#FAFAFA"
  on-surface: "#171717"
  on-surface-variant: "#4D4D4D"
  surface-container: "#FFFFFF"
typography:
  headline-display:
    fontFamily: Geist
    fontSize: "64px"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: "-0.06em"
  headline-lg:
    fontFamily: Geist
    fontSize: "56px"
    fontWeight: 450
    lineHeight: 1
    letterSpacing: "-0.06em"
  body-lg:
    fontFamily: Geist
    fontSize: "24px"
    fontWeight: 450
    lineHeight: 1.33
    letterSpacing: "-0.04em"
  label-md:
    fontFamily: Geist
    fontSize: "14px"
    fontWeight: 500
rounded:
  sm: "6px"
  md: "8px"
  lg: "20px"
  full: "9999px"
spacing:
  container: "1448px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "6px"
    height: "32px"
    typography: "{typography.label-md}"
---

# Vercel

Values measured on [vercel.com](https://vercel.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/vercel).

## Overview

A light page: #171717 text on #FAFAFA. One family, Geist, for headlines and body. The home page headline is 64px at weight 400, tracked in to -0.06em. No drop shadow on the home page.

## Colors

- **Primary (#171717):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FAFAFA) and on-surface (#171717):** page background and headline text. Contrast 17.2:1.
- **On-surface variant (#4D4D4D):** secondary text, 8.1:1 on the surface.
- **Surface container (#FFFFFF):** the second background, for bands and cards.

## Typography

Headline stack as served: `GeistSans, GeistSans Fallback`.

- **headline-display:** Geist 64px, weight 400, line height 1, tracking -0.06em.
- **headline-lg:** Geist 56px, weight 450, line height 1, tracking -0.06em.
- **body-lg:** Geist 24px, weight 450, line height 1.33, tracking -0.04em.
- **label-md:** Geist 14px, weight 500.

## Layout

Content is held in a 1448px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands, not shadows.

## Shapes

Radii in use: sm 6px, md 8px, lg 20px, full 9999px. The main button uses rounded.sm.

## Motion

Links and buttons change state in 100ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 32px tall, 6px padding, 14px label at weight 500.

## Do's and Don'ts

- Do set headlines at weight 400, not bold.
- Do tighten large headlines (-0.06em at 64px).
- Do set the paragraph under the headline larger than body text: 24px, line height 1.33.
- Do keep #171717 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't round buttons past 6px.
- Don't copy the Vercel logo, illustrations, photos or wording, and don't present your product as made by or linked to Vercel.

---

Unofficial. Vercel is a trademark of its owner. These values describe how vercel.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
