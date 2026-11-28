---
version: alpha
name: Auth0
description: "Design tokens observed on the public home page of auth0.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Auth0."
colors:
  primary: "#FFFFFF"
  on-primary: "#000000"
  surface: "#20003A"
  on-surface: "#FFFFFF"
  on-surface-variant: "#E5E5E5"
typography:
  headline-display:
    fontFamily: Aeonik
    fontSize: "64px"
    fontWeight: 400
    lineHeight: 1.13
    letterSpacing: "-0.016em"
  headline-lg:
    fontFamily: Aeonik
    fontSize: "56px"
    fontWeight: 400
    lineHeight: 1.14
    letterSpacing: "-0.018em"
  headline-md:
    fontFamily: Aeonik
    fontSize: "40px"
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: "-0.025em"
  body-md:
    fontFamily: Aeonik
    fontSize: "14px"
    fontWeight: 500
    lineHeight: 1.43
  label-md:
    fontFamily: Aeonik
    fontSize: "16px"
    fontWeight: 500
rounded:
  sm: "4px"
  md: "6px"
  lg: "8px"
  xl: "12px"
spacing:
  container: "1536px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "7px 24px"
    height: "40px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#FFFFFF"
    rounded: "{rounded.sm}"
    height: "40px"
---

# Auth0

Values measured on [auth0.com](https://auth0.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/auth0).

## Overview

A dark page: #FFFFFF text on #20003A. One family, Aeonik, for headlines and body. The home page headline is 64px at weight 400, tracked in to -0.016em. Some surfaces carry a shadow.

## Colors

- **Primary (#FFFFFF):** fill of the main call-to-action button, label in #000000.
- **Surface (#20003A) and on-surface (#FFFFFF):** page background and headline text. Contrast 18.7:1.
- **On-surface variant (#E5E5E5):** secondary text, 14.9:1 on the surface.

## Typography

Headline stack as served: `Aeonik, sans-serif`.
Aeonik is Auth0's own or a licensed typeface. Without a license, use the page's own fallback (sans-serif) or an open family of similar width.

- **headline-display:** Aeonik 64px, weight 400, line height 1.13, tracking -0.016em.
- **headline-lg:** Aeonik 56px, weight 400, line height 1.14, tracking -0.018em.
- **headline-md:** Aeonik 40px, weight 400, line height 1.2, tracking -0.025em.
- **body-md:** Aeonik 14px, weight 500, line height 1.43.
- **label-md:** Aeonik 16px, weight 500.

## Layout

Content is held in a 1536px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(255, 82, 0, 0.2) 0px 4px 100px 0px`.

## Shapes

Radii in use: sm 4px, md 6px, lg 8px, xl 12px. The main button uses rounded.sm.

## Motion

Links and buttons change state in 150ms (`ease-in-out`).

## Components

- **button-primary:** 40px tall, 7px 24px padding, 16px label at weight 500.
- **button-secondary:** outlined, #FFFFFF border, 40px tall.

## Do's and Don'ts

- Do set headlines at weight 400, not bold.
- Do tighten large headlines (-0.016em at 64px); leave body text at its default tracking.
- Do keep body text at 14px with a 1.43 line height.
- Do keep #FFFFFF for the main action on each screen.
- Don't round buttons past 4px.
- Don't copy the Auth0 logo, illustrations, photos or wording, and don't present your product as made by or linked to Auth0.

---

Unofficial. Auth0 is a trademark of its owner. These values describe how auth0.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
