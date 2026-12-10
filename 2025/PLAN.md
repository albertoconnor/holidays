# 8-Bit Cozy Living Room Holiday Website Plan

## 1. Post-Mortem: Why Last Year's Attempt Fell Short

Reviewing `index.html`:

1. **CSS Div Stacking vs. Pixel Canvas**:
   - The scene used standard vector CSS techniques (borders for triangles, `border-radius`, blur filters, percentage coordinates).
   - `image-rendering: pixelated;` applied to vector divs does not convert vector shapes into pixel art.
2. **Fragile Spatial Layout**:
   - LLMs struggle with spatial alignment when combining arbitrary percentages, pixel heights, and z-indices across dozens of floating containers.
3. **Monolithic Code Generation**:
   - Attempting to output over 1,000 lines of mixed CSS animations, DOM trees, interactive mouse tracking, and modal logic in a single file led to bloat and maintenance difficulty.

---

## 2. Core Architecture & Tech Stack

```
+-------------------------------------------------------+
|                 Viewport (Browser Window)             |
|                                                       |
|  +-------------------------------------------------+  |
|  |       Low-Res <canvas> (256x144 or 320x180)     |  |
|  |       - Integer scaled with CSS                 |  |
|  |       - Tilemap layer (walls, floor, window)    |  |
|  |       - Animated sprites (fireplace, tree, cat) |  |
|  |       - CRT scanline / post-fx pass             |  |
|  +-------------------------------------------------+  |
|                                                       |
|  +-------------------------------------------------+  |
|  |       UI & Audio Layer (Lightweight HTML/JS)    |  |
|  |       - Web Audio API (chiptune engine)         |  |
|  |       - Dialog box / Postcard message modal     |  |
|  +-------------------------------------------------+  |
+-------------------------------------------------------+
```

### Key Technical Decisions:
- **Zero-Dependency Vanilla Web Stack**: Single-page setup using standard HTML5 Canvas, modern JavaScript, and the Web Audio API.
- **Fixed Low-Resolution Buffer**: The canvas runs at an authentic native resolution (e.g., 256×144 or 320×180). Scaled up using `image-rendering: pixelated;` to fill the window with sharp pixels and no anti-aliasing blur.
- **Fixed Color Palette**: Strict adherence to a retro palette (such as PICO-8, NES, or Sweetie 16) to ensure visual coherence across all tiles and sprites.

---

## 3. Step-by-Step Implementation Roadmap

### Phase 1: Virtual Canvas & Tilemap Engine
- Set up responsive full-screen Canvas with integer scaling.
- Implement a 2D tilemap renderer (16×16 pixel grid).
- Define tiles for:
  - Wallpaper & decorative molding
  - Wood-plank flooring & woven rug
  - Frosty window looking out at animated procedural falling snow

### Phase 2: Animated Sprite Layers
- **Fireplace**: 16×16 or 32×32 pixel fire animation loop + dynamic orange lighting overlay.
- **Holiday Tree**: Pixel-art evergreen with blinking multicolored fairy lights.
- **Pet (Cat / Dog)**: Tamagotchi-style finite state machine (`sleeping`, `stretching`, `walking`, `purring`) responding to cursor position and idle timers.

### Phase 3: Procedural 8-Bit Audio (Web Audio API)
- Pure JavaScript sound synthesis (no external `.mp3` or `.wav` dependencies).
- Square and triangle wave oscillators playing looped chiptune holiday tracks.
- Synthesized white-noise buffer for fireplace crackling and outdoor wind ambiance.
- On-screen boombox / record player sprite to toggle music and adjust volume.

### Phase 4: Interactivity & Holiday Card Modal
- Hover and click hitboxes on scene elements (stockings, record player, window, tree).
- Retro JRPG-style typewriter dialogue box for messages and easter eggs.
- Holiday postcard overlay modal for family greetings, photo slideshow, and download options.

---

## 5. Best Practices for AI-Assisted Vibe Coding

1. **Modular Milestones**: Build and verify in self-contained slices (Canvas baseline -> Tilemap -> Sprite loop -> Audio -> Modal).
2. **Git First**: Run `git init` and push to GitHub immediately to avoid losing the codebase.
3. **Explicit Coordinates & Data Structures**: Provide the AI with explicit tile arrays and sprite frame coordinates rather than asking it to invent arbitrary CSS layouts.
