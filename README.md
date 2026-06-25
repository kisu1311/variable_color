# variable_color

Color-token visualizer for **Motadata ObserveOps**, generated from the design-token file
`variable 2 (1).less`.

**Live:** https://kisu1311.github.io/variable_color/

## What it shows

A self-contained HTML palette (`index.html`) that resolves every color token to hex —
following `var()` chains, `fade()`, `rgb()/rgba()` and named colors — for both the
light (`:root`) and dark (`[data-theme='dark-theme']`) themes.

- **Light / Dark** theme tabs
- **All / Chart / Severity** category filters
- **Search** by token name or hex
- Duplicate colors collapsed (aliases listed); the **Severity** view shows only the
  base severity colors
- Click any swatch to copy its hex

## Files

- `index.html` — the palette (open directly in a browser, no build step)
- `color-palette.html` — identical copy under its original name
- `variable 2 (1).less` — the source design tokens, each line annotated with its resolved hex
