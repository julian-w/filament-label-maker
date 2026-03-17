# 🎨 Filament Label Maker

Generate printable A4 label sheets for 3D printer filaments. Supports SpoolmanDB (100+ brands), custom data, and TD values.

**➡️ [Open the Generator](https://julian-w.github.io/filament-label-maker/)**

## Features

- **Live data from [SpoolmanDB](https://github.com/Donkie/SpoolmanDB)** — all manufacturers available via dropdown (Bambu Lab, Polymaker, Prusament, eSUN, and 100+ more)
- **Bilingual labels** — primary name + configurable alternative name (any language)
- **TD values** — built-in for Bambu Lab, with visual opacity bar
- **Fully configurable** via sidebar:
  - Data source: SpoolmanDB (any manufacturer), built-in Bambu Lab, or custom
  - Row pattern (3+3+2, 3, 4+4, or custom) to match your shelf layout
  - Font size scaling
  - Toggle: alternative name, article number, HEX code, comment display
  - Comment field per filament with configurable size (small/normal/large) and color
  - Custom text field for label center area
  - Logo: Bambu Lab preset, custom URL, or none — with adjustable transparency
  - TD bar display mode (bar + number, bar only, number only, off)
  - Dynamic bar color based on TD value
  - Adjustable TD scale min/max
  - Individual color selection per filament
- **Inline editor** — edit all filament properties (name, alt name, comment, color, HEX, TD, type) directly
  - Color picker with swatch preview
  - Add new filaments, delete existing ones
  - Create custom types
- **JSON export/import** — save your customized filament list and reload it later
  - Export: downloads as `filaments.json`
  - Import: paste JSON or load a `.json` file
- **Print-optimized** — A4 layout, edge-to-edge labels, clean cut lines
- **PDF download** — direct export via html2pdf.js
- **Separate grouping** — PLA Basic and PLA Matte (and other types) start on new shelf rows
- **Zero dependencies, single HTML file** — no build step needed, built-in data loaded from `data/` directory

## Usage

### Online
Visit **[julian-w.github.io/filament-label-maker](https://julian-w.github.io/filament-label-maker/)** and configure your labels in the sidebar. Click **🖨️ Drucken** or **⬇ PDF** when done.

### Local
Download or clone the repo and open `index.html` in any modern browser. The `data/` directory must be alongside `index.html` for built-in data to load.

### Print Tips
- Use **Chrome/Edge** for best print results
- Set scale to **100%** (no "fit to page")
- Disable **headers/footers** in print dialog
- Set margins to **None** or **Minimum**

## Data Sources

| Data | Source |
|------|--------|
| Filament colors, names, HEX codes | [SpoolmanDB](https://github.com/Donkie/SpoolmanDB) (100+ manufacturers) |
| German translations (Bambu Lab) | Built-in mapping |
| Article numbers (Bambu Lab) | Bambu Lab Store |
| TD values (Bambu Lab) | Built-in mapping |

## Label Layout

Each label contains:
```
┌──────────┬──────────────────────────┐
│          │ Sunflower Yellow         │
│  COLOR   │ Sonnenblumen-Gelb        │
│  SWATCH  │ [Comment]                │
│          │     [Logo / Text]        │
│  [Type]  │                          │
│          │ 10402                    │
│          │ #FEC600    TD 4.8        │
│          │ ████████░░ deckend→durch │
└──────────┴──────────────────────────┘
```

## JSON Format

Export/Import uses this format:

```json
[
  {
    "en": "Jade White",
    "alt": "Jade-Weiß",
    "comment": "my favorite",
    "nr": "10100",
    "hex": "FFFFFF",
    "td": "5",
    "type": "PLA Basic"
  }
]
```

| Field  | Description | Required |
|--------|-------------|----------|
| `en`   | Color name | ✅ |
| `alt`  | Alternative name (any language) | optional |
| `comment` | Comment text (shown below names) | optional |
| `nr`   | Article number | optional |
| `hex`  | HEX color code (without #) | ✅ |
| `td`   | Transmission Distance value | optional |
| `type` | Filament type (e.g. PLA Basic, PLA Matte, PETG) | optional (defaults to "Custom") |

## License

MIT

## Acknowledgments

- [SpoolmanDB](https://github.com/Donkie/SpoolmanDB) by Donkie — filament database
- [html2pdf.js](https://github.com/eKoopmans/html2pdf.js) — PDF export
