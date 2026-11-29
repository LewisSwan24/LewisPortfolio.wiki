**English** · [简体中文](Design-System-and-Accessibility-zh)

# Design System and Accessibility

## Colour tokens

Tokens are CSS custom properties in `src/styles/v4/tokens.css`, switched by `data-theme` on the root element. The same values are exported from `src/lib/design-tokens.ts` for tests.

| Token | Light | Dark | Use |
|---|---|---|---|
| `--bg` / `--bg-alt` / `--surface-2` | `#F6F4EF` / `#FCFBF8` / `#ECE8DF` | `#111110` / `#181816` / `#222220` | Page, cards, raised panels |
| `--text` | `#151412` | `#F4F2ED` | Headings and body text |
| `--text-2` | `#3E3A33` | `#D6D3CB` | Secondary text |
| `--text-3`, `--text-4` | `#4E4940` | `#B8B5AD` | Metadata and captions |
| `--accent` | `#A63F2A` | `#F4F2ED` | Actions and focus |

`tests/lib/design-tokens.test.ts` computes the contrast of `--text`, `--text-2` and `--text-3` against each background, in both themes, and fails below 7:1. That is WCAG AAA for body text. The rest of the site is held to WCAG 2.2 AA, as described below.

## Type

- **Headings:** Space Grotesk, 500 and 700.
- **Interface and body text:** Inter. Chinese falls back to Noto Sans SC, PingFang SC or Microsoft YaHei, whichever the system has. Letter-spacing returns to normal in Chinese.
- **Code and figures:** Geist Mono.
- Inter and Space Grotesk are self-hosted (`app/fonts/`).

## Dialogs

Overlays use the native `<dialog>` element with `.showModal()`. The browser therefore handles focus trapping, `Esc` to close and returning focus to the trigger:

- `KeyboardShortcutsModal.tsx` (`?` or `⌘/`)
- `CaseLightbox.tsx` (arrow keys move between images)
- `PresentationShell.tsx` (`Shift + P`, 16:9 presentation of a case)

Term footnotes (`AnchorNote.tsx`) use the Popover API.

## Accessibility checks

| Check | Scope | When |
|---|---|---|
| `pnpm a11y:report` | axe, WCAG 2.2 AA tags, every URL in `/sitemap.xml`, light and dark | every CI run; fails on a serious or critical violation |
| `e2e/a11y.spec.ts` | selected routes in light, dark and at 375 px wide; fails on a serious or critical violation | every CI run |
| Ten feature specs with `@axe-core/playwright` | the section of the page each spec is about | every CI run |
| Contrast unit test | text tokens against backgrounds, 7:1 | every CI run |

On 29 Nov 2026 the report made 204 checks (102 sitemap URLs in two themes). It found no serious or critical violations; feeds are skipped because they are not HTML. The report checks each page as it first loads. States that appear only after interaction, such as an open dialog, are not covered by it.
