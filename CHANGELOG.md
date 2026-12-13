# Creature Maker Preview Changelog

## v1.28 — 2026-12-13

### Changed
- On viewports up to 700 px wide, move the model canvas and its rotate/reset controls below the title and mode buttons so the preview is visible before the long parameter form.
- Start small-screen sessions with the existing skin meshes instead of synchronously building the unified skin SDF. The unified skin checkbox remains available. When enabled on a small screen, use a 0.095 m grid instead of 0.065 m; the uniform-grid sample count is about 32% of desktop by volume (estimate, not a device measurement).
- Generate 35% of the usual hair strands on small screens.
- Skip per-triangle outline strokes on small screens and coalesce repeated draw requests into one animation-frame callback. Avoid resetting the canvas backing store when its dimensions have not changed.
- Keep the desktop path and existing anatomy controls, pose and motion prototypes, and GLB export controls.

### Verification
- Parsed the inline JavaScript with the JS engine; syntax check passed.
- Confirmed in source that responsive relocation, mobile SDF fallback and grid selection, hair LOD, draw scheduling, and mobile stroke suppression are present.
- The pre-change initial browser state observation took about 233.6 seconds. This included navigation and readiness waiting and was not a controlled first-paint measurement.
- Physical phones, per-device startup time, frame rate, memory, and post-change GLB import are not yet measured.

### Remaining
- Measure startup, frame time, and memory on representative iOS and Android phones and browsers.
- Consider moving SDF generation to a cancellable Worker and improve spatial culling/reuse.
- The preview remains a single HTML file with horse-specific definitions and shared-like routines together. The private main repository contains standards and execution-mode documents but no generator engine implementation. Separate species definitions from a reusable engine before adding another species; validate the design with one fish first.

Source commit: 8d307f7638f691a6a1a061c5d0a7a20e26481cff
