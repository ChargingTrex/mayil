# Design Systems Reference — Stripe, Shadcn, Fluent 2 & Neo-Brutalist

All 4 design systems live in `pkg/mayil/styles.blood`, integrate directly into `Platform` and `draw_adaptive_*`, support `.Solid` and `.Glass`, enforce WCAG 2.x contrast (`>= 4.5` normal, `>= 7.0` high contrast), and record semantic nodes.

## 1. Stripe (`Platform.Stripe`)
Fintech dashboard look: Blurple (`#635BFF` light / `#7A73FF` dark), Slate ink, emerald positive deltas, crisp `6px` radius, hairline slate borders, and top Blurple→Cyan mesh accent bars on cards.
- `StripePalette.for_brightness(brightness, high_contrast)`
- `draw_stripe_metric_card(mut c, ctx, rect, title, value, delta, positive, sparkline)`
- `draw_stripe_button(..., kind: .Primary | .Secondary | .Ghost)`
- `draw_stripe_card`, `draw_stripe_badge`, `draw_stripe_switch`, `draw_stripe_slider`, `draw_stripe_text_field`, `draw_stripe_nav_bar`

## 2. Shadcn (`Platform.Shadcn`)
Monochrome Zinc palette inspired by shadcn/ui: inverted primary buttons, hairline borders, `8px` radius, crisp focus ring.
- `ShadcnPalette.for_brightness(brightness, high_contrast)`
- `draw_shadcn_button(..., kind: .Default | .Secondary | .Outline | .Ghost)`
- `draw_shadcn_card`, `draw_shadcn_badge(solid)`, `draw_shadcn_switch`, `draw_shadcn_slider`, `draw_shadcn_text_field`, `draw_shadcn_nav_bar`

## 3. Fluent 2 (`Platform.Fluent`)
Windows 11 Mica/Acrylic feel: Fluent Blue (`#0078D4` / `#4CC2FF`), translucent glass cards, `6px` radius, and signature `3px` bottom accent focus underline on text fields.
- `FluentPalette.for_brightness(brightness, high_contrast)`
- `draw_fluent_button(..., kind: .Accent | .Standard | .Subtle)`
- `draw_fluent_card`, `draw_fluent_switch`, `draw_fluent_slider`, `draw_fluent_text_field`, `draw_fluent_nav_bar`

## 4. Neo-Brutalist (`Platform.Brutalist`)
Sharp corners, bold `2.5px` high-contrast borders, solid `+4,+4` offset drop shadows, Electric Yellow (`#FFE500` light) / Neon Mint (`#5CF2A8` dark) accents.
- `BrutalistPalette.for_brightness(brightness, high_contrast)`
- `draw_brutalist_button(..., kind: .Primary | .Secondary)`
- `draw_brutalist_card`, `draw_brutalist_switch`, `draw_brutalist_slider`, `draw_brutalist_text_field`, `draw_brutalist_nav_bar`

## 5. Impeccable (`Platform.Impeccable`)
Inspired by Paul Bakaus's `impeccable.style`: anti-"AI slop" warm parchment (`#FAF7F2`), Amber (`#B87400`), and Burnt Orange (`#C55221`) editorial poster blocks. Never uses purple gradients, blur glass, or hard offset shadows.
- `ImpeccablePalette.for_brightness(brightness, high_contrast)`
- `draw_impeccable_editorial_band(mut c, ctx, rect, title, statement, cta_label)`
- `draw_impeccable_button(..., kind: .Primary | .Editorial | .Outline | .Quiet)`
- `draw_impeccable_card`, `draw_impeccable_switch`, `draw_impeccable_slider`, `draw_impeccable_text_field`, `draw_impeccable_nav_bar`

## 6. Hallmark (`Platform.Hallmark`)
Inspired by Together AI's Hallmark v2.0.0 Floor: archival paper stock (`Coral`, `Almanac`, `Atelier`), two rule weights (`2px` heavy + `1px` hairline), one chromatic signal color, zero shadows, zero nested cards.
- `HallmarkPalette.for_theme(theme, brightness, high_contrast)` / `HallmarkPalette.for_brightness(...)`
- `draw_hallmark_specimen(mut c, ctx, rect, theme, heading, figure, rows)`
- `draw_hallmark_button(..., kind: .Primary | .Secondary | .Link)`
- `draw_hallmark_card`, `draw_hallmark_switch`, `draw_hallmark_slider`, `draw_hallmark_text_field`, `draw_hallmark_nav_bar`
