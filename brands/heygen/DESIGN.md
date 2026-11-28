---
version: alpha
name: HeyGen
description: "Design tokens observed on the public home page of heygen.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with HeyGen."
colors:
  primary: "#00C3FF"
  on-primary: "#033337"
  surface: "#FFFFFF"
  on-surface: "#171717"
  on-surface-variant: "#333333"
  surface-container: "#FAFAFA"
  outline: "#F2F2F2"
typography:
  headline-display:
    fontFamily: ABC Solar Display
    fontSize: "60px"
    fontWeight: 400
    lineHeight: 1
  headline-lg:
    fontFamily: ABC Solar Display
    fontSize: "56px"
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: "-0.025em"
  headline-md:
    fontFamily: ABC Solar Display
    fontSize: "30px"
    fontWeight: 700
    lineHeight: 1
  body-md:
    fontFamily: TT Norms Pro
    fontSize: "14px"
    fontWeight: 500
    lineHeight: 1.5
  label-md:
    fontFamily: TT Norms Pro
    fontSize: "18px"
    fontWeight: 700
rounded:
  sm: "12px"
  md: "20px"
  lg: "30px"
  xl: "40px"
  full: "9999px"
spacing:
  container: "1408px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "16px"
    height: "40px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "#D9D9D9"
    textColor: "#000000"
    rounded: "{rounded.sm}"
    height: "40px"
---

# HeyGen

Values measured on [heygen.com](https://heygen.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/heygen).

## Overview

A light page: #171717 text on #FFFFFF. ABC Solar Display for headlines, TT Norms Pro for body text. The home page headline is 60px at weight 400. No drop shadow on the home page.

## Colors

- **Primary (#00C3FF):** fill of the main call-to-action button, label in #033337.
- **Surface (#FFFFFF) and on-surface (#171717):** page background and headline text. Contrast 17.9:1.
- **On-surface variant (#333333):** secondary text, 12.6:1 on the surface.
- **Surface container (#FAFAFA):** the second background, for bands and cards.
- **Outline (#F2F2F2):** most common border colour.

## Typography

Headline stack as served: `ABC Solar Display, TT Norms Pro, Arial, Helvetica, sans-serif`.
ABC Solar Display is HeyGen's own or a licensed typeface. Without a license, use the page's own fallback (TT Norms Pro, Arial, Helvetica) or an open family of similar width.

- **headline-display:** ABC Solar Display 60px, weight 400, line height 1.
- **headline-lg:** ABC Solar Display 56px, weight 700, line height 1.05, tracking -0.025em.
- **headline-md:** ABC Solar Display 30px, weight 700, line height 1.
- **body-md:** TT Norms Pro 14px, weight 500, line height 1.5.
- **label-md:** TT Norms Pro 18px, weight 700.

## Layout

Content is held in a 1408px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 12px, md 20px, lg 30px, xl 40px, full 9999px. The main button uses rounded.sm.

## Motion

Links and buttons change state in 150ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 40px tall, 16px padding, 18px label at weight 700.
- **button-secondary:** filled #D9D9D9, 40px tall.

## Do's and Don'ts

- Do set headlines at weight 400, not bold.
- Do keep body text at 14px with a 1.5 line height.
- Do keep #00C3FF for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't copy the HeyGen logo, illustrations, photos or wording, and don't present your product as made by or linked to HeyGen.

---

Unofficial. HeyGen is a trademark of its owner. These values describe how heygen.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
