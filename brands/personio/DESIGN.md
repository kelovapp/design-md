---
version: alpha
name: Personio
description: "Design tokens observed on the public home page of personio.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Personio."
colors:
  primary: "#000000"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#141414"
  on-surface-variant: "#525252"
  surface-container: "#F8EFFB"
  outline: "#DBADEB"
typography:
  headline-display:
    fontFamily: Regola Neue
    fontSize: "72px"
    fontWeight: 600
    lineHeight: 1.06
    letterSpacing: "-0.028em"
  headline-lg:
    fontFamily: Regola Neue
    fontSize: "20px"
    fontWeight: 600
    lineHeight: 1.2
  body-lg:
    fontFamily: Regola Neue
    fontSize: "20px"
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: "-0.01em"
  label-md:
    fontFamily: Regola Neue
    fontSize: "16px"
    fontWeight: 500
rounded:
  sm: "8px"
  md: "12px"
  lg: "13px"
  xl: "24px"
  full: "9999px"
spacing:
  container: "1152px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "4px 16px"
    height: "40px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "#531A66"
    textColor: "#FFFFFF"
    rounded: "{rounded.full}"
    height: "44px"
---

# Personio

Values measured on [personio.com](https://personio.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/personio).

## Overview

A light page: #141414 text on #FFFFFF. One family, Regola Neue, for headlines and body. The home page headline is 72px at weight 600, tracked in to -0.028em. No drop shadow on the home page.

## Colors

- **Primary (#000000):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#141414):** page background and headline text. Contrast 18.4:1.
- **On-surface variant (#525252):** secondary text, 7.8:1 on the surface.
- **Surface container (#F8EFFB):** the second background, for bands and cards.
- **Outline (#DBADEB):** most common border colour.

## Typography

Headline stack as served: `regolaNeue, regolaNeue Fallback, sans-serif`.
Regola Neue is Personio's own or a licensed typeface. Without a license, use the page's own fallback (sans-serif) or an open family of similar width.

- **headline-display:** Regola Neue 72px, weight 600, line height 1.06, tracking -0.028em.
- **headline-lg:** Regola Neue 20px, weight 600, line height 1.2.
- **body-lg:** Regola Neue 20px, weight 500, line height 1.4, tracking -0.01em.
- **label-md:** Regola Neue 16px, weight 500.

## Layout

Content is held in a 1152px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 8px, md 12px, lg 13px, xl 24px, full 9999px. The main button uses rounded.md.

## Motion

Links and buttons change state in 150ms (`cubic-bezier(0.4, 0, 1, 1)`).

## Components

- **button-primary:** 40px tall, 4px 16px padding, 16px label at weight 500.
- **button-secondary:** filled #531A66, 44px tall.

## Do's and Don'ts

- Do set headlines at weight 600.
- Do tighten large headlines (-0.028em at 72px).
- Do set the paragraph under the headline larger than body text: 20px, line height 1.4.
- Do keep #000000 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't copy the Personio logo, illustrations, photos or wording, and don't present your product as made by or linked to Personio.

---

Unofficial. Personio is a trademark of its owner. These values describe how personio.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
