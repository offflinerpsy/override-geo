# Block 3: Scroll-Pinned Value Story — Design Doc

**Date:** 2026-03-05
**Status:** Approved
**Inspiration:** AthenaHQ.ai 3rd block (Lottie animations, scroll-pinned features)
**Approach:** Pure CSS/JS (no After Effects / Lottie needed)

## Overview

Replace current Block 3 (Value Tabs with Audit/Optimize/Dominate click-tabs) with a scroll-pinned story section. As user scrolls, the section stays pinned while content transitions through 3 states. Left side: feature text cards. Right side: animated dashboard that morphs between states.

## Layout

- **Container:** `.value-story` wrapper = 300vh height
- **Pinned inner:** `.value-story-inner` = 100vh, pinned via GSAP ScrollTrigger
- **Split:** 40% text (left) / 60% dashboard (right)
- **Progress dots:** Bottom-left, showing current state (1/2/3)

## Scroll States

| Scroll % | State | Color | Score | Theme |
|----------|-------|-------|-------|-------|
| 0-33% | Discover | Red (#EF4444) | 14/100 | Everything broken |
| 33-66% | Optimize | Purple (#4F39F6) | 52/100 | Work in progress |
| 66-100% | Dominate | Green (#10B981) | 87/100 | Full dominance |

## Dashboard Elements (right panel)

### Score Ring (SVG)
- Circle with animated `stroke-dashoffset`
- Morphs value: 14 → 52 → 87
- Color transitions: red → purple → green
- Gentle pulse animation (scale 1 → 1.02, 3s loop)

### Status Items (5 rows)
- Platform name + status badge
- Staggered appearance (0.1s per row)
- Badge crossfade: red "Not found" → purple "Mentioned" → green "Recommended"

### Line Chart (SVG polyline)
- Drawn via stroke-dasharray animation
- State 1: flat/low (red)
- State 2: rising (purple)
- State 3: high plateau (green)

### Float Effect
- Dashboard card: `translateY(-5px → 5px)`, 4s ease-in-out infinite
- Gradient glow blob behind dashboard (animated CSS orbs)

## Text Cards (left panel)

### State 1: Discover
- Icon: magnifying glass
- Title: "We find every AI blind spot your business has"
- 4 bullets with red ✗ marks

### State 2: Optimize
- Icon: lightning bolt
- Title: "We rewire your business for AI recommendation"
- 4 bullets with purple → arrows

### State 3: Dominate
- Icon: trophy
- Title: "AI recommends you by name. Customers call you."
- 4 bullets with green ✓ marks

## Transitions
- Text: crossfade (opacity 0→1, translateY 20px→0, 0.6s)
- Dashboard numbers: requestAnimationFrame counter with easeOutQuint
- Score ring: CSS transition on stroke-dashoffset (1.5s)
- Status badges: CSS transition on color/background (0.4s, staggered)
- Chart: stroke-dasharray animation reset + replay

## Technical Notes
- GSAP ScrollTrigger already loaded on site
- Mobile: stack vertically, remove pin, use intersection observer instead
- Performance: all CSS transforms (GPU-accelerated), no reflows
