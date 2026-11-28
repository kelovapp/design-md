---
version: alpha
name: n8n
description: "Design tokens observed on the public home page of n8n.io, read from computed CSS on 2026-11-28. Unofficial, not affiliated with n8n."
colors:
  primary: "#FFBCCA"
  on-primary: "#212121"
  surface: "#FAFAFA"
  on-surface: "#161616"
  on-surface-variant: "#616161"
  surface-container: "#F0F0F0"
  outline: "#D9D9D9"
typography:
  headline-display:
    fontFamily: n8n Baumer Uniwidth
    fontSize: "64px"
    fontWeight: 500
    lineHeight: 0.85
    letterSpacing: "-0.01em"
  headline-lg:
    fontFamily: n8n Baumer Uniwidth
    fontSize: "48px"
    fontWeight: 500
    lineHeight: 1
    letterSpacing: "-0.01em"
  headline-md:
    fontFamily: n8n Baumer Uniwidth
    fontSize: "24px"
    fontWeight: 500
    lineHeight: 1
  body-md:
    fontFamily: n8n Baumer Uniwidth
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.29
  label-md:
    fontFamily: n8n Baumer Mono
    fontSize: "14px"
    fontWeight: 400
rounded:
  sm: "5px"
  md: "8px"
  lg: "24px"
  xl: "100px"
  full: "9999px"
spacing:
  container: "1392px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    padding: "12px 16px"
    height: "42px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "#D9D9D9"
    textColor: "#161616"
    rounded: "{rounded.full}"
    height: "42px"
---

# n8n

Values measured on [n8n.io](https://n8n.io/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/n8n).

## Overview

A light page: #161616 text on #FAFAFA. One family, n8n Baumer Uniwidth, for headlines and body. The home page headline is 64px at weight 500, tracked in to -0.01em. Some surfaces carry a shadow.

## Colors

- **Primary (#FFBCCA):** fill of the main call-to-action button, label in #212121.
- **Surface (#FAFAFA) and on-surface (#161616):** page background and headline text. Contrast 17.3:1.
- **On-surface variant (#616161):** secondary text, 5.9:1 on the surface.
- **Surface container (#F0F0F0):** the second background, for bands and cards.
- **Outline (#D9D9D9):** most common border colour.

## Typography

Headline stack as served: `n8n Baumer Uniwidth, Helvetica, system-ui, -apple-system, sans-serif`.
n8n Baumer Uniwidth is n8n's own or a licensed typeface. Without a license, use the page's own fallback (Helvetica, system-ui, -apple-system) or an open family of similar width.

- **headline-display:** n8n Baumer Uniwidth 64px, weight 500, line height 0.85, tracking -0.01em.
- **headline-lg:** n8n Baumer Uniwidth 48px, weight 500, line height 1, tracking -0.01em.
- **headline-md:** n8n Baumer Uniwidth 24px, weight 500, line height 1.
- **body-md:** n8n Baumer Uniwidth 14px, weight 400, line height 1.29.
- **label-md:** n8n Baumer Mono 14px, weight 400.

## Layout

Content is held in a 1392px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(0, 0, 0, 0.35) 1px 2px 8px 0px`.

## Shapes

Radii in use: sm 5px, md 8px, lg 24px, xl 100px, full 9999px. The main button uses rounded.full.

## Motion

Links and buttons change state in 300ms (`cubic-bezier(0.4, 0, 0.2, 1)`).

## Components

- **button-primary:** 42px tall, 12px 16px padding, 14px label at weight 400.
- **button-secondary:** filled #D9D9D9, 42px tall.

## Do's and Don'ts

- Do set headlines at weight 500, not bold.
- Do tighten large headlines (-0.01em at 64px); leave body text at its default tracking.
- Do keep body text at 14px with a 1.29 line height.
- Do keep #FFBCCA for the main action on each screen.
- Do use fully rounded (pill) buttons.
- Don't copy the n8n logo, illustrations, photos or wording, and don't present your product as made by or linked to n8n.

---

Unofficial. n8n is a trademark of its owner. These values describe how n8n.io rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
