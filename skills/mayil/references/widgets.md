# `mayil` Widgets Reference — Material 3, Cupertino & Adaptive

All widgets live in `namespace mayil`, accept `(mut c: Canvas, ctx: MayilContext, ...)`, automatically switch between solid and glassmorphic/Liquid Glass surfaces via `ctx.surface`, enforce WCAG contrast via `ensure_contrast`, and record accessibility nodes on `c.semantics`.

## Material 3 (`pkg/mayil/material.blood`)

- **Palette:** `M3Palette.from_seed(seed: Rgba, brightness: Brightness, high_contrast: bool) -> M3Palette`
- **Enums:** `M3ButtonKind { Filled, Tonal, Outlined, Text }`, `M3CardKind { Elevated, Filled, Outlined }`
- **Functions:**
  - `draw_m3_button(mut c, ctx, rect, label, kind)`
  - `draw_m3_card(mut c, ctx, rect, title, subtitle, kind) -> MayilContext`
  - `draw_m3_switch(mut c, ctx, rect, on, label)`
  - `draw_m3_slider(mut c, ctx, rect, value, label)`
  - `draw_m3_chip(mut c, ctx, rect, label, selected)`
  - `draw_m3_fab(mut c, ctx, rect, glyph, label)`
  - `draw_m3_progress_linear(mut c, ctx, rect, progress)`
  - `draw_m3_progress_circular(mut c, ctx, cx, cy, radius, progress)`
  - `draw_m3_text_field(mut c, ctx, rect, label, value, focused)`
  - `draw_m3_nav_bar(mut c, ctx, rect, items, active)`
  - `draw_m3_dialog(mut c, ctx, rect, title, body, confirm_label, cancel_label)`

## Cupertino (`pkg/mayil/cupertino.blood`)

Uses continuous superellipse squircles (`squircle: true`) and Liquid Glass (`GlassPreset.Liquid` / `Regular`) when `ctx.surface == .Glass`.

- **Palette:** `CupertinoPalette.for_brightness(brightness: Brightness, high_contrast: bool) -> CupertinoPalette`
- **Enum:** `CupertinoButtonKind { Plain, Tinted, Filled }`
- **Functions:**
  - `draw_cupertino_button(mut c, ctx, rect, label, kind)`
  - `draw_cupertino_card(mut c, ctx, rect, title, subtitle) -> MayilContext`
  - `draw_cupertino_switch(mut c, ctx, rect, on, label)`
  - `draw_cupertino_slider(mut c, ctx, rect, value, label)`
  - `draw_cupertino_segmented(mut c, ctx, rect, labels, selected)`
  - `draw_cupertino_nav_bar(mut c, ctx, rect, title)`
  - `draw_cupertino_tab_bar(mut c, ctx, rect, items, active)`
  - `draw_cupertino_text_field(mut c, ctx, rect, placeholder, value, focused)`
  - `draw_cupertino_alert(mut c, ctx, rect, title, message, primary, cancel)`

## Adaptive (`pkg/mayil/adaptive.blood`)

Automatically selects Material 3 or Cupertino from `ctx.platform`. On Cupertino, `draw_adaptive_nav_bar` renders `draw_cupertino_tab_bar` when `items.len() > 0` and `draw_cupertino_nav_bar` when `items.len() == 0`.

- `draw_adaptive_button(mut c, ctx, rect, label, primary)`
- `draw_adaptive_card(mut c, ctx, rect, title, subtitle) -> MayilContext`
- `draw_adaptive_switch(mut c, ctx, rect, on, label)`
- `draw_adaptive_slider(mut c, ctx, rect, value, label)`
- `draw_adaptive_text_field(mut c, ctx, rect, label, value, focused)`
- `draw_adaptive_nav_bar(mut c, ctx, rect, title, items, active)`
