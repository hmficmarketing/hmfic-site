---
name: HMFIC Marketing
description: Operator-led paid ads agency site. Near-black and warm off-white, one signal red, condensed uppercase headlines.
colors:
  signal-red: "#E5393A"
  signal-red-deep: "#C0252A"
  ink: "#1A1A1A"
  night: "#0C0C0C"
  night-raised: "#141414"
  paper: "#FAFAF8"
  paper-warm: "#F4F3F0"
  stone: "#6B6B6B"
  stone-light: "#DDD9D4"
typography:
  display:
    fontFamily: "'Barlow Condensed', sans-serif"
    fontSize: "clamp(1.8rem, 5vw, 7rem)"
    fontWeight: 900
    lineHeight: 0.95
    letterSpacing: "-0.01em"
  headline:
    fontFamily: "'Barlow Condensed', sans-serif"
    fontSize: "clamp(2rem, 5vw, 4.2rem)"
    fontWeight: 900
    lineHeight: 1
    letterSpacing: "-0.01em"
  title:
    fontFamily: "'Barlow Condensed', sans-serif"
    fontSize: "clamp(1.1rem, 2vw, 1.4rem)"
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: "0.01em"
  body:
    fontFamily: "'DM Sans', -apple-system, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "'DM Mono', monospace"
    fontSize: "0.7rem"
    fontWeight: 500
    letterSpacing: "0.12em"
  button:
    fontFamily: "'Barlow Condensed', sans-serif"
    fontSize: "1rem"
    fontWeight: 700
    letterSpacing: "0.1em"
rounded:
  sm: "4px"
  lg: "10px"
  pill: "100px"
spacing:
  xs: "8px"
  sm: "16px"
  md: "32px"
  lg: "64px"
  section: "100px"
components:
  button-primary:
    backgroundColor: "{colors.signal-red}"
    textColor: "{colors.paper}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: "15px 34px"
  button-primary-hover:
    backgroundColor: "{colors.signal-red-deep}"
    textColor: "{colors.paper}"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.paper}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: "15px 34px"
  button-nav:
    backgroundColor: "{colors.signal-red}"
    textColor: "{colors.paper}"
    rounded: "{rounded.sm}"
    padding: "8px 20px"
  card-service:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    padding: "44px 36px"
  card-featured:
    backgroundColor: "{colors.night-raised}"
    textColor: "{colors.paper}"
    rounded: "{rounded.lg}"
    padding: "44px 36px"
  panel-scarcity:
    backgroundColor: "{colors.night-raised}"
    textColor: "{colors.paper}"
    rounded: "{rounded.lg}"
    padding: "44px 36px"
  input-field:
    backgroundColor: "rgba(255,255,255,0.05)"
    textColor: "{colors.paper}"
    rounded: "{rounded.sm}"
    padding: "14px 18px"
  nav-bar:
    backgroundColor: "{colors.night}"
    textColor: "{colors.paper}"
    height: "72px"
---

# Design System: HMFIC Marketing

## Overview

**Creative North Star: "The Operator's Desk"**

One person runs the whole account, and the site looks like it. It is blunt and unpadded: a near-black stage, loud condensed uppercase headlines, one red that means "act here", and plain light body copy. Dark and light sections alternate in long bands so the page reads like a worked-through brief rather than a brochure.

The system is direct and confident. Headlines are short and shouted in a tall condensed face; supporting copy is quiet, light-weight and left to do the explaining. Red is rationed to calls to action, key numbers, and small markers. Mono type handles proof, labels and metadata so claims feel like logged facts.

This is the incumbent system recorded as built. It rejects the soft, rounded, gradient-heavy "agency template" look in favour of hard edges, thin rules and tight grids.

**Key Characteristics:**
- Alternating near-black and warm off-white bands, one red accent.
- Condensed 900-weight uppercase display type over light-weight DM Sans body.
- Small 4px corners on controls, 10px on grouped containers.
- Tonal layering and 1px hairlines for structure; shadows are rare and reactive.
- Mobile-first behavior: single column below 768px, full-width stacked CTAs.

## Colors

A two-pole palette (near-black and warm paper) with a single saturated red. Neutrals are slightly warm; there is no secondary or tertiary hue.

### Primary
- **Signal Red** (`colors.signal-red`): primary buttons, the nav CTA, highlighted headline words, stat numerals, check marks, list dashes, focus borders, scrollbar thumb. Also used at low alpha (0.06 to 0.22) for hero grid lines, glows and badge fills.
- **Signal Red Deep** (`colors.signal-red-deep`): hover and pressed state for red buttons only.

### Neutral
- **Night** (`colors.night`): hero, dark bands, nav (at 92% alpha), the base for light-on-dark sections.
- **Night Raised** (`colors.night-raised`): featured card and the scarcity panel, one step lighter than Night.
- **Ink** (`colors.ink`): body text on light surfaces.
- **Paper** (`colors.paper`): page background and all text on dark surfaces.
- **Paper Warm** (`colors.paper-warm`): alternating light bands, logo strip; carries a faint 22px dot texture on `.bg-light`.
- **Stone** (`colors.stone`): secondary copy and stat labels on light surfaces.
- **Stone Light** (`colors.stone-light`): hairline dividers and the 2px gutters of the services grid.
- Text on dark steps down through white at 0.85, 0.75, 0.6, 0.55, 0.4 alpha; this is the existing hierarchy for dark surfaces.

### Named Rules
**The One Signal Rule.** Red marks the action or the number that matters. It is never a large flat background for a section; it appears as buttons, thin rules, numerals and low-alpha glows.

**The Two-Pole Rule.** Surfaces are either Night-family or Paper-family. No mid-tone fills, no third hue.

## Typography

**Display Font:** Barlow Condensed (sans-serif fallback)
**Body Font:** DM Sans (-apple-system, sans-serif fallback)
**Label/Mono Font:** DM Mono (monospace fallback)

**Character:** A tall, compressed, uppercase headline face gives the page its shout; DM Sans in weight 300 to 400 stays out of the way; DM Mono handles proof lines, form labels, stats captions and footer chrome.

### Hierarchy
- **Display** (900, `clamp(1.8rem, 5vw, 7rem)`, 0.95): the hero h1, uppercase.
- **Headline** (900, `clamp(2rem, 5vw, 4.2rem)`, 1.0): section h2, uppercase.
- **Title** (700, `clamp(1.1rem, 2vw, 1.4rem)`, 1.15): card and panel h3; often bumped to 1.35rem inside dark cards.
- **Body** (300 to 400, 0.87 to 1.15rem, 1.6 to 1.8): paragraphs. Light weight (300) is the default for supporting copy; hero result line is 600. Hero copy is capped near 540-560px.
- **Label** (DM Mono 500, 0.66 to 0.82rem, 0.06 to 0.2em tracking, uppercase): stat captions, hero proof line, form labels, footer, testimonial roles.
- **Button** (Barlow Condensed 700, 1rem, 0.1em tracking, uppercase).
- **Stat numeral** (Barlow Condensed 900, 3.5rem, red).

### Named Rules
**The Condensed Shout Rule.** Display and headline levels are always Barlow Condensed, uppercase, weight 900 with tight leading. Never mix in the body face at headline size.

**The Quiet Body Rule.** Supporting copy stays light (300) and muted (Stone, or white at 0.55 to 0.6 alpha); emphasis comes from the display face, not from bolding body text.

## Layout

A single 1200px centered container with 32px side padding (20px under 768px). Vertical rhythm is section bands of 100px top and bottom (72px on mobile), with a 64px gap under centered section headers. Common gaps are 2px or 1px for hairline-joined grids, 10px for video tiles, 16 to 20px for form and CTA rows, 80px between two-column halves.

Patterns in use: 3-up service grid (to 2-up under 1024px, 1-up under 768px), 2-up about (1fr / 1.6fr) and offer (1.5fr / 1fr) splits that collapse to one column at 1024px, 2-up why grid (1-up under 480px), 3-up testimonial and video grids. The scarcity panel is sticky beside the offer list on desktop and static below 1024px. Fixed 72px nav. Breakpoints: 1024, 768, 600 (form text size), 480.

On mobile, hero CTAs stack full width (max 320px) and the nav collapses to a toggle with a full-width dropdown that keeps the red CTA as a block button.

## Elevation & Depth

Mostly flat and tonal. Depth comes from alternating Night and Paper bands, hairline 1px borders (white at 0.05 to 0.1 alpha on dark, Stone Light on light), and grid containers whose 1 to 2px gaps show the divider color. The nav uses a 16px backdrop blur over 92% Night.

### Shadow Vocabulary
- **Photo lift** (`box-shadow: 0 16px 56px rgba(0,0,0,0.18)`): the About headshot only.
- **Red glow, hover** (`box-shadow: 0 8px 32px rgba(229,57,58,0.4)`): primary button on hover.
- **Red pulse** (`0 0 0 8px rgba(229,57,58,0.18)` animating from 0): idle primary button, 2.8s loop.
- **Ambient red halo** (`0 0 60px rgba(229,57,58,0.07)`): scarcity panel.

### Named Rules
**The Flat-Until-Pointed Rule.** Surfaces are flat at rest; shadow and lift (translateY -2px) appear on the primary CTA and its hover. No gray drop shadows on cards.

## Shapes

Hard and small. Buttons, inputs, badges, and video tiles use a 4px radius (badges 2px). Grouped containers (service grid, testimonials, why grid, apply form, scarcity panel, headshot) use a 10px radius with `overflow: hidden` so hairline gutters clip cleanly. Circles are reserved for avatars, play button and the success icon. One pill (100px) exists: the apply tagline. Thin 1.5px red rules (22px or 14px long) precede labels; a 3px red bar marks the featured card's left edge and a 3px red top border appears on why-card hover.

## Components

### Buttons
- **Shape:** 4px radius, 1.5px border, Barlow Condensed uppercase, 0.1em tracking.
- **Primary:** Signal Red fill, Paper text, 15px 34px padding (large: 18px 42px; nav: 8px 20px at 0.78rem). Idles with a soft red pulse.
- **Hover:** fills Signal Red Deep, lifts 2px, red glow, pulse stops. Nav button darkens without lifting. Transition 0.25s cubic-bezier(0.4, 0, 0.2, 1).
- **Ghost:** transparent, white 25% alpha border, Paper text; hover brightens border and adds a 6% white fill.

### Cards / Containers
- **Service card:** Paper fill, 44px 36px padding, h3 + muted body + dash-bulleted list (red em dash, hairline row dividers), joined into a grid by a 2px Stone Light gutter.
- **Featured card:** Night Raised fill, white text, 3px red left bar, optional small red mono badge top-right.
- **Testimonial card:** white at 4% alpha on Night, 40px 36px padding, italic light body, author row with a 44px circular photo ringed in red.
- **Why card:** 4% white tile with a giant 9rem ghost numeral at 3% alpha, red 3px top border on hover.
- **Scarcity panel:** Night Raised, 10px radius, faint red border and halo, sticky on desktop.

### Inputs / Fields
- **Style:** 5% white fill, 1px white-10% border, 4px radius, 14px 18px padding, DM Sans 0.93rem, Paper text. Labels are DM Mono uppercase above the field.
- **Focus:** border turns Signal Red and fill tints red at 4%. Radios use red accent-color.
- **Error:** red-tinted box (8% fill, 22% border) with red mono text. Success state shows a red circle with a drawn check.

### Navigation
- **Style:** fixed 72px bar, Night at 92% with blur, 1px hairline below. Links are Barlow Condensed 0.78rem uppercase, 0.12em tracking, white 60% alpha, brightening to white on hover; the apply link is the red nav button. Under 768px links collapse into a toggle (two 24px, 1.5px bars) and a full-width dropdown.

### Logo strip
- Paper Warm band with a mono label and a looping 30s marquee of client logos at 70% opacity (100% on hover, pauses on hover), edge-masked.

## Do's and Don'ts

### Do:
- **Do** use Signal Red (`#E5393A`) for the single primary action in view, plus numerals and thin rules.
- **Do** set headlines in Barlow Condensed 900 uppercase with line-height 0.95 to 1.0.
- **Do** keep body copy light (300) and muted, with white at 0.55 to 0.6 alpha on dark.
- **Do** alternate Night and Paper-family bands at 100px section padding, inside the 1200px container.
- **Do** use 4px radius on controls and 10px on grouped containers.
- **Do** keep stacked, full-width CTAs on mobile, with the apply action reachable in the nav at all times.
- **Do** respect the known issue below when adding new red-filled text: white (#FAFAF8) on Signal Red (#E5393A) measures about 4.0:1, under the AA 4.5:1 target for normal text. It is currently recorded as is, and the token has not been changed. Large bold button text is the only place it is relied on; new small text should not sit on red.

### Don't:
- **Don't** fill whole sections with red or add a second accent hue.
- **Don't** use soft gray drop shadows on cards or large radii (above 10px) on containers.
- **Don't** set display text in DM Sans or lowercase the condensed headlines.
- **Don't** add new numbers, results or claims to stat blocks beyond the wording in PRODUCT.md.
- **Don't** reuse the drifted `rgba(192,57,43,...)` red found on why-card hover and icon tiles (it is `#C0392B`, not a system token); use Signal Red alpha instead.
- **Don't** carry forward the build's section eyebrows, hero badge, and card badges (mono uppercase kickers with a red leader rule) as a pattern for new surfaces; they are recorded only as existing in the build.
- **Don't** treat sub-0.7rem mono text or white at 0.3 to 0.38 alpha (field hints, footer copy, testimonial roles) as a legible-text standard; it is low contrast.
