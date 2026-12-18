# Design

A technical-drawing look: thin lines, a modular grid, plenty of empty space, one accent.

## Tokens

| Token | Light | Dark | Use |
|---|---|---|---|
| bg | `#F4F1EA` | `#0F1115` | Banner background |
| ink | `#14161B` | `#ECEAE4` | Main text, strong lines, icons |
| gray 1 | `#5B5F68` | `#9AA0AB` | Secondary text, annotations |
| gray 2 | `#C9C5BA` | `#2A2E37` | Frame, grid, quiet lines |
| accent | `#3A57D1` | `#6C8CFF` | The only accent |

Contrast against bg: ink 16.0 / 15.7, gray 1 5.7 / 7.2, accent 5.4 / 6.1 (light / dark). The dark accent and background come from the AutoStep launcher icon (`#6C8CFF` on `#0F1115`).

## Type

- Sans for the name and tagline, mono for small annotations.
- System font stacks only. SVGs in a README load through `<img>`, so web fonts do not load.
- The name and tagline use `textLength` so the layout holds if a fallback font is wider or narrower.

## Banner

- 1600 x 420, 1.5px strokes everywhere, a 12px inset frame with ruler ticks.
- Left: name, accent rule, one short line. Large enough to read at 360px wide.
- Right: four cells in a 2 x 2 grid, one per focus area, drawn with the same stroke:
  1. Cache lines (low-level performance)
  2. Jointed arm with a target marker (robotics)
  3. Rack elevation (data centers)
  4. Small layered graph (AI)
- The small mono labels and the "private first" line are decorative annotations. They are too small to read on a phone and carry no information that is not in the README.
- No animation.

## Decisions

- Light and dark banners are separate files, chosen with `<picture>` and `prefers-color-scheme`.
- Icons come in light and dark pairs, all one color, one size.
- No stats cards, no contribution snake, no workflows. Most work is private, so public numbers would look small, and the page should not depend on outside services.
- Projects are listed in a plain Markdown table.
- The QR code stays black on white in both themes, because scanners need that.
