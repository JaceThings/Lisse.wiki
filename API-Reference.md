# API Reference

All functions and constants exported from `@smooth-corners/core`. Framework-specific APIs are documented in [[Getting Started]].

## Path Generation

### `generatePath(width, height, options)`

Returns an SVG path `d` string for a smooth-cornered rectangle.

```ts
import { generatePath } from "@smooth-corners/core";

const d = generatePath(200, 100, { radius: 20, smoothing: 0.6 });
// "M 0 20 c 0 ... Z"
```

**Parameters:** `width: number`, `height: number`, `options: SmoothCornerOptions`
**Returns:** `string` (SVG path data)

### `generateClipPath(width, height, options)`

Returns a CSS `path()` value ready for `el.style.clipPath`.

```ts
import { generateClipPath } from "@smooth-corners/core";

const clipPath = generateClipPath(200, 100, { radius: 20, smoothing: 0.6 });
// 'path("M 0 20 c ... Z")'
```

**Parameters:** same as `generatePath`
**Returns:** `string` (CSS `path("...")` value)

### `getPathParamsForCorner(params)`

Compute the Bezier curve control points for a single corner.

**Parameters:** `CornerParams` -- `{ cornerRadius, cornerSmoothing, preserveSmoothing, roundingAndSmoothingBudget }`
**Returns:** `CornerPathParams` -- `{ a, b, c, d, p, cornerRadius, arcSectionLength }`

### `distributeAndNormalize(rect)`

Distribute per-corner radii across a rectangle, clamping when adjacent corners exceed available edge space.

**Parameters:** `RoundedRectangle`
**Returns:** `NormalizedCorners`

### `getSVGPathFromPathParams(input)`

Assemble an SVG path string from four corners' computed parameters.

**Returns:** `string`

## SVG Effects

### `createSvgEffects(anchor)`

Create an SVG overlay for borders and inner shadows. The SVG is appended to `anchor` with `position: absolute; z-index: 1`.

```ts
import { createSvgEffects } from "@smooth-corners/core";

const handle = createSvgEffects(wrapperDiv);
handle.update(options, effects, width, height);
// Later:
handle.destroy();
```

**Returns:** [[Type Reference#SvgEffectsHandle|SvgEffectsHandle]]

### `createDropShadow(anchor)`

Create path-based drop shadows behind the anchor element. Sets `isolation: isolate` on the anchor and renders at `z-index: -1`.

```ts
import { createDropShadow } from "@smooth-corners/core";

const handle = createDropShadow(wrapperDiv);
handle.update(options, shadow, width, height);
// Later:
handle.destroy();
```

**Parameters:** `anchor: HTMLElement`
**Returns:** [[Type Reference#DropShadowHandle|DropShadowHandle]] -- `update` accepts `ShadowConfig | ShadowConfig[]`

### `observeResize(element, callback)`

Observe element size changes via a shared singleton `ResizeObserver`. Callbacks are batched with `requestAnimationFrame`. See [[How It Works]] for details.

```ts
import { observeResize } from "@smooth-corners/core";

const unobserve = observeResize(el, () => {
  // element was resized
});

// Later:
unobserve();
```

**Returns:** `() => void` (unsubscribe function)

## Auto Effects

### `extractAndStripEffects(element)`

Read CSS `border` and `box-shadow` from an element, strip them via inline styles, and return the equivalent effect configs. See [[Auto Effects]] for the full pipeline.

```ts
import { extractAndStripEffects, restoreStyles } from "@smooth-corners/core";

const result = extractAndStripEffects(el);
// result.effects: EffectsConfig
// result.savedStyles: original inline values

// On cleanup:
restoreStyles(el, result.savedStyles);
```

**Returns:** [[Type Reference#ExtractedEffects|ExtractedEffects]]

### `restoreStyles(element, savedStyles)`

Restore previously saved inline styles. Reverses the stripping done by `extractAndStripEffects`.

### `parseColor(raw)`

Parse an `rgb()` or `rgba()` string (as returned by `getComputedStyle`) into hex + opacity. Handles both legacy comma-separated and CSS Color Level 4 space-separated formats.

```ts
parseColor("rgb(255, 0, 0)")       // { hex: "#ff0000", opacity: 1 }
parseColor("rgb(255 0 0 / 0.5)")   // { hex: "#ff0000", opacity: 0.5 }
parseColor("red")                   // undefined
```

**Returns:** `{ hex: string; opacity: number } | undefined`

### `parseBorder(element)`

Read the computed border from the top edge of an element.

**Returns:** `BorderConfig | undefined` (undefined if border is invisible)

### `parseBoxShadow(raw)`

Parse a computed `box-shadow` string into arrays of outer and inset shadow configs.

**Returns:** `{ shadow?: ShadowConfig[]; innerShadow?: ShadowConfig[] }`

## Position Management

### `acquirePosition(anchor)`

Ref-counted helper that sets `position: relative` on an element if it has `position: static`. Multiple calls increment a counter. See [[How It Works]] for details.

**Returns:** `boolean` -- `true` if position was changed

### `releasePosition(anchor)`

Decrement the ref count. Clears `position` when count reaches zero.

## Constants

### `DEFAULT_SMOOTHING`

Default smoothing value: `0.6` (matches Figma).

### `DEFAULT_PRESERVE_SMOOTHING`

Default preserveSmoothing value: `true`.

### `DEFAULT_SHADOW`

A `ShadowConfig` with all values zeroed out (invisible shadow). Used as a fallback.

## Utilities

### `toRadians(degrees)`

Convert degrees to radians.

### `rounded`

Tagged template literal that rounds interpolated numbers to 4 decimal places. Used internally for SVG path precision.

### `hexToRgb(hex)`

Convert a hex color (3 or 6 digit) to an `rgb()` CSS string.

### `darkenHex(hex)`

Darken a hex color by multiplying each RGB channel by 2/3. Used for groove/ridge border styles.

## Types

See [[Type Reference]] for complete TypeScript definitions of all exported types.
