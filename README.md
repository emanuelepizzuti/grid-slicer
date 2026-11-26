# Grid Slicer

A browser tool for building sliced-grid graphics: drop in an image or SVG, cut it into a proportional grid, and give every cell its own shifted, zoomed or blurred view of the source. Export the result as SVG, animated SVG, or PNG.

**Use it online:** https://emanuelepizzuti.github.io/grid-slicer/

## What it does

- **Source**: upload a PNG, JPG, WebP, GIF or SVG (or drop it on the canvas), or use one of the five built-in gradient shapes. Set fit, scale and position.
- **Proportional grid**: choose rows and columns. A size ratio per axis makes cells shrink step by step away from a focal point (1 = equal cells, 1.618 = golden ratio). The focal point can sit in the center or on any side. Gutter and outer margin are adjustable.
- **Cell effect**:
  - *Re-center*: 0 slices the graphic in place, 1 centers a copy in every cell.
  - *Fit to cell*: smaller cells show a smaller copy.
  - *Shift, zoom and blur*: set separately for the focal cell and the outer cells.
  - *Grain*: a film-grain texture over the whole image.
- **Text**: optional overlay with font, weight, size, tracking, line height and rotation. It can sit on top or be sliced with the grid.
- **Animation**: cells shift and zoom in a loop, with a wave delay that ripples outward from the focal point.
- **Presets**: five ready-made looks (01–05) to start from.

## Export

| Format | Notes |
|---|---|
| SVG | Vector, self-contained. Fonts load from Google Fonts. |
| Animated SVG | Exported automatically when animation is on. Plays in browsers; most design tools import only the first frame. |
| PNG | 1×, 2× or 4× the canvas size. Animated designs export their first frame. |

**Copy settings** copies the current settings as JSON, handy for saving new presets.

## Running locally

It's a single HTML file with no build step: open `index.html` in a browser, or serve the folder with any static server.

## License

MIT. See [LICENSE](LICENSE).
