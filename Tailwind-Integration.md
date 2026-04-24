# Tailwind Integration

Lisse works with Tailwind out of the box. Utility classes for colour, typography, spacing, shadows, borders, and dark mode behave as you would expect -- with a couple of caveats around `rounded-*` and `overflow-hidden`, and one quiet superpower: `shadow-*` and `border-*` are lifted into SVG so they follow the smooth corners rather than the rectangular box.

## How classes flow through

`<SmoothCorners>` forwards `className` (React) and `class` (Vue) onto the inner clipped element -- not onto the wrapper div that Lisse injects when it needs to anchor the SVG effects layer. In React this has always been the case. In Vue, it was fixed in v0.2.0 by setting `inheritAttrs: false` and forwarding `attrs` onto the inner element explicitly, so your classes land where the clip-path is applied.

```tsx
<SmoothCorners className="bg-white p-6 shadow-md" corners={{ radius: 20 }}>
  <p>Content</p>
</SmoothCorners>
```

The wrapper is purely positional (`position: relative`) and receives no consumer styling. With `asChild`, the component merges its internal ref and props onto the single child element per Slot rules, so child classes win over defaults:

```tsx
<SmoothCorners asChild corners={{ radius: 12 }}>
  <button className="bg-neutral-900 text-white px-5 py-2.5">Save</button>
</SmoothCorners>
```

Svelte has no equivalent `asChild` because the `smoothCorners` action attaches directly to whichever element you place `use:smoothCorners` on.

## Which Tailwind utilities to avoid

`rounded-*` becomes redundant the moment a clip-path is in play. Lisse handles corner geometry via `clip-path: path(...)`, which masks the element to an exact superellipse regardless of what `border-radius` says. If you leave `rounded-xl` on a `<SmoothCorners>` element you get both a CSS border-radius and a clip-path. The border-radius is invisible because it sits inside the clip region, so the result is harmless but wasteful -- drop the utility to keep your markup honest.

`overflow-hidden` is similarly redundant on the clipped element. `clip-path` already masks child overflow for you. Keeping `overflow-hidden` is not incorrect; it just adds no visual behaviour. Remove it unless you have a reason to keep it (for example, a parent wrapper that still needs to clip something above the `<SmoothCorners>` element).

## Which ones Lisse auto-converts

By default (`autoEffects: true`), Lisse reads the computed style of the clipped element and extracts two properties:

- `box-shadow` -- parsed into outer and inset shadow configs, stripped from inline styles, and re-rendered as an SVG `feDropShadow` filter on a path that follows the smooth corners.
- `border` -- parsed into width, colour, opacity, and style (solid, dashed, dotted, double, groove, ridge), stripped, and redrawn as an SVG stroke on the same path.

Any Tailwind utility that produces `box-shadow` or `border-*` CSS flows through without extra configuration. `shadow-sm`, `shadow`, `shadow-md`, `shadow-lg`, `shadow-xl`, `shadow-2xl`, and `shadow-inner` all work. Stacked shadows including inset/outer mixes are preserved in CSS order. Colour modifiers like `shadow-red-500/30` work because Tailwind compiles them to standard `rgba()` values.

`border-2 border-neutral-200` produces a 2px solid border. Lisse reads it, strips the CSS border, compensates padding on content-box elements so nothing jumps, and paints an SVG stroke that hugs the smooth corners. `border-dashed`, `border-dotted`, and `border-double` are all recognised.

To opt out for a single component, pass `autoEffects={false}`; the CSS `border` and `box-shadow` then stay as-is and will be clipped along with the content.

## Worked example

```tsx
<SmoothCorners
  className="bg-white dark:bg-neutral-900 p-6 shadow-lg"
  corners={{ radius: 20, smoothing: 0.7 }}
>
  <h3 className="font-semibold">Settings</h3>
  <p className="text-neutral-500">Manage your account preferences.</p>
</SmoothCorners>
```

At runtime, Lisse:

1. Renders a wrapper div with `position: relative` (because `autoEffects` defaults to `true`).
2. Renders the inner div with all your classes: `bg-white dark:bg-neutral-900 p-6 shadow-lg`.
3. Measures the inner div and applies a `clip-path: path(...)` matching a 20px superellipse with smoothing 0.7.
4. Reads `getComputedStyle`, pulls out `box-shadow` (from `shadow-lg`), and strips it.
5. Mounts an SVG overlay inside the wrapper that renders a drop shadow on a path matching the clipped shape.
6. Subscribes to a shared `ResizeObserver` so clip-path and shadow stay in sync.

The card ends up with the exact Tailwind shadow token you specified, but wrapping the smooth corners rather than the rectangular bounding box. Adding `border border-neutral-200` triggers the same handoff for the border.

## Gotchas

Tailwind's `group-*` and `peer-*` variants work normally. They rely on CSS selector matching, not on geometry, so hover, focus, and data-attribute states pass through. Lisse sets `data-slot="smooth-corners"` and `data-state="ready"` on the inner element, which you can target with `data-[state=ready]:opacity-100` to fade in once the clip-path is ready.

Arbitrary values like `shadow-[0_4px_12px_rgba(0,0,0,0.1)]` work because Tailwind emits them as standard `box-shadow` CSS, which Lisse's parser reads the same way as token-based classes.

To disable the SVG effects pipeline entirely -- for example to keep raw CSS shadows inside a complex clipped region -- pass `autoEffects={false}`. In most designs the SVG handoff is what you want.
