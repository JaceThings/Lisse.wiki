# Shadow Effects

smooth-corners provides two shadow types -- **drop shadow** (outer) and **inner shadow** -- both rendered as SVG elements that follow the squircle path precisely. Unlike CSS `box-shadow`, these shadows conform to the smooth-cornered shape rather than the browser's rectangular border-radius.

## ShadowConfig

Both shadow types share the same configuration interface:

```ts
interface ShadowConfig {
  offsetX: number;   // horizontal offset in px
  offsetY: number;   // vertical offset in px
  blur: number;      // blur radius in px (feGaussianBlur stdDeviation)
  spread: number;    // spread distance in px (expands/contracts the shadow path)
  color: string;     // hex color (3 or 6 digit)
  opacity: number;   // 0 to 1
}
```

Both `shadow` and `innerShadow` accept `ShadowConfig | ShadowConfig[]` (see [Multiple Shadows](Multiple-Shadows) for array usage).

## Drop Shadow (`shadow`)

Drop shadows appear behind the element, following the squircle outline.

### How It Works

1. A dedicated SVG element is created and appended to the anchor element with `z-index: -1`. The anchor is given `isolation: isolate` to create a stacking context.
2. For each shadow, a squircle path is generated at **expanded dimensions**: `width + spread * 2` by `height + spread * 2`. Corner radii are also adjusted by the spread amount (via `adjustOptions`), so the shadow shape grows proportionally.
3. The path is translated by `(offsetX - spread, offsetY - spread)` to center the expanded path behind the original element, then shift it by the configured offset.
4. The path is filled with the shadow color (converted from hex to `rgb()`) at the configured opacity.
5. When `blur > 0`, an SVG `<filter>` containing `<feGaussianBlur>` is applied to the path element with `stdDeviation` set to the blur value. The filter region is oversized (`-200%` to `500%`) to prevent clipping of large blurs.

### Spread Behavior

- **Positive spread**: the shadow path is larger than the element, creating a visible border of shadow around all edges.
- **Zero spread**: the shadow path matches the element dimensions exactly. Only visible when offset or blur is non-zero.
- **Negative spread**: the shadow path is smaller than the element. If `width + spread * 2` or `height + spread * 2` is zero or negative, the shadow is hidden entirely.

### Visibility

If all shadows have `opacity <= 0`, or the element dimensions are zero, the entire shadow SVG is set to `display: none`.

### Code Examples

Basic drop shadow:

```ts
effects: {
  shadow: {
    offsetX: 0,
    offsetY: 4,
    blur: 12,
    spread: 0,
    color: "#000000",
    opacity: 0.25,
  },
}
```

Elevated shadow with spread:

```ts
effects: {
  shadow: {
    offsetX: 0,
    offsetY: 8,
    blur: 24,
    spread: 4,
    color: "#000000",
    opacity: 0.15,
  },
}
```

Tight shadow with negative spread (smaller than element):

```ts
effects: {
  shadow: {
    offsetX: 0,
    offsetY: 2,
    blur: 8,
    spread: -4,
    color: "#000000",
    opacity: 0.3,
  },
}
```

## Inner Shadow (`innerShadow`)

Inner shadows appear inside the element, following the squircle outline inward. They are rendered as part of the effects SVG overlay (the same SVG used for borders), at `z-index: 1`.

### How It Works

The inner shadow uses a **mask + cutout** technique:

1. An SVG `<mask>` is created with two children:
   - A **white `<rect>`** covering the full padded area (the visible region).
   - A **black `<path>`** in the shape of a squircle (the cutout / hole).
2. A colored `<rect>` is placed behind this mask. The mask makes the rect visible everywhere _except_ where the black cutout is, producing a shadow frame around the inside edges.
3. The cutout path is adjusted for spread and offset:
   - **Spread** contracts the cutout: `cutW = width - spread * 2`, `cutH = height - spread * 2`. Corner radii are adjusted by `-spread` via `adjustOptions`. A larger spread means a smaller hole, so more shadow is visible.
   - **Offset** shifts the cutout via a `translate(offsetX + spread, offsetY + spread)` transform on the cutout path.
4. When `blur > 0`, an SVG `<filter>` with `<feGaussianBlur>` is applied to the blur group containing the rect. Filter coordinates are set to `sRGB` color interpolation.
5. The entire inner shadow assembly is wrapped in a `<g>` element with `clip-path` set to the element's main squircle clip path, ensuring the shadow never renders outside the element bounds.

### Spread Behavior

- **Positive spread**: the cutout shrinks, making the shadow frame wider (more visible shadow around the edges).
- **Zero spread**: the cutout matches the element dimensions. Shadow is only visible due to offset or blur.
- **Negative spread**: the cutout grows larger than the element, producing a thinner shadow frame. The cutout dimensions are clamped to a minimum of 1px.

### Padding Calculation

The mask and rect dimensions are padded beyond the element bounds to accommodate blur, offset, and spread:

```
pad = max(blur * 3, 20) + max(abs(offsetX), abs(offsetY)) + abs(spread)
```

This ensures the blur and offset never get clipped by the mask boundaries.

### Code Examples

Basic inner shadow:

```ts
effects: {
  innerShadow: {
    offsetX: 0,
    offsetY: 2,
    blur: 4,
    spread: 0,
    color: "#000000",
    opacity: 0.2,
  },
}
```

Deep inset with spread:

```ts
effects: {
  innerShadow: {
    offsetX: 0,
    offsetY: 0,
    blur: 8,
    spread: 4,
    color: "#000000",
    opacity: 0.3,
  },
}
```

Colored inner glow (negative offset, blur only):

```ts
effects: {
  innerShadow: {
    offsetX: 0,
    offsetY: 0,
    blur: 12,
    spread: 2,
    color: "#3b82f6",
    opacity: 0.5,
  },
}
```
