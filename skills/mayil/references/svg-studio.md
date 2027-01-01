# SVG Studio, Morphing, Interactive SVGs & GIF89a Reference

Pure-Blood (`caps: []`) vector authoring, editing, morphing, interactive hit-testing, and animated GIF89a encoding (`pkg/mayil/svg_studio.blood` & `pkg/mayil/gif_encode.blood`).

## Create & Serialize
- `SvgDoc.new(width, height, bg)`
- Builders: `add_rect`, `add_circle`, `add_ellipse`, `add_line`, `add_polygon`, `add_polyline`, `add_path`, `add_regular_polygon`, `add_star`
- `doc.to_svg()` — readable SVG 1.1 XML
- `doc.to_svg_baked()` — bakes transforms directly into geometry coordinates (converts rotated rects/ellipses to polygons) for exact `pkg/svg` rendering
- `doc.render(width, height) -> MediaFrame fails { Error }`

## Parse & Edit Existing SVGs
- `SvgDoc.parse(svg_markup) -> SvgDoc fails { Error }`
- `set_fill(id, fill)`, `set_stroke(id, stroke, width)`, `set_opacity(id, opacity)`, `set_visible(id, visible)`
- `translate(id, dx, dy)`, `scale(id, sx, sy)`, `rotate(id, deg, pivot_x, pivot_y)`
- `set_shape(id, shape)`, `remove(id)`, `recolor_all(from, to) -> u32`

## Morphing & Timelines
- `SvgEasing`: `.Linear`, `.EaseInOut`, `.EaseOutCubic`, `.Spring`
- `morph_shape(a, b, t)` — parameter interpolation for matching variants; smooth 48-point closed-ring polygon morph across mixed shapes
- `morph_doc(a, b, t, easing)` — matches by `id`, fades unmatched elements cleanly
- `SvgTimeline { frames, durations_ms, easing, loop_anim }` with `doc_at(clock_ms, reduce_motion)`, `frame_at(...)`, `to_clip(w, h, fps)`
- Built-in presets: `ai-orb`, `play-pause`, `menu-close`, `heart-star`

## Interactive SVGs
- `InteractiveSvg.new(base, rules)` / `preset_interactive_svg(name, size)` (`"ai-orb"`, `"play-pause"`, `"heart-star"`)
- `isvg.on_pointer_move(x, y)`, `on_pointer_down(x, y)`, `on_pointer_up(x, y, clock_ms)` (toggles active state & starts morph)
- `draw_interactive_svg(mut c, ctx, rect, isvg, label)` — renders onto `Canvas` and records semantic role `"interactive_svg"`

## Animated GIF89a Encoding
- `encode_gif(frames, delays_ms, loop_count) -> Vec<u8> fails { Error }`
- `svg_timeline_to_gif(tl, width, height, fps, loop_count) -> Vec<u8> fails { Error }`
- `svg_frames_to_gif(docs, delays_ms, width, height, loop_count) -> Vec<u8> fails { Error }`
- Deterministic 256-color palette (6×6×6 RGB cube + 24 grayscale + 15 UI accents + transparent index `255`), 2×2 Bayer dithering, variable-width LZW (`9..=12` bits), and `NETSCAPE2.0` looping extension.
