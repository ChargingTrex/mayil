# mayil

*Mayil* (மயில் — Tamil for **peacock**) is a pure-Blood, zero-FFI UI library (`caps: []` core) combining **8 design systems** (**Material 3**, **Cupertino**, **Stripe**, **Shadcn**, **Fluent 2**, **Neo-Brutalist**, **Impeccable**, **Hallmark**), **248 standalone vector icons across 9 popular UI packs**, **Adaptive** switching, customizable **Dynamic Island** building blocks, **Glassmorphic / Liquid Glass** surfaces, a pure-Blood **SVG Studio** (create, parse, edit, morph, interactive hit-testing), pure-Blood **animated GIF89a export**, **multilingual support** (Tamil, Japanese, Russian, Chinese, Latin, Arabic/RTL), an **AI-agent JSON catalog**, and **Figma-to-Blood codegen & rendering**.

* **Interactive GitHub Pages Gallery, Icon Explorer & SVG Playground:** <https://chargingtrex.github.io/mayil/>
* **Built-in Agent Skill & References:** [`skills/mayil/SKILL.md`](skills/mayil/SKILL.md)
* **Install as a Blood package:**
  ```sh
  blood pkg add --name=mayil https://github.com/ChargingTrex/mayil --tag=v0.3.0
  ```

Built on Blood `0.0.26` with pure first-party packages only: `color`, `image`, `motion`, `svg`, and `xml`.

## Design System & Standalone Icon Previews

| Material 3 · Dark Glass | Cupertino · Light Liquid | Stripe · Light Dashboard | Shadcn · Dark Zinc |
| :---: | :---: | :---: | :---: |
| ![M3 Dark Glass](docs/previews/m3-dark-glass.png) | ![Cupertino Light Liquid Glass](docs/previews/cupertino-light-liquid.png) | ![Stripe Light](docs/previews/stripe-light.png) | ![Shadcn Dark](docs/previews/shadcn-dark.png) |

| Fluent 2 · Dark Acrylic | Neo-Brutalist · Light | Impeccable · Editorial | Hallmark · Archival Folio |
| :---: | :---: | :---: | :---: |
| ![Fluent 2 Dark Glass](docs/previews/fluent-glass.png) | ![Neo-Brutalist Light](docs/previews/brutalist-light.png) | ![Impeccable Light](docs/previews/impeccable-light.png) | ![Hallmark Light](docs/previews/hallmark-light.png) |

| Standalone Icon Contact Sheet | Multilingual (TA / JA / RU / ZH) | Figma JSON → Render | Standalone Squircle Icon |
| :---: | :---: | :---: | :---: |
| ![Standalone Icons](docs/previews/icons-standalone.png) | ![Multilingual](docs/previews/multilingual-i18n.png) | ![Figma Rendered](docs/previews/figma-rendered.png) | ![Sparkle Icon](docs/previews/icon-sparkle-standalone.png) |

## Pure-Blood Animated SVG Morph GIFs

| AI Orb → Sparkle → Hexagon | Play ↔ Pause | Diamond → Star → Pulse |
| :---: | :---: | :---: |
| ![AI Orb Morph GIF](docs/previews/morph-ai-orb.gif) | ![Play Pause Morph GIF](docs/previews/morph-play-pause.gif) | ![Heart Star Morph GIF](docs/previews/morph-heart-star.gif) |

## 9 Clean-Room Pure-Blood Icon Packs (248 Icons)

| Pack ID | Name | Count | Notes |
| --- | --- | :---: | --- |
| `mayil` | Mayil Core | 24 | Original pure-Blood core UI & AI icons |
| `material` | Material Symbols (M3) | 40 | Clean-room pure-Blood M3 core subset |
| `cupertino` | Cupertino / SF-style | 40 | Clean-room Apple HIG equivalents (not proprietary Apple assets) |
| `lucide` | Lucide-style | 32 | Clean-room developer & UI stroke subset |
| `heroicons` | Heroicons-style | 24 | Clean-room Tailwind/product UI subset |
| `tabler` | Tabler-style | 24 | Clean-room design, media & device subset |
| `phosphor` | Phosphor-style | 24 | Clean-room creative & AI UI subset |
| `feather` | Feather-style | 20 | Clean-room lightweight stroke subset |
| `bootstrap` | Bootstrap-style | 20 | Clean-room dashboard & business subset |

## CLI Usage (`apps/mayil-demo`)

```sh
# Render any of the 8 design systems
mayil-demo render --platform impeccable --surface solid --theme light --island hidden -o impeccable.png
mayil-demo render --platform hallmark --surface solid --theme light --island hidden -o hallmark.png
mayil-demo render --platform stripe --surface solid --theme light --island compact --ai streaming -o stripe.png

# Standalone icons & contact sheets (248 icons across 9 packs)
mayil-demo icons --json --pack material
mayil-demo icon auto_awesome --pack material --size 160 --tint "#2dd4bf" --container squircle -o icon.png --svg icon.svg
mayil-demo icon-sheet --cols 6 --size 64 --max 24 --theme dark --tint "#2dd4bf" -o icons-standalone.png

# SVG Studio: create, edit, morph, export animated GIF89a, and simulate interactions
mayil-demo svg create ai-orb --size 160 -o orb.svg --render orb.png
mayil-demo svg edit orb.svg --id core --fill "#2dd4bf" --rotate 45 -o orb2.svg --render orb2.png
mayil-demo svg gif ai-orb --size 160 --fps 15 -o morph-ai-orb.gif
```

## Build & Test

```sh
blood test
blood lint
blood build --release
```

## License

MIT License — see [LICENSE](LICENSE).
