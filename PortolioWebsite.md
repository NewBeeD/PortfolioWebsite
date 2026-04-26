# Portfolio Website — Build Prompt

## Overview

Build a **single-page portfolio website** for a solo technical founder and developer. The site must feel like a living piece of design work — not just a list of links. It should be bold, intentional, and impossible to forget.

---

## Aesthetic Direction

**Theme:** Dark editorial minimalism — think a high-end architecture magazine printed at night. Black and deep charcoal backgrounds, razor-thin lines, precise typography, and one vivid accent color (a sharp amber or electric teal — pick one and commit to it completely).

**Tone:** Confident, quiet, and sharp. No fluff. Every word earns its space.

**The ONE unforgettable detail:** A custom animated cursor that leaves a fading ink-trail as the user moves across the page — subtle, not gimmicky.

**Typography:**
- Display / headings: `Playfair Display` or `Cormorant Garamond` (serif with character)
- Body / UI text: `DM Mono` or `JetBrains Mono` (monospace that feels technical and precise)
- Load both from Google Fonts

**Color palette (CSS variables):**
```css
--bg:          #0a0a0a;
--surface:     #111111;
--border:      #1f1f1f;
--text-primary:   #f0ece3;
--text-muted:     #5a5a5a;
--accent:         #e8a03a;   /* amber — or swap for #00d9b8 teal */
--accent-dim:     #e8a03a22;
```

---

## Page Structure & Sections

### 1. Hero Section

- Full viewport height (`100vh`)
- Name displayed in a **massive serif display font** — left-aligned, baseline sitting at roughly 60% of screen height
- Below the name: a one-liner tagline in monospace, typed out character by character using a CSS animation (typewriter effect, cursor blinking with the accent color)
- Example tagline: `[ building software for the Caribbean and beyond ]`
- Top-right corner: a small, thin nav with anchor links → `work` · `stack` · `about` — spaced out in monospace caps, letter-spacing: 0.2em
- A subtle vertical marquee or scrolling text strip on the far right edge of the viewport listing technologies (e.g. `TypeScript · NestJS · PostgreSQL · Next.js · Python · Prisma`) — rotated 90°, very small, muted color, slow continuous scroll
- Bottom of hero: a thin horizontal rule + an animated scroll indicator (a small vertical line that pulses downward)

---

### 2. Work / Projects Section

**Section header:** `[ selected work ]` — small, monospace, accent color, letter-spaced

**Layout:** Vertical stacked project cards. Each card is full-width, bordered with a 1px line in `--border`, and on hover the left border transforms into a thick accent-colored bar (transition: border-left 0.3s ease). The card slightly translates left on hover.

**Each project card contains:**
- **Project name** — large serif, left column
- **Short one-line description** — monospace, muted color
- **Tech tags** — small pill badges, monospace font, 1px border in accent color, transparent background. These represent the technologies used. Examples: `Next.js` · `NestJS` · `PostgreSQL` · `Prisma` · `Supabase` · `TypeScript` · `Python` · `Tailwind` · `FastAPI` · `React`
- **Year** — far right, muted, small monospace
- **A subtle right-arrow icon (→)** that slides in from the left on card hover
- **The entire card is a clickable `<a>` element** — wrapping all content inside an anchor tag with `href` set to the project's live URL and `target="_blank" rel="noopener noreferrer"` so it opens in a new tab without closing the portfolio
- The card's cursor should change to `pointer` on hover to reinforce that it is clickable
- There must be **no broken links** — every card must point to a real, explicit URL. Do not use `#` as a placeholder

**Sample projects to include (replace URLs with your real deployed URLs):**

| Project | Description | Tech Stack | Year | Live URL |
|---|---|---|---|---|
| **PitchIQ** | Multi-tenant football league management SaaS for Caribbean associations | Next.js, NestJS, PostgreSQL, Prisma, Supabase, TypeScript | 2025 | `https://pitchiq.app` |
| **Enclave** | Caribbean event ticketing platform for the OECS market | Next.js, NestJS, Supabase, TypeScript, Stripe | 2025 | `https://enclave.app` |
| **SPORTIQS** | Sports probability subscription SaaS — football predictions via ML | FastAPI, Python, NestJS, PostgreSQL, Next.js, Scikit-learn | 2024 | `https://sportiqs.com` |
| **MNQ Algo Trader** | Algorithmic futures trading strategy with walk-forward optimization | Python, Optuna, Pandas, PostgreSQL, React | 2024 | `https://github.com/yourusername/mnq-algo` |

> **Note:** Replace every URL in the table above with your actual deployed URLs before generating the final HTML. The build should treat these URLs as the single source of truth — each card's `href` must match exactly.

---

### 3. About Section

**Layout:** Two-column — left column is a large decorative character or abstract SVG geometric shape (accent colored, very minimal — a rotated square, a circle, something geometric and still). Right column holds the text.

**Content to populate:**

```
I'm a technical founder and software engineer based in Dominica,
building products for the Caribbean and global markets.

My work spans sports-tech SaaS, event platforms, algorithmic
trading systems, and predictive analytics — all rooted in a
mathematics background and a bias toward systems that are
precise, scalable, and honest.

I build with TypeScript, NestJS, Next.js, PostgreSQL, and Python.
I think in data models, domain events, and edge cases.
```

- The paragraph text uses `--text-primary` with generous line-height (1.8)
- Below the text: a row of **social/contact links** in monospace → `GitHub` · `LinkedIn` · `Email` — each with a thin underline that animates from left to right on hover (CSS `::after` pseudo-element trick)

---

### 4. Footer

- Single thin horizontal line
- Left: `© 2025 — [Your Name]`
- Right: `Built by hand.` — in monospace, muted
- Both in small monospace, `--text-muted`
- No padding excess — tight and clean

---

## Interactions & Animations

| Element | Behavior |
|---|---|
| Page load | Sections stagger-fade in using `animation-delay` — hero text first, then nav, then below-fold sections |
| Custom cursor | A small circle (8px, accent-colored) replaces the default cursor; it follows the mouse with a slight lag (CSS `transition: transform 0.1s`); leaves a short fading dot trail |
| Project cards | On hover: left border → thick accent bar, card shifts left 4px, arrow icon slides in. On click: opens the project's live URL in a new tab (`target="_blank"`). The entire card surface is the click target — no isolated "visit" button needed. |
| Nav links | Underline slides in from left on hover |
| Tech tags | Subtle glow (`box-shadow: 0 0 6px var(--accent-dim)`) on hover |
| Typewriter | Tagline types out on load, ~80ms per character, blinking monospace cursor |
| Scroll indicator | Vertical pulsing line in hero that disappears after first scroll |

---

## Technical Requirements

- **Single HTML file** — all CSS and JS inline. No build tools, no framework dependencies.
- Load fonts via Google Fonts `<link>` tag only.
- Use **pure CSS animations** — no JavaScript animation libraries.
- The cursor trail effect may use minimal vanilla JS (canvas or DOM-based).
- Fully **responsive**: on mobile, collapse to single-column, hide the rotated marquee, shrink display font size, stack the about section vertically.
- No external images — use geometric SVG shapes or CSS-only visuals only.
- Semantic HTML: `<header>`, `<main>`, `<section>`, `<footer>`, `<nav>`, `<article>` where appropriate.
- Smooth scroll behavior: `scroll-behavior: smooth` on `html`.

---

## Quality Bar

The finished product should feel like something a world-class independent developer would put their name on. Every spacing decision should be intentional. The type should breathe. The accent color should feel restrained — used only when it truly matters. If a design element doesn't earn its space, remove it.

---

## Deliverable

A single complete `index.html` file, ready to open in a browser with zero setup.