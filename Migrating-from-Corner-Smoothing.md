# Migrating from `corner-smoothing`

[`corner-smoothing`](https://www.npmjs.com/package/corner-smoothing) (by Sana Labs) is a React component library that renders Figma-style squircles using a pair of `clip-path`ed elements, with a vanilla escape hatch (`squircleObserver`, `renderSquircle`). If you are moving to Lisse for wider framework coverage, explicit effect props, or SVG-based borders and shadows that don't require a `::before` element, this page maps the surface across.

## Feature comparison

| | Lisse | `corner-smoothing` |
|---|---|---|
| React | `@lisse/react` (component + hook) | Yes (`Squircle`, `squircle` HOC) |
| Vue | `@lisse/vue` (component + composable) | No |
| Svelte | `@lisse/svelte` (action) | No |
| Vanilla DOM | `@lisse/core` | Yes (`squircleObserver`, `renderSquircle`) |
| SSR / edge | `@lisse/core/path` (DOM-free subpath) | Compatible, but no dedicated DOM-free export |
| Borders | Inner, outer, middle; `solid` / `dashed` / `dotted` / `double` / `groove` / `ridge`; gradient fills | Single border via inner squircle trick; solid only; gradients supported |
| Shadows | Drop shadow and inner shadow, single or layered array, path-based so they hug the squircle | Not built in |
| Auto-extraction | Reads CSS `border` and `box-shadow` on mount and converts to SVG | No |
| Per-corner radius | Yes, including per-corner `smoothing` and `preserveSmoothing` | Per-corner radius only; global smoothing |
| TypeScript | First-class, strict | Typed, but no framework-generic props |
| Bundle size | `@lisse/core` and `@lisse/react` published separately so you only pay for what you import | Single package; React + vanilla in one |
| Polymorphic element | `as` / `asChild` on the React component | `as` prop |

Two honest notes in the other direction:

- `corner-smoothing` uses a `::before` trick to paint the inner fill, which keeps the outer element's `background` free for the border colour. Lisse uses SVG overlays instead, which adds a sibling `<svg>` inside the clipped element. If you are relying on `::before` in your own CSS on the squircle element, that slot is free under Lisse.
- `corner-smoothing` has been around longer and is battle-tested inside Sana's product. Lisse is newer; if you need something that has been in production for years, that is a real difference.

## Prop mapping

Most props have a direct Lisse equivalent. The main shape change is that Lisse groups corner options into a single `corners` object rather than flattening them onto the component.

| `corner-smoothing` (`Squircle`) | Lisse (`@lisse/react` `SmoothCorners`) | Notes |
|---|---|---|
| `cornerRadius={20}` | `corners={{ radius: 20 }}` | |
| `cornerSmoothing={0.6}` | `corners={{ smoothing: 0.6 }}` | Same 0--1 range, same Figma algorithm. **Default differs:** `corner-smoothing` defaults to `1` (maximal), Lisse defaults to `0.6`. Pass `smoothing: 1` to match. |
| `preserveSmoothing={true}` | `corners={{ preserveSmoothing: true }}` | Default is `true` in both. |
| `topLeftCornerRadius={40}` | `corners={{ topLeft: 40 }}` or `corners={{ topLeft: { radius: 40, smoothing: 0.8 } }}` | Lisse per-corner values accept a number or a full `CornerConfig`. |
| `topRightCornerRadius` | `corners={{ topRight: ... }}` | |
| `bottomRightCornerRadius` | `corners={{ bottomRight: ... }}` | |
| `bottomLeftCornerRadius` | `corners={{ bottomLeft: ... }}` | |
| `borderWidth={2}` + `background-color` on the element | `innerBorder={{ width: 2, color: "#000", opacity: 1 }}` | Lisse renders the border as an SVG overlay. You can also rely on auto-effects and keep a plain CSS `border` on the element, and Lisse will extract it. |
| `as="a"` | `as="a"` | Both support a polymorphic tag. Lisse additionally offers `asChild` for merging onto an existing child. |
| Gradient border via `background: linear-gradient(...)` | `innerBorder={{ color: { type: "linear", angle: 135, stops: [...] }, ... }}` | Lisse takes a typed `GradientConfig`; `corner-smoothing` borrows the CSS `background`. |
| `squircleObserver(element, options)` | `generatePath` / `generateClipPath` + `observeResize` from `@lisse/core` | Lisse exposes the pieces separately so you can pick DOM-free path generation for SSR. |
| `renderSquircle(element, options)` | `generateClipPath(width, height, options)` then assign to `element.style.clipPath` | One-off render. Use `@lisse/core/path` if you want to avoid DOM imports. |

## Before / after

### Plain card with a solid border

```tsx
// corner-smoothing
import { Squircle } from "corner-smoothing";

<Squircle
  cornerRadius={20}
  cornerSmoothing={0.6}
  borderWidth={1}
  style={{ backgroundColor: "#e5e7eb", color: "#111" }}
>
  <div style={{ backgroundColor: "#fff", padding: 24 }}>
    <h2>Hello, squircle</h2>
  </div>
</Squircle>
```

```tsx
// Lisse
import { SmoothCorners } from "@lisse/react";

<SmoothCorners
  corners={{ radius: 20, smoothing: 0.6 }}
  innerBorder={{ width: 1, color: "#e5e7eb", opacity: 1 }}
  style={{ background: "#fff", padding: 24 }}
>
  <h2>Hello, squircle</h2>
</SmoothCorners>
```

Or, relying on auto-effects so the CSS border gets lifted into SVG for you:

```tsx
<SmoothCorners
  corners={{ radius: 20, smoothing: 0.6 }}
  style={{ background: "#fff", padding: 24, border: "1px solid #e5e7eb" }}
>
  <h2>Hello, squircle</h2>
</SmoothCorners>
```

### Per-corner radii

```tsx
// corner-smoothing
<Squircle
  cornerRadius={12}
  cornerSmoothing={0.6}
  topLeftCornerRadius={40}
  bottomRightCornerRadius={40}
>
  <div style={{ background: "#fff", padding: 24 }}>Asymmetric</div>
</Squircle>
```

```tsx
// Lisse
<SmoothCorners
  corners={{
    radius: 12,
    smoothing: 0.6,
    topLeft: 40,
    bottomRight: 40,
  }}
  style={{ background: "#fff", padding: 24 }}
>
  Asymmetric
</SmoothCorners>
```

### Vanilla one-off render

```ts
// corner-smoothing
import { renderSquircle } from "corner-smoothing";

renderSquircle(element, { cornerRadius: 24, cornerSmoothing: 0.6 });
```

```ts
// Lisse
import { generateClipPath } from "@lisse/core";

const rect = element.getBoundingClientRect();
element.style.clipPath = generateClipPath(rect.width, rect.height, {
  radius: 24,
  smoothing: 0.6,
});
```

For reactive resizing, pair `generateClipPath` with `observeResize` from `@lisse/core`, or just reach for `useSmoothCorners` / `smoothCorners` in the framework package and let the shared `ResizeObserver` handle it.

## What changes behaviourally

- **Default smoothing value is lower.** `corner-smoothing` defaults `cornerSmoothing` to `1` (full Figma smoothing); Lisse defaults to `0.6`. Shapes will look slightly less smooth out of the box. Pass `corners={{ smoothing: 1 }}` to match.
- **Extra SVG sibling inside the element.** Lisse injects an `<svg>` overlay to paint borders and shadows. `corner-smoothing` uses a `::before` pseudo-element. If you use `> *` selectors or CSS counters, verify they still match.
- **Auto-effects are on by default.** A plain CSS `border` or `box-shadow` on the Lisse element is extracted on mount, stripped from inline styles, and replayed as SVG. Pass `autoEffects={false}` if you want the previous, untouched behaviour. `corner-smoothing` does not do this.
- **Shadows follow the squircle path.** In `corner-smoothing` you have to paint shadows yourself (typically via another wrapper). Lisse generates an expanded squircle path and blurs it with `feGaussianBlur`, so the shadow hugs the smooth corners rather than the bounding box.
- **No `backgroundColor` on the wrapper for borders.** Under `corner-smoothing`, the border colour lives on the outer element's `background-color`; the fill lives on `::before`. Under Lisse, the element's `background` is the fill, and the border is an explicit `innerBorder` (or whatever auto-extraction picks up). Moving existing styles across usually means promoting the old `background-color` to `innerBorder.color`.
- **`double` borders need `width >= 3`.** Below that Lisse falls back to `solid`.
- **`!important` on `border` or `box-shadow` blocks auto-extraction.** Inline styles cannot override an `!important` stylesheet rule, so the original CSS stays visible alongside the SVG replacement. Move the rule off `!important` or turn off `autoEffects`.

> Verified against `corner-smoothing@0.1.5` README at https://github.com/sanalabs/corner-smoothing on 2026-04-24.
