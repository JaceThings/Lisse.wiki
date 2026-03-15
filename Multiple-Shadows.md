# Multiple Shadows

Both `shadow` and `innerShadow` accept a single config or an array, enabling layered shadow effects that mirror the multi-layer capabilities of CSS `box-shadow`.

```ts
interface EffectsConfig {
  shadow?: ShadowConfig | ShadowConfig[];
  innerShadow?: ShadowConfig | ShadowConfig[];
  // ...
}
```

## Rendering Order

The first element in the array is the **topmost** shadow (closest to the element), matching CSS convention where the first `box-shadow` value is painted on top.

Under the hood, SVG paints later DOM elements on top of earlier ones. To flip this and match CSS ordering, the library renders array items in **reverse DOM order**: `pool[arr.length - 1 - i]` gets the path for shadow `i`. This means the first shadow in your array ends up as the last SVG child, and therefore renders on top.

## Pool-Based Rendering

Shadow SVG elements are managed via an object pool that dynamically grows and shrinks:

- **Growing**: when the array has more items than the current pool, new entries are created with `createShadowEntry` (drop shadow) or `createInnerShadowEntry` (inner shadow) and appended to the DOM.
- **Shrinking**: when the array has fewer items than the pool, excess entries are removed from the DOM via `removeShadowEntry` / `removeInnerShadowEntry` and popped from the pool array.

Each pool entry contains its own dedicated SVG elements:

**Drop shadow entry:**
- `<filter>` with `<feGaussianBlur>` (in `<defs>`)
- `<path>` element (filled with shadow color, optionally filtered)

**Inner shadow entry:**
- `<mask>` with white `<rect>` + black `<path>` cutout (in `<defs>`)
- `<filter>` with `<feGaussianBlur>` (in `<defs>`)
- `<g>` blur group containing a colored `<rect>` (masked, optionally filtered)

This means each shadow layer adds 2-3 SVG elements to `<defs>` and 1-2 visible elements to the SVG tree.

## Auto-Extraction

The `parseBoxShadow` function extracts **all** shadow layers from a computed CSS `box-shadow` string, not just the first one. It:

1. Splits the raw string on commas that are not inside parentheses (to avoid splitting `rgb()` / `rgba()` values).
2. Detects the `inset` keyword to separate outer shadows from inner shadows.
3. Parses each layer's color (via `parseColor`) and numeric values (offsetX, offsetY, blur, spread).
4. Returns `{ shadow?: ShadowConfig[], innerShadow?: ShadowConfig[] }` with arrays preserving CSS declaration order.

This means an element with `box-shadow: 0 2px 4px #000, 0 8px 16px rgba(0,0,0,0.1), inset 0 1px 2px #000` will have all three layers extracted -- two outer and one inset -- and passed through as arrays to the effects system.

## Code Examples

### Layered Outer Shadows

A common pattern is combining a tight, dark shadow for definition with a soft, spread shadow for elevation:

```ts
effects: {
  shadow: [
    { offsetX: 0, offsetY: 1, blur: 3, spread: 0, color: "#000000", opacity: 0.12 },
    { offsetX: 0, offsetY: 8, blur: 24, spread: 0, color: "#000000", opacity: 0.08 },
  ],
}
```

The first shadow (index 0) renders on top. In this example, the tight 3px blur shadow is visually closest to the element, and the soft 24px blur sits behind it.

### Multiple Inner Shadows

Stacking inner shadows can create depth or lighting effects:

```ts
effects: {
  innerShadow: [
    { offsetX: 0, offsetY: 1, blur: 2, spread: 0, color: "#000000", opacity: 0.15 },
    { offsetX: 0, offsetY: 4, blur: 8, spread: 0, color: "#000000", opacity: 0.08 },
    { offsetX: 0, offsetY: -1, blur: 2, spread: 0, color: "#ffffff", opacity: 0.1 },
  ],
}
```

### Combined Outer + Inner Arrays

Both shadow types can use arrays simultaneously:

```ts
effects: {
  shadow: [
    { offsetX: 0, offsetY: 2, blur: 4, spread: 0, color: "#000000", opacity: 0.1 },
    { offsetX: 0, offsetY: 12, blur: 32, spread: -4, color: "#000000", opacity: 0.15 },
  ],
  innerShadow: [
    { offsetX: 0, offsetY: 1, blur: 3, spread: 0, color: "#000000", opacity: 0.1 },
    { offsetX: 0, offsetY: -1, blur: 2, spread: 0, color: "#ffffff", opacity: 0.05 },
  ],
}
```

### Auto-Extracted Multi-Layer Shadows

When using automatic effects extraction, all CSS shadow layers are preserved:

```css
.card {
  box-shadow:
    0 1px 2px rgba(0, 0, 0, 0.1),
    0 4px 12px rgba(0, 0, 0, 0.05),
    inset 0 1px 0 rgba(255, 255, 255, 0.1);
}
```

`parseBoxShadow` will produce:

```ts
{
  shadow: [
    { offsetX: 0, offsetY: 1, blur: 2, spread: 0, color: "#000000", opacity: 0.1 },
    { offsetX: 0, offsetY: 4, blur: 12, spread: 0, color: "#000000", opacity: 0.05 },
  ],
  innerShadow: [
    { offsetX: 0, offsetY: 1, blur: 0, spread: 0, color: "#ffffff", opacity: 0.1 },
  ],
}
```

## Performance

Each shadow layer adds SVG elements to the DOM:

- **Drop shadow**: 1 `<filter>` + 1 `<feGaussianBlur>` in defs, plus 1 `<path>` in the SVG body.
- **Inner shadow**: 1 `<mask>` (with 2 children) + 1 `<filter>` + 1 `<feGaussianBlur>` in defs, plus 1 `<g>` containing 1 `<rect>` in the SVG body.

SVG filters (especially `feGaussianBlur` with large `stdDeviation` values) are GPU-composited in modern browsers but still carry a cost per element. For most use cases, **2-3 shadow layers** provides a good balance between visual richness and rendering performance. Going beyond 4-5 layers may cause noticeable frame drops during animations or on lower-powered devices.
