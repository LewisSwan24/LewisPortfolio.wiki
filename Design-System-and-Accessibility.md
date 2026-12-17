**English** · [简体中文](Design-System-and-Accessibility-zh)

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/design-en-dark.png"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/design-en-light.png" alt="Design System and Accessibility" width="880"></picture>

## The look: Pencil & Rule

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/look-en-dark.png"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/look-en-light.png" alt="The colours in light and dark, and the two typefaces." width="880"></picture>

- **One hand-drawn voice.** Only the page title is hand-drawn. Everything else is Lexend.
- **One blue.** In light, blue marks links, the main action and the one thing on a page that matters most. Dark uses no hue; the same things turn near-white. Red is kept for errors.
- **Lines, not shadows.** 1px lines separate cards and rows. There are no shadows.
- **Icons** come from Bootstrap Icons (MIT), drawn inline in `src/components/ui/Icon.tsx`.

## Colour tokens

Tokens are CSS custom properties in `src/styles/v4/tokens.css`, switched by `data-theme` on the root element. [`/lab/system`](https://lewisdong.com/lab/system) reads that file and lists every token with its contrast.

| Token | Light | Dark | Use |
|---|---|---|---|
| `--bg` / `--surface` / `--surface-2` | `#F5F5F7` / `#FFFFFF` / `#F0F0F3` | `#111113` / `#1C1C1F` / `#2A2A2E` | Page, cards, quiet fills |
| `--border` | `#8A8A8E` | `#77777F` | Every line |
| `--text`, `--text-2` | `#2C2C2E` | `#F5F5F5` | Headings and body text |
| `--text-3`, `--text-4` | `#636366` | `#A8A8B0` | Labels, dates and captions |
| `--accent` | `#0066CC` | `#F5F5F5` | Links, actions and focus |

On those three backgrounds, body text measures at least 12.2:1 in light and 13.1:1 in dark. Labels and captions measure at least 5.2:1 and 6.0:1. WCAG AA asks for 4.5:1.

## Type

- **Page title:** Shantell Sans Bold. Chinese titles use ZCOOL KuaiLe.
- **Everything else:** Lexend, 400 and 600. Chinese falls back to Noto Sans SC, PingFang SC or Microsoft YaHei, whichever the system has.
- **Code:** Geist Mono, downloaded only on pages that show code.
- **Sizes:** mostly 12, 13, 15 and 20px, with larger page titles.

## Dialogs

These overlays use the native `<dialog>` element with `.showModal()`. The browser therefore handles focus trapping, `Esc` to close and returning focus to the trigger:

- `KeyboardShortcutsModal.tsx` (`?` or `⌘/`)
- `CaseLightbox.tsx` (arrow keys move between images)
- `DiagramViewer.tsx` (an enlarged case diagram)
- `PresentationShell.tsx` (`Shift + P`, 16:9 presentation of a case)

Term footnotes (`AnchorNote.tsx`) use the Popover API.

## Accessibility checks

| Check | Scope | When |
|---|---|---|
| `pnpm a11y:report` | axe, WCAG 2.2 AA tags, every URL in `/sitemap.xml`, light and dark on a desktop and light on a phone | every CI run; fails on a serious or critical violation |
| `e2e/a11y.spec.ts` | selected routes in light, dark and at 375 px wide; fails on a serious or critical violation | every CI run |
| Twelve feature specs with `@axe-core/playwright` | the section of the page each spec is about | every CI run |

On 17 Dec 2026 the report made 186 checks: 62 sitemap URLs, each in light and dark on a desktop and in light on a phone. It found no serious or critical violations. Six checks were skipped because feeds are not HTML. The report checks each page as it first loads. States that appear only after interaction, such as an open dialog, are not covered by it.
