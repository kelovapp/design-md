---
version: alpha
name: Tailscale
description: "Design tokens observed on the public home page of tailscale.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Tailscale."
colors:
  primary: "#1F1E1E"
  on-primary: "#FFFFFF"
  surface: "#F9F7F6"
  on-surface: "#2E2D2D"
  on-surface-variant: "#706E6D"
  surface-container: "#FFFFFF"
  outline: "#EEEBEA"
typography:
  headline-display:
    fontFamily: Inter
    fontSize: "64px"
    fontWeight: 500
    lineHeight: 1.1
    letterSpacing: "-0.01em"
  headline-lg:
    fontFamily: Inter
    fontSize: "64px"
    fontWeight: 500
    lineHeight: 1.1
    letterSpacing: "-0.01em"
  headline-md:
    fontFamily: Arial
    fontSize: "20px"
    fontWeight: 700
    lineHeight: 1.5
    letterSpacing: "-0.01em"
  body-md:
    fontFamily: Arial
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: "-0.009em"
  label-md:
    fontFamily: Inter
    fontSize: "16px"
    fontWeight: 500
rounded:
  sm: "8px"
  md: "16px"
  lg: "32px"
  full: "9999px"
spacing:
  container: "1440px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "8px 12px"
    height: "36px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#000000"
    rounded: "0px"
    height: "40px"
---

# Tailscale

Values measured on [tailscale.com](https://tailscale.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/tailscale).

## Overview

A light page: #2E2D2D text on #F9F7F6. Inter for headlines, Arial for body text. The home page headline is 64px at weight 500, tracked in to -0.01em. No drop shadow on the home page.

## Colors

- **Primary (#1F1E1E):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#F9F7F6) and on-surface (#2E2D2D):** page background and headline text. Contrast 12.9:1.
- **On-surface variant (#706E6D):** secondary text, 4.7:1 on the surface.
- **Surface container (#FFFFFF):** the second background, for bands and cards.
- **Outline (#EEEBEA):** most common border colour.

## Typography

Headline stack as served: `inter, inter Fallback, ui-sans-serif, system-ui, sans-serif, system-ui, -apple-system, Seg…`.

- **headline-display:** Inter 64px, weight 500, line height 1.1, tracking -0.01em.
- **headline-lg:** Inter 64px, weight 500, line height 1.1, tracking -0.01em.
- **headline-md:** Arial 20px, weight 700, line height 1.5, tracking -0.01em.
- **body-md:** Arial 14px, weight 400, line height 1.5, tracking -0.009em.
- **label-md:** Inter 16px, weight 500.

## Layout

Content is held in a 1440px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 8px, md 16px, lg 32px, full 9999px. The main button uses rounded.sm.

## Motion

Links and buttons change state in 200ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 36px tall, 8px 12px padding, 16px label at weight 500.
- **button-secondary:** outlined, #000000 border, 40px tall.

## Do's and Don'ts

- Do set headlines at weight 500, not bold.
- Do tighten large headlines (-0.01em at 64px).
- Do keep body text at 14px with a 1.5 line height.
- Do keep #1F1E1E for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't round buttons past 8px.
- Don't copy the Tailscale logo, illustrations, photos or wording, and don't present your product as made by or linked to Tailscale.

---

Unofficial. Tailscale is a trademark of its owner. These values describe how tailscale.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
