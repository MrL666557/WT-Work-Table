<div align="center">
  <img src="docs/assets/icon.png" width="104" alt="WT 图标" />
  <h1>WT · Work Table</h1>
  <p><strong>把每天要用的工具，收进一张工作台。</strong></p>
  <p>基于 Tauri 2 + Rust 的 Windows 桌面工作台</p>

  <p>
    <img src="https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-2d2d2d?style=flat-square" alt="Platform" />
    <img src="https://img.shields.io/badge/Tauri-2.x-2d2d2d?style=flat-square" alt="Tauri" />
    <img src="https://img.shields.io/badge/Rust-stable-2d2d2d?style=flat-square" alt="Rust" />
    <img src="https://img.shields.io/badge/Version-0.2.0-9c8a6b?style=flat-square" alt="Version" />
  </p>

  <p>
    <a href="#功能"><strong>功能</strong></a> ·
    <a href="#插件开发"><strong>插件开发</strong></a> ·
    <a href="docs/PLUGIN.md"><strong>完整插件文档</strong></a>
  </p>
</div>

---

## 功能

### AI 与自动化

- **AI 工作台**：AI 对话、项目与会话管理、模型切换、工具调用，以及本地文件与 shell 工具。AI 可以调用 WT 统一能力、已授权插件工具和外部 MCP 工具。
- **AI 技能**：支持导入本地 `SKILL.md` 技能目录、ZIP 或单文件 Markdown，按需加载到对话中。
- **内置插件生成器 `wt-plugin-builder`**：程序启动时自动写入技能库。直接对 AI 描述需求，即可生成可运行的插件文件，包括独立窗口、自定义 HTML 与外置 MCP 插件，生成后到插件页授权启用。
- **场景与任务计划**：把启动程序、打开网址、聚焦窗口、窗口布局等操作编排成多步骤场景，一键运行，支持取消、删除与运行历史记录。
- **现场快照**：抓取当前窗口列表、位置与布局保存为快照，支持命名、删除与一键恢复；恢复前弹出确认框，启动时可按设置自动抓取。

### 文档与编辑

- **文档编辑**：支持 Markdown、Word（`.docx`）、Excel（`.xlsx`）、PDF、纯文本。
- **整窗编辑模式**：文档页自动收起左侧图标栏与侧栏，编辑区在标题栏以下全宽全高铺满。
- **Word / Excel 缩放**：缩放条位于底部状态栏右下角，支持 `Ctrl + 滚轮`、`Ctrl + 0`、`Ctrl + +/-`；Word 纸面按自然宽度 × 缩放居中，不随编辑区宽度拉伸。
- **PDF 编辑器**：顶部多选项卡功能区，支持页面渲染、文本与缩放等操作。

### 效率工具

- **小工具**：待办、提醒、笔记、片段、剪贴板历史、工作记录、进制计算器（2 / 8 / 10 / 16 实时互转）、各平台热搜等。
- **侧栏入口**：录屏、下载、存储库、文档编辑四个模块默认不占左侧栏，可在「小工具 → 侧栏入口」中按需添加或移除，选择会持久化保存。
- **截图与录屏**：区域截图、截图选择浮层、贴图悬浮窗、屏幕录制与录制文件管理。
- **下载与存储库**：内置下载能力与下载记录，支持下载安全检测配置；存储库统一浏览与管理本地资料文件。

### 插件与互联

- **插件管理**：新建插件、导入目录 / ZIP、授权并启用、停用、重载、卸载、运行工具、查看日志。
- **插件形态**：内置 JS 插件（Boa 引擎）、声明式原生 UI、独立插件窗口、完全自定义 HTML 窗口、外置 MCP 进程插件。
- **双向 MCP**：
  - **WT 作为 MCP Server**：通过 `127.0.0.1:37921/mcp` 对外提供全部统一能力、已授权插件工具、资源与提示词，支持 Bearer 令牌鉴权；也支持 `wt.exe --mcp-stdio` 供外部 AI 客户端接入。
  - **WT 作为 MCP Client**：支持添加 `stdio` 或 `http` 外部 MCP 服务器，启用后工具自动接入 WT AI。

### 桌面体验

- **软件更新**：位于「设置 → 软件更新」，支持 Gitee / GitHub 双源与自动选择；每天启动后自动检查一次，发现新版本弹窗提示「立即更新 / 暂不更新」；下载校验 SHA-256（可选 Ed25519 签名），确认后由更新助手替换 exe，失败自动回滚，也支持手动回滚。
- **外观皮肤**：`graphite`、`midnight`、`forest`、`amber`、`violet` 深色皮肤与 `daylight` 浅色日光皮肤；主窗口与 Alt+V 快速剪贴板面板跟随皮肤，灵动岛不换肤。
- **灵动岛**：独立内置快捷模块，支持胶囊展开卡片与快捷操作。
- **关于页**：显示开发者信息、GitHub 头像与可拖拽工牌动效。
- **设置**：模型、快捷键、数据目录、窗口皮肤、每日更新检查等。

---

## 插件开发

完整说明见 **[docs/PLUGIN.md](docs/PLUGIN.md)**。插件默认放在 `D:\WT\plugins\<插件id>\`（可用环境变量 `WT_PLUGIN_DIR` 覆盖），每个插件至少包含 `plugin.json`。

### 插件目录

```text
D:\WT\plugins\
└── my-plugin\
    ├── plugin.json      # 插件清单（必需）
    ├── plugin.js        # JS 插件入口（runtime = js）
    └── ui/window.html   # 可选：自定义独立窗口
```

### plugin.json

```json
{
  "id": "my-plugin",
  "name": "我的插件",
  "version": "1.0.0",
  "description": "示例插件",
  "runtime": "js",
  "main": "plugin.js",
  "permissions": ["wt:read"],
  "contributes": {
    "pages": [
      {
        "id": "main",
        "title": "我的插件",
        "ui": [
          { "type": "text", "text": "插件已就绪", "style": "title" },
          { "type": "button", "label": "运行工具", "action": { "tool": "hello", "args": {} } }
        ]
      }
    ],
    "tools": ["hello"]
  }
}
```

### 内置 JS 插件

`runtime` 为 `js` 时，入口文件由 Boa 引擎执行，通过 `wt` 对象与 WT 交互：

```js
wt.log('my-plugin 已加载');

wt.registerTool('hello', '返回问候语', { type: 'object', properties: {} }, function () {
  return { message: 'hello WT' };
});
```

| API | 说明 |
| --- | --- |
| `wt.call(capability, args)` | 调用 WT 统一能力，返回结果 JSON |
| `wt.registerTool(name, desc, schema, handler)` | 注册同步工具 |
| `wt.storage.get(key, default)` / `set(key, value)` | 读写插件私有 KV 存储 |
| `wt.log(...args)` | 写入插件日志 |
| `wt.on(event, handler)` | 订阅事件（预留） |

内置引擎不提供 Node.js、DOM、`require`、`fetch`。

### 声明式 UI 与独立窗口

- `contributes.pages[].ui` 支持 `text`、`markdown`、`input`、`switch`、`button`、`list`、`table`、`card` 等原生组件。
- 插件可以打开独立窗口，窗口尺寸、标题、无边框、透明、置顶等均可配置。
- 需要完全自定义界面时，可提供自定义 HTML，并通过 `window.wt` 桥接调用已授权能力。

### 外置 MCP 进程插件

```json
{
  "id": "my-mcp-plugin",
  "name": "外部 MCP 插件",
  "version": "1.0.0",
  "runtime": "mcp",
  "command": "node",
  "args": ["server.js"],
  "env": {},
  "permissions": ["wt:read"]
}
```

WT 会通过 stdio 启动该进程，并按 MCP 协议发现和调用其工具。

### AI 生成插件

在 AI 工作台直接说「帮我做一个 XX 插件」，内置技能 `wt-plugin-builder` 会调用 `plugins.create` / `plugins.write_file` 生成插件文件，生成后到「插件 · MCP」页点击「授权并启用」即可运行。

---

<div align="center">
  <sub>WT · Work Table · Windows 10 / 11 · v0.2.0</sub>
</div>