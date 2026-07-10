# Performance

This page describes what costs what, gives concrete numbers from the benchmark harness, and recommends patterns for workloads above ~50 live instances. Numbers come from `benchmarks/use-smooth-corners.bench.ts` in the main repo; rerun the suite on your own machine with `pnpm bench` for figures that match your hardware.

## Cost model

Lisse's hot paths are concentrated in four operations:

- **Path generation.** `generateClipPath(width, height, options)` in `@lisse/core` builds the SVG path for a single corner configuration. Pure JS; independent of instance count.
- **Resize observation.** All instances share a single `ResizeObserver` inside `@lisse/core/observe-resize.ts`. Callbacks are batched per frame with `requestAnimationFrame`, so a thousand elements resizing simultaneously translates to one rAF tick that dispatches one sync per element sequentially.
- **Effects overlay.** When `autoEffects` is on or an explicit border/shadow prop is present, each instance gets its own SVG overlay (`createSvgEffects`) and drop-shadow filter (`createDropShadow`). These overlays live on the wrapper element and are ref-counted via `acquirePosition` so nested Lisse instances share a positioned ancestor where possible.
- **Auto-extraction.** When `autoEffects` is on, `extractAndStripEffects` reads `getComputedStyle` once at mount and strips `border` / `box-shadow` from the inline style. This is a fixed one-time cost per mount; subsequent resizes do not re-extract.

The dominant driver of cost is whether effects are drawn. An instance without any border or shadow runs only path generation and the clip-path apply. Once effects are involved, an SVG overlay is created, subsequent resizes must resync the overlay, and teardown has to release positioning and destroy handles.

`autoEffects={false}` paired with no explicit effects is the cheapest configuration: no extraction, no overlay, no wrapper.

## Measured numbers (JS only)

**Environment:** Node v26.4.0 on macOS (Darwin 25.5.0). Happy-dom environment, no paint. Benchmark date: 2026-07-09. All cases sampled below ±2.6% rme.

The tables below give the mean wall-clock time per operation across four effect configurations. Columns:

- `auto eff=none`: `autoEffects` on, no explicit effect props.
- `auto eff=border`: `autoEffects` on, with an `innerBorder` prop.
- `manual eff=none`: `autoEffects={false}`, no effect props.
- `manual eff=border`: `autoEffects={false}`, with an `innerBorder` prop.

These are **JS costs only**: path generation, React commits, SVG overlay syncs. They do not include browser paint, compositing, or GPU work. Treat them as relative comparisons ("effects cost ~5x the bare path") rather than frame budgets.

### Mount: initial render + first sync

| n | auto eff=none | auto eff=border | manual eff=none | manual eff=border |
|---|---|---|---|---|
| **1** | 0.0741 ms | 0.234 ms | 0.0644 ms | 0.218 ms |
| **10** | 0.593 ms | 2.50 ms | 0.400 ms | 2.33 ms |
| **50** | 3.37 ms | 23.8 ms | 2.11 ms | 22.9 ms |
| **100** | 8.51 ms | 72.0 ms | 4.84 ms | 71.7 ms |

### Resize: single ResizeObserver callback tick

| n | auto eff=none | auto eff=border | manual eff=none | manual eff=border |
|---|---|---|---|---|
| **1** | 0.0003 ms | 0.0004 ms | 0.0003 ms | 0.0004 ms |
| **10** | 0.0024 ms | 0.0029 ms | 0.0024 ms | 0.0029 ms |
| **50** | 0.0136 ms | 0.0154 ms | 0.0129 ms | 0.0159 ms |
| **100** | 0.0277 ms | 0.0351 ms | 0.0247 ms | 0.0354 ms |

### Update: one `corners.radius` prop change

| n | auto eff=none | auto eff=border | manual eff=none | manual eff=border |
|---|---|---|---|---|
| **1** | 0.0127 ms | 0.0128 ms | 0.0104 ms | 0.0127 ms |
| **10** | 0.0832 ms | 0.0860 ms | 0.0672 ms | 0.0849 ms |
| **50** | 0.397 ms | 0.411 ms | 0.316 ms | 0.407 ms |
| **100** | 0.816 ms | 0.814 ms | 0.616 ms | 0.818 ms |

### Core `generatePath`

Path generation on its own, from `core.bench.ts`. Single calls unless noted; per-corner curve builds are memoised, so the sweep uses distinct dimensions to defeat that cache.

| case | mean |
|---|---|
| single-corner squircle (200×100, r=24, s=0.6) | 0.0020 ms |
| capsule (300×100, r=50, s=0.6) | 0.0028 ms |
| blend band (300×130, r=50, s=0.6) | 0.0041 ms |
| resize sweep (61 cache-defeating calls) | 0.176 ms |

A single path regeneration costs microseconds. The capsule and blend regimes are a hair more than a plain squircle corner, so regenerating the path every frame during a resize animation is negligible — the 61-call sweep at 0.176 ms is roughly 0.02% of one 16.7 ms frame.

## Reading the numbers

- **Effects dominate.** Adding an `innerBorder` takes a bare `auto eff=none` mount at 100 instances from 8.5 ms to 72 ms, roughly 8.5x. The multiple grows with instance count — about 3x at a single instance, rising past 8x by 100 — because the per-instance overlay cost stacks up. If you do not need a shadow or border at a given breakpoint, disable them.
- **`autoEffects={false}` is free.** At every instance count, `manual eff=none` is the cheapest mount path because there is no `extractAndStripEffects` call. For elements you know have no CSS `border` or `box-shadow` to extract, pass `autoEffects={false}` explicitly.
- **Resize is nearly free.** A single ResizeObserver tick stays well under 0.04 ms even at 100 instances with effects, and effects barely move the number. Window-resize work on Lisse is not where a busy page spends its frame budget.
- **Updates are cheap and effect-agnostic.** A `corners.radius` change at 100 instances costs about 0.82 ms whether or not effects are present, because the SVG overlay is recycled rather than recreated. It's an order of magnitude under the mount cost.
- **On cross-date drift.** These numbers are markedly faster than the April 2026 run — resize especially — and the border-mount cases have converged with their manual counterparts. The adapter's code change since then was type-only, so treat the shifts as machine and Node (v25 → v26) drift rather than an optimisation in Lisse.

## Rules of thumb

- **Above ~50 live instances, virtualise.** Use react-window / vue-virtual-scroller / svelte-virtual-list. Only the visible rows need clip-paths; the rest can wait.
- **Above ~50 live instances with effects, watch the mount.** Mount, not resize, is where effects get expensive: 100 instances with an `innerBorder` cost ~72 ms to mount, against ~8.5 ms without. Options: (a) disable effects on all but the top few rows; (b) pre-compute the path once and apply the same `clip-path` value to siblings; (c) use `@lisse/core`'s `generateClipPath` directly to bypass the overlay pipeline.
- **`autoEffects={false}` where CSS doesn't carry border or shadow.** Saves one `getComputedStyle` + strip cycle per mount. Measurable in cold-mount benchmarks at any count.
- **Keep the `corners` prop referentially stable.** The hook JSON-stringifies it to skip unnecessary re-syncs, so identity churn only pays the stringify cost, but object re-creation per render still triggers a stringify at every parent render. Memoise at the call site for very hot paths.
- **Resize storms are rare.** In practice, browser resize fires at most once per frame (the shared observer collapses bursts via rAF). The 100-instance numbers are worst-case; typical UX is much lighter.

## Re-running

From the repo root:

```
pnpm bench
```

The suite runs in a few minutes on a modern laptop. Captured output lives in `benchmarks/README.md` alongside the source.
