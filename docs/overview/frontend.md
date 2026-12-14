# Frontend Decisions

## Stack Choice

- **Framework:** Svelte + TypeScript + Vite (`apps/web`).
- **Why:** Clean, minimal syntax and small bundle sizes while keeping full TypeScript support and fast Vite dev/build tooling.

## Animation & Mobile UX Strategy

- **Canvas over DOM:** Dynamic, Game-of-Life-inspired animations must render on an HTML5 `<canvas>` (or WebGL/PixiJS if shaders are needed later)—never as hundreds of individual DOM elements.
- **Pacing & Battery:** Decouple the simulation tick rate (e.g., 8–15 updates/sec with smooth fade/interpolation) from the `requestAnimationFrame` render loop so motion feels calm rather than overwhelming.
- **Mobile Responsiveness:**
  - Scale canvas resolution using `window.devicePixelRatio`.
  - Avoid blocking vertical page scroll with `touch-action: none` on full-bleed background canvases.
  - Respect `prefers-reduced-motion` and provide a user-accessible pause/calm toggle.
- **UI Micro-interactions:** Handle page/panel transitions and UI states with Svelte's built-in transitions or CSS.
