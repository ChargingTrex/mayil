# `mayil` Multilingual (i18n) & Figma-to-Code Reference

## Multilingual Support (`pkg/mayil/i18n.blood`)

`Canvas.draw_text` and `measure_text` route automatically through `draw_unicode_text` and `measure_unicode_text`. Run `mayil-demo i18n --json` for the live matrix.

| Script | Sample | UTF-8 & Layout | Headless CPU Renderer | Native / Web Future |
| --- | --- | --- | --- | --- |
| **Latin** | `MAYIL UI 0.1` | Full UTF-8, LTR | Full ASCII 5×7 bitmap glyphs | System font shaping |
| **Russian (Cyrillic)** | `Майил Привет` | Full UTF-8, LTR | Full 33-letter Cyrillic 5×7 glyphs (`А-Я`, `а-я`, `Ё`/`ё`) | System font shaping |
| **Tamil** | `மயில் வணக்கம்` | Full UTF-8, combining mark width `0`, LTR | Core Tamil 7×7 glyphs (`அ-ஔ`, `க-ன`, vowel signs & pulli) + fallback box | Full HarfBuzz/CoreText/DirectWrite conjunct shaping |
| **Japanese** | `まいる 思考中` | Full UTF-8, wide CJK width `2`, LTR | Core Hiragana/Katakana + UI CJK 7×7 glyphs + fallback box | Full system font coverage |
| **Chinese** | `孔雀 思考中` | Full UTF-8, wide CJK width `2`, LTR | Core UI CJK 7×7 glyphs + fallback box | Full system font coverage |
| **Arabic / RTL** | `مرحبا` | Full UTF-8, RTL detection (`detect_direction`) | Fallback glyph box (no HarfBuzz shaping/bidi reorder yet) | Full bidi & shaping via host text engine |

**Honest note:** Headless CPU rendering uses compact built-in pure-Blood bitmap glyphs (zero OS font dependencies). Complex Indic conjunct reordering, full 20,000+ CJK ideographs, and Arabic contextual joining/bidi require a system font shaper (`HarfBuzz` / `CoreText` / browser text engine) on native/web hosts.

## Figma-to-Mayil Codegen & Renderer (`pkg/mayil/figma.blood`)

Accepts all three common Figma JSON shapes:
1. Figma REST API file JSON (`document -> CANVAS -> FRAME`)
2. Figma `/nodes` response (`nodes.<id>.document`)
3. Direct root `FRAME` JSON object

### CLI Usage

```sh
mayil-demo figma examples/sample_figma.json \
  --platform cupertino --surface glass --theme dark \
  --fn render_ai_screen \
  --out-code generated_screen.blood \
  --render rendered_preview.png
```

### Widget Inference Heuristics (`infer_figma_widget`)

- Name contains `island` → `DynamicIsland`
- Name contains `thinking` / `ai status` / `agent` → `AiStatus`
- Name contains `button` / `btn` / `cta` → `Button`
- Name contains `switch` / `toggle` → `Switch`
- Name contains `slider` → `Slider`
- Name contains `input` / `prompt` / `textfield` / `search` → `TextField`
- Name contains `chip` / `pill` / `tag` → `Chip`
- Name contains `nav` / `tabbar` / `tab bar` → `NavBar`
- Visible `BACKGROUND_BLUR` effect → `GlassCard`
- Name contains `card` / `panel` / `sheet` → `Card`
- `type == "TEXT"` → `Label`, `type == "ELLIPSE"` → `Circle`, else `Shape`
