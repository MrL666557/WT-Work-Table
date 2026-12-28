# WT（Work Table 工作台）

基于 Tauri 2 + Rust 的 Windows 桌面工作台，前端使用原生 HTML / CSS / JavaScript，通过 Vite 构建。

## 功能

- **工作台首页**：常用入口与全局快捷操作。
- **AI 工作台**：AI 对话、项目 / 会话管理、工具调用、内置 AI 技能（`SKILL.md`）、文件与工作台操作。
- **场景与任务计划**：把打开程序、打开网址、聚焦窗口、窗口布局等步骤编排成场景，一键运行并记录历史。
- **现场快照**：抓取当前窗口布局保存为快照，之后一键恢复。
- **文档编辑**：Markdown、Word、Excel、PDF、文本整窗编辑，支持缩放、大纲与查找替换。
- **小工具**：待办、提醒、笔记、片段、剪贴板历史、工作记录、进制计算器、各平台热搜等；录屏、下载、存储库、文档编辑可按需从「小工具 → 侧栏入口」添加到左侧栏。
- **截图与录屏**：区域截图、贴图悬浮窗、屏幕录制。
- **下载与存储库**：内置下载管理与下载记录，统一浏览本地资料文件。
- **插件 · MCP**：插件管理、双向 MCP（WT 作为 MCP Server，也可接入外部 MCP 进程）。
- **灵动岛**：独立的内置快捷模块，支持消息提示与快捷操作。
- **设置与更新**：模型与快捷键配置、窗口皮肤（graphite / midnight / forest / amber / violet / daylight）、软件更新（Gitee / GitHub 双源、每日自动检查、手动确认安装、回滚）。
- **关于页**：开发者 / 项目信息与可拖拽工牌动效。

## 插件开发

完整文档见 [docs/PLUGIN.md](docs/PLUGIN.md)。插件默认放在 `D:\WT\plugins\<插件id>\`（可用环境变量 `WT_PLUGIN_DIR` 覆盖），每个插件至少包含 `plugin.json`。

### 插件清单

```json
{
  "id": "my-plugin",
  "name": "我的插件",
  "version": "1.0.0",
  "runtime": "js",
  "main": "plugin.js",
  "permissions": ["wt:read"],
  "contributes": {
    "pages": [
      { "id": "main", "title": "我的插件", "ui": [
        { "type": "text", "text": "插件已就绪", "style": "title" }
      ] }
    ],
    "tools": ["hello"]
  }
}
```

### 内置 JS 插件

`runtime` 为 `js` 时，入口文件由 Boa 引擎执行，通过 `wt` 对象与 WT 交互：

```js
wt.registerTool('hello', '返回问候语', { type: 'object', properties: {} }, function () {
  return { message: 'hello WT' };
});
```

常用 API：`wt.call(capability, args)` 调用 WT 能力、`wt.registerTool(...)` 注册工具、`wt.storage.get/set` 读写插件私有数据、`wt.log(...)` 输出日志。

### 声明式 UI 与独立窗口

- 通过 `contributes.pages` 的 `ui` 数组声明页面，支持文本、按钮、输入框、列表等原生组件。
- 插件可打开独立窗口，窗口尺寸、标题与页面组件均可在清单中配置；也支持自定义 HTML 页面并通过 `window.wt` 桥接调用 WT 能力。

### 外置 MCP 进程插件

`runtime` 设为 `mcp`，在 `plugin.json` 中配置 `command`、`args`、`env` 启动外部进程，WT 通过 MCP 协议发现并调用其工具，适合接入任意语言编写的 MCP Server。

### 权限与 AI 生成

- 插件能力受 `permissions` 约束，首次启用前需用户授权；敏感操作执行前会弹出确认框。
- 内置 AI 技能 `wt-plugin-builder`：在 AI 工作台直接描述需求，即可生成插件文件并加载运行。