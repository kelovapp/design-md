---
version: alpha
name: PostHog
description: "Design tokens observed on the public home page of posthog.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with PostHog."
colors:
  primary: "#CD8407"
  on-primary: "#23251D"
  surface: "#EEEFE9"
  on-surface: "#111827"
  on-surface-variant: "#374151"
  surface-container: "#D3DAC6"
  outline: "#BFC1B7"
typography:
  headline-display:
    fontFamily: RoundHog
    fontSize: "36px"
    fontWeight: 800
    lineHeight: 1.11
    letterSpacing: "-0.025em"
  headline-lg:
    fontFamily: RoundHog
    fontSize: "24px"
    fontWeight: 700
    lineHeight: 1.33
    letterSpacing: "-0.025em"
  body-md:
    fontFamily: RoundHog
    fontSize: "17px"
    fontWeight: 500
    lineHeight: 1.5
  label-md:
    fontFamily: RoundHog
    fontSize: "16px"
    fontWeight: 400
rounded:
  sm: "4px"
  md: "6px"
  lg: "20px"
  full: "9999px"
spacing:
  container: "1200px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "0px"
    height: "32px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "#EB9D2A"
    textColor: "#111111"
    rounded: "8px"
    height: "47px"
---

# PostHog

Values measured on [posthog.com](https://posthog.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/posthog).

## Overview

A light page: #111827 text on #EEEFE9. One family, RoundHog, for headlines and body. The home page headline is 36px at weight 800, tracked in to -0.025em. No drop shadow on the home page.

## Colors

- **Primary (#CD8407):** fill of the main call-to-action button, label in #23251D.
- **Surface (#EEEFE9) and on-surface (#111827):** page background and headline text. Contrast 15.3:1.
- **On-surface variant (#374151):** secondary text, 8.9:1 on the surface.
- **Surface container (#D3DAC6):** the second background, for bands and cards.
- **Outline (#BFC1B7):** most common border colour.

## Typography

Headline stack as served: `RoundHog, sans-serif`.
RoundHog is PostHog's own or a licensed typeface. Without a license, use the page's own fallback (sans-serif) or an open family of similar width.

- **headline-display:** RoundHog 36px, weight 800, line height 1.11, tracking -0.025em.
- **headline-lg:** RoundHog 24px, weight 700, line height 1.33, tracking -0.025em.
- **body-md:** RoundHog 17px, weight 500, line height 1.5.
- **label-md:** RoundHog 16px, weight 400.

## Layout

Content is held in a 1200px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands and 1px borders, not shadows.

## Shapes

Radii in use: sm 4px, md 6px, lg 20px, full 9999px. The main button uses rounded.md.

## Motion

Links and buttons change state in 150ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 32px tall, 0px padding, 16px label at weight 400.
- **button-secondary:** outlined, #B17816 border, 47px tall.

## Do's and Don'ts

- Do set headlines at weight 800.
- Do tighten large headlines (-0.025em at 36px); leave body text at its default tracking.
- Do keep body text at 17px with a 1.5 line height.
- Do keep #CD8407 for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't round buttons past 6px.
- Don't copy the PostHog logo, illustrations, photos or wording, and don't present your product as made by or linked to PostHog.

---

Unofficial. PostHog is a trademark of its owner. These values describe how posthog.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
