[English](Measurement) · **简体中文**

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/measurement-zh-dark.png"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/measurement-zh-light.png" alt="测量" width="880"></picture>

v7.1 建立了一套测量体系，用来回答四个问题：真实访客的体验如何？慢在哪里？哪里出了错？某次改动有没有让网站变慢、变重或更难访问？本页逐一说明每个部分，以及在哪里查看。

## 实测数据（Core Web Vitals）

- **采集。** 浏览器用 `web-vitals` 5 的 attribution 版本上报 LCP、INP、CLS、FCP 和 TTFB。上报用 `sendBeacon` 发往 `/api/vitals`；浏览器不支持时改用带 `keepalive` 的 `fetch`。自动化浏览器（`navigator.webdriver`）不上报；服务器也会丢弃 user agent 像爬虫或脚本的请求。
- **存储。** 存在 Upstash Redis 中，按日期、指标和路由分组各存一个列表。每个列表保留最新的 2,000 个值（归因数据为 500 个），保存 31 天。
- **看板。** [`/zh/lab`](https://lewisdong.com/zh/lab) 按路由分组显示各指标的第 75 百分位，并标出良好、需改进或较差，另有最近 30 天的每日趋势。

## 慢在哪里（归因）

数值偏慢时，上报会同时说明原因。服务器逐项检查格式，不符合的一律丢弃。

| 指标 | 记录内容 |
|---|---|
| LCP | 对应元素（一个简短的 CSS 选择器），以及四个阶段：首字节时间、资源加载延迟、资源加载耗时、渲染延迟。 |
| INP | 被操作的元素、指针还是键盘、三个阶段（输入延迟、处理、呈现延迟），以及耗时最长的脚本。脚本只记录主机和路径。 |
| CLS | 位移最大的元素，以及位移量。 |

`/lab` 按指标列出最常见的原因（取前五，评级为“较差”的排在前面），LCP 还会标出耗时最长的阶段。

## 前端报错

- **采集。** 未捕获的错误、未处理的 Promise 拒绝，以及 React 错误边界捕获的错误，都会发往 `/api/errors`。每个页面最多上报五条，重复的会去掉。
- **脱敏。** 浏览器端和服务器端各脱敏一次，详见[安全、隐私与测试](Security-Privacy-and-Testing-zh)。
- **存储。** 按错误指纹每天计数，每种错误保留一条示例信息。
- **看板。** `/lab` 显示每日总数，以及各路由分组最常见的错误。

## Pull request 上的 Lighthouse

`ci.yml` 中的 `lighthouse` 任务在每个 pull request 上运行。测量对象是六个页面：`/`、`/projects`、`/projects/walkie`、`/zh/projects/maze`、`/lab` 和 `/hire`。测量使用移动端设置，页面由任务自己启动的 `next start` 提供。每个页面先预热一次，再正式测三次，取中位数。

**基线。** 中位数与 `scripts/lighthouse-baseline.json` 对比。这份基线由 2026 年 11 月 29 日的七次 CI 运行生成。

- **指标值**取自最新一次运行。
- **每项容差**取以下三者中最大的一个：
  - 该页面各次中位数极差的两倍；
  - 下限：分数 3 分，LCP 250 ms，TBT 50 ms，CLS 0.02，总字节 3%，JS 字节 2%；
  - 上一版基线的容差。

某个页面比基线差、且超出容差时，pull request 失败。

**有意变慢时，** 在同一个 pull request 里更新基线：

```bash
gh run download <run-id> -n lighthouse-report -D lh/<run-id>
pnpm lighthouse:baseline --from lh
git add scripts/lighthouse-baseline.json
```

新的指标值取自这次运行。除非加上 `--fresh`，容差只会保持或放宽，不会收紧。

## 各路由的打包体积

- `pnpm budget:check --json bundle-stats/bundle-stats.json` 记录每个路由 chunk 的 gzip 体积，以及 JS 和 CSS 的总量。chunk 文件名里的内容哈希会去掉，这样不同构建之间可以按路由对比。
- `quality` 任务把这个文件上传为 `bundle-stats` artifact，保留 90 天。
- 在 pull request 上，这个任务会下载最近一次成功的 master 运行留下的同名文件，再由 `pnpm bundle:compare` 把变化达到 0.1 kB 的路由列成表，写进运行摘要。
- 这份对比只报告。真正让构建失败的是[架构与性能](Architecture-and-Performance-zh)里列出的上限。

## 无障碍报告

`pnpm a11y:report` 在浅色和深色下对 sitemap 中的每个页面运行 axe。详见[设计系统与无障碍](Design-System-and-Accessibility-zh)。

## 有效代码行数

`pnpm loc:report` 统计真正起作用的代码：

- **计入：** 已纳入版本控制的代码（应用、CSS、测试、脚本、CI），且 knip 没有报告为未使用、本身是测试或有测试覆盖、不是生成或复制出来的。
- **不计入：** 内容、案例数据、界面文案和配置，另行列出。

每次 CI 都会把统计表写进运行摘要。每次发布的数字保存在 [`scripts/loc-history/`](https://github.com/LewisSwan24/LewisPortfolio/tree/master/scripts/loc-history)。

| 版本 | 有效行数 | 单元测试行覆盖率 |
|---|---|---|
| v7.0.0 | 57,858 | 43.4% |
| v7.1.0 | 66,791 | 56.2% |
| v7.2.0 | 72,197 | 60.9% |

加了三个新案例、清理了没用到的代码之后，CI 在 2026 年 12 月 17 日数出 72,008 行，覆盖率 63.4%。
