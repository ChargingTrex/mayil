# mayil

[![BloodPkg](https://bloodpkg.org/badge/chargingtrex/mayil.svg)](https://bloodpkg.org/pkg/chargingtrex/mayil/)

*Mayil* (மயில் — Tamil for **peacock**) is a pure-Blood, zero-FFI UI library (`caps: []` core) combining **Material 3**, **Cupertino**, **Adaptive** switching, customizable **Dynamic Island** building blocks, **Glassmorphic / Liquid Glass** surfaces, embedded **SVG / GIF / micro-video & AI chat indicators**, **24 built-in SVG icons**, **multilingual support** (Tamil, Japanese, Russian, Chinese, Latin, Arabic/RTL), an **AI-agent JSON catalog**, and **Figma-to-Blood codegen & rendering**.

* **Interactive GitHub Pages Gallery:** <https://chargingtrex.github.io/mayil/>
* **Built-in Agent Skill & References:** [`skills/mayil/SKILL.md`](skills/mayil/SKILL.md)
* **Install as a Blood package:**
  ```sh
  blood pkg add --name=mayil https://github.com/ChargingTrex/mayil --tag=v0.1.0
  ```

Built on Blood `0.0.26` with pure first-party packages only: `color`, `image`, `motion`, `svg`, and `xml`.

## Previews

| Material 3 · Dark Glass | Cupertino · Light Liquid Glass | Multilingual (TA / JA / RU / ZH) | Figma JSON → Direct Render |
| :---: | :---: | :---: | :---: |
| ![M3 Dark Glass](docs/previews/m3-dark-glass.png) | ![Cupertino Light Liquid Glass](docs/previews/cupertino-light-liquid.png) | ![Multilingual](docs/previews/multilingual-i18n.png) | ![Figma Rendered](docs/previews/figma-rendered.png) |

## Modules (`pkg/mayil`)

| File | Layer | What it provides |
| --- | --- | --- |
| `types.blood` | `core` | `Rgba`, WCAG 2.x contrast & `ensure_contrast`, `Rect`, `Platform`, `Brightness`, `SurfaceStyle`, `Accessibility`, `MayilContext`, `SemanticNode` |
| `canvas.blood` | `core` | Pure-Blood RGBA8 software canvas with SDF rounded-rect & continuous squircle rendering, progress rings, alpha blitting, semantic tree dump, and PNG encoding |
| `glass.blood` | `glass` | `GlassPreset` (`UltraThin`, `Thin`, `Regular`, `Thick`, `Liquid`, `OpaqueFallback`), separable O(w·h) backdrop blur, vibrancy saturation boost, frost grain, edge refraction, nested-glass blur reuse, and `ReduceTransparency` fallback |
| `material.blood` | `material` | Material 3 dynamic tonal palette (`M3Palette.from_seed`), `Button`, `Card`, `Switch`, `Slider`, `Chip`, `FAB`, linear/circular progress, `TextField`, `NavBar`, `Dialog` |
| `cupertino.blood` | `cupertino` | Apple HIG palette (`CupertinoPalette.for_brightness`), continuous squircles, Liquid Glass, `Button`, `Card`, `Switch`, `Slider`, `SegmentedControl`, `NavBar`, `TabBar`, `TextField`, `Alert` |
| `adaptive.blood` | `adaptive` | Platform-switching wrappers (`draw_adaptive_button`, `card`, `switch`, `slider`, `text_field`, `nav_bar`) driven by `MayilContext.platform` |
| `island.blood` | `island` | Cutout-aware Dynamic Island (`Hidden`, `Minimal`, `Compact`, `Expanded`), `OledBlack`/`CupertinoGlass`/`MaterialGlass`/`LiquidGlass`/`Custom`, 10 composable `IslandBlock` primitives, `IslandQueue`, and `motion.MORPH` spring interpolation |
| `media.blood` | `media` | `render_svg` (`pkg/svg` + luminance-preserving tint), `MayilGif` (`pkg/image` multi-frame decode/seek), `MayilClip` (sprite sheets & frame sequences), and AI chat indicators (`Thinking`, `Searching`, `ToolRunning`, `Streaming`, `Verifying`, `Done`, `Error`) |
| `icons.blood` | `icons` | 24 built-in 24×24 pure-Blood SVG icons (`home`, `search`, `settings`, `sparkle`, `brain`, `bot`, `terminal`, `play`, `pause`, `mic`, `waveform`, `check`, `close`, `plus`, `bell`, `lock`, `sun`, `moon`, `layers`, `code`, `figma`, `globe`, `image`, `send`) + `icons_to_json()` |
| `i18n.blood` | `i18n` | Safe UTF-8 decoder, script/direction detection, combining-mark & wide-CJK width units, built-in bitmap glyphs (ASCII, 33-letter Cyrillic, core Tamil, core Kana/UI CJK + fallback), and honest `i18n_support_matrix()` |
| `catalog.blood` | `catalog` | 61 machine-readable element entries (`catalog_items`, `catalog_filter`, `catalog_to_json`) for AI agents & GitHub Pages |
| `figma.blood` | `figma` | Pure-Blood Figma REST API JSON (`/files`, `/nodes`, or direct `FRAME`) parser, widget inference, `figma_to_blood_code`, and `render_figma_json` |

## CLI Usage (`apps/mayil-demo`)

```sh
# Render Material 3 Glass + Dynamic Island Compact + AI Thinking
mayil-demo render --platform material --surface glass --theme dark \
  --island compact --island-style glass --ai thinking --t-ms 420 -o m3.png

# Render Cupertino Liquid Glass + Dynamic Island Expanded + Tool Running
mayil-demo render --platform cupertino --surface glass --theme light \
  --island expanded --island-style liquid --ai tool --t-ms 850 -o cup.png

# Render Multilingual Showcase (Tamil, Japanese, Russian, Chinese, Latin)
mayil-demo render-i18n --surface glass --theme dark -o i18n.png

# Dump accessibility / semantic tree
mayil-demo semantics --platform cupertino --island expanded --ai tool --t-ms 850

# AI-agent discovery (machine-readable JSON)
mayil-demo catalog --json
mayil-demo catalog --json --layer island
mayil-demo icons --json
mayil-demo i18n --json

# Figma JSON -> Blood code + direct PNG render
mayil-demo figma examples/sample_figma.json \
  --platform cupertino --surface glass --theme dark \
  --fn render_ai_screen \
  --out-code screen.blood \
  --render preview.png
```

## Multilingual Compatibility (Honest Summary)

| Script | Sample | Headless CPU (`mayil` today) | Native / Web Future |
| --- | --- | --- | --- |
| **Latin** | `MAYIL UI 0.1` | Full 5×7 ASCII bitmap glyphs | System font shaping |
| **Russian (Cyrillic)** | `Майил Привет` | Full 33-letter 5×7 Cyrillic (`А-Я`, `а-я`, `Ё`/`ё`) | System font shaping |
| **Tamil** | `மயில் வணக்கம்` | Core 7×7 Tamil glyphs (zero-width vowel signs/pulli) + fallback box | Full HarfBuzz/CoreText conjunct shaping |
| **Japanese** | `まいる 思考中` | Double-width Kana + UI CJK 7×7 glyphs + fallback box | Full system CJK font coverage |
| **Chinese** | `孔雀 思考中` | Double-width UI Han 7×7 glyphs + fallback box | Full system Han font coverage |
| **Arabic / RTL** | `مرحبا` | RTL detection (`detect_direction`) + fallback box | Full BiDi & contextual shaping |

## Build & Test

Requires [Blood](https://github.com/anomalyco/blood) `0.0.26` (pre-alpha).

```sh
blood pkg lock
blood test
blood lint
blood build
```

## Scope & Pre-Alpha Note

* `mayil` currently targets **deterministic headless software rendering** (PNG + semantic tree dumps, zero OS window or GPU driver required). Direct `pkg/ui` GPU window integration, native system font shaping (for full Indic/CJK/Arabic), and mobile ActivityKit/Android overlay hosts are future layers on top of this core.
* Blood `0.0.26` is early pre-alpha software; APIs may change before `1.0`.

## License

MIT License — see [LICENSE](LICENSE).
