# WT（Work Table 工作台）

WT 是一款基于 **Tauri 2 + Rust** 的 Windows 桌面工作台，前端使用原生 HTML / CSS / JavaScript 并通过 Vite 构建。它把 AI 对话、场景任务、窗口快照、文档编辑、小工具、截图录屏、下载、存储库、插件系统、双向 MCP 与在线更新整合到一个窗口里。

- 运行平台：Windows 10 / 11 x64（依赖 WebView2）
- 前端目录：`src/`
- 后端目录：`src/backend/`
- 插件开发文档：[docs/PLUGIN.md](docs/PLUGIN.md)

## 功能

### 工作台与 AI

- 首页总览与快捷入口，顶部可切换模型、管理项目与会话。
- **AI 工作台**：支持对话、项目 / 会话管理、模型配置与工具调用。AI 可以调用 WT 统一能力、已授权插件工具、外部 MCP 工具，以及本地文件与 shell 工具。
- **AI 技能**：支持导入本地 `SKILL.md` 技能目录、ZIP 或单文件 Markdown，按需加载到对话中。
- **内置插件生成器技能 `wt-plugin-builder`**：程序启动时自动写入技能库。用户直接对 AI 描述需求，即可生成可运行的插件文件（含独立窗口、自定义 HTML、外置 MCP 插件），生成后引导用户到插件页授权启用。
- 本地文件与 shell 工具由后端统一做沙箱边界与审批控制；系统级、删除类、凭据类操作执行前会弹出确认框。

### 场景任务与现场快照

- **场景与任务计划**：把启动程序、打开网址、聚焦窗口、窗口布局等操作编排成多步骤场景，支持一键运行、取消、删除与运行历史记录。
- **现场快照**：抓取当前窗口列表、位置与布局保存为快照，支持命名、删除与一键恢复；恢复前会弹确认框，启动时可按设置自动抓取快照。

### 小工具与侧栏入口

- 内置待办、提醒、笔记、片段、剪贴板历史、工作记录、进制计算器（2 / 8 / 10 / 16 实时互转）、各平台热搜等小工具。
- 录屏、下载、存储库、文档编辑四个模块默认不占左侧栏，可在「小工具 → 侧栏入口」中按需添加或移除，选择会持久化保存。

### 文档编辑

- 支持 Markdown、Word（`.docx`）、Excel（`.xlsx`）、PDF、纯文本整窗编辑。
- 文档页自动收起左侧图标栏与侧栏，编辑区在标题栏以下全宽全高铺满。
- Word / Excel 缩放条位于底部状态栏右下角，支持 `Ctrl + 滚轮`、`Ctrl + 0`、`Ctrl + +/-`；Word 纸面按自然宽度 × 缩放居中，不随编辑区宽度拉伸。
- PDF 编辑器提供顶部多选项卡功能区、页面渲染、文本与缩放等操作。

### 截图与录屏

- 区域截图、截图选择浮层、贴图悬浮窗。
- 屏幕录制与录制文件管理。

### 下载与存储库

- 内置下载能力与下载记录，支持下载安全检测配置。
- 存储库统一浏览与管理本地资料文件。

### 插件与 MCP

- **插件管理**：新建插件、导入目录 / ZIP、授权并启用、停用、重载、卸载、运行工具、查看日志。
- **插件形态**：内置 JS 插件（Boa 引擎）、声明式原生 UI、独立插件窗口、完全自定义 HTML 窗口（`window.wt` 桥接）、外置 MCP 进程插件。
- **双向 MCP**：
  - WT 作为 MCP Server：通过 `127.0.0.1:37921/mcp` 对外提供全部统一能力、已授权插件工具、资源与提示词，支持 Bearer 令牌鉴权，也支持 `wt.exe --mcp-stdio` 供外部 AI 客户端接入。
  - WT 作为 MCP Client：支持添加 `stdio`（命令 / 参数 / 环境变量）或 `http`（URL / 可选令牌）外部 MCP 服务器，启用后工具自动接入 WT AI。

### 设置、更新与外观

- **软件更新**：位于「设置 → 软件更新」，支持 Gitee / GitHub 双源以及自动选择；每天启动后自动检查一次，发现新版本弹窗提示「立即更新 / 暂不更新」；下载校验 SHA-256（可选 Ed25519 签名），确认后由更新助手替换 exe，失败自动回滚，也支持手动回滚。
- **外观皮肤**：支持 `graphite`、`midnight`、`forest`、`amber`、`violet` 深色皮肤与 `daylight` 浅色日光皮肤；主窗口与 Alt+V 快速剪贴板面板跟随皮肤，灵动岛不换肤。
- **关于页**：显示开发者信息、GitHub 头像与可拖拽工牌动效。
- **灵动岛**：独立内置快捷模块（`crates/wt-island`），支持胶囊展开卡片与快捷操作。
- 设置项覆盖模型、快捷键、数据目录、窗口皮肤、每日更新检查等。

## 开发与构建

### 环境要求

- Windows 10 / 11 x64
- WebView2 Runtime（Windows 11 通常自带）
- Rust 稳定版工具链（`cargo` / `rustc`）
- Node.js 18+ 与 npm
- Tauri CLI（已在 `package.json` 的 devDependencies 中，版本 2.13.1）

### 常用命令

```powershell
cd D:\code\Tauri\tool

npm install              # 安装前端依赖
npm run dev              # 开发模式：Tauri + Vite（http://127.0.0.1:1460）
npm run vite:build       # 仅构建前端到 dist/
cargo check              # 快速检查 Rust 编译
cargo build --release    # 仅构建 target\release\wt.exe
npm run build            # tauri build：构建 exe 并生成 NSIS 安装包
```

### 构建配置

- **前端构建**：`vite.config.js` 以 `src/` 为根目录，入口包含 `main`、`quick`、`shot`、`pin`、`pluginWin` 五个页面，输出到 `dist/`，`base` 为 `./`，开发服务器固定端口 `1460`。
- **Tauri 配置**：`Tauri.toml` 中 `product-name = "WT"`、`identifier = "com.mrl.mltool"`、`before-dev-command = "npm run vite -- --host 127.0.0.1"`、`before-build-command = "npm run vite:build"`、`frontend-dist = "dist"`。
- **安装包打包**：`Tauri.toml` 的 `[bundle]` 已启用 `nsis` 目标，支持中文与英文安装界面、`install-mode = "both"`，图标来自 `icons/`。
- **Rust 配置**：`Cargo.toml` 定义主程序 `wt` 与 workspace 成员 `crates/wt-api`、`crates/wt-core`、`crates/wt-mcp`、`crates/wt-win`、`crates/wt-island`；release 配置开启 `lto = true`、`codegen-units = 1`、`strip = "symbols"`。
- **权限清单**：`capabilities/default.json` 配置主窗口、快速剪贴板、截图浮层、贴图窗口、插件独立窗口的 Tauri 权限。

### 发布脚本

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\release.ps1 -Version 0.2.0 -Notes "更新说明"
```

脚本流程：

1. 同步更新 `Cargo.toml`、`Tauri.toml` 与 `package.json` 的版本号；
2. 执行 `npm run build`（`tauri build`，自动构建前端、Rust exe 与 NSIS 安装包）；
3. 在 `release\` 下生成 `WT-v0.2.0-windows-x64-setup.exe` 安装包；
4. 同时生成 `wt-v0.2.0-windows-x64.zip`（根目录包含 `wt.exe`，供自动更新替换程序使用）；
5. 计算 SHA-256 并生成 `release\update.json`。

发布时把安装包与 zip 上传到对应仓库 Release，并把 `update.json` 提交到仓库根目录即可。

### 数据与配置目录

WT 尽量把数据放在非系统盘（默认 `D:\WT`）：

| 位置 | 内容 |
| --- | --- |
| `%APPDATA%\com.mrl.mltool\` | 应用配置：`settings.json`、`scenarios.json`、`snapshots.json`、`runs.json`、`credentials.json`、`mcp-server.json`、`mcp-clients.json`、`update-config.json`、`storage-location.txt` 等 |
| `D:\WT\data\` | 大数据目录根（可用 `WT_DATA_DIR` 或 `storage-location.txt` 修改） |
| `D:\WT\data\app\` | 内部数据：技能库、浏览器配置、截图、AI 文件、文档缓存、备份等 |
| `D:\WT\plugins\` | 插件目录（可用 `WT_PLUGIN_DIR` 覆盖） |
| `D:\WT\updates\` | 更新包、备份与更新日志（可用 `WT_UPDATE_DIR` 覆盖） |
| `D:\WT\data\WT下载 / WT录屏 / WT截图` | 用户产出文件目录 |

常用环境变量：`WT_DATA_DIR`、`WT_PLUGIN_DIR`、`WT_UPDATE_DIR`、`WT_MCP_PORT`、`WT_MCP_TOKEN`、`WT_VIRUSTOTAL_KEY`。

## 架构说明

### 整体分层

```text
WebView2 前端（src/）
  主窗口 index.html / main.js，以及 quick / shot / pin / plugin-window 多入口
        │  Tauri invoke / event / dialog / fs 等 API
        ▼
Rust 后端（src/main.rs + src/backend/）
  窗口与托盘、全局快捷键、后台调度、业务模块
        │
        ├── 统一能力层 capabilities.rs ── 注册/鉴权/确认框/执行/审计
        │        ├── WT AI 工具（wt_<能力>）
        │        ├── 插件工具（plugin__<id>__<tool>）
        │        └── MCP Server 工具（wt_<能力>）
        │
        ├── plugin.rs ── 插件清单/授权/Boa JS 运行时/声明式页面/独立窗口/MCP 插件
        ├── mcp.rs ── WT MCP Server + 外部 MCP Client + AI 工具接入
        ├── updater.rs ── 双源检查/下载校验/自替换助手/备份回滚
        └── 其他业务模块（文档、下载、截图、录屏、小工具、场景、快照等）
        │
        ▼
原生 crates：wt-api（能力协议）、wt-mcp（JSON-RPC 协议）、wt-island（灵动岛）、wt-core / wt-win（渲染与平台）
```

### 前端结构

- `src/index.html`、`src/main.js`、`src/styles.css`、`src/theme.css`：主窗口骨架、交互逻辑、样式与皮肤变量。
- `src/quick.*`：Alt+V 快速剪贴板面板。
- `src/shot.*`、`src/pin.*`：截图选择浮层与贴图悬浮窗。
- `src/plugin-window.*`：插件独立窗口容器，支持声明式原生 UI 与自定义 HTML 的 `window.wt` 桥接。
- `src/docs.js`、`word.js`、`sheet.js`、`pdf.js`、`pdf-ribbon.js`、`pdf-tools.js`、`pdf.css`、`convert-dialog.js`、`new-doc-dialog.js`：各类文档编辑器与对话框。
- `src/img/`：图标、Logo 与开发者头像等静态资源（通过 Vite 静态导入打包）。

### 后端模块

| 模块 | 职责 |
| --- | --- |
| `capabilities.rs` | 统一能力注册表与执行，权限分级，系统级 / 删除 / 凭据操作确认框与审计 |
| `plugin.rs` | 插件加载、授权、Boa JS 运行时、声明式页面、独立窗口、外部 MCP 进程插件 |
| `mcp.rs` | WT MCP Server、外部 MCP Client、AI 工具接入 |
| `updater.rs` | 更新配置、双源检查、下载与校验、自替换助手、备份与回滚 |
| `skills.rs` | AI 技能库导入、内置技能同步、`load_skill` |
| `ai.rs` / `agent.rs` | AI 对话、工具调用、本地文件与 shell 工具审批 |
| `store.rs` | 数据目录解析、设置 / 场景 / 快照读写 |
| `tools.rs` | 待办、提醒、笔记、片段、剪贴板、工作记录 |
| `snapshot.rs` / `engine.rs` / `win.rs` / `hotkeys.rs` / `window_state.rs` | 窗口快照、场景引擎、窗口控制、快捷键与窗口状态 |
| `docs.rs` / `markdown.rs` / `word.rs` / `sheet.rs` / `pdf/` | 文档读写与转换 |
| `recorder.rs` / `screenrec.rs` / `shot.rs` | 录屏与截图 |
| `downloads.rs` / `downloads_security.rs` / `library.rs` / `browser.rs` | 下载、安全检测、存储库与内嵌浏览器 |
| `island.rs` / `tray.rs` / `scheduler.rs` / `projects.rs` / `personalization.rs` / `crypto.rs` | 灵动岛宿主、托盘、调度、项目、个性化与加密 |

### 原生 crates

| crate | 职责 |
| --- | --- |
| `crates/wt-api` | 统一能力协议：`CommandSpec`、权限常量、工具名转换 |
| `crates/wt-mcp` | MCP JSON-RPC 协议层、HTTP Server、stdio 桥接 |
| `crates/wt-island` | 灵动岛：D2D / DComp 胶囊、展开卡片、拖拽交互 |
| `crates/wt-core` | 纯逻辑层：几何、弹簧与动效预设 |
| `crates/wt-win` | Windows 平台与渲染层：D3D11 / Direct2D / DirectComposition、SDF 着色器、双窗输入 |

### 统一能力层

`capabilities.rs` 把工作台功能注册为统一能力，供 WT AI、插件、MCP Server 三端共用：

- 能力 ID 形如 `todos.add`、`snapshots.capture`、`plugins.create`；对 AI / MCP 暴露为 `wt_todos_add` 形式。
- 权限分五级：`read` / `write` / `system` / `destructive` / `credential`。
- 安全操作直接执行；`system`、`destructive`、`credential` 操作执行前弹原生确认框。
- 已覆盖应用、设置、场景、快照、待办、提醒、笔记、片段、剪贴板、工作记录、凭据、窗口、工具、插件、MCP、更新、系统等分组。
- 新增能力只需在 `list_specs()` 注册并在 `execute()` 实现分支，AI、插件、MCP 会同时获得该能力。

### 插件系统架构

- 插件目录默认 `D:\WT\plugins\<id>\`，清单为 `plugin.json`。
- `runtime: "js"`：`plugin.js` 运行在 Boa 引擎中，通过 `wt.call`、`wt.registerTool`、`wt.storage`、`wt.log` 与宿主交互。
- `runtime: "mcp"`：按清单中的 `command` / `args` / `env` 启动外部 MCP 进程。
- 声明式 UI：`contributes.pages[].ui` 描述原生组件，由宿主渲染为页面；独立窗口可配置尺寸、标题、无边框、透明、置顶等。
- 自定义窗口：插件可提供自定义 HTML，通过 `window.wt` 桥接调用已授权能力。
- 所有插件首次启用前必须由用户确认权限；插件文件写入被限制在对应插件目录内。

### MCP 架构

- **Server**：监听 `127.0.0.1:37921`，Streamable HTTP `/mcp`、健康检查 `/health`，Bearer 令牌鉴权；处理 `initialize`、`ping`、`tools/list`、`tools/call`、`resources/list`、`resources/read`、`prompts/list`、`prompts/get`；`wt.exe --mcp-stdio` 提供 stdio 桥接。
- **Client**：在「插件 · MCP」页配置外部服务器，支持 stdio 与 HTTP；启用后工具自动接入 WT AI，命名为 `mcp__<serverId>__<tool>`。
- 插件工具在 AI 侧命名为 `plugin__<pluginId>__<tool>`。

### 更新系统架构

- `update-config.json` 保存 Gitee / GitHub 仓库信息、更新源 `source`（`auto` / `gitee` / `github`）、`auto_check`、`last_auto_check`、可选 Ed25519 `public_key` 与自定义 `update_urls`。
- 更新源优先读取仓库根目录的 `update.json`，失败时回退到 Releases API；自动模式同时查询两个源并取最高版本。
- 下载完成后校验 SHA-256（配置公钥时校验签名），用户确认后复制 `wt-updater.exe`，备份当前 exe，替换为新 `wt.exe` 并重启；失败自动回滚。
- 更新目录包含 `pending.json`、`wt-new.exe`、`wt-updater.exe`、`backup/`、`apply-update.log`。

### 安全模型

- 统一能力按权限分级，`system` / `destructive` / `credential` 操作执行前弹原生确认框。
- AI 本地文件与 shell 工具受沙箱范围与审批控制。
- 插件运行在 Boa 引擎或沙箱 iframe 中，不能直接访问 Tauri API，必须通过 `wt.call` / `window.wt` 并受清单 `permissions` 约束；首次运行前需用户授权。
- 插件文件写入边界限制在插件目录内，拒绝 `..`、绝对路径与盘符，并限制单文件与总大小。
- MCP HTTP 服务只监听本机并校验 Bearer 令牌；外部 MCP 服务器需用户显式添加并启用。

## 插件开发

完整说明见 [docs/PLUGIN.md](docs/PLUGIN.md)，下面是最小上手内容。

### 插件目录与清单

插件放在 `D:\WT\plugins\<插件id>\`（可用 `WT_PLUGIN_DIR` 覆盖），至少包含 `plugin.json`：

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

### JS 插件

```js
wt.log('my-plugin 已加载');

wt.registerTool('hello', '返回问候语', { type: 'object', properties: {} }, function () {
  return { message: 'hello WT' };
});
```

可用全局对象 `wt`：`wt.call(capability, args)`、`wt.registerTool(name, desc, schema, handler)`、`wt.storage.get/set`、`wt.log(...)`、`wt.on(...)`（预留）。内置引擎不提供 Node.js / DOM / `require` / `fetch`。

### 声明式 UI 与独立窗口

- `contributes.pages[].ui` 支持 `text`、`markdown`、`input`、`switch`、`button`、`list`、`table`、`card` 等原生组件。
- 页面可配置为独立窗口打开，支持自定义尺寸、标题、无边框、透明、置顶等。
- 需要完全自定义界面时可提供自定义 HTML，在页面中通过 `window.wt` 桥接调用宿主能力。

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

WT 会通过 stdio 启动该进程并按 MCP 协议发现和调用其工具。

### AI 生成插件

在 AI 工作台直接说「帮我做一个 XX 插件」，内置技能 `wt-plugin-builder` 会调用 `plugins.create` / `plugins.write_file` 生成插件文件，生成后到「插件 · MCP」页点击「授权并启用」即可运行。