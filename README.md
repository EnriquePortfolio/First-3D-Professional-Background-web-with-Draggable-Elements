# Atelier — 3D Draggable Portfolio

A fullscreen, zero-dependency portfolio carousel built with vanilla JavaScript and CSS 3D transforms. Designed to feel like the interactive work of award-winning creative studios: cinematic, physical, and precise.

![Portfolio preview](https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?w=1200&q=80&auto=format&fit=crop)

---

## Overview

Single-file portfolio experience (`portfolio-3d.html`) with no build step, no framework, and no runtime dependencies beyond two Google Fonts. The entire physics engine, 3D rendering pipeline, and UI are implemented from scratch in ~300 lines of annotated JavaScript.

The design targets the aesthetic of Awwwards-recognized creative studios: dark and minimal, typographically driven, with interaction that feels tactile rather than decorative.

---

## Features

### 3D Carousel Engine
Cards are positioned with `position: absolute` in a single coordinate system. Each frame, every card receives a compound transform computed from its signed distance to the viewport center:

- `translateZ` — cards recede up to `−300px` as they move off-center, creating genuine depth
- `rotateY` — cards lean up to `26°` toward the front plane
- `scale` — active card at `1.0`, distant cards down to `0.80`
- `opacity` — active at full, distant at `0.25`
- `blur` — `filter: blur()` up to `2.5px` simulates depth-of-field

### Custom Physics
No GSAP, no Draggable library. The physics loop runs in `requestAnimationFrame` and manages:

- **Velocity tracking** via two-sample pointer timestamps for accurate throw momentum
- **Friction decay** (`0.915` per frame) for natural coast-to-stop
- **Rubber-band resistance** at the first and last card — drag compresses with a `0.22` spring factor
- **Lerp snap** (`0.11` per frame toward target) with `0.4px` epsilon for pixel-perfect settling
- **Instant snap** on low-velocity release (`< 5 px/frame`)

### Parallax Depth System
Two independent parallax layers run inside each card:
- **Image layer** — moves at `16%` of the drag velocity in the opposite direction, simulating a camera looking through a window
- **Number watermark** — moves at `5.5%`, creating a third depth plane between the image and the card content

### Custom Cursor
The cursor is a `10px` dot that morphs to a `56px` ring with a "DRAG" label on pointer down. Cursor position is smoothed with a `0.13` lerp loop independent from the main tick, preventing jitter at low frame rates.

### HUD System
Four fixed corners carry the interface:
- **Top-left** — studio logo and collection label
- **Top-right** — project counter with a flip animation on change
- **Bottom-left** — navigation dots with expanding active state
- **Bottom-right** — progress bar tracking position through the sequence

### Cinematic Intro
On load, the studio name fades in, holds, then slides up and dissolves — revealing the carousel beneath. Cards enter sequentially with a staggered opacity transition.

---

## Interaction

| Input | Action |
|---|---|
| Click + drag | Pan the carousel |
| Release with momentum | Throw with inertia, auto-snap |
| Scroll wheel | Step one card at a time |
| `←` / `→` arrow keys | Step one card at a time |
| Navigation dots | Jump to any project |
| Touch drag | Full mobile support |

---

## Design System

| Token | Value | Usage |
|---|---|---|
| `--bg` | `#060608` | Page background |
| `--ink` | `#EAE6DF` | Primary text |
| `--ink-mid` | `#6B6660` | Labels, metadata |
| `--ink-dim` | `#2E2C2A` | Rules, inactive dots |
| `--gold` | `#B8A88A` | Accent — tags, active states |

**Typefaces**
- [Italiana](https://fonts.google.com/specimen/Italiana) — display titles and watermark numerals
- [DM Mono](https://fonts.google.com/specimen/DM+Mono) — all UI labels, tags, and metadata

---

## File Structure

```
portfolio-3d.html   Single self-contained file
│
├── <style>         CSS custom properties, card layout, HUD, responsive breakpoints
├── HTML            Semantic <article> cards, four HUD corners, intro overlay
└── <script>        Physics engine, 3D render loop, pointer/touch/keyboard handling
```

No bundler. No dependencies. Open the file in a browser.

---

## Customization

### Adding or removing projects
Each project is an `<article class="card">` inside `#track`. Add or remove articles freely — the JS reads `cards.length` at runtime and adjusts the layout, dots, and counter automatically.

### Changing card content
Inside each `.card-body`:
```html
<div class="card-tag">Category — Year</div>
<h2 class="card-title">Title<br><em>Subtitle</em></h2>
<div class="card-foot">
  <span class="card-foot-lbl">Tag one</span>
  <div class="card-foot-rule"></div>
  <span class="card-foot-lbl">Tag two</span>
</div>
```

### Tuning the physics
All constants are declared at the top of the script block:

```js
const FRICTION  = 0.915;  // velocity decay per frame (lower = stops faster)
const SNAP_LERP = 0.11;   // snap speed (higher = snappier)
const RUBBER    = 0.20;   // edge spring stiffness
const MAX_VEL   = 60;     // max throw velocity in px/frame
```

### Tuning the 3D
```js
const MAX_RY  = 26;    // max rotateY in degrees
const MAX_TZ  = -300;  // max translateZ (depth push-back) in px
const MIN_SC  = 0.80;  // minimum scale of off-center cards
const MIN_OP  = 0.25;  // minimum opacity of off-center cards
```

---

## Browser Support

Works in all evergreen browsers. The only non-universal feature is `-webkit-text-stroke` for the number watermarks — it degrades gracefully (the numbers simply disappear) in browsers that don't support it.

`prefers-reduced-motion` is respected: all transitions and animations are disabled for users who have requested reduced motion in their OS settings.

---

## Performance Notes

- All transforms use `translateZ`, `rotateY`, and `scale` — GPU-composited properties only. No layout-triggering properties are animated.
- `will-change: transform` is applied to the track and each card.
- `getBoundingClientRect()` is intentionally avoided in the hot path. Card positions are computed arithmetically from the layout constants (`STEP`, `posX`) to avoid forced reflows.
- The grain overlay is an inline SVG filter rendered once as a CSS `background-image` — no canvas, no extra DOM nodes.

---

## License

MIT — use freely, attribution appreciated.
