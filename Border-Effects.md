# Border Effects

Smooth corners use `clip-path` to create the squircle shape, which clips away CSS borders. This library re-implements borders as SVG strokes that follow the exact squircle path, giving you pixel-perfect borders on smooth-cornered elements.

---

## Border positions

There are three border positions, each rendering the stroke differently relative to the squircle path.

### Inner border (`innerBorder`)

The stroke is drawn at **2x the specified width** and clipped to the squircle shape using a `<clipPath>`. Only the inner half of the stroke is visible; the outer half is clipped away.

**When to use:** When you want a border that does not increase the element's visual footprint. The border is fully contained within the squircle shape. This is the position used by `autoEffects` when extracting CSS borders.

```tsx
<SmoothCorners
  corners={{ radius: 20 }}
  innerBorder={{ width: 2, color: '#000000', opacity: 1 }}
>
  Content
</SmoothCorners>
```

### Outer border (`outerBorder`)

The stroke is drawn at **2x the specified width** and masked so only the outer half is visible. The mask uses a white `<rect>` covering the full area plus padding, with a black squircle `<path>` knockout -- this reveals only the region outside the shape.

**When to use:** When you want a border that sits entirely outside the element, like an outline. Content area is unaffected.

```tsx
<SmoothCorners
  corners={{ radius: 20 }}
  outerBorder={{ width: 3, color: '#ff0000', opacity: 0.8 }}
>
  Content
</SmoothCorners>
```

### Middle border (`middleBorder`)

The stroke is drawn at **1x the specified width** with no clip or mask. The stroke naturally centres on the path, so half the width sits inside the shape and half sits outside.

**When to use:** When you want the classic centred-on-path stroke behaviour, or when you need the most efficient rendering (no clip/mask overhead).

```tsx
<SmoothCorners
  corners={{ radius: 20 }}
  middleBorder={{ width: 2, color: '#0066ff', opacity: 1 }}
>
  Content
</SmoothCorners>
```

### Combining borders

You can use all three border positions simultaneously:

```tsx
<SmoothCorners
  corners={{ radius: 20 }}
  innerBorder={{ width: 1, color: '#ffffff', opacity: 0.3 }}
  middleBorder={{ width: 1, color: '#888888', opacity: 0.5 }}
  outerBorder={{ width: 2, color: '#000000', opacity: 0.2 }}
>
  Content
</SmoothCorners>
```

---

## Border styles

Six border styles are supported, matching the CSS border-style values that have meaningful squircle equivalents.

### `solid`

A plain continuous stroke along the path.

```tsx
innerBorder={{ width: 2, color: '#000000', opacity: 1, style: 'solid' }}
```

`solid` is the default when no `style` is specified.

### `dashed`

Uses `stroke-dasharray` to create dashes along the path. Dash and gap lengths are configurable; defaults are `dash = width * 3` and `gap = width * 2`.

```tsx
innerBorder={{
  width: 2,
  color: '#333333',
  opacity: 1,
  style: 'dashed',
}}

// Custom dash/gap lengths
innerBorder={{
  width: 2,
  color: '#333333',
  opacity: 1,
  style: 'dashed',
  dash: 10,
  gap: 5,
  lineCap: 'round',  // default is "butt" for dashed
}}
```

### `dotted`

Uses `stroke-dasharray` with `stroke-linecap: round` (default) to create dots. The default `dash` is `0` (producing round dots), and the default `gap` is `width * 2`.

```tsx
innerBorder={{
  width: 3,
  color: '#666666',
  opacity: 1,
  style: 'dotted',
}}

// Custom dot spacing
innerBorder={{
  width: 3,
  color: '#666666',
  opacity: 1,
  style: 'dotted',
  gap: 8,
  lineCap: 'square',  // square dots instead of round
}}
```

### `double`

Creates a double-line border by applying a knockout mask that removes the middle third of the stroke. The stroke group is masked with a white `<rect>` and a black `<path>` whose stroke-width is `round(width / 3)`, erasing the center strip and leaving two parallel lines.

**Minimum width:** The double style requires `width >= 3` to be meaningful (each of the three bands needs at least 1px). If the width is less than 3, the style silently falls back to a solid stroke.

```tsx
innerBorder={{
  width: 6,
  color: '#000000',
  opacity: 1,
  style: 'double',
}}
```

### `groove`

Creates a 3D grooved effect using two overlapping strokes. The base stroke uses a **darkened** version of the border color (each RGB channel multiplied by 2/3, matching Firefox's algorithm). A lighter overlay stroke at half the width is drawn on top using the original color.

The combined effect makes the border look like it is carved into the surface: the outer portion appears darker (recessed) while the inner portion appears lighter (raised).

For pure black (`#000000`), the darkened color maps to `#4c4c4c` to ensure the groove remains visible.

```tsx
innerBorder={{
  width: 4,
  color: '#8888cc',
  opacity: 1,
  style: 'groove',
}}
```

### `ridge`

The inverse of `groove`. The base stroke uses the **original** color, and the overlay at half width uses the **darkened** color. This makes the border look raised rather than recessed.

```tsx
innerBorder={{
  width: 4,
  color: '#8888cc',
  opacity: 1,
  style: 'ridge',
}}
```

### Note on `inset` and `outset`

The CSS `inset` and `outset` border styles have no squircle equivalent and are not supported. If auto-effects extracts a CSS border with one of these styles, it renders as `solid`.

---

## `BorderConfig` type reference

```ts
interface BorderConfig {
  /** Stroke width in pixels. */
  width: number;

  /** Stroke color -- a hex string (e.g., "#ff0000") or a GradientConfig object. */
  color: string | GradientConfig;

  /** Stroke opacity from 0 to 1. */
  opacity: number;

  /** Border style. Default: "solid". */
  style?: "solid" | "dashed" | "dotted" | "double" | "groove" | "ridge";

  /** Custom dash length for dashed/dotted styles (px). */
  dash?: number;

  /** Custom gap length for dashed/dotted styles (px). */
  gap?: number;

  /** Line cap for dashed/dotted strokes. Default: "butt" for dashed, "round" for dotted. */
  lineCap?: "butt" | "round" | "square";
}
```

### Property details

| Property | Required | Default | Notes |
|---|---|---|---|
| `width` | Yes | -- | Stroke width in px. For inner/outer borders the actual SVG stroke-width is `width * 2` (half is clipped/masked). For middle borders the SVG stroke-width equals `width`. |
| `color` | Yes | -- | Hex color string or a `GradientConfig` object (linear or radial). |
| `opacity` | Yes | -- | If `0`, the border is not rendered. |
| `style` | No | `"solid"` | One of the six supported styles. |
| `dash` | No | `width * 3` (dashed) / `0` (dotted) | Length of each dash or dot in px. A `dash` of `0` with `lineCap: "round"` produces circular dots. |
| `gap` | No | `width * 2` | Space between dashes or dots in px. |
| `lineCap` | No | `"butt"` (dashed) / `"round"` (dotted) | SVG `stroke-linecap` value. Only relevant for dashed/dotted styles. |

---

## Complete examples

### All six styles on inner border

```tsx
// Solid
<SmoothCorners corners={{ radius: 16 }} innerBorder={{ width: 2, color: '#000', opacity: 1 }}>
  Solid
</SmoothCorners>

// Dashed
<SmoothCorners corners={{ radius: 16 }} innerBorder={{ width: 2, color: '#000', opacity: 1, style: 'dashed' }}>
  Dashed
</SmoothCorners>

// Dotted
<SmoothCorners corners={{ radius: 16 }} innerBorder={{ width: 2, color: '#000', opacity: 1, style: 'dotted' }}>
  Dotted
</SmoothCorners>

// Double (width >= 3)
<SmoothCorners corners={{ radius: 16 }} innerBorder={{ width: 4, color: '#000', opacity: 1, style: 'double' }}>
  Double
</SmoothCorners>

// Groove
<SmoothCorners corners={{ radius: 16 }} innerBorder={{ width: 4, color: '#8888cc', opacity: 1, style: 'groove' }}>
  Groove
</SmoothCorners>

// Ridge
<SmoothCorners corners={{ radius: 16 }} innerBorder={{ width: 4, color: '#8888cc', opacity: 1, style: 'ridge' }}>
  Ridge
</SmoothCorners>
```

### Svelte -- outer dashed border with custom dash/gap

```svelte
<div style="position: relative">
  <div use:smoothCorners={{
    corners: { radius: 24 },
    effects: {
      outerBorder: {
        width: 2,
        color: '#ff6600',
        opacity: 1,
        style: 'dashed',
        dash: 12,
        gap: 6,
        lineCap: 'round',
      },
    },
  }}>
    Dashed outer border
  </div>
</div>
```

### Vue -- middle border with gradient color

```vue
<SmoothCorners
  :corners="{ radius: 20 }"
  :middle-border="{
    width: 2,
    color: {
      type: 'linear',
      angle: 90,
      stops: [
        { offset: 0, color: '#ff0000' },
        { offset: 1, color: '#0000ff' },
      ],
    },
    opacity: 1,
  }"
>
  Gradient border
</SmoothCorners>
```

### React hook -- combining inner border with inner shadow

```tsx
const ref = useRef<HTMLDivElement>(null);
const wrapperRef = useRef<HTMLDivElement>(null);

useSmoothCorners(ref, { radius: 20 }, {
  wrapperRef,
  effects: {
    innerBorder: { width: 1, color: '#ffffff', opacity: 0.2 },
    innerShadow: {
      offsetX: 0,
      offsetY: 2,
      blur: 8,
      spread: 0,
      color: '#000000',
      opacity: 0.3,
    },
  },
});

return (
  <div ref={wrapperRef} style={{ position: 'relative' }}>
    <div ref={ref} style={{ background: '#1a1a2e', padding: 24 }}>
      Glass-like card
    </div>
  </div>
);
```
