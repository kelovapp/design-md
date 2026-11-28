---
version: alpha
name: Stripe
description: "Design tokens observed on the public home page of stripe.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Stripe."
colors:
  primary: "#533AFD"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#061B31"
  on-surface-variant: "#50617A"
  surface-container: "#E5EDF5"
  outline: "#E5EDF5"
typography:
  headline-display:
    fontFamily: "Söhne"
    fontSize: "40px"
    fontWeight: 300
    lineHeight: 1.15
    letterSpacing: "-0.02em"
  headline-lg:
    fontFamily: "Söhne"
    fontSize: "32px"
    fontWeight: 300
    lineHeight: 1.1
    letterSpacing: "-0.02em"
  headline-md:
    fontFamily: "Söhne"
    fontSize: "26px"
    fontWeight: 300
    lineHeight: 1.12
    letterSpacing: "-0.01em"
  body-md:
    fontFamily: "Söhne"
    fontSize: "14px"
    fontWeight: 300
    lineHeight: 1.4
  label-md:
    fontFamily: "Söhne"
    fontSize: "14px"
    fontWeight: 400
rounded:
  sm: "4px"
  md: "6px"
spacing:
  container: "1266px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "12px 20px"
    height: "40px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#533AFD"
    rounded: "{rounded.sm}"
    height: "48px"
---

# Stripe

Values measured on [stripe.com](https://stripe.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/stripe).

## Overview

A light page: #061B31 text on #FFFFFF. One family, Söhne, for headlines and body. The home page headline is 40px at weight 300, tracked in to -0.02em. Some surfaces carry a shadow.

## Colors

- **Primary (#533AFD):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#061B31):** page background and headline text. Contrast 17.4:1.
- **On-surface variant (#50617A):** secondary text, 6.3:1 on the surface.
- **Surface container (#E5EDF5):** the second background, for bands and cards.
- **Outline (#E5EDF5):** most common border colour.

## Typography

Headline stack as served: `sohne-var, SF Pro Display, sans-serif`.
Söhne is Stripe's own or a licensed typeface. Without a license, use the page's own fallback (SF Pro Display, sans-serif) or an open family of similar width.

- **headline-display:** Söhne 40px, weight 300, line height 1.15, tracking -0.02em.
- **headline-lg:** Söhne 32px, weight 300, line height 1.1, tracking -0.02em.
- **headline-md:** Söhne 26px, weight 300, line height 1.12, tracking -0.01em.
- **body-md:** Söhne 14px, weight 300, line height 1.4.
- **label-md:** Söhne 14px, weight 400.

## Layout

Content is held in a 1266px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(50, 50, 93, 0.12) 0px 16px 32px 0px`.

## Shapes

Radii in use: sm 4px, md 6px. The main button uses rounded.sm.

## Motion

Links and buttons change state in 300ms (`cubic-bezier(0.25, 1, 0.5, 1)`).

## Components

- **button-primary:** 40px tall, 12px 20px padding, 14px label at weight 400.
- **button-secondary:** outlined, #B9B9F9 border, 48px tall.

## Do's and Don'ts

- Do set headlines at weight 300, not bold.
- Do tighten large headlines (-0.02em at 40px); leave body text at its default tracking.
- Do keep body text at 14px with a 1.4 line height.
- Do keep #533AFD for the main action on each screen.
- Don't round buttons past 4px.
- Don't copy the Stripe logo, illustrations, photos or wording, and don't present your product as made by or linked to Stripe.

---

Unofficial. Stripe is a trademark of its owner. These values describe how stripe.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
