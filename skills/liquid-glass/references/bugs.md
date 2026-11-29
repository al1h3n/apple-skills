# Bugs we shipped, and how not to

Every entry happened in a real app built on Liquid Rust (Concierge, 2026-10 → 11) and cost a round of
"it still looks wrong". Read this before writing CSS near glass, before restyling a kit component,
and before saying a visual fix is done. Each entry: **what you see → why → do instead → check**.

## Before you start: the five habits

1. **Use the kit as the showcase does** (`components-web.md`). Default looks, same props. A
   "nicer" variant of your own is the most common source of the bugs below.
2. **Glass is the engine's; CSS only paints *on* it.** Never add your own blur, rim, bevel,
   inset shadow or border to engine glass. Change the material with `tuning`.
3. **One shape.** Anything you paint on glass takes the engine's outline (`::before` gets it
   automatically, see §1). If you can see two edges at a corner, something is drawing its own.
4. **Check at device pixels, not by eye on a scaled screenshot.** Crop one corner, toggle your
   change, diff the pixels (§ "How to check").
5. **Check where it runs**: the desktop webview (WebView2 / WKWebView) at the real scale, light
   and dark, over a bright and a dark backdrop, Reduce Transparency on and off.

## 1. Glass and shape

**1.1 A light sliver or a second, tighter corner around a fill on glass.**
Why: the engine draws Figma-smoothed ("continuous") corners that start curving 1.6 × the radius
along each edge; CSS `border-radius` + `corner-shape: superellipse(…)` at the same radius is
squarer. A fill (`::before`) painted with the CSS corner leaves the glass showing past it.
Do: paint fills on the glass's `::before`; liquid-rust-web writes the engine's exact outline to
`--lg-outline` (`path(…)`) and base.css clips `.lg[data-lg-renderer='engine'][data-lg-shape='rounded']::before`
to it. A layer elsewhere: `clip-path: var(--lg-outline)` on it, same box as the glass. Never tune
`corner-shape` numbers to "get closer"; they can't match.
Check: crop a corner with the clip on and off; off shows two edges, on shows one.

**1.2 A grey band with other corners inside a dark panel.**
Why: Clear glass bends a ~30 pt band along its edge (profile 2). Under a near-opaque fill (Siri's
black panel) that band pulls the bright backdrop in from outside; its inner edge is a second
rounded rectangle.
Do: `tuning: 'thinRim'` (10 pt, profile 4) for glass under an opaque or dark fill.

**1.3 "Fixing" 1.2 with an inset shadow or an edge gradient.**
Why: an `inset` box-shadow's inner edge is yet another rounded rectangle, smaller and squarer.
Do: never; fix the material (1.2).

**1.4 A card on glass looks unblurred, "no glass at all".**
Why: Clear's frost is 1.6 pt (a σ of 0.67 px): the backdrop shows sharp under text.
Do: rows of text on Clear get frost: `tuning: { ...tunings.thinRim, frost: 16 }` (Apple's panel
thickness). Or use `kind: 'panel'`.

**1.5 A ring with a smaller disc inside a small round button (CSS lens).**
Why: a 16 px bevel on a 44 px circle bends almost the whole face.
Do: CSS lens bevel ≤ about a third of the radius: 8 px for 44 px controls, 14 px menus, 20 px
sheets. Name them once (`lenses.control` …).

**1.6 The black layer stays put while its glass swells or springs in; grey band around it.**
Why: the engine moves the drawn glass (`--lg-sx/sy/dx/dy`), not the element.
Do: insets of a layer on glass follow those variables (see Concierge's `.siri::before`), or put
content in `[data-lg-content]`, which the kit moves.

**1.7 Clear glass dims the whole wallpaper.**
Why: Clear dims a bright backdrop by up to 35 % so white labels read; on a full-page panel
that is the whole page.
Do: a panel with its own dark fill: `legibility: 'dark'`.

**1.8 A light theme paints rich cards white inside an always-dark panel.**
Why: the panel is dark in both schemes but its children followed the scheme.
Do: mark always-dark surfaces (`on-dark`, `data-ink="light"`) and let their children read it.

**1.9 A hole cut for a surface leaves a grey crescent at each corner.**
Why: the cut used circular arcs, the glass a continuous corner.
Do: cut with the engine's own outline (`smoothRectPath`, or the superellipse exponent the
engine reports in `Cover.exponent`).

**1.10 Glass in 3D, or glass over the page's own HTML, draws in the wrong place.**
Why: the engine refracts the layer's backdrop only, flat and under the DOM.
Do: `provideLayer(undefined)` around it so CSS draws it.

## 2. CSS around glass

**2.1 The frost "arrives late", or a backdrop-filter is missing.**
Why: Chromium drops `backdrop-filter` on a child of an element with `clip-path`, `mask` or
`opacity < 1` until those end.
Do: frost on the clipped element itself, or shapes from unclipped boxes.

**2.2 A whole `backdrop-filter` (frost included) silently does nothing.**
Why: `var(--lg-refract)` was unset (the lens skips glass over 480 × 480), which voids the whole
declaration.
Do: always give a fallback: `var(--lg-refract,)`.

**2.3 A hit area stops working after clipping.**
Why: `clip-path` clips hit-testing too; controls put their 44 pt finger area in `::after`.
Do: clip paint layers (`::before`), never `::after` or the control.

**2.4 Glass looks frosted on Windows though the code says Clear.**
Why: Windows reports Reduce Transparency whenever its Transparency effects are off.
Do: respect it; offer `reduceTransparency="off"` in settings with a word of why.

## 3. Components

**3.1 A slider (switch, segmented…) that doesn't look like the showcase.**
Why: a non-default look was chosen (`look="lens"`), colours overridden per component, or the
control rebuilt.
Do: the component as `components-web.md` writes it; the app's accent on `--lg-accent`.
Check: open the same component on `components.html` beside yours.

**3.2 Svelte freezes with `effect_update_depth_exceeded`.**
Why: an `$effect` read the layer's getters while calling into the core.
Do: `untrack` calls into the core.

**3.3 Opening a menu picks the row under the finger.**
Do: menus choose on release (`armAfterRelease`); keep it in your own surfaces.

**3.4 A menu or sheet vanishes instead of folding back into its button.**
Do: keep closing content mounted (`forceMount`).

**3.5 A switch shows through a menu that opened over its panel.**
Do: surfaces start at `overlayLevel(level)` (1000), never `level + SURFACE_STEP`.

## 4. The page around the kit (tips, popovers, windows)

**4.1 A tip wraps one word a line, or its key caps spill into a scrollbar.**
Why: (a) the code measured `offsetWidth` (rounded down: 71.19 → 71 px) and pinned it as the
width; (b) a percentage `min-width` on the label counts as 0 while the browser sizes the tip
and as the real width at layout; (c) a `popover` scrolls by default.
Do: size tips with `width: max-content` + a `max-width`; never pin a measured width; no
percentage min-widths inside shrink-to-fit boxes; `overflow: visible` on popovers that aren't
lists. Measure with `getComputedStyle(…).width` (fractional) when you must.
Check: a tip with a long label and key caps at the window's right edge, at 100 % and 125 % scale.

**4.2 A floating window blinks in screen recordings.**
Why: it hid itself from capture to read the desktop under it, ten times a second.
Do: capture once, build the backdrop from what shows around the window; never re-capture
while it is open.

## How to check a visual fix (do this before saying "fixed")

1. Render the exact screen the person saw, same backdrop (a bright one shows slivers best).
2. Crop one corner at device pixels (a 60 × 60 crop, "cropped, not magnified").
3. Toggle your change (a `<style>` that undoes it), crop the same rectangle again.
4. Diff the two: print both as a brightness grid. Two edges, a dark notch or a light band at
   the corner means it is not fixed. Count changed pixels: zero means your change didn't apply.
5. Repeat at the other corners and on every surface that shares the class.
6. Then look in the real app (the desktop webview), not only a browser tab.
