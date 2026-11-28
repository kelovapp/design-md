---
version: alpha
name: Mixpanel
description: "Design tokens observed on the public home page of mixpanel.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Mixpanel."
colors:
  primary: "#1F2023"
  on-primary: "#FFFFFF"
  surface: "#FAFAFA"
  on-surface: "#1F2023"
  on-surface-variant: "#8F8F91"
  surface-container: "#FFFFFF"
  outline: "#EEEEEE"
typography:
  headline-display:
    fontFamily: Garnett Medium
    fontSize: "48px"
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: "-0.02em"
  headline-lg:
    fontFamily: Garnett Medium
    fontSize: "48px"
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: "-0.02em"
  headline-md:
    fontFamily: Garnett Medium
    fontSize: "22px"
    fontWeight: 400
    lineHeight: 1.2
  body-md:
    fontFamily: Garnett Regular
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: "0.02em"
  label-md:
    fontFamily: Source Sans Pro
    fontSize: "12px"
    fontWeight: 600
rounded:
  sm: "4px"
  md: "12px"
  lg: "16px"
  xl: "100px"
  full: "9999px"
spacing:
  container: "1500px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.lg}"
    padding: "10px 10px"
    height: "37px"
    typography: "{typography.label-md}"
---

# Mixpanel

Values measured on [mixpanel.com](https://mixpanel.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/mixpanel).

## Overview

A light page: #1F2023 text on #FAFAFA. Garnett Medium for headlines, Garnett Regular for body text. The home page headline is 48px at weight 400, tracked in to -0.02em. Some surfaces carry a shadow.

## Colors

- **Primary (#1F2023):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FAFAFA) and on-surface (#1F2023):** page background and headline text. Contrast 15.6:1.
- **On-surface variant (#8F8F91):** secondary text, 3.1:1 on the surface.
- **Surface container (#FFFFFF):** the second background, for bands and cards.
- **Outline (#EEEEEE):** most common border colour.

## Typography

Headline stack as served: `Garnett Medium, Garnett Medium Placeholder, sans-serif`.
Garnett Medium is Mixpanel's own or a licensed typeface. Without a license, use the page's own fallback (Garnett Medium Placeholder, sans-serif) or an open family of similar width.

- **headline-display:** Garnett Medium 48px, weight 400, line height 1.2, tracking -0.02em.
- **headline-lg:** Garnett Medium 48px, weight 400, line height 1.2, tracking -0.02em.
- **headline-md:** Garnett Medium 22px, weight 400, line height 1.2.
- **body-md:** Garnett Regular 16px, weight 400, line height 1.6, tracking 0.02em.
- **label-md:** Source Sans Pro 12px, weight 600.

## Layout

Content is held in a 1500px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(0, 0, 0, 0.1) 0px -2px 24px 0px`.

## Shapes

Radii in use: sm 4px, md 12px, lg 16px, xl 100px, full 9999px. The main button uses rounded.lg.

## Components

- **button-primary:** 37px tall, 10px 10px padding, 12px label at weight 600.

## Do's and Don'ts

- Do set headlines at weight 400, not bold.
- Do tighten large headlines (-0.02em at 48px).
- Do keep body text at 16px with a 1.6 line height.
- Do keep #1F2023 for the main action on each screen.
- Don't copy the Mixpanel logo, illustrations, photos or wording, and don't present your product as made by or linked to Mixpanel.

---

Unofficial. Mixpanel is a trademark of its owner. These values describe how mixpanel.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
