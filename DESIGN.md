---
name: keegs.co
description: After Hours, a warm dark page lit by two soft amber glows
colors:
  ground: "#2c1714"
  ink: "#fbe6cd"
  muted: "#d9b79c"
  panel: "#41231d"
  panel-muted: "#e6c8b0"
  amber: "#ffb454"
  glow-1: "#f7a13c"
  glow-2: "#e2652c"
  glow-3: "#a3352b"
  glow-4: "#5a211f"
typography:
  display:
    fontFamily: "Besley Variable, ui-serif, Georgia, serif"
    fontSize: "clamp(4.25rem, 11.5vw, 10.5rem)"
    fontWeight: 500
    lineHeight: 0.92
    letterSpacing: "-0.04em"
  headline:
    fontFamily: "Besley Variable, ui-serif, Georgia, serif"
    fontSize: "2rem"
    fontWeight: 500
  lede:
    fontFamily: "Albert Sans Variable, ui-sans-serif, system-ui, sans-serif"
    fontSize: "1.375rem"
    lineHeight: 1.45
  tagline:
    fontFamily: "Albert Sans Variable, ui-sans-serif, system-ui, sans-serif"
    fontSize: "1.1875rem"
    lineHeight: 1.45
  body:
    fontFamily: "Albert Sans Variable, ui-sans-serif, system-ui, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 400
    lineHeight: 1.55
rounded:
  panel: "1.375rem"
  pill: "999px"
components:
  project-panel:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.ink}"
    rounded: "{rounded.panel}"
    padding: "2.25rem"
  pill:
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    padding: "0.7rem 1.2rem"
  pill-hover:
    backgroundColor: "{colors.amber}"
    textColor: "{colors.ground}"
---

# Design System: keegs.co

## Overview

The feel of a record playing late at night. Analog technology is the mood, never
the subject: color, type, and grain carry it, and nothing on the page depicts a
device. It should read as warm and friendly, not futuristic.

## Colors

Brown ground, cream ink. Two glows light the page, one behind the header and one
under the footer, running amber, orange, brick, then brown. Amber is reserved for
interaction: hover, focus, and selection.

## Typography

Besley at weight 500 for the name, section headings, and project titles. Albert
Sans for everything else. Sentence case, no tracked capitals, no monospace.

## Layout

One page. The first project spans the full width with its app icon; the rest sit
two to a row. Everything stacks below 48rem, where the top glow
shrinks into the right corner, behind the nav and clear of the name.

## Elevation & Depth

Tonal, without shadows. Panels are one step lighter than the ground with a faint
glow in the bottom-right corner. Film grain covers the whole page.

## Components

- **Project panel:** the whole panel is the link. On hover or focus it lifts
  slightly, its glow brightens, and its button turns amber.
- **Pill:** names where the link goes ("Visit takeupapp.com", "View on GitHub").
  An arrow marks links that open in a new tab.

## Do's and Don'ts

- Do make anything clickable look clickable before it is hovered.
- Do re-measure contrast on the rendered page after moving or retoning a glow.
- Don't draw dials, tape, knobs, or other literal hardware.
- Don't print project status or years.
