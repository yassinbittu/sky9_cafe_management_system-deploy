---
name: "SKY9 Cafe & Bistro — Hospitality Design System"
description: "Warm espresso, metallic copper, and ivory hospitality design system uniting a luxurious mobile QR dining experience with high-clarity operational dashboards."
---

## Overview

SKY9 CAFE & BISTRO (Hanamkonda, Warangal) blends artisanal cafe warmth with modern hospitality precision. The system serves two distinct contexts from one cohesive brand core:

- **Customer QR Dining Experience (Mobile-First):** Luxurious, editorial, and atmospheric. Built on rich espresso and dark chocolate surfaces (`#382018`, `#24140F`), framed by subtle copper-gold hairlines (`#D99555`, `#C87842`), and set in **Libre Bodoni** editorial serif headings paired with **Manrope** body copy.
- **Captain & Admin Dashboards (Desktop/Tablet):** Crisp, scannable, operational SaaS clarity. Uses a dark chocolate navigation sidebar (`#24140F`) anchored against warm cream and ivory content surfaces (`#F5E9D7`, `#FFF9F0`) with copper primary actions (`#A95027`) and **Manrope** + **Geist Mono** tabular typography.

## Colors

Brand colors are preserved verbatim from the SKY9 CAFE & BISTRO identity. Every foreground `on-` token is paired for WCAG AA contrast against its surface.

```yaml
colors:
  primary: "#382018"
  on-primary: "#FFF9F0"
  dark-chocolate: "#24140F"
  on-dark-chocolate: "#FFF9F0"
  secondary-brown: "#583024"
  on-secondary-brown: "#FFF9F0"
  copper: "#A95027"
  on-copper: "#FFF9F0"
  metallic-copper: "#C87842"
  on-metallic-copper: "#24140F"
  warm-gold: "#D99555"
  on-warm-gold: "#24140F"
  light-gold: "#E8B77E"
  on-light-gold: "#24140F"
  cream: "#F5E9D7"
  on-cream: "#24140F"
  ivory: "#FFF9F0"
  on-ivory: "#24140F"
  surface: "#F5E9D7"
  on-surface: "#24140F"
  surface-card: "#FFF9F0"
  on-surface-card: "#24140F"
  surface-muted: "#EDE1CF"
  on-surface-muted: "#504441"
  outline: "#827470"
  outline-subtle: "#D0C5B4"
  success: "#278653"
  on-success: "#FFFEFB"
  pending: "#D99B36"
  on-pending: "#24140F"
  error: "#C84A3A"
  on-error: "#FFFBF4"
```

## Typography

**Libre Bodoni** delivers refined editorial serif presence for customer-facing titles and dish headings. **Manrope** powers all body copy, dashboard tables, and operational controls with crisp legibility. **Geist Mono** handles order numbers (`ORD-001`), KOT IDs (`KOT-001`), table numbers, and currency alignment (`tabular-nums`).

```yaml
typography:
  display-lg:
    fontFamily: "Libre Bodoni"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 52px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Libre Bodoni"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Libre Bodoni"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 44px
    letterSpacing: -0.25px
  headline-lg-mobile:
    fontFamily: "Libre Bodoni"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.15px
  headline-md:
    fontFamily: "Manrope"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.2px
  headline-sm:
    fontFamily: "Manrope"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: -0.1px
  title-md:
    fontFamily: "Manrope"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-md:
    fontFamily: "Manrope"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Manrope"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 19px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Manrope"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Manrope"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.3px
  mono-md:
    fontFamily: "Geist Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

A strict 4px/8px spatial rhythm governs both mobile and desktop layouts:

- **Customer Mobile (`390px`):** Fluid single-column grid with `16px` horizontal page margins, `16px` card gaps, and a fixed bottom action dock where cart/order totals are active.
- **Captain & Admin Dashboards (`1280px+`):** Persistent `260px` dark chocolate sidebar (`#24140F`) paired with a `12-column` fluid content area on `#F5E9D7` cream, `24px` page padding, and `20px`–`24px` grid gutters.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 40px
  page-margin: 24px
```

## Elevation & Depth

Depth is conveyed through warm tonal layering rather than heavy drop shadows:

- On dark customer surfaces (`#382018` / `#24140F`), cards step slightly lighter (`#583024`) with subtle `1px` copper-gold borders (`#C87842` / `#D99555` at low opacity).
- On light operational dashboards (`#F5E9D7`), elevated cards sit on `#FFF9F0` ivory with crisp `1px` `#D0C5B4` borders and minimal warm ambient shadow.

## Shapes

Subtle, refined rounded corners balance hospitality warmth with SaaS precision. Pills (`9999px`) are reserved for category filters, status badges, and table number chips.

```yaml
rounded:
  sm: 6px
  DEFAULT: 10px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are crisp, tactile, and restrained—never decorative.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Customer Voice:** Warm, inviting, and culinary—concise dish descriptions, INR (`₹`) pricing, clear Veg/Non-Veg indicators, and reassuring order status updates.
- **Operational Voice:** Direct, scannable, and action-oriented—verb-led buttons (`Confirm Order`, `Mark Collected`, `Generate Manager KOT`), tabular timestamps, and unambiguous department labels (`Main Kitchen`, `Coffee Bar`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Modal** → `@components/modal.html` — `modal-standard`, `modal-alert`, `modal-drawer`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
