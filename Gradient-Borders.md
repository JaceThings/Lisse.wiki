# Gradient Borders

`BorderConfig.color` accepts either a plain hex string or a `GradientConfig` object, giving you full control over gradient border rendering on any smooth-cornered element.

## Types

### `GradientConfig`

A union of `LinearGradientConfig` and `RadialGradientConfig`.

```ts
type GradientConfig = LinearGradientConfig | RadialGradientConfig;
```

### `LinearGradientConfig`

| Property | Type             | Default | Description |
|----------|------------------|---------|-------------|
| `type`   | `"linear"`       | N/A      | Discriminant. Must be `"linear"`. |
| `angle`  | `number`         | `0`     | Angle in CSS-convention degrees. `0` = bottom-to-top, `90` = left-to-right. |
| `stops`  | `GradientStop[]` | N/A      | Array of color stops (at least two recommended). |

The angle is converted to SVG `<linearGradient>` coordinates (`x1`/`y1`/`x2`/`y2`) using the formula `mathAngle = 90 - angleDeg`, then projecting onto the unit square.

### `RadialGradientConfig`

| Property | Type             | Default | Description |
|----------|------------------|---------|-------------|
| `type`   | `"radial"`       | N/A      | Discriminant. Must be `"radial"`. |
| `cx`     | `number`         | `0.5`   | Horizontal center, 0-1 relative to the element. |
| `cy`     | `number`         | `0.5`   | Vertical center, 0-1 relative to the element. |
| `r`      | `number`         | `0.5`   | Radius, 0-1 relative to the element. |
| `stops`  | `GradientStop[]` | N/A      | Array of color stops. |

### `GradientStop`

| Property  | Type     | Default | Description |
|-----------|----------|---------|-------------|
| `offset`  | `number` | N/A      | Position within the gradient, 0 to 1. |
| `color`   | `string` | N/A      | Hex color. Both 3-digit (`#f00`) and 6-digit (`#ff0000`) formats are accepted. 3-digit hex is expanded internally to 6-digit. |
| `opacity` | `number` | `1`     | Stop opacity, 0 to 1. Rendered as the `stop-opacity` SVG attribute when not equal to 1. |

## Compatible Border Styles

Gradient borders work with all six supported border styles:

- `solid` (default)
- `dashed`
- `dotted`
- `double`
- `groove`
- `ridge`

## Groove and Ridge with Gradients

When `groove` or `ridge` style is combined with a gradient color, the library creates a **darkened copy** of the entire gradient for the 3D effect. Each stop's color is darkened by multiplying every RGB channel by 2/3 (matching Firefox's groove/ridge algorithm). Pure black (`#000000`) maps to `#4c4c4c` as a special case.

Internally, two separate SVG gradient definitions are created: one for the base layer and one for the overlay layer. The groove style uses the darkened gradient on the full-width base stroke and the original gradient on a half-width overlay. Ridge reverses this: the original gradient on the base and the darkened gradient on the overlay.

## How It Works

When `isGradient(color)` detects a `GradientConfig` object (via checking for a `type` property), the rendering pipeline:

1. Creates an SVG `<linearGradient>` or `<radialGradient>` element inside `<defs>`, with a unique auto-generated ID (e.g., `sc-grad-inner-3`).
2. Sets the gradient's coordinate attributes (`x1`/`y1`/`x2`/`y2` for linear, `cx`/`cy`/`r` for radial).
3. Appends `<stop>` child elements for each entry in the `stops` array.
4. Sets the stroke path's `stroke` attribute to `url(#<gradient-id>)`.

On subsequent updates, the existing gradient element is updated in place rather than recreated. When switching from a gradient back to a solid color, the gradient element is removed from the DOM and the reference is nulled out.

## Gradient Borders Are API-Only

Gradient borders are **not** auto-extracted from CSS. The `extractAndStripEffects` function reads `border-color` from computed styles and parses it as an `rgb()`/`rgba()` string, always producing a plain hex color.

CSS `border-image` syntax is intentionally not supported for auto-extraction because:

- The syntax is too complex to reliably parse (angle units like `deg`, `turn`, `grad`; color spaces; interpolation hints).
- `border-image-slice` semantics have no direct mapping to SVG gradient rendering.
- Different browsers normalise `border-image` computed values differently.

To use gradient borders, pass a `GradientConfig` object directly via the effects API.

## Code Examples

### Linear Gradient Border

```ts
effects: {
  innerBorder: {
    width: 2,
    color: {
      type: "linear",
      angle: 90,  // left to right
      stops: [
        { offset: 0, color: "#ff0000" },
        { offset: 1, color: "#0000ff" },
      ],
    },
    opacity: 1,
  },
}
```

### Radial Gradient Border

```ts
effects: {
  innerBorder: {
    width: 3,
    color: {
      type: "radial",
      cx: 0.5,
      cy: 0.5,
      r: 0.5,
      stops: [
        { offset: 0, color: "#fff", opacity: 1 },
        { offset: 1, color: "#000", opacity: 0.5 },
      ],
    },
    opacity: 1,
  },
}
```

### Gradient + Dashed Style

```ts
effects: {
  outerBorder: {
    width: 2,
    color: {
      type: "linear",
      angle: 45,
      stops: [
        { offset: 0, color: "#e91e63" },
        { offset: 0.5, color: "#9c27b0" },
        { offset: 1, color: "#2196f3" },
      ],
    },
    opacity: 1,
    style: "dashed",
    dash: 8,
    gap: 4,
  },
}
```

### Gradient + Groove Style

Each stop color is automatically darkened (RGB * 2/3) for the 3D groove effect. You only provide the "light" color in your stops.

```ts
effects: {
  innerBorder: {
    width: 4,
    color: {
      type: "linear",
      angle: 180,  // top to bottom
      stops: [
        { offset: 0, color: "#ffcc00" },
        { offset: 1, color: "#ff6600" },
      ],
    },
    opacity: 1,
    style: "groove",
  },
}
```

The base stroke renders with the darkened gradient (`#aa8800` to `#aa4400`), and a half-width overlay stroke renders with the original gradient (`#ffcc00` to `#ff6600`), producing the characteristic groove inset appearance.
