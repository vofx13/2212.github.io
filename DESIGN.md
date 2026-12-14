# Design System — Bản Đồ Hành Quân (22/12)

<!-- impeccable:design-schema 1 -->

## Visual World

**Bản đồ hành quân** (Vietnamese military situation map): full-bleed topographic map paper with Natural Earth 1:50m coastline of Vietnam (including Quần đảo Hoàng Sa and Quần đảo Trường Sa), real lat/long graticule, brown terrain contours, grey-blue East Sea with bathymetry lines, and a single crimson advance arrow drawn along the five historical stops. Detail lives on pinned paper note slips and a printable field dossier modal. Designed for high contrast on a projector in a lit hall as well as mobile reading.

## Color Tokens

| Token | Hex | Role |
|---|---|---|
| `--paper` | `#D8DBBF` | Topographic land ground and page canvas |
| `--paper-slip` | `#EFECE1` | Cartouche, odometer stamp, pinned note slips, dossier sheet |
| `--paper-edge` | `#B6B89D` | Internal hairlines and print borders |
| `--sea` | `#B8CBD6` | East Sea / Biển Đông water fill |
| `--sea-line` | `#6E8FA3` | Dashed bathymetry depth lines |
| `--contour` | `#9A6B3F` | Topographic elevation contours and paper grain |
| `--ink` | `#1E2420` | Primary text, coastline stroke, double-ruled borders |
| `--ink-muted` | `#454E45` | Secondary captions, coordinates, metadata |
| `--red` | `#C1272D` | Advance route arrow, pennant pins, primary CTA |
| `--red-dark` | `#8F1B20` | Dates, active slip borders, CTA hover |

## Typography

- **Map & UI (`--font-map`)**: `Archivo` (variable width 62.5–125, weights 400–800, Vietnamese subset), `tabular-nums` for all dates, coordinates, and odometer readouts.
- **Hydrography & Quotations (`--font-serif`)**: `Spectral` (italic 400/600, Vietnamese subset) for sea/archipelago labels, illustration captions, and historical quotations.

## Signature Interaction & Motion

- Scroll-scrubbed SVG advance arrow (`#route-active`) drawn smoothly via `requestAnimationFrame` lerp.
- Camera pan/zoom (`#map-camera`) frames each theater of operations on desktop while keeping the left note-slip column clear.
- Unattended event **Attract Mode** (`#attract-toggle`) advances every 6.5s in a continuous loop, pausing on human input and resuming after 25s of inactivity.
- Respects `prefers-reduced-motion`.

## Imagery & Provenance

- All 5 milestone illustrations (`assets/milestone_1944.jpg`, `1954`, `1972`, `1975`, `modern`) are AI-generated illustrations, explicitly labelled *"Tranh minh họa (AI)"* in every caption, with provenance embedded in JPEG COM headers (`impeccable embed-prompt --scan assets`: 5 rasters, 0 missing).
