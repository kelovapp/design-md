---
version: alpha
name: ElevenLabs
description: "Design tokens observed on the public home page of elevenlabs.io, read from computed CSS on 2026-11-28. Unofficial, not affiliated with ElevenLabs."
colors:
  primary: "#000000"
  on-primary: "#FFFFFF"
  surface: "#FDFCFC"
  on-surface: "#000000"
  on-surface-variant: "#777169"
  surface-container: "#F5F3F1"
  outline: "#EBE8E4"
typography:
  headline-display:
    fontFamily: Waldenburg
    fontSize: "44px"
    fontWeight: 300
    lineHeight: 1.09
    letterSpacing: "-0.02em"
  body-lg:
    fontFamily: Inter
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.6
  label-md:
    fontFamily: Inter
    fontSize: "15px"
    fontWeight: 400
rounded:
  sm: "12px"
  md: "16px"
  lg: "20px"
  xl: "24px"
  full: "9999px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    padding: "16px"
    height: "40px"
    typography: "{typography.label-md}"
omitted:
  - section: spacing
    reason: No content width could be read on the home page.
---

# ElevenLabs

Values measured on [elevenlabs.io](https://elevenlabs.io/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/elevenlabs).

## Overview

A light page: #000000 text on #FDFCFC. Waldenburg for headlines, Inter for body text. The home page headline is 44px at weight 300, tracked in to -0.02em. No drop shadow on the home page.

## Colors

- **Primary (#000000):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FDFCFC) and on-surface (#000000):** page background and headline text. Contrast 20.5:1.
- **On-surface variant (#777169):** secondary text, 4.7:1 on the surface.
- **Surface container (#F5F3F1):** the second background, for bands and cards.
- **Outline (#EBE8E4):** most common border colour.

## Typography

Headline stack as served: `Waldenburg, Waldenburg Fallback`.
Waldenburg is ElevenLabs's own or a licensed typeface. Without a license, use the page's own fallback or an open family of similar width.

- **headline-display:** Waldenburg 44px, weight 300, line height 1.09, tracking -0.02em.
- **body-lg:** Inter 18px, weight 400, line height 1.6.
- **label-md:** Inter 15px, weight 400.

## Layout

No fixed content width was found; the page runs to the viewport edges.

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 12px, md 16px, lg 20px, xl 24px, full 9999px. The main button uses rounded.full.

## Motion

Links and buttons change state in 150ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 40px tall, 16px padding, 15px label at weight 400.

## Do's and Don'ts

- Do set headlines at weight 300, not bold.
- Do tighten large headlines (-0.02em at 44px); leave body text at its default tracking.
- Do set the paragraph under the headline larger than body text: 18px, line height 1.6.
- Do keep #000000 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Do use fully rounded (pill) buttons.
- Don't copy the ElevenLabs logo, illustrations, photos or wording, and don't present your product as made by or linked to ElevenLabs.

---

Unofficial. ElevenLabs is a trademark of its owner. These values describe how elevenlabs.io rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
