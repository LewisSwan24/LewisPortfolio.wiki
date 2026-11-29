[English](Design-System-and-Accessibility) · **简体中文**

# 设计系统与无障碍

## 颜色令牌

令牌是 `src/styles/v4/tokens.css` 里的 CSS 自定义属性，由根元素上的 `data-theme` 切换。同一组值也从 `src/lib/design-tokens.ts` 导出，供测试使用。

| 令牌 | 浅色 | 深色 | 用途 |
|---|---|---|---|
| `--bg` / `--bg-alt` / `--surface-2` | `#F6F4EF` / `#FCFBF8` / `#ECE8DF` | `#111110` / `#181816` / `#222220` | 页面、卡片、浮起的面板 |
| `--text` | `#151412` | `#F4F2ED` | 标题和正文 |
| `--text-2` | `#3E3A33` | `#D6D3CB` | 次要文字 |
| `--text-3`、`--text-4` | `#4E4940` | `#B8B5AD` | 元信息和说明文字 |
| `--accent` | `#A63F2A` | `#F4F2ED` | 操作和焦点 |

`tests/lib/design-tokens.test.ts` 在两种主题下计算 `--text`、`--text-2`、`--text-3` 与各背景的对比度，低于 7:1 即失败，也就是正文达到 WCAG AAA。网站其余部分按 WCAG 2.2 AA 检查，见下文。

## 字体

- **标题：** Space Grotesk，500 和 700 两个字重。
- **界面和正文：** Inter。中文按系统已有字体依次回退到 Noto Sans SC、PingFang SC、Microsoft YaHei；中文页面的字距恢复默认。
- **代码和数字：** Geist Mono。
- Inter 和 Space Grotesk 自托管（`app/fonts/`）。

## 对话框

浮层统一使用原生 `<dialog>` 元素和 `.showModal()`，焦点锁定、按 `Esc` 关闭、关闭后焦点回到触发按钮，都由浏览器负责：

- `KeyboardShortcutsModal.tsx`（`?` 或 `⌘/`）
- `CaseLightbox.tsx`（方向键切换图片）
- `PresentationShell.tsx`（`Shift + P`，以 16:9 演示案例）

术语脚注（`AnchorNote.tsx`）使用 Popover API。

## 无障碍检查

| 检查 | 范围 | 何时运行 |
|---|---|---|
| `pnpm a11y:report` | axe，WCAG 2.2 AA 规则，`/sitemap.xml` 中的每个地址，浅色和深色各一次 | 每次 CI；出现 serious 或 critical 问题即失败 |
| `e2e/a11y.spec.ts` | 选定路由，分别在浅色、深色和 375 px 宽度下检查；出现 serious 或 critical 问题即失败 | 每次 CI |
| 另外十个使用 `@axe-core/playwright` 的功能测试 | 各测试负责的那部分页面 | 每次 CI |
| 对比度单元测试 | 文字令牌与背景的对比度，7:1 | 每次 CI |

2026 年 11 月 29 日，报告共做了 204 次检查（102 个 sitemap 地址，两种主题），没有发现 serious 或 critical 问题；feed 不是 HTML，所以跳过。报告只检查每个页面刚加载时的状态，需要交互才会出现的状态（例如打开的对话框）不在其范围内。
