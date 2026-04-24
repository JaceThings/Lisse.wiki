# Corner shapes on the web: border-radius vs. corner-shape vs. JS squircles

There are now three serious ways to round a corner on the web:

1. CSS `border-radius` -- circular arcs, everywhere, since IE9.
2. CSS `corner-shape` -- superellipses and more, Chrome 139+ only as of April 2026.
3. A JS/SVG library like `@lisse/*`, `figma-squircle`, or `@squircle-js/react` -- Figma's squircle, cross-browser today, with tradeoffs.

This page explains how each works, what each can and can't do, and which one to reach for in a given situation.

---

## 1. `border-radius`

### How it works

Each corner is a quarter of an ellipse. One or two radii per corner. The `X / Y` syntax and percentage units are the underused parts.

```css
/* Circular corner */
.a { border-radius: 16px; }

/* Elliptical: X radius is 32px, Y radius is 16px */
.b { border-radius: 32px / 16px; }

/* Four corners, clockwise from top-left */
.c { border-radius: 8px 16px 24px 32px; }

/* Pill: the long axis collapses the shape to a stadium */
.d { border-radius: 9999px; }

/* Percentage: scales with the box. 50%/50% = ellipse */
.e { border-radius: 50% / 50%; }
```

### What people complain about

A circular arc joined to a straight edge has **tangent continuity** (the directions match at the join) but **not curvature continuity** -- curvature jumps from 0 on the straight edge to `1/r` at the arc in a single point. The eye reads this as "the corner was bolted on."

The discontinuity is invisible at small radii. It becomes obvious past about 16px, and it is the reason `border-radius: 22%` on an iPhone-icon-sized square looks subtly wrong next to a real iOS icon. Daniel Furse's Figma post [Desperately seeking squircles](https://www.figma.com/blog/desperately-seeking-squircles/) is the canonical write-up; Arun Venkatesan's [The secret formula for Apple's rounded corners](https://arun.is/blog/apple-rounded-corners/) shows Apple hardware itself is designed as a superellipse.

For years the CSSWG issue tracking a smoothing parameter was [csswg-drafts#10653](https://github.com/w3c/csswg-drafts/issues/10653), opened August 2024. The resolution was to add a separate `corner-shape` property rather than extend `border-radius`, which brings us to the next section.

### What it quietly does well

- Works everywhere with no JS and no polyfill.
- Animates and transitions as a normal length, so `transition: border-radius 200ms` just works.
- Composes correctly with `box-shadow`, `outline`, `overflow: hidden`, painted borders, and `backdrop-filter`. Nothing has to fake anything.
- Elliptical corners (`X / Y`) handle most "stadium" and "pill" cases without any library.

If your radii are small or if you can live with a circular arc, don't reach for anything else.

---

## 2. CSS `corner-shape`

### Spec status

Defined in [CSS Borders and Box Decorations Module Level 4](https://drafts.csswg.org/css-borders-4/), W3C Working Draft. Not yet Candidate Recommendation; syntax may still shift, though the named shapes (`round`, `squircle`, `bevel`, `scoop`, `notch`, `square`) and the `superellipse()` function have been stable since the Blink intent to ship.

### Browser support (as of April 2026)

| Engine              | Status                                              |
|---------------------|-----------------------------------------------------|
| Blink (Chrome/Edge) | **Shipped in 139, August 2025.** Desktop, Android, WebView. |
| WebKit (Safari)     | No stable support through Safari 26.2. Experimental flag in STP. |
| Gecko (Firefox)     | No implementation. Mozilla [standards-position #823](https://github.com/mozilla/standards-positions/issues/823) still open. |

Reference: [Chrome Platform Status feature 5357329815699456](https://chromestatus.com/feature/5357329815699456), [Blink Intent to Ship](https://groups.google.com/a/chromium.org/g/blink-dev/c/OoX4xjqSPt4), [Chrome for Developers: The corner cases of implementing CSS corner-shape in Blink](https://developer.chrome.com/blog/implementing-corner-shape). It is proposed for [Interop 2026](https://github.com/web-platform-tests/interop/issues/1048).

### Syntax

`corner-shape` modifies the path that `border-radius` already defines. Without `border-radius`, `corner-shape` does nothing.

```css
.card {
  border-radius: 32px;
  corner-shape: squircle;
}

/* 1-4 value form, same corner order as border-radius */
.mixed { corner-shape: squircle bevel scoop round; }

/* Longhands for one corner at a time */
.one { corner-top-left-shape: squircle; }

/* The underlying function */
.tune { corner-shape: superellipse(1.4); }
```

### The shape values

| Keyword    | Meaning                                                  | `superellipse()` equivalent |
|------------|----------------------------------------------------------|-----------------------------|
| `round`    | Plain circular arc, identical to `border-radius` alone   | `superellipse(1)`           |
| `squircle` | Concave-to-convex smoothed corner, the "Apple" look      | `superellipse(2)`           |
| `bevel`    | Straight 45-degree cut                                   | `superellipse(0)`           |
| `scoop`    | Concave curve (the corner is cut inward with a curve)    | `superellipse(-1)`          |
| `notch`    | Concave straight cut                                     | `superellipse(-infinity)`   |
| `square`   | Sharp corner even though `border-radius` is set          | `superellipse(infinity)`    |

### What `superellipse()` is doing

A superellipse is `|x/a|^n + |y/b|^n = 1`. `n = 2` is an ellipse/circle; larger `n` pushes the shape toward a rounded rectangle; smaller `n` makes it pointier; `n = 1` is a diamond; `n < 1` gives concave shapes.

The CSS `superellipse(<number>)` argument is not `n` directly. The argument is a parameter that grows roughly exponentially with `n`, so that equal steps in the argument produce equal perceptual steps in the shape. `superellipse(1)` is a circle, `superellipse(2)` is `n ≈ 4` (the classic "squircle"), `superellipse(0)` is a bevel, and negative values are concave.

Because positive and negative arguments of the same magnitude are mirror images of each other, blending `corner-shape` smoothly through `round` is well-defined. This is [discussed in the Chrome implementation blog post](https://developer.chrome.com/blog/implementing-corner-shape).

### What value matches Figma's 60% smoothing?

Not any of them exactly. Figma's parameter is not a superellipse exponent -- it is a cubic-Bézier smoothing ratio that controls how far the curve "spreads" along the straight edges. `superellipse(2)` (the `squircle` keyword) is visually close and will satisfy most designers. Apple's iOS 7+ icon is often described as `n ≈ 5.2`, roughly `superellipse(2.4)` -- also close, also not identical to Figma's construction. If you need pixel-identical Figma rendering, `corner-shape` alone won't get you there.

### What composes correctly

This is the big win over any `clip-path`-based approach. `corner-shape` modifies the element's rendered path directly, so all of the following follow the shape natively:

- `background` color and image
- Painted `border` (all styles, including `double`, `dashed`, `groove`, etc.)
- `outline`
- **`box-shadow`** -- casts a shadow in the actual shape, no fake shadow needed
- `overflow: hidden`, `overflow: clip`
- `backdrop-filter`

Nothing has to be replaced. It is `border-radius` plus a shape knob.

### Known limitations and criticisms

- **Browser support is Chromium-only.** On Safari and Firefox, the corners fall back to circular arcs silently. Acceptable as progressive enhancement, not acceptable as a primary visual signature.
- **No polyfill worth shipping.** The property modifies the painted path in the browser compositor. A JS polyfill would have to re-implement rendering per element, at which point you're running a JS squircle library anyway.
- **The `squircle` keyword is not Figma's squircle.** Close, not identical. Designers comparing a Chromium render against a Figma mock will see the difference.
- **Animation is defined but not yet smooth in all cases.** Per the spec, `corner-shape` interpolates by number when both endpoints are the same keyword family, and discretely otherwise. Animating from `round` to `squircle` works; animating from `bevel` to `notch` may not (both resolve to straight cuts at different depths).
- **Per-corner tuning only through longhands.** There are `corner-top-left-shape`, `corner-top-right-shape`, `corner-bottom-right-shape`, `corner-bottom-left-shape`, and the 1-4 value shorthand. Fine for practical use, verbose for heavy per-corner smoothing work.

---

## 3. JS/SVG squircle libraries

This family includes `@lisse/*`, [`figma-squircle`](https://github.com/phamfoo/figma-squircle), [`@squircle-js/react`](https://www.npmjs.com/package/@squircle-js/react), and Houdini worklets like [`smooth-corners`](https://github.com/wopian/smooth-corners). All descend from [MartinRGB's reverse-engineering of Figma's algorithm](https://github.com/MartinRGB/Figma_Squircles_Approximation).

### How they work

Generate an SVG path `d` string from Figma's smoothing formula, then either:

- Apply it as `clip-path: path("...")` on the target element (Lisse, figma-squircle, @squircle-js).
- Use it as an SVG `<path>` inside an `<svg>` overlay for borders and shadows (Lisse's approach for effects).
- Use it as the `mask-image` from a Houdini paint worklet (`smooth-corners`, `css-houdini-squircle`). Chromium-only; effectively superseded by `corner-shape`.

Lisse's low-level API is framework-agnostic and DOM-free:

```ts
import { generatePath, generateClipPath } from "@lisse/core";

generatePath(200, 120, { radius: 24, smoothing: 0.6 });
// => "M 0 24 C 0 14.4 ... Z"

generateClipPath(200, 120, { radius: 24, smoothing: 0.6 });
// => 'path("M 0 24 C 0 14.4 ... Z")'
```

The `smoothing` parameter is the continuous Figma knob, `0` through `1`. See [[Smooth Corners]] for the full parameter treatment and [[How It Works]] for the rendering pipeline.

### What you get over `corner-shape`

- **Pixel-matched Figma rendering.** If you hand a designer a Chromium build with `corner-shape: squircle` and a build with Lisse at `smoothing: 0.6`, most will prefer the Lisse version because it matches the Figma frame they drew.
- **Cross-browser parity today.** Safari, Firefox, and Chromium render identically, because the shape is an SVG path in all three.
- **Continuous smoothing values.** `corner-shape: squircle` is a preset. `smoothing: 0.45` is a knob.
- **Per-corner smoothing *and* radius.** You can do `{ topLeft: { radius: 40, smoothing: 1 }, topRight: 10, bottomRight: 0, bottomLeft: 20 }` without writing four longhands.
- **Integrated SVG borders and shadows that follow the exact curve.** Lisse's inner/outer/middle borders, gradient borders, and multi-layer drop/inner shadows all trace the squircle path. `corner-shape` gets you the shape; you'd still need more work to get the full effect system.

### What people complain about (and what's actually true)

All of these apply to `@lisse/*` unless noted. Most apply to every library in this family.

**`box-shadow` doesn't follow `clip-path`.** True. `clip-path` clips the shadow too, so a raw `clip-path: path(...)` element has no shadow. Lisse works around this by rendering shadows as a sibling SVG with `feGaussianBlur` on the same path, sitting behind the element in its own stacking context. That works but it is a real cost: extra DOM nodes, extra SVG filter.

**Painted CSS `border` gets clipped to nothing.** True. The library re-implements the border as an SVG stroke on the path. Per-side border widths and colors cannot be expressed on a single continuous path, and `border-image` isn't parseable from `getComputedStyle`. See [[Limitations]].

**Needs a `ResizeObserver`.** True. The path is size-dependent. Lisse uses a shared observer with `rAF` batching to keep this cheap (one callback per frame for all observed elements).

**No SSR of the exact path without width/height.** True. Lisse exposes `@lisse/core/path` for use when you know the dimensions ahead of time; otherwise the path is generated on mount. See [[SSR Support]].

**`border-radius` transitions don't animate.** True, because the path is regenerated per frame rather than interpolated by CSS. If you need animated radii, either use `border-radius` alone or drive the radius through framework state.

**`outline` and `:focus-visible` ring still follow the rectangle.** True in most browsers. Either stroke a focus ring on the SVG path, or accept the rectangular outline for focus only.

**Wrapper `<div>` from the React/Vue component can break flex/grid.** True. Skip the component and use the hook/composable/action directly (see [[Which API Should I Use]]) if this matters.

**Bundle cost.** Lisse's `@lisse/core` is ~5-6 kB gzipped; the framework packages are thin wrappers. `@squircle-js/react` is ~2 kB. `figma-squircle` with its runtime is similar. Not free, not heavy.

**Clip-path can't be the shape for shadows and it can't be the shape for painted borders.** True, by design. `corner-shape` fixes this by moving the shape into layout; JS libraries can't.

### Where these libraries still win

- You need Safari and Firefox users to see the same corner as Chromium users, today. That is not going to change this year, and may not in 2026 either.
- You need to match a Figma spec exactly, not a keyword approximation.
- You need features beyond the shape itself -- gradient borders that trace the squircle, multi-layer shadows that spread correctly, borders with `groove`/`ridge` styles.

---

## Comparison table

| Concern                                      | `border-radius` | `corner-shape`           | JS/SVG (Lisse, etc.) |
|----------------------------------------------|-----------------|--------------------------|----------------------|
| Browser support, April 2026                  | Everywhere      | Chromium 139+            | Everywhere with JS   |
| JS required                                  | No              | No                       | Yes                  |
| Figma-exact rendering                        | No              | Close, not identical     | Yes                  |
| Continuous smoothing knob                    | N/A             | Via `superellipse()`     | Yes, 0 to 1          |
| `box-shadow` follows shape                   | Yes             | Yes                      | Only with library shadow system |
| `overflow: hidden` clips to shape            | Yes             | Yes                      | No (clip-path only clips direct children) |
| Painted border follows shape                 | Yes             | Yes                      | No (library stroke instead) |
| CSS transition of radius                     | Smooth          | Smooth within shape      | Per-frame regen      |
| Works without DOM (SSR)                      | Yes             | Yes                      | Needs width/height   |
| Bundle cost                                  | 0               | 0                        | 2-6 kB               |
| Extra DOM nodes per element                  | 0               | 0                        | 1-2 SVGs + wrapper if used |

---

## When to pick which

- **Small radii, universal support, zero cost.** Use `border-radius`. Don't reach for anything else just because the library exists. `50% / 50%`, `border-radius: 9999px`, and the `X / Y` syntax handle a large share of cases.

- **Greenfield Chromium-first project, or progressive enhancement.** Use `corner-shape` on top of `border-radius`. Non-Chromium users see circular arcs; Chromium users see squircles. This is the long-term right answer and the migration path for most projects.

- **Design-system parity with Figma, or uniform rendering across Safari/Firefox/Chrome today, or you need the border/shadow effects to trace the exact shape.** Use a JS library. Lisse is built for this; `figma-squircle` and `@squircle-js/react` cover the shape-only case more cheaply. Accept the bundle, the extra DOM, and the transition caveats.

- **Houdini paint worklets.** Skip. Only Chromium ever shipped Paint API, and `corner-shape` now covers the same ground natively in the same browsers.

Projects with long lifespans should plan to swap from JS squircles to `corner-shape` once Safari and Firefox ship. The APIs are compatible enough that the migration is a CSS change and a dependency removal, not a redesign.

---

## Sources

- [CSS Borders and Box Decorations Module Level 4](https://drafts.csswg.org/css-borders-4/) (W3C Working Draft)
- [MDN: corner-shape](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/corner-shape)
- [MDN: superellipse()](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/superellipse)
- [Chrome Platform Status: Corner shaping](https://chromestatus.com/feature/5357329815699456)
- [Blink Intent to Ship: CSS Corner shaping](https://groups.google.com/a/chromium.org/g/blink-dev/c/OoX4xjqSPt4)
- [Chrome for Developers: The corner cases of implementing CSS corner-shape in Blink](https://developer.chrome.com/blog/implementing-corner-shape)
- [Mozilla standards-positions #823](https://github.com/mozilla/standards-positions/issues/823)
- [csswg-drafts#10653: corner-smoothing option for border-radius](https://github.com/w3c/csswg-drafts/issues/10653)
- [web-platform-tests/interop#1048: CSS corner-shape](https://github.com/web-platform-tests/interop/issues/1048)
- [Daniel Furse -- Desperately seeking squircles](https://www.figma.com/blog/desperately-seeking-squircles/) (Figma, 2018)
- [Arun Venkatesan -- The secret formula for Apple's rounded corners](https://arun.is/blog/apple-rounded-corners/)
- [MartinRGB/Figma_Squircles_Approximation](https://github.com/MartinRGB/Figma_Squircles_Approximation)
- [phamfoo/figma-squircle](https://github.com/phamfoo/figma-squircle)
- [Superellipse -- Wikipedia](https://en.wikipedia.org/wiki/Superellipse)
