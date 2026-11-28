---
version: alpha
name: DeepL
description: "Design tokens observed on the public home page of deepl.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with DeepL."
colors:
  primary: "#0F2B46"
  on-primary: "#F5F5F5"
  surface: "#F5F5F5"
  on-surface: "#292929"
  surface-container: "#FFFFFF"
  outline: "#FFFFFF"
typography:
  headline-display:
    fontFamily: robotoLatin
    fontSize: "48px"
    fontWeight: 300
    lineHeight: 1.2
  headline-lg:
    fontFamily: robotoLatin
    fontSize: "36px"
    fontWeight: 300
    lineHeight: 1.11
  body-lg:
    fontFamily: robotoLatin
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.4
  label-md:
    fontFamily: robotoLatin
    fontSize: "16px"
    fontWeight: 600
rounded:
  sm: "4px"
  md: "8px"
  lg: "12px"
  xl: "40px"
  full: "9999px"
spacing:
  container: "1400px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "8px 16px"
    height: "40px"
    typography: "{typography.label-md}"
---

# DeepL

Values measured on [deepl.com](https://deepl.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/deepl).

## Overview

A light page: #292929 text on #F5F5F5. One family, robotoLatin, for headlines and body. The home page headline is 48px at weight 300. No drop shadow on the home page.

## Colors

- **Primary (#0F2B46):** fill of the main call-to-action button, label in #F5F5F5.
- **Surface (#F5F5F5) and on-surface (#292929):** page background and headline text. Contrast 13.3:1.
- **Surface container (#FFFFFF):** the second background, for bands and cards.
- **Outline (#FFFFFF):** most common border colour.

## Typography

Headline stack as served: `robotoLatin, robotoLatin Fallback, sans-serif`.
robotoLatin is DeepL's own or a licensed typeface. Without a license, use the page's own fallback (sans-serif) or an open family of similar width.

- **headline-display:** robotoLatin 48px, weight 300, line height 1.2.
- **headline-lg:** robotoLatin 36px, weight 300, line height 1.11.
- **body-lg:** robotoLatin 18px, weight 400, line height 1.4.
- **label-md:** robotoLatin 16px, weight 600.

## Layout

Content is held in a 1400px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 4px, md 8px, lg 12px, xl 40px, full 9999px. The main button uses rounded.md.

## Motion

Links and buttons change state in 150ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 40px tall, 8px 16px padding, 16px label at weight 600.

## Do's and Don'ts

- Do set headlines at weight 300, not bold.
- Do set the paragraph under the headline larger than body text: 18px, line height 1.4.
- Do keep #0F2B46 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't round buttons past 8px.
- Don't copy the DeepL logo, illustrations, photos or wording, and don't present your product as made by or linked to DeepL.

---

Unofficial. DeepL is a trademark of its owner. These values describe how deepl.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
