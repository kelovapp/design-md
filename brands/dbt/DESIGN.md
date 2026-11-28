---
version: alpha
name: dbt Labs
description: "Design tokens observed on the public home page of getdbt.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with dbt Labs."
colors:
  primary: "#FE6703"
  on-primary: "#030711"
  surface: "#FFFFFF"
  on-surface: "#030711"
  on-surface-variant: "#6A7282"
  outline: "#E5E7EB"
typography:
  headline-display:
    fontFamily: Polymath
    fontSize: "64px"
    fontWeight: 600
    lineHeight: 1.2
  headline-lg:
    fontFamily: Polymath
    fontSize: "32px"
    fontWeight: 600
    lineHeight: 1.2
  body-lg:
    fontFamily: polymath-text
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.56
  label-md:
    fontFamily: polymath-text
    fontSize: "16px"
    fontWeight: 500
rounded:
  sm: "12px"
  md: "16px"
spacing:
  container: "1240px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "8px 16px"
    height: "40px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#030711"
    rounded: "{rounded.sm}"
    height: "42px"
---

# dbt Labs

Values measured on [getdbt.com](https://getdbt.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/dbt).

## Overview

A light page: #030711 text on #FFFFFF. Polymath for headlines, polymath-text for body text. The home page headline is 64px at weight 600. No drop shadow on the home page.

## Colors

- **Primary (#FE6703):** fill of the main call-to-action button, label in #030711.
- **Surface (#FFFFFF) and on-surface (#030711):** page background and headline text. Contrast 20.1:1.
- **On-surface variant (#6A7282):** secondary text, 4.8:1 on the surface.
- **Outline (#E5E7EB):** most common border colour.

## Typography

Headline stack as served: `polymath, -apple-system, system-ui, Helvetica Neue, segoe ui, Ubuntu, roboto, noto, Arial,…`.
Polymath is dbt Labs's own or a licensed typeface. Without a license, use the page's own fallback (-apple-system, system-ui, Helvetica Neue) or an open family of similar width.

- **headline-display:** Polymath 64px, weight 600, line height 1.2.
- **headline-lg:** Polymath 32px, weight 600, line height 1.2.
- **body-lg:** polymath-text 18px, weight 400, line height 1.56.
- **label-md:** polymath-text 16px, weight 500.

## Layout

Content is held in a 1240px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 12px, md 16px. The main button uses rounded.sm.

## Motion

Links and buttons change state in 150ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 40px tall, 8px 16px padding, 16px label at weight 500.
- **button-secondary:** outlined, #030711 border, 42px tall.

## Do's and Don'ts

- Do set headlines at weight 600.
- Do set the paragraph under the headline larger than body text: 18px, line height 1.56.
- Do keep #FE6703 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't copy the dbt Labs logo, illustrations, photos or wording, and don't present your product as made by or linked to dbt Labs.

---

Unofficial. dbt Labs is a trademark of its owner. These values describe how getdbt.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
