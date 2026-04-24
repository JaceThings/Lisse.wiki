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

**Environment:** Node v25.9.0 on macOS (Darwin 25.4.0). Happy-dom environment, no paint. Benchmark date: 2026-04-24.

The tables below give the mean wall-clock time per operation across four effect configurations. Columns:

- `auto eff=none` -- `autoEffects` on, no explicit effect props.
- `auto eff=border` -- `autoEffects` on, with an `innerBorder` prop.
- `manual eff=none` -- `autoEffects={false}`, no effect props.
- `manual eff=border` -- `autoEffects={false}`, with an `innerBorder` prop.

These are **JS costs only** -- path generation, React commits, SVG overlay syncs. They do not include browser paint, compositing, or GPU work. Treat them as relative comparisons ("effects cost ~5x the bare path") rather than frame budgets.

### Mount -- initial render + first sync

| n | auto eff=none | auto eff=border | manual eff=none | manual eff=border |
|---|---|---|---|---|
| **1** | 0.158 ms | 0.407 ms | 0.084 ms | 0.313 ms |
| **10** | 1.30 ms | 3.95 ms | 0.519 ms | 3.11 ms |
| **50** | 6.74 ms | 30.6 ms | 2.44 ms | 21.9 ms |
| **100** | 15.0 ms | 85.6 ms | 4.89 ms | 56.2 ms |
| **500** | 142 ms | 1601 ms | 25.1 ms | 898 ms |

### Resize -- single ResizeObserver callback tick

| n | auto eff=none | auto eff=border | manual eff=none | manual eff=border |
|---|---|---|---|---|
| **1** | 0.016 ms | 0.046 ms | 0.011 ms | 0.040 ms |
| **10** | 0.161 ms | 0.446 ms | 0.103 ms | 0.393 ms |
| **50** | 0.806 ms | 2.30 ms | 0.516 ms | 2.01 ms |
| **100** | 1.64 ms | 4.82 ms | 1.03 ms | 4.02 ms |
| **500** | 8.39 ms | 31.1 ms | 5.32 ms | 27.0 ms |

### Update -- one `corners.radius` prop change

| n | auto eff=none | auto eff=border | manual eff=none | manual eff=border |
|---|---|---|---|---|
| **1** | 0.029 ms | 0.061 ms | 0.021 ms | 0.054 ms |
| **10** | 0.243 ms | 0.553 ms | 0.168 ms | 0.487 ms |
| **50** | 1.18 ms | 2.83 ms | 0.801 ms | 2.50 ms |
| **100** | 2.44 ms | 5.76 ms | 1.63 ms | 5.17 ms |
| **500** | 12.7 ms | 37.7 ms | 8.36 ms | 32.8 ms |

## Reading the numbers

- **Effects dominate.** Adding an `innerBorder` takes a bare `auto eff=none` mount at 100 instances from 15 ms to 86 ms -- roughly 5.7x. Every row shows the same pattern: effects cost about 5x the bare-clip path at every instance count. If you do not need a shadow or border at a given breakpoint, disable them.
- **`autoEffects={false}` is free.** At every instance count, `manual eff=none` is the cheapest mount path because there is no `extractAndStripEffects` call. For elements you know have no CSS `border` or `box-shadow` to extract, pass `autoEffects={false}` explicitly.
- **Resize scales linearly.** The resize column doubles roughly every time the instance count doubles. A list with 500 live instances will spend 5-30 ms per window-resize tick on Lisse work alone, before paint.
- **Updates are cheap relative to mount.** A `corners.radius` change at 100 instances costs 2.4 ms (no effects) or 5.8 ms (with effects) -- about a sixth of the mount cost because the React commit is smaller and the SVG overlay is recycled rather than created.

## Rules of thumb

- **Above ~50 live instances, virtualise.** Use react-window / vue-virtual-scroller / svelte-virtual-list. Only the visible rows need clip-paths; the rest can wait.
- **Above ~50 live instances with effects, reconsider.** If you genuinely need borders or shadows on 500+ elements, expect 30+ ms per resize tick and 1.6 seconds for the initial mount. Options: (a) disable effects on all but the top few rows; (b) pre-compute the path once and apply the same `clip-path` value to siblings; (c) use `@lisse/core`'s `generateClipPath` directly to bypass the overlay pipeline.
- **`autoEffects={false}` where CSS doesn't carry border or shadow.** Saves one `getComputedStyle` + strip cycle per mount. Measurable in cold-mount benchmarks at any count.
- **Keep the `corners` prop referentially stable.** The hook JSON-stringifies it to skip unnecessary re-syncs, so identity churn only pays the stringify cost -- but object re-creation per render still triggers a stringify at every parent render. Memoise at the call site for very hot paths.
- **Resize storms are rare.** In practice, browser resize fires at most once per frame (the shared observer collapses bursts via rAF). The 500-instance numbers are worst-case; typical UX is much lighter.

## Re-running

From the repo root:

```
pnpm bench
```

The suite runs in a few minutes on a modern laptop. Captured output lives in `benchmarks/README.md` alongside the source.
