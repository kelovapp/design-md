---
version: alpha
name: Tinybird
description: "Design tokens observed on the public home page of tinybird.co, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Tinybird."
colors:
  primary: "#27F795"
  on-primary: "#0A0A0A"
  surface: "#0A0A0A"
  on-surface: "#FFFFFF"
  on-surface-variant: "#8D8D8D"
  surface-container: "#151515"
  outline: "#353535"
typography:
  headline-display:
    fontFamily: Roboto
    fontSize: "64px"
    fontWeight: 400
    lineHeight: 1.13
    letterSpacing: "-0.02em"
  headline-lg:
    fontFamily: Roboto
    fontSize: "64px"
    fontWeight: 400
    lineHeight: 1.13
    letterSpacing: "-0.02em"
  headline-md:
    fontFamily: Roboto
    fontSize: "40px"
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: "0.01em"
  body-lg:
    fontFamily: Roboto
    fontSize: "24px"
    fontWeight: 400
    lineHeight: 1.33
    letterSpacing: "-0.013em"
  label-md:
    fontFamily: Roboto Mono
    fontSize: "16px"
    fontWeight: 400
rounded:
  sm: "4px"
  md: "8px"
  full: "9999px"
spacing:
  container: "1440px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "0px"
    padding: "8px 24px"
    height: "40px"
    typography: "{typography.label-md}"
---

# Tinybird

Values measured on [tinybird.co](https://tinybird.co/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/tinybird).

## Overview

A dark page: #FFFFFF text on #0A0A0A. One family, Roboto, for headlines and body. The home page headline is 64px at weight 400, tracked in to -0.02em. No drop shadow on the home page.

## Colors

- **Primary (#27F795):** fill of the main call-to-action button, label in #0A0A0A.
- **Surface (#0A0A0A) and on-surface (#FFFFFF):** page background and headline text. Contrast 19.8:1.
- **On-surface variant (#8D8D8D):** secondary text, 6.0:1 on the surface.
- **Surface container (#151515):** the second background, for bands and cards.
- **Outline (#353535):** most common border colour.

## Typography

Headline stack as served: `Roboto, Roboto Fallback`.

- **headline-display:** Roboto 64px, weight 400, line height 1.13, tracking -0.02em.
- **headline-lg:** Roboto 64px, weight 400, line height 1.13, tracking -0.02em.
- **headline-md:** Roboto 40px, weight 400, line height 1.2, tracking 0.01em.
- **body-lg:** Roboto 24px, weight 400, line height 1.33, tracking -0.013em.
- **label-md:** Roboto Mono 16px, weight 400.

## Layout

Content is held in a 1440px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 4px, md 8px, full 9999px. The main button uses square corners.

## Motion

Links and buttons change state in 150ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 40px tall, 8px 24px padding, 16px label at weight 400.

## Do's and Don'ts

- Do set headlines at weight 400, not bold.
- Do tighten large headlines (-0.02em at 64px).
- Do set the paragraph under the headline larger than body text: 24px, line height 1.33.
- Do keep #27F795 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Do keep buttons square-cornered.
- Don't copy the Tinybird logo, illustrations, photos or wording, and don't present your product as made by or linked to Tinybird.

---

Unofficial. Tinybird is a trademark of its owner. These values describe how tinybird.co rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
