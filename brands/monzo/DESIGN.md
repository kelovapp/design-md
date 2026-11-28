---
version: alpha
name: Monzo
description: "Design tokens observed on the public home page of monzo.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Monzo."
colors:
  primary: "#091723"
  on-primary: "#FFFFFF"
  surface: "#F2F8F3"
  on-surface: "#091723"
  surface-container: "#FFFFFF"
  outline: "#FFFFFF"
typography:
  headline-display:
    fontFamily: Monzo Sans Display
    fontSize: "48.8px"
    fontWeight: 800
    lineHeight: 1.2
  headline-lg:
    fontFamily: Monzo Sans Display
    fontSize: "39.1px"
    fontWeight: 800
    lineHeight: 1.2
  headline-md:
    fontFamily: Monzo Sans Display
    fontSize: "25px"
    fontWeight: 700
    lineHeight: 1.4
  body-lg:
    fontFamily: MonzoSansText
    fontSize: "20px"
    fontWeight: 400
    lineHeight: 1.4
  label-md:
    fontFamily: MonzoSansText
    fontSize: "16px"
    fontWeight: 600
rounded:
  sm: "4px"
  md: "32px"
  lg: "64px"
  xl: "128px"
  full: "9999px"
spacing:
  container: "1568px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    padding: "12px 24px"
    height: "51px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#091723"
    rounded: "{rounded.xl}"
    height: "48px"
---

# Monzo

Values measured on [monzo.com](https://monzo.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/monzo).

## Overview

A light page: #091723 text on #F2F8F3. Monzo Sans Display for headlines, MonzoSansText for body text. The home page headline is 48.8px at weight 800. Some surfaces carry a shadow.

## Colors

- **Primary (#091723):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#F2F8F3) and on-surface (#091723):** page background and headline text. Contrast 16.8:1.
- **Surface container (#FFFFFF):** the second background, for bands and cards.
- **Outline (#FFFFFF):** most common border colour.

## Typography

Headline stack as served: `MonzoSansDisplay, sans-serif`.
Monzo Sans Display is Monzo's own or a licensed typeface. Without a license, use the page's own fallback (sans-serif) or an open family of similar width.

- **headline-display:** Monzo Sans Display 48.8px, weight 800, line height 1.2.
- **headline-lg:** Monzo Sans Display 39.1px, weight 800, line height 1.2.
- **headline-md:** Monzo Sans Display 25px, weight 700, line height 1.4.
- **body-lg:** MonzoSansText 20px, weight 400, line height 1.4.
- **label-md:** MonzoSansText 16px, weight 600.

## Layout

Content is held in a 1568px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(0, 0, 0, 0) 0px 1px 1px 0px`.

## Shapes

Radii in use: sm 4px, md 32px, lg 64px, xl 128px, full 9999px. The main button uses rounded.full.

## Motion

Links and buttons change state in 200ms (`ease`).

## Components

- **button-primary:** 51px tall, 12px 24px padding, 16px label at weight 600.
- **button-secondary:** outlined, #091723 border, 48px tall.

## Do's and Don'ts

- Do set headlines at weight 800.
- Do set the paragraph under the headline larger than body text: 20px, line height 1.4.
- Do keep #091723 for the main action on each screen.
- Do use fully rounded (pill) buttons.
- Don't copy the Monzo logo, illustrations, photos or wording, and don't present your product as made by or linked to Monzo.

---

Unofficial. Monzo is a trademark of its owner. These values describe how monzo.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
