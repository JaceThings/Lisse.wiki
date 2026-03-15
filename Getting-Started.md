# Getting Started

This guide covers installation and basic usage of smooth-corners across all supported frameworks: React, Vue, Svelte, and vanilla JavaScript.

## Installation

Install the package for your framework of choice. Each framework package includes `@smooth-corners/core` as a dependency -- you do not need to install core separately.

### React

```sh
npm install @smooth-corners/react
# or
pnpm add @smooth-corners/react
# or
yarn add @smooth-corners/react
```

Requires React 18 or later.

### Vue

```sh
npm install @smooth-corners/vue
# or
pnpm add @smooth-corners/vue
# or
yarn add @smooth-corners/vue
```

Requires Vue 3.3 or later.

### Svelte

```sh
npm install @smooth-corners/svelte
# or
pnpm add @smooth-corners/svelte
# or
yarn add @smooth-corners/svelte
```

Requires Svelte 3 or later.

### Vanilla JS / Core Only

If you are not using a framework, or need direct access to path generation and SVG utilities:

```sh
npm install @smooth-corners/core
# or
pnpm add @smooth-corners/core
# or
yarn add @smooth-corners/core
```

---

## React

The React package exports two APIs: the `<SmoothCorners>` component and the `useSmoothCorners` hook.

### Component

The component renders a wrapper `<div>` with `position: relative` and applies the clip-path to an inner element. Effect overlays (borders, shadows) are managed automatically.

**Basic usage:**

```tsx
import { SmoothCorners } from "@smooth-corners/react";

function Card() {
  return (
    <SmoothCorners radius={20} smoothing={0.6} style={{ background: "#fff", padding: 24 }}>
      <h2>Hello, squircle</h2>
    </SmoothCorners>
  );
}
```

**With effects and a custom element:**

```tsx
import { SmoothCorners } from "@smooth-corners/react";

function ProfileCard() {
  return (
    <SmoothCorners
      as="section"
      radius={32}
      smoothing={0.8}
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

The `as` prop controls the rendered element type (default: `"div"`). All standard HTML attributes are forwarded to the inner element.

### Hook

The hook applies smooth corners to an existing element ref. Use this when you need full control over your DOM structure and don't want a wrapper div.

**Basic usage:**

```tsx
import { useRef } from "react";
import { useSmoothCorners } from "@smooth-corners/react";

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
import { useSmoothCorners } from "@smooth-corners/react";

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
import { SmoothCorners } from "@smooth-corners/vue";
</script>

<template>
  <SmoothCorners :radius="20" :smoothing="0.6" style="background: #fff; padding: 24px">
    <h2>Hello, squircle</h2>
  </SmoothCorners>
</template>
```

**With effects:**

```vue
<script setup>
import { SmoothCorners } from "@smooth-corners/vue";
</script>

<template>
  <SmoothCorners
    as="section"
    :radius="32"
    :smoothing="0.8"
    :inner-border="{ width: 1, color: '#ffffff', opacity: 0.2 }"
    :shadow="{ offsetX: 0, offsetY: 8, blur: 24, spread: 0, color: '#000000', opacity: 0.15 }"
    style="background: linear-gradient(135deg, #667eea, #764ba2); padding: 32px; color: #fff"
  >
    <h2>Profile</h2>
    <p>Smooth borders and shadows, rendered as SVG.</p>
  </SmoothCorners>
</template>
```

### Composable

**Basic usage:**

```vue
<script setup>
import { ref } from "vue";
import { useSmoothCorners } from "@smooth-corners/vue";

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
import { useSmoothCorners } from "@smooth-corners/vue";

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
  import { smoothCorners } from "@smooth-corners/svelte";
</script>

<div use:smoothCorners={{ radius: 20, smoothing: 0.6 }} style="background: #fff; padding: 24px">
  Hello, squircle
</div>
```

**With effects:**

When passing effects, the action uses the element's parent as the anchor for SVG overlays. Make sure the parent has `position: relative`.

```svelte
<script>
  import { smoothCorners } from "@smooth-corners/svelte";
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

Note the different shape of the action parameter when effects are included: pass an object with `corners` and `effects` keys instead of flat corner options.

---

## Vanilla JS / Core

The core package gives you direct access to path generation and SVG utilities. Use it when you are not using a framework, or when you need to generate paths on the server.

### generateClipPath

Apply a smooth-cornered clip-path to any DOM element:

```ts
import { generateClipPath } from "@smooth-corners/core";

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
import { generatePath } from "@smooth-corners/core";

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
import { generateClipPath, observeResize } from "@smooth-corners/core";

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
import { generatePath, generateClipPath } from "@smooth-corners/core/path";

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
} from "@smooth-corners/core";
```

The framework packages re-export all core types for convenience:

```ts
// These all work -- pick whichever package you already depend on
import type { BorderConfig } from "@smooth-corners/react";
import type { ShadowConfig } from "@smooth-corners/vue";
import type { EffectsConfig } from "@smooth-corners/svelte";
```

---

## Next steps

- [[Which API Should I Use]] -- Guidance on choosing between the component and hook/composable/action APIs
- [[Border Effects]] -- Inner, outer, and middle borders with 6 style variants
- [[Shadow Effects]] -- Drop shadows and inner shadows
- [[Auto Effects]] -- How CSS borders and box-shadows are automatically extracted
- [[API Reference]] -- Complete function and type reference
