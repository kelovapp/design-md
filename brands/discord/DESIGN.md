---
version: alpha
name: Discord
description: "Design tokens observed on the public home page of discord.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Discord."
colors:
  primary: "#FFFFFF"
  on-primary: "#000000"
  surface: "#1A2081"
  on-surface: "#FFFFFF"
typography:
  headline-display:
    fontFamily: ABC Ginto Nord
    fontSize: "56px"
    fontWeight: 700
    lineHeight: 0.86
    letterSpacing: "-0.01em"
  headline-lg:
    fontFamily: ABC Ginto Nord
    fontSize: "36px"
    fontWeight: 800
    lineHeight: 0.93
    letterSpacing: "-0.01em"
  body-lg:
    fontFamily: Abcgintodiscord
    fontSize: "20px"
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: "0.016em"
  label-md:
    fontFamily: Abcgintodiscord
    fontSize: "16px"
    fontWeight: 500
rounded:
  md: "12px"
spacing:
  container: "982px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "16px"
    padding: "10px 16px"
    height: "39px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "#5865F2"
    textColor: "#FFFFFF"
    rounded: "{rounded.md}"
    height: "65px"
---

# Discord

Values measured on [discord.com](https://discord.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/discord).

## Overview

A dark page: #FFFFFF text on #1A2081. ABC Ginto Nord for headlines, Abcgintodiscord for body text. The home page headline is 56px at weight 700, tracked in to -0.01em. No drop shadow on the home page.

## Colors

- **Primary (#FFFFFF):** fill of the main call-to-action button, label in #000000.
- **Surface (#1A2081) and on-surface (#FFFFFF):** page background and headline text. Contrast 13.4:1.

## Typography

Headline stack as served: `Abcgintodiscordnord, Arial, sans-serif`.
ABC Ginto Nord is Discord's own or a licensed typeface. Without a license, use the page's own fallback (Arial, sans-serif) or an open family of similar width.

- **headline-display:** ABC Ginto Nord 56px, weight 700, line height 0.86, tracking -0.01em.
- **headline-lg:** ABC Ginto Nord 36px, weight 800, line height 0.93, tracking -0.01em.
- **body-lg:** Abcgintodiscord 20px, weight 400, line height 1.3, tracking 0.016em.
- **label-md:** Abcgintodiscord 16px, weight 500.

## Layout

Content is held in a 982px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Flat. Hierarchy comes from background bands, not shadows.

## Shapes

Radii in use: md 12px. The main button uses 16px.

## Motion

Links and buttons change state in 300ms (`ease`).

## Components

- **button-primary:** 39px tall, 10px 16px padding, 16px label at weight 500.
- **button-secondary:** filled #5865F2, 65px tall.

## Do's and Don'ts

- Do set headlines at weight 700.
- Do tighten large headlines (-0.01em at 56px).
- Do set the paragraph under the headline larger than body text: 20px, line height 1.3.
- Do keep #FFFFFF for the main action on each screen.
- Don't add drop shadows to cards or buttons.
- Don't copy the Discord logo, illustrations, photos or wording, and don't present your product as made by or linked to Discord.

---

Unofficial. Discord is a trademark of its owner. These values describe how discord.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
