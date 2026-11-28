---
version: alpha
name: LangChain
description: "Design tokens observed on the public home page of langchain.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with LangChain."
colors:
  primary: "#E5F4FF"
  on-primary: "#030710"
  surface: "#030710"
  on-surface: "#F2FAFF"
  on-surface-variant: "#CCE9FF"
  outline: "#2F4B68"
typography:
  headline-display:
    fontFamily: TWK Lausanne
    fontSize: "72px"
    fontWeight: 200
    lineHeight: 1.1
    letterSpacing: "-0.03em"
  headline-lg:
    fontFamily: TWK Lausanne
    fontSize: "56px"
    fontWeight: 300
    lineHeight: 1.1
    letterSpacing: "-0.015em"
  label-md:
    fontFamily: Aeonik
    fontSize: "14px"
    fontWeight: 400
rounded:
  sm: "6px"
  md: "16px"
  full: "9999px"
spacing:
  container: "1416px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "12px 24px"
    height: "48px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "#CCE9FF"
    rounded: "{rounded.sm}"
    height: "48px"
  input-field:
    backgroundColor: "#030710"
    rounded: "{rounded.sm}"
    height: "44px"
---

# LangChain

Values measured on [langchain.com](https://langchain.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/langchain).

## Overview

A dark page: #F2FAFF text on #030710. One family, TWK Lausanne, for headlines and body. The home page headline is 72px at weight 200, tracked in to -0.03em. Some surfaces carry a shadow.

## Colors

- **Primary (#E5F4FF):** fill of the main call-to-action button, label in #030710.
- **Surface (#030710) and on-surface (#F2FAFF):** page background and headline text. Contrast 19.1:1.
- **On-surface variant (#CCE9FF):** secondary text, 16.0:1 on the surface.
- **Outline (#2F4B68):** most common border colour.

## Typography

Headline stack as served: `Twklausanne, Tahoma, sans-serif`.
TWK Lausanne is LangChain's own or a licensed typeface. Without a license, use the page's own fallback (Tahoma, sans-serif) or an open family of similar width.

- **headline-display:** TWK Lausanne 72px, weight 200, line height 1.1, tracking -0.03em.
- **headline-lg:** TWK Lausanne 56px, weight 300, line height 1.1, tracking -0.015em.
- **label-md:** Aeonik 14px, weight 400.

## Layout

Content is held in a 1416px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(90, 150, 240, 0.28) 0px 34px 90px -34px`.

## Shapes

Radii in use: sm 6px, md 16px, full 9999px. The main button uses rounded.sm.

## Motion

Links and buttons change state in 300ms (`ease`).

## Components

- **button-primary:** 48px tall, 12px 24px padding, 14px label at weight 400.
- **button-secondary:** outlined, #2F4B68 border, 48px tall.
- **input-field:** 44px tall, 1px border.

## Do's and Don'ts

- Do set headlines at weight 200, not bold.
- Do tighten large headlines (-0.03em at 72px).
- Do keep #E5F4FF for the main action on each screen.
- Don't round buttons past 6px.
- Don't copy the LangChain logo, illustrations, photos or wording, and don't present your product as made by or linked to LangChain.

---

Unofficial. LangChain is a trademark of its owner. These values describe how langchain.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
