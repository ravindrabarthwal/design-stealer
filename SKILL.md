---
name: design-stealer
description: >
  Reverse-engineer any website's design system — typography, color palette, spacing, borders,
  animations, layout patterns, copy philosophy, micro-interactions — and produce a comprehensive
  design specification document with reference screenshots. Then implement that design for the
  user's own product by studying their codebase, understanding their domain, and building a
  complete redesign adapted to their brand.

  Use when: user says "steal this design", "copy this website's style", "redesign my landing page
  like [site]", "make my site look like [site]", "reverse engineer [site]'s design", "analyze
  [site]'s design system", "design audit of [site]", "build a page inspired by [site]",
  "understand how [site] is designed", or any request to study a reference website and apply its
  design patterns to their own project. Also use when asked to "redesign", "rebuild", or
  "improve" a landing page, marketing site, or product page by referencing a competitor or
  inspiration site.
allowed-tools: Bash(npx agent-browser:*), Bash(agent-browser:*)
---

# Design Stealer

Reverse-engineer any website's design to the pixel, understand the philosophy behind every choice, then implement it — adapted and improved — for the user's product.

This is a two-phase process: **Research** then **Implement**. Never skip research. Never implement without understanding the user's product first.

## Prerequisites

- `agent-browser` installed (`npm i -g agent-browser` or `brew install agent-browser`)
- A target inspiration website URL
- Access to the user's codebase

## Phase 1: Deep Design Research

### Step 1.1 — Screenshot the Entire Target Site

Capture every section at both desktop (1440×900) and mobile (390×844). Create a working directory for all assets.

```bash
mkdir -p /tmp/design-stealer-research

# Desktop
agent-browser set viewport 1440 900
agent-browser open <URL> && agent-browser wait --load networkidle

# Screenshot hero, then scroll+screenshot until footer
agent-browser screenshot /tmp/design-stealer-research/desktop-hero.png
# Repeat: agent-browser scroll down 900 && agent-browser screenshot ...

# Mobile
agent-browser set viewport 390 844
agent-browser open <URL> && agent-browser wait --load networkidle
agent-browser screenshot /tmp/design-stealer-research/mobile-hero.png
```

Take retina captures (2x) for fine detail inspection:
```bash
agent-browser set viewport 1440 900 2
agent-browser screenshot /tmp/design-stealer-research/hero-retina.png
```

### Step 1.2 — Extract the Complete Design System via JS

Run JavaScript in the browser to extract every design token programmatically. Do NOT guess values from screenshots — extract them from computed styles.

#### Typography
```js
// Get font families, sizes, weights, line-heights, letter-spacing for all heading levels and body
// Check: h1, h2, h3, h4, p, span, button, a, nav links, section labels
// Record: fontFamily, fontSize, fontWeight, lineHeight, letterSpacing, textTransform, color
```

#### Color Palette
```js
// Extract all unique: backgroundColor, color, borderColor, fill, stroke
// Group into: backgrounds, text colors, accents, borders, states (hover/active/focus)
```

#### Borders & Dividers
```js
// Find all border styles: solid, dashed, dotted
// Record: borderWidth, borderStyle, borderColor, borderRadius
// Look for decorative patterns: dashed grid lines, dot patterns, gradient borders
```

#### Spacing & Layout
```js
// Get main container max-width, padding, margin
// Section padding (top/bottom)
// Gap between grid columns
// Content area widths
```

#### Interactive Elements
```js
// Button styles: padding, border-radius, font-size, font-weight, bg, border
// Link hover states
// Input/form styling
// Badge/pill components
```

### Step 1.3 — Analyze Micro-Interactions & Animation

These are the details that separate good from great. Inspect each:

1. **Scroll behavior** — Does the header gain blur/border on scroll? Do elements fade in? Parallax?
2. **Hover states** — Do cards lift? Do borders change color? Background shifts?
3. **Transition timing** — Duration and easing. `200ms ease-out` feels snappy. `500ms ease-in-out` feels smooth.
4. **Loading/reveal animations** — Staggered fade-up? Typewriter? Scale-in?
5. **Interactive components** — Accordion expand, tab switch, tooltip appear
6. **Decorative motion** — Pulsing dots, sliding gradients, floating elements

Extract animation keyframes if possible:
```js
// Check for CSS animation names and durations on visible elements
// Look at transition properties on interactive elements
```

### Step 1.4 — Understand the Copy Philosophy

This is **not** about the words — it's about the strategy behind them. Analyze:

1. **Headline pattern** — Problem-first ("Your AI is only as good as...") vs Feature-first ("The fastest way to...") vs Outcome-first ("Ship code 10x faster")
2. **Voice** — Technical/precise vs Conversational vs Authoritative
3. **Sentence structure** — Short punchy fragments vs Full sentences vs Mixed
4. **Section labeling** — How do they name sections? Uppercase mono labels? Numbered? Simple headings?
5. **CTA copy** — "Get started →" vs "Start building" vs "Sign up free" vs "Talk to founder"
6. **Social proof integration** — Where and how? Stats? Logos? Testimonials? GitHub stars?
7. **Value prop framing** — "Not just X, but Y" pattern? Direct claim? Contrast with alternatives?

### Step 1.5 — Map the Section Architecture

Document the full page flow as a numbered list:

```
1. Header (fixed/sticky, nav items, CTA placement)
2. Hero (layout: left-aligned / centered, visual: illustration / product shot / abstract)
3. Social proof strip (logos / stats / badges)
4. Problem statement (pain points, contrast with alternatives)
5. Solution overview (what the product does)
6. How it works (step-by-step flow)
7. Features deep-dive (cards / accordion / tabs)
8. Comparison table (vs competitors)
9. Testimonials (cards / masonry / carousel)
10. Pricing (tiers / simple / contact sales)
11. Final CTA (strong close)
12. Footer (columns, socials, legal)
```

Note section transitions: are they hard borders, gradient fades, dot patterns, whitespace?

### Step 1.6 — Identify Signature Design Elements

Every well-designed site has 2-3 elements that make it instantly recognizable. Find them:

- Supermemory: vertical dashed grid lines, `[N/8]` section counters, square buttons
- Linear: gradient mesh backgrounds, frosted glass cards, spring animations
- Vercel: triangles, terminal-style code blocks, monochrome palette

Document these patterns explicitly — they are what gets "stolen" and adapted.

## Phase 2: Understand the User's Product

### Step 2.1 — Read the Codebase

Before implementing anything, understand:

1. **What the product does** — Read AGENTS.md, README, package.json descriptions
2. **Who it's for** — Developer tool? Consumer app? Enterprise platform?
3. **Current tech stack** — React? Next.js? Astro? Vue? Tailwind? CSS modules?
4. **Existing design tokens** — CSS variables, theme config, Tailwind config
5. **Font setup** — How fonts are loaded (Google Fonts link? @fontsource? Local files?)
6. **Component structure** — How is the landing page organized? What components exist?

### Step 2.2 — Define the Product Story

Before writing copy, answer these questions (ask the user if unclear):

1. **What is the core problem?** (one sentence)
2. **Who feels this problem most?** (target persona)
3. **What is the product's one-line answer?** (value prop)
4. **What makes it different from alternatives?** (differentiator)
5. **What should a visitor DO after reading?** (desired action)

### Step 2.3 — Plan the Adaptation

Map the reference design patterns to the user's product. For every section from the reference site, decide:

- **Keep** — This pattern works for our product (adapt copy, keep structure)
- **Modify** — The pattern works but needs changes (different column count, different visual)
- **Drop** — This section doesn't apply (e.g., pricing if not applicable)
- **Add** — We need a section the reference doesn't have

## Phase 3: Implementation

### Step 3.1 — Set Up the Design System

Start with CSS / design tokens. Translate the extracted values to the user's stack:

```css
/* Example: Dark adaptation of a light reference design */
:root {
  --bg: #08090C;           /* Near-black instead of light */
  --bg-raised: #0D0F14;    /* Card/panel surface */
  --text: #F0F2F5;          /* Primary text */
  --text-muted: rgba(255,255,255,0.55);
  --text-dim: rgba(255,255,255,0.3);
  --accent: #3B82F6;        /* Adapted from reference blue */
  --border: rgba(255,255,255,0.08);
  --border-dashed: rgba(255,255,255,0.07);

  --font-heading: "Space Grotesk Variable", sans-serif;
  --font-body: "DM Sans", sans-serif;
  --font-mono: "DM Mono", monospace;
}
```

Install required fonts:
```bash
# @fontsource for self-hosted (recommended)
bun add @fontsource-variable/space-grotesk @fontsource/dm-sans @fontsource/dm-mono
# Or use Google Fonts link in <head>
```

### Step 3.2 — Build Components Section by Section

Implement in order from top to bottom. For each component:

1. Write the copy first (headlines, subtext, CTAs)
2. Build the HTML structure
3. Apply styles from the design system
4. Add animations and interactions
5. Test at desktop and mobile breakpoints

### Step 3.3 — Test in Browser

After each major section, preview in the browser:

```bash
agent-browser open http://localhost:<port>
agent-browser wait --load networkidle
agent-browser screenshot /tmp/design-stealer-research/progress-<section>.png
```

Compare side-by-side with reference screenshots. Check:
- Typography matches the extracted values
- Spacing and layout proportions are correct
- Color palette is properly adapted
- Animations feel right
- Mobile layout is responsive

### Step 3.4 — Final QA Pass

Full-page screenshots at multiple viewports:
```bash
# Desktop
agent-browser set viewport 1440 900
agent-browser screenshot --full /tmp/design-stealer-research/final-desktop.png

# Tablet
agent-browser set viewport 768 1024
agent-browser screenshot --full /tmp/design-stealer-research/final-tablet.png

# Mobile
agent-browser set viewport 390 844
agent-browser screenshot --full /tmp/design-stealer-research/final-mobile.png
```

Verify against the reference:
- Section count matches plan
- No orphaned or broken text
- All interactive states work (hover, click, scroll)
- Animations play correctly
- Dark/light adaptation is consistent

## Key Principles

### On Stealing
"Good artists copy, great artists steal." — The goal is NOT pixel-perfect cloning. It's understanding WHY the reference design works and applying those principles to a different product. You steal the structure, the rhythm, the philosophy. You write your own copy, choose your own colors, tell your own story.

### On Dark vs Light Adaptation
When converting a light design to dark (or vice versa):
- Backgrounds invert but borders get MORE subtle (lower opacity)
- Text contrast ratios must be recalculated
- Colored accents often need to be brighter on dark to maintain perceived vibrancy
- Shadow effects become glow effects (or disappear entirely)
- Decorative patterns (dots, lines) need opacity adjustment

### On Copy
Never use the reference site's copy. Always write original copy that:
- Addresses the user's product's actual value prop
- Uses the reference's PATTERN (problem-first, outcome-first, etc.) with original words
- Avoids AI-slop: no "revolutionize", "leverage", "cutting-edge", "seamless"
- Reads like a human wrote it for humans

### On Typography
Font choice matters more than any other design decision. When stealing fonts:
- Check the font license (most Google Fonts are free)
- Install via @fontsource for self-hosting (better performance)
- Match the EXACT weight, size, and letter-spacing — don't approximate
- If the exact font isn't available, choose one with similar x-height and character width

### On Animations
Less is more. Only steal animations that serve a purpose:
- **Good**: Fade-up on scroll-reveal (shows content arrived), pulse on live indicator (communicates state)
- **Bad**: Bounce on every element (distracting), continuous rotation (nausea-inducing)
- Always respect `prefers-reduced-motion`

## Common Extraction Patterns

### Full Typography Extraction
```js
agent-browser eval --stdin <<'EVALEOF'
(() => {
  const tags = ['h1','h2','h3','h4','p','a','button','span','li'];
  const results = {};
  for (const tag of tags) {
    const els = document.querySelectorAll(tag);
    for (const el of Array.from(els).slice(0, 3)) {
      const cs = getComputedStyle(el);
      const text = el.textContent?.trim()?.substring(0, 40);
      if (!text) continue;
      const key = `${tag}: "${text}"`;
      results[key] = {
        fontFamily: cs.fontFamily,
        fontSize: cs.fontSize,
        fontWeight: cs.fontWeight,
        lineHeight: cs.lineHeight,
        letterSpacing: cs.letterSpacing,
        color: cs.color,
        textTransform: cs.textTransform,
      };
    }
  }
  return JSON.stringify(results, null, 2);
})()
EVALEOF
```

### Full Color Palette Extraction
```js
agent-browser eval --stdin <<'EVALEOF'
(() => {
  const all = document.querySelectorAll('*');
  const colors = { bg: new Set(), text: new Set(), border: new Set() };
  for (const el of Array.from(all).slice(0, 600)) {
    const cs = getComputedStyle(el);
    if (cs.backgroundColor !== 'rgba(0, 0, 0, 0)') colors.bg.add(cs.backgroundColor);
    if (cs.color) colors.text.add(cs.color);
    if (cs.borderColor && cs.borderColor !== 'rgb(0, 0, 0)') colors.border.add(cs.borderColor);
  }
  return JSON.stringify({
    backgrounds: [...colors.bg].slice(0, 20),
    textColors: [...colors.text].slice(0, 15),
    borderColors: [...colors.border].slice(0, 10),
  }, null, 2);
})()
EVALEOF
```

### Button & Interactive Element Extraction
```js
agent-browser eval --stdin <<'EVALEOF'
(() => {
  const btns = document.querySelectorAll('a, button');
  const styles = [];
  for (const b of Array.from(btns).slice(0, 8)) {
    const cs = getComputedStyle(b);
    const text = b.textContent?.trim();
    if (!text || text.length > 40) continue;
    styles.push({
      text, bg: cs.backgroundColor, color: cs.color,
      borderRadius: cs.borderRadius, border: cs.border,
      fontSize: cs.fontSize, fontWeight: cs.fontWeight,
      padding: cs.padding, height: cs.height,
    });
  }
  return JSON.stringify(styles, null, 2);
})()
EVALEOF
```

### Decorative Pattern Detection
```js
agent-browser eval --stdin <<'EVALEOF'
(() => {
  const all = document.querySelectorAll('*');
  const patterns = [];
  for (const el of all) {
    const cs = getComputedStyle(el);
    // Dashed/dotted borders
    if (cs.borderStyle === 'dashed' || cs.borderStyle === 'dotted') {
      patterns.push({ type: 'border', style: cs.borderStyle, color: cs.borderColor,
        class: el.className?.toString()?.substring(0, 80) });
    }
    // Background patterns (dots, gradients, repeating)
    if (cs.backgroundImage !== 'none' && cs.backgroundImage !== '') {
      patterns.push({ type: 'bg-pattern', image: cs.backgroundImage?.substring(0, 200),
        size: cs.backgroundSize, class: el.className?.toString()?.substring(0, 80) });
    }
  }
  return JSON.stringify(patterns.slice(0, 25), null, 2);
})()
EVALEOF
```

### Section Structure Mapping
```js
agent-browser eval --stdin <<'EVALEOF'
(() => {
  // Find all section labels / headings
  const headings = document.querySelectorAll('h1, h2, h3');
  const sections = [];
  for (const h of headings) {
    sections.push({
      tag: h.tagName, text: h.textContent?.trim()?.substring(0, 60),
      fontSize: getComputedStyle(h).fontSize,
    });
  }
  // Find uppercase labels (section headers)
  const labels = document.querySelectorAll('[class*="uppercase"], [class*="tracking-"]');
  const sectionLabels = [];
  for (const el of labels) {
    const t = el.textContent?.trim();
    if (t && t.length < 40 && t === t.toUpperCase() && t.length > 3) sectionLabels.push(t);
  }
  return JSON.stringify({ headings: sections, sectionLabels: [...new Set(sectionLabels)] }, null, 2);
})()
EVALEOF
```
