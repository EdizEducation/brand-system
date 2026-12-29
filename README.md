# Ediz · Brand System

Ediz brand assets and usage rules: full logo, symbol, wordmark, print sheet and wallpapers, in SVG, PNG and vector PDF.

`index.html` is the brand system page (in Portuguese), with usage rules, measured contrast, tokens and every download. It is live at https://edizeducation.github.io/brand-system/.

> The vectors in this kit were redrawn from the logo bank artwork. If you have the original vector exports, replace the files and keep the same names.

---

## Color concept

The symbol is three stacked layers, and the layers carry the color. The name signs in black. Each layer has one brand blue on its top face plus two supporting tones, one for the front face and one for the side.

| Role | Color | Meaning | Front / side |
|---|---|---|---|
| Sky blue | `#19B8FF` | clarity and openness: the top layer | `#4DD9FF` / `#00D6F9` |
| Ediz blue | `#0C7BFF` | management and routine: the middle layer | `#2C9FFC` / `#0275EA` |
| Deep blue | `#0445FF` | trust and record: the bottom layer | `#2E6FFF` / `#0046E2` |
| Black | `#000000` | the name, the signature | |
| White | `#FFFFFF` | reverse / paper | |

Core rule: **the layers carry the color, the name signs in black.**

---

## Structure

```
brand-system/
├── index.html   Brand system (full page)
├── logo/        Full lockup (symbol + wordmark)
├── wordmark/    Name only, no symbol
├── symbol/      Symbol only, app icon and .ico favicons
├── print/       Multi-page PDF ready for print vendors
├── wallpapers/  Wallpapers for desktop and mobile
└── social/      Social media templates (coming soon)
```

### logo/ · full lockup

| File | Use |
|---|---|
| `ediz-logo-on-light` | Color symbol, black name. **Default.** |
| `ediz-logo-on-dark` | Color symbol, white name, for dark surfaces, photos and video. |
| `ediz-logo-mono-black` | All black (1 ink). Report cards, notices, stamps, any one-color print. |
| `ediz-logo-mono-white` | All white (1 ink), on deep blue or dark backgrounds. |

### wordmark/ · name only

| File | Color | Use |
|---|---|---|
| `ediz-wordmark-black` | `#000000` | Primary, on light backgrounds. Contrast 21:1. |
| `ediz-wordmark-white` | `#FFFFFF` | Reverse, on dark (19.62:1 on `#060B1A`) or on deep blue (6.36:1). |

### symbol/ · symbol only

The three layers without the name, for favicons, app icons, avatars and small spaces.

| File | Use |
|---|---|
| `ediz-symbol-color` | The three blues. Default. |
| `ediz-symbol-black` | Single-color black silhouette, on light backgrounds. |
| `ediz-symbol-white` | Single-color white silhouette, on dark backgrounds. |
| `ediz-app-icon` | Color symbol on white with rounded corners (1024 px). |

Each symbol version ships a multi-resolution `.ico` (16 to 256 px). The generic `favicon.ico` uses the app icon. Usage: `<link rel="icon" href="favicon.ico">`.

### wallpapers/ · desktop and mobile

Named `ediz-wallpaper-<theme>-on-<background>`, each one in `desktop/` (5120 × 2880) and `mobile/` (1440 × 3120).

| Theme | Backgrounds | What it is |
|---|---|---|
| `steps` | `deep` | The fold of the symbol across the whole screen, sky blue to deep blue. |
| `pages` | `dark`, `light` | Stacked sheets that get thicker in steps, one group per blue. |
| `stairs` | `dark`, `light` | The symbol repeated, each one starting where the last one ends. |
| `mosaic` | `deep` | Flat blocks with crops of the brand itself. |
| `layers` | `dark`, `light` | The symbol enlarged, bleeding off the screen. |
| `edges` | `deep` | Only the front and side faces of the deep layer, on deep blue. The quiet one. |
| `symbol` | `dark`, `light`, `deep` | The symbol alone in the center. |
| `logo` | `dark`, `light`, `deep` | The full logo in the center. |
| `name` | `deep`, `light` | The wordmark as large as it goes, vertical on mobile. |
| `phrase` | `deep`, `light` | "Cada coisa no seu nível." with the logo. |

---

## Quick rules

- Layer order never changes: sky blue on top, deep blue at the bottom.
- The layers are flat and separate. **Never a gradient**, on the symbol or on the name.
- The wordmark is black on light and white on dark. Never in sky blue (2.25:1 on white).
- White text is safe on deep blue (6.36:1). On Ediz blue it only reaches 3.97:1, so keep it large or bold.
- On sky blue, text is always black (9.34:1).
- On product work screens, blue covers at most about 10% of the surface.

---

## Download

The whole kit in one file: [ediz-brand-kit.zip](https://github.com/EdizEducation/brand-system/releases/latest/download/ediz-brand-kit.zip). It is rebuilt automatically on every change to `main` and holds `logo/`, `wordmark/`, `symbol/`, `print/`, `wallpapers/` and this README.

## Formats

- **SVG**: vector, for web and screens. Transparent background.
- **PNG**: bitmap with transparency, 4096 px on the longest side.
- **PDF**: outlined vector, for print (`logo/` and `wordmark/` folders).
- **ICO**: multi-resolution favicon, 16 to 256 px.

## Print

`print/ediz-print-sheet.pdf` holds the 9 outlined pieces, one per page, plus the color table.

| Color | HEX | CMYK |
|---|---|---|
| Sky blue | `#19B8FF` | 90 · 28 · 0 · 0 |
| Ediz blue | `#0C7BFF` | 95 · 52 · 0 · 0 |
| Deep blue | `#0445FF` | 98 · 73 · 0 · 0 |
| Black | `#000000` | 0 · 0 · 0 · 100 |
| White | `#FFFFFF` | 0 · 0 · 0 · 0 |

> Files are RGB. CMYK values are a direct mathematical conversion from RGB, with no ICC profile applied, and the three blues sit outside the CMYK gamut. No Pantone reference is defined yet: pick it against a physical swatch book and ask for a color proof before any print run.

---

## Tokens (CSS)

```css
:root {
  /* Layers: top color */
  --brand-sky:  #19B8FF;   /* clarity & openness · the top */
  --brand-blue: #0C7BFF;   /* management & routine · the middle */
  --brand-deep: #0445FF;   /* trust & record · the base */

  /* Layer faces: front and side */
  --brand-sky-front:  #4DD9FF;   --brand-sky-side:  #00D6F9;
  --brand-blue-front: #2C9FFC;   --brand-blue-side: #0275EA;
  --brand-deep-front: #2E6FFF;   --brand-deep-side: #0046E2;

  /* Wordmark */
  --brand-wordmark:         #000000;   /* primary · black */
  --brand-wordmark-reverse: #FFFFFF;   /* reverse on dark or deep blue */

  /* Surfaces */
  --surface-paper: #FFFFFF;
  --surface-board: #060B1A;

  /* Display P3 (modern screens) */
  --brand-sky-p3:  color(display-p3 0.3373 0.7109 0.9755);
  --brand-blue-p3: color(display-p3 0.2156 0.4750 0.9661);
  --brand-deep-p3: color(display-p3 0.1095 0.2661 0.9615);

  /* Typography */
  --font-display: "Poppins", system-ui, sans-serif;
}
```
