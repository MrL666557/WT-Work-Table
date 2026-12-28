# WT（Work Table 工作台）

WT 是一款基于 **Tauri 2 + Rust** 的 Windows 桌面工作台。它把日常高频操作收进一个窗口：AI 对话与工具调用、场景任务一键就绪、现场窗口快照、待办 / 笔记 / 剪贴板等小工具、文档编辑、录屏截图、下载与存储库，以及可扩展的插件、双向 MCP 和在线更新。

- 前端：`src/`（原生 HTML / CSS / JavaScript，Vite 构建）
- 后端：`src/backend/`（Rust 业务逻辑，Tauri 命令桥接）
- 运行平台：Windows 10 / 11 x64（依赖 WebView2）

## 文档索引

- [插件开发文档](docs/PLUGIN.md)：插件目录、`plugin.json` 清单、内置 JS API、声明式 UI、独立窗口、自定义 HTML 窗口、外置 MCP 进程插件、权限模型、AI 插件生成器。
- 本文档：整体结构、功能说明、能力层、MCP、更新、构建发布与二次开发。

---

## 一、功能概览

| 模块 | 说明 |
| --- | --- |
| 工作台 Dashboard | 首页总览，快捷进入各功能页 |
| AI 工作台 | AI 对话、项目 / 会话管理、工具调用、AI 技能（SKILL.md）、文件与工作台操作 |
| 场景与任务计划 | 创建多步骤场景（打开程序 / 网址、焦点窗口、布局等），一键运行并记录运行历史 |
| 现场快照 | 抓取当前窗口布局与现场，保存为快照，以后一键恢复 |
| 小工具 | 待办、提醒、笔记、片段、剪贴板历史、工作记录、进制计算器等 |
| 插件 · MCP | 插件管理、双向 MCP 配置与调用 |
| 设置 · 软件更新 | Gitee 自动检查、手动确认安装、版本回滚 |
| 录屏 / 截图 | 屏幕录制、截图、贴图（独立悬浮窗） |
| 下载 | 内置下载能力（librqbit 等）与下载记录 |
| 存储库 | 文件资料统一浏览与管理 |
| 文档编辑 | Markdown / Word / Excel / PDF / 文本整窗编辑（自动收起侧栏、全宽铺满） |
| 设置 | 模型配置、窗口皮肤（深色系 + 日光浅色）、快捷键、数据目录等 |

窗口皮肤支持 `graphite / midnight / forest / amber / violet`（深色）与 `daylight`（浅色日光），灵动岛（`crates/wt-island`）作为内置快捷模块独立运行。

---

## 二、项目结构

```text
tool/
├── README.md                      # 本文档
├── docs/
│   └── PLUGIN.md                  # 插件开发文档（独立维护）
├── builtin_skills/
│   └── wt-plugin-builder/
│       └── SKILL.md               # 内置 AI 技能：插件生成器
├── scripts/
│   └── release.ps1                # 发布脚本：改版本、构建、打 zip、生成 update.json
├── capabilities/
│   └── default.json               # Tauri 窗口与 API 权限清单
├── Tauri.toml                     # Tauri 配置（窗口、构建、bundle）
├── Cargo.toml                     # Rust package 与 workspace 配置
├── package.json / vite.config.js  # 前端脚本与 Vite 多入口配置
├── src/
│   ├── main.rs                    # 程序入口、Tauri 命令注册、后台服务初始化
│   ├── backend/                   # Rust 后端模块
│   │   ├── capabilities.rs        # 统一能力注册表与执行（确认框、审计）
│   │   ├── plugin.rs              # 插件加载 / 授权 / Boa 运行时 / 声明式页面 / 独立窗口
│   │   ├── mcp.rs                 # WT MCP Server、外部 MCP Client、AI 工具接入
│   │   ├── updater.rs             # 更新检查、下载校验、自替换助手、备份回滚
│   │   ├── skills.rs              # AI 技能库（导入、内置技能、load_skill）
│   │   ├── ai.rs / agent.rs       # AI 对话、工具调用、本地文件与 shell 工具审批
│   │   ├── store.rs               # 数据目录解析、设置 / 场景 / 快照读写
│   │   ├── tools.rs               # 待办 / 提醒 / 笔记 / 片段 / 剪贴板 / 工作记录
│   │   ├── snapshot.rs / engine.rs / win.rs / hotkeys.rs
│   │   ├── docs.rs / markdown.rs / word.rs / sheet.rs / pdf/
│   │   ├── recorder.rs / screenrec.rs / shot.rs
│   │   ├── downloads.rs / downloads_security.rs / library.rs / browser.rs
│   │   └── island.rs / tray.rs / scheduler.rs / projects.rs / netdisk.rs ...
│   ├── index.html                 # 主窗口骨架与 SVG 图标
│   ├── main.js                    # 主界面逻辑（含插件 · MCP 页与设置 · 软件更新）
│   ├── styles.css / theme.css     # 样式与皮肤变量
│   ├── plugin-window.html/.js/.css# 插件独立窗口容器（声明式 + 自定义 HTML 桥接）
│   ├── quick.html/.js/.css        # Alt+V 快速剪贴板面板
│   ├── shot.html / shot.js        # 截图选择与贴图
│   ├── pin.html / pin.js          # 贴图窗口
│   ├── docs.js / word.js / sheet.js / pdf*.js / pdf.css  # 文档编辑器
│   └── img/                       # 图标与 Logo
├── crates/
│   ├── wt-api/                    # 统一能力协议：CommandSpec、权限常量、工具名转换
│   ├── wt-mcp/                    # MCP JSON-RPC 协议层、HTTP Server、stdio 桥接
│   ├── wt-island/                 # 灵动岛胶囊（D2D/DComp）
│   ├── wt-core/                   # 纯逻辑层（几何、动效）
│   └── wt-win/                    # Windows 平台与渲染层
└── dist/                          # Vite 构建输出（Tauri 前端资源）
```

---

## 三、环境要求

- Windows 10 / 11 x64
- [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)（Win11 通常自带）
- Rust 稳定版工具链（`cargo` / `rustc`）
- Node.js 18+ 与 npm
- 构建安装包时需要 Tauri CLI（已在 `package.json` 的 devDependencies 中）

---

## 四、快速开始

```powershell
cd D:\code\Tauri\tool

# 安装前端依赖
npm install

# 开发模式（Tauri 会先启动 Vite：http://127.0.0.1:1460）
npm run dev
```

仅验证前端：

```powershell
npm run vite:build
```

构建可执行文件：

```powershell
npm run vite:build
cargo build --release
# 产物：target\release\wt.exe
```

说明：

- `Tauri.toml` 中 `before-dev-command = "npm run vite -- --host 127.0.0.1"`，`before-build-command = "npm run vite:build"`，`dev-url = "http://127.0.0.1:1460"`，`frontend-dist = "dist"`。
- 修改 `src/index.html`、`src/main.js`、`src/styles.css` 等前端资源后，请先执行 `npm run vite:build` 再编译 Rust，确保 `dist` 为最新版本。
- 仅构建 exe 可直接 `cargo build --release`；需要安装包可执行 `npm run build`（Tauri NSIS bundle）。

---

## 五、数据与配置目录

WT 尽量把数据放在非系统盘（默认 `D:\WT`）：

| 位置 | 内容 |
| --- | --- |
| `%APPDATA%\com.mrl.mltool\` | 应用配置目录：`settings.json`、`scenarios.json`、`snapshots.json`、`runs.json`、`credentials.json`、`mcp-server.json`、`mcp-clients.json`、`update-config.json`、`storage-location.txt` 等 |
| `D:\WT\data\` | 大数据目录根（可用 `WT_DATA_DIR` 或 `storage-location.txt` 修改） |
| `D:\WT\data\app\` | 内部数据：`skills`（AI 技能库，默认 `D:\WT\data\app\skills`）、浏览器配置、截图、AI 文件、文档缓存、备份等 |
| `D:\WT\plugins\` | 插件目录（可用 `WT_PLUGIN_DIR` 覆盖，非 C 盘优先） |
| `D:\WT\updates\` | 更新包、备份与更新日志（可用 `WT_UPDATE_DIR` 覆盖） |
| `D:\WT\data\WT下载 / WT录屏 / WT截图` | 用户产出文件目录（随大数据目录位置而定） |

常用环境变量：

| 变量 | 作用 |
| --- | --- |
| `WT_DATA_DIR` | 覆盖大数据目录根 |
| `WT_PLUGIN_DIR` | 覆盖插件目录 |
| `WT_UPDATE_DIR` | 覆盖更新目录 |
| `WT_MCP_PORT` / `WT_MCP_TOKEN` | stdio 桥接或外部连接时的 MCP 端口与令牌 |
| `WT_VIRUSTOTAL_KEY` | 下载安全检测的 VirusTotal API Key（可选） |

---

## 六、核心功能说明

### 6.1 AI 工作台与 AI 技能

- 在顶部可切换模型、管理项目与会话；对话中 AI 可调用 WT 统一能力、插件工具、外部 MCP 工具以及本地文件 / shell 工具。
- 本地文件与 shell 工具由 `backend/agent.rs` 统一做沙箱与审批控制；系统级 / 删除类操作会弹出确认框。
- 左侧「AI 技能」可导入本地 SKILL.md 技能目录 / zip / 单文件 Markdown，按需加载。
- **内置技能 `wt-plugin-builder`（AI 插件生成器）**：程序内置，启动时自动写入技能库（`<技能库>/wt-plugin-builder/SKILL.md`），首次启动默认启用。用户对 AI 说“帮我做一个 XX 插件”时，AI 会加载该技能，通过 `plugins.create` 等能力直接生成插件文件，并可生成带独立窗口、高度自定义界面的插件。

### 6.2 统一能力层（capabilities）

`src/backend/capabilities.rs` 把工作台功能注册为统一能力，**WT AI、插件、MCP Server 三端共用**：

- 能力 ID 形如 `todos.add`、`snapshots.capture`、`plugins.create`；
- 暴露给 AI 时工具名为 `wt_<id>`（点号转下划线，例如 `wt_todos_add`）；
- 暴露给 MCP 时名称为 `wt_todos_add` 形式，工具 schema 由 `CommandSpec.input_schema` 生成；
- 权限分五级：`read` / `write` / `system` / `destructive` / `credential`；
- 安全操作（读取、普通写入）直接执行；`system`（如恢复现场）、`destructive`（删除）、`credential`（凭据）在执行前弹出原生确认框。

当前已注册能力：

| 分组 | 能力 |
| --- | --- |
| 应用 app | `app.status`、`app.open_page`、`app.toast` |
| 设置 settings | `settings.get`、`settings.update` |
| 场景 scenarios | `scenarios.list`、`scenarios.create`、`scenarios.run`、`scenarios.cancel`、`scenarios.delete` |
| 快照 snapshots | `snapshots.list`、`snapshots.latest`、`snapshots.capture`、`snapshots.restore`、`snapshots.delete` |
| 待办 todos | `todos.list`、`todos.add`、`todos.delete` |
| 提醒 reminders | `reminders.list`、`reminders.add`、`reminders.delete` |
| 笔记 notes | `notes.list`、`notes.add`、`notes.delete` |
| 片段 snippets | `snippets.list`、`snippets.add`、`snippets.delete` |
| 剪贴板 clipboard | `clipboard.list`、`clipboard.copy` |
| 工作记录 worklog | `worklog.list`、`worklog.add` |
| 凭据 credentials | `credentials.list`、`credentials.add`、`credentials.delete` |
| 窗口 windows | `windows.list`、`windows.focus`、`windows.minimize`、`windows.close` |
| 工具 tools | `tools.base64`、`tools.timestamp`、`tools.uuid`、`tools.json_format` |
| 插件 plugins | `plugins.list`、`plugins.reload`、`plugins.call`、`plugins.enable`、`plugins.disable`、`plugins.create`、`plugins.write_file`、`plugins.read_file`、`plugins.open_window` |
| MCP | `mcp.status` |
| 更新 updates | `updates.status`、`updates.check` |
| 系统 system | `system.open_data_dir` |

新增能力只需在 `capabilities.rs` 的 `list_specs()` 注册并在 `execute()` 实现分支，AI、插件、MCP 会同时获得该能力。

### 6.3 场景任务与现场快照

- **场景**：把常用操作编排成步骤（启动程序、打开网址、窗口布局等），支持运行 / 取消 / 删除与运行记录（`runs.json`）。
- **现场快照**：抓取当前窗口列表、位置与布局保存为快照，可命名与删除；恢复前弹确认框，支持 UI 线程安全的异步恢复。启动时可按设置自动抓取快照。

### 6.4 小工具与文档

- 小工具：待办、提醒、笔记、片段、剪贴板历史、工作记录、进制计算器（2/8/10/16 实时互转）等。
- 文档编辑：Markdown / Word / Excel / PDF / 文本页均使用整窗模式，自动收起左侧图标栏与侧栏，编辑区在标题栏以下全宽铺满；Word / Excel 缩放条位于底部状态栏右下角（支持 Ctrl+滚轮与 Ctrl+0/±）；Word 纸面按自然宽度 × 缩放居中。

### 6.5 插件系统（详细见 docs/PLUGIN.md）

在左侧「插件 · MCP」→「插件」页：

- **新建插件**：生成 `plugin.json` + `plugin.js` 模板；
- **导入 ZIP / 导入目录**：把外部插件复制到 `D:\WT\plugins`；
- **授权并启用**：确认清单声明的权限后加载插件运行；
- **停用 / 重载 / 卸载**：管理插件生命周期；
- **运行工具**：在详情页直接运行插件注册的工具；
- **独立窗口**：带声明式页面或自定义 HTML 窗口的插件可点击「独立窗口」单独打开，支持自定义尺寸、无边框、透明、置顶以及完全自定义 HTML + `window.wt` 桥接。

插件形态：

1. **内置 JS 插件**：`runtime: "js"`，Boa 引擎执行 `plugin.js`；
2. **声明式原生 UI**：`contributes.pages[].ui` 定义组件（text / markdown / input / switch / button / list / table / card）；
3. **外置 MCP 进程插件**：`runtime: "mcp"`，通过 stdio 启动外部命令；
4. **AI 生成插件**：内置技能 `wt-plugin-builder` 调用 `plugins.create` / `plugins.write_file` 生成，写入后需用户在插件页授权。

完整清单字段、JS API、权限、独立窗口配置与示例，请阅读 **[docs/PLUGIN.md](docs/PLUGIN.md)**。

### 6.6 双向 MCP

在「插件 · MCP」→「MCP 与 AI」页管理。

**方向一：WT 作为 MCP Server（对外提供能力）**

- 默认监听 `127.0.0.1:37921`，Streamable HTTP 路径 `/mcp`，健康检查 `/health`；
- 使用 Bearer 令牌鉴权（令牌保存在 `%APPDATA%\com.mrl.mltool\mcp-server.json`，可在页面重新生成）；
- 支持 JSON-RPC 方法：`initialize`、`ping`、`tools/list`、`tools/call`、`resources/list`、`resources/read`、`prompts/list`、`prompts/get`；
- 暴露 WT 全部统一能力 + 已授权插件的工具 + 内置资源（`wt://status`、`wt://todos`、`wt://reminders`、`wt://scenarios`、`wt://notes`、`wt://snapshot/latest`）与提示词。

外部 AI 客户端（Cursor / Claude / Cline 等）可直接使用页面生成的 `mcpServers` 配置：

```json
{
  "mcpServers": {
    "wt-work-table": {
      "command": "D:\\code\\Tauri\\tool\\target\\release\\wt.exe",
      "args": ["--mcp-stdio"]
    }
  }
}
```

- `wt.exe --mcp-stdio` 会以 stdio 方式启动桥接进程并连接本机 HTTP 服务；
- 可通过环境变量 `WT_MCP_PORT` / `WT_MCP_TOKEN` 覆盖端口与令牌；
- 关闭 MCP 服务在配置中保存，重启 WT 后生效。

**方向二：WT AI 作为 MCP Client（调用外部 MCP）**

- 在页面添加外部 MCP 服务器：支持 `stdio`（命令 + 参数 + 环境变量）与 `http`（URL + 可选 Bearer 令牌）；
- 支持启用 / 停用、测试连接、删除；
- 启用后外部 MCP 工具自动接入 WT AI，工具名格式 `mcp__<serverId>__<tool>`；
- 插件工具在 AI 侧名称为 `plugin__<pluginId>__<tool>`，WT 统一能力为 `wt_<capability>`。

配置保存在 `%APPDATA%\com.mrl.mltool\mcp-clients.json`。

### 6.7 在线更新（Gitee + GitHub 双源）

在「设置」→「软件更新」中操作，或由程序启动后自动检查。

- 默认仓库：
  - Gitee：`https://gitee.com/mrl567/wt-work-table`
  - GitHub：`https://github.com/MrL666557/WT-Work-Table`
- 更新源：可在「设置」→「软件更新」中选择 **自动（双源）**、**Gitee** 或 **GitHub**，选择会保存到 `update-config.json` 的 `source`；自动模式会同时请求两边并取版本号更高的结果；
- 自动检查：每天启动约 6 秒后自动检查一次（同一天内不重复检查），发现新版本会弹出更新提示框，用户可选择「立即更新」或「暂不更新」；不会静默安装；
- 下载并校验：支持 SHA-256 校验；`update-config.json` 配置了 Ed25519 `public_key` 时还会验证签名；
- 安装：用户确认后复制更新助手 `wt-updater.exe` 到更新目录，结束 `wt.exe` 进程，备份当前 exe，解压新 `wt.exe` 并替换，启动新版本；失败自动回滚；
- 手动回滚：使用 `D:\WT\updates\backup\` 中最近一次备份恢复；
- 更新文件：`pending.json`（待安装信息）、`wt-new.exe`、`wt-updater.exe`、`backup\`、`apply-update.log`。

`update.json` 格式：

```json
{
  "version": "0.1.1",
  "notes": "修复与新增功能",
  "publishedAt": "2026-12-28T12:00:00Z",
  "channel": "stable",
  "assets": {
    "windows-x64": {
      "url": "https://gitee.com/mrl567/wt-work-table/releases/download/v0.1.1/wt-v0.1.1-windows-x64.zip",
      "size": 12345678,
      "sha256": "自动生成",
      "signature": ""
    }
  }
}
```

`update-config.json` 字段：

```json
{
  "owner": "mrl567",
  "repo": "wt-work-table",
  "github_owner": "MrL666557",
  "github_repo": "WT-Work-Table",
  "source": "auto",
  "update_urls": [],
  "public_key": "",
  "auto_check": true,
  "last_auto_check": ""
}
```

- `update_urls` 可填自定义的 `update.json` 地址列表，优先于默认 Gitee 地址；
- `public_key` 为空时不强制签名校验，但仍校验 SHA-256。

---

## 七、发布版本

```powershell
# 在项目根目录执行
powershell -ExecutionPolicy Bypass -File .\scripts\release.ps1 -Version 0.1.1 -Notes "修复与新增功能"
```

脚本流程：

1. 更新 `Cargo.toml` 与 `Tauri.toml` 的版本号；
2. 执行 `npm run vite:build` 构建前端；
3. 执行 `cargo build --release`；
4. 在 `release\` 下生成 `wt-v0.1.1-windows-x64.zip`（根目录包含 `wt.exe`）；
5. 计算 SHA-256 并生成 `release\update.json`。

发布步骤：

1. 在 Gitee 仓库创建对应 tag 的 Release（如 `v0.1.1`），上传 zip 附件；
2. 把生成的 `update.json` 提交到仓库根目录 `master` 分支；
3. 打开旧版 WT → 设置 → 软件更新 → 检查更新 → 下载 → 立即更新并重启。

---

## 八、安全模型

- **统一确认策略**：WT 能力按权限分级，`system` / `destructive` / `credential` 操作执行前弹原生 `MessageBox` 确认框；安全操作直接执行。
- **AI 本地工具**：文件读写与 shell 命令有沙箱范围与审批机制，敏感操作不会静默执行。
- **插件隔离与授权**：插件源码运行在 Boa 引擎 / 沙箱 iframe 中，不能直接访问 Tauri API；必须通过宿主注入的 `wt.call` / `window.wt` 调用能力，并受清单 `permissions` 约束；所有插件首次运行前需用户「授权并启用」。
- **插件文件写入边界**：AI 生成 / 修改插件时路径被限制在 `D:\WT\plugins\<id>\` 内，拒绝 `..`、绝对路径与盘符；单文件 1MB、总数 40 个、总量 4MB 上限。
- **MCP 安全**：HTTP 服务只监听 `127.0.0.1` 并要求 Bearer 令牌；外部 MCP 服务器由用户显式添加并启用。
- **更新安全**：SHA-256 校验 + 可选 Ed25519 签名校验 + 替换前备份与失败回滚。

---

## 九、常见问题

- **看不到「插件 · MCP」入口**：请确认运行的是最新构建的 `wt.exe`；旧二进制不包含新入口，重新执行 `npm run vite:build` 与 `cargo build`。
- **插件显示未授权 / 工具为空**：在插件页点击「授权并启用」→「重载」；工具为空时检查 `plugin.js` 是否调用 `wt.registerTool`，以及 `main` 文件名是否与清单一致。
- **`wt.call` 提示无权限**：在 `plugin.json` 的 `permissions` 中加入对应 `wt:read` / `wt:write` / `wt:<分组>.*` 或具体 `wt:<能力>`，然后重新授权。
- **独立窗口打开空白 / 报错**：检查 `contributes.window.entry` 指向的 HTML 是否存在；自定义 HTML 必须通过 `window.wt` 访问 WT，不能直接用 `window.__TAURI__`；声明式窗口需存在 `contributes.pages`。
- **MCP 客户端连不上**：确认 WT 正在运行（HTTP 服务需宿主进程存活）、端口未被占用、`mcp-server.json` 中 `enabled` 为 true，并使用最新令牌；`wt.exe --mcp-stdio` 路径需写绝对路径。
- **检查更新失败**：确认能访问 `gitee.com`；`update.json` 必须包含 `version` 与 `assets.windows-x64.url`；私有仓库需要可访问的下载地址。
- **前端改动后页面没变化**：开发模式下 Vite 热更新应自动生效；正式 exe 需重新 `npm run vite:build` 后 `cargo build`。
- **Rust 编译报 `workspace.package.edition` 未定义**：workspace 子 crate 不要写 `edition.workspace = true`，应显式写 `version = "0.1.0"` 与 `edition = "2021"`（当前 `crates/wt-api`、`crates/wt-mcp` 已修正）。

---

## 十、二次开发提示

- **新增能力**：在 `src/backend/capabilities.rs` 的 `list_specs()` 注册 `CommandSpec`，在 `execute()` 添加分支；AI / 插件 / MCP 自动可见。
- **新增 Tauri 命令**：在对应 backend 模块写 `#[tauri::command]` 函数，并在 `src/main.rs` 的 `generate_handler!` 注册；前端使用 `invoke('命令名', { 参数 })`。
- **新增前端页面**：在 `src/index.html` 增加 rail 按钮与 `<section class="page" id="page-xxx">`；在 `src/main.js` 的 `renderPage` / `renderSidebar` 接入渲染函数；样式统一放入 `src/styles.css`，颜色优先使用 `theme.css` 变量以保证皮肤兼容。
- **新增内置技能**：把 `SKILL.md` 放到 `builtin_skills/<id>/`，在 `src/backend/skills.rs` 中仿照 `seed_builtin_skills` 注册即可随程序内置。
- **修改插件窗口**：容器在 `src/plugin-window.html` / `plugin-window.js` / `plugin-window.css`，Vite 多入口已在 `vite.config.js` 注册；新增窗口 label 需同步加入 `capabilities/default.json` 的 `windows`。

---

## 十一、许可证与致谢

本项目为个人桌面工作台项目，仓库地址：<https://gitee.com/mrl567/wt-work-table>。使用到的开源生态包括 Tauri、Rust、Boa、serde、rfd、zip、ureq、tokio、librqbit 等，感谢各项目作者。