# Limitations

This page documents every known limitation, what happens, and why.

## Auto-Effects Extraction

### Per-side borders

**What:** Only the top border is read (`borderTopStyle`, `borderTopWidth`, `borderTopColor`). If you have different border widths or colors on different sides, only the top values are used.

**Why:** The squircle path is a single continuous curve with no distinct sides. There is no "top edge" or "left edge" in the SVG stroke -- the border is drawn as one uniform stroke around the entire path. Per-side values cannot be mapped to separate regions.

### `border-image` not detected

**What:** Gradient borders applied via CSS `border-image` are silently ignored during auto-extraction. The border will be stripped but no SVG replacement is created.

**Why:** `getComputedStyle` does not expose structured gradient data that can be reliably parsed. The computed value is a serialized string with browser-specific formatting that would require a full CSS gradient parser.

### `outline` not read or stripped

**What:** CSS `outline` is completely ignored. It is neither extracted nor stripped, so it will render as a rectangular outline regardless of the squircle clip-path (since clip-path does not affect outline).

**Why:** Outline does not follow `border-radius` consistently across browsers, so there is no reliable mapping from CSS outline to SVG equivalent.

### One-time extraction

**What:** CSS `border` and `box-shadow` are read once when the smooth-corners instance mounts. If stylesheets change later (e.g., media queries, class toggling), the SVG effects will not update to match.

**Why:** Continuous `getComputedStyle` polling on every frame or DOM mutation is expensive. The library prioritizes performance over dynamic re-extraction. To update effects dynamically, use explicit effect props driven by framework reactivity.

### `!important` overrides

**What:** If a stylesheet rule applies `border` or `box-shadow` with `!important`, the inline style stripping (`el.style.border = "0"`) fails to override it. Both the original CSS effect and the SVG replacement render simultaneously.

**Why:** CSS specificity rules dictate that `!important` stylesheet declarations beat inline styles. The library cannot use `!important` itself because that would prevent users from controlling other inline styles.

### CSS transitions on stripped properties

**What:** CSS transitions targeting `border` or `box-shadow` will not fire. The properties are set to static values (`"0"` and `"none"`) immediately on mount.

**Why:** The visual effects are replaced by SVG elements, which are not part of the CSS cascade and cannot participate in CSS transitions. To animate effects, pass changing values through framework reactivity (React state, Vue refs, Svelte stores).

## Border Rendering

### `inset` and `outset` border styles render as solid

**What:** If a CSS border uses `border-style: inset` or `border-style: outset`, auto-effects extracts the border but the style falls through to `solid`. The 3D shading effect is lost.

**Why:** `inset` and `outset` rely on per-side shading of a rectangular box (lighter on top/left, darker on bottom/right). Since the squircle path has no distinct sides, there is no way to replicate the directional light shading that gives these styles their 3D appearance.

### `double` border requires minimum 3px width

**What:** The `double` style only activates the knockout mask when `config.width >= 3`. Below 3px, it renders as a single solid stroke.

**Why:** A double border needs space for two visible lines and a transparent gap between them. The implementation divides the width into thirds (`Math.round(width / 3)`) -- at less than 3px, the middle third (the gap) rounds to zero and the two lines merge.

### `groove` and `ridge` shading is uniform

**What:** `groove` and `ridge` borders darken the color uniformly around the entire squircle using RGB channel multiplication by 2/3. There is no directional light effect (lighter on one side, darker on the other) as CSS provides for rectangular elements.

**Why:** This matches Firefox's groove/ridge algorithm, which darkens by multiplying each RGB channel by 2/3. CSS rectangles achieve directional shading by drawing each side separately, which is not possible on a continuous curve. Pure black is special-cased to `#4c4c4c` to ensure visibility.

## SVG Rendering

### Wrapper div affects flex/grid layout

**What:** The React and Vue components create a wrapper `<div>` with `position: relative` around the target element. This extra div can affect flex/grid item sizing and ordering.

**Why:** SVG overlays (borders, shadows) need an absolutely positioned ancestor to render correctly. The wrapper div serves as this anchor. To avoid the wrapper, use the hook (`useSmoothCorners`), composable, or Svelte action directly, and manage the positioned ancestor yourself.

### Gradient borders are API-only

**What:** Gradient borders cannot be extracted from CSS. They must be passed explicitly as a `GradientConfig` object to the border `color` property.

**Why:** CSS `border-image` syntax (which is how CSS expresses gradient borders) is too complex to parse reliably from `getComputedStyle` output. The computed value varies by browser and includes slice, width, outset, and repeat sub-properties.

### No animation of SVG effects via CSS

**What:** SVG borders, shadows, and inner shadows cannot be animated using CSS transitions or keyframe animations.

**Why:** These effects are rendered as SVG elements with attributes set via JavaScript, not CSS properties. CSS animations cannot target SVG attributes set through `setAttribute()`. To animate effects, drive the effect config values through JavaScript/framework reactivity (e.g., React state changes, Vue reactive refs, Svelte stores or tweened values).

### SVG filter bounds

**What:** SVG blur filters use hardcoded bounds of `x="-200%" y="-200%" width="500%" height="500%"`. An extremely large blur radius combined with a large offset could theoretically cause the blur to overflow these bounds, resulting in clipped shadow edges.

**Why:** SVG filters require explicit bounds. The 200%/500% values provide generous headroom for typical use cases. Making them dynamic would add complexity for a scenario that is unlikely in practice. The bounds are set on both inner shadow filters and drop shadow filters.

## Clip-Path

### `clip-path` clips everything

**What:** The CSS `clip-path` clips all visual content within the element, including child elements that overflow, box-shadows applied directly in CSS (if auto-effects is disabled), and pseudo-elements.

**Why:** This is inherent to how CSS `clip-path` works. It is the mechanism that creates the smooth-corner shape. The library provides SVG-based alternatives for borders and shadows specifically because CSS `clip-path` would clip them.
