---
version: alpha
name: Slack
description: "Design tokens observed on the public home page of slack.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Slack."
colors:
  primary: "#730394"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#000000"
  on-surface-variant: "#181818"
  outline: "#F3F3F3"
typography:
  headline-display:
    fontFamily: Salesforce Avant Garde
    fontSize: "64px"
    fontWeight: 700
    lineHeight: 1.06
    letterSpacing: "-0.012em"
  headline-lg:
    fontFamily: Salesforce Avant Garde
    fontSize: "50px"
    fontWeight: 600
    lineHeight: 1.12
    letterSpacing: "-0.012em"
  headline-md:
    fontFamily: Salesforce Avant Garde
    fontSize: "24px"
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: "-0.004em"
  body-lg:
    fontFamily: Salesforce-Sans
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.56
  label-md:
    fontFamily: Salesforce-Sans
    fontSize: "14px"
    fontWeight: 700
rounded:
  sm: "4px"
  md: "16px"
  lg: "48px"
  full: "9999px"
spacing:
  container: "1230px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "19px 40px"
    height: "39px"
    typography: "{typography.label-md}"
---

# Slack

Values measured on [slack.com](https://slack.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/slack).

## Overview

A light page: #000000 text on #FFFFFF. Salesforce Avant Garde for headlines, Salesforce-Sans for body text. The home page headline is 64px at weight 700, tracked in to -0.012em. Some surfaces carry a shadow.

## Colors

- **Primary (#730394):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#000000):** page background and headline text. Contrast 21.0:1.
- **On-surface variant (#181818):** secondary text, 17.8:1 on the surface.
- **Outline (#F3F3F3):** most common border colour.

## Typography

Headline stack as served: `Salesforce-Avant-Garde, system-ui, -apple-system, blinkmacsystemfont, Segoe UI, roboto, He…`.
Salesforce Avant Garde is Slack's own or a licensed typeface. Without a license, use the page's own fallback (system-ui, -apple-system, blinkmacsystemfont) or an open family of similar width.

- **headline-display:** Salesforce Avant Garde 64px, weight 700, line height 1.06, tracking -0.012em.
- **headline-lg:** Salesforce Avant Garde 50px, weight 600, line height 1.12, tracking -0.012em.
- **headline-md:** Salesforce Avant Garde 24px, weight 700, line height 1.25, tracking -0.004em.
- **body-lg:** Salesforce-Sans 18px, weight 400, line height 1.56.
- **label-md:** Salesforce-Sans 14px, weight 700.

## Layout

Content is held in a 1230px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(0, 0, 0, 0.1) 0px 0px 16px 0px`.

## Shapes

Radii in use: sm 4px, md 16px, lg 48px, full 9999px. The main button uses rounded.sm.

## Motion

Links and buttons change state in 420ms (`cubic-bezier(0.165, 0.84, 0.44, 1)`).

## Components

- **button-primary:** 39px tall, 19px 40px padding, 14px label at weight 700.

## Do's and Don'ts

- Do set headlines at weight 700.
- Do tighten large headlines (-0.012em at 64px); leave body text at its default tracking.
- Do set the paragraph under the headline larger than body text: 18px, line height 1.56.
- Do keep #730394 for the main action on each screen.
- Don't round buttons past 4px.
- Don't copy the Slack logo, illustrations, photos or wording, and don't present your product as made by or linked to Slack.

---

Unofficial. Slack is a trademark of its owner. These values describe how slack.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
