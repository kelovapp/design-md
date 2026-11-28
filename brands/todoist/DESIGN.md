---
version: alpha
name: Todoist
description: "Design tokens observed on the public home page of todoist.com, read from computed CSS on 2026-11-28. Unofficial, not affiliated with Todoist."
colors:
  primary: "#E44232"
  on-primary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#25221E"
  on-surface-variant: "#6F6D6B"
typography:
  headline-display:
    fontFamily: Graphik
    fontSize: "55px"
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: "-0.01em"
  headline-lg:
    fontFamily: Graphik
    fontSize: "38px"
    fontWeight: 600
    lineHeight: 1.28
    letterSpacing: "-0.005em"
  body-md:
    fontFamily: Helvetica
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.25
  label-md:
    fontFamily: Graphik
    fontSize: "15.5px"
    fontWeight: 600
rounded:
  sm: "8px"
  md: "10px"
  lg: "15px"
spacing:
  container: "1088px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "9px 14px"
    height: "39px"
    typography: "{typography.label-md}"
  button-secondary:
    backgroundColor: "#949391"
    textColor: "#FFFFFF"
    rounded: "{rounded.sm}"
    height: "39px"
---

# Todoist

Values measured on [todoist.com](https://todoist.com/) with a headless browser on 2026-11-28: computed styles of the visible elements, light color scheme, 1440 × 900 viewport. Screens of this site, page by page, are on [Lookjar](https://lookjar.com/brands/todoist).

## Overview

A light page: #25221E text on #FFFFFF. Graphik for headlines, Helvetica for body text. The home page headline is 55px at weight 600, tracked in to -0.01em. Some surfaces carry a shadow.

## Colors

- **Primary (#E44232):** fill of the main call-to-action button, label in #FFFFFF.
- **Surface (#FFFFFF) and on-surface (#25221E):** page background and headline text. Contrast 15.8:1.
- **On-surface variant (#6F6D6B):** secondary text, 5.2:1 on the surface.

## Typography

Headline stack as served: `Graphik-1bbd4a4c7a2fb472, Graphik-1bbd4a4c7a2fb472 fallback: Arial, Helvetica Neue, Helvet…`.
Graphik is Todoist's own or a licensed typeface. Without a license, use the page's own fallback (Helvetica Neue, Helvetica, Arial) or an open family of similar width.

- **headline-display:** Graphik 55px, weight 600, line height 1.15, tracking -0.01em.
- **headline-lg:** Graphik 38px, weight 600, line height 1.28, tracking -0.005em.
- **body-md:** Helvetica 16px, weight 400, line height 1.25.
- **label-md:** Graphik 15.5px, weight 600.

## Layout

Content is held in a 1088px column (the most common `max-width` between 900 and 1600px).

## Elevation & Depth

Shadow seen most often: `rgba(37, 34, 30, 0.04) 0px 1px 0px 0px`.

## Shapes

Radii in use: sm 8px, md 10px, lg 15px. The main button uses rounded.sm.

## Motion

Links and buttons change state in 150ms (`cubic-bezier(0.2, 0.8, 0.2, 1)`).

## Components

- **button-primary:** 39px tall, 9px 14px padding, 15.5px label at weight 600.
- **button-secondary:** filled #949391, 39px tall.

## Do's and Don'ts

- Do set headlines at weight 600.
- Do tighten large headlines (-0.01em at 55px); leave body text at its default tracking.
- Do keep body text at 16px with a 1.25 line height.
- Do keep #E44232 for the main action on each screen.
- Don't round buttons past 8px.
- Don't copy the Todoist logo, illustrations, photos or wording, and don't present your product as made by or linked to Todoist.

---

Unofficial. Todoist is a trademark of its owner. These values describe how todoist.com rendered publicly on 2026-11-28 and can change at any time. [Report a wrong value](https://github.com/kelovapp/design-md/issues).
