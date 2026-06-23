# MiniMD 设计文档（Spec）

- **项目**：MiniMD —— 跨平台 Markdown 桌面编辑器
- **日期**：2026-06-23
- **状态**：已通过 brainstorming 全流程确认，待 spec 审查
- **需求来源**：`docs/requirement.md`
- **工程记忆**：`memory.md`（中断后恢复入口）

---

## 1. 项目概述

MiniMD 是一个使用 Tauri 2 构建的跨平台（macOS / Windows / Linux）桌面 Markdown 编辑器，提供现代、无干扰的写作体验。核心特性：分屏实时预览、源码-预览同步滚动、原生文件系统集成、macOS 范式 UI（圆角窗口、圆角侧边栏、玻璃拟态标题栏）。

### 技术栈

| 组件 | 选型 | 版本 |
|---|---|---|
| 应用框架 | Tauri 2 | `^2.x` |
| 前端框架 | Vue 3（Composition API + `<script setup>`） | `^3.5` |
| 构建工具 | Vite | `^6` |
| 状态管理 | Pinia | `^2.2` |
| 国际化 | vue-i18n | `^9` |
| 编辑器 | CodeMirror 6 | `^6.0.5` |
| Markdown 解析 | marked（标准 GFM） | `^14` |
| XSS 防护 | DOMPurify | `^3` |
| 代码高亮 | Prism | `^1.29` |
| 单元/组件测试 | Vitest | `^2` |
| E2E 测试 | Playwright + tauri-driver | `^1.49` |
| 样式 | 原生 CSS（CSS 变量） | — |
| 字体 | 系统等宽字体（不打包 Web 字体） | — |

### SFC 约定

Vue 单文件组件中块顺序固定为：**`<template>` → `<script setup>` → `<style>`**。

---

## 2. 系统架构

### 2.1 进程模型

Tauri 2 双进程：
- **Rust 后端**：仅做"需要系统能力"的事。本项目中 Rust 只负责**窗口初始化**（自定义标题栏、macOS 红绿灯定位）。
- **前端（Vue 3 + Pinia）**：编辑器、渲染、状态、所有 UI 交互、文件 I/O（经 Tauri 插件）。
- **通信**：Tauri IPC（`invoke` / `listen`）。

> **重要**：经需求澄清，文件 I/O 全部经 Tauri 插件在前端完成；导出 PDF 走系统打印对话框（前端 iframe）。**Rust 后端 0 个 invoke 命令**，只有窗口初始化代码。

### 2.2 IPC 边界

| 操作 | 实现方式 |
|---|---|
| 打开文件对话框 | `@tauri-apps/plugin-dialog` 的 `open()`（前端） |
| 读取文件 | `@tauri-apps/plugin-fs` 的 `readTextFile()`（前端） |
| 保存/另存为 | dialog 的 `save()` + fs 的 `writeTextFile()`（前端） |
| 配置持久化 | `@tauri-apps/plugin-store`（前端） |
| 标题栏窗口控制 | `@tauri-apps/api/window`（前端） |
| 导出 HTML | 纯前端：组装 HTML → `writeTextFile()` |
| 导出 PDF | 纯前端：隐藏 iframe + `print()`，用户在系统对话框选"另存为 PDF" |
| macOS 红绿灯 | `appWindow.setTrafficLightPosition()`（前端调原生 API） |

### 2.3 目录结构

```
MiniMD/
├── memory.md                     # 工程记忆（中断恢复入口）
├── docs/
│   ├── requirement.md            # 原始需求
│   └── superpowers/specs/
│       └── 2026-06-23-minimd-design.md   # 本文件
├── src/                          # Vue 前端
│   ├── components/
│   │   ├── TitleBar.vue          # 自定义标题栏（文件名+*+窗口按钮）
│   │   ├── Toolbar.vue           # B/I/H/List/Link/Code
│   │   ├── StatusBar.vue         # 字数/行数/保存状态
│   │   ├── editor/
│   │   │   ├── MarkdownEditor.vue # CodeMirror 6 封装
│   │   │   └── scroll-sync.ts    # 同步滚动控制器
│   │   └── preview/
│   │       ├── MarkdownPreview.vue # marked + DOMPurify + Prism
│   │       └── source-line-walker.ts # marked walker，打 data-source-line
│   ├── stores/
│   │   ├── document.ts           # 文档内容/路径/dirty/最近文件
│   │   ├── editor-prefs.ts       # 字体/字号/syncScroll/lineNumbers/splitRatio
│   │   └── app.ts                # 主题/布局/i18n/autoSave
│   ├── i18n/
│   │   ├── index.ts
│   │   ├── zh.ts
│   │   └── en.ts
│   ├── composables/
│   │   ├── useFileIO.ts          # 打开/保存/另存为/新建/自动保存
│   │   ├── useExport.ts          # 导出 HTML/PDF
│   │   └── useKeyboard.ts        # 全局快捷键
│   ├── lib/
│   │   ├── marked-setup.ts       # marked 配置 + walker
│   │   └── prism-setup.ts
│   ├── assets/styles/            # 原生 CSS：主题变量、prism 主题
│   ├── App.vue
│   └── main.ts
├── src-tauri/
│   ├── src/
│   │   ├── main.rs
│   │   └── window.rs             # 窗口初始化、红绿灯定位
│   ├── tauri.conf.json
│   └── Cargo.toml
├── tests/
│   ├── unit/                     # Vitest
│   ├── component/                # Vitest + @vue/test-utils
│   └── e2e/                      # Playwright + tauri-driver
│       └── fixtures/
│           ├── long-prose.md
│           ├── many-codeblocks.md
│           └── nested-lists-tables.md
└── package.json
```

### 2.4 设计原则

- **单一职责**：每个 `.vue` / `.ts` 文件单一职责，组件不超过 ~250 行（超出即拆）。
- **store 与 composable 分离**：store 管状态，composable 管行为。
- **隔离与清晰**：每个单元有明确接口，可独立理解和测试。
- **YAGNI**：严格按确认范围实现，不引入未确认功能。

---

## 3. 数据流与状态模型

### 3.1 Pinia Store 设计

**`documentStore`（文档状态，核心）**

```ts
interface RecentFile { path: string; name: string; openedAt: number }

interface DocumentState {
  content: string          // 当前文档全文
  filePath: string | null  // 已保存路径；null = 未保存(新建)
  fileName: string         // 显示名；未保存时为 i18n 的"未命名"
  dirty: boolean           // 未保存修改 → 标题栏 *
  recentFiles: RecentFile[] // 上限 10，持久化到 plugin-store
  encoding: string         // 固定 'utf-8'（MVP）
}
// actions（仅状态变更，不含 I/O）:
//   open(path, content)   — 设 content/filePath/fileName/dirty=false
//   newDoc()              — content='' filePath=null fileName=未命名 dirty=false
//   setContent(text)      — 更新 content 并置 dirty=true
//   markClean()           — 置 dirty=false
//   pushRecent(path)      — 最近文件去重置顶（上限 10）+ 持久化
//   loadRecent()          — 从 plugin-store 加载
//
// 注：save() / saveAs() / newDocument() 这些"行为"（含对话框、文件读写）
//     不在 store，而在 useFileIO composable 中，调用上述 store actions。
```

**`editorPrefsStore`（编辑器偏好，持久化）**

```ts
interface EditorPrefsState {
  fontFamily: string       // 'system' | 'jetbrains' | 'menlo' | ...
  fontSize: number         // 12-20
  syncScroll: boolean      // 同步滚动开关
  lineNumbers: boolean     // CodeMirror 行号显示
  splitRatio: number       // 分屏比例 0-1
}
```

**`appStore`（应用级状态，持久化）**

```ts
interface AppState {
  theme: 'light' | 'dark' | 'system'   // 默认 system
  layout: 'split' | 'preview' | 'editor'
  locale: 'zh' | 'en'
  autoSave: boolean                     // 默认 true
  autoSaveDelay: number                 // 防抖毫秒，默认 2000
}
```

### 3.2 编辑 → 预览 → 落盘 数据流

```
用户输入
  │
  ▼
CodeMirror (doc change 事件)
  │
  ├─► documentStore.setContent() ─► dirty = true
  │                                  │
  │                                  └─► (若 autoSave && filePath !== null)
  │                                       防抖 autoSaveDelay ─► useFileIO.persist()
  │
  └─► MarkdownPreview.vue (watch content)
        │
        ├─► marked.parse() + source-line-walker
        │      └─► 每个块级元素打 data-source-line="N"
        ├─► DOMPurify.sanitize()       ← 防 XSS，保留 data-source-line 属性
        ├─► Prism.highlightAllUnder()  ← 代码高亮
        └─► innerHTML 渲染
```

**渲染是纯函数式管道**：`content → HTML`，无副作用、易测试。同步滚动只读取已渲染 DOM 上的 `data-source-line`，与渲染解耦。

### 3.3 生命周期

- **启动**：`App.vue onMounted` → 异步加载三个 store（从 plugin-store）→ 加载完成后渲染主界面（避免闪烁）。
  - 仅恢复设置（theme/layout/locale/prefs/recentFiles），**不恢复上次文档内容**（避免歧义）。
- **`dirty` 转换**：`setContent` 后 `dirty=true`；`save`/`saveAs` 后 `dirty=false` 并更新 `filePath`。
- **标题栏**：`watch([fileName, dirty])` → `标题 = dirty ? fileName+'*' : fileName`。

### 3.4 配置持久化

| key | 内容 | store |
|---|---|---|
| `app-prefs` | theme, layout, locale, autoSave, autoSaveDelay | appStore |
| `editor-prefs` | fontFamily, fontSize, syncScroll, lineNumbers, splitRatio | editorPrefsStore |
| `recent-files` | RecentFile[] | documentStore |

---

## 4. 编辑器与预览核心（含同步滚动）

### 4.1 CodeMirror 6 封装（`MarkdownEditor.vue`）

关键扩展组合：

```ts
const extensions = [
  EditorView.lineWrapping,              // 软换行（Markdown 写作必需）
  markdown(),                           // @codemirror/lang-markdown 语法高亮
  EditorView.theme(editorThemeSpec),    // 注入 CSS 变量适配主题
  highlightActiveLine(),
  history(),                            // 撤销/重做
  keymap.of([...defaultKeymap, ...historyKeymap, ...searchKeymap]),
]
```

**组件职责**：
- 挂载时 `new EditorView({ parent: containerRef })`。
- `v-model` 双向桥接（**防回环**）：
  - 外部 `content` 变化（如打开文件）→ `dispatch` 更新，置 `isExternalUpdate=true`。
  - 用户输入 → `updateListener` 触发 `emit('update', ...)`；若 `isExternalUpdate` 则跳过，避免循环。
- 用 **Compartment** 实现字体/字号/行号的热切换（`reconfigure`），无需重建实例。
- 暴露命令式 API（供工具栏调用）：`wrapSelection(before, after)`、`toggleHeading(level)`、`insertLine(prefix)`、`wrapLink()`。

### 4.2 Markdown 渲染管线（`MarkdownPreview.vue` + `marked-setup.ts`）

```ts
// marked-setup.ts
marked.use({ gfm: true, breaks: false })  // 标准 GFM，单换行不转 <br>
```

**渲染函数（纯函数，易测试）**：

```ts
function renderMarkdown(src: string): string {
  const rawHtml = marked.parse(src, { async: false }) as string
  return DOMPurify.sanitize(rawHtml, { ADD_ATTR: ['data-source-line'] })
}
```

**组件**：
- `watch(documentStore.content)` → `renderMarkdown` → `previewEl.innerHTML = html`。
- `nextTick` 后 `Prism.highlightAllUnder(previewEl)`。
- 渲染完成后通知同步滚动控制器重建映射缓存。

> 不用 `v-html`：需在渲染后立即跑 Prism 和重建滚动映射，手动赋值 `innerHTML` 控制时序更清晰；DOMPurify 已保证安全。

### 4.3 同步滚动：行号映射 walker（`source-line-walker.ts`）

**目标**：让预览 HTML 的每个块级元素带上对应的**源码行号**。

**方法**：自定义 marked renderer，在生成每个块级元素的开标签时注入 `data-source-line`。用「行号游标」跟踪消费到的源码行。

```ts
// 工厂函数：每次 parse 都返回一个全新的 renderer 实例，
// lineCursor 为闭包内局部变量，每次渲染从 1 重新计数。
// ⚠️ 严禁在模块级只创建一个 renderer 复用——否则 lineCursor 会跨渲染累加，行号全错。
function createSourceLineRenderer(): marked.Renderer {
  const renderer = new marked.Renderer()
  const blockMethods = ['heading', 'paragraph', 'code', 'list',
                        'blockquote', 'hr', 'table']
  let lineCursor = 1   // 本次渲染的行号游标，局部于本次 parse

  blockMethods.forEach(m => {
    const orig = renderer[m].bind(renderer)
    renderer[m] = (token, ...rest) => {
      const html = orig(token, ...rest)
      const line = lineCursor
      lineCursor += countLines(token.raw)   // token.raw 按 \n 计数推进游标
      return injectAttr(html, 'data-source-line', line)
    }
  })
  return renderer
}

// 使用：
// marked.use({ renderer: createSourceLineRenderer() })
// 在 MarkdownPreview 每次渲染前重新调用 createSourceLineRenderer()，或
// 在 renderMarkdown 纯函数内每次创建新实例，确保行号隔离。
```

**可靠性依据**：marked 的 block token 严格按源码顺序遍历，`token.raw` 精确对应源码片段，按 `\n` 计数即可还原每个块起始行。无需依赖 marked 内部未公开 API。

**可靠性依据**：marked 的 block token 严格按源码顺序遍历，`token.raw` 精确对应源码片段，按 `\n` 计数即可还原每个块起始行。无需依赖 marked 内部未公开 API。

**注意**：list 嵌套结构只给外层 `<ul>/<ol>` 打标记，子项不单独打（足够用于滚动定位）。

### 4.4 同步滚动控制器（`scroll-sync.ts`）

双向同步，**防回环**是关键。

```ts
interface ScrollMap {
  sourceLineToPreviewOffset: Map<number, number>      // 源行 → 预览块偏移
  previewBlockToLine: Map<HTMLElement, number>        // 预览块 → 源行
}
```

**建立映射**（每次渲染后）：

```ts
function buildScrollMap(previewEl: HTMLElement): ScrollMap {
  previewEl.querySelectorAll('[data-source-line]').forEach(el => {
    const line = Number(el.getAttribute('data-source-line'))
    map.previewBlockToLine.set(el, line)
    map.sourceLineToPreviewOffset.set(line, el.offsetTop)
  })
  return map
}
```

**双向同步逻辑**：

```ts
let isSyncing = false  // 防回环标志

// 编辑器 → 预览
editorEl.on('scroll', () => {
  if (isSyncing || !prefs.syncScroll) return
  isSyncing = true
  const firstVisibleLine = cm.lineAtTop()
  const target = findBlockAtOrBefore(firstVisibleLine, map)
  const ratio = computeRatioWithinBlock(editorEl)
  previewEl.scrollTop = target.offsetTop + target.offsetHeight * ratio
  requestAnimationFrame(() => { isSyncing = false })
})
// 预览 → 编辑器：对称，方向反转
```

**「块内进度比例」策略**：避免跳到块开头的突兀感（长段落 20 行时，滚到段落中间却跳回段首）。按源码当前块内的进度，等比映射到预览块内的进度。

**节流**：`requestAnimationFrame` 合并同一帧内多次滚动事件。

---

## 5. 布局、主题、i18n、工具栏

### 5.1 窗口形态（macOS 范式）

```
╭─────────────────────────────────────────────────╮  ← 窗口圆角 12px
│ ● ● ●   MiniMD — 文档名.md *        ⬚ ▭ ✕      │  ← 自定义标题栏
├─────────────────────────────────────────────────┤
│  ╭───────────╮ ╭────────────╮ ╭──────────────╮ │
│  │ 最近文件  │ │  B I H ≡ 🔗 │ │              │ │
│  │  侧边栏   │ │  ─────────  │ │              │ │
│  │ (圆角)    │ │  编辑器     │ │   预览       │ │
│  │  • a.md   │ │  (圆角卡片) │ │  (圆角卡片)  │ │
│  │  • b.md   │ │            │ │              │ │
│  ╰───────────╯ ╰────────────╯ ╰──────────────╯ │
│  状态栏：字数 1,234 · 行 56 · 已保存 14:23      │
╰─────────────────────────────────────────────────╯
```

- 窗口：`decorations: false`，根容器 `border-radius: 12px` + `box-shadow`。
- **红绿灯**：macOS 用 `appWindow.setTrafficLightPosition()` 定位原生按钮（不模拟）；Windows/Linux 在右侧自绘最小化/最大化/关闭。
- **卡片式布局**：编辑器、预览、侧边栏均为内嵌圆角卡片，距窗口边缘 12-16px，卡片间 8px。
- CSS 变量：`--window-radius: 12px; --card-radius: 10px;`。

### 5.2 三栏 + 三布局模式

| `layout` | 侧边栏 | 编辑器 | 预览 |
|---|---|---|---|
| `split` | 显示（可折叠） | ✓ | ✓（可拖拽分隔条） |
| `preview` | 显示（可折叠） | ✗ | ✓ |
| `editor` | 显示（可折叠） | ✓ | ✗ |

**侧边栏**（承载「最近文件」）：
- 顶部：文档列表（最近 10 个），点击打开。
- 底部：「新建」按钮 + 当前文件路径。
- 可折叠：`Cmd/Ctrl+B` 或侧边栏切换按钮收起（变 0 宽）。
- 圆角卡片样式。

### 5.3 主题系统

纯 CSS 变量 + `data-theme` 属性：

```css
:root[data-theme="light"] {
  --bg: #ffffff; --bg-elevated: rgba(255,255,255,0.7);
  --fg: #1d1d1f; --accent: #007aff; --border: rgba(0,0,0,0.1);
  --editor-bg: #fafafa;
}
:root[data-theme="dark"] {
  --bg: #1e1e1e; --bg-elevated: rgba(40,40,40,0.7);
  --fg: #e5e5e7; --accent: #0a84ff; --border: rgba(255,255,255,0.1);
  --editor-bg: #252526;
}
```

**`theme=system` 实现**：

```ts
const mql = matchMedia('(prefers-color-scheme: dark)')
function applyTheme() {
  const resolved = theme === 'system' ? (mql.matches ? 'dark' : 'light') : theme
  document.documentElement.setAttribute('data-theme', resolved)
}
mql.addEventListener('change', applyTheme)  // 系统切换实时跟随
```

**玻璃拟态**：TitleBar / Toolbar 用 `backdrop-filter: blur(20px)` + 半透明 `--bg-elevated`。Linux 用 `@supports` 检测降级纯色。

**Prism 主题联动**：按 `data-theme` 切换，倾向 CSS 变量重写避免闪烁。

### 5.4 i18n（中英双语）

vue-i18n 9（Composition 模式）：

```ts
export const i18n = createI18n({
  legacy: false,
  locale: appStore.locale,
  fallbackLocale: 'en',
  messages: { zh, en },
})
```

**翻译范围**：工具栏 tooltip、菜单项、对话框文案、设置项、状态栏。B/I/H 等格式标记不翻译。切换入口：设置面板或 `Cmd/Ctrl+Shift+L`。

### 5.5 工具栏交互

| 按钮 | 行为 | 实现 |
|---|---|---|
| B | 粗体 | `wrapSelection('**', '**')` |
| I | 斜体 | `wrapSelection('*', '*')` |
| H | 标题（下拉 H1-H6） | `toggleHeading(level)` |
| List | 无序列表 | `insertLine('- ')`（多行则每行加） |
| Link | 链接 | `wrapSelection('[', '](url)')` |
| Code | 行内/代码块 | `wrapSelection('`', '`')` 或多行包 ` ``` ` |

`preview` 模式下格式化按钮 disabled。tooltip 用原生 `title` 起步。

### 5.6 快捷键

| 快捷键 | 功能 |
|---|---|
| `Cmd/Ctrl+S` | 保存 |
| `Cmd/Ctrl+O` | 打开 |
| `Cmd/Ctrl+N` | 新建 |
| `Cmd/Ctrl+E` | 导出 |
| `Cmd/Ctrl+Shift+E` | 编辑模式 |
| `Cmd/Ctrl+Shift+P` | 预览模式 |
| `Cmd/Ctrl+\` | 分屏模式 |
| `Cmd/Ctrl+B` | 折叠/展开侧边栏 |
| `Cmd/Ctrl+Shift+L` | 切换语言 |
| `Cmd/Ctrl+,` | 设置 |

---

## 6. 原生集成

### 6.1 文件 I/O（`useFileIO.ts`）

全走 Tauri 插件，不经 Rust：

```ts
async function openFile() {
  const path = await open({
    filters: [{ name: 'Markdown', extensions: ['md', 'markdown', 'mdx'] }],
    multiple: false,
  })
  if (!path) return
  await guardUnsavedChanges()
  const content = await readTextFile(path)
  documentStore.open(path, content)
  await documentStore.pushRecent(path)
}

async function saveFile() {
  if (documentStore.filePath === null) return saveAsFile()
  await writeTextFile(documentStore.filePath, documentStore.content)
  documentStore.markClean()
}

async function saveAsFile() {
  const path = await save({
    defaultPath: documentStore.fileName ?? 'untitled.md',
    filters: [{ name: 'Markdown', extensions: ['md'] }],
  })
  if (!path) return
  await writeTextFile(path, documentStore.content)
  documentStore.open(path, documentStore.content)
  await documentStore.pushRecent(path)
}

async function newDocument() {
  await guardUnsavedChanges()
  documentStore.newDoc()
}
```

**错误处理**：所有 I/O 包 `try/catch`，失败用原生 `message()` 对话框报错（文案走 i18n）。**不吞错误**。

**编码**：固定 UTF-8（MVP）。不支持 GBK 等（YAGNI）。

**权限配置**（`tauri.conf.json`）：

```json
"permissions": [
  "fs:allow-read-text-file", "fs:allow-write-text-file", "fs:allow-read-dir",
  "dialog:allow-open", "dialog:allow-save", "dialog:allow-message", "dialog:allow-ask"
]
```

### 6.2 导出（`useExport.ts`）

**导出 HTML（纯前端）**：

```ts
async function exportHtml() {
  const path = await save({ /* ... */ })
  if (!path) return
  const fullDoc = await assembleStandaloneHtml(documentStore.content)
  await writeTextFile(path, fullDoc)
}
```

`assembleStandaloneHtml`：`<!doctype html>` + 内联 CSS（Prism 主题、排版）+ 渲染后 body。**自包含**，不依赖外部文件。

**导出 PDF（系统打印对话框）**：

```ts
function exportPdf() {
  const iframe = createPrintIframe(await assemblePrintableHtml(documentStore.content))
  iframe.contentWindow!.print()
}
```

调起系统打印对话框，用户选"另存为 PDF"或实体打印。

### 6.3 自动保存

```ts
const debouncedSave = debounce(async () => {
  if (!appStore.autoSave) return
  if (documentStore.filePath === null) return   // 未存盘文档不自动弹另存为
  await saveFile()
}, appStore.autoSaveDelay)

watch(() => documentStore.content, debouncedSave)
```

**语义**：
- 仅 `autoSave=true && filePath!==null` 生效。
- 新建未存盘文档不打扰。
- 防抖期间手动 `Cmd+S` → 立即落盘并取消待执行的防抖。
- 保存状态在状态栏显示「保存中…」→「已保存 · 时间」。

### 6.4 未保存修改守护（`guardUnsavedChanges`）

```ts
async function guardUnsavedChanges(): Promise<'saved' | 'discarded' | 'cancelled'> {
  if (!documentStore.dirty) return 'discarded'
  const choice = await ask(t('unsaved.prompt', { name: documentStore.fileName }), {
    kind: 'warning',
    buttons: [t('unsaved.save'), t('unsaved.dontSave'), t('unsaved.cancel')],
    cancelId: 2,
  })
  if (choice === 2) throw new CancelError()
  if (choice === 0) await saveFile()
  return choice === 0 ? 'saved' : 'discarded'
}
```

**挂载点**：`appWindow.onCloseRequested`（取消则阻止关闭）、`newDocument` / `openFile` 开头。

### 6.5 最近文件

```ts
async pushRecent(path: string) {
  const name = basename(path)
  this.recentFiles = [
    { path, name, openedAt: Date.now() },
    ...this.recentFiles.filter(f => f.path !== path),   // 去重置顶
  ].slice(0, 10)
  await persistRecent()
}
```

呈现：侧边栏列表，点击 → `openFile`。持久化 key：`recent-files`。

### 6.6 字数统计（`StatusBar.vue`）

```ts
const stats = computed(() => {
  const text = documentStore.content
  return {
    chars: text.length,
    charsNoSpace: text.replace(/\s/g, '').length,
    words: text.trim() ? text.trim().split(/\s+/).length : 0,
    lines: text.split('\n').length,
  }
})
```

**中英友好**：纯中文用 `charsNoSpace` 更合理；中英混排显示「词数 + 字符数」两个指标。状态栏可点切换主显示指标。

显示：`字数 1,234 · 行 56 · 已保存 14:23`。

---

## 7. 测试策略

**分层自动化测试**（同步滚动等核心功能必须 E2E 覆盖）：

| 层级 | 工具 | 占比 | 覆盖范围 |
|---|---|---|---|
| 单元测试 | Vitest | ~60% | `renderMarkdown`（含 XSS）、`source-line-walker`、`buildScrollMap`、`findBlockAtOrBefore`、`computeRatioWithinBlock`、`stats`、`guardUnsavedChanges`、stores |
| 组件测试 | Vitest + @vue/test-utils + happy-dom | ~25% | 各 `.vue` 组件渲染/交互、`MarkdownEditor` 命令式 API、`MarkdownPreview` 渲染含 `data-source-line` |
| E2E 测试 | Playwright + tauri-driver | ~15% | **同步滚动**、文件 I/O 全流程、布局切换、快捷键、导出、i18n |

### E2E 同步滚动测试（核心，必须全绿）

```bash
# CI 流程
tauri build --debug
tauri-driver &                 # 端口 4444
playwright test                # 连 ws://localhost:4444
```

```ts
test.describe('同步滚动', () => {
  test('编辑器滚动 → 预览跟随', async ({ page }) => {
    await loadFixture(page, 'long-prose.md')
    await scrollToEditorLine(page, 120)
    await expect(previewFirstVisibleBlock).toHaveAttribute(
      'data-source-line', /1(1[0-9]|20)/
    )
  })
  test('预览滚动 → 编辑器跟随', async ({ page }) => { /* 对称 */ })
  test('长段落内部滚动保持块内比例', async ({ page }) => { /* ... */ })
  test('含代码块文档不错位', async ({ page }) => { /* ... */ })
  test('关闭同步滚动后互不影响', async ({ page }) => { /* ... */ })
})
```

**fixtures**：`long-prose.md` / `many-codeblocks.md` / `nested-lists-tables.md`。

**断言策略**：断言语义对应（预览首可见块 `data-source-line` 落在编辑器首可见行邻域），不依赖像素值。

---

## 8. 构建打包与 CI

### 8.1 `tauri.conf.json` 关键配置

```jsonc
{
  "productName": "MiniMD",
  "version": "0.1.0",
  "identifier": "com.minimd.app",
  "build": {
    "frontendDist": "../dist",
    "devUrl": "http://localhost:1420",
    "beforeDevCommand": "npm run dev",
    "beforeBuildCommand": "npm run build"
  },
  "app": {
    "windows": [{
      "title": "MiniMD",
      "width": 1200, "height": 800,
      "minWidth": 720, "minHeight": 480,
      "decorations": false,
      "center": true
    }],
    "security": {
      "csp": "default-src 'self'; style-src 'self' 'unsafe-inline'; script-src 'self' 'unsafe-inline'"
    }
  },
  "plugins": {
    "fs": { "scope": ["**"] },
    "store": {}
  }
}
```

> CSP：marked/Prism 需 `unsafe-inline`，由 DOMPurify 兜底。

### 8.2 构建产物

- **macOS**：`.app`（Intel+ARM universal）+ `.dmg`
- **Windows**：`.msi` + `.exe`（NSIS）
- **Linux**：`.AppImage` + `.deb`

### 8.3 package.json scripts

```jsonc
{
  "dev": "vite",
  "build": "vue-tsc --noEmit && vite build",
  "tauri:dev": "tauri dev",
  "tauri:build": "tauri build",
  "test:unit": "vitest run",
  "test:unit:watch": "vitest",
  "test:component": "vitest run --dir tests/component",
  "test:e2e": "playwright test",
  "test:e2e:debug": "PWDEBUG=1 playwright test"
}
```

### 8.4 CI（GitHub Actions）

```yaml
name: CI
on: [push, pull_request]
jobs:
  lint-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: npm }
      - uses: dtolnay/rust-toolchain@stable
      - run: npm ci
      - run: npm run build
      - run: npm run test:unit
      - run: npm run test:component
  e2e:
    strategy: { matrix: { os: [macos-latest, ubuntu-latest, windows-latest] } }
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npx tauri build --debug
      - run: npm run test:e2e
```

> E2E 三平台成本较高，可先 macOS 单平台跑通再扩。

---

## 9. 风险登记

| 风险 | 等级 | 缓解 |
|---|---|---|
| 同步滚动在某些文档错位 | 高 | E2E 三 fixture 覆盖 + 行号映射方案可解释可调试 |
| macOS 红绿灯按钮位置/全屏重定位 | 中 | 用原生 `setTrafficLightPosition`，不模拟 |
| CM6 + Vue 响应式桥接循环更新 | 中 | 单向 updateListener 出、dispatch 入，`isExternalUpdate` 防回环 |
| Tauri 2 权限/CSP 致 I/O 失败 | 中 | 权限清单已列；先跑通最小 I/O E2E |
| `backdrop-filter` Linux 失效 | 低 | `@supports` 降级纯色 |
| marked 版本升级致 walker 行为变化 | 低 | 锁定版本；walker 单测覆盖 |

---

## 10. 里程碑

每个里程碑都是**可运行、可测试**的增量，遵循 TDD（先写测试）：

| # | 里程碑 | 交付物 | 验收 |
|---|---|---|---|
| M1 | 脚手架 + 窗口骨架 | Tauri 2 + Vue + TS，自定义圆角标题栏 + 红绿灯 | E2E：窗口启动、圆角渲染 |
| M2 | 编辑器 | CM6 集成，`v-model` 双向，工具栏 B/I/H/List/Link/Code | 组件测试 + E2E |
| M3 | 预览管线 | marked + DOMPurify + Prism，实时渲染 | 单元（含 XSS）+ 组件 |
| M4 | **同步滚动** | 行号 walker + 双向滚动控制器 | 单元 + 组件 + E2E 三 fixture 全绿 |
| M5 | 文件 I/O | 打开/保存/另存为/新建 + 未保存守护 + 标题栏 `*` | E2E 全流程 |
| M6 | 布局模式 + 主题 | 三模式切换、深浅色+跟随系统 | E2E |
| M7 | 加分功能 | 自动保存、最近文件侧边栏、字数统计、导出 HTML/PDF | 单元 + E2E |
| M8 | i18n + 打包 | 中英双语、三平台产物 | E2E + 手动验证 |

---

## 附录：需求澄清决策记录

| 项 | 决策 |
|---|---|
| 编辑器引擎 | CodeMirror 6 |
| 布局模式 | 分屏 / 仅预览 / 仅编辑（三种都要） |
| plugin-shell | 移除（YAGNI） |
| 配置存储 | plugin-store |
| 文档/窗口 | 单文档单窗口 |
| GFM 范围 | 标准 GFM |
| 字体 | 系统等宽字体 |
| i18n | 中英双语 |
| 加分功能 | 全加（自动保存/最近文件/字数统计/导出 PDF+HTML） |
| 同步滚动 | A1 行号映射 |
| 窗口装饰 | B1 自定义标题栏 |
| 导出 PDF | P1 系统打印对话框 |
| 同步滚动测试 | 单元 + 组件 + E2E 三层全覆盖（用户坚持必做 E2E） |
