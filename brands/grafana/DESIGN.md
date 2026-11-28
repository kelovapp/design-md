---
version: alpha
name: Grafana
description: "Design tokens observed on the public home page of grafana.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Grafana."
colors:
  primary: "#1B55F5"
  on-primary: "#FFFFFF"
  surface: "#F4F4F6"
  on-surface: "#000000"
  on-surface-variant: "#67677E"
  surface-container: "#EAF0FF"
  outline: "#D8D8DF"
typography:
  headline-display:
    fontFamily: Poppins
    fontSize: "60px"
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: "-0.025em"
  headline-lg:
    fontFamily: Poppins
    fontSize: "48px"
    fontWeight: 600
    lineHeight: 1.13
    letterSpacing: "-0.025em"
  headline-md:
    fontFamily: Poppins
    fontSize: "30px"
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: "-0.025em"
  body-lg:
    fontFamily: Inter
    fontSize: "20px"
    fontWeight: 400
    lineHeight: 1.4
  label-md:
    fontFamily: Inter
    fontSize: "14px"
    fontWeight: 500
rounded:
  sm: "8px"
  md: "12px"
  lg: "24px"
  full: "9999px"
spacing:
  container: "1280px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "7px 14px"
    height: "36px"
    typography: "{typography.label-md}"
---

# Grafana

Values measured on [grafana.com](https://grafana.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/grafana).

## Overview

A light page: #000000 text on #F4F4F6. Poppins for headlines, Inter for body text. The home page headline is 60px at weight 600, tracked in to -0.025em. No drop shadow on the home page.

## Colors

- **Primary (#1B55F5):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#F4F4F6) and on-surface (#000000):** page background and headline text. Contrast 19.1:1.
- **On-surface variant (#67677E):** secondary text, 5.0:1 on the surface.
- **Surface container (#EAF0FF):** the second background, for bands and cards.
- **Outline (#D8D8DF):** most common border colour.

## Typography

Headline stack as served: `Poppins, Poppins Fallback`.

- **headline-display:** Poppins 60px, weight 600, line height 1.25, tracking -0.025em.
- **headline-lg:** Poppins 48px, weight 600, line height 1.13, tracking -0.025em.
- **headline-md:** Poppins 30px, weight 600, line height 1.25, tracking -0.025em.
- **body-lg:** Inter 20px, weight 400, line height 1.4.
- **label-md:** Inter 14px, weight 500.

## Layout

Content is held in a 1280px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 8px, md 12px, lg 24px, full 9999px. The main button uses rounded.sm.

## Motion

Links and buttons change state in 150ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 36px tall, 7px 14px padding, 14px label at weight 500.

## Do's and Don'ts

- Do set headlines at weight 600.
- Do tighten large headlines (-0.025em at 60px); leave body text at its default tracking.
- Do set the paragraph under the headline larger than body text: 20px, line height 1.4.
- Do keep #1B55F5 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't round buttons past 8px.
- Don't copy the Grafana logo, illustrations, photos or wording, and don't present your product as made by or linked to Grafana.

---

Unofficial. Grafana is a trademark of its owner. These values describe how grafana.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
