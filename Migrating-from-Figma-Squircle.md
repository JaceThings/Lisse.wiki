# Migrating from `figma-squircle`

[`figma-squircle`](https://www.npmjs.com/package/figma-squircle) is a tiny, framework-agnostic path generator: `getSvgPath({ width, height, cornerRadius, cornerSmoothing, ... })` returns an SVG path `d` string that you wire up yourself, either inside a `<path>` element or via `clip-path: path(...)`. If you are migrating to Lisse, the natural landing spot is `@lisse/core` (same mental model: give it a size and options, get back a path or a clip-path string). The framework packages (`@lisse/react`, `@lisse/vue`, `@lisse/svelte`) are there if you want to stop wiring it by hand.

## Feature comparison

| | Lisse (`@lisse/core`) | `figma-squircle` |
|---|---|---|
| Path generation | `generatePath(width, height, options)` | `getSvgPath({ width, height, ... })` |
| Clip-path string | `generateClipPath(width, height, options)` returns `path('...')` | Call `getSvgPath` then template `clipPath: \`path('${d}')\`` yourself |
| Per-corner radius | Yes, with per-corner `smoothing` and `preserveSmoothing` | Per-corner radius; global `cornerSmoothing` and `preserveSmoothing` |
| Default `preserveSmoothing` | `true` | `false` |
| Framework integrations | React, Vue, Svelte | None (path string only) |
| Borders | Yes (inner / outer / middle, six styles, gradient fills) -- via `@lisse/core`'s `createSvgEffects` or any framework adapter | Not included; you draw your own |
| Shadows | Yes (drop and inner, single or layered) -- via `createDropShadow` / `createSvgEffects` or adapters | Not included |
| Auto-extraction of CSS `border` / `box-shadow` | Yes, in the framework adapters | No |
| Resize observation | Shared `ResizeObserver` via `observeResize` | You handle it |
| TypeScript | First-class, strict | Typed |
| SSR / edge | `@lisse/core/path` subpath has no DOM imports | Pure function; safe anywhere |
| Bundle size | Core is small; framework packages add a thin layer on top | Very small; path generation only |

Honest notes in the other direction:

- `figma-squircle` is a single function with no runtime state. Lisse's framework adapters own a `ResizeObserver` and inject SVG overlays; if you just want a path string and nothing else, `@lisse/core/path`'s `generatePath` is the closest match and has no extra machinery.
- `figma-squircle` has the simpler mental model if all you need is a clip-path. If you don't want borders, shadows, or resize handling, you don't need Lisse's framework adapters.

## API mapping

### Path generation

| `figma-squircle` | Lisse | Notes |
|---|---|---|
| `getSvgPath({ width, height, cornerRadius, cornerSmoothing })` | `generatePath(width, height, { radius, smoothing })` from `@lisse/core` or `@lisse/core/path` | Lisse takes `width` and `height` as positional arguments and groups corner options into the second argument. |
| `cornerRadius` | `radius` | Same units (pixels). |
| `cornerSmoothing` (0--1) | `smoothing` (0--1) | Same range, same algorithm. |
| `preserveSmoothing` (default `false`) | `preserveSmoothing` (default `true`) | **Default differs.** Pass `preserveSmoothing: false` in Lisse to match `figma-squircle`'s default behaviour. |
| `topLeftCornerRadius` | `topLeft` (number or `CornerConfig`) | Lisse per-corner values accept a full `{ radius, smoothing, preserveSmoothing }` object if you want per-corner smoothing. |
| `topRightCornerRadius` | `topRight` | |
| `bottomRightCornerRadius` | `bottomRight` | |
| `bottomLeftCornerRadius` | `bottomLeft` | |
| Template into `clipPath: \`path('${d}')\`` | `generateClipPath(width, height, options)` | Returns the full `path('...')` wrapper. |

### Framework wiring

If you have been hand-wiring `getSvgPath` inside a React/Vue/Svelte component plus a `ResizeObserver`, the framework packages collapse that into one call.

| Pattern | Lisse equivalent |
|---|---|
| React: `useState` for size, `useEffect` with `ResizeObserver`, set `clipPath` from `getSvgPath` | `useSmoothCorners(ref, { radius, smoothing })` from `@lisse/react`, or `<SmoothCorners corners={{ ... }} />` |
| Vue: `ref` + `useResizeObserver` + computed `clipPath` | `useSmoothCorners(target, { radius, smoothing })` from `@lisse/vue` |
| Svelte: `bind:this`, `onMount` with `ResizeObserver` | `use:smoothCorners={{ corners: { radius, smoothing } }}` from `@lisse/svelte` |

## Before / after

### Raw SVG `<path>`

```tsx
// figma-squircle
import { getSvgPath } from "figma-squircle";

const d = getSvgPath({
  width: 200,
  height: 200,
  cornerRadius: 40,
  cornerSmoothing: 0.8,
  preserveSmoothing: true,
});

<svg width={200} height={200}>
  <path d={d} fill="#fff" />
</svg>;
```

```tsx
// Lisse (@lisse/core)
import { generatePath } from "@lisse/core";
// or: import { generatePath } from "@lisse/core/path"; // DOM-free, SSR-safe

const d = generatePath(200, 200, {
  radius: 40,
  smoothing: 0.8,
  // preserveSmoothing defaults to true, so it matches the figma-squircle
  // example above. Pass `false` to match figma-squircle's own default.
});

<svg width={200} height={200}>
  <path d={d} fill="#fff" />
</svg>;
```

### React component with `clip-path` and a resize observer

```tsx
// figma-squircle, wired by hand
import { useEffect, useRef, useState } from "react";
import { getSvgPath } from "figma-squircle";

function Card({ children }) {
  const ref = useRef<HTMLDivElement>(null);
  const [size, setSize] = useState({ width: 0, height: 0 });

  useEffect(() => {
    if (!ref.current) return;
    const ro = new ResizeObserver(([entry]) => {
      const { width, height } = entry.contentRect;
      setSize({ width, height });
    });
    ro.observe(ref.current);
    return () => ro.disconnect();
  }, []);

  const d = getSvgPath({
    width: size.width,
    height: size.height,
    cornerRadius: 24,
    cornerSmoothing: 0.6,
  });

  return (
    <div
      ref={ref}
      style={{
        clipPath: d ? `path('${d}')` : undefined,
        background: "#fff",
        padding: 24,
      }}
    >
      {children}
    </div>
  );
}
```

```tsx
// Lisse (@lisse/react)
import { SmoothCorners } from "@lisse/react";

function Card({ children }) {
  return (
    <SmoothCorners
      corners={{ radius: 24, smoothing: 0.6 }}
      style={{ background: "#fff", padding: 24 }}
    >
      {children}
    </SmoothCorners>
  );
}
```

If you would rather keep your own `<div>` and just get the `clip-path` applied, use the hook:

```tsx
import { useRef } from "react";
import { useSmoothCorners } from "@lisse/react";

function Card({ children }) {
  const ref = useRef<HTMLDivElement>(null);
  useSmoothCorners(ref, { radius: 24, smoothing: 0.6 });
  return <div ref={ref} style={{ background: "#fff", padding: 24 }}>{children}</div>;
}
```

### Per-corner radii

```ts
// figma-squircle
const d = getSvgPath({
  width: 320,
  height: 200,
  cornerRadius: 12,
  cornerSmoothing: 0.6,
  topLeftCornerRadius: 40,
  bottomRightCornerRadius: 40,
});
```

```ts
// Lisse
import { generatePath } from "@lisse/core";

const d = generatePath(320, 200, {
  radius: 12,
  smoothing: 0.6,
  topLeft: 40,
  bottomRight: 40,
});
```

## What changes behaviourally

- **`preserveSmoothing` default is inverted.** `figma-squircle` defaults to `false`; Lisse defaults to `true`. On paths with large radii relative to the box, this is visible: with `preserveSmoothing: true`, Lisse keeps the smoothing value and trims the effective radius; with `false`, it keeps the radius and reduces smoothing to fit. Pass `preserveSmoothing: false` to Lisse if you want `figma-squircle`'s default.
- **Per-corner smoothing is available in Lisse.** A per-corner value can be a full `CornerConfig` (`{ radius, smoothing, preserveSmoothing }`), which `figma-squircle` does not support.
- **Overlap resolution.** Lisse's `distributeAndNormalize` gives larger adjacent radii priority when they compete for edge space. If you were relying on a specific overflow behaviour from `figma-squircle`, spot-check shapes where the sum of adjacent radii exceeds the edge length.
- **Framework packages do more than the path.** `@lisse/react` / `@lisse/vue` / `@lisse/svelte` also render SVG borders and shadows, auto-extract CSS `border` and `box-shadow`, and share a `ResizeObserver`. If you only want the path, stay in `@lisse/core` (or `@lisse/core/path` for SSR-safe imports) and none of that runs.
- **No DOM in `@lisse/core/path`.** Use the `/path` subpath from Node.js, edge runtimes, or SSR paths; the main `@lisse/core` entry pulls in DOM code for the effect helpers.

> Verified against `figma-squircle@1.1.0` README at https://github.com/phamfoo/figma-squircle on 2026-04-24.
