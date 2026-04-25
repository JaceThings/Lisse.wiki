# Lisse Wiki

Figma-quality squircle (smooth corner) rendering for the web. This wiki provides in-depth documentation for the `@lisse` package family.

## Getting Started

- [[Getting Started]] -- Installation, quick start for React, Vue, and Svelte
- [[Which API Should I Use]] -- Component vs hook/composable/action, and when to use which

## Features

- [[Smooth Corners]] -- How the smoothing algorithm works, radius, per-corner config
- [[Border Effects]] -- Inner, outer, and middle borders with 6 CSS styles
- [[Gradient Borders]] -- Linear and radial gradient borders
- [[Shadow Effects]] -- Drop shadows and inner shadows
- [[Multiple Shadows]] -- Layered shadow arrays
- [[Auto Effects]] -- Automatic CSS border and box-shadow extraction

## Recipes & Integrations

- [[Recipes]] -- Common UI patterns (cards, buttons, inputs, panels) in React, Vue, and Svelte
- [[Tailwind Integration]] -- Using Lisse alongside Tailwind utilities, `rounded-*` and `shadow-*` behaviour

## Reference

- [[API Reference]] -- All exported functions and types
- [[Type Reference]] -- Complete TypeScript type definitions
- [[Styling Hooks]] -- data-slot and data-state attributes for CSS-driven mount-flicker masking
- [[How It Works]] -- SVG techniques, rendering pipeline, architecture
- [[Performance]] -- Benchmarks and runtime cost of path generation and effects
- [[Animation Performance]] -- Browser-side cost during animation, why Safari handles it differently, and the View Transitions pattern
- [[Limitations]] -- What's not supported and why
- [[SSR Support]] -- Server-side rendering with core/path
- [[FAQ]] -- Common questions and answers

## Migrations

- [[Migrating from Corner Smoothing]] -- Moving from `corner-smoothing` (Sana Labs)
- [[Migrating from Figma Squircle]] -- Moving from `figma-squircle` (path-only generator)

## Background

- [[Corner Shapes Comparison]] -- `border-radius` vs. CSS `corner-shape` vs. JS/SVG squircles
