# FAQ

## How is this different from CSS `border-radius`?

CSS `border-radius` creates circular arcs -- each corner is a quarter circle. The transition from the curved corner to the straight edge is abrupt: the curve ends and the straight line begins at a sharp tangent discontinuity.

Smooth corners use superellipse-based curves that match the approach used by Figma and iOS. Each corner is composed of a circular arc *plus* cubic bezier curves that gradually ease the transition into the straight edges. The result is a shape where you cannot tell exactly where the curve ends and the straight edge begins.

The key formula is `p = (1 + smoothing) * radius`, which determines how far along each edge the curve extends. At `smoothing: 0`, you get standard `border-radius` behaviour. At `smoothing: 0.6` (the default), you get the Figma-style squircle. At `smoothing: 1`, the arc shrinks to zero and the entire corner is bezier curves.

## Does this work with images?

Yes. The library applies CSS `clip-path: path(...)` to the element, which clips everything inside it -- backgrounds, images, videos, canvas elements, and all child elements. Any visual content within the clipped element will conform to the smooth-corner shape.

```tsx
<SmoothCorners corners={{ radius: 24, smoothing: 0.6 }}>
  <img src="photo.jpg" style={{ width: "100%", height: "100%", objectFit: "cover" }} />
</SmoothCorners>
```

## Can I animate the radius or smoothing?

Yes. Pass changing values via framework reactivity and the library will re-apply the clip-path on every update:

**React:** Change values via `useState` or any state manager. The hook re-runs on each render.

```tsx
const [radius, setRadius] = useState(20);
useSmoothCorners(ref, { radius, smoothing: 0.6 });
```

**Vue:** Use reactive refs. The composable watches for deep changes.

```ts
const options = ref({ radius: 20, smoothing: 0.6 });
useSmoothCorners(el, options);
// Later: options.value.radius = 40;
```

**Svelte:** The action's `update` method is called when the parameter expression changes.

```svelte
<div use:smoothCorners={{ corners: { radius: $radius, smoothing: 0.6 } }}>
```

The path math runs on every update, which is fast -- it is pure arithmetic with no DOM reads.

## Why does the component add a wrapper div?

The React `<SmoothCorners>` and Vue `<SmoothCorners>` components both render a wrapper `<div>` with `position: relative`. This wrapper serves as the anchor for the SVG overlay elements (borders, inner shadows at z-index: 1) and the drop shadow SVG (at z-index: -1). Without a positioned ancestor, the absolutely positioned SVGs would not align correctly with the clipped element.

To avoid the wrapper div, use the hook (React), composable (Vue), or action (Svelte) directly. You are then responsible for ensuring the parent element has `position: relative` (or any non-static position) so that SVG overlays render correctly:

```tsx
// React -- no wrapper div
const ref = useRef<HTMLDivElement>(null);
useSmoothCorners(ref, { radius: 20 });
return (
  <div style={{ position: "relative" }}>
    <div ref={ref}>Content</div>
  </div>
);
```

## Can I use this with Tailwind CSS?

Yes. Smooth corners work with any styling approach. The library reads computed styles (for auto-effects) and applies `clip-path` as an inline style. CSS classes, inline styles, Tailwind utilities, CSS-in-JS -- they all work because:

1. `getComputedStyle` sees the final resolved values regardless of how they were applied
2. `clip-path` is set as an inline style, which coexists with class-based styling

```tsx
<SmoothCorners corners={{ radius: 16 }} className="bg-blue-500 p-4 shadow-lg">
  Tailwind-styled content
</SmoothCorners>
```

Note that the Tailwind `shadow-*` utilities apply `box-shadow`, which auto-effects will automatically extract and convert to SVG shadows.

## What's the performance impact?

Minimal. The library is designed for efficiency:

- **Shared ResizeObserver:** A single `ResizeObserver` instance handles all smooth-corner elements on the page. Callbacks are batched through one `requestAnimationFrame` per frame.
- **Lightweight SVG:** SVG elements are small DOM nodes. Borders are a single `<path>` element with a stroke. Shadows use one `<path>` per layer with an `<feGaussianBlur>` filter.
- **Fast math:** The path generation involves basic trigonometry (sin, cos, tan) and arithmetic. It runs once on mount and once per resize, not on every animation frame.
- **Pool-based allocation:** Shadow entries are reused when the shadow count stays the same, avoiding unnecessary DOM creation/destruction.
- **Auto-disconnect:** When the last smooth-corner element unmounts, the ResizeObserver disconnects entirely.

## Why aren't my CSS transitions working?

When `autoEffects` is enabled (the default), the library strips `border` and `box-shadow` by setting inline styles:

```ts
el.style.border = "0";
el.style.boxShadow = "none";
```

This happens immediately on mount, before any transition can fire. CSS transitions on these properties will not animate because the values are replaced with static inline overrides.

**Solution:** Set `autoEffects={false}` (or `autoEffects: false`) and control effects entirely through props. This prevents the library from touching your CSS border/shadow, and you can then animate the effect config values via framework reactivity.

```tsx
// React example
<SmoothCorners
  corners={{ radius: 20 }}
  autoEffects={false}
  innerBorder={{ width: borderWidth, color: "#000", opacity: 1 }}
/>
```

## Can I use gradient borders with auto-effects?

No. Gradient borders must be passed explicitly through the API because CSS `border-image` (the CSS mechanism for gradient borders) cannot be reliably parsed from `getComputedStyle` output. The computed value varies across browsers and includes multiple sub-properties (source, slice, width, outset, repeat) that would require a full CSS parser to decompose.

Instead, pass a `GradientConfig` object to the border `color` property:

```tsx
<SmoothCorners
  corners={{ radius: 20 }}
  innerBorder={{
    width: 2,
    color: {
      type: "linear",
      angle: 90,
      stops: [
        { offset: 0, color: "#ff0000" },
        { offset: 1, color: "#0000ff" },
      ],
    },
    opacity: 1,
  }}
/>
```

Both `linear` and `radial` gradient types are supported. Linear gradients accept an `angle` in CSS degrees (0 = bottom-to-top, 90 = left-to-right). Radial gradients accept `cx`, `cy`, and `r` as 0-1 relative coordinates.
