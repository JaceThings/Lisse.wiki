# Corner shapes on the web

Three techniques render rounded corners in browsers today: CSS `border-radius`, CSS `corner-shape`, and JS/SVG squircle libraries like `@lisse/*`. Each produces a different curve, composes differently with `box-shadow` and `overflow`, and carries different browser-support implications. This page covers how each works and when to reach for it.

---

## `border-radius`

### How it works

Each corner is a quarter of an ellipse, defined by one or two radii. The 4-value shorthand sets corners clockwise from top-left. The `X / Y` syntax separates horizontal and vertical radii. Percentages scale with the box.

```css
/* Circular corner */
.a { border-radius: 16px; }

/* Elliptical: X radius 32px, Y radius 16px */
.b { border-radius: 32px / 16px; }

/* Four corners, clockwise from top-left */
.c { border-radius: 8px 16px 24px 32px; }

/* Pill: long axis collapses to a stadium shape */
.d { border-radius: 9999px; }

/* Percentage: scales with the box. 50%/50% = ellipse */
.e { border-radius: 50% / 50%; }
```

### The curvature discontinuity

A circular arc joined to a straight edge has tangent continuity (directions match at the join) but not curvature continuity. Curvature jumps from 0 on the straight edge to `1/r` at the arc in a single point. The eye reads this as a corner that was bolted on.

The discontinuity is invisible at small radii. It becomes obvious past about 16px, and it is the reason `border-radius: 22%` on an iPhone-icon-sized square looks wrong next to a real iOS icon. Daniel Furse's Figma post [Desperately seeking squircles](https://www.figma.com/blog/desperately-seeking-squircles/) is the canonical write-up. Arun Venkatesan's [The secret formula for Apple's rounded corners](https://arun.is/blog/apple-rounded-corners/) shows Apple hardware itself is designed as a superellipse.

For years the CSSWG issue tracking a smoothing parameter was [csswg-drafts#10653](https://github.com/w3c/csswg-drafts/issues/10653), opened August 2024. The resolution was to add a separate `corner-shape` property rather than extend `border-radius`.

### Where `border-radius` is enough

- Works everywhere with no JS and no polyfill.
- Animates and transitions as a normal length. `transition: border-radius 200ms` works with no additional wiring.
- Composes correctly with `box-shadow`, `outline`, `overflow: hidden`, painted borders, and `backdrop-filter`.
- Elliptical corners (`X / Y`) handle most stadium and pill cases without a library.

Use `border-radius` for small radii or whenever a circular arc is acceptable. There is no reason to add a library for corners it already handles.

---

## `corner-shape`

### Spec status

Defined in [CSS Borders and Box Decorations Module Level 4](https://drafts.csswg.org/css-borders-4/), W3C Working Draft. Not yet Candidate Recommendation; syntax may still shift. The named shapes (`round`, `squircle`, `bevel`, `scoop`, `notch`, `square`) and the `superellipse()` function have been stable since the Blink intent to ship.

### Browser support (April 2026)

| Engine              | Status                                                              |
|---------------------|---------------------------------------------------------------------|
| Blink (Chrome/Edge) | Shipped in 139, August 2025. Desktop, Android, WebView.             |
| WebKit (Safari)     | No stable support through Safari 26.2. Experimental flag in STP.    |
| Gecko (Firefox)     | No implementation. Mozilla [standards-position #823](https://github.com/mozilla/standards-positions/issues/823) open. |

References: [Chrome Platform Status feature 5357329815699456](https://chromestatus.com/feature/5357329815699456), [Blink Intent to Ship](https://groups.google.com/a/chromium.org/g/blink-dev/c/OoX4xjqSPt4), [Chrome for Developers: implementing corner-shape in Blink](https://developer.chrome.com/blog/implementing-corner-shape). Proposed for [Interop 2026](https://github.com/web-platform-tests/interop/issues/1048).

### Syntax

`corner-shape` modifies the path that `border-radius` already defines. Without `border-radius`, `corner-shape` has no effect.

```css
.card {
  border-radius: 32px;
  corner-shape: squircle;
}

/* 1-4 value form, same corner order as border-radius */
.mixed { corner-shape: squircle bevel scoop round; }

/* Longhands for one corner */
.one { corner-top-left-shape: squircle; }

/* The underlying function */
.tune { corner-shape: superellipse(1.4); }
```

### Shape values

| Keyword    | Meaning                                                  | `superellipse()` equivalent |
|------------|----------------------------------------------------------|-----------------------------|
| `round`    | Plain circular arc, identical to `border-radius` alone   | `superellipse(1)`           |
| `squircle` | Smoothed superellipse corner, the "Apple" look           | `superellipse(2)`           |
| `bevel`    | Straight 45-degree cut                                   | `superellipse(0)`           |
| `scoop`    | Concave curve (corner cut inward with a curve)           | `superellipse(-1)`          |
| `notch`    | Concave straight cut                                     | `superellipse(-infinity)`   |
| `square`   | Sharp corner even when `border-radius` is set            | `superellipse(infinity)`    |

### The `superellipse()` function

A superellipse is `|x/a|^n + |y/b|^n = 1`. `n = 2` is an ellipse or circle; larger `n` pushes the shape toward a rounded rectangle; smaller `n` makes it pointier; `n = 1` is a diamond; `n < 1` gives concave shapes.

The CSS `superellipse(<number>)` argument is not `n` directly. It is a parameter that grows roughly exponentially with `n`, so equal steps in the argument produce equal perceptual steps in the shape. `superellipse(1)` is a circle, `superellipse(2)` corresponds to `n ≈ 4` (the classic squircle), `superellipse(0)` is a bevel, and negative values are concave.

Positive and negative arguments of the same magnitude are mirror images of each other, which makes blending `corner-shape` smoothly through `round` well-defined. The Chrome implementation blog post covers this in detail.

### Matching Figma's smoothing

`corner-shape: squircle` approximates Figma's squircle but does not replicate it. Figma's smoothing parameter is a cubic-Bézier ratio that controls how far the curve extends along the straight edges, not a superellipse exponent. `superellipse(2)` is visually close and will satisfy most designers. Apple's iOS 7+ icon is often described as `n ≈ 5.2`, roughly `superellipse(2.4)`. Neither matches Figma's construction exactly. Pixel-identical Figma rendering still requires a JS library.

### What composes with the shape

`corner-shape` modifies the element's rendered path directly, so the following follow the shape natively:

- `background` colour and image
- Painted `border` (all styles, including `double`, `dashed`, `groove`)
- `outline`
- `box-shadow` -- casts a shadow in the actual shape, no replacement needed
- `overflow: hidden` and `overflow: clip`
- `backdrop-filter`

Nothing has to be re-implemented. `corner-shape` is `border-radius` with an additional shape parameter.

### Limitations

- **Browser support is Chromium-only.** On Safari and Firefox, corners fall back to circular arcs silently. Acceptable as progressive enhancement. Not acceptable as a primary visual signature on cross-browser UI.
- **No polyfill worth shipping.** The property modifies the painted path inside the browser compositor. A JS polyfill would have to re-implement rendering per element, at which point a JS squircle library is the simpler choice.
- **The `squircle` keyword is not Figma's squircle.** Designers comparing a Chromium render against a Figma mock will see the difference.
- **Animation is defined but not yet smooth in every case.** `corner-shape` interpolates numerically when both endpoints are in the same keyword family, and discretely otherwise. Animating from `round` to `squircle` works. Animating from `bevel` to `notch` does not interpolate smoothly (both resolve to straight cuts).
- **Per-corner tuning uses longhands.** `corner-top-left-shape`, `corner-top-right-shape`, `corner-bottom-right-shape`, `corner-bottom-left-shape`, or the 1-4 value shorthand. Fine for practical use, verbose for heavy per-corner smoothing work.

---

## JS/SVG squircle libraries

Libraries in this family include `@lisse/*`, [`figma-squircle`](https://github.com/phamfoo/figma-squircle), [`@squircle-js/react`](https://www.npmjs.com/package/@squircle-js/react), and Houdini paint worklets like [`smooth-corners`](https://github.com/wopian/smooth-corners). All descend from [MartinRGB's reverse-engineering of Figma's algorithm](https://github.com/MartinRGB/Figma_Squircles_Approximation).

### How they work

Each library generates an SVG path `d` string from Figma's smoothing formula, then applies it in one of three ways:

- As `clip-path: path("...")` on the target element (Lisse, figma-squircle, @squircle-js).
- As an SVG `<path>` inside an `<svg>` overlay for borders and shadows (Lisse's approach for effects, see [[How It Works]]).
- As the `mask-image` from a Houdini paint worklet (smooth-corners, css-houdini-squircle). Chromium-only and superseded by `corner-shape`.

Lisse's low-level API is framework-agnostic and DOM-free:

```ts
import { generatePath, generateClipPath } from "@lisse/core";

generatePath(200, 120, { radius: 24, smoothing: 0.6 });
// => "M 0 24 C 0 14.4 ... Z"

generateClipPath(200, 120, { radius: 24, smoothing: 0.6 });
// => 'path("M 0 24 C 0 14.4 ... Z")'
```

The `smoothing` parameter is the continuous Figma knob from `0` to `1`. See [[Smooth Corners]] for full parameter treatment and [[How It Works]] for the rendering pipeline.

### Advantages over `corner-shape`

- **Pixel-matched Figma rendering.** Designers comparing a Chromium `corner-shape: squircle` build with a Lisse `smoothing: 0.6` build against a Figma mock will prefer the Lisse build.
- **Cross-browser parity today.** Safari, Firefox, and Chromium render identically, because the shape is an SVG path in every engine.
- **Continuous smoothing values.** `corner-shape: squircle` is a preset. `smoothing: 0.45` is a knob.
- **Per-corner smoothing and radius in a single object.** `{ topLeft: { radius: 40, smoothing: 1 }, topRight: 10, bottomRight: 0, bottomLeft: 20 }` does what four `corner-*-shape` longhands plus four `border-*-radius` declarations would need.
- **Integrated border and shadow effects that trace the exact shape.** Lisse's inner, outer, and middle borders, its gradient borders, and its multi-layer drop and inner shadows all follow the squircle path. See [[Border Effects]] and [[Shadow Effects]].

### Limitations

Applies to `@lisse/*` unless noted; most apply to every library in this family.

- **`clip-path` clips `box-shadow`.** A raw `clip-path: path(...)` element casts no shadow. Lisse renders shadows as a sibling SVG with `feGaussianBlur` on the same path, positioned behind the element in its own stacking context. See [[How It Works]] and [[Shadow Effects]].
- **Painted CSS `border` is clipped to nothing.** The library replaces the border with an SVG stroke on the path. Per-side border widths and colours cannot be expressed on a single continuous path. `border-image` is not parseable from `getComputedStyle`. See [[Limitations]].
- **`ResizeObserver` is required.** The path is size-dependent. Lisse uses a shared observer with `requestAnimationFrame` batching -- one callback per frame regardless of how many elements resized.
- **SSR needs a known width and height.** Lisse exposes `@lisse/core/path` for DOM-free generation when dimensions are known ahead of time. Otherwise the path is generated on mount. See [[SSR Support]].
- **CSS transitions on `border-radius` do not animate.** The path is regenerated per frame rather than interpolated by CSS. Drive the radius through framework state, or use `border-radius` alone for animated radii.
- **`outline` and `:focus-visible` rings still follow the rectangle.** Stroke a focus ring on the SVG path, or accept the rectangular outline for focus only.
- **Wrapper `<div>` in the React and Vue components can affect flex and grid layout.** Skip the component and use the hook, composable, or action directly (see [[Which API Should I Use]]).
- **Bundle cost.** `@lisse/core` is ~5-6 kB gzipped. `@squircle-js/react` is ~2 kB. `figma-squircle` is similar.
- **`corner-shape` fixes the composition problems by moving the shape into layout.** JS libraries cannot do this; the shape lives in the DOM, not in the browser's box model.

### When a JS library is still the right choice

- Safari and Firefox users must see the same corner as Chromium users today.
- The design system requires exact Figma parity rather than a keyword approximation.
- The page needs features beyond the shape itself -- gradient borders that trace the curve, multi-layer shadows that spread correctly, borders with `groove` or `ridge` styles. See [[Border Effects]], [[Gradient Borders]], [[Multiple Shadows]].

---

## Comparison

| Concern                                      | `border-radius` | `corner-shape`           | JS/SVG (Lisse, etc.) |
|----------------------------------------------|-----------------|--------------------------|----------------------|
| Browser support, April 2026                  | Everywhere      | Chromium 139+            | Everywhere with JS   |
| JS required                                  | No              | No                       | Yes                  |
| Figma-exact rendering                        | No              | Close, not identical     | Yes                  |
| Continuous smoothing knob                    | N/A             | Via `superellipse()`     | Yes, 0 to 1          |
| `box-shadow` follows shape                   | Yes             | Yes                      | Only via library shadow system |
| `overflow: hidden` clips to shape            | Yes             | Yes                      | No (`clip-path` clips direct children only) |
| Painted border follows shape                 | Yes             | Yes                      | No (library stroke instead) |
| CSS transition of radius                     | Smooth          | Smooth within shape      | Per-frame regeneration |
| Works without DOM (SSR)                      | Yes             | Yes                      | Needs width and height |
| Bundle cost                                  | 0               | 0                        | 2-6 kB                |
| Extra DOM nodes per element                  | 0               | 0                        | 1-2 SVGs, plus wrapper if used |

---

## When to pick which

- **Small radii, universal support, zero cost.** Use `border-radius`. `50% / 50%`, `border-radius: 9999px`, and the `X / Y` syntax cover a large share of real-world corner cases without a library.
- **Greenfield Chromium-first project, or progressive enhancement.** Use `corner-shape` on top of `border-radius`. Non-Chromium users see circular arcs; Chromium users see squircles. This is the long-term target for most projects.
- **Design-system parity with Figma, uniform rendering across Safari, Firefox, and Chrome today, or border and shadow effects that must trace the exact shape.** Use a JS library. Lisse is built for this case. `figma-squircle` and `@squircle-js/react` cover shape-only cases more cheaply.
- **Houdini paint worklets.** Skip for new work. Only Chromium ever shipped the Paint API, and `corner-shape` now covers the same ground natively in those browsers.

Projects with long lifespans should plan to swap from JS squircles to `corner-shape` once Safari and Firefox ship. The APIs are compatible enough that the migration is a CSS change and a dependency removal.

---

## Sources

- [CSS Borders and Box Decorations Module Level 4](https://drafts.csswg.org/css-borders-4/) (W3C Working Draft)
- [MDN: corner-shape](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/corner-shape)
- [MDN: superellipse()](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/superellipse)
- [Chrome Platform Status: Corner shaping](https://chromestatus.com/feature/5357329815699456)
- [Blink Intent to Ship: CSS Corner shaping](https://groups.google.com/a/chromium.org/g/blink-dev/c/OoX4xjqSPt4)
- [Chrome for Developers: implementing corner-shape in Blink](https://developer.chrome.com/blog/implementing-corner-shape)
- [Mozilla standards-positions #823](https://github.com/mozilla/standards-positions/issues/823)
- [csswg-drafts#10653: corner-smoothing option for border-radius](https://github.com/w3c/csswg-drafts/issues/10653)
- [web-platform-tests/interop#1048: CSS corner-shape](https://github.com/web-platform-tests/interop/issues/1048)
- [Daniel Furse -- Desperately seeking squircles](https://www.figma.com/blog/desperately-seeking-squircles/) (Figma, 2018)
- [Arun Venkatesan -- The secret formula for Apple's rounded corners](https://arun.is/blog/apple-rounded-corners/)
- [MartinRGB/Figma_Squircles_Approximation](https://github.com/MartinRGB/Figma_Squircles_Approximation)
- [phamfoo/figma-squircle](https://github.com/phamfoo/figma-squircle)
- [Superellipse -- Wikipedia](https://en.wikipedia.org/wiki/Superellipse)

---

## See also

- [[How It Works]] -- rendering pipeline, clip-path, SVG overlays, `ResizeObserver` management
- [[Limitations]] -- full list of Lisse's known limitations and why each exists
- [[Smooth Corners]] -- the smoothing algorithm and per-corner configuration
- [[SSR Support]] -- server-side and DOM-free path generation
