# Type Reference

Complete reference for every exported type in `@smooth-corners/core`.

All types are defined in [`packages/core/src/types.ts`](../packages/core/src/types.ts) unless otherwise noted.

---

## SmoothCornerOptions

Union type representing the top-level options for generating a smooth-corners path. Pass either uniform settings (all corners identical) or per-corner settings.

```ts
export type SmoothCornerOptions = UniformCornerOptions | PerCornerConfig;
```

| Variant                | Use when                                      |
|------------------------|-----------------------------------------------|
| `UniformCornerOptions` | All four corners share the same radius/smoothing |
| `PerCornerConfig`      | Each corner needs independent configuration    |

---

## UniformCornerOptions

Uniform corner options -- all corners share the same values.

```ts
export interface UniformCornerOptions {
  radius: number;
  smoothing?: number;
  preserveSmoothing?: boolean;
}
```

| Field              | Type      | Default | Description                                                       |
|--------------------|-----------|---------|-------------------------------------------------------------------|
| `radius`           | `number`  | --      | Corner radius in pixels. Required.                                |
| `smoothing`        | `number`  | `0.6`   | Smoothing amount from `0` (sharp) to `1` (maximum).               |
| `preserveSmoothing`| `boolean` | `true`  | When true, preserves smoothing even when space is limited.        |

---

## PerCornerConfig

Per-corner configuration. Each corner can be a full `CornerConfig` object or a number shorthand (interpreted as the radius with default smoothing).

```ts
export interface PerCornerConfig {
  topLeft?: CornerConfig | number;
  topRight?: CornerConfig | number;
  bottomRight?: CornerConfig | number;
  bottomLeft?: CornerConfig | number;
}
```

| Field         | Type                       | Default     | Description                                              |
|---------------|----------------------------|-------------|----------------------------------------------------------|
| `topLeft`     | `CornerConfig \| number`   | `undefined` | Config for the top-left corner. Number is a radius shorthand.     |
| `topRight`    | `CornerConfig \| number`   | `undefined` | Config for the top-right corner. Number is a radius shorthand.    |
| `bottomRight` | `CornerConfig \| number`   | `undefined` | Config for the bottom-right corner. Number is a radius shorthand. |
| `bottomLeft`  | `CornerConfig \| number`   | `undefined` | Config for the bottom-left corner. Number is a radius shorthand.  |

---

## CornerConfig

Configuration for a single corner.

```ts
export interface CornerConfig {
  radius: number;
  smoothing?: number;
  preserveSmoothing?: boolean;
}
```

| Field              | Type      | Default | Description                                                       |
|--------------------|-----------|---------|-------------------------------------------------------------------|
| `radius`           | `number`  | --      | Corner radius in pixels. Required.                                |
| `smoothing`        | `number`  | `0.6`   | Smoothing amount from `0` (sharp) to `1` (maximum).               |
| `preserveSmoothing`| `boolean` | `true`  | When true, preserves smoothing even when space is limited.        |

---

## GradientStop

A single color stop within a gradient.

```ts
export interface GradientStop {
  offset: number;
  color: string;
  opacity?: number;
}
```

| Field     | Type     | Default | Description                                  |
|-----------|----------|---------|----------------------------------------------|
| `offset`  | `number` | --      | Position of the stop, from `0` to `1`.       |
| `color`   | `string` | --      | Hex color string (e.g. `"#ff0000"`).         |
| `opacity` | `number` | `1`     | Opacity of the stop, from `0` to `1`.        |

---

## LinearGradientConfig

Linear gradient configuration.

```ts
export interface LinearGradientConfig {
  type: "linear";
  angle?: number;
  stops: GradientStop[];
}
```

| Field   | Type              | Default | Description                                                        |
|---------|-------------------|---------|--------------------------------------------------------------------|
| `type`  | `"linear"`        | --      | Discriminant. Must be `"linear"`.                                  |
| `angle` | `number`          | `0`     | Angle in degrees (CSS convention). `0` means bottom-to-top.        |
| `stops` | `GradientStop[]`  | --      | Array of color stops defining the gradient. Required.              |

---

## RadialGradientConfig

Radial gradient configuration.

```ts
export interface RadialGradientConfig {
  type: "radial";
  cx?: number;
  cy?: number;
  r?: number;
  stops: GradientStop[];
}
```

| Field   | Type              | Default | Description                                                        |
|---------|-------------------|---------|--------------------------------------------------------------------|
| `type`  | `"radial"`        | --      | Discriminant. Must be `"radial"`.                                  |
| `cx`    | `number`          | `0.5`   | Horizontal center of the gradient, `0`-`1` relative to the element.|
| `cy`    | `number`          | `0.5`   | Vertical center of the gradient, `0`-`1` relative to the element.  |
| `r`     | `number`          | `0.5`   | Radius of the gradient, `0`-`1` relative to the element.           |
| `stops` | `GradientStop[]`  | --      | Array of color stops defining the gradient. Required.              |

---

## GradientConfig

Union type for gradient configurations -- either linear or radial. Discriminated by the `type` field.

```ts
export type GradientConfig = LinearGradientConfig | RadialGradientConfig;
```

| Variant                 | `type`     | Description          |
|-------------------------|------------|----------------------|
| `LinearGradientConfig`  | `"linear"` | Linear gradient.     |
| `RadialGradientConfig`  | `"radial"` | Radial gradient.     |

---

## BorderStyle

Supported border style values for SVG rendering.

```ts
export type BorderStyle = "solid" | "dashed" | "dotted" | "double" | "groove" | "ridge";
```

| Value      | Description                                                        |
|------------|--------------------------------------------------------------------|
| `"solid"`  | Solid continuous stroke.                                           |
| `"dashed"` | Dashed stroke. Customizable via `dash` and `gap` on `BorderConfig`.|
| `"dotted"` | Dotted stroke. Customizable via `dash` and `gap` on `BorderConfig`.|
| `"double"` | Double-line stroke (requires `width >= 3` to be visible).          |
| `"groove"` | 3D grooved effect using a darkened variant of the border color.    |
| `"ridge"`  | 3D ridged effect (inverse of groove).                              |

---

## BorderConfig

Configuration for an inner, outer, or middle border stroke.

```ts
export interface BorderConfig {
  width: number;
  color: string | GradientConfig;
  opacity: number;
  style?: BorderStyle;
  dash?: number;
  gap?: number;
  lineCap?: "butt" | "round" | "square";
}
```

| Field     | Type                          | Default                                              | Description                                                   |
|-----------|-------------------------------|------------------------------------------------------|---------------------------------------------------------------|
| `width`   | `number`                      | --                                                   | Stroke width in pixels. Required.                             |
| `color`   | `string \| GradientConfig`    | --                                                   | Stroke color as a hex string or a gradient config. Required.  |
| `opacity` | `number`                      | --                                                   | Stroke opacity, `0` to `1`. Required.                         |
| `style`   | `BorderStyle`                 | `"solid"`                                            | Border line style.                                            |
| `dash`    | `number`                      | `width * 3` (dashed) / `0` (dotted)                 | Custom dash length for dashed/dotted styles.                  |
| `gap`     | `number`                      | `width * 2`                                          | Custom gap length for dashed/dotted styles.                   |
| `lineCap` | `"butt" \| "round" \| "square"` | `"butt"` (dashed) / `"round"` (dotted)           | Line cap for dashed/dotted strokes.                           |

---

## ShadowConfig

Configuration for an inner or drop shadow effect.

```ts
export interface ShadowConfig {
  offsetX: number;
  offsetY: number;
  blur: number;
  spread: number;
  color: string;
  opacity: number;
}
```

| Field     | Type     | Default | Description                                          |
|-----------|----------|---------|------------------------------------------------------|
| `offsetX` | `number` | --      | Horizontal offset in pixels. Required.               |
| `offsetY` | `number` | --      | Vertical offset in pixels. Required.                 |
| `blur`    | `number` | --      | Blur radius in pixels. Required.                     |
| `spread`  | `number` | --      | Spread distance in pixels. Required.                 |
| `color`   | `string` | --      | Shadow color as a hex string. Required.              |
| `opacity` | `number` | --      | Shadow opacity, `0` to `1`. Required.                |

---

## EffectsConfig

Combined configuration for all visual effects applied to a smooth-cornered element.

```ts
export interface EffectsConfig {
  innerBorder?: BorderConfig;
  outerBorder?: BorderConfig;
  middleBorder?: BorderConfig;
  innerShadow?: ShadowConfig | ShadowConfig[];
  shadow?: ShadowConfig | ShadowConfig[];
}
```

| Field          | Type                              | Default     | Description                                                                 |
|----------------|-----------------------------------|-------------|-----------------------------------------------------------------------------|
| `innerBorder`  | `BorderConfig`                    | `undefined` | Border rendered inside the shape, clipped to the interior.                  |
| `outerBorder`  | `BorderConfig`                    | `undefined` | Border rendered outside the shape, masked to the exterior.                  |
| `middleBorder` | `BorderConfig`                    | `undefined` | Border centered on the shape edge (no clip or mask).                        |
| `innerShadow`  | `ShadowConfig \| ShadowConfig[]` | `undefined` | One or more inner (inset) shadows rendered inside the shape.                |
| `shadow`       | `ShadowConfig \| ShadowConfig[]` | `undefined` | One or more drop shadows rendered behind the element.                       |

---

## SvgEffectsHandle

Handle returned by `createSvgEffects()`. Manages the SVG overlay for inner/outer/middle borders and inner shadow effects.

Defined in [`packages/core/src/svg-effects.ts`](../packages/core/src/svg-effects.ts).

```ts
export interface SvgEffectsHandle {
  update(options: SmoothCornerOptions, effects: EffectsConfig, width: number, height: number): void;
  destroy(): void;
}
```

| Method    | Parameters                                                                        | Description                                                                         |
|-----------|-----------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| `update`  | `options: SmoothCornerOptions, effects: EffectsConfig, width: number, height: number` | Re-renders all border and inner shadow SVG elements for the given dimensions and options. |
| `destroy` | --                                                                                | Removes the SVG overlay from the DOM.                                               |

---

## DropShadowHandle

Handle returned by `createDropShadow()`. Manages path-based drop shadows that follow the smooth-corner shape.

Defined in [`packages/core/src/drop-shadow.ts`](../packages/core/src/drop-shadow.ts).

```ts
export interface DropShadowHandle {
  update(options: SmoothCornerOptions, shadow: ShadowConfig | ShadowConfig[], width: number, height: number): void;
  destroy(): void;
}
```

| Method    | Parameters                                                                                        | Description                                                                         |
|-----------|---------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| `update`  | `options: SmoothCornerOptions, shadow: ShadowConfig \| ShadowConfig[], width: number, height: number` | Re-renders drop shadow paths (spread-adjusted) with blur filters for the given dimensions. |
| `destroy` | --                                                                                                | Removes the shadow SVG from the DOM.                                                |

---

## ExtractedEffects

Result of `extractAndStripEffects()`. Contains the parsed effects configuration and the original inline styles that were overwritten, so they can be restored later.

Defined in [`packages/core/src/extract-effects.ts`](../packages/core/src/extract-effects.ts).

```ts
export interface ExtractedEffects {
  effects: EffectsConfig;
  savedStyles: {
    border: string;
    boxShadow: string;
    paddingTop: string;
    paddingRight: string;
    paddingBottom: string;
    paddingLeft: string;
  };
}
```

| Field                          | Type            | Description                                                                 |
|--------------------------------|-----------------|-----------------------------------------------------------------------------|
| `effects`                      | `EffectsConfig` | The border and shadow configuration extracted from the element's CSS.       |
| `savedStyles`                  | `object`        | Snapshot of inline styles that were overwritten during extraction.           |
| `savedStyles.border`           | `string`        | Original `el.style.border` value.                                           |
| `savedStyles.boxShadow`        | `string`        | Original `el.style.boxShadow` value.                                        |
| `savedStyles.paddingTop`       | `string`        | Original `el.style.paddingTop` value.                                       |
| `savedStyles.paddingRight`     | `string`        | Original `el.style.paddingRight` value.                                     |
| `savedStyles.paddingBottom`    | `string`        | Original `el.style.paddingBottom` value.                                    |
| `savedStyles.paddingLeft`      | `string`        | Original `el.style.paddingLeft` value.                                      |

Pass `savedStyles` to `restoreStyles(el, savedStyles)` to undo the extraction and restore the element's original CSS.
