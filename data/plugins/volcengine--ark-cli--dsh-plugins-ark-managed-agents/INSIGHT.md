# Ark Managed Agents

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[b16731d](https://github.com/volcengine/ark-cli/tree/b16731d20d84dcd169dbf61124bc7e274132a265/dsh-plugins/ark-managed-agents)

<!-- BEGIN META -->
[![GitHub ★ 157](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=157&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/volcengine/ark-cli) [![npm 30d 1,060](https://img.shields.io/static/v1?label=npm+30d&message=1%2C060&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@volcengine/ark-managed-agents) [![最新发布 2026-08-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@volcengine/ark-managed-agents)
<!-- END META -->

> **功能**：通过 DSH 的 stdio MCP 入口接入火山方舟托管 Agent。

> **亮点**：固定补丁将方舟包和 MCP 客户端并入 DSH profile。[Q01](#research-q01)

> **主要限制**：固定树缺运行实现；云任务重试、超时后状态和文件处理待核。[Q02](#research-q02) [Q03](#research-q03)

**本文目录**

- [1 插件分析](#detail-section-1)
  - [1.1 用途与适用场景](#detail-section-2)
  - [1.2 能力、流程与成本](#detail-section-3)
  - [1.3 工程亮点](#detail-section-4)
  - [1.4 主要限制](#detail-section-5)
  - [1.5 使用建议](#detail-section-6)
  - [1.6 核查说明与分析版本](#detail-section-7)
- [2 未来设计假设（未验证）](#detail-section-8)
- [3 辅助信息](#detail-section-9)
- [4 研究问题与完整回答](#detail-section-10)
  - [Q01 · DSH 如何挂载方舟入口？](#detail-section-11)
  - [Q02 · 任务与产物接口可核对到哪一层？](#detail-section-12)
  - [Q03 · 接入需要哪些资源，失败影响什么？](#detail-section-13)
  - [Q04 · 何时值得采用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：团队希望从 DSH 委派需要方舟 AgentKit 的任务并取回产物。

在 DSH 策划任务，再到方舟控制台派发、跟踪和下载。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| MCP 接入 | 把任务工具接入 DSH | 依赖发行服务实现 |
| Web 设置 | 作者声明凭据配置入口 | 宿主运行未验收 |
| 任务和产物 | 作者提供工具契约 | 云端状态与实际产物待验证 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与 MCP 客户端 | 必需 | 本地挂载 | 无法注册工具 |
| 已授权方舟 AgentKit 账户 | 必需 | 实际派发 | 只能查本地入口 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 核实发行包与 profile | 工具可发现 |
| 验收 | 派发非敏感任务 | 可重查状态与产物 |
| 退出 | 移除本地挂载并核对云端 | 确认无遗留任务 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 云测试账户 | 核查发行与凭据 | 未核实政策与计费 |
| 持续 | 任务与产物资源 | 分辨重试和云端状态 | 未知 |
| 恢复 | 保留任务 ID | 控制台核对 | 未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 派发入口 | MCP 配置 | 成功闭环 |
| 产物取回 | 作者工具契约 | 安全下载范围和可恢复性 |

> **思考**：固定树缺运行实现；云任务重试、超时后状态和文件处理待核。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：固定补丁将方舟包和 MCP 客户端并入 DSH profile。[Q01](#research-q01)

宿主超时非阻断，并约束单次调用；实际服务生命周期待核。

<a id="detail-section-5"></a>

### 1.4 主要限制

固定树缺运行实现；云任务重试、超时后状态和文件处理待核。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先跟踪确切发行构建及一次端到端验收。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定补丁已核查；npm 0.1.0 文件布局由发行归档核实，gitHead 与固定 Git 修订不同，未执行。

- 已检查：作者 README、包清单、源码路径 dsh-plugins/ark-managed-agents/README.md、dsh-plugins/ark-managed-agents/cordis.patch.yml、dsh-plugins/ark-managed-agents/package.json 及固定范围 inventory；组件：dsh-plugins/ark-managed-agents。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定清单、补丁和作者契约，外部包仅检查文件表和发行身份。
- 下一步：对照任务 ID、云状态、结果、产物和费用。

**分析版本**

- **仓库**：[volcengine/ark-cli](https://github.com/volcengine/ark-cli)
- **版本号**：0.1.0（[固定提交 b16731d](https://github.com/volcengine/ark-cli/tree/b16731d20d84dcd169dbf61124bc7e274132a265)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

确认产物和任务 ID 可复查后，再验证减少手工往返的幅度。[Q04](#research-q04)

对照任务 ID、云状态、结果、产物和费用。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 1 | 105 | — | — | 1084 |

</details>

**活跃度**

[![Issue 未关闭 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=10&color=737b86&logo=github)](https://github.com/volcengine/ark-cli/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=2&color=737b86&logo=github)](https://github.com/volcengine/ark-cli/issues?q=is%3Aissue+created%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/volcengine/ark-cli/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z)



统计日期：2026-12-09。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：方舟任务派发入口和固定材料到底能确认什么？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · DSH 如何挂载方舟入口？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

面向已有方舟托管 Agent 的团队，补丁计划在同一 DSH 中连接云任务。固定配置插入插件和宿主 MCP 客户端，以当前 Node 或 Electron 进程路径启动独立 stdio 服务，通过 profile 等候选位置解析包子路径。服务启动失败被设置为非阻断，不能据此判断工具就绪。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-plugins/ark-managed-agents/package.json:24-35](https://github.com/volcengine/ark-cli/blob/b16731d20d84dcd169dbf61124bc7e274132a265/dsh-plugins/ark-managed-agents/package.json#L24-L35)

Web 设置与 bundle 声明。

<details>
<summary>查看原文（12行）</summary>

```text
  "dsh": {
    "plugin": true,
    "kind": "server",
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-ui-settings"
      ],
      "platform": "web"
    }
```

</details>

**依据 2 · 源码核查**：[dsh-plugins/ark-managed-agents/cordis.patch.yml:26-46](https://github.com/volcengine/ark-cli/blob/b16731d20d84dcd169dbf61124bc7e274132a265/dsh-plugins/ark-managed-agents/cordis.patch.yml#L26-L46)

MCP 注册行、进程与入口解析。

<details>
<summary>查看原文（21行）</summary>

```text
- insert:
    - id: '@volcengine/ark-managed-agents'
      name: '@volcengine/ark-managed-agents'

    - id: '@volcengine/ark-managed-agents-mcp'
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: ark_ma
        transport: stdio
        command: !!js process.execPath
        args:
          - !!js >-
              (function(){ var M=process.getBuiltinModule('node:module'); var a=[];
              try{ if(typeof baseUrl!=='undefined'&&baseUrl) a.push(baseUrl); }catch(e){}
              try{ if(typeof loader!=='undefined'&&loader&&loader.filename) a.push(loader.filename); }catch(e){}
              try{ if(typeof loader!=='undefined'&&loader&&loader.url) a.push(loader.url); }catch(e){}
              try{ a.push(dshHomePath('profiles','web','package.json')); }catch(e){}
              try{ a.push(process.cwd()+'/'); }catch(e){}
              var spec='@volcengine/ark-managed-agents/mcp-server';
              for(var i=0;i<a.length;i++){ try{ return M.createRequire(a[i]).resolve(spec); }catch(e){} }
              throw new Error('@volcengine/ark-managed-agents: cannot resolve mcp-server from '+JSON.stringify(a)); })()
```

</details>

**依据 3 · 源码核查**：[dsh-plugins/ark-managed-agents/cordis.patch.yml:47-56](https://github.com/volcengine/ark-cli/blob/b16731d20d84dcd169dbf61124bc7e274132a265/dsh-plugins/ark-managed-agents/cordis.patch.yml#L47-L56)

环境配置和启动条件。

<details>
<summary>查看原文（10行）</summary>

```text
        env:
          ELECTRON_RUN_AS_NODE: '1'
          ARK_MA_API_KEY: !!js process.env.ARK_MA_API_KEY || ''
          ARK_API_KEY: !!js process.env.ARK_API_KEY || ''
          ARK_MA_BASE_URL: !!js process.env.ARK_MA_BASE_URL || ''
          DSH_HOME: !!js process.env.DSH_HOME || (process.getBuiltinModule('node:path').join(process.env.HOME || process.env.USERPROFILE || '', '.dsh'))
          HOME: !!js process.env.HOME || ''
          PATH: !!js process.env.PATH || ''
        toolCallTimeoutMs: 300000
        failOnStartupError: false
```

</details>

#### 缺口

- 未运行 DSH Host
  **影响**：无法确认当前 profile 的客户端实际加载
  **进一步探讨**：在隔离 profile 验证入口、子进程和工具发现

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 任务与产物接口可核对到哪一层？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

作者列出 Agent 查询、派发、状态、轨迹、结果及下载工具，固定补丁能确认服务名和五分钟调用上限。固定 Git 目录只有包清单、补丁、README 和许可，服务端、客户端本体未提交于该树。npm 0.1.0 归档的文件表确认含两个运行入口，但注册表 gitHead 与目录固定提交不同，因此不把发行包实现当作该 Git 修订的源码。

#### 证据与依据

**依据 1 · 作者声明**：[dsh-plugins/ark-managed-agents/README.md:67-85](https://github.com/volcengine/ark-cli/blob/b16731d20d84dcd169dbf61124bc7e274132a265/dsh-plugins/ark-managed-agents/README.md#L67-L85)

作者工具契约和调用超时。

<details>
<summary>查看原文（19行）</summary>

```text
## Exposed MCP Tools / 暴露的 MCP 工具

After restart, the following tools (prefixed `mcp__ark_ma__`) are available to the model:

重启后模型可使用以下工具（前缀 `mcp__ark_ma__`）：

| Tool / 工具 | Purpose / 用途 |
|---|---|
| `ma_list_agents` | List agents in the configured Ark account / 列出账号下的 Agent |
| `ma_dispatch_task` | Dispatch a task to a specified agent / 向指定 Agent 派发任务 |
| `ma_get_status` | Poll a running task's status / 查询任务运行状态 |
| `ma_get_trajectory` | Retrieve a task's execution trajectory (thoughts, tool calls) / 获取任务执行轨迹（思考、工具调用） |
| `ma_get_result` | Retrieve a completed task's final result / 获取已完成任务的最终结果 |
| `ma_list_artifacts` | List artifacts produced by a task / 列出任务产生的产物 |
| `ma_download_artifacts` | Download task artifacts to local disk / 将任务产物下载到本地 |

`toolCallTimeoutMs` is set to 5 minutes (300000 ms) to accommodate long-running agent tasks.

工具调用超时设为 5 分钟（300000 ms），以适配长时间运行的 Agent 任务。
```

</details>

**依据 2 · 源码核查**：[dsh-plugins/ark-managed-agents/package.json:58-70](https://github.com/volcengine/ark-cli/blob/b16731d20d84dcd169dbf61124bc7e274132a265/dsh-plugins/ark-managed-agents/package.json#L58-L70)

发行文件和运行时入口。

<details>
<summary>查看原文（13行）</summary>

```text
  "files": [
    "lib",
    "client",
    "cordis.patch.yml",
    "README.md",
    "LICENSE"
  ],
  "exports": {
    ".": "./lib/index.js",
    "./client": "./client/client.js",
    "./mcp-server": "./lib/mcp-server.js",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./package.json": "./package.json"
```

</details>

**依据 3 · 源码核查**：[dsh-plugins/ark-managed-agents/cordis.patch.yml:47-56](https://github.com/volcengine/ark-cli/blob/b16731d20d84dcd169dbf61124bc7e274132a265/dsh-plugins/ark-managed-agents/cordis.patch.yml#L47-L56)

传入环境及五分钟调用上限。

<details>
<summary>查看原文（10行）</summary>

```text
        env:
          ELECTRON_RUN_AS_NODE: '1'
          ARK_MA_API_KEY: !!js process.env.ARK_MA_API_KEY || ''
          ARK_API_KEY: !!js process.env.ARK_API_KEY || ''
          ARK_MA_BASE_URL: !!js process.env.ARK_MA_BASE_URL || ''
          DSH_HOME: !!js process.env.DSH_HOME || (process.getBuiltinModule('node:path').join(process.env.HOME || process.env.USERPROFILE || '', '.dsh'))
          HOME: !!js process.env.HOME || ''
          PATH: !!js process.env.PATH || ''
        toolCallTimeoutMs: 300000
        failOnStartupError: false
```

</details>

#### 缺口

- 固定树缺少服务端实现
  **影响**：无法确认云任务幂等、取消或下载保护
  **进一步探讨**：取得精确关联的发行构建后核查同一任务生命周期

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 接入需要哪些资源，失败影响什么？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

README 要求方舟 AgentKit 账户和授权 API key，并提供设置页或环境变量说明。固定补丁将部分环境配置传给本地进程；实际凭据存储、访问范围、日志及重试还需要发行实现和宿主验证。五分钟是宿主单次调用配置，超时后云任务是否继续、是否持久寻址仍需核对。

#### 证据与依据

**依据 1 · 作者声明**：[dsh-plugins/ark-managed-agents/README.md:51-65](https://github.com/volcengine/ark-cli/blob/b16731d20d84dcd169dbf61124bc7e274132a265/dsh-plugins/ark-managed-agents/README.md#L51-L65)

作者配置与重启要求。

<details>
<summary>查看原文（15行）</summary>

```text
**Restart DSH after install.** The MCP server row carries a `config:` entry and only activates on the next host start. After restart, open **Settings → Managed Agents** to configure credentials.

**安装后必须重启 DSH**（MCP 服务在 `config:` 行注册，需重启生效）。重启后打开 **Settings → Managed Agents** 配置凭据。

## Configuration / 配置

Configure in the UI settings panel (preferred), or via environment variables (used as fallback):

在 UI 设置面板中配置（推荐），或通过环境变量配置（作为兜底）：

| Setting / 设置项 | Env var / 环境变量 | Purpose / 说明 |
|---|---|---|
| API Key | `ARK_MA_API_KEY` / `ARK_API_KEY` | Volcengine Ark API key. `ARK_API_KEY` is used as a shared fallback. / 方舟 API Key；`ARK_API_KEY` 作为通用兜底。 |
| Base URL | `ARK_MA_BASE_URL` | API base URL. Default: `https://ark.cn-beijing.volces.com/api/agentkit`. / API 基础地址，默认指向 cn-beijing AgentKit。 |
| Default Model | `ARK_MA_MODEL` | Model ID used when an agent does not specify one. / Agent 未指定模型时使用的默认模型 ID。 |
```

</details>

**依据 2 · 作者声明**：[dsh-plugins/ark-managed-agents/README.md:87-101](https://github.com/volcengine/ark-cli/blob/b16731d20d84dcd169dbf61124bc7e274132a265/dsh-plugins/ark-managed-agents/README.md#L87-L101)

作者宿主、账户与启动条件。

<details>
<summary>查看原文（15行）</summary>

```text
## Requirements / 前置条件

- DSH ≥ 0.1.0
- Node.js ≥ 22.19.0 (ships with DSH)
- A Volcengine Ark account with Managed Agents (AgentKit) enabled
- An API key with access to the AgentKit API

## Notes / 说明

- The MCP server runs as a local Node.js subprocess using `process.execPath` with `ELECTRON_RUN_AS_NODE=1`, so it works under both the `dsh` CLI and the DSH desktop app.
  MCP 服务以本地 Node.js 子进程运行（使用 `process.execPath` + `ELECTRON_RUN_AS_NODE=1`），同时兼容 `dsh` CLI 与桌面版 DSH。
- Server path is resolved from the DSH profile directory at runtime — no hard-coded absolute paths.
  服务路径在运行时从 DSH profile 目录解析，不依赖硬编码绝对路径。
- `failOnStartupError: false` is set so a misconfigured API key does not prevent DSH from starting; configure the key and restart when ready.
  设置了 `failOnStartupError: false`，API Key 配置错误不会阻止 DSH 启动；填好后重启即可。
```

</details>

**依据 3 · 源码核查**：[dsh-plugins/ark-managed-agents/cordis.patch.yml:47-56](https://github.com/volcengine/ark-cli/blob/b16731d20d84dcd169dbf61124bc7e274132a265/dsh-plugins/ark-managed-agents/cordis.patch.yml#L47-L56)

环境传递及宿主超时。

<details>
<summary>查看原文（10行）</summary>

```text
        env:
          ELECTRON_RUN_AS_NODE: '1'
          ARK_MA_API_KEY: !!js process.env.ARK_MA_API_KEY || ''
          ARK_API_KEY: !!js process.env.ARK_API_KEY || ''
          ARK_MA_BASE_URL: !!js process.env.ARK_MA_BASE_URL || ''
          DSH_HOME: !!js process.env.DSH_HOME || (process.getBuiltinModule('node:path').join(process.env.HOME || process.env.USERPROFILE || '', '.dsh'))
          HOME: !!js process.env.HOME || ''
          PATH: !!js process.env.PATH || ''
        toolCallTimeoutMs: 300000
        failOnStartupError: false
```

</details>

#### 缺口

- 尚未确认持久运行及云任务取消
  **影响**：可能产生未核对的任务或费用
  **进一步探讨**：对测试任务记录任务 ID 并对照宿主退出与云端状态

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时值得采用？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

若团队已有稳定可用的方舟 Agent，统一入口可能缩短分发、查看结果和取产物的路径。采用门槛是一次明确的派发、状态重查、结果和指定路径产物验收，以及真实费用与重试行为。现有固定证据适合跟踪，手工使用方舟控制台仍可作为对照流程。

#### 证据与依据

**依据 1 · 作者声明**：[dsh-plugins/ark-managed-agents/README.md:16-23](https://github.com/volcengine/ark-cli/blob/b16731d20d84dcd169dbf61124bc7e274132a265/dsh-plugins/ark-managed-agents/README.md#L16-L23)

作者描述跨端任务流程。

```text
## Features / 功能

- Browse and search agents in your Ark account without leaving DSH / 在 DSH 内浏览、搜索 Ark 账号下的 Agent
- Dispatch tasks to any managed agent through the standard MCP tool interface / 通过 MCP 工具向任意 Managed Agent 派发任务
- Streaming responses with thought-step and tool-call visibility / 流式返回，展示思考步骤与工具调用
- Long-running task polling with automatic trajectory/result retrieval / 长任务自动轮询，取回完整轨迹与结果
- List and download agent artifacts / 列出并下载 Agent 产物
- Per-agent model and parameter overrides preserved from the Ark console / 保留 Ark 控制台配置的模型与参数覆盖
```

**依据 2 · 作者声明**：[dsh-plugins/ark-managed-agents/README.md:73-92](https://github.com/volcengine/ark-cli/blob/b16731d20d84dcd169dbf61124bc7e274132a265/dsh-plugins/ark-managed-agents/README.md#L73-L92)

需要验证的结果和账户门槛。

<details>
<summary>查看原文（20行）</summary>

```text
| Tool / 工具 | Purpose / 用途 |
|---|---|
| `ma_list_agents` | List agents in the configured Ark account / 列出账号下的 Agent |
| `ma_dispatch_task` | Dispatch a task to a specified agent / 向指定 Agent 派发任务 |
| `ma_get_status` | Poll a running task's status / 查询任务运行状态 |
| `ma_get_trajectory` | Retrieve a task's execution trajectory (thoughts, tool calls) / 获取任务执行轨迹（思考、工具调用） |
| `ma_get_result` | Retrieve a completed task's final result / 获取已完成任务的最终结果 |
| `ma_list_artifacts` | List artifacts produced by a task / 列出任务产生的产物 |
| `ma_download_artifacts` | Download task artifacts to local disk / 将任务产物下载到本地 |

`toolCallTimeoutMs` is set to 5 minutes (300000 ms) to accommodate long-running agent tasks.

工具调用超时设为 5 分钟（300000 ms），以适配长时间运行的 Agent 任务。

## Requirements / 前置条件

- DSH ≥ 0.1.0
- Node.js ≥ 22.19.0 (ships with DSH)
- A Volcengine Ark account with Managed Agents (AgentKit) enabled
- An API key with access to the AgentKit API
```

</details>

**依据 3 · 源码核查**：[dsh-plugins/ark-managed-agents/package.json:65-70](https://github.com/volcengine/ark-cli/blob/b16731d20d84dcd169dbf61124bc7e274132a265/dsh-plugins/ark-managed-agents/package.json#L65-L70)

MCP 与客户端发行出口。

```text
  "exports": {
    ".": "./lib/index.js",
    "./client": "./client/client.js",
    "./mcp-server": "./lib/mcp-server.js",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./package.json": "./package.json"
```

#### 缺口

- 未见固定版本下真实部署和团队交付记录
  **影响**：无法判断接入收益或维护负担
  **进一步探讨**：用非敏感任务逐项对照凭据作用域、流程和费用

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
