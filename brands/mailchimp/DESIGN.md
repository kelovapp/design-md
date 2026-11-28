---
version: alpha
name: Mailchimp
description: "Design tokens observed on the public home page of mailchimp.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Mailchimp."
colors:
  primary: "#FFE01B"
  on-primary: "#231E15"
  surface: "#FFFFFF"
  on-surface: "#000000"
  on-surface-variant: "#403B3B"
  surface-container: "#F5F5F5"
typography:
  headline-display:
    fontFamily: Means
    fontSize: "64px"
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: "-0.019em"
  headline-lg:
    fontFamily: Means
    fontSize: "40px"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: "-0.012em"
  headline-md:
    fontFamily: Tally
    fontSize: "23px"
    fontWeight: 400
    lineHeight: 1.3
  body-md:
    fontFamily: Tally
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1.35
  label-md:
    fontFamily: Tally
    fontSize: "13px"
    fontWeight: 700
rounded:
  sm: "4px"
  md: "10px"
  lg: "24px"
  xl: "26px"
spacing:
  container: "1280px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.xl}"
    padding: "12px 24px"
    height: "44px"
    typography: "{typography.label-md}"
---

# Mailchimp

Values measured on [mailchimp.com](https://mailchimp.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/mailchimp).

## Overview

A light page: #000000 text on #FFFFFF. Means for headlines, Tally for body text. The home page headline is 64px at weight 400, tracked in to -0.019em. Some surfaces carry a shadow.

## Colors

- **Primary (#FFE01B):** fill of the main call-to-action button, label in #231E15.
- **Surface (#FFFFFF) and on-surface (#000000):** page background and headline text. Contrast 21.0:1.
- **On-surface variant (#403B3B):** secondary text, 11.0:1 on the surface.
- **Surface container (#F5F5F5):** the second background, for bands and cards.

## Typography

Headline stack as served: `Means Web, Georgia, Times, Times New Roman, serif`.
Means is Mailchimp's own or a licensed typeface. Without a license, use the page's own fallback (Georgia, Times, Times New Roman) or an open family of similar width.

- **headline-display:** Means 64px, weight 400, line height 1.2, tracking -0.019em.
- **headline-lg:** Means 40px, weight 400, line height 1, tracking -0.012em.
- **headline-md:** Tally 23px, weight 400, line height 1.3.
- **body-md:** Tally 13px, weight 400, line height 1.35.
- **label-md:** Tally 13px, weight 700.

## Layout

Content is held in a 1280px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(0, 0, 0, 0.086) 0px 15.547px 44px 0px`.

## Shapes

Radii in use: sm 4px, md 10px, lg 24px, xl 26px. The main button uses rounded.xl.

## Motion

Links and buttons change state in 200ms (`ease`).

## Components

- **button-primary:** 44px tall, 12px 24px padding, 13px label at weight 700.

## Do's and Don'ts

- Do set headlines at weight 400, not bold.
- Do tighten large headlines (-0.019em at 64px); leave body text at its default tracking.
- Do keep body text at 13px with a 1.35 line height.
- Do keep #FFE01B for the main action on each screen.
- Don't copy the Mailchimp logo, illustrations, photos or wording, and don't present your product as made by or linked to Mailchimp.

---

Unofficial. Mailchimp is a trademark of its owner. These values describe how mailchimp.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
