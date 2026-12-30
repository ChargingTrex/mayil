---
name: mayil
description: Build, inspect, convert Figma designs to, and render pure-Blood Material 3, Cupertino, Adaptive, Glassmorphic/Liquid Glass, Dynamic Island, multilingual, and SVG/GIF/AI-chat UIs using `mayil` and `mayil-demo`.
---

# mayil — Pure-Blood UI Library Skill

*Mayil* (மயில் — Tamil for peacock) is a pure-Blood (`caps: []`, zero FFI) UI library with deterministic headless PNG rendering, semantic-tree inspection, multilingual text layout, 24 built-in SVG icons, Dynamic Island building blocks, Glassmorphic / Liquid Glass surfaces, AI chat indicators, and Figma-to-Blood code generation.

## Agent-First Discovery Workflow

1. **List every available element (machine-readable JSON):**
   ```sh
   mayil-demo catalog --json
   mayil-demo catalog --json --layer island
   mayil-demo catalog --json --search button
   ```
2. **List all 24 built-in pure-Blood SVG icons:**
   ```sh
   mayil-demo icons --json
   ```
3. **Check honest script/language support (Tamil, Japanese, Russian, Chinese, Latin, Arabic/RTL):**
   ```sh
   mayil-demo i18n --json
   ```
4. **Convert a Figma JSON file to Blood code and optionally preview it:**
   ```sh
   mayil-demo figma examples/sample_figma.json \
     --platform cupertino --surface glass --theme dark \
     --fn render_ai_screen \
     --out-code screen.blood \
     --render preview.png
   ```
5. **Render deterministic previews & inspect accessibility semantics:**
   ```sh
   mayil-demo render --platform material --surface glass --theme dark \
     --island compact --island-style glass --ai thinking --t-ms 420 -o m3.png
   mayil-demo semantics --platform cupertino --island expanded --ai tool --t-ms 850
   mayil-demo render-i18n --surface glass --theme dark -o i18n.png
   ```

## Detailed References

- [Widgets (Material 3, Cupertino & Adaptive)](references/widgets.md)
- [Dynamic Island & Glassmorphic / Liquid Glass](references/island-and-glass.md)
- [Media (SVG, GIF, Clip), AI Chat Indicators & 24 Icons](references/media-and-ai.md)
- [Multilingual (Tamil, Japanese, Russian, Chinese) & Figma-to-Code](references/i18n-and-figma.md)

## Quick Rules

- Keep `pkg/mayil` zero-FFI (`caps: []`).
- Pass `inner_ctx` returned by `draw_m3_card`, `draw_cupertino_card`, or `draw_adaptive_card` into child widgets so nested glass reuses the parent backdrop blur (`glass_depth > 0`).
- Always honor `MayilContext.a11y.reduce_transparency`, `reduce_motion`, and `high_contrast`.
- Drive animations from `MayilContext.clock_ms` for deterministic PNG snapshot tests.
