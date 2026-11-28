---
version: alpha
name: Inngest
description: "Design tokens observed on the public home page of inngest.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Inngest."
colors:
  primary: "#F65C4F"
  on-primary: "#FFFFFF"
  surface: "#1C1C1C"
  on-surface: "#FFFFFF"
  on-surface-variant: "#B3B3B3"
typography:
  headline-display:
    fontFamily: WhyteV1
    fontSize: "72px"
    fontWeight: 400
    lineHeight: 0.95
    letterSpacing: "-0.02em"
  headline-lg:
    fontFamily: Whyte Inktrap
    fontSize: "40px"
    fontWeight: 400
    lineHeight: 1.25
    letterSpacing: "-0.01em"
  body-lg:
    fontFamily: CircularXX
    fontSize: "20px"
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: "-0.01em"
  label-md:
    fontFamily: WhyteMonoV1
    fontSize: "12px"
    fontWeight: 600
rounded:
  sm: "6px"
  md: "8px"
spacing:
  container: "1440px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "20px"
    height: "42px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "#FFFFFF"
    textColor: "#000000"
    rounded: "{rounded.sm}"
    height: "32px"
---

# Inngest

Values measured on [inngest.com](https://inngest.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/inngest).

## Overview

A dark page: #FFFFFF text on #1C1C1C. WhyteV1 for headlines, CircularXX for body text. The home page headline is 72px at weight 400, tracked in to -0.02em. No drop shadow on the home page.

## Colors

- **Primary (#F65C4F):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#1C1C1C) and on-surface (#FFFFFF):** page background and headline text. Contrast 17.0:1.
- **On-surface variant (#B3B3B3):** secondary text, 8.1:1 on the surface.

## Typography

Headline stack as served: `WhyteV1, Whyte, Inter, -apple-system, system-ui, Segoe UI, Roboto, sans-serif`.
WhyteV1 is Inngest's own or a licensed typeface. Without a license, use the page's own fallback (Whyte, Inter, -apple-system) or an open family of similar width.

- **headline-display:** WhyteV1 72px, weight 400, line height 0.95, tracking -0.02em.
- **headline-lg:** Whyte Inktrap 40px, weight 400, line height 1.25, tracking -0.01em.
- **body-lg:** CircularXX 20px, weight 400, line height 1.5, tracking -0.01em.
- **label-md:** WhyteMonoV1 12px, weight 600.

## Layout

Content is held in a 1440px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands, not shadows.

## Shapes

Radii in use: sm 6px, md 8px. The main button uses rounded.sm.

## Motion

Links and buttons change state in 300ms (`cubic-bezier(0.2, 0.8, 0.2, 1)`).

## Components

- **button-primary:** 42px tall, 20px padding, 12px label at weight 600.
- **button-secondary:** filled #FFFFFF, 32px tall.

## Do's and Don'ts

- Do set headlines at weight 400, not bold.
- Do tighten large headlines (-0.02em at 72px).
- Do set the paragraph under the headline larger than body text: 20px, line height 1.5.
- Do keep #F65C4F for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't round buttons past 6px.
- Don't copy the Inngest logo, illustrations, photos or wording, and don't present your product as made by or linked to Inngest.

---

Unofficial. Inngest is a trademark of its owner. These values describe how inngest.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
