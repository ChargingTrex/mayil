---
name: mayil
description: Build, inspect, convert Figma designs to, edit/morph/animate SVGs as GIF89a, and render pure-Blood Material 3, Cupertino, Stripe, Shadcn, Fluent 2, Neo-Brutalist, Adaptive, Glassmorphic/Liquid Glass, Dynamic Island, and multilingual UIs using `mayil` and `mayil-demo`.
---

# mayil — Pure-Blood UI Library & SVG Studio Skill

*Mayil* (மயில் — Tamil for peacock) is a pure-Blood (`caps: []`, zero FFI) UI library with **8 design systems** (Material 3, Cupertino, Stripe, Shadcn, Fluent 2, Neo-Brutalist, Impeccable, Hallmark), deterministic headless PNG rendering, **SVG Studio** (create, parse, edit, morph, interactive hit-testing), pure-Blood **animated GIF89a encoding**, **248 standalone vector icons across 9 popular UI packs**, Dynamic Island building blocks, Glassmorphic / Liquid Glass surfaces, multilingual text layout, AI chat indicators, and Figma-to-Blood codegen.

## Agent-First Discovery Workflow

1. **List every available element (machine-readable JSON):**
   ```sh
   mayil-demo catalog --json
   mayil-demo catalog --json --layer impeccable
   mayil-demo catalog --json --layer hallmark
   mayil-demo catalog --json --layer svg_studio
   ```
2. **Browse, filter & render standalone icons (248 icons · 9 packs):**
   ```sh
   mayil-demo icons --json
   mayil-demo icons --json --pack material
   mayil-demo icons --pack cupertino --search spark
   mayil-demo icon auto_awesome --pack material --size 160 --tint "#2dd4bf" --container squircle -o icon.png --svg icon.svg
   mayil-demo icon-sheet --cols 6 --size 64 --max 24 --theme dark -o sheet.png
   ```
3. **Check honest script/language support (Tamil, Japanese, Russian, Chinese, Latin, Arabic/RTL):**
   ```sh
   mayil-demo i18n --json
   ```
4. **Render any of the 8 design systems:**
   ```sh
   mayil-demo render --platform stripe --surface solid --theme light --ai streaming -o stripe.png
   mayil-demo render --platform impeccable --surface solid --theme light --island hidden -o impeccable.png
   mayil-demo render --platform hallmark --surface solid --theme light --island hidden -o hallmark.png
   ```
5. **Create, edit, morph, interact with SVGs, or export animated GIF89a:**
   ```sh
   mayil-demo svg create ai-orb --size 160 -o orb.svg --render orb.png
   mayil-demo svg edit orb.svg --id core --fill "#2dd4bf" --rotate 45 -o orb2.svg --render orb2.png
   mayil-demo svg morph play-pause --t 0.5 --size 160 -o mid.svg --render mid.png
   mayil-demo svg gif ai-orb --size 160 --fps 15 -o morph-ai-orb.gif
   mayil-demo svg gif-files a.svg b.svg --size 160 --fps 15 --duration-ms 800 -o morph.gif
   mayil-demo svg interactive ai-orb --size 160 --hover 80,80 --click 80,80 --render active.png
   ```
6. **Convert a Figma JSON file to Blood code and optionally preview it:**
   ```sh
   mayil-demo figma examples/sample_figma.json \
     --platform stripe --surface solid --theme light \
     --fn render_stripe_screen --out-code screen.blood --render preview.png
   ```

## Detailed References

- [Widgets (Material 3, Cupertino & Adaptive)](references/widgets.md)
- [Design Systems (Stripe, Shadcn, Fluent 2, Neo-Brutalist)](references/design-systems.md)
- [SVG Studio, Morphing, Interactive SVGs & GIF89a Export](references/svg-studio.md)
- [Dynamic Island & Glassmorphic / Liquid Glass](references/island-and-glass.md)
- [Media (SVG, GIF, Clip), AI Chat Indicators & 24 Icons](references/media-and-ai.md)
- [Multilingual (Tamil, Japanese, Russian, Chinese) & Figma-to-Code](references/i18n-and-figma.md)

## Quick Rules

- Keep `pkg/mayil` zero-FFI (`caps: []`).
- Pass `inner_ctx` returned by `draw_*_card` into child widgets so nested glass reuses the parent backdrop blur (`glass_depth > 0`).
- Always honor `MayilContext.a11y.reduce_transparency`, `reduce_motion`, and `high_contrast`.
- Drive animations and GIF morphs deterministically from `clock_ms`.
