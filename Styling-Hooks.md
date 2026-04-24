# Styling hooks

Lisse sets two data attributes on every element it manages, across all framework bindings.

## `data-slot="smooth-corners"`

The managed element always carries `data-slot="smooth-corners"`. Use this to target Lisse-managed elements in CSS without knowing their tag name or class.

## `data-state`

The managed element's `data-state` starts as `"pending"` and flips to `"ready"` after the first successful clip-path application. This lets consumers mask the first-paint flicker of unclipped corners via CSS alone, with no JavaScript.

```css
[data-slot="smooth-corners"][data-state="pending"] { opacity: 0; }
[data-slot="smooth-corners"][data-state="ready"]   { opacity: 1; transition: opacity 100ms; }
```

On unmount, both attributes are removed.

## When the state flips

`data-state` becomes `"ready"` the first time the element has a non-zero bounding rectangle and `clip-path` has been applied. In practice this is within one animation frame of the element being mounted, because the shared `ResizeObserver` dispatches an initial callback on first observe.

If the element is `display: none` or has zero size at mount, `data-state` stays `"pending"` until the element resolves to a non-zero size. The flip happens on the first resize event that yields real dimensions.

## See also

- [[How It Works]] -- rendering pipeline, the `ResizeObserver` batching pattern
- [[SSR Support]] -- the `data-state="pending"` case during server rendering and hydration
