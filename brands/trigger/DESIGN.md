---
version: alpha
name: Trigger.dev
description: "Design tokens observed on the public home page of trigger.dev, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Trigger.dev."
colors:
  primary: "#212327"
  on-primary: "#D7D9DD"
  surface: "#121317"
  on-surface: "#E8E9EC"
  on-surface-variant: "#B5B8C0"
  surface-container: "#212327"
  outline: "#1C1E21"
typography:
  headline-display:
    fontFamily: Satoshi
    fontSize: "60px"
    fontWeight: 600
    lineHeight: 1
  headline-lg:
    fontFamily: Satoshi
    fontSize: "30px"
    fontWeight: 600
    lineHeight: 1.2
  headline-md:
    fontFamily: Satoshi
    fontSize: "24px"
    fontWeight: 600
    lineHeight: 1.33
  body-lg:
    fontFamily: Geist
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.56
  label-md:
    fontFamily: Geist
    fontSize: "16px"
    fontWeight: 400
rounded:
  sm: "4px"
  md: "6px"
spacing:
  container: "1224px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "8px"
    height: "40px"
    typography: "{typography.label-md}"
---

# Trigger.dev

Values measured on [trigger.dev](https://trigger.dev/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/trigger).

## Overview

A dark page: #E8E9EC text on #121317. Satoshi for headlines, Geist for body text. The home page headline is 60px at weight 600. No drop shadow on the home page.

## Colors

- **Primary (#212327):** fill of the main call-to-action button, label in #D7D9DD.
- **Surface (#121317) and on-surface (#E8E9EC):** page background and headline text. Contrast 15.3:1.
- **On-surface variant (#B5B8C0):** secondary text, 9.4:1 on the surface.
- **Surface container (#212327):** the second background, for bands and cards.
- **Outline (#1C1E21):** most common border colour.

## Typography

Headline stack as served: `Satoshi-Variable, sans-serif`.
Satoshi is Trigger.dev's own or a licensed typeface. Without a license, use the page's own fallback (sans-serif) or an open family of similar width.

- **headline-display:** Satoshi 60px, weight 600, line height 1.
- **headline-lg:** Satoshi 30px, weight 600, line height 1.2.
- **headline-md:** Satoshi 24px, weight 600, line height 1.33.
- **body-lg:** Geist 18px, weight 400, line height 1.56.
- **label-md:** Geist 16px, weight 400.

## Layout

Content is held in a 1224px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 4px, md 6px. The main button uses rounded.sm.

## Motion

Links and buttons change state in 300ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 40px tall, 8px padding, 16px label at weight 400.

## Do's and Don'ts

- Do set headlines at weight 600.
- Do set the paragraph under the headline larger than body text: 18px, line height 1.56.
- Do keep #212327 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't round buttons past 4px.
- Don't copy the Trigger.dev logo, illustrations, photos or wording, and don't present your product as made by or linked to Trigger.dev.

---

Unofficial. Trigger.dev is a trademark of its owner. These values describe how trigger.dev rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
