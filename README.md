# mayil

*Mayil* (மயில் — Tamil for **peacock**) is a pure-Blood, zero-FFI UI library (`caps: []` core) combining **6 design systems** (**Material 3**, **Cupertino**, **Stripe**, **Shadcn**, **Fluent 2**, **Neo-Brutalist**), **Adaptive** switching, customizable **Dynamic Island** building blocks, **Glassmorphic / Liquid Glass** surfaces, a pure-Blood **SVG Studio** (create, parse, edit, morph, interactive hit-testing), pure-Blood **animated GIF89a export** (`svg` → `.gif`), embedded **SVG / GIF / micro-video & AI chat indicators**, **24 built-in SVG icons**, **multilingual support** (Tamil, Japanese, Russian, Chinese, Latin, Arabic/RTL), an **AI-agent JSON catalog**, and **Figma-to-Blood codegen & rendering**.

* **Interactive GitHub Pages Gallery & SVG Playground:** <https://chargingtrex.github.io/mayil/>
* **Built-in Agent Skill & References:** [`skills/mayil/SKILL.md`](skills/mayil/SKILL.md)
* **Install as a Blood package:**
  ```sh
  blood pkg add --name=mayil https://github.com/ChargingTrex/mayil --tag=v0.2.0
  ```

Built on Blood `0.0.26` with pure first-party packages only: `color`, `image`, `motion`, `svg`, and `xml`.

## Design System Previews

| Material 3 · Dark Glass | Cupertino · Light Liquid | Stripe · Light Dashboard | Shadcn · Dark Zinc |
| :---: | :---: | :---: | :---: |
| ![M3 Dark Glass](docs/previews/m3-dark-glass.png) | ![Cupertino Light Liquid Glass](docs/previews/cupertino-light-liquid.png) | ![Stripe Light](docs/previews/stripe-light.png) | ![Shadcn Dark](docs/previews/shadcn-dark.png) |

| Fluent 2 · Dark Acrylic | Neo-Brutalist · Light | Multilingual (TA / JA / RU / ZH) | Figma JSON → Render |
| :---: | :---: | :---: | :---: |
| ![Fluent 2 Dark Glass](docs/previews/fluent-glass.png) | ![Neo-Brutalist Light](docs/previews/brutalist-light.png) | ![Multilingual](docs/previews/multilingual-i18n.png) | ![Figma Rendered](docs/previews/figma-rendered.png) |

## Pure-Blood Animated SVG Morph GIFs

Rendered headlessly by `mayil-demo svg gif` with zero FFI and `mayil`'s own GIF89a LZW encoder:

| AI Orb → Sparkle → Hexagon | Play ↔ Pause | Diamond → Star → Pulse |
| :---: | :---: | :---: |
| ![AI Orb Morph GIF](docs/previews/morph-ai-orb.gif) | ![Play Pause Morph GIF](docs/previews/morph-play-pause.gif) | ![Heart Star Morph GIF](docs/previews/morph-heart-star.gif) |

## Modules (`pkg/mayil`)

| File | Layer | What it provides |
| --- | --- | --- |
| `types.blood` | `core` | `Rgba`, WCAG 2.x contrast & `ensure_contrast`, `Rect`, `Platform` (6 design systems), `Brightness`, `SurfaceStyle`, `Accessibility`, `MayilContext`, `SemanticNode` |
| `canvas.blood` | `core` | Pure-Blood RGBA8 software canvas with SDF rounded-rect & continuous squircle rendering, progress rings, alpha blitting, semantic tree dump, and PNG encoding |
| `glass.blood` | `glass` | `GlassPreset` (`UltraThin`, `Thin`, `Regular`, `Thick`, `Liquid`, `OpaqueFallback`), separable O(w·h) backdrop blur, vibrancy saturation boost, frost grain, edge refraction, nested-glass blur reuse, and `ReduceTransparency` fallback |
| `material.blood` | `material` | Material 3 dynamic tonal palette (`M3Palette.from_seed`), `Button`, `Card`, `Switch`, `Slider`, `Chip`, `FAB`, linear/circular progress, `TextField`, `NavBar`, `Dialog` |
| `cupertino.blood` | `cupertino` | Apple HIG palette (`CupertinoPalette.for_brightness`), continuous squircles, Liquid Glass, `Button`, `Card`, `Switch`, `Slider`, `SegmentedControl`, `NavBar`, `TabBar`, `TextField`, `Alert` |
| `styles.blood` | `stripe` / `shadcn` / `fluent` / `brutalist` | WCAG-verified palettes & full widget suites for **Stripe** (including KPI metric cards + sparklines + delta badges), **Shadcn** (monochrome Zinc), **Fluent 2** (Windows 11 Acrylic/Mica), and **Neo-Brutalist** (bold 2.5px borders + hard offset shadows) |
| `adaptive.blood` | `adaptive` | Platform-switching wrappers (`draw_adaptive_button`, `card`, `switch`, `slider`, `text_field`, `nav_bar`) across all 6 platforms |
| `svg_studio.blood` | `svg_studio` | Pure-Blood SVG Studio: `SvgDoc` builder, XML serializer & transform baker, SVG markup parser, edit API (`set_fill`, `set_stroke`, `translate`, `scale`, `rotate`, `remove`, `recolor_all`), 48-point cross-shape morphing, `SvgTimeline`, 4 morph presets, and `InteractiveSvg` hit-testing/toggle state |
| `gif_encode.blood` | `svg_gif` | Pure-Blood animated GIF89a encoder: deterministic 256-color palette (6×6×6 RGB cube + grayscale + UI accents + transparent index `255`), 2×2 ordered Bayer dithering, variable-width LZW (`9..=12` bits), `NETSCAPE2.0` looping |
| `island.blood` | `island` | Cutout-aware Dynamic Island (`Hidden`, `Minimal`, `Compact`, `Expanded`), `OledBlack`/`CupertinoGlass`/`MaterialGlass`/`LiquidGlass`/`Custom`, 10 composable `IslandBlock` primitives, `IslandQueue`, and `motion.MORPH` spring interpolation |
| `media.blood` | `media` | `render_svg` (`pkg/svg` + luminance-preserving tint), `MayilGif` (`pkg/image` multi-frame decode/seek), `MayilClip` (sprite sheets & frame sequences), and AI chat indicators (`Thinking`, `Searching`, `ToolRunning`, `Streaming`, `Verifying`, `Done`, `Error`) |
| `icons.blood` | `icons` | 24 built-in 24×24 pure-Blood SVG icons + `icons_to_json()` |
| `i18n.blood` | `i18n` | Safe UTF-8 decoder, script/direction detection, combining-mark & wide-CJK width units, built-in bitmap glyphs (ASCII, 33-letter Cyrillic, core Tamil, core Kana/UI CJK + fallback), and honest `i18n_support_matrix()` |
| `catalog.blood` | `catalog` | Machine-readable element entries (`catalog_items`, `catalog_filter`, `catalog_to_json`) for AI agents & GitHub Pages |
| `figma.blood` | `figma` | Pure-Blood Figma REST API JSON parser, widget inference, `figma_to_blood_code`, and `render_figma_json` |

## CLI Usage (`apps/mayil-demo`)

```sh
# Render any of the 6 design systems
mayil-demo render --platform material --surface glass --theme dark --island compact --ai thinking -o m3.png
mayil-demo render --platform cupertino --surface glass --theme light --island expanded --island-style liquid --ai tool -o cup.png
mayil-demo render --platform stripe --surface solid --theme light --island compact --ai streaming -o stripe.png
mayil-demo render --platform shadcn --surface solid --theme dark --island compact --ai thinking -o shadcn.png
mayil-demo render --platform fluent --surface glass --theme dark --island compact --ai verifying -o fluent.png
mayil-demo render --platform brutalist --surface solid --theme light --island compact --ai tool -o brutal.png

# SVG Studio: create, edit, morph, export animated GIF89a, and simulate interactions
mayil-demo svg create ai-orb --size 160 -o orb.svg --render orb.png
mayil-demo svg edit orb.svg --id core --fill "#2dd4bf" --rotate 45 -o orb2.svg --render orb2.png
mayil-demo svg morph play-pause --t 0.5 --size 160 -o mid.svg --render mid.png
mayil-demo svg gif ai-orb --size 160 --fps 15 -o morph-ai-orb.gif
mayil-demo svg gif-files a.svg b.svg --size 160 --fps 15 --duration-ms 800 -o morph.gif
mayil-demo svg interactive ai-orb --size 160 --hover 80,80 --click 80,80 -o active.svg --render active.png

# AI-agent discovery (machine-readable JSON)
mayil-demo catalog --json
mayil-demo catalog --json --layer svg_studio
mayil-demo icons --json
mayil-demo i18n --json

# Figma JSON -> Blood code + direct PNG render
mayil-demo figma examples/sample_figma.json \
  --platform stripe --surface solid --theme light \
  --fn render_stripe_screen --out-code screen.blood --render preview.png
```

## Build & Test

Requires [Blood](https://github.com/anomalyco/blood) `0.0.26` (pre-alpha).

```sh
blood pkg lock
blood test
blood lint
blood build --release
```

## Scope & Pre-Alpha Note

* `mayil` targets **deterministic headless software rendering** (PNG/GIF89a + semantic tree dumps, zero OS window or GPU driver required). Direct `pkg/ui` GPU window integration, native system font shaping (for full Indic/CJK/Arabic), and mobile ActivityKit/Android overlay hosts are future layers on top of this core.
* Blood `0.0.26` is early pre-alpha software; APIs may change before `1.0`.

## License

MIT License — see [LICENSE](LICENSE).
