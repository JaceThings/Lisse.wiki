# Auto Effects

## Overview

The auto-effects system automatically reads CSS `border` and `box-shadow` from an element on mount, strips them from inline styles, and replaces them with SVG equivalents that follow the smooth-corner clip-path. This lets you style borders and shadows in CSS and have them "just work" with squircle shapes.

`autoEffects` defaults to **true** on all framework integrations (React hook, Vue composable, Svelte action, and all components). Set it to `false` to disable extraction entirely.

## The 4-Step Pipeline

### 1. Read

`extractAndStripEffects(el)` calls `getComputedStyle(el)` and parses the computed values:

- **Border** (`parseBorder`): reads `borderTopStyle`, `borderTopWidth`, and `borderTopColor`. Only the top edge is read because the squircle path is a single continuous curve with no distinct sides.
- **Box-shadow** (`parseBoxShadow`): splits the computed `boxShadow` string on commas (respecting parentheses for `rgb()`/`rgba()` values), then classifies each layer as outer or inset. All layers of each type are preserved in CSS order.
- **Box-sizing and padding**: reads `boxSizing`, all four border widths, and all four padding values *before* any stripping occurs (because `getComputedStyle` returns a live object).

### 2. Convert

Parsed CSS values are converted to library effect configs:

| CSS Property | Extracted As |
|---|---|
| `border` (top edge) | `EffectsConfig.innerBorder` (a `BorderConfig` with `width`, `color` hex, `opacity`, and optional `style`) |
| `box-shadow` (outer layers) | `EffectsConfig.shadow` (array of `ShadowConfig`) |
| `box-shadow` (inset layers) | `EffectsConfig.innerShadow` (array of `ShadowConfig`) |

Color parsing handles both legacy comma-separated (`rgb(255, 0, 0)`) and CSS Color Level 4 space-separated (`rgb(255 0 0 / 0.5)`) formats, converting to hex + opacity.

Border style is mapped from CSS values to the supported `BorderStyle` union: `solid`, `dashed`, `dotted`, `double`, `groove`, `ridge`. The `none` and `hidden` styles cause the border to be skipped entirely. Styles like `inset` and `outset` are not in the supported set and fall through as `undefined`, rendering as solid.

### 3. Strip

After reading, the element's inline styles are overwritten:

```
el.style.border = "0";
el.style.boxShadow = "none";
```

The original inline values (which may be empty strings if the styles came from a stylesheet) are saved so they can be restored later.

#### Content-Box Compensation

When stripping a border from an element with `box-sizing: content-box`, padding is increased by the corresponding border width on each side:

```
el.style.paddingTop = (paddingTop + borderTopW) + "px";
el.style.paddingRight = (paddingRight + borderRightW) + "px";
// ... and so on for bottom and left
```

**Why this is necessary:** In content-box sizing, the border sits *outside* the content area -- the content dimensions exclude the border. When the border is removed, the element's total size shrinks by the border width on each side, causing layout shift. Adding the border width to padding compensates for this, keeping the element's overall dimensions stable.

This compensation is skipped for `border-box` elements because their total size already includes the border.

### 4. Restore on Cleanup

When the Lisse instance unmounts (React effect cleanup, Vue `onBeforeUnmount`, Svelte action `destroy`), `restoreStyles(el, savedStyles)` writes back the original inline values for `border`, `boxShadow`, and all four `padding*` properties. If the saved value was an empty string, this removes the inline override and lets stylesheet rules reassert.

## Explicit Effects Override Auto-Extracted

When both auto-effects and explicit effect props are present, they are merged with explicit taking precedence:

```ts
const mergedEffects = { ...extracted?.effects, ...explicit };
```

This means you can let auto-effects handle your CSS shadow while explicitly providing a gradient border, for example. Any key present in the explicit config completely replaces the auto-extracted value for that key.

## What Gets Extracted

| Property | Details |
|---|---|
| **Border** | Top edge only: `borderTopWidth` (px), `borderTopColor` (parsed to hex + opacity), `borderTopStyle` (mapped to `BorderStyle`) |
| **Outer box-shadows** | All non-inset layers: `offsetX`, `offsetY`, `blur`, `spread` (px), `color` (hex), `opacity` |
| **Inset box-shadows** | All inset layers: same fields as outer shadows |

## What Gets Stripped

| Property | Set To |
|---|---|
| `el.style.border` | `"0"` |
| `el.style.boxShadow` | `"none"` |
| `el.style.padding*` | Increased by border width (content-box only) |

## Disabling Auto Effects

```tsx
// React hook
useSmoothCorners(ref, { radius: 20 }, { autoEffects: false });

// React component
<SmoothCorners corners={{ radius: 20 }} autoEffects={false} />

// Svelte action
<div use:smoothCorners={{ corners: { radius: 20 }, autoEffects: false }}>

// Vue composable
useSmoothCorners(el, { radius: 20 }, { autoEffects: false });
```

## Limitations

### Per-side borders not supported

Only the top border is read (`borderTopStyle`, `borderTopWidth`, `borderTopColor`). **Why:** The squircle path is a single continuous curve -- it has no distinct "top", "right", "bottom", or "left" sides, so per-side border values cannot be mapped to separate regions of the shape.

### `border-image` not detected

Gradient borders set via CSS `border-image` are not extracted. **Why:** `getComputedStyle` does not expose structured gradient data that can be reliably parsed into `GradientConfig` objects. Use the API's gradient border support instead.

### `outline` not read or stripped

CSS `outline` is ignored entirely. **Why:** Outline does not follow `border-radius` consistently across browsers, so there is no reliable rectangular outline to convert.

### One-time extraction

CSS effects are read once on mount and not re-read if stylesheets change. **Why:** Continuously polling `getComputedStyle` on every frame or mutation would be expensive and is not practical for a lightweight library.

### `!important` rules

If a stylesheet applies `border` or `box-shadow` with `!important`, the inline style stripping (`el.style.border = "0"`) cannot override it. **Why:** Inline styles lose specificity battles against `!important` stylesheet rules. The original CSS border/shadow will remain visible alongside the SVG replacement.

### CSS transitions on stripped properties

CSS transitions targeting `border` or `box-shadow` will not fire after auto-effects strips them. **Why:** The properties are replaced with SVG equivalents that are not animatable via CSS transitions. To animate effects, drive them through framework reactivity (React state, Vue refs, etc.) instead.
