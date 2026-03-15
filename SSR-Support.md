# SSR Support

## The `@smooth-corners/core/path` Subpath Export

The core package provides a `./path` subpath export that is completely DOM-free. It works in Node.js, Edge runtimes, Deno, Bun, and any other JavaScript environment without a `document` or `window` object.

```ts
import { generatePath, generateClipPath } from "@smooth-corners/core/path";
```

### What's included

The `path` export contains all pure-math functions and types:

| Export | Description |
|---|---|
| `generatePath(width, height, options)` | Returns an SVG path `d` string |
| `generateClipPath(width, height, options)` | Returns a CSS `path("...")` value |
| `getPathParamsForCorner(params)` | Computes bezier/arc params for one corner |
| `distributeAndNormalize(rect)` | Distributes radius budgets across corners |
| `getSVGPathFromPathParams(input)` | Assembles the final SVG path `d` string |
| `toRadians(degrees)` | Converts degrees to radians |
| `rounded` | Tagged template literal that rounds numeric values to 4 decimal places |
| `SVG_NS` | The SVG namespace URI string |
| `nextUid()` | Incrementing unique ID counter |
| `hexToRgb(hex)` | Converts hex color to `rgb()` string |
| `DEFAULT_SHADOW` | A `ShadowConfig` with all values zeroed out |
| `DEFAULT_SMOOTHING` | `0.6` |
| `DEFAULT_PRESERVE_SMOOTHING` | `true` |
| All types | `SmoothCornerOptions`, `CornerConfig`, `BorderConfig`, `ShadowConfig`, `EffectsConfig`, `GradientConfig`, etc. |

### What's excluded

These exports live in the main `@smooth-corners/core` entry point and require DOM APIs:

| Export | Why DOM-only |
|---|---|
| `createSvgEffects` | Creates SVG elements via `document.createElementNS` |
| `createDropShadow` | Creates SVG elements and sets inline styles |
| `observeResize` | Uses `ResizeObserver` and `requestAnimationFrame` |
| `extractAndStripEffects` | Calls `getComputedStyle` and writes to `el.style` |
| `restoreStyles` | Writes to `el.style` |
| `acquirePosition` / `releasePosition` | Calls `getComputedStyle` and writes to `el.style` |

## Framework-Specific Guidance

### React / Next.js

The React package build includes a `"use client"` banner at the top of every output file (configured in `tsup.config.ts` via `banner: { js: '"use client";' }`). This means the `useSmoothCorners` hook and `SmoothCorners` component are automatically marked as client-only and will not run during SSR.

For server-side path generation (e.g., generating inline styles in a Server Component):

```tsx
// app/page.tsx (Server Component -- no "use client" needed)
import { generateClipPath } from "@smooth-corners/core/path";

export default function Page() {
  // Generate the clip-path on the server
  const clipPath = generateClipPath(200, 100, { radius: 20, smoothing: 0.6 });

  return (
    <div style={{ clipPath, width: 200, height: 100 }}>
      Server-rendered smooth corners
    </div>
  );
}
```

Note: Server-rendered clip-paths are static. For responsive elements that resize, you still need the client-side hook to update the path on resize.

### Vue / Nuxt

The `useSmoothCorners` composable and `SmoothCorners` component are client-only because they use `onMounted`, `ResizeObserver`, and DOM manipulation.

In Nuxt, wrap the component in `<ClientOnly>` or use the composable inside a client-only component:

```vue
<template>
  <ClientOnly>
    <SmoothCorners :radius="20" :smoothing="0.6">
      Content
    </SmoothCorners>
  </ClientOnly>
</template>
```

For server-side path generation in a Nuxt server route or `useAsyncData`:

```ts
// server/api/card-path.ts
import { generatePath } from "@smooth-corners/core/path";

export default defineEventHandler(() => {
  return { d: generatePath(300, 200, { radius: 24, smoothing: 0.6 }) };
});
```

### Svelte / SvelteKit

Svelte actions (`use:smoothCorners`) are inherently client-only -- they run in the browser after the element is mounted.

For server-side path generation in a SvelteKit load function:

```ts
// src/routes/+page.server.ts
import { generateClipPath } from "@smooth-corners/core/path";

export function load() {
  return {
    clipPath: generateClipPath(400, 250, { radius: 32, smoothing: 0.6 }),
  };
}
```

Then apply it in the template:

```svelte
<script>
  export let data;
</script>

<div style:clip-path={data.clipPath}>
  Server-rendered smooth corners
</div>
```

## Code Example: Server-Side Path Generation

```ts
import { generatePath, generateClipPath } from "@smooth-corners/core/path";

// Generate a raw SVG path string
const d = generatePath(200, 100, {
  radius: 20,
  smoothing: 0.6,
});
// => "M 32 0 L 168 0 c 5.3333 0 ..."

// Generate a CSS clip-path value
const clipPath = generateClipPath(200, 100, {
  radius: 20,
  smoothing: 0.6,
});
// => 'path("M 32 0 L 168 0 c 5.3333 0 ...")'

// Per-corner configuration works too
const perCornerPath = generatePath(300, 200, {
  topLeft: { radius: 24, smoothing: 0.8 },
  topRight: 16,
  bottomRight: { radius: 12, smoothing: 0.4 },
  bottomLeft: 0,
});
```

The path output is a standard SVG `d` attribute string. You can use it in `<svg><path d="..."/></svg>` elements, inline `clip-path: path("...")` styles, or any other context that accepts SVG path data.
