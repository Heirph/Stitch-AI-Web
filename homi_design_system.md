---
name: "HOMI Architectural Design System"
description: "Minimalist architectural SaaS design system for HOMI — AI-powered exterior house design, 3D massing, and community discovery."
---

## Overview

HOMI ("Design • Build • Live Better") is an AI-powered exterior house design platform combining the precision of a modern architecture studio with the clarity of a contemporary SaaS workspace. The interface feels spacious, trustworthy, and editorial—relying on crisp architectural photography, neutral stone-white surfaces (`#F7F7F5`), deep structural charcoal (`#25272B`), and deliberate orange accents (`#FF9D24`) reserved for primary actions and active states.

**Do's and Don'ts:**
- **Do** prioritize large architectural photography, generous whitespace, and crisp 1px structural borders (`#E5E5E5`).
- **Do** use Charcoal (`#25272B`) for primary typography, navigation, and structural anchors, and Orange (`#FF9D24`) exclusively for primary CTAs, active indicators, and key interactive highlights.
- **Do** keep all 3D exterior house previews focused strictly on exterior architecture (massing, facades, materials, roofs, landscaping)—never interior rooms or furniture.
- **Don't** use excessive gradients, glassmorphism (`backdrop-blur`), neon glows, cartoon illustrations, or generic chatbot chrome.

## Colors

The palette is anchored by HOMI's exact brand identity: Primary Charcoal (`#25272B`), Primary Orange (`#FF9D24`), Pure White (`#FFFFFF`), Warm Architectural Background (`#F7F7F5`), Light Gray (`#F0F1F2`), Crisp Border (`#E5E5E5`), and Secondary Text (`#777777`).

```yaml
colors:
  primary: "#25272B"
  on-primary: "#FFFFFF"
  primary-charcoal: "#25272B"
  primary-orange: "#FF9D24"
  accent: "#FF9D24"
  on-accent: "#25272B"
  accent-hover: "#E68A19"
  accent-soft: "#FFEEE1"
  on-accent-soft: "#693C00"
  background: "#F7F7F5"
  on-background: "#25272B"
  surface: "#FFFFFF"
  on-surface: "#25272B"
  surface-muted: "#F0F1F2"
  on-surface-muted: "#25272B"
  border: "#E5E5E5"
  border-strong: "#C6C6CB"
  secondary-text: "#777777"
  text-muted: "#5D5E63"
  charcoal: "#25272B"
  on-charcoal: "#FFFFFF"
  charcoal-elevated: "#2E3035"
  on-charcoal-elevated: "#F0F1F2"
  charcoal-border: "#45474B"
  charcoal-muted: "#AAABB0"
  success: "#1F7A4C"
  on-success: "#FFFFFF"
  success-container: "#E6F4EC"
  on-success-container: "#134E30"
  warning: "#B86E00"
  on-warning: "#161616"
  warning-container: "#FFF4E0"
  on-warning-container: "#693C00"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
  error-container: "#FFDAD6"
  on-error-container: "#410002"
```

## Typography

**Manrope** drives display and section headings with geometric architectural precision. **Inter** handles all navigation, UI controls, and editorial descriptions for crisp legibility at every scale. **Source Code Pro** is used for technical dimensions, version tags, and coordinates.

```yaml
typography:
  display-lg:
    fontFamily: "Manrope"
    fontSize: 52px
    fontWeight: 700
    lineHeight: 58px
    letterSpacing: -1px
  display-lg-mobile:
    fontFamily: "Manrope"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-xl:
    fontFamily: "Manrope"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 46px
    letterSpacing: -0.75px
  headline-xl-mobile:
    fontFamily: "Manrope"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.4px
  headline-lg:
    fontFamily: "Manrope"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-md:
    fontFamily: "Manrope"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 30px
    letterSpacing: -0.25px
  headline-sm:
    fontFamily: "Manrope"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: -0.1px
  title-lg:
    fontFamily: "Manrope"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
  label-md:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
  label-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
  mono-sm:
    fontFamily: "Source Code Pro"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

HOMI uses a **12-column responsive grid** (`max-w-7xl` / `1280px–1440px` container) for editorial discovery pages and a **full-bleed three-panel workspace** (`240px` sidebar, `380px` AI chat, fluid `3D Viewport`) for the AI Studio. Layouts adapt cleanly across `1440px` (Desktop), `1280px` (Laptop), `768px` (Tablet), and `375px` (Mobile).

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy is conveyed primarily through **tonal surface contrast** (`#F7F7F5` canvas against `#FFFFFF` cards and `#F0F1F2` controls) and **crisp 1px borders** (`#E5E5E5`). Interactive cards lift subtly on hover with a quiet architectural shadow; heavy drop shadows and frosted-glass blurs are avoided.

## Shapes

Corner radii are measured and architectural—clean `8px`–`12px` radii for controls, inputs, and cards, with `16px` for modal containers and `9999px` for filter chips and avatars.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are crisp, tactile, and restrained. Buttons and cards respond within `150ms` using `ease-out`, while modal and drawer surfaces enter smoothly over `220ms`. Only `transform`, `opacity`, and color properties are animated.

```yaml
motion:
  state-change:
    duration: 150ms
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

- **Tone of voice:** Calm, architectural, encouraging, and precise. Avoid hype or generic AI buzzwords.
- **Capitalisation:** Title Case for primary headlines and navigation items; Sentence case for descriptions, subtitles, and helper copy.
- **Terminology:** Use "concept", "3D model", "exterior", "massing", and "project"—never "interior room", "floorplan furniture", or "bot".
- **Button labels:** Clear action verbs ("Start Designing", "Explore Projects", "Publish Project", "Copy Link").

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Modal** → `@components/modal.html` — `modal-standard`, `modal-alert`, `modal-drawer`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
