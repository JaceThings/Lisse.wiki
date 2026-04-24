# Limitations

This page documents every known limitation, what happens, and why.

## Auto-Effects Extraction

### Per-side borders

**What:** Only the top border is read (`borderTopStyle`, `borderTopWidth`, `borderTopColor`). If you have different border widths or colors on different sides, only the top values are used.

**Why:** The squircle path is a single continuous curve with no distinct sides. There is no "top edge" or "left edge" in the SVG stroke -- the border is drawn as one uniform stroke around the entire path. Per-side values cannot be mapped to separate regions.

### `border-image` not detected

**What:** Gradient borders applied via CSS `border-image` are silently ignored during auto-extraction. The border will be stripped but no SVG replacement is created.

**Why:** `getComputedStyle` does not expose structured gradient data that can be reliably parsed. The computed value is a serialised string with browser-specific formatting that would require a full CSS gradient parser.

### `outline` not read or stripped

**What:** CSS `outline` is completely ignored. It is neither extracted nor stripped, so it will render as a rectangular outline regardless of the squircle clip-path (since clip-path does not affect outline).

**Why:** Outline does not follow `border-radius` consistently across browsers, so there is no reliable mapping from CSS outline to SVG equivalent.

### One-time extraction

**What:** CSS `border` and `box-shadow` are read once when the Lisse instance mounts. If stylesheets change later (e.g., media queries, class toggling), the SVG effects will not update to match.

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

## Gotchas

Three interaction quirks that fall out of the way `clip-path` works in the browser. They are not bugs in Lisse; they are how every `clip-path` implementation behaves. The workarounds below are the same across Chrome, Firefox, and Safari unless noted.

### Focus outlines

**What:** The browser draws `:focus-visible` outlines as part of the element's decoration, and the `clip-path` crops them at the squircle edge. On a button with `outline: 2px solid blue`, the corners of the outline disappear while the straight edges remain -- the focus ring looks chewed.

**Why:** `clip-path` is applied after all painting, including decorations like outlines. Every descendant of the clipped element, and the clipped element's own decorations, are subject to the clip. There is no CSS flag to exempt outlines from the clip.

**Workarounds, in order of preference:**

- Use `outline-offset` to push the outline outside the clip: `outline-offset: 3px` moves the ring far enough out that the squircle no longer crops it. Works in all browsers; simplest fix.
- Replace the outline with a `box-shadow` ring on a parent element (not the clipped one): `box-shadow: 0 0 0 2px blue` on a wrapper that is NOT clipped, so the ring renders against the parent's rectangular box.
- Use a Lisse `innerBorder` as the focus indicator: toggle its opacity on `:focus-visible` via a CSS variable. The border follows the squircle because it is drawn as an SVG stroke, not a CSS outline.

### Overflowing descendants

**What:** Children that paint outside the clipped bounds are cropped at the squircle edge. A tooltip popping out of a clipped card, a dropdown menu that extends past its trigger, a hover lift that expands -- all of these get cut off at the corners.

**Why:** `clip-path` applies to the stacking context created by the clipped element, and every descendant paints inside that clip. There is no opt-out for individual children, unlike `overflow: hidden` which can be bypassed by `position: fixed` children in some cases.

**Workarounds:**

- Render the overflowing child in a React portal, Vue Teleport, or Svelte equivalent, so it is a DOM sibling of the clipped container rather than a descendant. The portal root (typically `document.body`) is not clipped, so the tooltip paints freely.
- Restructure the DOM so the clipped element is the innermost node and the overflowing child is a sibling. For example, a card with a tooltip: wrap only the card body with Lisse, not the whole card-plus-tooltip tree.
- Accept the crop if the overflow is decorative (a subtle hover glow can look fine cropped at the corners).

### Scrollbar clipping

**What:** A scroll container (`overflow: auto` or `overflow: scroll`) inside a Lisse-clipped element has its scrollbar cropped at the corners. On Safari and Chrome the scroll thumb looks chopped; on Firefox the track disappears near the corners.

**Why:** The scrollbar is painted by the browser as part of the scroll container's box, and the clipping context of the outer Lisse element intercepts it the same way it intercepts any other descendant painting.

**Workarounds:**

- Move the scroll container outside the clipped element. The Lisse container stays non-scrollable; its child scrolls.
- Wrap the scroll container itself with Lisse, rather than a parent. The clipped element IS the scroll container, so its scrollbar is scoped to the squircle edge cleanly rather than being cropped by a clip on an ancestor. Caveat: rounded-corner scrollbars look unusual and some design systems will not want this.
- Hide the scrollbar with CSS (`scrollbar-width: none`, or `::-webkit-scrollbar { display: none }`) and rely on wheel/touch scrolling without a visible indicator. Only appropriate for short lists where scroll intent is obvious.
