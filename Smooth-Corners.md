# Smooth Corners

Smooth corners (also called **squircles**) are a continuous-curvature alternative to the standard CSS `border-radius`. Where `border-radius` joins straight edges with perfect circular arcs, producing a visible "pinch" where the arc meets the flat side, a squircle uses a superellipse curve that transitions _gradually_ from flat to curved. The result is the organic, cushion-like shape you see on iOS icons, Figma frames, and high-end product UI.

This library generates SVG paths that replicate Figma's smoothing algorithm, based on [Figma's squircle blog post](https://www.figma.com/blog/desperately-seeking-squircles/) and [MartinRGB's approximation](https://github.com/MartinRGB/Figma_Squircles_Approximation). The path is applied as a CSS `clip-path` on the target element.

---

## The `smoothing` parameter

The `smoothing` parameter controls how much of the corner is affected by the superellipse curve. It accepts a value from `0` to `1`.

| Value | Behavior |
|-------|----------|
| `0` | Pure circular arc, identical to CSS `border-radius`. No superellipse blending. |
| `0.6` | **Default.** Matches Figma's default corner smoothing. |
| `1` | Maximum squircle. The entire corner is a continuous curve with no circular arc segment remaining. |

Internally, the arc measure shrinks as smoothing increases: `arcMeasure = 90 * (1 - smoothing)`. At `smoothing: 1`, the arc measure is zero and the corner is entirely composed of bezier curves.

```tsx
// React -- Figma-matching smoothing (default)
<SmoothCorners corners={{ radius: 20 }}>...</SmoothCorners>

// React -- full squircle
<SmoothCorners corners={{ radius: 20, smoothing: 1 }}>...</SmoothCorners>

// React -- plain circular arcs (same as border-radius)
<SmoothCorners corners={{ radius: 20, smoothing: 0 }}>...</SmoothCorners>
```

---

## The `preserveSmoothing` parameter

When a corner's smoothing curve needs more space than the element provides (e.g., large radii on a small element), something has to give. The `preserveSmoothing` parameter controls _what_ is sacrificed.

**`preserveSmoothing: true`** (default)

The smoothing amount is kept at the requested value, but the _effective radius_ shrinks to fit the available space. The shape stays visually "smooth" but the corners may be tighter than you specified.

**`preserveSmoothing: false`**

The radius is kept at the requested value (up to what geometry allows), but the _smoothing_ is reduced to fit. You get the exact rounding you asked for, but the corners may look closer to standard `border-radius` when space is limited.

### How it works

Each corner computes a total "budget" of `p = (1 + smoothing) * radius` pixels along each edge. When `preserveSmoothing` is true and `p` exceeds the available budget, the control points are compressed to fit while preserving the smoothing ratio. When `preserveSmoothing` is false, the smoothing value itself is clamped: `maxSmoothing = budget / radius - 1`.

```tsx
// Preserve smoothing (default) -- radius may shrink on small elements
<SmoothCorners corners={{ radius: 80, preserveSmoothing: true }}>...</SmoothCorners>

// Preserve radius -- smoothing may be reduced on small elements
<SmoothCorners corners={{ radius: 80, preserveSmoothing: false }}>...</SmoothCorners>
```

---

## Per-corner configuration

You can configure each corner independently using the `PerCornerConfig` interface. Each corner accepts either a `number` (radius shorthand) or a full `CornerConfig` object.

### `CornerConfig` object

```ts
interface CornerConfig {
  radius: number;
  smoothing?: number;          // 0-1, default 0.6
  preserveSmoothing?: boolean; // default true
}
```

### `PerCornerConfig` interface

```ts
interface PerCornerConfig {
  topLeft?: CornerConfig | number;
  topRight?: CornerConfig | number;
  bottomRight?: CornerConfig | number;
  bottomLeft?: CornerConfig | number;
}
```

When a corner is omitted from `PerCornerConfig`, it defaults to `radius: 0` (sharp corner). When a corner is specified as a plain number, it uses the default `smoothing` (0.6) and `preserveSmoothing` (true).

---

## How adjacent corners share edge space

Two corners that share an edge (e.g., `topLeft` and `topRight` share the top edge) must divide that edge's length between them. The distribution algorithm works as follows:

1. **Sort by radius** -- larger corners are processed first, giving them priority.
2. **Proportional split** -- when neither corner on a shared edge has been processed yet, they split the edge proportionally to their radii: `budget = (radius / (radius + adjacentRadius)) * edgeLength`.
3. **Remainder allocation** -- once a larger corner has claimed its budget, the smaller corner gets whatever remains: `budget = edgeLength - adjacentBudget`.
4. **Radius clamping** -- after budgets are computed, each corner's radius is clamped to its budget so that corners never overlap.

This means a 40px corner adjacent to a 10px corner on a 100px edge gets roughly 80% of the space (80px budget), not half.

---

## Code examples

### Uniform radius

All four corners share the same radius and smoothing.

```tsx
// React component
<SmoothCorners corners={{ radius: 20, smoothing: 0.6 }}>
  <p>Hello world</p>
</SmoothCorners>

// React hook
const ref = useRef<HTMLDivElement>(null);
useSmoothCorners(ref, { radius: 20, smoothing: 0.6 });
return <div ref={ref}>Hello world</div>;
```

```vue
<!-- Vue component -->
<SmoothCorners :corners="{ radius: 20, smoothing: 0.6 }">
  Content
</SmoothCorners>
```

```svelte
<!-- Svelte action -->
<div use:smoothCorners={{ corners: { radius: 20, smoothing: 0.6 } }}>
  Content
</div>
```

### Per-corner radii (number shorthand)

Each corner gets a different radius, all using default smoothing.

```tsx
// React
<SmoothCorners
  corners={{
    topLeft: 30,
    topRight: 10,
    bottomRight: 30,
    bottomLeft: 10,
  }}
>
  Content
</SmoothCorners>
```

```vue
<!-- Vue -->
<SmoothCorners :corners="{ topLeft: 30, topRight: 10, bottomRight: 30, bottomLeft: 10 }">
  Content
</SmoothCorners>
```

```svelte
<!-- Svelte -->
<div use:smoothCorners={{ corners: { topLeft: 30, topRight: 10, bottomRight: 30, bottomLeft: 10 } }}>
  Content
</div>
```

### Mixed configs (objects and numbers)

Combine full `CornerConfig` objects with number shorthands for fine-grained control.

```tsx
// React -- top-left is a full squircle, others use defaults
<SmoothCorners
  corners={{
    topLeft: { radius: 40, smoothing: 1 },
    topRight: 20,
    bottomRight: { radius: 20, preserveSmoothing: false },
    bottomLeft: 0,
  }}
>
  Content
</SmoothCorners>
```

```svelte
<!-- Svelte -- equivalent -->
<div use:smoothCorners={{
  corners: {
    topLeft: { radius: 40, smoothing: 1 },
    topRight: 20,
    bottomRight: { radius: 20, preserveSmoothing: false },
    bottomLeft: 0,
  },
}}>
  Content
</div>
```

### Core path generation (framework-agnostic)

If you need the raw SVG path string (for canvas rendering, server-side generation, etc.):

```ts
import { generatePath, generateClipPath } from '@lisse/core';

// SVG path d attribute
const d = generatePath(200, 100, { radius: 20, smoothing: 0.6 });

// CSS clip-path value: path("M 32 0 L 168 0 ...")
const clipPath = generateClipPath(200, 100, { radius: 20, smoothing: 0.6 });

// Per-corner
const d2 = generatePath(200, 100, {
  topLeft: { radius: 30, smoothing: 1 },
  topRight: 10,
  bottomRight: 0,
  bottomLeft: 20,
});
```
