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

## 24 Built-in Pure-Blood SVG Icons (`pkg/mayil/icons.blood`)

Use `mayil.render_icon(name, size, tint)` or `mayil.icon_svg(name)`. List all metadata as JSON via `mayil-demo icons --json`:

`home`, `search`, `settings`, `sparkle`, `brain`, `bot`, `terminal`, `play`, `pause`, `mic`, `waveform`, `check`, `close`, `plus`, `bell`, `lock`, `sun`, `moon`, `layers`, `code`, `figma`, `globe`, `image`, `send`.
