# Leo 的小站

一个纯静态、无构建、无第三方运行时依赖的个人主页，托管在 GitHub Pages。

- 首页：`/`
- 游戏：`/game/`（作品列表）
- 下载 / 试玩：`/game/` → 小猪佩奇的午夜时光（推荐下载 Windows / Android 客户端；`/game/ppm/` 可在线试玩）
- 查分页：`/qhzx20268as/`（独立静态页，样式自包含）
- 404：`/404.html`

## 设计约定

- 页面是纯 HTML / CSS / JavaScript，不需要 npm、打包器或后端。
- 站点页面使用根相对路径（`/assets/...`、`/game/...`），方便任意子页面引用同一套壳。
- 视觉是浅蓝科技风：淡蓝底 `#e9f1fb`、深蓝强调 `#1f6fd0`、亮蓝 `#4aa3ff`、紫青辅助 `#6a5cff` / `#21c1d6`，文字 `#0b1c2f` / `#3f5b74` / `#677f95`。
- 设计语言：细线边框、毛玻璃（`backdrop-filter`）、网格与极光背景；圆角只用 2–8px 几档（`--radius-xs` … `--radius-lg`），不做胶囊和厚阴影。
- 动效克制但要“顺”：背景网格缓慢漂移、极光光斑浮动、顶部扫描线、滚动进场（`[data-reveal]`）、顶栏滚动收缩、导航下划线生长、卡片悬停抬升与扫光、顶部阅读进度线。全部动效在 `prefers-reduced-motion: reduce` 下关闭。
- 首页是横向分页（scroll-snap + 滚轮 / 拖拽 / 方向键 / 右侧刻度），依次展示概览、作品、关于和“每日一言”。
- “每日一言”由 `assets/js/daily-quote.js` 负责：内置 80 句本地词库按日期做确定性轮换，同一天固定一句并缓存在 `localStorage`（键名 `leo.daily-quote.v1`）；如果能联网，会再向「一言」接口取一句替换当天内容，取不到就静默使用本地词库。
- 全部页面共用 `assets/css/site.css` 里的令牌，颜色一律引用令牌，不写死色值。
- 静态资源链接统一带版本号（当前 `?v=20261228a`）。改完 CSS / JS 后把 `index.html`、`404.html`、`game/index.html` 里的版本号一起提升，避免浏览器缓存旧样式，出现“新 HTML + 旧 CSS”的错位。
- 不加载外部字体和图片；界面图标以内联 SVG 为主，品牌标识使用本地 ICO / PNG。
- 页面上不放“按钮样式”的控件：列表、对话框里的操作一律是单行文字链接，悬停用下划线动画表示。

## 目录结构

```text
.
├─ index.html                  首页（横向分页）
├─ 404.html                    404 页面
├─ robots.txt
├─ .nojekyll                   关闭 GitHub Pages 的 Jekyll 处理
├─ favicon.ico                 站点图标 / 品牌标识
├─ favicon.png / favicon-last.*
├─ assets/
│  ├─ css/
│  │  └─ site.css              设计令牌、站点壳、通用组件、动效
│  └─ js/
│     ├─ site.js               移动导航、顶栏收缩、滚动进场、分页、阅读进度、时钟
│     └─ daily-quote.js        每日一言：本地词库轮换 + 一言接口
├─ game/
│  ├─ index.html               作品列表（卡片 + 详情）
│  └─ ppm/                     小猪佩奇的午夜时光（Scratch 打包成网页）
├─ qhzx20268as/                查分页（独立样式，不依赖 site.css）
└─ backup/                     已下线内容的备份，不参与站点构建
   ├─ pan/                     旧网盘查看页与数据
   ├─ assets/                  旧的 pan.css / editor.css / pan-*.js
   ├─ tools/                   旧本地编辑器
   ├─ tests/                   旧网盘测试
   └─ templates/page.html      旧页面模板
```

## 备份目录

`backup/` 只做归档，页面上没有任何入口指向它。里面的文件不再维护，路径也保持下线时的原样，需要恢复某一页时直接拷回对应位置即可。网盘功能（`/pan/`、在线编辑器、本地扫描工具）已整体下线，原因：外链为 123 网盘 13 天限时链接，维护成本高于收益。

## 新增一个页面

1. 复制 `index.html` 里 `<head>` 与 `<header class="site-header">`、`<footer>` 三段作为页面壳。
2. 正文用 `<section class="section wrap">` + `.section-head`（eyebrow / h1 / sub / lead）。
3. 需要额外样式时，在 `assets/css/site.css` 里追加组件段并复用令牌，不要新写颜色。
4. 站内链接使用根相对路径，例如 `/assets/css/site.css`、`/game/`。
5. 在顶部导航和 `assets/js/site.js` 的导航高亮分支里按需加入入口。

## 测试

无需安装依赖。

```bash
node --check assets/js/site.js
node --check assets/js/daily-quote.js
```

## 部署

```bash
git add .
git commit -m "Update site"
git push origin main
```

GitHub Pages 会自动发布 `main` 分支。
