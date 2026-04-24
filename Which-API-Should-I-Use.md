# Which API Should I Use?

Each framework package offers at least one way to apply smooth corners. This guide helps you pick the right one.

---

## React: `SmoothCorners` component vs `useSmoothCorners` hook

### `SmoothCorners` component

The component is the simplest way to use smooth corners in React. It always renders a wrapper `<div>` with `position: relative` around your content element.

```tsx
import { SmoothCorners } from '@lisse/react';

<SmoothCorners corners={{ radius: 20 }} as="section" className="card">
  <p>Content</p>
</SmoothCorners>
```

**How it works:** The component creates an internal ref on the content element and a `wrapperRef` on the outer div. The wrapper provides the positioning context for SVG effect overlays (borders, shadows). The `as` prop (default `"div"`) controls the inner element's tag. `asChild` is also available on the component for merging props onto a single child element instead of rendering a wrapper.

**Good for:** Most use cases. Quick to set up, effects work out of the box, and the wrapper div handles positioning automatically.

**Trade-off:** You always get a wrapper `<div>` in the DOM, which may affect your layout if you need precise control over element nesting (e.g., flex/grid children, table rows).

### `useSmoothCorners` hook

The hook gives you full control over the DOM structure. You provide your own element ref and, optionally, a wrapper ref for effects.

```tsx
import { useRef } from 'react';
import { useSmoothCorners } from '@lisse/react';

function Card() {
  const ref = useRef<HTMLDivElement>(null);
  const wrapperRef = useRef<HTMLDivElement>(null);

  useSmoothCorners(ref, { radius: 20 }, {
    wrapperRef,
    effects: {
      innerBorder: { width: 1, color: '#fff', opacity: 0.3 },
    },
  });

  return (
    <div ref={wrapperRef} style={{ position: 'relative' }}>
      <div ref={ref}>Content</div>
    </div>
  );
}
```

**Good for:** When you cannot tolerate an extra wrapper div, need the smooth-cornered element to be a direct flex/grid child, or want to attach the effect SVG to a different ancestor.

**Trade-off:** More boilerplate. You must manage refs and ensure the wrapper has `position: relative` yourself.

---

## Vue: `SmoothCorners` component vs `useSmoothCorners` composable

### `SmoothCorners` component

The Vue component conditionally renders a wrapper `<div>`. The wrapper is added only when effects are active (explicit effect props or `autoEffects`, which defaults to `true`). When effects are disabled and `autoEffects` is false, the component renders just the inner element with no wrapper.

```vue
<script setup>
import { SmoothCorners } from '@lisse/vue';
</script>

<template>
  <SmoothCorners :corners="{ radius: 20, smoothing: 0.6 }">
    Content
  </SmoothCorners>
</template>
```

The `as` prop (default `"div"`) controls the inner element's tag. `as-child` is also available on the component for merging props onto a single default-slot child.

**Good for:** Declarative template usage. The conditional wrapper keeps the DOM minimal when effects are not needed.

### `useSmoothCorners` composable

The composable works with Vue template refs. No wrapper is created; you bring your own DOM structure.

```vue
<script setup>
import { ref } from 'vue';
import { useSmoothCorners } from '@lisse/vue';

const el = ref(null);
useSmoothCorners(el, { radius: 20, smoothing: 0.6 });
</script>

<template>
  <div ref="el">Content</div>
</template>
```

For effects, pass a wrapper ref and effects config:

```vue
<script setup>
import { ref, computed } from 'vue';
import { useSmoothCorners } from '@lisse/vue';

const el = ref(null);
const wrapper = ref(null);

useSmoothCorners(el, { radius: 20 }, {
  wrapper,
  effects: computed(() => ({
    outerBorder: { width: 2, color: '#000', opacity: 1 },
  })),
});
</script>

<template>
  <div ref="wrapper" style="position: relative">
    <div ref="el">Content</div>
  </div>
</template>
```

The composable is fully reactive: options and effects can be `Ref` or `computed` values and will update automatically.

**Good for:** Full layout control, integrating into existing component structures, or when you need reactive effect configs.

---

## Svelte: `smoothCorners` action

Svelte provides only an **action** -- there is no component wrapper. This is a deliberate design choice: Svelte actions are the idiomatic way to attach DOM behaviour to existing elements. They introduce no wrapper div and no extra component overhead.

### Basic usage

```svelte
<script>
  import { smoothCorners } from '@lisse/svelte';
</script>

<div use:smoothCorners={{ corners: { radius: 20, smoothing: 0.6 } }}>
  Content
</div>
```

### With effects

For effects, pass the expanded config form with `corners` and `effects`. The action attaches the SVG overlay to the element's parent, which must have `position: relative`.

```svelte
<div style="position: relative">
  <div use:smoothCorners={{
    corners: { radius: 20 },
    effects: {
      innerBorder: { width: 2, color: '#ffffff', opacity: 0.5 },
    },
  }}>
    Content
  </div>
</div>
```

### Reactive updates

The action's `update` method is called automatically when the parameter object changes:

```svelte
<script>
  import { smoothCorners } from '@lisse/svelte';
  let radius = 20;
</script>

<input type="range" bind:value={radius} min="0" max="60" />
<div use:smoothCorners={{ corners: { radius, smoothing: 0.6 } }}>
  Content
</div>
```

### Auto-effects

Like the other frameworks, `autoEffects` defaults to `true`. CSS `border` and `box-shadow` properties are automatically extracted from the element, stripped from inline styles, and rendered as SVG equivalents that follow the squircle path. Pass `autoEffects: false` to disable this:

```svelte
<div use:smoothCorners={{
  corners: { radius: 20 },
  autoEffects: false,
}}>
  Content
</div>
```

---

## Comparison table

| Feature | React Component | React Hook | Vue Component | Vue Composable | Svelte Action |
|---|---|---|---|---|---|
| **Wrapper div** | Always | You provide it | Only when effects active | You provide it | None |
| **Layout impact** | Extra div in tree | None | Conditional div | None | None |
| **Ease of use** | Easiest | Moderate | Easy | Moderate | Easy |
| **Effect support** | Built-in | Manual wrapperRef | Built-in | Manual wrapper ref | Via parent element |
| **Auto-effects** | Yes (default) | Yes (default) | Yes (default) | Yes (default) | Yes (default) |
| **Dynamic updates** | Re-render | Re-render | Reactive props | Reactive refs | Action `update` |
| **Ref forwarding** | `forwardRef` | N/A (you own ref) | Template ref | Template ref | N/A |
| **Custom element tag** | `as` prop | You control it | `as` prop | You control it | You control it |

### When to use which

- **Use the component** when you want the simplest possible API and an extra wrapper div is acceptable.
- **Use the hook/composable/action** when you need the smooth-cornered element to be a direct child in a flex/grid layout, or when you need to attach the SVG effects to a specific ancestor element.
- **In Svelte**, the action is your only option -- and it is the best option. No wrapper overhead, idiomatic API, and full reactivity through Svelte's built-in action update mechanism.
