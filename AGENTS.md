# AGENTS.md

本文件面向参与 `halo-theme-xing` 开发的 AI Agent 与协作者，约定项目上下文、安全红线、Halo `2.28+` 开发规范与验证流程。

> [!IMPORTANT]
> **本地私有环境配置**：如果仓库根目录存在 `AGENTS.local.md`（已加入 `.gitignore`，不会入库），在涉及本地测试环境、部署、预览或站点操作前，请先读取该文件并遵循其中的本地环境信息与安全红线；若不存在则直接忽略。

## 1. 项目定位

- **项目名称**：`halo-theme-xing`（主题标识 `theme-xing`，当前版本 `0.1.0`）
- **目标仓库**：`https://github.com/AliveNeko/halo-theme-xing`
- **目标 Halo 版本**：`>=2.28.0`
- **技术栈**：Thymeleaf 3.1 + Tailwind CSS v4 + `@halo-dev/theme-package-cli`

## 2. 安全与协作红线

1. **凭据与私有信息保护**：
   - 绝对禁止在对话、日志、文档、源码、脚本硬编码或 Git 提交中输出、泄漏或提交个人令牌、密码、内网地址及本机私有路径。
   - 若需要编写本地上传/调用脚本，必须从外部文件或环境变量动态读取凭据，且确保 `.gitignore` 覆盖相关本地文件（本机环境与路径约定统一放在 `AGENTS.local.md` 中）。
2. **线上环境保护**：
   - 未经用户明确确认，禁止对任何线上生产站点执行切换/启用主题、删除或重置配置、修改系统设置等影响线上访客的操作。
   - 线上验证仅允许在用户确认后，以“保持未启用状态 + `?preview-theme=<themeName>`”的方式进行预览。
3. **修改边界**：
   - 未接到明确开发指令前，不擅自改动 `theme.yaml`、`settings.yaml`、`annotation-setting.yaml` 及 `templates/` 下文件。
   - 禁止未经授权执行 `git commit` 或 `git push`。

## 3. Halo 2.28+ 文档查阅工作流

遵循官方 [AI 辅助文档](https://docs.halo.run/developer-guide/theme/ai.md) 要求，在生成或修改模板代码前必须核对最新文档，**不得凭 Spring MVC、旧版 Thymeleaf 或旧版 Halo 经验猜测 API**：

1. 先通过索引 [`https://docs.halo.run/llms.txt`](https://docs.halo.run/llms.txt) 定位相关页面。
2. 将目标页面地址后缀改为 `.md` 读取线上完整正文（若本地查阅文档仓库，不要单独读取 `vo/` 目录下以 `_` 开头的 include 片段）。
3. 文档未覆盖的签名或行为，以目标 Halo 版本的源码为准。

常用核心文档：

- [Thymeleaf 模板语法](https://docs.halo.run/developer-guide/theme/thymeleaf.md)
- [模板变量索引](https://docs.halo.run/developer-guide/theme/template-variables/index.md)
- [Finder API 索引](https://docs.halo.run/developer-guide/theme/finder-apis/index.md)
- [设置选项](https://docs.halo.run/developer-guide/theme/settings.md)
- [主题 SEO](https://docs.halo.run/developer-guide/theme/seo.md)
- [页面布局契约](https://docs.halo.run/developer-guide/theme/page-layout.md)
- [内容样式 (`@halo-dev/content-css`)](https://docs.halo.run/developer-guide/theme/content-styles.md)
- [静态资源](https://docs.halo.run/developer-guide/theme/static-resources.md)
- [与插件集成](https://docs.halo.run/developer-guide/theme/plugin-integration.md)
- [使用 Vite 开发主题](https://docs.halo.run/developer-guide/theme/vite.md)
- [构建与打包](https://docs.halo.run/developer-guide/theme/packaging.md)
- [主题调试与测试](https://docs.halo.run/developer-guide/theme/testing.md)
- [API 变更日志](https://docs.halo.run/developer-guide/theme/api-changelog.md)

## 4. 模板与主题开发硬性规范

### 4.1 Thymeleaf 3.1 + Spring WebFlux
- **禁止**使用已移除的 Web API 表达式对象：`#request`、`#response`、`#session`、`#servletContext`。
- 不要依赖通用教程中的 `param`、`session`、`application` 等 Web 上下文变量或 `#ctx.exchange`。
- Halo 时间字段通常为 `java.time` 类型，统一使用 `#temporals.format(...)`，禁止继续使用旧式 `#dates.format(...)`，并杜绝 `YYYY`（周历年）误用，年份统一用 `yyyy`。
- 普通文本使用 `th:text`；`th:utext` 仅用于 Halo 已处理的受信任富文本 HTML（如 `post.content.content`、`singlePage.content.content`），严禁用于设置项、搜索词或其他可控文本。
- 向 JS 或 JSON-LD 输出模板变量时，使用 `th:inline="javascript"` 进行安全序列化；禁止手拼未转义字符串。
- 可选对象属性使用安全导航 `?.` 与 Elvis `?:` 兜底；集合/字符串判空使用 `#lists.isEmpty` / `#strings.isEmpty`。

### 4.2 路由与静态资源
- 所有内容链接使用对象自身的 `status.permalink` 与 `@{...}` 表达式包裹（既兼容可配置路由，也利于 Halo `?preview-theme=...` 预览态维持）。
- 禁止硬编码可配置路由（如 `/authors/...`、`/moments` 等）。
- 静态资源统一使用 `@{/assets/...}` 或 `#theme.assets(...)`，禁止硬编码 `/themes/<name>/...`。
- 若提供主题 CDN 选项，需确保回退到本地时仍走标准资源表达式。

### 4.3 系统设置与 SEO 边界
- 站点级能力优先使用 Halo 系统设置，不在主题设置中重复提供入口：
  - Logo / 深色 Logo：`site.logo`、`site.darkLogo`（Halo `2.28.1+`）
  - Favicon：系统自动注入
  - 站点标题、基础 `description`、`keywords`、`robots`：系统自动注入，主题**不要**重复输出同名 `<meta>`
  - 全局/内容页 `<head>` 与页脚代码注入：公共布局必须在 `</body>` 前保留 `<halo:footer />`
- `theme.yaml` 中的 `spec.logo` 仅用于 Console 展示主题图标，不可替代前台站点 Logo。
- 若主题新增 `canonical`、Open Graph、Twitter Card 或 `BlogPosting` JSON-LD，必须在 `settings.yaml` 中提供独立开关（如 `seo.enable_metadata`、`seo.enable_structured_data`），方便与 SEO 插件共存。

### 4.4 插件兼容保护
- 访问插件专属能力或入口前，必须先做可用性判断：
  - `pluginFinder.available('PluginFeed')`、`pluginFinder.available('PluginSearchWidget')` 等
  - 评论扩展点使用 `haloCommentEnabled` 与 `<halo:comment ... />` 配合
- 插件未安装或已停用时，模板必须平滑降级，不得抛错影响页面渲染。

### 4.5 Halo 2.28+ 推荐适配能力
- **页面布局契约（2.26+）**：提供 `templates/layout.html` 并声明 `th:fragment="html (head, content)"`，使插件前台页面可复用主题外壳（注意 `head` 非空时由调用方提供 `<title>`，避免双标题）。
- **统一富文本样式（2.28+）**：文章与页面正文可评估接入 `@halo-dev/content-css`（`.halo-content` 与 `--halo-content-*` 设计变量），若与 Tailwind CSS 共存需放在 Tailwind 之前导入。
- **主题预览图（2.25+）**：根目录提供 `screenshot.png`（或 `.jpeg`/`.jpg`/`.webp`），供 Console 展示主题预览。
- **表单交互（2.28+）**：`settings.yaml` 中对象数组（`array`）可使用 `itemFormMode: accordion` 进行就地折叠编辑。
- **配置标识一致性**：`theme.yaml` 的 `metadata.name` 需与主题目录名一致；`spec.settingName` 需与 `settings.yaml` 的 `metadata.name` 一致；显式保留稳定的 `spec.configMapName`。

### 4.6 源码与构建产物边界
- **当前阶段**：已配置 `package.json`（Tailwind CSS v4 + `@tailwindcss/cli` + `@halo-dev/theme-package-cli`）。
  - `pnpm run build:css`：从 `templates/assets/css/input.css` 编译压缩生成 `templates/assets/css/output.css`
  - `pnpm run watch:css`：监听并持续编译 Tailwind CSS
  - `pnpm run package`：打包生成 `dist/theme-xing-<version>.zip`
  - `pnpm run build`：依次执行 `build:css` 与 `package`
- **后续规则**：禁止手改编译生成的 `output.css` 或 `dist/` 产物；若后续引入 Vite 等工程化目录（如 `src/`），同样须只修改源码目录并通过构建命令生成产物。

## 5. 当前仓库结构

```text
halo-theme-xing/
├── theme.yaml               # 主题元数据（theme-xing v0.1.0，requires >=2.28.0）
├── settings.yaml            # 主题设置表单定义（theme-xing-setting）
├── annotation-setting.yaml  # Link 元数据扩展（hide 开关）
├── package.json             # Tailwind CSS v4 构建与 theme-package 打包脚本
├── LICENSE                  # AGPL-3.0 协议
├── README.md                # 项目说明
├── AGENTS.md                # AI 开发与协作规范（本文件）
├── docs/
│   └── baseline-audit.md    # 审计与验证记录
└── templates/
    ├── layout.html          # Halo 2.26+ 页面布局契约（html(head, content)）
    ├── error/               # 404.html / error.html 错误页模板
    ├── modules/             # layout / nav / footer / comment / category-tree
    ├── assets/              # css / js / font / images
    └── *.html               # 首页、文章、单页、归档、分类、标签、作者及插件/自定义页面模板
```

审计与实测验证记录汇总于 [`docs/baseline-audit.md`](./docs/baseline-audit.md)。

## 6. 开发与验证规范

每次完成代码修改后，至少检查与改动相关的以下矩阵（参考 [testing.md](https://docs.halo.run/developer-guide/theme/testing.md)）：

- **页面覆盖**：首页、文章、独立页面、归档、分类集合/归档、标签集合/归档、作者归档、错误页、自定义页面及插件页（瞬间、友链、相册）。
- **内容边界**：空列表、单条、多页分页（上/下一页链接）、无摘要、无封面、长标题、代码块、表格、嵌入媒体。
- **设置项**：默认值、空值、开关切换，以及修改 `theme.yaml` / `settings.yaml` 后在 Console 重载主题配置的效果。
- **插件状态**：可选插件未安装、停用与启用状态下的表现。
- **前端与可访问性**：桌面端与窄屏布局、亮/暗色模式、键盘焦点、图片 `alt`、水平滚动、浏览器 Console 与 Network 无 404/报错。

验证完成后，建议按以下模板记录结果：

```text
Commit:
Theme and Halo versions:
Commands run:
Routes and content states checked:
Settings checked:
Optional plugin states checked:
Browser and viewport:
Known limitations:
```
