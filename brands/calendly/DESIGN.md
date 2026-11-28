---
version: alpha
name: Calendly
description: "Design tokens observed on the public home page of calendly.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Calendly."
colors:
  primary: "#071A31"
  on-primary: "#FCFBF8"
  surface: "#FCFBF8"
  on-surface: "#071A31"
  on-surface-variant: "#5F6D77"
typography:
  headline-display:
    fontFamily: Calendly Sans
    fontSize: "72px"
    fontWeight: 500
    lineHeight: 1.1
    letterSpacing: "-0.028em"
  headline-lg:
    fontFamily: Geist
    fontSize: "36px"
    fontWeight: 500
    lineHeight: 1.1
    letterSpacing: "-0.028em"
  headline-md:
    fontFamily: Calendly Sans
    fontSize: "28px"
    fontWeight: 500
    lineHeight: 1.2
  body-lg:
    fontFamily: Geist
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.4
  label-md:
    fontFamily: Geist
    fontSize: "14px"
    fontWeight: 400
rounded:
  sm: "12px"
  md: "24px"
  lg: "48px"
  xl: "64px"
spacing:
  container: "1280px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "16px"
    padding: "12px 16px"
    height: "48px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#071A31"
    rounded: "16px"
    height: "48px"
---

# Calendly

Values measured on [calendly.com](https://calendly.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/calendly).

## Overview

A light page: #071A31 text on #FCFBF8. Calendly Sans for headlines, Geist for body text. The home page headline is 72px at weight 500, tracked in to -0.028em. No drop shadow on the home page.

## Colors

- **Primary (#071A31):** fill of the main call-to-action button, label in #FCFBF8.
- **Surface (#FCFBF8) and on-surface (#071A31):** page background and headline text. Contrast 16.9:1.
- **On-surface variant (#5F6D77):** secondary text, 5.2:1 on the surface.

## Typography

Headline stack as served: `Calendly Sans, system-ui, -apple-system, Segoe UI, Roboto, sans-serif`.
Calendly Sans is Calendly's own or a licensed typeface. Without a license, use the page's own fallback (system-ui, -apple-system, Segoe UI) or an open family of similar width.

- **headline-display:** Calendly Sans 72px, weight 500, line height 1.1, tracking -0.028em.
- **headline-lg:** Geist 36px, weight 500, line height 1.1, tracking -0.028em.
- **headline-md:** Calendly Sans 28px, weight 500, line height 1.2.
- **body-lg:** Geist 18px, weight 400, line height 1.4.
- **label-md:** Geist 14px, weight 400.

## Layout

Content is held in a 1280px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands, not shadows.

## Shapes

Radii in use: sm 12px, md 24px, lg 48px, xl 64px. The main button uses 16px.

## Motion

Links and buttons change state in 150ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 48px tall, 12px 16px padding, 14px label at weight 400.
- **button-secondary:** outlined, #071A31 border, 48px tall.

## Do's and Don'ts

- Do set headlines at weight 500, not bold.
- Do tighten large headlines (-0.028em at 72px); leave body text at its default tracking.
- Do set the paragraph under the headline larger than body text: 18px, line height 1.4.
- Do keep #071A31 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't copy the Calendly logo, illustrations, photos or wording, and don't present your product as made by or linked to Calendly.

---

Unofficial. Calendly is a trademark of its owner. These values describe how calendly.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
