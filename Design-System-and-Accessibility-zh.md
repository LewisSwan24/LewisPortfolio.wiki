[English](Design-System-and-Accessibility) · **简体中文**

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/design-zh-dark.png"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/design-zh-light.png" alt="设计系统与无障碍" width="880"></picture>

## 外观：笔与尺

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/look-zh-dark.png"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/look-zh-light.png" alt="浅色和深色两套颜色，以及两种字体。" width="880"></picture>

- **只有标题是手写的。** 每页只有页面标题用手写字体，其余文字都用 Lexend。
- **只用一种蓝。** 浅色下，链接、主要操作和页面上最重要的一处用蓝色。深色没有彩色，这些地方改成接近白色。红色只留给错误。
- **用线分隔，不用阴影。** 卡片和各行之间用 1px 的线隔开。
- **图标** 来自 Bootstrap Icons（MIT 许可），直接画在 `src/components/ui/Icon.tsx` 里。

## 颜色令牌

令牌是 `src/styles/v4/tokens.css` 里的 CSS 自定义属性，由根元素上的 `data-theme` 切换。[`/zh/lab/system`](https://lewisdong.com/zh/lab/system) 直接读取这个文件，列出每个令牌及其对比度。

| 令牌 | 浅色 | 深色 | 用途 |
|---|---|---|---|
| `--bg` / `--surface` / `--surface-2` | `#F5F5F7` / `#FFFFFF` / `#F0F0F3` | `#111113` / `#1C1C1F` / `#2A2A2E` | 页面、卡片、浅色填充 |
| `--border` | `#8A8A8E` | `#77777F` | 所有线条 |
| `--text`、`--text-2` | `#2C2C2E` | `#F5F5F5` | 标题和正文 |
| `--text-3`、`--text-4` | `#636366` | `#A8A8B0` | 标签、日期和说明文字 |
| `--accent` | `#0066CC` | `#F5F5F5` | 链接、操作和焦点 |

在这三种背景上，正文对比度在浅色下至少 12.2:1，深色下至少 13.1:1；标签和说明文字分别至少 5.2:1 和 6.0:1。WCAG AA 的要求是 4.5:1。

## 字体

- **页面标题：** Shantell Sans Bold，中文标题用站酷快乐体。
- **其余文字：** Lexend，400 和 600 两个字重。中文按系统已有字体依次回退到 Noto Sans SC、PingFang SC、Microsoft YaHei。
- **代码：** Geist Mono，只有页面里有代码时才下载。
- **字号：** 主要用 12、13、15 和 20px，页面标题更大。

## 对话框

以下浮层使用原生 `<dialog>` 元素和 `.showModal()`，焦点锁定、按 `Esc` 关闭、关闭后焦点回到触发按钮，都由浏览器负责：

- `KeyboardShortcutsModal.tsx`（`?` 或 `⌘/`）
- `CaseLightbox.tsx`（方向键切换图片）
- `DiagramViewer.tsx`（放大查看案例图）
- `PresentationShell.tsx`（`Shift + P`，以 16:9 演示案例）

术语脚注（`AnchorNote.tsx`）使用 Popover API。

## 无障碍检查

| 检查 | 范围 | 何时运行 |
|---|---|---|
| `pnpm a11y:report` | axe，WCAG 2.2 AA 规则，`/sitemap.xml` 中的每个地址，电脑上的浅色和深色，加上手机上的浅色 | 每次 CI；出现 serious 或 critical 问题即失败 |
| `e2e/a11y.spec.ts` | 选定路由，分别在浅色、深色和 375 px 宽度下检查；出现 serious 或 critical 问题即失败 | 每次 CI |
| 另外十二个使用 `@axe-core/playwright` 的功能测试 | 各测试负责的那部分页面 | 每次 CI |

2026 年 12 月 17 日，报告共做了 186 次检查。62 个 sitemap 地址在电脑上各查浅色和深色，在手机上查浅色，没有发现 serious 或 critical 问题。其中 6 次因为 feed 不是 HTML 而跳过。报告只检查每个页面刚加载时的状态，需要交互才会出现的状态（例如打开的对话框）不在其范围内。
