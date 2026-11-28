---
version: alpha
name: Mercury
description: "Design tokens observed on the public home page of mercury.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Mercury."
colors:
  primary: "#5266EB"
  on-primary: "#FFFFFF"
  surface: "#171721"
  on-surface: "#EDEDF3"
  on-surface-variant: "#C3C3CC"
typography:
  headline-display:
    fontFamily: Arcadia Display
    fontSize: "49.3px"
    fontWeight: 480
    lineHeight: 1.1
  headline-lg:
    fontFamily: Arcadia Display
    fontSize: "42px"
    fontWeight: 480
    lineHeight: 1.15
    letterSpacing: "0.01em"
  body-sm:
    fontFamily: arcadia
    fontSize: "12px"
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: "0.02em"
  label-md:
    fontFamily: arcadia
    fontSize: "14px"
    fontWeight: 420
rounded:
  sm: "12px"
  md: "32px"
  lg: "40px"
spacing:
  container: "1376px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "16px"
    height: "32px"
    typography: "{typography.label-md}"
---

# Mercury

Values measured on [mercury.com](https://mercury.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/mercury).

## Overview

A dark page: #EDEDF3 text on #171721. Arcadia Display for headlines, arcadia for body text. The home page headline is 49.3px at weight 480. No drop shadow on the home page.

## Colors

- **Primary (#5266EB):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#171721) and on-surface (#EDEDF3):** page background and headline text. Contrast 15.2:1.
- **On-surface variant (#C3C3CC):** secondary text, 10.2:1 on the surface.

## Typography

Headline stack as served: `arcadiaDisplay, arcadiaDisplay Fallback`.
Arcadia Display is Mercury's own or a licensed typeface. Without a license, use the page's own fallback or an open family of similar width.

- **headline-display:** Arcadia Display 49.3px, weight 480, line height 1.1.
- **headline-lg:** Arcadia Display 42px, weight 480, line height 1.15, tracking 0.01em.
- **body-sm:** arcadia 12px, weight 400, line height 1.4, tracking 0.02em.
- **label-md:** arcadia 14px, weight 420.

## Layout

Content is held in a 1376px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands, not shadows.

## Shapes

Radii in use: sm 12px, md 32px, lg 40px. The main button uses rounded.md.

## Motion

Links and buttons change state in 300ms (`cubic-bezier(0, 0, 0.2, 1)`).

## Components

- **button-primary:** 32px tall, 16px padding, 14px label at weight 420.

## Do's and Don'ts

- Do set headlines at weight 480, not bold.
- Do keep #5266EB for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't copy the Mercury logo, illustrations, photos or wording, and don't present your product as made by or linked to Mercury.

---

Unofficial. Mercury is a trademark of its owner. These values describe how mercury.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
