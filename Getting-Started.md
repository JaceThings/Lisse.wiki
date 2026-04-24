# Getting Started

This guide covers installation and basic usage of Lisse across all supported frameworks: React, Vue, Svelte, and vanilla JavaScript.

## Installation

Install the package for your framework of choice. Each framework package includes `@lisse/core` as a dependency -- you do not need to install core separately.

### React

```sh
npm install @lisse/react
# or
pnpm add @lisse/react
# or
yarn add @lisse/react
```

Requires React 18 or later.

### Vue

```sh
npm install @lisse/vue
# or
pnpm add @lisse/vue
# or
yarn add @lisse/vue
```

Requires Vue 3.3 or later.

### Svelte

```sh
npm install @lisse/svelte
# or
pnpm add @lisse/svelte
# or
yarn add @lisse/svelte
```

Requires Svelte 3 or later.

### Vanilla JS / Core Only

If you are not using a framework, or need direct access to path generation and SVG utilities:

```sh
npm install @lisse/core
# or
pnpm add @lisse/core
# or
yarn add @lisse/core
```

---

## React

The React package exports two APIs: the `<SmoothCorners>` component and the `useSmoothCorners` hook.

### Component

The component renders a wrapper `<div>` with `position: relative` and applies the clip-path to an inner element. Effect overlays (borders, shadows) are managed automatically.

**Basic usage:**

```tsx
import { SmoothCorners } from "@lisse/react";

function Card() {
  return (
    <SmoothCorners corners={{ radius: 20, smoothing: 0.6 }} style={{ background: "#fff", padding: 24 }}>
      <h2>Hello, squircle</h2>
    </SmoothCorners>
  );
}
```

**With effects and a custom element:**

```tsx
import { SmoothCorners } from "@lisse/react";

function ProfileCard() {
  return (
    <SmoothCorners
      as="section"
      corners={{ radius: 32, smoothing: 0.8 }}
      innerBorder={{ width: 1, color: "#ffffff", opacity: 0.2 }}
      shadow={{ offsetX: 0, offsetY: 8, blur: 24, spread: 0, color: "#000000", opacity: 0.15 }}
      style={{ background: "linear-gradient(135deg, #667eea, #764ba2)", padding: 32, color: "#fff" }}
    >
      <h2>Profile</h2>
      <p>Smooth borders and shadows, rendered as SVG.</p>
    </SmoothCorners>
  );
}
```

The `as` prop controls the rendered element type (default: `"div"`). All standard HTML attributes are forwarded to the inner element. The `as` prop is generically typed, so `<SmoothCorners as="a" href="/x" corners={{ radius: 12 }}>` typechecks.

### `asChild`

Set `asChild` to merge the component's props onto the single child element instead of rendering its own wrapper.

```tsx
import { SmoothCorners } from "@lisse/react";

function Cta() {
  return (
    <SmoothCorners asChild corners={{ radius: 12 }} className="shadow">
      <a href="/signup" className="cta">Sign up</a>
    </SmoothCorners>
  );
}
```

`asChild` makes the component merge its own props onto the single child element instead of rendering its own wrapper. Class names merge (parent first, child second). Event handlers compose -- the child's handler runs first, then the parent's. When `asChild` is true, the `as` prop is ignored.

### Hook

The hook applies smooth corners to an existing element ref. Use this when you need full control over your DOM structure and don't want a wrapper div.

**Basic usage:**

```tsx
import { useRef } from "react";
import { useSmoothCorners } from "@lisse/react";

function Card() {
  const ref = useRef<HTMLDivElement>(null);
  useSmoothCorners(ref, { radius: 20, smoothing: 0.6 });

  return (
    <div ref={ref} style={{ background: "#fff", padding: 24 }}>
      Hello, squircle
    </div>
  );
}
```

**With explicit effects:**

When using the hook with effects, you need a wrapper element with `position: relative` for the SVG overlays. Pass a `wrapperRef` so the hook knows where to mount them.

```tsx
import { useRef } from "react";
import { useSmoothCorners } from "@lisse/react";

function Card() {
  const ref = useRef<HTMLDivElement>(null);
  const wrapperRef = useRef<HTMLDivElement>(null);

  useSmoothCorners(ref, { radius: 24, smoothing: 0.6 }, {
    wrapperRef,
    effects: {
      innerBorder: { width: 2, color: "#3b82f6", opacity: 1 },
      shadow: { offsetX: 0, offsetY: 4, blur: 12, spread: 0, color: "#000000", opacity: 0.1 },
    },
  });

  return (
    <div ref={wrapperRef} style={{ position: "relative" }}>
      <div ref={ref} style={{ background: "#fff", padding: 24 }}>
        Hook with border and shadow
      </div>
    </div>
  );
}
```

---

## Vue

The Vue package exports the `<SmoothCorners>` component and the `useSmoothCorners` composable.

### Component

**Basic usage:**

```vue
<script setup>
import { SmoothCorners } from "@lisse/vue";
</script>

<template>
  <SmoothCorners :corners="{ radius: 20, smoothing: 0.6 }" style="background: #fff; padding: 24px">
    <h2>Hello, squircle</h2>
  </SmoothCorners>
</template>
```

**With effects:**

```vue
<script setup>
import { SmoothCorners } from "@lisse/vue";
</script>

<template>
  <SmoothCorners
    as="section"
    :corners="{ radius: 32, smoothing: 0.8 }"
    :inner-border="{ width: 1, color: '#ffffff', opacity: 0.2 }"
    :shadow="{ offsetX: 0, offsetY: 8, blur: 24, spread: 0, color: '#000000', opacity: 0.15 }"
    style="background: linear-gradient(135deg, #667eea, #764ba2); padding: 32px; color: #fff"
  >
    <h2>Profile</h2>
    <p>Smooth borders and shadows, rendered as SVG.</p>
  </SmoothCorners>
</template>
```

### `as-child`

Set `as-child` to clone the single default-slot child and apply smooth corners to it instead of rendering a wrapper.

```vue
<template>
  <SmoothCorners as-child :corners="{ radius: 12 }" class="shadow">
    <a href="/signup" class="cta">Sign up</a>
  </SmoothCorners>
</template>
```

The `as-child` prop clones the single default-slot child and applies smooth corners to it. Class names and other attributes merge onto the child. When `as-child` is true, the `as` prop is ignored.

### Composable

**Basic usage:**

```vue
<script setup>
import { ref } from "vue";
import { useSmoothCorners } from "@lisse/vue";

const el = ref(null);
useSmoothCorners(el, { radius: 20, smoothing: 0.6 });
</script>

<template>
  <div ref="el" style="background: #fff; padding: 24px">
    Hello, squircle
  </div>
</template>
```

**With reactive options and effects:**

The composable accepts reactive refs for both the options and effects, so changes are picked up automatically.

```vue
<script setup>
import { ref, reactive } from "vue";
import { useSmoothCorners } from "@lisse/vue";

const el = ref(null);
const wrapper = ref(null);
const radius = ref(24);

useSmoothCorners(el, { radius: radius.value, smoothing: 0.6 }, {
  wrapper,
  effects: reactive({
    innerBorder: { width: 2, color: "#3b82f6", opacity: 1 },
  }),
});
</script>

<template>
  <div ref="wrapper" style="position: relative">
    <div ref="el" style="background: #fff; padding: 24px">
      Composable with border
    </div>
  </div>
</template>
```

---

## Svelte

The Svelte package exports the `smoothCorners` action. Svelte does not use a component wrapper -- the action is applied directly to elements via `use:`.

**Basic usage:**

```svelte
<script>
  import { smoothCorners } from "@lisse/svelte";
</script>

<div use:smoothCorners={{ corners: { radius: 20, smoothing: 0.6 } }} style="background: #fff; padding: 24px">
  Hello, squircle
</div>
```

**With effects:**

When passing effects, the action uses the element's parent as the anchor for SVG overlays. Make sure the parent has `position: relative`.

```svelte
<script>
  import { smoothCorners } from "@lisse/svelte";
</script>

<div style="position: relative">
  <div
    use:smoothCorners={{
      corners: { radius: 24, smoothing: 0.8 },
      effects: {
        innerBorder: { width: 1, color: "#ffffff", opacity: 0.2 },
        shadow: { offsetX: 0, offsetY: 8, blur: 24, spread: 0, color: "#000000", opacity: 0.15 },
      },
    }}
    style="background: linear-gradient(135deg, #667eea, #764ba2); padding: 32px; color: #fff"
  >
    <h2>Profile</h2>
    <p>Smooth borders and shadows, rendered as SVG.</p>
  </div>
</div>
```

The action parameter always takes `corners` as a nested object. Add an `effects` key alongside it to configure borders and shadows.

---

## Vanilla JS / Core

The core package gives you direct access to path generation and SVG utilities. Use it when you are not using a framework, or when you need to generate paths on the server.

### generateClipPath

Apply a smooth-cornered clip-path to any DOM element:

```ts
import { generateClipPath } from "@lisse/core";

const element = document.querySelector(".card") as HTMLElement;
const { width, height } = element.getBoundingClientRect();

element.style.clipPath = generateClipPath(width, height, {
  radius: 24,
  smoothing: 0.6,
});
```

### generatePath

Generate an SVG path `d` string for use in `<path>` elements:

```ts
import { generatePath } from "@lisse/core";

const d = generatePath(200, 150, { radius: 30, smoothing: 0.8 });

const svg = document.createElementNS("http://www.w3.org/2000/svg", "svg");
svg.setAttribute("viewBox", "0 0 200 150");

const path = document.createElementNS("http://www.w3.org/2000/svg", "path");
path.setAttribute("d", d);
path.setAttribute("fill", "#3b82f6");
svg.appendChild(path);

document.body.appendChild(svg);
```

### Resize handling

The core package includes a shared `ResizeObserver` utility. Use `observeResize` to keep the clip-path up to date when the element's size changes:

```ts
import { generateClipPath, observeResize } from "@lisse/core";

const element = document.querySelector(".card") as HTMLElement;
const options = { radius: 24, smoothing: 0.6 };

const unobserve = observeResize(element, () => {
  const { width, height } = element.getBoundingClientRect();
  element.style.clipPath = generateClipPath(width, height, options);
});

// Later, to stop observing:
unobserve();
```

### SSR / DOM-free path generation

The core package provides a `/path` subpath export that excludes all DOM-dependent code. Use it in Node.js scripts, server-side rendering, or edge runtimes:

```ts
import { generatePath, generateClipPath } from "@lisse/core/path";

// Safe to call in any environment -- no DOM required
const d = generatePath(300, 200, { radius: 40, smoothing: 0.6 });
const clipPath = generateClipPath(300, 200, { radius: 40 });
```

---

## TypeScript

All packages are written in TypeScript and ship their own type declarations. There is no need to install separate `@types` packages.

Types are exported from each package and can be imported directly:

```ts
import type {
  SmoothCornerOptions,
  CornerConfig,
  PerCornerConfig,
  BorderConfig,
  ShadowConfig,
  EffectsConfig,
  GradientConfig,
  LinearGradientConfig,
  RadialGradientConfig,
  GradientStop,
} from "@lisse/core";
```

The framework packages re-export all core types for convenience:

```ts
// These all work -- pick whichever package you already depend on
import type { BorderConfig } from "@lisse/react";
import type { ShadowConfig } from "@lisse/vue";
import type { EffectsConfig } from "@lisse/svelte";
```

---

## Next steps

- [[Which API Should I Use]] -- Guidance on choosing between the component and hook/composable/action APIs
- [[Border Effects]] -- Inner, outer, and middle borders with 6 style variants
- [[Shadow Effects]] -- Drop shadows and inner shadows
- [[Auto Effects]] -- How CSS borders and box-shadows are automatically extracted
- [[API Reference]] -- Complete function and type reference
