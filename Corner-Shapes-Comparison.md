# Corner shapes on the web

Three techniques render rounded corners in browsers today: CSS `border-radius`, CSS `corner-shape`, and JS/SVG squircle libraries like `@lisse/*`. They produce visibly different curves, compose differently with `box-shadow` and `overflow`, and carry different browser-support implications.

Before comparing the techniques, it helps to be clear about what "smooth corners" actually means, because the field is full of folklore. The next section is the maths primer; the rest of the page applies it to each technique and lands on where Lisse sits in the picture.

---

## What "smooth corners" actually means

A plain `border-radius` corner is a circular arc. Its curvature jumps from `0` on the straight edge to `1/r` at the arc, in a single point. Tangents match (`G1` continuity); curvature does not (`G2` discontinuity). The eye reads this as a corner that was bolted on. The discontinuity is invisible at small radii and obvious past about 16 px.

Two families of curve fix it.

### Superellipse (Lamé curve)

A unit superellipse is

```
|x|^n + |y|^n = 1
```

`n = 2` is a circle. Larger `n` pushes the shape towards a square; smaller `n` makes it pointier; `n = 1` is a diamond; `n < 1` gives concave shapes. Curvature is continuous everywhere except at the axis crossings, and grows smoothly from the corner outwards. There is no closed-form rational parametrisation, so any renderer approximates with cubic Béziers.

This is what CSS `corner-shape: superellipse()` actually draws. It is also what people *think* iOS draws, because the term "squircle" has been used loosely for both.

### Piecewise Bézier with a circular arc

A second construction keeps a small circular arc at the apex of the corner and brackets it with two cubic Bézier "shoulders" that splice the arc onto the straight edges with `G2` (curvature) continuity. The control points sit so curvature is `0` at the join with the straight edge and matches `1/r` at the join with the arc. A single parameter (Figma calls it `smoothing`, denoted `ξ`) controls how far the shoulders extend along the edge before the arc begins.

This is what Apple's `CALayer.cornerCurve = .continuous` actually draws (per Manfred Schwind's and Mike Swanson's reverse-engineering of `UIBezierPath(roundedRect:cornerRadius:)`). It is what Figma draws. It is what Lisse draws.

### Why this distinction is the whole story

A superellipse and a Bézier-shoulder-plus-arc are different curve families. They can be tuned to look similar, but the maths is not the same and the curves do not coincide. The two most influential surveys of Apple's shape (Mike Swanson's [genetic-algorithm fit](https://blog.mikeswanson.com/unleashing-genetic-algorithms-on-the-ios-7-icon/), Daniel Furse's writeup of [Manfred Schwind's CGPath extraction](https://www.figma.com/blog/desperately-seeking-squircles/)) both concluded Apple's path is *not* a superellipse: Swanson tested many superellipse exponents and *"none of those solutions were as close"* as the actual UIBezierPath output, and Schwind extracted explicit Bézier control points from the on-device path.

So:

- The "iOS icon is a quintic superellipse, `n ≈ 5`" claim originates from a 2013 visual fit by Marc Edwards in OS X Grapher, not from a measurement of Apple's code. It is a *visual approximation* of a *different* curve family. Useful for back-of-envelope work; not what iOS actually renders.
- Apple's actual shape is a piecewise cubic Bézier + circular arc, asymmetric (Furse: *"the corners aren't exactly symmetrical, and one side has a minuscule straight segment which clearly doesn't belong"*), and not a single closed-form curve.
- Figma's shape is a *symmetric, parameterised, bug-free* implementation of the same Bézier-shoulders-and-arc family. That is why Figma's `ξ ≈ 0.6` preset *"just about nails the iOS shape"*, in Furse's words, despite not being bit-identical.
- CSS `corner-shape: squircle` is a true superellipse with exponent `n = 4`. It is in a different family from both Apple and Figma.

The rest of the page is downstream of those four points.

---

## `border-radius`

### How it works

Each corner is a quarter of an ellipse, defined by one or two radii. The 4-value shorthand sets corners clockwise from top-left. The `X / Y` syntax separates horizontal and vertical radii. Percentages scale with the box.

```css
/* Circular corner */
.a { border-radius: 16px; }

/* Elliptical: X radius 32px, Y radius 16px */
.b { border-radius: 32px / 16px; }

/* Four corners, clockwise from top-left */
.c { border-radius: 8px 16px 24px 32px; }

/* Pill: long axis collapses to a stadium shape */
.d { border-radius: 9999px; }

/* Percentage: scales with the box. 50%/50% = ellipse */
.e { border-radius: 50% / 50%; }
```

For years the CSSWG issue tracking a smoothing parameter was [csswg-drafts#10653](https://github.com/w3c/csswg-drafts/issues/10653), opened August 2024. The resolution was to add a separate `corner-shape` property rather than extend `border-radius`.

### Where `border-radius` is enough

- Works everywhere with no JS and no polyfill.
- Animates and transitions as a normal length. `transition: border-radius 200ms` works with no additional wiring.
- Composes correctly with `box-shadow`, `outline`, `overflow: hidden`, painted borders, and `backdrop-filter`.
- Elliptical corners (`X / Y`) handle most stadium and pill cases without a library.

Use `border-radius` for small radii or whenever a circular arc is acceptable. There is no reason to add a library for corners it already handles.

---

## How Apple actually does it

Apple ships smooth corners through `CALayer.cornerCurve` (iOS 13+, the public form of the older private `_continuousCorners` flag). The two values are `.circular` (default, the same circular arc as `border-radius`) and `.continuous` (the squircle). The Apple [documentation](https://developer.apple.com/documentation/quartzcore/calayer/cornercurve) does not publish the construction, does not mention the word "superellipse", and does not give a formula. Everything we know about the actual path comes from reverse-engineering of `UIBezierPath(roundedRect:cornerRadius:)`.

The community-confirmed picture, primarily from Manfred Schwind (who introspected the on-device `CGPath`) and Mike Swanson (who fit candidate constructions with a genetic algorithm):

- Each corner is **three segments**: cubic Bézier, circular arc, cubic Bézier. Not a superellipse.
- The shoulders extend further along the edge than a circular arc of the same nominal radius. In `.continuous` mode the *visual* corner is therefore softer and looks slightly larger than the same numeric `cornerRadius` does in `.circular` mode.
- The path is **asymmetric** between the two sides of a corner, including a vestigial straight segment on one side that Furse calls *"a minuscule straight segment which clearly doesn't belong"*, almost certainly a bug in Apple's curve generator that has been preserved across releases.
- iOS 26 (Liquid Glass, 2025) **retuned** the icon mask: the radius is larger (≈25% of side, up from ≈22.37%) and the constants shift. No reverse-engineering yet shows the construction *family* changed; the most defensible reading is "same continuous-curvature family, retuned constants", supported by the new SwiftUI `ConcentricRectangle` API still presuming a continuous-curvature mask. Treat anything stronger as folklore until someone publishes pixel diffs.

There is no public Apple-authored source describing the maths. If a wiki, blog post, or design system doc tells you Apple uses a superellipse with `n = 5.2`, what they mean is *"if you fit a superellipse to the icon by eye, n ≈ 5 is the closest single-parameter fit"*. The icon is not in the superellipse family.

### How the formula was decoded

Apple has never published the construction. The current public understanding accumulated over roughly a decade of community reverse-engineering, summarised here in the order it happened.

The first sightings came within days of the iOS 7 launch in June 2013. Designers noticed the new icon mask was not a quarter-arc. Marc Edwards (Bjango) fit a superellipse to the icon in OS X Grapher and shared the [PSD on Dribbble](https://dribbble.com/shots/1127699-iOS-7-icon-shape-PSD); [Marco Arment](https://marco.org/2013/06/19/ios7-superellipse) propagated the "`n ≈ 5` superellipse" reading to a wider audience; [Oliver Drobnik](https://www.cocoanetics.com/2013/06/ios-7-icon-squircle/) and [PaintCode](https://www.paintcodeapp.com/news/code-for-ios-7-rounded-rectangles) shipped the first reproductions in code, `UIBezierPath` categories that drew shapes visually close to Apple's. None of these had access to Apple's source.

The decisive contribution came shortly afterwards from [Manfred Schwind's *Exploring iOS 7 Rounded Corners*](https://web.archive.org/web/20221217211041/http://www.mani.de/backstage/?p=483) (the original blog post at `www.mani.de/backstage/?p=483` currently returns HTTP 500; the Wayback snapshot is the canonical citation). Schwind realised iOS exposes the `.continuous` mask through `UIBezierPath(roundedRect:cornerRadius:)`, which returns a `CGPath`. By walking the path at runtime with `CGPathApply`, he dumped every `MoveTo`, `LineTo`, and `CurveTo` operation Apple's renderer emitted. His post is where the floating-point control-point coordinates first appear in public, where the asymmetric straight segment is first noted, and where the three-segment-per-corner structure is first proven. Every subsequent writeup, including Furse's, references this extraction.

In 2014, [Mike Swanson](https://blog.mikeswanson.com/unleashing-genetic-algorithms-on-the-ios-7-icon/) took the on-device icon mask as a fixed pixel target and ran a genetic algorithm over candidate curve families: superellipses with varying `n`, parametric quartics, blended ellipses. No superellipse exponent reached the target mask, and the best fit always left a measurable residual. Bézier-plus-arc constructions did reach it. The question shifted from "what exponent does Apple use" to "what construction family is this".

[Daniel Furse's 2018 *Desperately Seeking Squircles*](https://www.figma.com/blog/desperately-seeking-squircles/) on the Figma blog is the canonical synthesis. Figma had reproduced Schwind's extraction in-house, confirmed the path was not closed-form, but wanted the family with a continuous smoothing parameter. Under the constraints "Bézier shoulders, arc in the middle, `G²` continuous at the joins", [MartinRGB](https://github.com/MartinRGB/Figma_Squircles_Approximation) worked out the algebra and Furse reduced it to a single `(R, s)` parameterisation. That algebra is reproduced in [`packages/core/src/corner-params.ts`](https://github.com/JaceThings/Lisse/blob/main/packages/core/src/corner-params.ts) of this repository, and in every comparable library, including [phamfoo/figma-squircle](https://github.com/phamfoo/figma-squircle), [sanalabs/corner-smoothing](https://github.com/sanalabs/corner-smoothing), and [howshea/smooth_corner](https://github.com/howshea/smooth_corner) for Flutter.

Pixel-level validation followed in 2021. [Liam Rosenfeld's *Quest for the Apple Icon Shape*](https://liamrosenfeld.com/posts/apple_icon_quest/) rendered Apple's mask at `1024 × 1024`, sampled the silhouette to sub-pixel precision, and compared it against both the pure-superellipse and the Furse / MartinRGB outputs. The asymmetry is measurable and not a sampling artefact; neither pure family reaches zero residual against the pixel data. Rosenfeld concludes that Apple's path is best modelled as a hand-tuned PDF curve within the Bézier-plus-arc family, with one-sided tweaks that no symmetric formula recovers exactly.

Twelve years after his 2013 fit, [Marc Edwards](https://mastodon.social/@marcedwards/115172616125418901) measured the iOS 26 icon mask: a noticeably larger radius (~25% of side versus ~22% in iOS 7), retuned constants, but the same Bézier-plus-arc family. Apple shipped the [SwiftUI `ConcentricRectangle`](https://developer.apple.com/documentation/swiftui/concentricrectangle) container-relative API at the same time, explained in detail by [Natalia Panferova](https://nilcoalescing.com/blog/ConcentricRectangleInSwiftUI/); it still presumes a continuous-curvature mask. No iOS version has changed the construction family. Only the constants within it have moved.

### Why "Apple's formula" is a misleading phrase

A formula in the textbook sense is a closed-form parametric expression: `R` and a smoothing parameter go in, coordinates come out. The decoded picture above shows that Apple's path is piecewise (three segments per corner, not a single equation); that it is asymmetric in a way no two-parameter `(R, s)` construction reproduces; and that it is retuned across iOS releases without the construction family changing.

There is therefore no canonical `apple_squircle(x, y, R)` that holds across versions. The accurate answer to "what formula does Apple use" is "a Bézier-plus-arc family with constants that vary by OS version and a one-sided straight-segment quirk that no clean derivation predicts". The Figma / `figma-squircle` / Lisse closed form is the closest publishable construction, and it is what the rest of the ecosystem implements, but it is a clean reimplementation of the family rather than a transcription of Apple's exact mask.

### The maths in detail

Place a single corner at the origin with its two adjacent edges along the negative-`x` and negative-`y` axes. Let `R` be the nominal corner radius and `s ∈ [0, 1]` the smoothing parameter (Figma's `cornerSmoothing` per the [Figma squircle blog post](https://www.figma.com/blog/desperately-seeking-squircles/); Apple's `.continuous` empirically fits `s ≈ 0.6`, the value Furse describes as "just about nail[ing] the iOS shape"). The path traces three segments from one edge to the other: a cubic Bézier shoulder `B₁(t)` running from `(−p, 0)` to the start of the arc, with shoulder length `p = (1 + s) · R` along the edge; a circular arc of radius `R` centred at `(−R, −R)`, subtending angle `θ = (π/2) · (1 − s)`; and a second cubic Bézier shoulder `B₂(t)` that mirrors `B₁` across the corner's 45° bisector.

The two arc endpoints sit on the 45° bisector at angles `π/4 ∓ θ/2` from the centre. Their straight-line chord has length `2 · R · sin(θ/2)`; its projection onto the edge direction (the variable `arcSectionLength` in the source) is

```
ℓ_edge = √2 · R · sin(θ/2)
```

The free parameters of the two cubic Béziers are fixed by four continuity conditions, expressed in the standard `G¹` / `G²` [geometric-continuity vocabulary](https://en.wikipedia.org/wiki/Smoothness#Geometric_continuity) (canonical reference: Gerald Farin, [*Curves and Surfaces for CAGD*](https://www.farinhansford.com/books/cagd/), Morgan Kaufmann, 5th ed., ch. 11). At the edge join, `B₁'(0)` must be parallel to the edge, giving curvature `κ = 0` at the start (this is `G¹`). At the arc join, `κ(B₁, 1)` must equal `1/R`, exactly matching the arc (this is `G²`).

For a cubic Bézier with control points `P₀, P₁, P₂, P₃`, the standard curvature formula ([Pomax, *A Primer on Bézier Curves*, §Curvature](https://pomax.github.io/bezierinfo/#curvature); also [Wikipedia](https://en.wikipedia.org/wiki/B%C3%A9zier_curve#General_definition)) is

```
κ(t) = |B'(t) × B''(t)| / |B'(t)|³
```

so `κ(0) = (2/3) · |(P₁ − P₀) × (P₂ − P₁)| / |P₁ − P₀|³`, and the constraint `κ(0) = 0` forces `P₀`, `P₁`, `P₂` collinear (the cross-product vanishes when the perpendicular component of `P₂ − P₁` to the tangent at `P₀` is zero). The `κ(1) = 1/R` constraint at the arc join is an algebraic relation on the perpendicular component of `P₂ − P₃` to the arc tangent.

These four conditions collapse the construction to four scalar lengths per shoulder. Let `ω = (π/4) · s`. The [MartinRGB derivation](https://github.com/MartinRGB/Figma_Squircles_Approximation), reproduced in [phamfoo's figma-squircle](https://github.com/phamfoo/figma-squircle) and used verbatim by Lisse, gives

```
ω      = (π/4) · s
q      = R · tan(ω/2)
c      = q · cos(ω)
d      = q · sin(ω)
b      = (p − ℓ_edge − c − d) / 3
a      = 2 · b
```

See [`packages/core/src/corner-params.ts`](https://github.com/JaceThings/Lisse/blob/main/packages/core/src/corner-params.ts) for the implementation. The SVG path then assembles as `M …  C …  A …  C …` with these lengths threaded through.

The construction degenerates cleanly at the endpoints of the smoothing range. At `s = 0`, all of `ω`, `q`, `c`, `d`, `b`, `a` are zero, `θ = π/2`, the Béziers collapse to zero length, and the path becomes a single quarter-arc of radius `R`. This is the `border-radius` case. At `s = 1`, `ω = π/4` and `θ = 0`. The arc collapses to a point, and the two Béziers meet directly at the apex with `G²` continuity. This is the maximum-smoothness Figma squircle.

### Curvature topology: why no superellipse can match this

The curvature of a planar curve is its second-order shape signature. Two curves with identical boundary points but different `κ(s)` profiles are genuinely different curves.

A [superellipse](https://en.wikipedia.org/wiki/Superellipse) `|x/R|ⁿ + |y/R|ⁿ = 1` has unimodal curvature. Tracing arc length `s` from one axis crossing to the other, `κ(s)` rises monotonically from `0`, peaks once at the 45° apex, and falls back to `0`. For any exponent `n > 1`, the curve is smooth and convex with `κ` symmetric about the apex (the [Lamé curve curvature derivation](https://mathworld.wolfram.com/Superellipse.html) gives this directly), and the plot is a single bump:

```
κ(s) ↑                  superellipse
     │            ╱╲
     │           ╱  ╲
     │          ╱    ╲
   0 ┤─────────╱      ╲─────────
     └─edge───┴──curve──┴───edge─→  s
```

Apple's piecewise construction has trapezoidal curvature:

```
κ(s) ↑                  Apple / Figma
 1/R ┤         ┌────────────┐               ← arc segment
     │        ╱              ╲              (constant κ = 1/R)
     │       ╱                ╲
   0 ┤──────┘                  └──────      ← straight edges
     └─edge─┴─B─┴── arc ──┴─B─┴─edge─→  s
```

The arc segment carries curvature exactly `1/R` for its entire length. No superellipse, for any `n`, has a flat region of constant non-zero curvature; that is a property of the family. The two curve families are distinguishable by their second-derivative profiles, not by their boundary points.

This is the precise sense in which the Apple / Figma family is not in the superellipse family. The folklore exponent `n ≈ 5` is the single-parameter superellipse that minimises L² area mismatch against the iOS icon mask (see Swanson's GA survey and Rosenfeld's pixel measurement in *How the formula was decoded* above), not a mathematical equivalence. The fit residual never reaches zero, because the two curvature topologies are incompatible. Tuning `n` further does not help, because the bump-vs-plateau distinction is invariant under any reparameterisation of `n`.

### The asymmetry

The construction above is symmetric: the two Bézier shoulders mirror exactly across the 45° bisector. [Manfred Schwind's `CGPath` extraction](https://web.archive.org/web/20221217211041/http://www.mani.de/backstage/?p=483) of `UIBezierPath(roundedRect:cornerRadius:)`, the on-device routine Apple uses to render `.continuous` corners, shows that Apple's actual path is not symmetric. One shoulder carries a vestigial straight segment of length `≈ 0.05·R` between its Bézier and the arc. Daniel Furse, [reproducing the extraction in *Desperately Seeking Squircles*](https://www.figma.com/blog/desperately-seeking-squircles/) (Figma blog, 2018), calls this "a minuscule straight segment which clearly doesn't belong". A clean symmetric closed-form construction either includes such a segment on both sides or neither; Apple's includes it on one.

This is the most direct evidence that Apple's path is not the output of the four-constraint closed-form construction above. The minimum closed-form model that fits Apple's extracted path needs seven parameters (three per shoulder plus the arc angle), one of which is the spurious straight-segment length on the "buggy" side. Figma chose to drop the artefact when reimplementing the family (Furse's "without the quirks"), which is why Figma's curve is symmetric and Apple's is not. At icon scale the visual difference is sub-pixel; [Liam Rosenfeld's measurement](https://liamrosenfeld.com/posts/apple_icon_quest/) at `1024 × 1024` shows it as measurable but visually imperceptible, preserved across every iOS version from 7 through at least 18, and very likely 26, modulo the retuned constants noted above.

### Why this matters for the `corner-shape: squircle` spec

CSS `corner-shape: squircle` is defined by the [css-borders-4 spec](https://drafts.csswg.org/css-borders-4/#corner-shape), with `superellipse(K)` defined by

```
∣x / a∣^(2^K) + ∣y / b∣^(2^K) = 1
```

so `superellipse(infinity)` is a literal square, and the spec binds the keyword `squircle` to `superellipse(2)`, giving exponent `2² = 4`. By the curvature-topology argument above, the curve has unimodal `κ(s)` for any `K`, including the spec's `K = 2` and the `K = log₂(5) ≈ 2.322` value that approximates the iOS folklore `n ≈ 5`. No setting of the `superellipse()` `K` parameter produces a flat curvature plateau. The spec is mathematically self-consistent in producing a superellipse and inconsistent with reproducing Apple's iOS shape; those are two different goals, and the spec optimised for the first.

The standardisation history is traceable through public discussion:

- [csswg-drafts #6296](https://github.com/w3c/csswg-drafts/issues/6296): original 2021 request to add squircle/superellipse to css-backgrounds.
- [csswg-drafts #10993](https://github.com/w3c/csswg-drafts/issues/10993): Fernando Serboncini's October 2024 proposal that became the current spec. This is the working thread where the `2^K` parameterisation was debated and adopted.
- [csswg-drafts #11609](https://github.com/w3c/csswg-drafts/issues/11609): WG resolution on the `superellipse()` parameter range.
- [Lea Verou's pre-spec corner-shape demo](https://projects.verou.me/corner-shape/): an SVG prototype that predates the property.
- [Noam Rosenthal, *The corner cases of implementing CSS corner-shape in Blink*](https://developer.chrome.com/blog/implementing-corner-shape) (Chrome Developers blog, Feb 2026): the implementer's writeup, explaining why the `2^K` form was chosen, how interpolation behaves, and the open questions for the next revision.
- [Chrome Platform Status #5357329815699456](https://chromestatus.com/feature/5357329815699456): shipped in Chrome 139.
- [Mozilla Bugzilla #1726232](https://bugzilla.mozilla.org/show_bug.cgi?id=1726232): Firefox tracking bug, with [#2005007 (parsing, ASSIGNED)](https://bugzilla.mozilla.org/show_bug.cgi?id=2005007) and [#2035317 (rendering, ASSIGNED)](https://bugzilla.mozilla.org/show_bug.cgi?id=2035317) split out.
- [WebKit standards-positions #229](https://github.com/WebKit/standards-positions/issues/229): Safari position.
- [MDN `corner-shape`](https://developer.mozilla.org/en-US/docs/Web/CSS/corner-shape) and [MDN `superellipse()`](https://developer.mozilla.org/en-US/docs/Web/CSS/superellipse): current reference docs.

None of these threads claim the spec reproduces Apple's iOS shape. The spec's stated goal is a single closed-form superellipse with full interpolation, which is a more general target than matching Apple's continuous-curvature mask.

---

## How Figma does it

Daniel Furse's [Desperately Seeking Squircles](https://www.figma.com/blog/desperately-seeking-squircles/) (2018) is the canonical writeup. Figma's smoothing is the same construction family as Apple's: cubic Bézier shoulders bracketing a central circular arc, with `G2` continuity at the joins. The differences are deliberate.

Figma exposes a single smoothing parameter `ξ ∈ [0, 1]`. If a corner of radius `R` with smoothing `ξ` consumes a length `p` of the edge, then

```
p = (1 + ξ) · R
```

(`ξ = 0` reproduces a circular arc; `ξ = 1` is the maximum-smoothness Figma squircle.) The remaining arc subtends `90 · (1 − ξ)` degrees, and the Bézier control points sit so curvature is `0` at the edge join and `1/R` at the arc join. MartinRGB's [Figma_Squircles_Approximation](https://github.com/MartinRGB/Figma_Squircles_Approximation) reverse-engineered the exact constants from Figma's exported SVG; they are not free parameters but trig outputs of the construction.

Why Figma did *not* clone Apple's exact mask, in Furse's words:

- Apple's path is *"not a single closed-form expression"* and contains the bug-side asymmetry above.
- It *"abruptly changes from the squircle we're focusing on to a totally different sort of shape"* when the rectangle's aspect ratio flattens. Apple's curve does not degrade gracefully.
- It is fixed: there is no smoothing parameter, so there is nothing to interpolate against an ordinary circular arc.

Figma wanted a continuous family from circular (`ξ = 0`) to maximally smooth (`ξ = 1`), so they reimplemented the *family* without the quirks. Furse marks `ξ ≈ 0.6` as the iOS preset and notes it *"just about nails the iOS shape"*, *"almost close enough to put in front of our users"*. The two curves are visually indistinguishable at icon scale; superimposed at 1024 px they show sub-pixel differences near the apex, attributable to Apple's asymmetry.

---

## How Sketch does it

Sketch shipped *Smooth Corners* in [version 47, March 2018](https://www.sketch.com/blog/introducing-libraries-and-smooth-corners-in-sketch-47/) as a **binary toggle**, no parameter. The original blog post talks about *"curvature continuity"* and the iOS look but never names the construction, never says "superellipse", and never claims pixel-equivalence with iOS. The 2022 follow-up [Behind the scenes of corners](https://www.sketch.com/blog/behind-the-scenes-corners/) is a UX retrospective and likewise discloses no maths.

The widespread claim that "Sketch uses a superellipse" is community folklore, not vendor-confirmed. The historical lack of a smoothing slider was consistent with a fixed-exponent superellipse (which has no parameter), and MartinRGB's companion repo `sketch-smooth-corner-web` treats Sketch's curve as a Lamé-style superellipse, but neither is a primary source.

### Sketch 2026.1 ("Dublin", April 2026)

Sketch shipped a major corners update in [version 2026.1](https://www.sketch.com/changelog/mac/) on 7 April 2026 (patch 2026.1.1, 15 April). Three changes are relevant here:

- A **0 to 100 smoothness slider** in the Inspector. The [Corners doc](https://www.sketch.com/docs/symbols-and-styles/styling/corners/) phrases it as *"lower values keep corners closer to a standard rounded arc, while higher values spread the curve further for a softer, more continuous shape."* This makes the feature parametric, like Figma's `ξ`, instead of a binary toggle. Sketch does not publish the numeric mapping, so it is not safe to assume `slider 60 ≈ Figma 0.6`.
- A new **"Max" corner mode** that pins the radius to half the short side as the layer resizes: *"a capsule stays a capsule at any size."*
- Smooth corners now *"work on any angle and adapt automatically when a shape lacks room for a full smooth curve,"* explicitly called out for **squircles, capsules, and corners greater than 90°**. See the next section.

The Dublin announcement does not name the underlying construction (no mention of superellipse exponent, no mention of Bézier shoulder length), does not say whether the original 2018 curve was preserved or replaced, and does not compare against Figma. The "uses a superellipse" claim remains folklore even after the slider shipped.

No vendor-published Sketch-vs-Figma-vs-Apple comparison exists. Third-party measurements (e.g. [Liam Rosenfeld's *Quest for the Apple Icon Shape*](https://liamrosenfeld.com/posts/apple_icon_quest/)) conclude Apple's mask is in neither family: neither a pure superellipse nor a pure Bézier squircle but a hand-tuned PDF path. Categorical claims that one tool is "closer to iOS" are not supported by published measurement.

---

## `corner-shape`

### Spec status

Defined in [CSS Borders and Box Decorations Module Level 4](https://drafts.csswg.org/css-borders-4/), W3C Working Draft. Not yet Candidate Recommendation; syntax may still shift. The named shapes (`round`, `squircle`, `bevel`, `scoop`, `notch`, `square`) and the `superellipse()` function have been stable since the Blink intent to ship.

### Browser support (April 2026)

| Engine              | Status                                                              |
|---------------------|---------------------------------------------------------------------|
| Blink (Chrome/Edge) | Shipped in 139, August 2025. Desktop, Android, WebView.             |
| WebKit (Safari)     | No stable support through Safari 26.2. Experimental flag in STP.    |
| Gecko (Firefox)     | No implementation. Mozilla [standards-position #823](https://github.com/mozilla/standards-positions/issues/823) open. |

References: [Chrome Platform Status feature 5357329815699456](https://chromestatus.com/feature/5357329815699456), [Blink Intent to Ship](https://groups.google.com/a/chromium.org/g/blink-dev/c/OoX4xjqSPt4), [Chrome for Developers: implementing corner-shape in Blink](https://developer.chrome.com/blog/implementing-corner-shape). Proposed for [Interop 2026](https://github.com/web-platform-tests/interop/issues/1048).

### Syntax

`corner-shape` modifies the path that `border-radius` already defines. Without `border-radius`, `corner-shape` has no effect.

```css
.card {
  border-radius: 32px;
  corner-shape: squircle;
}

/* 1-4 value form, same corner order as border-radius */
.mixed { corner-shape: squircle bevel scoop round; }

/* Longhands for one corner */
.one { corner-top-left-shape: squircle; }

/* The underlying function */
.tune { corner-shape: superellipse(1.4); }
```

### What `superellipse()` actually computes

The function argument is **not** the superellipse exponent. The spec defines the curve as

```
x^(2^K) + y^(2^K) = 1
```

where `K` is the `superellipse(K)` argument. The conventional exponent `n = 2^K`. The form was chosen so equal CSS steps feel perceptually equal: `superellipse(0)` is a bevel, `superellipse(1)` is a circle, `superellipse(2)` is a squircle, with concave shapes mirroring at negative `K`.

| Keyword    | `superellipse()` | Exponent `n = 2^K` | Meaning                                        |
|------------|------------------|--------------------|------------------------------------------------|
| `square`   | `superellipse(infinity)` | ∞          | Sharp corner even when `border-radius` is set  |
| `squircle` | `superellipse(2)`  | **n = 4**        | "The squircle", superellipse with n = 4       |
| `round`    | `superellipse(1)`  | n = 2            | Plain circular arc                             |
| `bevel`    | `superellipse(0)`  | n = 1            | Straight 45-degree cut                         |
| `scoop`    | `superellipse(-1)` | concave, n = 0.5 | Concave curve                                  |
| `notch`    | `superellipse(-infinity)` | ∞ concave | Concave straight cut                           |

Blink approximates the curve with **two cubic Béziers per corner** (one per half-corner), with control points

- `P0 = (0, 1)`
- `P1 = (a, 1)`
- `P2 = (0.5^(1/n) − b, 0.5^(1/n) + b)`
- `P3 = (0.5^(1/n), 0.5^(1/n))`

where `a` and `b` come from a 7-coefficient polynomial fit to `n` (chrome-developers post). No explicit error bound is published, but for `n` in the practical UI range (2 to 10) the approximation is visually indistinguishable from the true superellipse.

For interpolation, the spec normalises `K` perceptually rather than linearly (§3.9.6) so that `round` ↔ `squircle` at `t = 0.5` lands at the perceived midpoint, not at `K = 1.5`.

### How `corner-shape: squircle` relates to iOS and to Figma

This is where the page used to mislead readers, and the maths above explains why.

`corner-shape: squircle` is a true superellipse with exponent **n = 4**. The iOS folklore exponent is **n ≈ 5** (Marc Edwards' visual fit). To approximate the folklore Apple value with `superellipse()`, the argument is `K = log₂(5) ≈ 2.322`, not `2`. To approximate the often-cited "n ≈ 5.2", `K ≈ 2.378`. So even in the superellipse family, Chromium's preset is *flatter-sided* than the visual-fit iOS value, and noticeably less square-shouldered than the Apple icon at large sizes.

But the more important point is that **Apple's actual shape is not in the superellipse family at all** (per the iOS section above). It is a piecewise Bézier + arc construction. So `corner-shape: squircle` is not an approximation of Apple in the same sense Figma is; it is a *different curve family that happens to share the marketing word.* When designers compare a Chromium `corner-shape: squircle` build against a Figma mock or an iOS device, they are comparing three curves from two families. The Figma curve and the iOS curve are in the same family (Bézier shoulders + arc) and look near-identical at `ξ ≈ 0.6`. The CSS curve is a superellipse with a smaller exponent than the iOS folklore value and a different construction than the iOS reality, and it looks demonstrably different at any radius large enough to read.

`superellipse(K)` is still the right primitive for many uses: it gives concave shapes (`scoop`, `notch`), perceptually-uniform interpolation, and a continuous family from concave through bevel through squircle through square. It is the wrong tool when the brief is "match Figma" or "match iOS".

### What composes with the shape

`corner-shape` modifies the element's rendered path directly, so the following follow the shape natively:

- `background` colour and image
- Painted `border` (all styles, including `double`, `dashed`, `groove`)
- `outline`
- `box-shadow`: casts a shadow in the actual shape, no replacement needed
- `overflow: hidden` and `overflow: clip`
- `backdrop-filter`

Nothing has to be re-implemented. `corner-shape` is `border-radius` with an additional shape parameter.

### Limitations

- **Browser support is Chromium-only.** On Safari and Firefox, corners fall back to circular arcs silently. Acceptable as progressive enhancement. Not acceptable as a primary visual signature on cross-browser UI.
- **No polyfill worth shipping.** The property modifies the painted path inside the browser compositor. A JS polyfill would have to re-implement rendering per element, at which point a JS squircle library is the simpler choice.
- **`squircle` is not Figma's squircle and not iOS's squircle.** See the maths above. Designers comparing a Chromium render against a Figma mock or an Apple device will see the difference.
- **Animation is defined but not yet smooth in every case.** Numeric within the same keyword family, discrete otherwise. `round` ↔ `squircle` works. `bevel` ↔ `notch` does not interpolate smoothly (both resolve to straight cuts).
- **Per-corner tuning uses longhands.** `corner-top-left-shape`, `corner-top-right-shape`, `corner-bottom-right-shape`, `corner-bottom-left-shape`, or the 1-4 value shorthand. Fine for practical use, verbose for heavy per-corner smoothing work.

---

## JS/SVG squircle libraries

Libraries in this family include `@lisse/*`, [`figma-squircle`](https://github.com/phamfoo/figma-squircle), [`@squircle-js/react`](https://www.npmjs.com/package/@squircle-js/react), and Houdini paint worklets like [`smooth-corners`](https://github.com/wopian/smooth-corners). All descend from MartinRGB's [reverse-engineering of Figma's algorithm](https://github.com/MartinRGB/Figma_Squircles_Approximation), which traces back to Manfred Schwind's CGPath extraction of Apple's iOS path.

### How they work

Each library generates an SVG path `d` string from Figma's smoothing formula, then applies it in one of three ways:

- As `clip-path: path("...")` on the target element (Lisse, figma-squircle, @squircle-js).
- As an SVG `<path>` inside an `<svg>` overlay for borders and shadows (Lisse's approach for effects, see [[How It Works]]).
- As the `mask-image` from a Houdini paint worklet (smooth-corners, css-houdini-squircle). Chromium-only and superseded by `corner-shape`.

Lisse's low-level API is framework-agnostic and DOM-free:

```ts
import { generatePath, generateClipPath } from "@lisse/core";

generatePath(200, 120, { radius: 24, smoothing: 0.6 });
// => "M 0 24 C 0 14.4 ... Z"

generateClipPath(200, 120, { radius: 24, smoothing: 0.6 });
// => 'path("M 0 24 C 0 14.4 ... Z")'
```

The `smoothing` parameter is Figma's `ξ` exactly, from `0` to `1`. See [[Smooth Corners]] for full parameter treatment and [[How It Works]] for the rendering pipeline.

### Where Lisse sits in the picture

Lisse implements Figma's algorithm verbatim: same `p = (1 + ξ) · R` shoulder length, same `90 · (1 − ξ)` residual arc, same trig for the Bézier control points (see `packages/core/src/corner-params.ts` and `packages/core/src/draw.ts`).

That is the *same construction family* as Apple's `cornerCurve = .continuous` (cubic Bézier shoulders bracketing a circular arc, `G2`-continuous at the joins). It is in a *different family* from CSS `corner-shape: superellipse()`. So:

- For "match what designers drew in Figma": Lisse is bit-identical. CSS `corner-shape: squircle` is a different curve (true superellipse with n = 4) and will look subtly off in side-by-side review.
- For "match what users see on iOS": Lisse at `smoothing ≈ 0.6` lands where Figma lands, visually indistinguishable from `cornerCurve = .continuous` at icon scale, with sub-pixel deviations at very large sizes attributable to Apple's asymmetry. CSS `corner-shape: squircle` is a different curve family and will not look the same. To approximate the *folklore* iOS exponent in CSS, the closest superellipse is `corner-shape: superellipse(2.32)`, which is still a different family from Apple's actual mask but at least the right ballpark exponent.
- For concave, bevelled, or notched corners: `corner-shape` is the right tool. Lisse does not do these.

### Advantages over `corner-shape`

- **Same curve family as Apple's `.continuous`, same construction as Figma.** The shape readers see in design tools matches the shape the browser paints.
- **Cross-browser parity today.** Safari, Firefox, and Chromium render identically, because the shape is an SVG path in every engine.
- **Continuous smoothing parameter.** `corner-shape: squircle` is a preset in a different curve family. `smoothing: 0.45` is the Figma knob.
- **Per-corner smoothing and radius in a single object.** `{ topLeft: { radius: 40, smoothing: 1 }, topRight: 10, bottomRight: 0, bottomLeft: 20 }` does what four `corner-*-shape` longhands plus four `border-*-radius` declarations would need.
- **Integrated border and shadow effects that trace the exact shape.** Lisse's inner, outer, and middle borders, its gradient borders, and its multi-layer drop and inner shadows all follow the squircle path. See [[Border Effects]] and [[Shadow Effects]].

### Limitations

Applies to `@lisse/*` unless noted; most apply to every library in this family.

- **`clip-path` clips `box-shadow`.** A raw `clip-path: path(...)` element casts no shadow. Lisse renders shadows as a sibling SVG with `feGaussianBlur` on the same path, positioned behind the element in its own stacking context. See [[How It Works]] and [[Shadow Effects]].
- **Painted CSS `border` is clipped to nothing.** The library replaces the border with an SVG stroke on the path. Per-side border widths and colours cannot be expressed on a single continuous path. `border-image` is not parseable from `getComputedStyle`. See [[Limitations]].
- **`ResizeObserver` is required.** The path is size-dependent. Lisse uses a shared observer with `requestAnimationFrame` batching, one callback per frame regardless of how many elements resized.
- **SSR needs a known width and height.** Lisse exposes `@lisse/core/path` for DOM-free generation when dimensions are known ahead of time. Otherwise the path is generated on mount. See [[SSR Support]].
- **CSS transitions on `border-radius` do not animate.** The path is regenerated per frame rather than interpolated by CSS. Drive the radius through framework state, or use `border-radius` alone for animated radii.
- **`outline` and `:focus-visible` rings still follow the rectangle.** Stroke a focus ring on the SVG path, or accept the rectangular outline for focus only.
- **Wrapper `<div>` in the React and Vue components can affect flex and grid layout.** Skip the component and use the hook, composable, or action directly (see [[Which API Should I Use]]).
- **Bundle cost.** `@lisse/core` is ~5-6 kB gzipped. `@squircle-js/react` is ~2 kB. `figma-squircle` is similar.
- **No concave shapes.** `corner-shape: scoop` and `notch` have no Lisse equivalent.
- **`corner-shape` fixes the composition problems by moving the shape into layout.** JS libraries cannot do this; the shape lives in the DOM, not in the browser's box model.

### When a JS library is still the right choice

- Safari and Firefox users must see the same corner as Chromium users today.
- The design system requires Figma parity (which is also the closest available match to Apple's `.continuous`) rather than a different-family keyword approximation.
- The page needs features beyond the shape itself: gradient borders that trace the curve, multi-layer shadows that spread correctly, borders with `groove` or `ridge` styles. See [[Border Effects]], [[Gradient Borders]], [[Multiple Shadows]].

---

## Smoothing capsules and pills

A capsule (stadium) is a rectangle whose corner radius equals half its short side, so the two short ends are full semicircles. Smoothing a capsule is a different geometry problem from smoothing a normal corner: there is no straight edge on the short-end side for a Bézier shoulder to splice onto, because the entire end is the curve. A naive smoothing implementation runs out of edge budget and falls back to a circular semicircle.

Different tools handle this differently:

- **Figma** caps out. Once the radius saturates at half the short side, smoothing stops taking effect and the ends revert to circular semicircles. This is well known in the community (see the Figma forum threads in the sources). It is consistent with Figma's `p = (1 + ξ) · R` formula collapsing when there is no remaining straight edge to consume.
- **Sketch 2026.1 (Dublin)** smooths capsules. The release notes call this out explicitly. Geometry undocumented.
- **CSS `corner-shape`** smooths capsules implicitly. When `border-radius` saturates, each corner is still drawn as its own superellipse arc within its quadrant, so a saturated `corner-shape: squircle` produces two squircle ends rather than two true semicircles. Free in the construction, no special case.
- **iOS / Apple components.** SwiftUI's `Capsule` ships an opt-in continuous variant: `init(style: RoundedCornerStyle = .circular)`, where `.continuous` requests "continuously varying" curvature (Apple Developer documentation, available since iOS 13). The default style is `.circular`, but the type explicitly carries a smoothed mode, so the claim that the shape is "defined as semicircles" overstates the case. Apple has not documented any first-party control (search field, segmented control, capsule buttons) as using `.continuous`, and visual teardowns generally show plain semicircular ends. Third-party reverse-engineering of the Dynamic Island reports a superellipse rather than a stadium, but Apple has not commented.
- **Lisse** smooths capsules. When a squircle's radius saturates the short axis, Lisse draws each end as a single continuous cap: one Bézier shoulder on the long-edge side of each quarter — the same `p = (1 + ξ) · R` shoulder as an ordinary corner — followed by a circular arc that sweeps `90° − 45°·ξ` to the cap's midline. The two quarters meet at the midline with a vertical tangent, so the cap stays truly circular through its middle while the long flat edge takes up all the smoothing. Higher smoothing spreads the curve further along that flat edge, exactly as it does on a normal corner; the visible result is a smoothed capsule, not a bare semicircle. The construction is reverse-engineered from a Sketch smoothed-capsule export corpus (a 300×100 capsule sampled at every smoothing value) and matches it to within 0.014 px. Lisse also does something none of the others here do: it blends continuously between an ordinary rounded rectangle and a capsule. For sizes whose short side sits strictly between `2R` and `2(1 + ξ)·R`, each corner's shoulders shrink smoothly as the edge runs out of room, so resizing a shape through the capsule limit moves the outline continuously instead of snapping between two modes. Whether Sketch's own in-between shapes trace the same interpolation isn't yet confirmed — that's waiting on further exports — but the blend is exact at both ends and continuous throughout. See [[Smooth Corners]] for the full treatment.

---

## Comparison

The **Winner** column marks the option that actually wins the row, not the option this wiki would prefer. "Native CSS" means both `border-radius` and `corner-shape` tie. `N/A` means the row is descriptive with no winner.

| Concern                                      | `border-radius` | `corner-shape`           | JS/SVG (Lisse, etc.) | Winner |
|----------------------------------------------|-----------------|--------------------------|----------------------|--------|
| Curve family                                 | Circular arc    | Superellipse (Lamé)      | Bézier shoulders + arc (Figma/Apple family) | N/A |
| Browser support, April 2026                  | Everywhere      | Chromium 139+            | Everywhere with JS   | `border-radius` |
| JS required                                  | No              | No                       | Yes                  | Native CSS |
| Same family as Apple `.continuous`           | No              | No                       | Yes                  | Lisse |
| Pixel match with Figma                       | No              | No                       | Yes                  | Lisse |
| Continuous smoothing knob                    | N/A             | Via `superellipse()`     | Yes, 0 to 1          | `corner-shape`, Lisse |
| Concave shapes (`scoop`, `notch`)            | No              | Yes                      | No                   | `corner-shape` |
| Smoothed capsules (saturated radii)          | N/A (no smoothing) | Yes (implicit)        | Yes, visibly smoothed (Sketch-corpus-verified), plus continuous rect→capsule blend | Lisse, `corner-shape` |
| `box-shadow` follows shape                   | Yes             | Yes                      | Only via library shadow system | Native CSS |
| `overflow: hidden` clips to shape            | Yes             | Yes                      | No (`clip-path` clips direct children only) | Native CSS |
| Painted border follows shape                 | Yes             | Yes                      | No (library stroke instead) | Native CSS |
| CSS transition of radius                     | Smooth          | Smooth within shape      | Per-frame regeneration | `border-radius` |
| Works without DOM (SSR)                      | Yes             | Yes                      | Needs width and height | Native CSS |
| Bundle cost                                  | 0               | 0                        | 2-6 kB               | Native CSS |
| Extra DOM nodes per element                  | 0               | 0                        | 1-2 SVGs, plus wrapper if used | Native CSS |

Read the table as a decision matrix, not a scoreboard. Lisse wins on **curve fidelity** (Apple's family, Figma pixel-match, smoothing knob) and now smooths capsules too: a saturated radius renders as a visibly smoothed cap matching Sketch's construction, and Lisse uniquely blends continuously between an ordinary rounded rectangle and a capsule, so resizing through the capsule limit stays smooth rather than popping. (Whether Sketch's own in-between shapes trace the same interpolation is still to be confirmed against further exports; the blend is exact at both ends regardless.) `corner-shape` wins on **feature range and native composition** (concave shapes, shadow/border/overflow all following the shape, zero bundle cost, visibly smoothed capsules) wherever Chromium is the target. `border-radius` wins on **reach and animation** and is the right answer whenever a circular arc is acceptable. Which row matters depends on the brief.

---

## When to pick which

- **Small radii, universal support, zero cost.** Use `border-radius`. `50% / 50%`, `border-radius: 9999px`, and the `X / Y` syntax cover a large share of real-world corner cases without a library.
- **Concave or bevelled corners, or progressive-enhancement softness on Chromium.** Use `corner-shape`. Just be honest with designers that `squircle` is a different curve family from Figma and from iOS, not a closer rendering of either.
- **Design-system parity with Figma, the closest available match to Apple's `.continuous`, uniform rendering across Safari, Firefox, and Chromium today, or border and shadow effects that must trace the exact shape.** Use a JS library. Lisse is built for this case. `figma-squircle` and `@squircle-js/react` cover shape-only cases more cheaply.
- **Houdini paint worklets.** Skip for new work. Only Chromium ever shipped the Paint API, and `corner-shape` now covers the same ground natively in those browsers.

Projects with long lifespans should plan to keep JS squircles for designs that require Figma/Apple-family rendering, and reach for `corner-shape` when its curve family (superellipse, plus concave shapes) is what the design actually wants. The two are not interchangeable, and this is more obvious once you stop treating "squircle" as a single shape.

---

## Sources

### Specs and browser implementation

- [CSS Borders and Box Decorations Module Level 4](https://drafts.csswg.org/css-borders-4/) (W3C Working Draft)
- [MDN: corner-shape](https://developer.mozilla.org/en-US/docs/Web/CSS/corner-shape)
- [MDN: superellipse()](https://developer.mozilla.org/en-US/docs/Web/CSS/superellipse)
- [Chrome Platform Status: Corner shaping](https://chromestatus.com/feature/5357329815699456)
- [Blink Intent to Ship: CSS Corner shaping](https://groups.google.com/a/chromium.org/g/blink-dev/c/OoX4xjqSPt4)
- [Chrome for Developers: implementing corner-shape in Blink](https://developer.chrome.com/blog/implementing-corner-shape)
- [Mozilla standards-positions #823](https://github.com/mozilla/standards-positions/issues/823)
- [csswg-drafts#10653: corner-smoothing option for border-radius](https://github.com/w3c/csswg-drafts/issues/10653)
- [web-platform-tests/interop#1048: CSS corner-shape](https://github.com/web-platform-tests/interop/issues/1048)

### Apple's actual construction (reverse-engineered)

- [Mike Swanson: Unleashing genetic algorithms on the iOS 7 icon](https://blog.mikeswanson.com/unleashing-genetic-algorithms-on-the-ios-7-icon/) (2013)
- [Cocoanetics: The iOS 7 Icon "Squircle"](https://www.cocoanetics.com/2013/06/ios-7-icon-squircle/) (2013, summarising Marc Edwards' visual fit)
- [Apple: `CALayer.cornerCurve` documentation](https://developer.apple.com/documentation/quartzcore/calayer/cornercurve)
- [Open Radar 44420870: `_continuousCorners` private flag](https://openradar.appspot.com/44420870)
- [Liam Rosenfeld: My Quest for the Apple Icon Shape](https://liamrosenfeld.com/posts/apple_icon_quest/)

### Figma and Sketch

- [Daniel Furse: Desperately Seeking Squircles](https://www.figma.com/blog/desperately-seeking-squircles/) (Figma, 2018)
- [Sketch: Introducing Libraries and Smooth Corners in Sketch 47](https://www.sketch.com/blog/introducing-libraries-and-smooth-corners-in-sketch-47/) (2018, original binary toggle)
- [Sketch: Behind the scenes of corners](https://www.sketch.com/blog/behind-the-scenes-corners/) (2022)
- [Sketch Mac changelog](https://www.sketch.com/changelog/mac/) (Dublin 2026.1, slider + capsule support)
- [Sketch: Corners docs](https://www.sketch.com/docs/symbols-and-styles/styling/corners/)
- [Figma forum: Applying corner smoothing to a pill shape](https://forum.figma.com/ask-the-community-7/applying-corner-smoothing-to-a-pill-shape-38029)
- [Figma forum: Corner smoothing on pills](https://forum.figma.com/ask-the-community-7/corner-smoothing-on-pills-13144)

### Background and approximations

- [Arun Venkatesan: The secret formula for Apple's rounded corners](https://arun.is/blog/apple-rounded-corners/) (design commentary, not a measurement source)
- [John D. Cook: Squircle curvature](https://www.johndcook.com/blog/2018/02/13/squircle-curvature/)
- [Superellipse: Wikipedia](https://en.wikipedia.org/wiki/Superellipse)
- [MartinRGB/Figma_Squircles_Approximation](https://github.com/MartinRGB/Figma_Squircles_Approximation)
- [phamfoo/figma-squircle](https://github.com/phamfoo/figma-squircle)

---

## See also

- [[How It Works]]: rendering pipeline, clip-path, SVG overlays, `ResizeObserver` management
- [[Limitations]]: full list of Lisse's known limitations and why each exists
- [[Smooth Corners]]: the smoothing algorithm and per-corner configuration
- [[SSR Support]]: server-side and DOM-free path generation
