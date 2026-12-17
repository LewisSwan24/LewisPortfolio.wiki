[English](Security-Privacy-and-Testing) · **简体中文**

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/security-zh-dark.png"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/security-zh-light.png" alt="安全、隐私与测试" width="880"></picture>

## 响应头与内容安全策略

`next.config.js` 为所有路由设置响应头：

- **CSP：** `object-src 'none'`、`base-uri 'self'`、`form-action 'self'`、`frame-ancestors 'none'`，以及 `frame-src` 的白名单。`'unsafe-eval'` 只在开发环境加入 `script-src`，因为 Next.js 的 Fast Refresh 需要它。
- **其他响应头：** `X-Content-Type-Options: nosniff`、`Referrer-Policy: strict-origin-when-cross-origin`、`Permissions-Policy` 和 `Strict-Transport-Security`。

`/brief/*` 页面按请求生成。对这些页面，`middleware.ts` 每次请求都生成新的 nonce（`x-nonce`），把响应标记为 `x-csp-layer: dynamic-brief`，并设置 `Cache-Control: private, no-store`。其他页面不受影响。

## 遥测接口接受哪些数据

遥测接口不收集个人数据。每个接口都用严格的 Zod schema 校验输入，不符合的一律拒绝。

| 接口 | 接受的内容 | 其他处理 |
|---|---|---|
| `/api/vitals` | 固定列表中的指标名（LCP、INP、CLS、FCP、TTFB、interaction）、一个数值，以及固定列表中的路由分组。从 v7.1 起还可附带归因：一个 CSS 选择器、一个去掉查询参数的脚本地址，以及各阶段耗时。 | 丢弃来自爬虫和自动化浏览器的请求；格式不符的选择器和地址也会丢弃。 |
| `/api/errors` | 错误信息、栈顶一帧和路由分组。 | 请求体超出大小限制时返回 `413`。错误信息在浏览器端和服务器端各脱敏一次，去掉查询参数、邮箱、token，以及较长的十六进制或 base64 串。来自浏览器扩展的错误直接忽略。每个页面最多上报五条。 |

两个接口的数据在 Upstash 中保存 31 天（看板显示最近 30 天），每天的存储量有上限。没有 Upstash 时，数据存在内存里。数据怎样使用，见[测量](Measurement-zh)。

`/lab` 页面会公开显示脱敏后的错误信息和选择器。这两个接口没有按 IP 限流，所以任何人都能提交通过脱敏检查的字符串。要加限流，就得存储 IP 地址的哈希值；这一点尚未决定。

## 其他限制

- **联系表单：** 隐藏的蜜罐字段、Zod 校验，每个 IP 地址 10 分钟内最多 3 条。
- **AI 检索和评审：** 共用每个 IP 地址每小时 20 次的限额，输入在发出前先脱敏。
- **MCP 接口（`/api/mcp`）：** 每个 IP 地址每小时 40 次。

## 测试

<picture><source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/checks-zh-phone-dark.webp"><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/checks-zh-phone-light.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/checks-zh-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/checks-zh-light.webp" width="880" alt="一次改动怎么上线。读，检查类型、lint、没用到的代码，还有一份不能说的话的清单。测，先跑单元测试，再用真浏览器把整个网站走一遍。量，每一页的无障碍，六个页面的速度，每条路由的大小。上线，合并到 master，lewisdong.com 随之更新。有一步不过就停下。"></picture>

| 测试 | 工具 | 2026 年 12 月 16 日的规模 |
|---|---|---|
| 单元测试和组件测试 | Vitest 4 和 Testing Library，覆盖率由 v8 统计 | 114 个文件，1,223 个测试 |
| 在生产构建上跑的端到端测试 | Playwright，Chromium，4 个 worker | 53 个 spec 文件，600 个测试 |
| 截图比对 | Playwright（`visual.yml`），与已提交的基线比较 | 48 张：12 个页面，浅色和深色，390 和 1440 px 两种宽度 |
| 每晚的端到端测试 | Playwright，WebKit（`webkit.yml`） | 同一批 spec |
| 无障碍 | axe-core：全站报告加功能测试 | 见[设计系统与无障碍](Design-System-and-Accessibility-zh) |
| 性能 | Lighthouse 12，移动端，对照已提交的基线 | 见[测量](Measurement-zh) |

CI 的全部检查项，以及哪些会拦截 pull request，见 [README](https://github.com/LewisSwan24/LewisPortfolio/blob/master/README.zh-CN.md#一次改动怎么上线)。
