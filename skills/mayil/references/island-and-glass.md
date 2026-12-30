# `mayil` Dynamic Island & Glass Layer Reference

## Glassmorphic & Liquid Glass (`pkg/mayil/glass.blood`)

- **Presets (`GlassPreset`):** `UltraThin`, `Thin`, `Regular`, `Thick`, `Liquid`, `OpaqueFallback`.
- **Spec:** `GlassSpec.from_preset(preset, brightness, accent) -> GlassSpec`
  - `blur_radius`: separable O(w·h) sliding-window backdrop blur
  - `tint` / `tint_opacity`: role-aware color tint
  - `saturation_boost`: vibrancy lift
  - `noise_grain`: deterministic `@overflow(wrap)` hash grain to prevent 8-bit banding
  - `specular_border`: directional top-left highlight rim
  - `refraction`: edge-lensing offset for `Liquid` surfaces
- **Drawing:** `draw_glass_surface(mut c, ctx, rect, radius, squircle, spec, fallback_solid)`
- **Accessibility & Nesting:**
  - `ctx.surface == .Solid` or `ctx.a11y.reduce_transparency` → renders `fallback_solid`.
  - `ctx.glass_depth > 0` → skips re-blurring and overlays lightweight tint + specular rim (reuse `inner_ctx = draw_adaptive_card(...)`).
  - `ctx.a11y.high_contrast` → adds crisp high-contrast outline borders.

## Dynamic Island (`pkg/mayil/island.blood`)

- **Cutouts:** `CutoutStyle { PunchHole, Pill, Notch, None }` + `CutoutConfig { x, y, w, h, style }`.
- **States:** `IslandState { Hidden, Minimal, Compact, Expanded }`.
- **Surfaces:** `IslandSurface { OledBlack, CupertinoGlass, MaterialGlass, LiquidGlass, Custom { bg, border } }`.
- **Spring morphing:** `island_morph_progress(from, to, elapsed_ms, reduce_motion) -> f32` (uses Blood `motion.sample(motion.MORPH.enter, ...)`).
- **Queue:** `IslandQueue.new()`, `.push(activity)`, `.dismiss(id)`, `.cycle_next()`, `.cycle_prev()`, `.len()`, `.active()`.
- **10 Composable `IslandBlock` Primitives:**
  - `Text { text, color }`
  - `Badge { text, bg, fg }`
  - `ProgressRing { progress, accent }`
  - `ProgressBar { progress, accent }`
  - `Timer { start_ms, countdown_ms, accent }`
  - `Waveform { bars, accent }`
  - `ActionButton { label, bg, fg }`
  - `Sparkline { values, accent }`
  - `Media { frame }` (embeds `render_svg`, `MayilGif`, or `MayilClip`)
  - `AiStatus { state, label, custom_media }`
