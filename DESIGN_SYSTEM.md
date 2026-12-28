---
name: "EduQuest English"
description: "A vibrant, tactile, and motivating design system for EduQuest English, pairing deep navy and royal purple with ocean blue and emerald green."
---

## Overview

EduQuest English is a gamified English learning platform built for learners of all ages—from curious young students to adult beginners building everyday confidence. The visual language is **Tactile & Dimensional Modern**: rounded cards with subtle surface gradients, crisp bottom-lip dimensional buttons that feel rewarding to tap, soft ambient shadows, and clear progress feedback.

Rather than stark minimalism, EduQuest English embraces lively density—rich status headers, clear progress bars, and motivating milestone markers—while keeping every touch target generous and every label effortless to scan on mobile screens.

## Colors

The palette blends a **Royal Purple** primary with **Deep Navy** structural anchors, **Ocean Blue** interactive accents, and **Emerald Green** mastery indicators. Light surfaces (`#F9F9FF`) keep lessons bright and welcoming, while Deep Navy (`#111C2D`) hero banners and cards create rich contrast and soft-lit depth.

- **Primary (Royal Purple):** Drives primary calls to action, active learning states, and brand identity.
- **Secondary (Ocean Blue):** Highlights video lessons, secondary actions, and informational badges.
- **Tertiary (Emerald Green):** Signals completed lessons, mastery progress, and earned milestones.
- **Deep Navy & Amber:** Deep Navy anchors hero dashboards and active path headers; warm Amber highlights daily streaks and XP rewards.

```yaml
colors:
  brand-purple: "#5B21B6"
  brand-purple-deep: "#3F008D"
  brand-purple-soft: "#EBDDFF"
  brand-navy: "#111C2D"
  brand-navy-elevated: "#1F2A3C"
  brand-blue: "#1D4ED8"
  brand-blue-soft: "#DCE1FF"
  brand-green: "#006C4A"
  brand-green-bright: "#00885F"
  brand-green-soft: "#BEFFDC"
  streak-amber: "#B45309"
  streak-amber-soft: "#FEF3C7"
  xp-gold: "#D97706"
  light:
    primary: "#420093"
    on-primary: "#FFFFFF"
    primary-container: "#5B21B6"
    on-primary-container: "#EBDDFF"
    secondary: "#1D4ED8"
    on-secondary: "#FFFFFF"
    secondary-container: "#DCE1FF"
    on-secondary-container: "#001551"
    tertiary: "#005137"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#BEFFDC"
    on-tertiary-container: "#002114"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F9F9FF"
    on-background: "#111C2D"
    surface: "#F9F9FF"
    surface-dim: "#CFDAF2"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F0F3FF"
    surface-container: "#E7EEFF"
    surface-container-high: "#DEE8FF"
    surface-container-highest: "#D8E3FB"
    on-surface: "#111C2D"
    surface-variant: "#E8DFF2"
    on-surface-variant: "#4A4453"
    outline: "#7B7485"
    outline-variant: "#CCC3D6"
    inverse-surface: "#263143"
    inverse-on-surface: "#ECF1FF"
    inverse-primary: "#D3BBFF"
    shadow: "#111C2D"
    scrim: "#000000"
  dark:
    primary: "#D3BBFF"
    on-primary: "#3F008D"
    primary-container: "#5B21B6"
    on-primary-container: "#EBDDFF"
    secondary: "#B7C4FF"
    on-secondary: "#002682"
    secondary-container: "#0040CB"
    on-secondary-container: "#DCE1FF"
    tertiary: "#68DBA9"
    on-tertiary: "#003825"
    tertiary-container: "#005439"
    on-tertiary-container: "#BEFFDC"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#081425"
    on-background: "#D8E3FB"
    surface: "#081425"
    surface-dim: "#081425"
    surface-bright: "#2F3A4C"
    surface-container-lowest: "#040E1F"
    surface-container-low: "#111C2D"
    surface-container: "#152031"
    surface-container-high: "#1F2A3C"
    surface-container-highest: "#2A3548"
    on-surface: "#D8E3FB"
    surface-variant: "#4A4453"
    on-surface-variant: "#CCC3D6"
    outline: "#958E9F"
    outline-variant: "#4A4453"
    inverse-surface: "#D8E3FB"
    inverse-on-surface: "#263143"
    inverse-primary: "#713DCC"
    shadow: "#000000"
    scrim: "#000000"
```

## Typography

EduQuest English pairs **Alata** for friendly, geometric headlines with **Instrument Sans** for crisp, highly legible body copy, labels, and lesson descriptions. **Source Code Pro** is reserved for CEFR level codes, XP counters, and numeric lesson identifiers.

```yaml
typography:
  display-lg:
    fontFamily: "Alata"
    fontSize: 36px
    fontWeight: 400
    lineHeight: 42px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Alata"
    fontSize: 28px
    fontWeight: 400
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Alata"
    fontSize: 24px
    fontWeight: 400
    lineHeight: 30px
    letterSpacing: -0.2px
  headline-md:
    fontFamily: "Alata"
    fontSize: 20px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: -0.1px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 17px
    fontWeight: 700
    lineHeight: 22px
    letterSpacing: 0px
  title-sm:
    fontFamily: "Instrument Sans"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Instrument Sans"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 18px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 700
    lineHeight: 14px
    letterSpacing: 0.3px
  mono-sm:
    fontFamily: "Source Code Pro"
    fontSize: 12px
    fontWeight: 700
    lineHeight: 16px
    letterSpacing: 0.2px
```

## Layout & Spacing

Mobile-first single-column layout (`390px` base viewport, scaling cleanly up to `480px` centered app container on larger screens) with a `4px` base spacing grid. Page horizontal margins stay at `16px` (`gutter-md`), card internal padding sits at `16px`–`20px`, and vertical rhythm between sections uses `20px`–`24px`. Interactive touch targets maintain a minimum `44px` height.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 20px
  gutter-xl: 24px
  section: 32px
  page-margin: 16px
```

## Elevation & Depth

Hierarchy is built with **Tactile Dimensionality & Soft-Lit Tonal Layers**:
- **Cards & Lesson Nodes:** Rest on `surface-container-lowest` (`#FFFFFF`) or Deep Navy (`brand-navy`) with subtle `1px` tonal borders (`outline-variant`) and soft, diffused navy-tinted shadows (`0 8px 24px -6px rgba(17, 28, 45, 0.10)`).
- **Dimensional Buttons & Path Nodes:** Feature a crisp `4px` bottom lip (`border-b-4`) in a darker shade of their fill color, compressing on `:active` (`translate-y-0.5`) for physical, game-like feedback.
- **Soft Lighting:** Hero containers and active unit cards use subtle diagonal gradients (`from-brand-navy via-brand-purple-deep to-brand-purple`) with soft radial highlights to evoke depth without harsh neon glow.

## Shapes

Generous, friendly curvature across all surfaces. Cards use `20px` (`xl`), inner badges and progress tracks use `12px` (`md`) or pill (`full`), and primary dimensional buttons use `16px` (`lg`).

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 14px
  lg: 16px
  xl: 20px
  2xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Motion feels springy, responsive, and rewarding. Button presses snap in `100ms` (`translate-y-0.5`), progress bars and card hovers ease smoothly in `220ms`, and the current active lesson node pulses gently with a soft ring so the learner's eye lands immediately on their next step. All animations respect `prefers-reduced-motion` and animate only `transform` and `opacity`.

```yaml
motion:
  press:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  card-hover:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  node-pulse:
    duration: 2200ms
    delay: 0ms
    timingFunction: ease-in-out
```

## Voice & Content Strategy

- **Tone of voice:** Encouraging, clear, and upbeat without being childish. Short, action-oriented prompts ("Ready for your next quest?", "Continue Learning", "Start Lesson 1.3").
- **Capitalisation:** Title Case for Unit titles, Lesson titles, and primary CTA buttons; Sentence case for descriptions and supportive microcopy.
- **Terminology:** Always use **Unit**, **Lesson**, **XP**, **Streak**, and **CEFR Level** consistently across all screens.
- **Numbers:** Use `tabular-nums` for XP totals, streak day counts, lesson numbers (`1.1`–`1.5`), and completion percentages.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
