# MiniMD 工程记忆

> **用途**：记录工程各进度的最新状态，方便任务中断后重新读取、恢复上下文，确保任务持久正确推进。
>
> **更新规则**：每当完成一个里程碑/重要决策/阶段，更新对应章节。中断后恢复时，先读本文件。

---

## 0. 快速恢复指引（中断后先读这里）

**当前阶段**：设计阶段（brainstorming）。spec 文档已落盘并通过审查自查，**等待用户审查 spec**。

**下一步动作**：
1. ⏳ **等待用户审查** `docs/superpowers/specs/2026-06-23-minimd-design.md`
2. 用户批准后 → 进入 writing-plans，编写实现计划（按里程碑 M1→M8 拆解）
3. 实现阶段遵循 TDD：先写测试，再实现

**关键文件**：
- 需求文档：`docs/requirement.md`
- 本记忆文件：`memory.md`（你正在读）
- 设计 spec（已完成）：`docs/superpowers/specs/2026-06-23-minimd-design.md`

---

## 1. 项目概述

- **项目名**：MiniMD
- **性质**：跨平台（macOS/Windows/Linux）桌面 Markdown 编辑器
- **技术栈**：Tauri 2 + Vue 3 (Composition API) + Vite + Pinia + 原生 CSS
- **核心特点**：分屏实时预览、同步滚动、原生文件系统集成、macOS 范式 UI

---

## 2. 已确认的核心决策（不可推翻，除非用户明确要求）

### 2.1 技术选型
| 决策项 | 选择 | 备注 |
|---|---|---|
| 编辑器引擎 | **CodeMirror 6** | 轻量、易做行号映射和同步滚动 |
| Markdown 解析 | **marked.js**（标准 GFM） | 表格/任务列表/删除线/自动链接 |
| 代码高亮 | **Prism** | |
| XSS 防护 | **DOMPurify**（必加） | 即使本地文件也加 |
| 状态管理 | **Pinia** | 三 store：document/editorPrefs/app |
| 样式 | **原生 CSS 变量** + `data-theme` | 不用预处理器 |
| i18n | **vue-i18n 9**，中英双语 | |
| 字体 | **系统等宽字体** | 不打包 Web 字体 |
| 配置持久化 | **@tauri-apps/plugin-store** | |
| 测试 | Vitest（单元/组件）+ Playwright + tauri-driver（E2E） | |

### 2.2 范围与功能决策
| 决策项 | 选择 |
|---|---|
| 布局模式 | **三种**：分屏 / 仅预览 / 仅编辑 |
| `@tauri-apps/plugin-shell` | **移除**（YAGNI，无功能用到） |
| 文档/窗口 | **单文档单窗口**（不支持多标签） |
| 加分功能 | **全加**：自动保存、最近文件、字数统计、导出 PDF+HTML |
| 自动保存语义 | 仅 `autoSave=true && filePath!==null` 生效；新建未存盘文档不打扰 |
| 导出 PDF 方案 | **P1：走系统打印对话框**（前端 iframe + print()），Rust 0 命令 |
| 未保存守护 | 三选项（保存/不保存/取消），挂载于关闭/新建/打开 |

### 2.3 架构决策
| 决策项 | 选择 | 方案 |
|---|---|---|
| 同步滚动 | **A1 行号映射** | 自定义 marked renderer + 行号游标，给块级元素打 `data-source-line`；双向滚动用"块内进度比例"映射，防回环标志 `isSyncing` |
| 窗口装饰 | **B1 自定义标题栏** | `decorations:false` + 自绘标题栏；macOS 用原生红绿灯（`setTrafficLightPosition`），Win/Linux 右侧自绘 |
| UI 风格 | **macOS 范式** | 窗口圆角 12px、卡片式内嵌布局、圆角侧边栏（承载最近文件）、玻璃拟态限标题栏/工具栏 |

### 2.4 快捷键
| 键 | 功能 |
|---|---|
| Cmd/Ctrl+S | 保存 |
| Cmd/Ctrl+O | 打开 |
| Cmd/Ctrl+N | 新建 |
| Cmd/Ctrl+E | 导出 |
| Cmd/Ctrl+Shift+E | 编辑模式 |
| Cmd/Ctrl+Shift+P | 预览模式 |
| Cmd/Ctrl+\ | 分屏模式 |
| Cmd/Ctrl+B | 折叠/展开侧边栏 |
| Cmd/Ctrl+Shift+L | 切换语言 |
| Cmd/Ctrl+, | 设置 |

---

## 3. 设计方案章节确认进度

| 章节 | 内容 | 状态 |
|---|---|---|
| 第 1 节 | 系统架构与目录结构 | ✅ 用户确认 |
| 第 2 节 | 数据流与状态模型（三 Pinia store、IPC 边界、生命周期、自动保存语义） | ✅ 用户确认 |
| 第 3 节 | 编辑器与预览核心（CM6 封装、marked walker、同步滚动控制器） | ✅ 用户确认（测试策略修正：E2E 必做） |
| 第 4 节 | 布局模式、主题、i18n、工具栏（macOS 范式 + 圆角侧边栏 + 最近文件） | ✅ 用户确认 |
| 第 5 节 | 原生集成（文件 I/O、导出、自动保存、最近文件、字数统计） | ✅ 用户确认 |
| 第 6 节 | 项目搭建、构建打包、CI、风险、里程碑 | ✅ 用户确认 |

---

## 4. 目录结构（设计稿）

```
MiniMD/
├── memory.md                     # 本文件
├── docs/
│   ├── requirement.md            # 原始需求
│   └── superpowers/specs/
│       └── 2026-06-23-minimd-design.md   # 设计 spec
├── src/                          # Vue 前端
│   ├── components/
│   │   ├── TitleBar.vue
│   │   ├── Toolbar.vue
│   │   ├── StatusBar.vue
│   │   ├── editor/
│   │   │   ├── MarkdownEditor.vue
│   │   │   └── scroll-sync.ts
│   │   └── preview/
│   │       ├── MarkdownPreview.vue
│   │       └── source-line-walker.ts
│   ├── stores/
│   │   ├── document.ts
│   │   ├── editor-prefs.ts
│   │   └── app.ts
│   ├── i18n/
│   │   ├── index.ts
│   │   ├── zh.ts
│   │   └── en.ts
│   ├── composables/
│   │   ├── useFileIO.ts
│   │   ├── useExport.ts
│   │   └── useKeyboard.ts
│   ├── lib/
│   │   ├── marked-setup.ts
│   │   └── prism-setup.ts
│   ├── assets/styles/
│   ├── App.vue
│   └── main.ts
├── src-tauri/
│   ├── src/
│   │   ├── main.rs
│   │   └── window.rs
│   ├── tauri.conf.json
│   └── Cargo.toml
├── tests/
│   ├── unit/
│   ├── component/
│   └── e2e/
│       └── fixtures/
│           ├── long-prose.md
│           ├── many-codeblocks.md
│           └── nested-lists-tables.md
└── package.json
```

---

## 5. 里程碑实现进度

> 实现阶段开始后更新此表。遵循 TDD：先写测试，再实现。

| 里程碑 | 内容 | 状态 | 备注 |
|---|---|---|---|
| M0 | 设计 spec 落盘 + 审查 + writing-plans | 🔄 进行中 | spec 已落盘+自查修正，等用户审查后进 writing-plans |
| M1 | 脚手架 + 窗口骨架（圆角标题栏+红绿灯） | ⬜ 未开始 | |
| M2 | 编辑器（CM6 集成 + 工具栏） | ⬜ 未开始 | |
| M3 | 预览管线（marked+DOMPurify+Prism） | ⬜ 未开始 | |
| M4 | **同步滚动**（最硬，E2E 三 fixture 必须全绿） | ⬜ 未开始 | |
| M5 | 文件 I/O（打开/保存/另存为/新建/未保存守护） | ⬜ 未开始 | |
| M6 | 布局模式 + 主题（三模式、深浅色+跟随系统） | ⬜ 未开始 | |
| M7 | 加分功能（自动保存/最近文件/字数统计/导出） | ⬜ 未开始 | |
| M8 | i18n + 三平台打包 | ⬜ 未开始 | |

图例：⬜ 未开始 / 🔄 进行中 / ✅ 完成 / ⚠️ 阻塞

---

## 6. 风险登记（实现阶段持续更新）

| 风险 | 等级 | 缓解 | 当前状态 |
|---|---|---|---|
| 同步滚动在某些文档错位 | 高 | E2E 三 fixture 覆盖 + 行号映射可调试 | 待 M4 验证 |
| macOS 红绿灯按钮位置 | 中 | 用原生 `setTrafficLightPosition` | 待 M1 验证 |
| CM6 + Vue 响应式桥接循环更新 | 中 | 单向 updateListener 出、dispatch 入，`isExternalUpdate` 防回环 | 待 M2 验证 |
| Tauri 2 权限/CSP 致 I/O 失败 | 中 | 权限清单已列（见 spec）；先跑通最小 I/O E2E | 待 M5 验证 |
| `backdrop-filter` Linux 玻璃拟态失效 | 低 | `@supports` 检测降级纯色 | 待 M6 验证 |

---

## 7. 技术决策日志（重大变更记录于此）

- **2026-06-23**：需求澄清完成，所有分叉点定案（详见第 2 节）。加分功能由用户要求"全加"，范围扩大。
- **2026-06-23**：同步滚动测试策略从"手动验证"修正为"单元+组件+E2E 三层全覆盖"（用户坚持）。
- **2026-06-23**：UI 风格确定为 macOS 范式（圆角侧边栏），新增"最近文件侧边栏"承载加分功能。

---

## 8. 变更日志（本文件修改记录）

- **2026-06-23**：创建本文件。记录需求分析 + brainstorming 设计阶段全部已确认决策（第 1-6 节）。
