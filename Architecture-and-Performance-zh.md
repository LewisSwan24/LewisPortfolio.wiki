[English](Architecture-and-Performance) · **简体中文**

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/architecture-zh-dark.png"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/architecture-zh-light.png" alt="架构与性能" width="880"></picture>

## 渲染

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/flow-zh-dark.png"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/LewisPortfolio/images/flow-zh-light.png" alt="案例正文交给服务器，由服务器生成 HTML 发给访客。Three.js 视图、搜索建议和 /llms.txt 在需要时才加载。" width="880"></picture>

- 公开页面都是 React Server Components。`generateStaticParams()` 会在构建时列出这些页面，但多数页面仍在访客打开时才渲染。2026 年 12 月 14 日，线上只有 `/lab/system` 是提前生成好的。
- 英文路径不带前缀（`/projects`），中文路径在 `/zh` 下（`/zh/projects`），由 next-intl 处理。
- 案例正文放在 `src/data/cases/` 下的类型化模块里，不放进语言文件。客户端只收到实际用到的界面文案。
- 搜索建议和 `/llms.txt` 是静态路由（`force-static`），需要时再请求，不打包进每个页面。
- 字体自托管（`app/fonts/`：Lexend、Shantell Sans、站酷快乐体和 Geist Mono，采用 SIL Open Font License），构建不依赖 Google Fonts。站酷快乐体只保留中文页面标题用到的字，其他中文使用访客系统自带的字体。

## 不让重型代码拖累页面

- **Three.js。** 3D 视图先在服务器端渲染一个 SVG 版本，控件可以用键盘操作。WebGL 版本（`SpecimenAxisWebGL`、`HardwareFieldWebGL`）用 `next/dynamic(..., { ssr: false })` 加载，只在元素进入视口且浏览器支持 WebGL2 时才加载。如果 Three.js 代码混进了路由 chunk，体积检查会让构建失败。
- **GSAP。** 需要动画的组件共用一份初始化（`src/lib/motion/gsap.ts`）。组件卸载时清理对应动画；访客开启“减少动态效果”时不播放动画。案例页的分段显示只用 CSS。

## 上限

CI 每次构建后，`pnpm budget:check` 都会读取 `.next/static`，任何一项超限都会让构建失败。

| 项目 | 上限（gzip） | 2026 年 12 月 16 日 |
|---|---|---|
| 最大的共享 JS chunk | 70 kB | 67.3 kB |
| 最大的懒加载 3D chunk | 160 kB | 82.4 kB |
| 最大的路由 chunk | 22 kB | 19.1 kB（`/lab`） |
| 应用 CSS | 68 kB | 47.6 kB |
| 全部 CSS（含字体） | 98 kB | 48.1 kB |
| 路由 chunk 中的 Three.js | 0 | 0 |

`pnpm media:check` 把 `public/projects/` 下的图片和视频总量限制在 12 MB 以内。2026 年 12 月 16 日加了三个新案例之后，总量是 10.76 MB。

从 v7.1 起，这一步还会记录每个路由的体积，pull request 可以逐个路由与 master 对比。详见[测量](Measurement-zh)。
