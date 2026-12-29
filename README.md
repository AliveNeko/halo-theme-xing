# halo-theme-xing

面向 Halo `2.28+` 的简约书卷风个人博客主题（主题标识 `theme-xing`，显示名 `Xing`）。

## 基本信息

- **主题标识**：`theme-xing`（显示名 `Xing`，当前版本 `0.1.0`）
- **目标 Halo 版本**：`>=2.28.0`
- **开发规范**：详见 [`AGENTS.md`](./AGENTS.md)
- **审计与验证记录**：详见 [`docs/baseline-audit.md`](./docs/baseline-audit.md)

## 效果预览

![halo-theme-xing 首页亮色与暗色效果预览](./screenshot.png)

![halo-theme-xing 文章页亮色与暗色效果预览](./docs/images/post-split.png)

## 特性亮点

- **书卷质感双主题**：默认采用固定细微颗粒纹理背景（可自定义底色，另可选素雅褶皱纸纹、纯色或自定义图片背景），暗色为暖炭灰 Monokai 风格；默认跟随系统明暗并实时响应切换，同时提供下拉菜单手动选择。
- **零外链离线字体**：内置自托管霞鹜文楷屏幕阅读版（LXGW WenKai Screen），不依赖第三方字体 CDN，正文舒朗易读、代码块保持等宽呈现。
- **专注长文阅读**：单栏宽屏正文布局，接入 `@halo-dev/content-css` 统一富文本排版（含响应式表格包裹）；宽屏右侧悬浮目录（TOC），窄屏与移动端通过角落浮钮呼出目录抽屉；支持图片 `alt` / `<figcaption>` 自动图注、暗色模式图片柔和压暗开关、跟随明暗主题的 Fancybox 原图灯箱，以及极简 `@media print` 打印 / 导出 PDF 样式。
- **便捷交互与主题配置**：支持 `/` 快捷键呼出搜索（`PluginSearchWidget` 弹窗与页面主体同宽并适配亮/暗配色）；桌面/移动端自适应与抽屉导航，后台采用 Halo `2.28+` 手风琴数组表单，可视化配置背景、字体、日期格式、头像与社交链接、返回顶部样式及静态资源 CDN。
- **Halo `2.28+` 深度适配**：实现 `templates/layout.html` 页面布局契约，支持 `site.darkLogo` 深浅双 Logo 自动切换，页脚版权自动回退站点配置。
- **主流插件平滑兼容**：兼容评论、搜索、RSS、Shiki 代码高亮、SEO 工具集、瞬间、友链与图库等插件，未安装或停用时自动降级不报错。

## 安装与升级

要求 Halo 版本 `>=2.28.0`。

### 方式一：本地上传 ZIP

1. 前往 [GitHub Releases](https://github.com/AliveNeko/halo-theme-xing/releases/latest) 下载最新的 `theme-xing-<version>.zip` 附件。
2. 登录 Halo 管理后台，进入 **外观 → 主题 → 主题管理 → 安装 → 本地上传**，选择该压缩包上传。

### 方式二：远程下载安装

在 Halo 管理后台进入 **外观 → 主题 → 主题管理 → 安装 → 远程下载**，粘贴对应版本的 Release 附件直链（以 `v0.1.0` 为例）：

```text
https://github.com/AliveNeko/halo-theme-xing/releases/download/v0.1.0/theme-xing-0.1.0.zip
```

### 上线前预览与启用

1. 安装后可先保持未启用状态，进入 **Xing** 主题设置配置背景、签名、社交链接、页脚信息等（头像留空时自动使用系统设置中的浅色/深色 Logo，版权信息留空时自动回退站点标题与地址）。
2. 在主题管理中点击 **预览**，或访问 `https://<your-domain>/?preview-theme=theme-xing` 检查实际页面效果。
3. 确认无误后点击 **启用** 即可切换。

### 后续升级

发布新版本后，在 **外观 → 主题 → 主题管理 → Xing → 升级** 中上传新版 ZIP 即可（无需卸载重装），已保存的主题配置会自动保留。

## 当前目录结构

```text
halo-theme-xing/
├── theme.yaml               # 主题元数据（theme-xing v0.1.0，requires >=2.28.0）
├── settings.yaml            # 主题设置表单定义（theme-xing-setting）
├── annotation-setting.yaml  # 友链（Link）隐藏标记元数据设置
├── package.json             # Tailwind CSS v4 构建与 @halo-dev/theme-package-cli 打包配置
├── LICENSE                  # AGPL-3.0 开源协议
├── screenshot.png           # Halo Console 主题预览图（亮/暗色拼合）
├── README.md                # 项目说明文档
├── AGENTS.md                # AI Agent 与协作开发规范
├── docs/
│   ├── baseline-audit.md    # 审计清单与验证记录
│   └── images/              # 预览截图
└── templates/
    ├── layout.html          # Halo 2.26+ 页面布局契约（html(head, content)）
    ├── error/               # 404.html / error.html 错误页模板
    ├── index.html           # 首页文章列表
    ├── post.html            # 文章详情页
    ├── page.html            # 独立页面
    ├── archives.html        # 文章归档
    ├── categories.html      # 分类集合
    ├── category.html        # 分类归档
    ├── tags.html            # 标签集合
    ├── tag.html             # 标签归档
    ├── author.html          # 作者归档
    ├── equipment.html       # 自定义页面模板：我的设备
    ├── moments.html         # 瞬间插件页面
    ├── links.html           # 友链插件页面
    ├── photo.html           # 相册详情插件页面
    ├── photos.html          # 图库插件页面
    ├── modules/             # 公共布局、导航、页脚、评论与分类树片段
    └── assets/              # CSS、JS、自托管字体与图片资源
```

## 构建与打包

```bash
# 安装依赖
pnpm install

# 编译 Tailwind CSS v4
pnpm run build:css

# 监听 CSS 变更
pnpm run watch:css

# 仅打包 ZIP（输出至 dist/theme-xing-<version>.zip）
pnpm run package

# 完整构建（编译 CSS + 打包 ZIP）
pnpm run build
```

## 页面与插件兼容现状

- **内置页面**：首页、文章详情、独立页面、归档、分类集合/归档、标签集合/标签归档、作者归档、错误页面（`404.html` / `error.html`）。
- **自定义页面模板**：我的设备（`equipment.html`）。
- **插件集成**：评论（`<halo:comment />`）、RSS（`PluginFeed`）、搜索（`PluginSearchWidget`）、Shiki 代码高亮兼容、SEO 工具集兼容（不重复输出基础 SEO meta）、瞬间（`moments.html`）、友链（`links.html`）、图库（`photos.html` / `photo.html`）。

## 开发与预览方式

### 1. 本地 Halo `2.28+` 验证环境

建议使用 Docker 部署独立的 Halo `2.28+` 开发实例（开启环境变量 `SPRING_THYMELEAF_CACHE=false`），通过管理后台上传 `dist/theme-xing-<version>.zip` 或挂载本地主题目录进行调试与验收。

### 2. 线上无感预览

打包并上传主题到目标站点（保持**未启用**状态）后，可通过查询参数预览真实文章、附件与插件数据，而不影响正式访客：

```text
https://<your-domain>/?preview-theme=theme-xing
```

## 后续计划

- [x] 评估接入 `@halo-dev/content-css`（`.halo-content`）统一富文本样式
- [ ] 持续完善细节排版与可选插件页面实测

## 致谢与协议

- 感谢 [Halo](https://www.halo.run/) 团队及开源社区
- 感谢 [MagicBreeze/halo-theme-Ying](https://github.com/MagicBreeze/halo-theme-Ying)（[Ying](https://skylan.cc)）提供的初始设计参考
- 本项目遵循 [AGPL-3.0](./LICENSE) 开源协议
