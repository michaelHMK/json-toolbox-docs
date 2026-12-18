# JSON Toolbox

English | [简体中文](#简体中文)

**Built for large JSON. All processing stays local.**

JSON Toolbox is a Chrome extension (Manifest V3) for formatting, viewing, minifying, escaping, converting between JSON, YAML, and Java/Spring `.properties`, and comparing JSON—plus on-demand or optional auto-formatting for JSON webpages. It installs with zero website access permissions, triggers zero permission warnings, makes no network requests, and works offline without ads or tracking.

- **Privacy Policy**: [Privacy Policy](PRIVACY.md) · [隐私政策](PRIVACY.md#中文)
- **Support & Feedback**: [GitHub Issues](https://github.com/michaelHMK/json-toolbox-docs/issues)
- **Install**: Available on the Chrome Web Store

## Key Features

- **JSON Formatter & Virtual Tree**: Pretty-print with 2 spaces, 4 spaces, or tabs while preserving large integers and decimal precision. Falls back automatically from strict JSON to lenient JSONC / JSON5 (comments, trailing commas, single-quoted strings, unquoted keys, hex integers) with a status notification, reports syntax errors with line/column navigation, and provides a virtualized collapsible tree with indent guides, level expansion, key/value & JSONPath search (e.g., `$.records[0].active`), match navigation, hover quick-copy (path/value), a bottom JSONPath breadcrumb bar, and one-click copy.
- **Format Converter**: Convert between JSON (including JSONC/JSON5), YAML 1.2, and Java/Spring `.properties` in one page (`Properties → YAML`, `Properties → JSON`, and reverse flattening), with optional **Flat JSON** dot-key output (`YAML → JSON` and `Properties → JSON`, ideal for etcd / ConfigMap), **String values** (`YAML → JSON`), safe quoting, multiline block scalars, preserved number literals, optional type inference, multi-document YAML array output, alias protection, and in-place direction swap.
- **JSON Compare**: Structural diff by path (added, removed, changed, and type-changed) with array index or key-field matching (e.g., `id`), ignored paths, full tree highlights or diffs-only filtering, change navigation, and line-level formatted text diff. Input drawers auto-collapse after comparison with a summary bar to expand or swap.
- **JSON Minify & Escape / Unescape**: Single-line whitespace removal (with lenient JSONC/JSON5 fallback) and JSON string escape/unescape with in-place direction swap and one-click copy.
- **Large Inputs, File Import & Result Download**: Import UTF-8 files via file picker or drag-and-drop across all five tool pages (`.json` and `.properties` up to 50 MiB; `.yaml` / `.yml` up to 10 MiB for YAML source modes). All text inputs and outputs soft-wrap long lines without horizontal scrolling—large imports, pastes, or long lines open in a virtualized editor—and **Save result** downloads the complete output as a local UTF-8 file.
- **Webpage JSON Formatting**:
  - Highlight text on any page and right-click **Open selection in JSON Toolbox** (up to 50 MiB via a one-time in-memory handoff).
  - Right-click any page and choose **Format JSON on this page** for on-demand formatting using temporary `activeTab` access.
  - Optional **Settings → Auto-format JSON pages** in the sidebar (OFF by default) requests site access only when enabled and renders JSON responses inside an isolated viewer with **Formatted / Raw** toggle, JSONPath search, hover quick-copy, breadcrumb bar, **Copy result**, **Open in JSON Toolbox**, and an optional **Also format plain-text pages** sub-option.
- **Workspace, Themes & Languages**: Collapsible desktop sidebar, draggable split-pane divider (double-click to reset), **Maximize result** view, three themes (**Normal** default, **Eye comfort**, **Dark**, shared with the embedded page viewer), and **19 UI languages** (with right-to-left interface support for Arabic while keeping JSON left-to-right).

## Privacy & Permissions

- **Local-only processing**: All parsing, formatting, conversion, search, and diffing run locally in browser memory. The extension makes zero network requests, loads no remote code, and contains no ads, analytics, or tracking.
- **Zero install warnings**: Only `contextMenus`, `activeTab`, `scripting`, and `storage` are declared, while `http://*/*`, `https://*/*`, and `file:///*` remain under `optional_host_permissions` and are ungranted unless you opt in.
- **No saved input history**: Inputs, imported files, webpage payloads, and results are never persisted to disk or synced to the cloud. Only local UI preferences (theme, sidebar collapsed state, split-pane width ratio in `localStorage`, and the optional plain-text auto-format toggle in `chrome.storage.local`) are saved on your device.

See the full [Privacy Policy](PRIVACY.md) for complete details.

## Usage Tips & FAQ

- **How do I enable automatic formatting for local `file://` JSON files?**  
  Open `chrome://extensions/`, go to **JSON Toolbox → Details**, and turn on **Allow access to file URLs**. Then enable **Settings → Auto-format JSON pages** in JSON Toolbox (if it was already enabled, toggle it off and back on).
- **Why does a webpage show a top banner instead of the embedded viewer?**  
  Websites using strict `Cross-Origin-Embedder-Policy: require-corp` headers block embedded extension frames. JSON Toolbox keeps the raw page intact and displays a lightweight banner with **Open in JSON Toolbox** so you can inspect it in a full tool tab.
- **Keyboard shortcuts**:
  - **Cmd/Ctrl + Enter**: Run the current operation on most tool pages
  - **Cmd/Ctrl + B**: Toggle the sidebar on desktop
  - **Ctrl/Cmd + F**: Full-document case-sensitive literal find in text inputs, plain-text results, and the viewer's Raw view (**Enter / Shift+Enter** to cycle matches, **Esc** to return focus)
  - **Esc**: Exit **Maximize result**
  - **Tree navigation**: **Tab** enters/leaves the tree; **Up/Down** move between visible nodes; **Right/Left** expand/collapse or move between parent/child; **Home/End** jump to first/last visible node; **Enter/Space** toggle a branch; in tree search, **Enter / Shift+Enter** step through matches

## Support & Feedback

This repository hosts the public documentation, privacy policy, and issue tracker for **JSON Toolbox**.

- **Bug reports & feature requests**: Please open an issue on [GitHub Issues](https://github.com/michaelHMK/json-toolbox-docs/issues) with your extension version, Chrome version, and steps to reproduce (avoid including sensitive or private JSON data).
- **Privacy questions**: Use the developer contact email shown on the JSON Toolbox Chrome Web Store listing.

---

## 简体中文

[English](#json-toolbox) | 简体中文

**为大 JSON 优化，所有处理都在本地完成。**

JSON 工具箱是一款 Chrome 扩展（Manifest V3），提供 JSON / JSONC / JSON5 格式化、树形查看、压缩、转义、JSON / YAML / Java `.properties` 互转与结构对比，并支持按需或可选自动美化网页 JSON。默认零网站访问权限、安装无权限弹窗警告、无网络请求、无广告与追踪，支持离线使用。

- **隐私政策**：[隐私政策（中文）](PRIVACY.md#中文) · [Privacy Policy (EN)](PRIVACY.md)
- **反馈与支持**：[GitHub Issues](https://github.com/michaelHMK/json-toolbox-docs/issues)
- **安装方式**：通过 Chrome Web Store 安装

### 主要功能

- **JSON 格式化与虚拟树视图**：支持 2 空格、4 空格或 Tab 缩进，完整保留大整数与小数精度；严格 JSON 解析失败时自动回退到 JSONC / JSON5 宽松解析（注释、末尾逗号、单引号、无引号键名、十六进制整数）并显示提示；支持语法错误行列跳转；提供虚拟滚动树形视图、缩进引导线、按层级展开、键/值与 JSONPath 搜索（如 `$.records[0].active`）、逐项跳转、节点悬浮快捷复制（路径/值）、底部 JSONPath 面包屑与一键复制。
- **格式转换**：在同一页面内完成 JSON（含 JSONC/JSON5）、YAML 1.2 与 Java/Spring `.properties` 互转（支持 `Properties → YAML`、`Properties → JSON` 及反向展平），支持可选**平铺 JSON** 点号键输出（`YAML → JSON` 与 `Properties → JSON`，适合 etcd / ConfigMap）与**值转为字符串**（`YAML → JSON`），提供安全引号、多行块标量、保留数位精度、可选类型推断、多文档 YAML 转 JSON 数组、别名防护与原位方向互换。
- **JSON 对比**：按路径展示结构差异（新增、删除、值变更、类型变化），支持数组按下标或键字段（如 `id`）配对、忽略指定路径、完整树高亮差异或「只看差异」模式、逐项跳转与格式化文本逐行 Diff；对比完成后自动折叠输入区，可通过顶部摘要条随时展开或交换输入。
- **JSON 压缩与转义 / 去转义**：去除空白压缩为单行（兼容 JSONC / JSON5 宽松输入），以及 JSON 字符串转义与还原，支持原位交换方向与一键复制。
- **大文件导入、大文本编辑与结果下载**：五个工具页面均支持选择或拖放导入 UTF-8 本地文件（`.json` 与 `.properties` 单个上限 50 MiB；YAML 源模式的 `.yaml` / `.yml` 上限 10 MiB）；所有文本输入与输出框均自动软折行且无需横向滚动，大文件、长文本粘贴或超长单行会在虚拟编辑器中直接打开，点击**保存结果**可下载完整的本地 UTF-8 文件。
- **网页 JSON 格式化**：
  - 选中任意网页文本后右键「**在 JSON 工具箱中打开选中内容**」（上限 50 MiB，通过纯内存一次性令牌传递）。
  - 在任意标签页右键「**格式化此页 JSON**」，通过临时 `activeTab` 权限按需美化当前页。
  - 可选开启侧边栏「**设置 → 自动格式化网页中的 JSON**」（默认关闭，仅主动开启后请求站点访问权限），在隔离查看器中提供 **格式化 / 原文** 切换、JSONPath 搜索、悬浮快捷复制、面包屑导航、复制、「在工具箱中打开」及可选「**同时格式化纯文本页面**」子开关。
- **工作区、主题外观与多语言**：桌面端支持收起侧边栏、拖拽调整左右分栏比例（双击重置）与「专注结果」全屏查看；提供**正常**（默认）、**护眼**、**暗色**三种主题（网页内嵌查看器同步跟随）；内置 **19 种界面语言**（阿拉伯语采用从右向左布局，JSON 内容与树保持从左向右）。

### 隐私与权限

- **纯本地处理**：所有解析、格式化、转换、搜索与对比均在浏览器本地内存中完成，不发起网络请求、不加载远程代码，无广告、分析统计或第三方追踪。
- **安装零警告**：仅声明 `contextMenus`、`activeTab`、`scripting`、`storage`，网页访问权限放在 `optional_host_permissions`（`http://*/*`、`https://*/*`、`file:///*`）中，未主动开启前不授予任何网站读取权限。
- **不保存输入记录**：输入内容、导入文件、网页数据与处理结果均不会持久化到磁盘或云端；本机仅保存界面偏好（主题、侧边栏折叠状态、分栏比例存于 `localStorage`，可选纯文本自动格式化开关存于 `chrome.storage.local`）。

完整的数据处理与权限说明请查阅[隐私政策](PRIVACY.md#中文)。

### 使用提示与常见问题

- **如何开启本地 `file://` JSON 文件自动格式化？**  
  请先打开 `chrome://extensions/`，进入 **JSON 工具箱 → 详情** 并开启「**允许访问文件网址**」，再回到扩展侧边栏开启「**自动格式化网页中的 JSON**」（若此前已开启，请先关闭再重新开启一次）。
- **为什么部分网页顶部出现横幅提示而不是直接内嵌美化视图？**  
  当网站启用了严格的 `Cross-Origin-Embedder-Policy: require-corp` 响应头时会拦截扩展内嵌框架。此时扩展会保持原网页不变，并在页面顶部提供轻量横幅，点击「在工具箱中打开」即可在完整工具标签页中查看。
- **常用快捷键**：
  - **Cmd/Ctrl + Enter**：在多数工具页执行当前操作
  - **Cmd/Ctrl + B**：在桌面端收起或展开侧边栏
  - **Ctrl/Cmd + F**：在输入区、纯文本结果区和查看器原文视图中全文查找字面文本（**Enter / Shift+Enter** 上下跳转，**Esc** 返回焦点）
  - **Esc**：退出「专注结果」全屏查看
  - **树形导航**：**Tab** 进入或离开树；**上/下方向键**移动节点；**右/左方向键**展开、折叠或跳转父子节点；**Home/End** 跳至首尾节点；**Enter/空格**切换展开状态；树搜索框中按 **Enter / Shift+Enter** 跳转命中项

### 支持与反馈

本仓库为 **JSON 工具箱** 的对外公开文档、隐私政策与问题反馈入口。

- **缺陷反馈与功能建议**：欢迎在 [GitHub Issues](https://github.com/michaelHMK/json-toolbox-docs/issues) 提交问题，并附上扩展版本号、Chrome 版本及复现步骤（请勿在公开 Issue 中粘贴敏感或隐私 JSON 数据）。
- **隐私相关咨询**：请通过 Chrome Web Store 扩展详情页提供的开发者联系邮箱联系。
