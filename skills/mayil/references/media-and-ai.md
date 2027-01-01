# `mayil` Media, AI Indicators & Icons Reference

## Media (`pkg/mayil/media.blood`)

- **SVG:** `render_svg(svg_bytes: [u8], width: u32, height: u32, tint: Option<Rgba>) -> MediaFrame fails { Error }`
  - Backed by Blood's pure `pkg/svg`.
  - Uses **luminance-preserving tinting** (`out = src * tint / 255`), so white areas adopt the tint while dark inner strokes stay crisp.
- **Animated GIF:** `MayilGif.decode(gif_bytes)` + `MayilGif.frame_at(g, clock_ms, reduce_motion)`
  - Backed by Blood's pure `pkg/image` (`gif_open` / `gif_next`).
  - Normalizes `0 ms` delays to `100 ms`, caps at `256` frames, obeys `loop_count`, and freezes on frame 0 when `reduce_motion` is true.
- **Micro-Video / Sprite Sheets:** `MayilClip.from_frames(...)`, `MayilClip.from_sprite_sheet(...)`, `MayilClip.frame_at(clip, clock_ms, reduce_motion)`.

## AI Chat & Agent Indicators

- **`AiState`:** `Thinking`, `Searching`, `ToolRunning`, `Streaming`, `Verifying`, `Done`, `Error`.
- **`draw_ai_indicator(mut c, ctx, rect, state, label, custom_media, show_timer)`**
  - Renders custom SVG/GIF/Clip frame or built-in animated orb/dots driven deterministically by `ctx.clock_ms` (static when `reduce_motion` is true).
  - Formats elapsed time as `N.Ns` / `M:SS`, enforces WCAG contrast, and emits `"ai_status"` semantic nodes.

## 248 Standalone Vector Icons Across 9 Packs (`icons.blood`, `icon_packs_os.blood`, `icon_packs_ui.blood`)

- **Packs:** `mayil` (24), `material` (40, Material Symbols M3), `cupertino` (40, clean-room Apple HIG / SF-style equivalents), `lucide` (32), `heroicons` (24), `tabler` (24), `phosphor` (24), `feather` (20), `bootstrap` (20).
- **APIs:** `all_icons()`, `icon_packs()`, `icons_in_pack(pack)`, `icons_filter(query, pack, category)`, `icon_svg_in_pack(pack, name)`, `render_icon_pack(pack, name, size, tint)`, `draw_icon(mut c, ctx, rect, name, pack, tint, container)`, `render_icon_sheet(pack, cols, cell_size, max_icons, brightness, tint)`.
- **Containers:** `IconContainer.Plain`, `.Circle`, `.Squircle`, `.Rounded`, `.Glass`.
- **CLI:**
  ```sh
  mayil-demo icons --json --pack material
  mayil-demo icon auto_awesome --pack material --size 160 --tint "#2dd4bf" --container squircle -o icon.png --svg icon.svg
  mayil-demo icon-sheet --cols 6 --size 64 --max 24 --theme dark -o sheet.png
  ```
- **Attribution note:** All 9 packs are clean-room, license-safe pure-Blood SVG equivalents (Cupertino / SF-style entries are NOT redistributed proprietary Apple assets).
