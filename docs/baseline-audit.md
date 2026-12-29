# 主题能力与 Halo 2.28+ 验证记录

> 本文档记录 `halo-theme-xing`（`theme-xing v0.1.2`）的核心实现、兼容性要点与 Halo `2.28.1` 实测验证结果。

## 1. 核心特性与规范实现

### 1.1 主题元数据与配置
- `theme.yaml`：`metadata.name: theme-xing`、`displayName: Xing`、`version: 0.1.2`、`requires: ">=2.28.0"`，`settingName: theme-xing-setting`，`configMapName: theme-xing-configMap`，`author.website: https://github.com/AliveNeko`。
- `settings.yaml`：
  - 支持细微颗粒纹理（默认）/ 素雅褶皱纸纹 / 纯色 / 自定义图片四种背景模式；
  - 支持离线内置霞鹜文楷屏幕阅读版（默认）、MiSans 或自定义字体；
  - `layout.post_time_set` 默认 `iso`（`yyyy-MM-dd`），兼容中式/英式选项；
  - `layout.color_scheme_default` 默认 `system`（跟随系统并实时监听 `prefers-color-scheme`），导航栏提供「跟随系统 / 浅色模式 / 深色模式」下拉切换；
  - `layout.back_to_top_style` 默认 `touhou_random`，支持随机东方角色、指定角色、简洁圆形箭头或关闭；
  - `post_settings.dark_image_dimming`（`switch`，默认 `true`）支持暗色模式正文图片柔和压暗（悬停/灯箱查看恢复原亮度）；
  - `post_settings.toc_collapse_enabled`（`switch`，默认 `false`）支持配置是否自动折叠文章目录子标题（默认完整展开所有层级）；
  - `info_card.socials` 与 `equipment_card.features` 升级为 Halo `2.28+` 的 `$formkit: array` + `itemFormMode: accordion` 手风琴折叠编辑模式（`features` 的 `itemLabels` 仅使用文本字段，避免空图片触发缩略图 400 请求）；
  - `info_card.socials` 图标升级为内置 26 个离线 SVG 前置预览的可搜索/自定义 `select`，`url` 字段按图标互斥 `if:` 条件动态切换标签与提示（`preserve: true`）；前台智能补全 `mailto:`、QQ 客户端协议 `tencent://message/`、`https://t.me/`，微信支持二维码图片灯箱扫码与纯微信号一键复制（轻量 Toast 提示）；
  - 页脚整合为两行右对齐展示（版权信息与 Powered by 同行，ICP 与公安备案号同行）；
  - `footer_card` 默认建站年份与版权名称/链接留空，模板自动回退至 `site.title` 与 `site.url`。

### 1.2 Thymeleaf 3.1 / Spring WebFlux 规范
- 提供 `templates/layout.html` 页面布局契约（`th:fragment="html (head, content)"`），Halo `2.28.1` 识别为 `SUPPORTED`。
- 静态资源统一走 `@{/assets/...}` 与 `#theme.assets(...)`（含可选 CDN 前缀）；内容链接统一走 `status.permalink`。
- 日期格式化统一使用 `#temporals.format(...)`（年份使用 `yyyy`）并带空值保护。
- 全量禁用已移除的 Web API 表达式对象（`#request`、`#response`、`#session`、`#servletContext`、`param` 等）。
- `site.darkLogo` 深浅双 Logo 自动切换；评论、搜索、RSS 等插件入口均带可用性保护并支持平滑降级。
- 公共布局在 `</body>` 前保留 `<halo:footer />`，不重复输出系统管理的站点级 SEO meta。

### 1.3 视觉与前端工程
- 构建流程：`package.json` 集成 Tailwind CSS v4（`@tailwindcss/cli`）、`@halo-dev/content-css` 与 `@halo-dev/theme-package-cli`，通过 `pnpm run build` 生成 `templates/assets/css/output.css` 与 `dist/theme-xing-<version>.zip`。
- 全站暗色模式（含首页、文章、归档、分类、标签、设备、友链、瞬间、相册与错误页）统一采用暖橄榄炭灰 Monokai 风格配色。
- 正文区域（文章、单页、设备附加内容及瞬间紧凑排版）接入 `@halo-dev/content-css` 并映射 `--halo-content-*` 亮/暗色书卷风变量；保留绿色 `#` 标题前缀与暖灰左竖条引用块，并通过 `.halo-table-wrapper` 自动包裹裸表格，兼顾常规表格 100% 宽度与宽表横向滚动。
- 正文图片采用 `max-width: 100%; width: auto; height: auto;` 居中自适应并绑定 Fancybox 灯箱；支持暗色模式图片柔和压暗（`brightness(0.88)`，悬停恢复 `brightness(1)`，灯箱保持 `none`）及独立块级图片 `alt` / `<figcaption>` 自动图注。
- 文章目录在 `>=1400px` 宽屏右侧悬浮显示，在 `<1400px` 窄屏与移动端通过左下角浮钮呼出右侧滑出抽屉（层级高于返回顶部按钮，支持遮罩、`Escape` 及点击目录链接自动关闭；无标题文章自动隐藏），支持通过 `post_settings.toc_collapse_enabled` 配置子标题自动折叠（默认不折叠）。
- 首页分页调整为左「上一页」、右「下一页」（「下一页」带 `ml-auto`，保证第 1 页右对齐、末页左对齐）。
- 文章页 `.meta` 信息行新增仅管理员（`super-role`、`post-editor`）可见的快捷「编辑」（直达编辑器并支持 `returnToView=true` 返回文章页）与「管理」（新标签打开文章管理列表按标题筛选）入口，打印时自动隐藏。
- 集成 `PluginSearchWidget` 快捷键 `/` 唤起搜索（不劫持输入框/评论框/灯箱内按键，未绑定 `t` 键），通过 Shadow DOM 样式注入使搜索弹窗宽度与页面 `<main>` 断点完全一致，并适配亮/暗色配色变量。
- 提供 `@media print` 极简打印 / 导出 PDF 样式，打印时自动隐藏导航、目录、浮钮、返回顶部立绘、评论、翻页与纸纹背景，暗色模式亦强制输出纯白底深墨色正文。
- 移动端抽屉菜单配备半透明模糊遮罩层，支持点击遮罩、`Escape` 键与点击菜单链接关闭。

## 2. 后续待办
- 若安装对应插件，补充运行态实测 `moments.html`、`links.html`、`photos.html` 与 `photo.html`。

## 3. 验证记录（Halo 2.28.1）

```text
Theme and Halo versions: theme-xing v0.1.2 on Halo 2.28.1 (PostgreSQL 18, SPRING_THYMELEAF_CACHE=false)
Commands run:
  - pnpm add -D @halo-dev/content-css (2.28.0) & pnpm run build -> Tailwind CSS v4 + dist/theme-xing-0.1.2.zip
  - Verified CSS cascade order in output.css: properties -> theme -> base -> components (.halo-content) -> utilities
  - Static template/security/privacy scan -> 0 prohibited Thymeleaf expressions, 0 private leaks
  - Theme upgrade & reload via Halo Console API -> phase=READY, pageLayout.state=SUPPORTED
Routes and content states checked:
  - / (200, next ml-auto), /page/2 (200, prev left + next ml-auto right), /page/3 (200, prev left),
    /archives (200), /categories (200), /tags (200),
    /archives/halo-2-28-theme-xing-regression-test (200, pinned + long title + TOC + image + code + table + caption),
    /archives/no-cover-no-excerpt-test (200, TOC & FAB hidden),
    /about (200), /equipment (200)
  - Every HTML page: unique <title>, balanced <main> (1/1), 0 Thymeleaf/SpEL template errors
Settings checked:
  - info_card.socials: array + accordion, 26/26 offline SVG preview icons loaded (32x32), searchable & allowCreate verified; dynamic conditional url hints verified for mail/qq/wechat/telegram with preserve:true; frontend mailto, tencent://, https://t.me/, wechat copy toast & QR lightbox verified
  - footer: two-line right-aligned layout verified with ICP & GA badges
  - theme.yaml: author.website points to https://github.com/AliveNeko
  - equipment_card.features: array + accordion, text-only itemLabels with zero HTTP 400 thumbnail errors
  - post_settings.dark_image_dimming: switch toggle verified OFF (filter: none) and restored ON (filter: brightness(0.88))
  - post_settings.toc_collapse_enabled: switch toggle verified default false (0 collapsed) and true (sub-headings collapsed)
  - Post admin actions: hidden for anonymous visitors; rendered with editor/returnToView and list keyword links for admin role
Optional plugin states checked:
  - STARTED: shiki, PluginSearchWidget, PluginFeed, editor-hyperlink-card, PluginCommentWidget
  - moments.html / links.html / photos.html / photo.html verified statically (plugins not installed on dev instance)
Browser and viewport:
  - 1600x950 desktop, 900x800 tablet & 390x844 mobile (light/dark modes)
  - Search modal width aligned with <main> (1024px at 1600px, 768px at 900px); '/' opens modal, '/' inside input types normally, 't' does not scroll top
  - Mobile TOC drawer (z-index 1010) & backdrop (1005) cleanly cover back-to-top button (1000)
  - Dark image dimming: brightness(0.88) default, brightness(1) on hover, none in Fancybox lightbox
  - Auto image caption generated cleanly; table wrapped in .halo-table-wrapper at 100% container width (926px)
  - @media print CSSOM verified (11 rules present and parsed)
Known limitations:
  - Optional plugin pages (moments/links/photos/photo) pending runtime check with plugins installed
  - pnpm-lock.yaml is included in ZIP by theme-package-cli root *.yaml rule
```
