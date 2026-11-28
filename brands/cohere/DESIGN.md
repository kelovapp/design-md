---
version: alpha
name: Cohere
description: "Design tokens observed on the public home page of cohere.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Cohere."
colors:
  primary: "#17171C"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#212121"
  on-surface-variant: "#73738A"
  surface-container: "#F2F2F2"
  outline: "#E5E7EB"
typography:
  headline-display:
    fontFamily: CohereText
    fontSize: "96px"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: "-0.02em"
  headline-lg:
    fontFamily: CohereText
    fontSize: "60px"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: "-0.02em"
  body-lg:
    fontFamily: Unica77 Cohere Web
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.4
  label-md:
    fontFamily: Unica77 Cohere Web
    fontSize: "16px"
    fontWeight: 400
rounded:
  sm: "20px"
  md: "22px"
  full: "9999px"
spacing:
  container: "1128px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    padding: "16px"
    height: "36px"
    typography: "{typography.label-md}"
---

# Cohere

Values measured on [cohere.com](https://cohere.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/cohere).

## Overview

A light page: #212121 text on #FFFFFF. CohereText for headlines, Unica77 Cohere Web for body text. The home page headline is 96px at weight 400, tracked in to -0.02em. No drop shadow on the home page.

## Colors

- **Primary (#17171C):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#212121):** page background and headline text. Contrast 16.1:1.
- **On-surface variant (#73738A):** secondary text, 4.6:1 on the surface.
- **Surface container (#F2F2F2):** the second background, for bands and cards.
- **Outline (#E5E7EB):** most common border colour.

## Typography

Headline stack as served: `CohereText, Space Grotesk, Inter, ui-sans-serif, system-ui, sans-serif, Apple Color Emoji,…`.
CohereText is Cohere's own or a licensed typeface. Without a license, use the page's own fallback (Space Grotesk, Inter, ui-sans-serif) or an open family of similar width.

- **headline-display:** CohereText 96px, weight 400, line height 1, tracking -0.02em.
- **headline-lg:** CohereText 60px, weight 400, line height 1, tracking -0.02em.
- **body-lg:** Unica77 Cohere Web 18px, weight 400, line height 1.4.
- **label-md:** Unica77 Cohere Web 16px, weight 400.

## Layout

Content is held in a 1128px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 20px, md 22px, full 9999px. The main button uses rounded.full.

## Motion

Links and buttons change state in 200ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 36px tall, 16px padding, 16px label at weight 400.

## Do's and Don'ts

- Do set headlines at weight 400, not bold.
- Do tighten large headlines (-0.02em at 96px); leave body text at its default tracking.
- Do set the paragraph under the headline larger than body text: 18px, line height 1.4.
- Do keep #17171C for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Do use fully rounded (pill) buttons.
- Don't copy the Cohere logo, illustrations, photos or wording, and don't present your product as made by or linked to Cohere.

---

Unofficial. Cohere is a trademark of its owner. These values describe how cohere.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
