<div align="center">
  <img src="assets/icon.png" width="76" alt="WT 图标" />
  <h1>WT 插件开发文档</h1>
  <p><strong>用 JS、声明式 UI 或任意 MCP 进程扩展 WT 工作台。</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Runtime-JS%20%7C%20MCP-2d2d2d?style=flat-square" alt="Runtime" />
    <img src="https://img.shields.io/badge/UI-Declarative%20%7C%20HTML-2d2d2d?style=flat-square" alt="UI" />
    <img src="https://img.shields.io/badge/Window-Standalone-9c8a6b?style=flat-square" alt="Window" />
  </p>

  <p>
    <a href="../README.md"><strong>返回项目 README</strong></a> ·
    <a href="#1-插件目录"><strong>插件目录</strong></a> ·
    <a href="#6-声明式原生-ui"><strong>声明式 UI</strong></a> ·
    <a href="#10-独立窗口与高度自定义"><strong>独立窗口</strong></a> ·
    <a href="#11-内置-ai-技能插件生成器"><strong>AI 生成</strong></a>
  </p>
</div>

---

> **文档范围**：本文件只讲 WT 插件系统；WT 的功能与整体介绍见仓库根目录 [README.md](../README.md)。

## 目录

| 入门 | 进阶 |
| :--- | :--- |
| [1. 插件目录](#1-插件目录) | [6. 声明式原生 UI](#6-声明式原生-ui) |
| [2. 快速开始](#2-快速开始) | [7. 外置 MCP 进程插件](#7-外置-mcp-进程插件runtime-mcp) |
| [3. plugin.json 清单](#3-pluginjson-清单) | [8. 导入与分发](#8-导入与分发) |
| [4. 内置 JS 插件](#4-内置-js-插件runtime-js) | [9. 调试与排查](#9-调试与排查) |
| [5. 权限模型](#5-权限模型) | [10. 独立窗口与高度自定义](#10-独立窗口与高度自定义) |
|  | [11. 内置 AI 技能：插件生成器](#11-内置-ai-技能插件生成器) |

---

## 1. 插件目录

| 项目 | 路径 |
| --- | --- |
| 默认目录 | `D:\WT\plugins`（非 C 盘） |
| 覆盖方式 | 环境变量 `WT_PLUGIN_DIR` |
| 兜底目录 | `%APPDATA%\WT\plugins` |

每个插件是插件目录下的一个子文件夹，至少包含 `plugin.json`：

```text
D:\WT\plugins\
└── todo-helper\
    ├── plugin.json      # 插件清单（必需）
    └── plugin.js        # JS 插件入口（runtime = js）
```

## 2. 快速开始

1. 打开 WT → 左侧图标栏 **插件 · MCP** → **插件**。
2. 输入名称点 **新建插件**，系统在插件目录生成 `plugin.json` 和 `plugin.js` 模板。
3. 编辑 `plugin.js`，也可以把准备好的插件文件夹 / ZIP 点 **导入目录**、**导入 ZIP** 导入。
4. 回到插件页点 **授权并启用** → **重载**。
5. 在插件详情里点工具旁的 **运行**，或打开页面组件测试；日志显示在详情底部。

## 3. plugin.json 清单

```json
{
  "id": "todo-helper",
  "name": "待办助手",
  "version": "1.0.0",
  "description": "统计并新增待办",
  "author": "Mrliu",
  "runtime": "js",
  "main": "plugin.js",
  "command": "",
  "args": [],
  "env": {},
  "permissions": ["wt:read", "wt:write"],
  "contributes": {
    "pages": [
      {
        "id": "main",
        "title": "待办助手",
        "icon": "tools",
        "ui": [
          { "type": "text", "text": "待办助手已就绪", "style": "title" },
          { "type": "button", "label": "刷新", "action": { "tool": "refresh", "args": {} } }
        ]
      }
    ],
    "tools": ["refresh", "add_todo"],
    "events": []
  }
}
```

### 字段说明

| 字段 | 说明 |
| --- | --- |
| `id` | 唯一标识，只使用小写字母、数字、连字符；也是插件目录名 |
| `name` / `version` / `description` / `author` | 展示信息 |
| `runtime` | `js`（内置 Boa 引擎）或 `mcp`（外置 MCP 进程） |
| `main` | JS 插件入口文件，默认 `plugin.js` |
| `command` / `args` / `env` | `runtime: "mcp"` 时的外部进程启动配置 |
| `permissions` | 声明需要调用的 WT 能力权限，见第 5 节 |
| `contributes.pages` | 声明式原生 UI 页面 |
| `contributes.tools` | 声明工具名列表（实际注册以 `wt.registerTool` 或外部 MCP `tools/list` 为准） |
| `contributes.events` | 预留事件列表 |

## 4. 内置 JS 插件（runtime: "js"）

`plugin.js` 由 Boa JS 引擎执行，没有 Node.js / DOM / `require`，用 `wt` 对象与 WT 交互。

### 4.1 全局 API

| API | 说明 |
| --- | --- |
| `wt.call(capability, args)` | 调用 WT 统一能力，返回结果 JSON；无权限或执行出错会抛异常 |
| `wt.registerTool(name, desc, schema, handler)` | 注册同步工具，`handler(args)` 返回可 JSON 序列化的值 |
| `wt.log(...args)` | 写入插件日志（插件详情底部可查看） |
| `wt.storage.get(key, default)` | 读取插件私有 KV 存储（按插件 id 隔离） |
| `wt.storage.set(key, value)` | 写入插件私有 KV 存储，值会被 JSON 序列化 |
| `wt.on(event, handler)` | 订阅事件（预留） |
| `console.log / info / warn / error / debug` | 写入插件日志（等同于 `wt.log`） |

### 4.2 示例 plugin.js

```js
wt.log('待办助手已加载');

wt.registerTool('refresh', '返回当前待办数量', { type: 'object', properties: {} }, function () {
  var data = wt.call('todos.list', {});
  var todos = (data && data.todos) || [];
  return { todoCount: todos.length };
});

wt.registerTool('add_todo', '新增一条待办', {
  type: 'object',
  properties: { text: { type: 'string', description: '待办内容' } },
  required: ['text']
}, function (args) {
  return wt.call('todos.add', { text: args.text || '' });
});
```

> [!NOTE]
> - 工具处理函数是同步的，返回对象 / 数组 / 字符串 / 数字即可，不要返回函数或 DOM 对象。
> - 访问 `wt.storage`、`wt.call` 可能抛异常，用 `try/catch` 包住并 `wt.log` 记录。
> - 支持 `console.log` 等控制台方法，输出会进入插件日志；但仍不提供 `fetch`、`require`、`import` 与 Node API。

## 5. 权限模型

权限字符串格式为 `wt:<permission>` 或 `wt:<capability id>`：

| 权限 | 允许的操作 |
| --- | --- |
| `wt:read` | 只读能力（`todos.list`、`snapshots.list`、`windows.list` 等） |
| `wt:write` | 写入类能力（`todos.add`、`notes.add`、`app.open_page` 等） |
| `wt:system` | 系统级操作（恢复现场等；执行时仍会弹确认框） |
| `wt:destructive` | 删除类操作（执行时仍会弹确认框） |
| `wt:credential` | 读取 / 写入凭据类（执行时仍会弹确认框） |
| `wt:all` 或 `*` | 授予全部能力（慎用） |
| `wt:todos.add` 等 | 只授予某个具体能力 |

> [!WARNING]
> - 插件在「授权并启用」前不会运行；清单声明的权限全部被用户确认后才算授权。
> - 即使插件已获 `wt:destructive` / `wt:system` / `wt:credential`，系统级、删除类、凭据类能力在执行前仍会再弹原生确认框。
> - 插件调用能力时，会在插件日志中记录拒绝原因，便于排查。

### 可调用的 WT 能力

能力 ID 与 WT AI、MCP 工具共用同一套注册表（`src/backend/capabilities.rs`）。常用能力：

| 分组 | 能力示例 |
| --- | --- |
| 应用 | `app.status`、`app.open_page`、`app.toast` |
| 设置 | `settings.get`、`settings.update` |
| 场景 | `scenarios.list`、`scenarios.create`、`scenarios.run`、`scenarios.cancel`、`scenarios.delete` |
| 快照 | `snapshots.list`、`snapshots.latest`、`snapshots.capture`、`snapshots.restore`、`snapshots.delete` |
| 小工具 | `todos.*`、`reminders.*`、`notes.*`、`snippets.*`、`clipboard.*`、`worklog.*` |
| 凭据 | `credentials.list`、`credentials.add`、`credentials.delete` |
| 窗口 | `windows.list`、`windows.focus`、`windows.minimize`、`windows.close` |
| 工具函数 | `tools.base64`、`tools.timestamp`、`tools.uuid`、`tools.json_format` |
| 插件 | `plugins.list`、`plugins.reload`、`plugins.call`、`plugins.enable`、`plugins.disable` |
| MCP | `mcp.status` |
| 更新 | `updates.status`、`updates.check` |
| 系统 | `system.open_data_dir` |

> [!TIP]
> 完整列表与参数字段以插件页工具列表 / MCP `tools/list` 返回的 schema 为准；新增能力在 `capabilities.rs` 注册后，AI、插件、MCP 会同时获得。

## 6. 声明式原生 UI

`contributes.pages[].ui` 是组件数组，由 WT 原生前端渲染：

| `type` | 字段 | 说明 |
| --- | --- | --- |
| `text` | `text`、`style`（可为 `title`） | 普通文本 / 标题 |
| `markdown` | `text` | 按等宽预格式文本展示 |
| `input` | `key`/`name`、`label`、`placeholder`、`value` | 输入框，运行工具 / 按钮时按 `key` 收集进参数 |
| `switch` | `key`/`name`、`label`、`checked` | 开关，值以布尔值收集进参数 |
| `button` | `label`、`action: { tool, args }` | 点击调用插件工具 |
| `list` | `items`（字符串数组或 `{text/title}` 数组） | 列表 |
| `table` | `columns`、`rows` | 简单表格 |
| `card` | `title`、`text`/`content` | 小卡片 |

选中按钮执行时，页面内 `input` / `switch` 的值会合并进 `action.args` 一起传给插件工具。

## 7. 外置 MCP 进程插件（runtime: "mcp"）

除了内置 JS，也可以把任意标准 MCP Server 作为 WT 插件：

```json
{
  "id": "my-mcp-plugin",
  "name": "我的 MCP 插件",
  "version": "1.0.0",
  "description": "外置 MCP 进程插件",
  "runtime": "mcp",
  "command": "node",
  "args": ["server.js"],
  "env": { "MY_KEY": "value" },
  "permissions": [],
  "contributes": { "pages": [], "tools": [], "events": [] }
}
```

- WT 通过 stdio 启动 `command`，发送 MCP `initialize`、`tools/list`、`tools/call`。
- 插件提供的工具会自动出现在：
  - 插件详情页的工具列表（可点 **运行**）；
  - WT AI 的工具列表（工具名 `plugin__<插件id>__<工具名>`）；
  - WT MCP Server 的 `tools/list`。
- 外置 MCP 进程插件同样受授权 / 启用开关控制，日志记录在插件详情页。

## 8. 导入与分发

| 方式 | 说明 |
| --- | --- |
| **导入目录** | 选择包含 `plugin.json` 的文件夹，WT 会复制到插件目录 |
| **导入 ZIP** | ZIP 根目录直接放 `plugin.json`，或只带一层子目录都可以 |
| **分发** | 把整个插件文件夹压缩为 ZIP 发给用户，用户在插件页点「导入 ZIP」即可 |

## 9. 调试与排查

- 插件详情页底部 **日志** 查看 `wt.log`、加载错误、能力拒绝记录。
- 修改 `plugin.js` / `plugin.json` 后点 **重载** 重新加载。

| 现象 | 排查 |
| --- | --- |
| 未授权 | 详情显示「未授权」，点 **授权并启用** |
| 工具为空 | 确认 `plugin.js` 里调用了 `wt.registerTool`，并检查 `main` 文件名是否一致 |
| `wt.call` 报无权限 | 在 `permissions` 里加入对应 `wt:read` / `wt:write` / 具体能力名并重新授权 |
| JS 报错 | 查看日志中的错误信息；内置引擎不支持 Node / DOM API |

## 10. 独立窗口与高度自定义

插件可以在自己的独立窗口中运行，而不只是嵌在主界面。在 `plugin.json` 的 `contributes.window` 配置：

```json
"window": {
  "enabled": true,
  "title": "番茄钟",
  "width": 420,
  "height": 520,
  "minWidth": 360,
  "minHeight": 420,
  "resizable": true,
  "maximizable": false,
  "decorations": true,
  "transparent": false,
  "alwaysOnTop": true,
  "center": true,
  "fullscreen": false,
  "theme": "dark",
  "background": "#101216",
  "css": "",
  "page": "main",
  "entry": ""
}
```

| 配置 | 说明 |
| --- | --- |
| 窗口行为 | 在插件详情页点击 **独立窗口** 打开；同一插件只保留一个窗口，重复点击会聚焦已有窗口；默认居中且不可重复实例化 |
| `alwaysOnTop` / `decorations` / `transparent` | 配置置顶、无边框与透明窗口 |
| 尺寸限制 | 通过 `width`、`height`、`minWidth`、`minHeight` 等控制窗口尺寸 |
| `css` | 追加到声明式窗口的样式字符串，可自定义声明式组件的配色、间距等 |
| `theme` | `dark`（默认）或 `light` |
| `background` | 纯色背景；`transparent: true` 时窗口透明 |
| `entry` | 自定义 HTML 文件相对路径（如 `ui/window.html`）。填写后窗口直接渲染该 HTML，**完全由插件控制外观与交互**，优先级高于声明式 UI；HTML 应自包含（内联 CSS/JS，不依赖相对路径资源） |
| 无边框拖拽 | `decorations: false` 时，自定义 HTML 可通过 `wt.startDrag()` 实现标题栏拖拽 |

### 自定义 HTML 中的 `window.wt` 桥接

自定义 HTML 运行在沙箱 iframe 中，宿主会注入 `window.wt`（所有方法返回 Promise）：

| API | 说明 |
| --- | --- |
| `await wt.call(capability, args)` | 调用 WT 统一能力（如 `wt.call('todos.list', {})`），需要清单声明对应权限 |
| `await wt.tool(name, args)` | 调用本插件 `plugin.js` 注册的工具 |
| `await wt.storage.get(key, default)` | 读取插件私有存储 |
| `await wt.storage.set(key, value)` | 写入插件私有存储 |
| `wt.log(...args)` | 写入插件日志 |
| `wt.close()` | 关闭当前插件窗口 |
| `wt.resize(w, h)` | 调整窗口尺寸（逻辑像素） |
| `wt.setTitle(title)` | 修改窗口标题 |
| `wt.startDrag()` | 开始拖动窗口（配合无边框窗口使用） |

自定义窗口示例：

```html
<!DOCTYPE html>
<html>
<head><meta charset="utf-8" /><style>body{background:#101216;color:#e8edf2;display:grid;place-items:center;height:100vh;margin:0}</style></head>
<body>
  <button id="btn">新增一条待办</button>
  <script>
    document.getElementById('btn').onclick = async function () {
      try {
        const r = await wt.call('todos.add', { text: '来自独立窗口的待办' });
        wt.log('新增成功', r);
      } catch (e) { wt.log('失败', e.message); }
    };
  </script>
</body>
</html>
```

## 11. 内置 AI 技能：插件生成器

WT 内置了 `wt-plugin-builder` 技能（首次启动自动写入技能库，可在 AI 技能页启停）。当用户对 WT AI 说「做一个插件 / 生成一个带独立窗口的小工具」时，AI 会自动加载并执行：

1. 设计插件 `id`、功能与窗口形态；
2. 调用 `wt_plugins_create`（能力 `plugins.create`）一次性写入 `plugin.json`、`plugin.js`，以及可选的自定义窗口 HTML；
3. 如后续需要微调，调用 `wt_plugins_write_file` / `wt_plugins_read_file`；
4. 提示用户到 **插件 · MCP** → 插件页点击 **授权并启用**，再点 **独立窗口** 或运行工具。

### AI 可用能力

| 能力 | AI 工具名 | 说明 |
| --- | --- | --- |
| `plugins.create` | `wt_plugins_create` | 写入完整插件（`id`、`files` 映射、`overwrite`）；写入后必须由用户授权，不会自动运行 |
| `plugins.write_file` | `wt_plugins_write_file` | 修改插件目录内单个文件（限制 1MB，路径禁止 `..`） |
| `plugins.read_file` | `wt_plugins_read_file` | 读取插件目录内文本文件 |
| `plugins.open_window` | `wt_plugins_open_window` | 打开插件独立窗口 |

> [!CAUTION]
> - 文件只能写入 `D:\WT\plugins\<id>\` 内，路径校验拒绝绝对路径、盘符和 `..`。
> - 写入 / 覆盖后插件恢复为「未授权」状态，必须由用户在插件页确认权限。
> - 技能只应申请完成功能所需的权限（优先 `wt:read`、`wt:write` 或具体能力），避免默认 `wt:all`。

---

<div align="center">
  <sub>WT · 插件开发文档 · <a href="../README.md">返回 README</a></sub>
</div>