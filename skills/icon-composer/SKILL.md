---
name: icon-composer
description: Apple app icons and Icon Composer, current as of iOS / iPadOS / macOS / watchOS 27. Layered .icon model (background + max 4 groups of layers), every inspector field (Color, Liquid Glass, Composition) with options and defaults, appearances (Default, Dark, Mono → clear light/dark, tinted light/dark) and per-variant overrides, platform specs (1024 / 1088 / 800×480), artwork prep and export rules, HIG design rules, the 26 vs 27 finish (vertical light, crisp specular, refraction), measured glass finish and a generator recipe, and the editor's UX for building a clone (LIGMA). Use for "design / review an app icon", "Icon Composer", ".icon file", "glass icon", "dark / tinted / clear icon", "icon generator", "make my icon look like iOS 27".
---

# Icon Composer

Tags: **[HIG]** HIG App icons (rev. 2026-10-28). **[Doc]** "Creating your app icon using Icon Composer". **[IC]** Icon Composer app / product page. **[M]** measured on references. **[D]** derived.
Pairs with `liquid-glass` (`references/icons.md` = full recipe + LIGMA numbers) and `apple-ui`.

## 1. Model [HIG, Doc]

- Icon = **background** (fill: solid / gradient / automatic system light|dark; imported bg must be full-bleed, opaque) + **≤ 4 groups**, each = 1…n **layers** (one SVG/PNG each). Z order = sidebar order, bottom → top.
- Groups = the depth planes the system renders. Glass applies per group (Individual) or to the group as one object (Combined).
- System adds every effect live: specular, refraction, translucency, blur, shadow, mask. Static baked effects conflict with dynamic ones.
- One `.icon` file → all platforms, appearances, sizes. Xcode generates pre-27 / pre-26 bitmaps at build time. `.icon` in project replaces `AppIcon` asset catalog; App Icon field = file name without extension.
- Bitmap (PNG) icon instead: system segments it into 2 layers (fg / bg). Glass only on large simple shapes, never text / thin lines. Want control → ship `.icon`.

## 2. Specs [HIG]

| Platform | Canvas | Mask | Appearances |
|---|---|---|---|
| iOS, iPadOS, macOS | 1024×1024 px square | continuous rounded rect (concentric with device bezel) | Default, Dark, Clear light, Clear dark, Tinted light, Tinted dark |
| watchOS | 1088×1088 | circle | none |
| visionOS | 1024×1024, bg + 1–2 layers (image stack, not IC) | circle, embossed by alpha | none |
| tvOS | 800×480, 2–5 layers (image stack) | rounded rect, parallax; keep safe zone | none |

Colour spaces: sRGB, Gray Gamma 2.2, Display P3 (not visionOS). System scales down for Settings, notifications, Spotlight.

## 3. Artwork prep [Doc, HIG]

- Start from Apple Design Resources template (grid, shape, canvas). Else canvas = 1024 (1088 watch).
- Square, **unmasked** layers. Never export the canvas mask: pre-masked → jagged edges, broken specular.
- Primary content centred (masks and corner changes truncate edges; worst on circle platforms).
- **Vector SVG** preferred; text → outlines (SVG drops fonts). PNG only for mesh gradients / raster / unsupported SVG features.
- One layer per colour / element you want to vary per appearance or platform. Name with numbers back → front.
- Remove before export: blurs, shadows, specular, opacity, translucency, bg colours / gradients. Set them in IC.
- Import opaque, set transparency in IC (preview how transparency and effects interact).
- Hard, defined edges in foreground. No feather.

## 4. Design rules [HIG]

- Simple: one concept, few shapes. Simple bg (solid / gradient); canvas need not be filled.
- **Filled overlapping shapes** > outlines. Overlap + transparency + blur = depth (Photos petals).
- Vary foreground opacity for depth and life.
- Text only if essential (no "Play", "New", "For visionOS"); one mnemonic letter ok.
- Illustration > photo. No UI replicas, no screenshots, no Apple hardware replicas (copyrighted).
- No extremely thin strokes or sharp corners (lost at small sizes).
- Same features in every appearance; never swap elements per variant.
- Dark: from light icon, subdued, complementary colours, colour bg gives best contrast. Clear / tinted: even more subdued.
- Same design every platform. Alternate icons each need dark, clear, tinted variants; all pass App Review.
- watchOS: no black bg (lighten it). visionOS: no fake holes in bg (shadow + specular make them pop).
- Gradient bg must react well to system lighting.

## 5. Editor anatomy [Doc, IC 27 screenshots]

```
┌ sidebar ───────────┬ toolbar: [Effects ⊘][26][27] [bg colour well|bg image ▾ toggle] [grid ▦ ▾] [size: 1024pt 1x ▾ | Full size] [zoom 100% ▾] ┬ [Style ✎][Document 📄] ┐
│ ▢ icon name        │                                                                                                                │ inspector             │
│ ▾ 🗀 Group          │                 canvas: icon preview over simulated wallpaper / colour                                         │  Color      [All ▾]   │
│    ▦ layer   👁     │                                                                                                                │  Liquid Glass [All ▾] │
│ ▾ 🗀 Group          │                                                                                                                │  Composition [All ▾]  │
│ + −                │ bottom-left: platform pills (iOS, macOS · watchOS) + thumbnails │ bottom-right: Default · Dark · Mono thumbs │                       │
└────────────────────┴────────────────────────────────────────────────────────────────────────────────────────────────────────────────┴───────────────────────┘
```

- Sidebar: icon root, groups (disclosure), layers with thumbnail; hover shows eye (hide/show); hidden layer = eye-slash. `+` → New Image / New Group. Drag files in → layers in default group; drag folders → groups (alphabetical). Drag rows to reorder / regroup. Double-click rename. Context menu: Copy Style / Paste Style, actions.
- Canvas: click / drag graphics to move; ⌘-click or marquee multi-select (selection mirrored in sidebar); Esc clears; alignment guides while dragging; ↑/↓ = 1 pt nudge; gradient stop dots on layer for From / To positions. Arrange menu: Align, Distribute, Bring Forward, Send Backward.
- Numeric fields accept equations: `35*3`, `*2`.
- Document inspector: pick platforms (e.g. "iOS Only", watchOS off) → hides unused controls.
- Mono → Options: Light / Dark, Tinted on/off, tint colour sliders. Preview clear over own screenshot: Mono, Tinted off, Add Background.
- Toolbar only changes the simulated context, never the icon. 26 / 27 buttons compare generations; Effects off = flat.

## 6. Inspector fields [Doc, IC screenshots]

Selection = icon root, group or layer. Each section header has a scope pop-up: **All** (shows every override under its base value) or the appearance / platform selected in the canvas (controls then edit only that variant). Overrides: field menu → "Vary for Dark / Mono / iOS·macOS / watchOS"; remove with ×. Base value applies to every non-overridden variant. Color + Liquid Glass vary by **appearance**; Composition varies by **platform** (keeps appearance consistent, geometry per platform).

| Section | Field | Values |
|---|---|---|
| Color | Opacity | 0–100 % |
| | Blend Mode | Normal, Darken, Multiply, Plus Darker, Lighten, Screen, Plus Lighter … |
| | Fill | Automatic (from file), None, Solid (colour well + %), Gradient (From / To wells, each with %; swap arrows; stops draggable on canvas) |
| Liquid Glass (group) | Mode | Individual (each layer its own glass), Combined (group as one object) |
| | Specular | Off, Automatic (default; picks side from layer colours), Inside, Outside. Per-appearance overrides common (e.g. Mono: Outside) |
| | Blur | toggle + % (frosts layers below) |
| | Refraction ("Refractivity") | toggle + 2D pad: x = strength, y = height (e.g. 23 %, 14 %); lens-like at high values. No visible effect before 27 |
| | Translucency | toggle + % (e.g. 50) |
| | Shadow | Neutral (desaturated) or Chromatic (layer colour) + % (e.g. 5); Dark / Mono often Neutral |
| Liquid Glass (layer) | Effects | on (default on import) / off = flat artwork |
| Composition | Visible | toggle |
| | Image | file name ▾ (Replace…) |
| | Layout | x pt, y pt, scale % |

Copy / paste a single setting or a whole section from its context menu.

## 7. The finish, 26 vs 27 [IC, M]

| | 26 | 27 |
|---|---|---|
| Light | 315° top-left, strong (0.8) | **vertical, from above**, matches UI |
| Specular | soft milky rim, inset bright line ≈ 1.5 % S inside each shape | crisp thin line on lit edge + faint dark line opposite; Inside / Outside / Auto respected |
| Refraction | none visible | real: layers pick up colour and shape of what is behind |
| Translucency | ≈ 0.45, white mixed toward far edge (milky slab) | ≈ 0.25 iOS, ≈ 0.1 macOS (near-solid glyphs) |
| Under-layer blur | soft | crisp overlaps (macOS ≈ 0.0015 S) |
| Shadow | soft, (0, 0.02 S), σ 0.045 S | tight chromatic ring, (+0.004 S, +0.012 S), σ 0.018 S |
| Saturation | — | ×1.1 where changed (macOS, 71 icons) |

Imported 26 `.icon` files render with the sharper 27 material automatically ("Imported"); "Optimized" = re-tuned specular, refraction, shadow by hand.
Overlaps of translucent groups: crisp lens shapes in a clean mixed (multiplied) colour, slightly darker; each shape keeps its own rim.
Clear appearance: tile = clear glass (frost σ ≈ 0.8 pt on 62 pt), bright rim tinted by wallpaper, glyph 85–90 % white. Pinned: ignores the transparency slider.

## 8. Building a clone (generator / editor)

- Recipe (shadow → mask glass → fill ramp → edge light → tile light → mask) with 26 and 27 values: `liquid-glass/references/icons.md` §4. Reference impl: **LIGMA** (Rust `ligma-core` on liquid-rust mask glass, CLI, Tauri 2 app).
- Editor must match §5–6: three panes, live canvas (render on change only), drag-to-move with guides, per-variant overrides with All scope, bottom variant pickers, toolbar context controls, eye toggles, drop SVG/PNG/folders.
- Web preview: same renderer via WebGPU (wasm); fallback = flat composite + CSS (say so in UI). Never claim a pixel match: report difference.
- Output: flattened PNGs per appearance (1024, plus 16–512 for macOS), `.icon`-like JSON (groups, layers, fills, glass params, overrides), marketing PNG.

## 9. Review checklist

1. Reads at 29 pt (Settings) and 1024 pt. 2. Max 4 groups, ≤ 2 dominant colours. 3. No baked effects, no pre-mask. 4. All 6 appearances checked; features identical. 5. Clear over a busy wallpaper still recognisable. 6. Specular side right (Auto vs forced). 7. Text outlined or gone. 8. Centred for circle mask (watch). 9. Bg gradient survives the vertical light. 10. Compared 26 vs 27 in the toolbar.
