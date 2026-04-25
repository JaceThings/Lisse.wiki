# Animation Performance

This page explains why animating many smooth-cornered elements drops frames on Safari and the View Transitions pattern that works around it. For the JavaScript-only benchmark numbers from `pnpm bench`, see [[Performance]].

On Chromium and Firefox the cost stays low. On Safari, the cost becomes visible once a handful of cards animate together with both a smooth-corners clip-path and a drop shadow. The problem isn't Lisse's JavaScript; it's how WebKit's compositor handles non-rectangular clips and SVG filter regions.

---

## Why Safari handles this differently

Three architectural facts in WebKit combine into the bottleneck.

1. **Non-rectangular `clip-path` allocates a `CAShapeLayer` mask.** WebKit implements `clip-path: inset()` with uniform corners via `setMasksToBounds` and `setCornerRadius`, a Core Animation fast path that costs essentially nothing. `clip-path: path()`, the property Lisse sets on every smooth-cornered element, can't take that fast path. Each clipped element gets its own shape-mask layer ([WebKit GraphicsLayerCA.cpp](https://github.com/WebKit/WebKit/blob/main/Source/WebCore/platform/graphics/ca/GraphicsLayerCA.cpp)).

2. **SVG filter regions re-rasterise on invalidation.** `<feGaussianBlur>`, the primitive Lisse uses for drop shadows, is GPU-accelerated on Apple platforms via CoreImage ([FEGaussianBlur.cpp](https://github.com/WebKit/WebKit/blob/main/Source/WebCore/platform/graphics/filters/FEGaussianBlur.cpp), `createAcceleratedApplier`). But the surrounding pipeline re-paints the filter region into an offscreen image buffer whenever invalidation fires. The Layer-Based SVG Engine (LBSE) addresses this and isn't enabled by default in shipping Safari as of 26.4 ([LBSE status update](https://wpewebkit.org/blog/status-of-lbse-in-webkit.html)). [WebKit bug 283156](https://bugs.webkit.org/show_bug.cgi?id=283156), filed November 2024, tracks the issue. Status as of April 2026: NEW, no patches.

3. **There's no in-tree perf test for `clip-path` shapes.** [WebKit bug 96876](https://bugs.webkit.org/show_bug.cgi?id=96876) has been open since 2012. The corner is genuinely unguarded against regression.

For one or two cards, the cost is invisible. For twenty cards animating together via a 600 ms transform-and-opacity transition, the per-frame work piles up enough to drop frames on desktop Safari.

Chromium and Firefox handle the same workload differently. Blink runs transform and opacity on the compositor thread and increasingly moves clip-path interpolation off the main thread ([Chrome blog: hardware-accelerated animations](https://developer.chrome.com/blog/hardware-accelerated-animations)). Firefox's WebRender rasterises the clip shape into a texture once and re-samples it on the GPU per frame ([Firefox rendering overview](https://firefox-source-docs.mozilla.org/gfx/RenderingOverview.html)). WebKit re-runs the mask geometry update more eagerly than either ([RenderLayerBacking.cpp](https://github.com/WebKit/WebKit/blob/main/Source/WebCore/rendering/RenderLayerBacking.cpp), `updateMaskingLayerGeometry`).

This isn't a Lisse-specific bug. Any library or app using `clip-path: path()` plus an SVG drop shadow on a moving element pays the same cost. It also isn't a "Safari is bad" story. WebKit made specific architectural choices around Core Animation, and the Layer-Based SVG Engine is the in-flight rewrite that addresses them.

---

## Recommended pattern: View Transitions

Safari 18.0 ([September 2024](https://webkit.org/blog/15443/news-from-wwdc24-webkit-in-safari-18-beta/)) shipped the **same-document View Transitions API**. Safari 18.2 ([December 2024](https://webkit.org/blog/16301/webkit-features-in-safari-18-2/)) shipped the **cross-document** version. For route changes, View Transitions snapshot the old and new states as raster bitmaps and animate the bitmaps. The browser pays the per-frame `clip-path` and filter cost once during snapshot, not every frame of the transition.

For a `framer-motion` `AnimatePresence` route that drops frames on Safari, the migration looks like this:

```tsx
// Before -- per-frame transform on every clipped card
<AnimatePresence mode="wait">
  <motion.div key={route} initial={...} animate={...} exit={...}>
    <SmoothCorners corners={{ radius: 24 }} shadow={shadow}>
      ...
    </SmoothCorners>
  </motion.div>
</AnimatePresence>

// After -- single snapshot, browser-driven transition
function navigate(nextRoute: string): void {
  if (!document.startViewTransition) {
    setRoute(nextRoute); // graceful fallback for older browsers
    return;
  }
  document.startViewTransition(() => setRoute(nextRoute));
}
```

```css
::view-transition-old(root) {
  animation: 600ms ease-out fade-out;
}
::view-transition-new(root) {
  animation: 600ms ease-in fade-in;
}
```

Why this works: View Transitions converts a thousand frame-paints into two snapshot-paints plus N composited frames. The squircle and shadow render once into a bitmap; the compositor handles the rest at hardware speed.

Why it isn't a free upgrade: View Transitions don't interpolate text content during the animation, so per-element entrance and exit choreography for individual cards needs `view-transition-name` declarations. The `startViewTransition` callback must complete synchronously with the state changes that produce the new DOM, which can require restructuring how data is fetched. See the [Chrome team's View Transitions guide](https://developer.chrome.com/docs/web-platform/view-transitions) for the migration playbook.

---

## Smaller mitigations

If View Transitions isn't an option (in-place card animations that aren't tied to a route change, or older browsers in your support matrix), three smaller patterns help.

- **Promote with `will-change: transform`** on the smooth-corners element. Pre-promotes the layer so the animation start doesn't hitch on layer creation. Cheap; doesn't help if the clip path itself changes per frame ([Motion: animation performance guide](https://motion.dev/docs/performance)).
- **Detach during animation.** Drop the `corners` prop to `null` while the parent has `data-animating="true"`, restore it on `transitionend`. The element falls back to its CSS `border-radius`. The squircle silhouette pops between rounded and squircle for the duration of the transition, usually unnoticeable inside a 600 ms cross-fade.
- **Pre-render the shadow.** Snapshot the SVG drop-shadow into a `<canvas>` and use that canvas as a `background-image` during the animation. Restore the live SVG filter on `transitionend`. The most invasive of the smaller mitigations, also the most reliable. Production reports for sites with many filtered elements consistently call this out as the largest single win on iOS Safari ([CSS-Tricks: drop-shadow vs. box-shadow](https://css-tricks.com/breaking-css-box-shadow-vs-drop-shadow/)).

Patterns that don't help on Safari, save the effort:

- `will-change: filter` defeats raster caching.
- `mask-image: url(svg)` routes through the same masking layer plus extra paint cost.
- `corner-shape: superellipse()` is Chrome-only as of April 2026 with no Safari shipping commitment ([Chrome Platform Status](https://chromestatus.com/feature/5357329815699456), [MDN: corner-shape](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/corner-shape)).

---

## Comparison across engines

| Engine | `clip-path: path()` cost during animation | `<feGaussianBlur>` cost during animation |
|---|---|---|
| Chromium / Edge | Composited; transform stays on the compositor thread | Re-rasterised on filter source change; less aggressive than WebKit |
| Firefox | Rasterised once into a texture, sampled on GPU per frame | Same approach via WebRender |
| Safari (WebKit) | `CAShapeLayer` mask per element; main-thread geometry update on style invalidation | Re-rasterises filter region into ImageBuffer on invalidation; LBSE fix not yet default |

The comparison is informational only. Lisse renders pixel-equivalent shapes in every engine; only the per-frame cost during animation differs.

---

See [[Performance]] for the JavaScript-only benchmark numbers from `pnpm bench`. See [[Limitations]] for the broader list of trade-offs. See [[Corner-Shapes-Comparison]] for how Lisse compares to `border-radius` and `corner-shape: superellipse()` across browsers.
