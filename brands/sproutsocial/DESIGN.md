---
version: alpha
name: Sprout Social
description: "Design tokens observed on the public home page of sproutsocial.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Sprout Social."
colors:
  primary: "#98E58E"
  on-primary: "#040404"
  surface: "#040404"
  on-surface: "#FFFFFF"
  on-surface-variant: "#DEE1E1"
typography:
  headline-display:
    fontFamily: Proxima Nova
    fontSize: "57px"
    fontWeight: 800
    lineHeight: 1.12
  headline-lg:
    fontFamily: Proxima Nova
    fontSize: "43px"
    fontWeight: 800
    lineHeight: 1.18
  body-md:
    fontFamily: Proxima Nova
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.5
  label-md:
    fontFamily: Proxima Nova
    fontSize: "16px"
    fontWeight: 700
rounded:
  sm: "6px"
  md: "8px"
  lg: "16px"
  xl: "24px"
spacing:
  container: "1360px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "12px 24px"
    height: "52px"
    typography: "{typography.label-md}"
  input-field:
    backgroundColor: "#FFFFFF"
    rounded: "4px"
    height: "52px"
---

# Sprout Social

Values measured on [sproutsocial.com](https://sproutsocial.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/sproutsocial).

## Overview

A dark page: #FFFFFF text on #040404. One family, Proxima Nova, for headlines and body. The home page headline is 57px at weight 800. Some surfaces carry a shadow.

## Colors

- **Primary (#98E58E):** fill of the main call-to-action button, label in #040404.
- **Surface (#040404) and on-surface (#FFFFFF):** page background and headline text. Contrast 20.5:1.
- **On-surface variant (#DEE1E1):** secondary text, 15.6:1 on the surface.

## Typography

Headline stack as served: `Proxima Nova, proxima-nova, -apple-system, system-ui, Segoe UI, Roboto, Helvetica Neue, He…`.
Proxima Nova is Sprout Social's own or a licensed typeface. Without a license, use the page's own fallback (proxima-nova, -apple-system, system-ui) or an open family of similar width.

- **headline-display:** Proxima Nova 57px, weight 800, line height 1.12.
- **headline-lg:** Proxima Nova 43px, weight 800, line height 1.18.
- **body-md:** Proxima Nova 16px, weight 400, line height 1.5.
- **label-md:** Proxima Nova 16px, weight 700.

## Layout

Content is held in a 1360px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(39, 51, 51, 0.24) 0px 4px 8px 0px`.

## Shapes

Radii in use: sm 6px, md 8px, lg 16px, xl 24px. The main button uses rounded.sm.

## Motion

Links and buttons change state in 200ms (`cubic-bezier(0.4, 0, 0.7, 0.2)`).

## Components

- **button-primary:** 52px tall, 12px 24px padding, 16px label at weight 700.
- **input-field:** 52px tall, 1px border in #C8CCCC.

## Do's and Don'ts

- Do set headlines at weight 800.
- Do keep body text at 16px with a 1.5 line height.
- Do keep #98E58E for the main action on each screen.
- Don't round buttons past 6px.
- Don't copy the Sprout Social logo, illustrations, photos or wording, and don't present your product as made by or linked to Sprout Social.

---

Unofficial. Sprout Social is a trademark of its owner. These values describe how sproutsocial.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
