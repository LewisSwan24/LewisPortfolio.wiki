[English](Case-Registry-and-Evidence-Model) · **简体中文**

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/registry-zh-dark.png"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/registry-zh-light.png" alt="案例数据与证据模型" width="880"></picture>

## 案例记录

每个案例是 `src/data/cases/` 下的一个 TypeScript 模块。构建时，Zod 4 按 `CaseRecordSchema`（`src/lib/cases/schema.ts`）校验每条记录，不符合的记录会让构建停止。

- **公开（9 个）：** `onthebeat`、`lamplight`、`autofill`、`primers`、`pencil-and-rule`、`maze`、`grassland`、`going-straight`、`walkie`。首页、`/projects`、简历、搜索、`/llms.txt` 和 sitemap 都会列出这九个案例。
- **不公开（7 个）：** `connect`、`fencepost`、`hoop`、`pricewise`、`spectra`、`rules`、`gapmapper`，都是较早的项目或课程作业。每个仍可通过自己的地址打开，标记为 `noindex, nofollow`，并收录在 `/vault`；上面那些入口都不会列出。

如果不公开的案例出现在任何列表里，`tests/lib/case-registry.test.ts`、`tests/lib/search-and-llms.test.ts` 和端到端爬虫（`e2e/crawler.spec.ts`）都会失败。

## 九个公开案例

<a href="https://lewisdong.com/zh/projects/onthebeat"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-onthebeat-zh-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-onthebeat-zh-light.webp" width="270" alt="On The Beat。两支手环和一个手机应用，帮演出现场的陌生人搭上话。"></picture></a>
<a href="https://lewisdong.com/zh/projects/lamplight"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-lamplight-zh-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-lamplight-zh-light.webp" width="270" alt="小灯屋。一组咖啡馆店员，把正在跑的 Claude 任务演给你看。"></picture></a>
<a href="https://lewisdong.com/zh/projects/autofill"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-autofill-zh-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-autofill-zh-light.webp" width="270" alt="Resume Autofill。用你自己的简历填网申表。"></picture></a>
<a href="https://lewisdong.com/zh/projects/primers"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-primers-zh-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-primers-zh-light.webp" width="270" alt="Primers。短短的 3D 小课，讲看不见、也没法练的事。"></picture></a>
<a href="https://lewisdong.com/zh/projects/pencil-and-rule"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-pencil-and-rule-zh-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-pencil-and-rule-zh-light.webp" width="270" alt="笔与尺。这个页面和网站背后的设计系统。"></picture></a>
<a href="https://lewisdong.com/zh/projects/maze"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-maze-zh-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-maze-zh-light.webp" width="270" alt="MazeRunners。一座实体迷宫，球滚过去，灯光、声音和计分一起动。"></picture></a>
<a href="https://lewisdong.com/zh/projects/grassland"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-grassland-zh-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-grassland-zh-light.webp" width="270" alt="草原铁潮。浏览器里的即时战略游戏，第一章有五关。"></picture></a>
<a href="https://lewisdong.com/zh/projects/going-straight"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-going-straight-zh-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-going-straight-zh-light.webp" width="270" alt="金盆洗手。一个 70 段的像素游戏，中英文都能玩到结局。"></picture></a>
<a href="https://lewisdong.com/zh/projects/walkie"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-walkie-zh-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/case-walkie-zh-light.webp" width="270" alt="Walkie。戴在手腕上的遥控器，用来批准 Claude Code 的操作。"></picture></a>

## 设计决策

每个公开案例至少用 `DesignDecisionTradeoffSchema` 记录两条中英双语的决策，这个下限由 `tests/lib/case-registry.test.ts` 检查。

| 字段 | 内容 |
|---|---|
| `humanTension` | 使用者遇到的问题：不适、注意力负担，或者出错的代价。 |
| `rejectedAlternatives` | 没有采用的常规做法，以及各自的不足。 |
| `chosenTradeoff` | 最终实现的机制。 |
| `residualCostOrRisk` | 选定方案之后仍未验证或仍有代价的部分。 |

读者可以在 `/projects` 横向比较各案例的这些决策。

## 基于证据的 AI 检索

`/ai` 和 `app/api/ai/match/route.ts` 回答关于作品的问题。设计上，每条回答都以已存档的证据为准：

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/search-zh-dark.png"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/search-zh-light.png" alt="问题先脱敏，再与存档证据匹配，最后用存档文字作答。" width="880"></picture>

1. **输入。** `redactPii()` 去掉邮箱、电话号码和 URL，查询截断到 1,200 个字符。
2. **检索。** 2026 年 12 月 17 日的语料共 151 段，包括公开案例、文章、交互模式和审查记录。检索用 BM25F 加一个预先计算的 64 维 `int8` 语义索引（`pnpm semantic:build`）。不同证据类型有不同权重：设计理由 2.8，研究引语 2.4，已声明的局限 2.0，叙述 1.0。
3. **输出。** 如果配置了 OpenAI 或 Gemini 的 key，模型只能返回经 Zod 校验的标识符（`slug`、`evidenceIds`、`reasonCode`）。访客读到的文字直接取自存档语料（`EVIDENCE_CORPUS_MAP`），不由模型生成。

两个 AI 接口（match 和 critique）共用一个限额：每个 IP 地址每小时 20 次。

## 可打印材料

- `/brief/print` 把决策排成 A4 页面，供面试使用；页面上的二维码由本地编码器（`src/lib/pdf/qr-svg.ts`）生成 SVG。
- `pnpm decks:build` 在 `public/decks/` 生成三份面向不同岗位的 PDF（每份约 0.22 MB）。
- `public/resume/` 里的简历 PDF 是 Lewis 投递用的那一份。如果 PDF 和 `/resume` 页面说法不一致，`tests/lib/resume-sync.test.ts` 会失败。
