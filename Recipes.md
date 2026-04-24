# Recipes

Four common UI patterns implemented with Lisse across every supported framework. Each recipe is a self-contained snippet you can paste into a project; adapt the markup, tokens, and spacing to suit your own design system.

The Vanilla tabs use `@lisse/core` directly. Core does not track resize or extract CSS effects for you, so the examples show the minimum wiring needed to paint a clip-path. For production work on the web, prefer the framework packages.

## Button

### React

```tsx
import { SmoothCorners } from "@lisse/react";

export function PrimaryButton({ children, onClick }) {
  return (
    <SmoothCorners
      asChild
      corners={{ radius: 12, smoothing: 0.6 }}
    >
      <button
        type="button"
        onClick={onClick}
        className="bg-neutral-900 text-white px-5 py-2.5 font-medium shadow-sm hover:bg-neutral-800"
      >
        {children}
      </button>
    </SmoothCorners>
  );
}
```

### Vue

```vue
<script setup lang="ts">
import { SmoothCorners } from "@lisse/vue";
defineProps<{ label: string }>();
</script>

<template>
  <SmoothCorners
    as-child
    :corners="{ radius: 12, smoothing: 0.6 }"
  >
    <button
      type="button"
      class="bg-neutral-900 text-white px-5 py-2.5 font-medium shadow-sm hover:bg-neutral-800"
    >
      {{ label }}
    </button>
  </SmoothCorners>
</template>
```

### Svelte

```svelte
<script lang="ts">
  import { smoothCorners } from "@lisse/svelte";
  export let label: string;
</script>

<button
  type="button"
  class="bg-neutral-900 text-white px-5 py-2.5 font-medium shadow-sm hover:bg-neutral-800"
  use:smoothCorners={{ corners: { radius: 12, smoothing: 0.6 } }}
>
  {label}
</button>
```

### Vanilla (core)

```html
<button id="primary" type="button" style="background:#111;color:#fff;padding:10px 20px;font-weight:500;">
  Save changes
</button>

<script type="module">
  import { generateClipPath } from "@lisse/core";

  const el = document.getElementById("primary");
  const options = { radius: 12, smoothing: 0.6 };

  function paint() {
    const { width, height } = el.getBoundingClientRect();
    el.style.clipPath = generateClipPath(width, height, options);
  }

  paint();
  new ResizeObserver(paint).observe(el);
</script>
```

## Card

### React

```tsx
import { SmoothCorners } from "@lisse/react";

export function ProfileCard({ name, role, avatar }) {
  return (
    <SmoothCorners
      as="article"
      corners={{ radius: 20, smoothing: 0.7 }}
      className="bg-white dark:bg-neutral-900 p-6 shadow-md max-w-sm"
    >
      <img src={avatar} alt="" className="w-12 h-12 mb-4" />
      <h3 className="font-semibold text-lg">{name}</h3>
      <p className="text-neutral-500">{role}</p>
    </SmoothCorners>
  );
}
```

### Vue

```vue
<script setup lang="ts">
import { SmoothCorners } from "@lisse/vue";
defineProps<{ name: string; role: string; avatar: string }>();
</script>

<template>
  <SmoothCorners
    as="article"
    :corners="{ radius: 20, smoothing: 0.7 }"
    class="bg-white dark:bg-neutral-900 p-6 shadow-md max-w-sm"
  >
    <img :src="avatar" alt="" class="w-12 h-12 mb-4" />
    <h3 class="font-semibold text-lg">{{ name }}</h3>
    <p class="text-neutral-500">{{ role }}</p>
  </SmoothCorners>
</template>
```

### Svelte

```svelte
<script lang="ts">
  import { smoothCorners } from "@lisse/svelte";
  export let name: string;
  export let role: string;
  export let avatar: string;
</script>

<article
  class="bg-white dark:bg-neutral-900 p-6 shadow-md max-w-sm"
  use:smoothCorners={{ corners: { radius: 20, smoothing: 0.7 } }}
>
  <img src={avatar} alt="" class="w-12 h-12 mb-4" />
  <h3 class="font-semibold text-lg">{name}</h3>
  <p class="text-neutral-500">{role}</p>
</article>
```

### Vanilla (core)

```html
<article id="card" style="background:#fff;padding:24px;max-width:360px;box-shadow:0 6px 16px rgba(0,0,0,0.08);">
  <img src="/avatar.jpg" alt="" style="width:48px;height:48px;margin-bottom:16px;" />
  <h3 style="font-weight:600;margin:0 0 4px;">Ada Lovelace</h3>
  <p style="color:#737373;margin:0;">Mathematician</p>
</article>

<script type="module">
  import { generateClipPath } from "@lisse/core";

  const el = document.getElementById("card");
  const options = { radius: 20, smoothing: 0.7 };
  const paint = () => {
    const { width, height } = el.getBoundingClientRect();
    el.style.clipPath = generateClipPath(width, height, options);
  };
  paint();
  new ResizeObserver(paint).observe(el);
</script>
```

## Dialog

A modal-style overlay with a dimmed backdrop and a clipped panel.

### React

```tsx
import { SmoothCorners } from "@lisse/react";

export function Dialog({ open, onClose, title, children }) {
  if (!open) return null;
  return (
    <div
      role="dialog"
      aria-modal="true"
      className="fixed inset-0 bg-black/50 flex items-center justify-center p-6"
      onClick={onClose}
    >
      <SmoothCorners
        corners={{ radius: 24, smoothing: 0.7 }}
        className="bg-white dark:bg-neutral-900 p-8 max-w-lg w-full shadow-xl"
        onClick={(e) => e.stopPropagation()}
      >
        <h2 className="text-xl font-semibold mb-3">{title}</h2>
        <div>{children}</div>
      </SmoothCorners>
    </div>
  );
}
```

### Vue

```vue
<script setup lang="ts">
import { SmoothCorners } from "@lisse/vue";
defineProps<{ open: boolean; title: string }>();
const emit = defineEmits<{ close: [] }>();
</script>

<template>
  <div
    v-if="open"
    role="dialog"
    aria-modal="true"
    class="fixed inset-0 bg-black/50 flex items-center justify-center p-6"
    @click="emit('close')"
  >
    <SmoothCorners
      :corners="{ radius: 24, smoothing: 0.7 }"
      class="bg-white dark:bg-neutral-900 p-8 max-w-lg w-full shadow-xl"
      @click.stop
    >
      <h2 class="text-xl font-semibold mb-3">{{ title }}</h2>
      <slot />
    </SmoothCorners>
  </div>
</template>
```

### Svelte

```svelte
<script lang="ts">
  import { smoothCorners } from "@lisse/svelte";
  export let open = false;
  export let title: string;
</script>

{#if open}
  <div
    role="dialog"
    aria-modal="true"
    class="fixed inset-0 bg-black/50 flex items-center justify-center p-6"
    on:click
  >
    <div
      class="bg-white dark:bg-neutral-900 p-8 max-w-lg w-full shadow-xl"
      use:smoothCorners={{ corners: { radius: 24, smoothing: 0.7 } }}
      on:click|stopPropagation
    >
      <h2 class="text-xl font-semibold mb-3">{title}</h2>
      <slot />
    </div>
  </div>
{/if}
```

### Vanilla (core)

```html
<div id="backdrop" role="dialog" aria-modal="true"
     style="position:fixed;inset:0;background:rgba(0,0,0,0.5);display:flex;align-items:center;justify-content:center;padding:24px;">
  <div id="panel" style="background:#fff;padding:32px;max-width:520px;width:100%;">
    <h2 style="margin:0 0 12px;font-size:20px;font-weight:600;">Confirm action</h2>
    <p>Are you sure you want to continue?</p>
  </div>
</div>

<script type="module">
  import { generateClipPath } from "@lisse/core";
  const panel = document.getElementById("panel");
  const options = { radius: 24, smoothing: 0.7 };
  const paint = () => {
    const { width, height } = panel.getBoundingClientRect();
    panel.style.clipPath = generateClipPath(width, height, options);
  };
  paint();
  new ResizeObserver(paint).observe(panel);
  document.getElementById("backdrop").addEventListener("click", (e) => {
    if (e.target.id === "backdrop") e.currentTarget.remove();
  });
</script>
```

## Modal

An alert-style, centred modal with a compact body and action buttons.

### React

```tsx
import { SmoothCorners } from "@lisse/react";

export function AlertModal({ title, message, onConfirm, onCancel }) {
  return (
    <div className="fixed inset-0 bg-black/40 flex items-center justify-center p-4">
      <SmoothCorners
        corners={{ radius: 18, smoothing: 0.65 }}
        className="bg-white dark:bg-neutral-900 p-6 max-w-sm w-full text-center shadow-lg"
      >
        <h2 className="font-semibold text-lg mb-2">{title}</h2>
        <p className="text-neutral-600 dark:text-neutral-400 mb-5">{message}</p>
        <div className="flex gap-2 justify-center">
          <button onClick={onCancel} className="px-4 py-2">Cancel</button>
          <button onClick={onConfirm} className="bg-red-600 text-white px-4 py-2">
            Delete
          </button>
        </div>
      </SmoothCorners>
    </div>
  );
}
```

### Vue

```vue
<script setup lang="ts">
import { SmoothCorners } from "@lisse/vue";
defineProps<{ title: string; message: string }>();
const emit = defineEmits<{ confirm: []; cancel: [] }>();
</script>

<template>
  <div class="fixed inset-0 bg-black/40 flex items-center justify-center p-4">
    <SmoothCorners
      :corners="{ radius: 18, smoothing: 0.65 }"
      class="bg-white dark:bg-neutral-900 p-6 max-w-sm w-full text-center shadow-lg"
    >
      <h2 class="font-semibold text-lg mb-2">{{ title }}</h2>
      <p class="text-neutral-600 dark:text-neutral-400 mb-5">{{ message }}</p>
      <div class="flex gap-2 justify-center">
        <button @click="emit('cancel')" class="px-4 py-2">Cancel</button>
        <button @click="emit('confirm')" class="bg-red-600 text-white px-4 py-2">
          Delete
        </button>
      </div>
    </SmoothCorners>
  </div>
</template>
```

### Svelte

```svelte
<script lang="ts">
  import { smoothCorners } from "@lisse/svelte";
  export let title: string;
  export let message: string;
</script>

<div class="fixed inset-0 bg-black/40 flex items-center justify-center p-4">
  <div
    class="bg-white dark:bg-neutral-900 p-6 max-w-sm w-full text-center shadow-lg"
    use:smoothCorners={{ corners: { radius: 18, smoothing: 0.65 } }}
  >
    <h2 class="font-semibold text-lg mb-2">{title}</h2>
    <p class="text-neutral-600 dark:text-neutral-400 mb-5">{message}</p>
    <div class="flex gap-2 justify-center">
      <button on:click class="px-4 py-2">Cancel</button>
      <button on:click class="bg-red-600 text-white px-4 py-2">Delete</button>
    </div>
  </div>
</div>
```

### Vanilla (core)

```html
<div style="position:fixed;inset:0;background:rgba(0,0,0,0.4);display:flex;align-items:center;justify-content:center;padding:16px;">
  <div id="alert" style="background:#fff;padding:24px;max-width:360px;width:100%;text-align:center;">
    <h2 style="margin:0 0 8px;font-weight:600;">Delete file?</h2>
    <p style="margin:0 0 20px;color:#525252;">This action cannot be undone.</p>
    <div style="display:flex;gap:8px;justify-content:center;">
      <button style="padding:8px 16px;">Cancel</button>
      <button style="padding:8px 16px;background:#dc2626;color:#fff;">Delete</button>
    </div>
  </div>
</div>

<script type="module">
  import { generateClipPath } from "@lisse/core";
  const el = document.getElementById("alert");
  const options = { radius: 18, smoothing: 0.65 };
  const paint = () => {
    const { width, height } = el.getBoundingClientRect();
    el.style.clipPath = generateClipPath(width, height, options);
  };
  paint();
  new ResizeObserver(paint).observe(el);
</script>
```
