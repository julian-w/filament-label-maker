# CLAUDE.md — Filament Label Maker

## Project Overview

Generate printable A4 label sheets for 3D printer filaments. Supports SpoolmanDB (100+ brands), custom data, and TD values. Hosted on GitHub Pages at `https://julian-w.github.io/filament-label-maker/`.

**Repo:** `github.com/julian-w/filament-label-maker`
**Stack:** Vanilla HTML/CSS/JS, single `index.html` file, no build step.
**External deps:** Google Fonts (DM Sans, JetBrains Mono, Plus Jakarta Sans), html2pdf.js (CDN)

## Architecture

Everything lives in one `index.html`. The app has three visual areas:
- **Fixed header** (52px) — title, version, status indicator (selected/total colors)
- **Fixed sidebar** (340px, left) — all settings, scrolls independently
- **Preview area** (remaining space) — A4 page previews at 65% scale, scrolls independently

The sidebar uses `position: fixed` with `overflow-y: auto`. The preview uses `margin-left` + `height: calc(100vh - header)`. This layout was chosen after multiple failed attempts with CSS Grid (which caused squishing issues with flex children). **Do not switch to CSS Grid for the main layout.**

Sidebar sections use `flex-shrink: 0` on `.section` elements — this is critical to prevent them from being squished instead of scrolling.

## Data Flow

```
Data Source (SpoolmanDB / Built-in / Custom)
  → allFilaments[] array
  → selected Set (indices)
  → renderPreview() generates label HTML
  → saveState() persists to localStorage
```

### Data Sources

1. **SpoolmanDB** — fetches manufacturer list via GitHub API (`/repos/Donkie/SpoolmanDB/contents/filaments`), then loads specific manufacturer JSON from `raw.githubusercontent.com`. Parses all PLA types with sub-type detection from name patterns.
2. **Built-in** — Bambu Lab (PLA Basic, PLA Matte, PLA Silk+, PETG HF) with German alt names and TD values. Loaded from `data/bambulab.json` (same format as custom JSON). The file is fetched via relative URL, works on GitHub Pages and locally.
3. **Custom** — starts empty, user fills via Editor or JSON Import.

### Filament Object Schema

```js
{
  en: "Jade White",      // Primary name (required)
  alt: "Jade-Weiß",      // Alternative name (any language, optional)
  comment: "my note",    // Comment text (optional, shown below names on label)
  nr: "10100",            // Article number (optional)
  hex: "FFFFFF",          // HEX color without # (required)
  td: "5",                // Transmission Distance value (optional, string)
  type: "PLA Basic"       // Material/sub-type (optional, defaults to "Custom")
}
```

### TD Values

TD (Transmission Distance) values for Bambu Lab are stored in `data/bambulab.json` as the `td` field per filament. These are only used when loading built-in or custom data. SpoolmanDB auto-disables TD display.

## Label Layout

```
┌──────────────┬────────────────────────────────┐
│              │ Color Name (EN)                 │
│   COLOR      │ Alternative Name                │
│   SWATCH     │ [Comment]                       │
│              │     [Logo / Custom Text]        │
│   [Type]     │                                 │
│              │ 10402                           │
│              │ #FEC600    TD 4.8               │
│              │ ████████░░ opaque → translucent │
└──────────────┴────────────────────────────────┘
```

Label dimensions are calculated dynamically:
- Width = `(210mm - 2×margin) / max_columns_in_pattern`
- Height = width × 0.615 (aspect ratio)
- Rows per page = `floor((297mm - 2×margin) / height)`

Labels use CSS `grid-template-columns: Xmm 1fr` (swatch + info area). Borders are `.25mm solid #bbb` with negative margins to collapse shared borders.

## Row Patterns & Type Grouping

Filaments are grouped by type (PLA Basic, PLA Matte, etc.) — each type starts a fresh row pattern cycle. Pattern options: `3` (default), `3,3,2` (for 8-slot shelves), `4,4`, or custom comma-separated.

## Configurable Settings

All persisted to localStorage under key `flg_state`:

| Setting | ID | Default |
|---|---|---|
| Data source | `dataSource` | `spoolman` |
| Manufacturer | `manufacturer` | `bambulab.json` |
| Row pattern | `rowPattern` | `3` |
| Swatch width | `swatchWidth` | `20.5` mm |
| Page margin | `pageMargin` | `5` mm |
| Font scale | `fontScale` | `1` |
| Alt name | `togAltName` | on |
| Article number | `togNr` | on |
| HEX code | `togHex` | on |
| Comment | `togComment` | on |
| Comment size | `commentSize` | `normal` |
| Comment color | `commentColor` | `#555555` |
| Center area | `logoPreset` | `bambulab` (options: `bambulab`, `upload`, `custom`, `text`, `none`) |
| Custom center text | `customLabelText` | empty (shown when `logoPreset=text`) |
| Logo custom URL | `logoUrl` | empty (shown when `logoPreset=custom`) |
| Logo opacity | `logoOpacity` | `0.15` (shown for logo options) |
| Type badge | `togBadge` | on |
| TD display mode | `tdMode` | `bar+number` |
| Bar color dynamic | `togTdDynamic` | on |
| TD scale min/max | `tdMin`/`tdMax` | `0`/`8` |
| TD bar labels | `tdLabelLeft`/`tdLabelRight` | `opaque`/`translucent` |

## Print / PDF

- **Print:** `window.print()` with `@media print` rules that hide sidebar/header, remove page scale transform, set `page-break-after: always`.
- **PDF:** html2pdf.js clones `.page` elements, removes transforms and page numbers, renders at 2× scale with CORS enabled for logo images.

## Center Area (Logo / Text)

The "Center Area" dropdown (`#logoPreset`) controls what appears in the middle of each label. Options:
- **Logo: Bambu Lab** — external URL from `LOGO_PRESETS`, auto-enabled when Bambu Lab is the active source
- **Logo: Upload…** — user picks a local image file, converted to data URL via `FileReader`, persisted in localStorage
- **Logo: Custom URL…** — user enters an image URL
- **Custom Text** — user enters free text, rendered at label center
- **None** — nothing in center area

Logo opacity (3%–50%) is shown for logo options only. Bambu Lab logo auto-toggles based on active data source (`isBambuActive()`).

## Editor

Modal dialog with a table. Each row is a filament with editable fields: color picker + HEX input, name, alt name, comment, article nr, TD, type. Type changes trigger table re-render (re-groups by type). Add/delete filaments. "Apply" writes back to `allFilaments` and triggers full re-render.

## JSON Import/Export

- **Export:** `JSON.stringify(allFilaments, null, 2)` → Blob download as `filaments.json`
- **Import:** Textarea + file upload. Validates array format, requires `en` + `hex` per entry.

## Key Design Decisions

- **Single HTML file + data/** — no build step, direct GitHub Pages deployment. Built-in filament data lives in `data/bambulab.json` (same format as custom JSON) to keep code and data separate
- **position: fixed sidebar** — chosen over CSS Grid after grid caused squishing bugs on various browsers
- **`flex-shrink: 0` on sections** — prevents sidebar content from compressing instead of scrolling
- **65% preview scale** — pages are scaled down in preview with negative bottom margins to compensate; `transform: none` on print
- **Type-based grouping** — each filament type restarts the row pattern cycle so different types don't mix in shelf rows
- **localStorage persistence** — full state (settings + filaments + selection) saved on every render, restored on load
- **All English UI** — for international accessibility; alt name field is language-agnostic

## File Structure

```
filament-label-maker/
├── index.html          ← The entire app (code + UI)
├── data/
│   └── bambulab.json   ← Built-in Bambu Lab filament data (custom JSON format)
├── README.md           ← Features, usage, JSON format docs
├── LICENSE             ← MIT
├── CLAUDE.md           ← This file
├── .nojekyll           ← Tells GitHub Pages to skip Jekyll
└── docs/               ← For screenshots (preview.png)
```

## Common Tasks

### Adding a new logo preset
Add URL to `LOGO_PRESETS` object, add `<option>` to `#logoPreset` select, update `onLogoChange()` visibility logic.

### Adding TD values for a new manufacturer
Add `td` field to the filament entries in the JSON data file. Currently only Bambu Lab (`data/bambulab.json`) has TD data.

### Changing label aspect ratio
Modify `labelH = labelW * 0.615` in `renderPreview()`.

### Adding a new setting
1. Add HTML input in sidebar
2. Read it in `getSettings()`
3. Use it in `renderPreview()`
4. Add ID to `saveState()`/`loadState()` arrays
