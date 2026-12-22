# Prompt Recipes (`BeatAPI/awesome-nano-banana-3-prompts` style, calibrated for `ui-design-studio`)

> Адаптированные рецепты для встроенного субагента **`image-generator`**. Всегда подставляй реальные HEX-токены из `design-system/<slug>/tokens.css`. **Строгий запрет:** никакого фиолетово-розового ИИ-неона, кислотного циана, случайного текста и водяных знаков.

---

## Recipe 1 — Volumetric Architectural Backdrop (16:9)

Для живого многослойного фона рабочего окна (web app / SaaS / dashboard / desktop tool):

```text
Create a high-end 16:9 widescreen architectural 3D render backdrop for a precision digital product in dark industrial style.
Scene: vast deep-carbon machined obsidian monoliths, recessed chamfered metal panels, angled structural louvers, subtle brushed anodized aluminum textures, and atmospheric fine mist receding into depth.
Lighting: moody directional calibrated accent (<accent-hex>) volumetric light shafts cutting diagonally from the upper-left corner across chamfered metallic edges, casting soft realistic rim highlights and deep physical shadows.
Palette strictly locked to: <background-hex> deep base, <surface-1-hex> / <surface-2-hex> structural tones, and restrained <accent-hex> directional light accents only.
Composition: bold architectural massing along the far left, far right, and upper-back edges; intentionally darker, calm, low-clutter central working area so floating translucent UI widgets stay razor-sharp and readable.
Style: photorealistic cinema studio industrial render, tactile hardware precision meets restrained atmospheric depth, physically plausible materials, subtle filmic depth of field.
Negative constraints: NO text, NO letters, NO numbers, NO logos, NO watermarks, NO UI elements, NO neon purple, NO magenta, NO pink, NO electric cyan, NO floating sci-fi holograms, NO cluttered cables across the center.
```

---

## Recipe 2 — Midground Depth Plate / Layered Hardware Silhouette

Для дополнительного среднего плана поверх фона (передавать `transparent background` или тёмную маску, затем накладывать с `mix-blend-mode: screen/lighten` или alpha):

```text
Minimalist geometric industrial hardware silhouette plate, angled dark machined steel louver frame with recessed 45-degree chamfers and subtle brushed micro-texture, subtle <accent-hex> edge catchlight on one bevel only, clean wide open center, studio depth, isolated on <background-hex> solid dark background. No text, no purple neon, no holograms, no clutter.
```

---

## Recipe 3 — Sculptural 3D Display Emblem / Wordmark Craft (SVG + CSS Layers)

Для заглавного знака вместо плоского `<h1>` — предпочтительно строить векторным SVG прямо в React (чётко на 4K/Retina, ноль артефактов шрифта):
- **Слой 1 (Extrusion shadow):** дубль векторных букв/знака со смещением `dx=0, dy=4`, тёмный `#08090C` с `opacity="0.82"`.
- **Слой 2 (Depth bevel body):** смещение `dx=0, dy=2`, затемнённый оттенок акцента/металла.
- **Слой 3 (Primary face):** многоступенчатый металлический `linearGradient` (светлый блик → базовый тон → глубокая тень) + направленная маска фаски.
- **Слой 4 (Specular top rim):** тонкий верхний контур `stroke="#FFF5E6" strokeOpacity="0.45" strokeWidth="0.75"`.
- **Слой 5 (Signal core cut):** единственная геометрическая насечка / полоса в `--color-accent` (`<accent-hex>`), дающая выразительный характер без дешёвого размытого неона.

---

## Recipe 4 — Tactile Material / Icon Reference Consistency

Когда нужно сгенерировать серию ассетов в едином стиле (`reference folder` принцип):
1. Зафиксируй один удачный кадр в `public/assets/ref-material.png`.
2. В каждом следующем запросе к `image-generator` явно указывай: exact palette из `tokens.css` (`<background-hex>`, `<surface-2-hex>`, `<foreground-hex>`, `<accent-hex>`), единый угол света (`upper-left 35° key light`), единый материал (`bead-blasted dark anodized aluminum + subtle matte carbon`), единый `45°` скос граней.

---

## Recipe 5 — Machined CNC Hardware Chassis Surface Texture (Orthographic)

Для наложения внутри `HardwareChassis` и `TopCommandBar`, чтобы все 3D-блоки имели живую графическую материальность под любым акцентным цветом:

```text
High-resolution dark machined CNC anodized aluminum and micro-milled carbon hardware plate surface texture (strictly flat orthographic top-down view).
Palette: strictly neutral monochrome gunmetal/carbon shades between #14161B and #262A34 only (zero orange, zero blue, zero green, zero purple, zero saturation).
Details: fine diagonal brushed titanium micro-grain, subtle precision CNC milling grooves, understated chamfered technical seam lines, matte carbon weave patches in dark recessed bands, subtle corner fastener dimples.
Lighting: soft even diffused overhead studio lighting with no harsh glare hotspots or dark vignette corners.
Negative constraints: ZERO text, ZERO letters, ZERO numbers, ZERO logos, ZERO watermarks, ZERO bright colors, ZERO neon glow, ZERO perspective tilt.
```
