[English](Architecture-and-Performance) · **简体中文**

# 架构与性能

## 渲染

- 公开页面都是 React Server Components，在构建时用 `generateStaticParams()` 生成。2026 年 11 月 29 日的构建共生成 137 个页面。
- 两个根布局（`app/layout.tsx`、`app/[locale]/layout.tsx`）都不调用 `headers()`。一旦调用，所有页面都会变成按请求渲染。
- 英文路径不带前缀（`/projects`），中文路径在 `/zh` 下（`/zh/projects`），由 next-intl 处理。
- 案例正文放在 `src/data/cases/` 下的类型化模块里，不放进语言文件。客户端只收到实际用到的界面文案。
- 搜索建议和 `/llms.txt` 是静态路由（`force-static`），需要时再请求，不打包进每个页面。
- 字体自托管（`app/fonts/`：Inter 和 Space Grotesk，采用 SIL Open Font License），构建不依赖 Google Fonts。中文使用访客系统自带的字体。

## 不让重型代码拖累页面

- **Three.js。** 3D 视图先在服务器端渲染一个 SVG 版本，控件可以用键盘操作。WebGL 版本（`SpecimenAxisWebGL`、`HardwareFieldWebGL`）用 `next/dynamic(..., { ssr: false })` 加载，只在元素进入视口且浏览器支持 WebGL2 时才加载。如果 Three.js 代码混进了路由 chunk，体积检查会让构建失败。
- **GSAP。** 需要动画的组件共用一份初始化（`src/lib/motion/gsap.ts`）。组件卸载时清理对应动画；访客开启“减少动态效果”时不播放动画。案例页的分段显示只用 CSS。

## 上限

CI 每次构建后，`pnpm budget:check` 都会读取 `.next/static`，任何一项超限都会让构建失败。

| 项目 | 上限（gzip） | 2026 年 11 月 29 日 |
|---|---|---|
| 最大的共享 JS chunk | 70 kB | 67.3 kB |
| 最大的懒加载 3D chunk | 160 kB | 82.4 kB |
| 最大的路由 chunk | 22 kB | 19.5 kB（`/lab`） |
| 应用 CSS | 68 kB | 43.4 kB |
| 全部 CSS（含字体） | 98 kB | 43.8 kB |
| 路由 chunk 中的 Three.js | 0 | 0 |

`pnpm media:check` 把 `public/projects/` 下的图片和视频总量限制在 12 MB 以内。2026 年 11 月 29 日的总量是 7.45 MB。

从 v7.1 起，这一步还会记录每个路由的体积，pull request 可以逐个路由与 master 对比。详见[测量](Measurement-zh)。
