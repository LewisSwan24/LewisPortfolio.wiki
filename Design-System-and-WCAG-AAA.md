# Design System and WCAG AAA

## Swiss Editorial Token Architecture (`src/styles/v4/tokens.css`)

The design system pairs warm architectural paper polarity in light mode with a three-tier deep charcoal workbench in dark mode:

### Light Mode Surfaces & Ink
| Token | Value | Purpose | Contrast vs. `#F6F4EF` / `#ECE8DF` |
|---|---|---|---|
| `--bg` / `--bg-alt` / `--surface-2` | `#F6F4EF` / `#FCFBF8` / `#ECE8DF` | Primary canvas, cards & elevated panels | — |
| `--text` | `#151412` | Primary titles & prose | `16.4:1` / `14.7:1` (**AAA**) |
| `--text-2` | `#3E3A33` | Running secondary copy | `10.28:1` / `9.24:1` (**AAA**) |
| `--text-3` / `--text-4` | `#4E4940` | Metadata, indices & monospace captions | `8.13:1` / `7.31:1` (**AAA**) |
| `--accent` | `#A63F2A` | Terracotta primary actions & focus cues | `> 4.5:1` (**AA**) |

### Dark Mode Studio Surfaces & Ink
| Token | Value | Purpose | Contrast vs. `#111110` / `#222220` |
|---|---|---|---|
| `--bg` / `--surface` / `--surface-2` | `#111110` / `#181816` / `#222220` | Deep studio ground, plates & controls | — |
| `--text` | `#F4F2ED` | Primary text & inverted accent | `16.9:1` / `14.2:1` (**AAA**) |
| `--text-2` | `#D6D3CB` | Secondary body copy | `12.63:1` / `10.65:1` (**AAA**) |
| `--text-3` / `--text-4` | `#B8B5AD` | Indices & subtle metadata | `9.22:1` / `7.78:1` (**AAA**) |

These values are mirrored in `src/lib/design-tokens.ts` and continuously verified using exact sRGB relative luminance calculations in `tests/lib/design-tokens.test.ts` (`>= 7.0:1` across all 6 surface-ink combinations).

## Typography & Grid Discipline

- **Display**: `Space Grotesk` (`500`, `700`) with `-0.02em` / `-0.03em` tracking (`letter-spacing: normal !important` automatically restored under `:root[lang="zh"]` for CJK legibility).
- **UI & Prose**: `Inter` + `Noto Sans SC` with `1.6` line height on a `1.25` modular scale.
- **Technical Indices**: `Geist Mono` (`1px` structural hairlines, zero decorative box shadows).
- **Per-Case `--case-mood`**: Controlled AA hues (`#2B4D6F`, `#A63F2A`, `#2F5939`, `#3B4D70`, `#6E451F` in light mode and luminous pairings `#92BAE0`–`#DAB082` in dark mode).

## Native Top-Layer Primitives

Modals and lightboxes avoid third-party scroll locks in favor of standard HTML `<dialog>.showModal()`:
- `KeyboardShortcutsModal.tsx` (`?` / `⌘/`)
- `CaseLightbox.tsx` (`←` / `→` keyboard gallery navigation)
- `PresentationShell.tsx` (`Shift + P` 16:9 interview presentation deck)
- `AnchorNote.tsx` (CSS Popover API terminology footnotes)
