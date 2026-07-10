# How It Works

## Architecture Overview

The library has three layers:

1. **Path generation** (pure math, DOM-free): generates SVG path `d` strings for smooth-cornered rectangles
2. **SVG overlays** (DOM): renders borders, inner shadows, and drop shadows as SVG elements
3. **Framework bindings** (React/Vue/Svelte): connect path generation and SVG overlays to component lifecycles

## Clip-Path

The core visual effect is achieved through CSS `clip-path`. `generateClipPath(width, height, options)` returns a CSS `path()` value:

```ts
return `path("${generatePath(width, height, options)}")`;
```

This is applied directly to the element:

```ts
el.style.clipPath = generateClipPath(width, height, options);
```

The clip-path clips everything inside the element: backgrounds, images, videos, text, and all child elements.

## SVG Overlays

Two separate SVG elements are created for effects, each appended to an anchor element (typically the element's parent or a wrapper div):

### Border + Inner Shadow SVG (z-index: 1)

Created by `createSvgEffects(anchor)`. This SVG sits above the clipped element and contains:

- A `<clipPath>` definition with the squircle path (used by inner borders and inner shadows)
- A `<mask>` definition with a white rect + black squircle path (used by outer borders: renders only the region outside the shape)
- Stroke groups for inner, outer, and middle borders, each with a main stroke path and a groove/ridge overlay path
- Double-knockout masks for the `double` border style
- A pool of inner shadow entries, each with its own mask (white rect + black cutout path), gaussian blur filter, and fill rect
- Gradient definitions (`<linearGradient>` / `<radialGradient>`) for gradient border colors

### Drop Shadow SVG (z-index: -1)

Created by `createDropShadow(anchor)`. This SVG sits behind the element content (the anchor gets `isolation: isolate` to create a stacking context) and contains:

- A pool of shadow entries, each with a `<feGaussianBlur>` filter and a filled squircle path
- Each shadow path is spread-adjusted: the path is regenerated at `width + spread*2` by `height + spread*2` with corner radii increased by the spread amount, so shadows perfectly follow the smooth-corner shape at any spread value
- First shadow in the array is topmost, rendered last in SVG (reverse index order)

## ResizeObserver

A single shared `ResizeObserver` instance handles all smooth-corner elements on the page.

**Singleton pattern:** The observer is created lazily on the first `observeResize()` call and stored in module scope. All elements share the same observer.

**rAF batching:** When the observer fires, resized elements are collected into a `pendingElements` set. A single `requestAnimationFrame` callback is scheduled to flush all pending callbacks. This means at most one rAF per frame regardless of how many elements resized.

**Auto-disconnect:** When the last callback for an element is removed via the unsubscribe function, that element is unobserved. When no elements remain in the callback map, the pending rAF is cancelled, and the observer is disconnected and set to `null`.

**Graceful degradation:** If `ResizeObserver` is not available in the environment (e.g., older browsers, some test environments), `observeResize` returns a no-op unsubscribe function.

**Initial callback:** An initial callback is scheduled immediately when an element is first observed, so the clip-path is applied without waiting for a resize event.

## Position Management

SVG overlays need an absolutely positioned anchor. The `acquirePosition`/`releasePosition` system manages this with a `WeakMap`-based reference counter.

**`acquirePosition(anchor)`:**
1. If the anchor already has a ref count > 0, increment it and return `true` (already managed)
2. If the anchor's computed position is `static`, set `anchor.style.position = "relative"` and initialise the ref count to 1
3. If the anchor already has a non-static position (user-set), return `false`: the position is not touched

**`releasePosition(anchor)`:**
1. Decrement the ref count
2. If the count reaches zero, remove the entry from the WeakMap and clear the inline position (`anchor.style.position = ""`)

This handles the case where multiple smooth-corner instances on sibling elements share the same parent as their anchor. Each instance increments the ref count on mount and decrements on unmount. The position is only restored when the last instance unmounts.

Using a `WeakMap` ensures that if the anchor element is garbage collected, the ref count entry is automatically cleaned up.

## SVG Element Lifecycle

**Lazy creation:** SVG effects handles are created only when there are actual effects to render (a border, shadow, or inner shadow is present). If auto-effects extracts nothing and no explicit effects are provided, no SVGs are created.

**Pool-based shadows:** Both inner shadows and drop shadows use a pool pattern. The pool grows by creating new entries when more shadows are needed, and shrinks by removing entries when fewer are needed:

```ts
while (pool.length < arr.length) pool.push(createEntry(...));
while (pool.length > arr.length) removeEntry(pool.pop()!);
```

**Cleanup on destroy:** Calling `destroy()` on either handle removes the root SVG element from the DOM. The `restoreStyles` function puts back original inline styles.

## The Smoothing Algorithm

The path math is based on [Figma's squircle approach](https://www.figma.com/blog/desperately-seeking-squircles/) and [MartinRGB's approximation](https://github.com/MartinRGB/Figma_Squircles_Approximation).

### Key formula

For each corner, the total edge space consumed by the curve is:

```
p = (1 + smoothing) * radius
```

This `p` value determines how far along each edge the smooth curve extends before the straight section begins.

### Arc measure

The circular arc portion shrinks as smoothing increases:

```
arcMeasure = 90 * (1 - smoothing)
```

At `smoothing = 0`, the arc is a full 90-degree quarter circle (standard `border-radius`). At `smoothing = 1`, the arc measure is zero and the entire corner is bezier curves.

### Bezier control points

The remaining space (between the arc and the start of the curve at distance `p` from the corner) is filled with cubic bezier curves. Four segments (`a`, `b`, `c`, `d`) control the transition from straight edge into the arc:

- `c` and `d` are derived from the angle between the arc tangent and the diagonal
- `a` and `b` distribute the remaining space, with `a = 2b`

### Budget distribution

When multiple corners share an edge, their `p` values compete for space. The `distributeAndNormalize` function allocates budgets proportionally, with larger corners getting priority (sorted descending by radius). Each corner's radius is clamped to its budget, and the `preserveSmoothing` flag determines whether smoothing is reduced (to fit within budget) or the bezier control points are compressed instead.

### Drawing

`generatePath` assembles the final path string by walking clockwise: top-left to top-right (top edge), then top-right corner, right edge, bottom-right corner, bottom edge, bottom-left corner, left edge, top-left corner. Each corner emits a cubic bezier `c` command, an elliptical arc `a` command, and another cubic bezier `c` command.

### Capsules and the rectangle→capsule blend

When a squircle's corner radius saturates the short axis (`radius = shortSide / 2`, the pill case), there's no straight edge left on the short-end side for a second shoulder to splice onto. Rather than fall back to a bare semicircle, `generatePath` detects the saturated end and emits it as one continuous cap segment: a single shoulder cubic on the long-edge side of each quarter (same `p = (1 + smoothing) * radius` maths as an ordinary corner), then a circular arc that sweeps `90 - 45 * smoothing` degrees to the cap's midline. Both quarters meet at the midline with a vertical tangent, so the cap stays truly circular through its middle at every smoothing level while the long flat edge absorbs the smoothing. The construction is reverse-engineered from Sketch's own smoothed-capsule export and matches it to within a rounding digit.

Between an ordinary rectangle and a full pill there's a continuous blend. When the short side falls strictly between `2 * radius` and `2 * (1 + smoothing) * radius`, each corner gets per-edge smoothing (`s_edge = clamp(min(smoothing, room / radius - 1), 0, smoothing)`), so its shoulders shrink smoothly as the edge runs out of room. The result is that resizing a shape through the capsule limit moves the outline continuously instead of popping between two modes at the boundary. Outside that band the output is byte-identical to the classic corner. Whether Sketch's own in-between shapes trace this exact interpolation is not yet confirmed — that awaits further Sketch exports — but the blend is continuous on its own terms and exact at both ends.
