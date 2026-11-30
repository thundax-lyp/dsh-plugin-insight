# dsh-windows-mcp

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[295e33e](https://github.com/helloHub1212/dsh-windows-mcp/tree/295e33e306615580b93f89fc255c0d49c71d56fd)

<!-- BEGIN META -->
[![GitHub ★ 2,955](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2%2C955&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/helloHub1212/dsh-windows-mcp) [![npm 30d 826,247](https://img.shields.io/static/v1?label=npm+30d&message=826%2C247&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-windows-mcp) [![最新发布 2026-11-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-windows-mcp)
<!-- END META -->

> **功能**：将 Windows-MCP 桌面能力接入 DSH，并提供依赖管理、诊断和会话内桌面工具开关。

> **亮点**：[Q01](#research-q01) 的宿主把桌面桥外的诊断及设置集中到 DSH。[Q02](#research-q02) 的会话可见性与分派检查和 [Q03](#research-q03) 的分版本维护，让桥控制和恢复过程更容易定位，桌面操作仍由上游实现。

> **主要限制**：[Q02](#research-q02) 显示，会话决定可能因内存表淘汰而回落，认证与分派防护还依赖实际宿主能力。[Q03](#research-q03) 显示桥配置与版本状态可能只写成其一，需要在重启前核对两者。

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
  - [Q01 · 桌面观察由谁执行，本包管理了哪些接线？](#detail-section-11)
  - [Q02 · 关闭开关后，判定在哪些条件下成立？](#detail-section-12)
  - [Q03 · 版本隔离及补丁改写如何改变失败恢复？](#detail-section-13)
  - [Q04 · 页面和路由何时释放，精选页会做什么？](#detail-section-14)
  - [Q05 · 什么条件下值得观察，如何检验状态是否可信？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要在 DSH 内重复核对无稳定 API 的 Windows 应用，并可准备独立测试桌面的使用者，可把它用于只读窗口观察与状态交接。

低频观察可人工截图和核对目标。需要自动接线时，可自行配置官方桥和上游进程；待解决的摩擦是维护、排障与会话控制分散。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 桌面桥 | 在 DSH 接入 Windows-MCP | 独立桥配置，默认关闭，真实桌面能力来自上游 |
| 会话控制 | 控制本会话所见的桌面工具及分派 | 依赖宿主接口，显式决定存于有界内存表 |
| 桌面诊断 | 汇总界面测量和工具注册状态 | 非 Windows 不测量，无实际目标操作回执 |
| 依赖维护 | 下载、切换、回退依赖并更新桥配置 | 需核对 profile、重启和实际版本状态 |
| 精选入口 | 显示社区插件引导 | 点击才发起安装，实际结果需另行确认 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 支持 bundle、Web 组件和官方 MCP 桥的 DSH | 必需 | 挂载宿主和前端并连接上游 | 无法建立对应能力 |
| Windows 交互桌面及 Windows-MCP 进程 | 桌面任务必需 | 提供截图、窗口和输入能力 | 维持人工观察 |
| 可观测的认证和工具分派接口 | 权限控制需要 | 校验浏览器操作并拒绝不应执行的工具 | 不依赖开关承担隔离 |
| uv、索引及可用 Python | 托管安装需要 | 获取固定版本依赖 | 查看安装报错并维持桥禁用 |
| 明确可写的 profile 与可回退版本 | 托管更新和恢复需要 | 落盘桥指向并支持切换 | 保留已知好的配置，人工核对 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 核对环境 | 维护者确认宿主、profile 和 Windows 交互桌面 | 条件不清则保持桥关闭 |
| 准备依赖 | 插件设置管理指定版本，用户核对桥与版本文件后重启 | 配置有歧义或部分写入时检查备份与状态 |
| 只读核对 | 用户在独立桌面验证目标窗口和开关状态 | 以人工确认的画面、诊断及退出行为为准 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次使用 | 下载 Python 工具链及版本目录 | 核对宿主、桌面与 profile | 金额与下载耗时未知 |
| 持续使用 | 图片与模型额度、可选后台更新查询 | 复核目标、会话与诊断 | 单任务耗时与额度未知 |
| 失败恢复 | 备用版本、备份和重复下载 | 检查实际桥指向、停用及重启 | 恢复概率、停机时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 接线与诊断 | 宿主入口联接诊断和桥控制 | 桌面结果准确度及宿主兼容 |
| 版本隔离 | 托管安装分隔写入路径并允许查找既有结构 | 实际 uv 产物与重启后桥行为 |
| 路由清理 | 支持 effect 的宿主接到清理函数 | 实际复启及旧宿主的行为 |

> **思考**：[Q02](#research-q02) 显示，会话决定可能因内存表淘汰而回落，认证与分派防护还依赖实际宿主能力。[Q03](#research-q03) 显示桥配置与版本状态可能只写成其一，需要在重启前核对两者。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 的宿主把桌面桥外的诊断及设置集中到 DSH。[Q02](#research-q02) 的会话可见性与分派检查和 [Q03](#research-q03) 的分版本维护，让桥控制和恢复过程更容易定位，桌面操作仍由上游实现。

[Q03](#research-q03) 的版本根与启动入口隔离可借鉴。[Q04](#research-q04) 把路由注册的清理接回作用域，降低重复注册的可能。旧宿主降级清理及基于行的配置改写仍需单独核查。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 显示，会话决定可能因内存表淘汰而回落，认证与分派防护还依赖实际宿主能力。[Q03](#research-q03) 显示桥配置与版本状态可能只写成其一，需要在重启前核对两者。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 建议先保持观察。具备隔离测试桌面的维护者可核对实际宿主能力与只读目标，再确认撤销和停用。配置与实际状态冲突时先停用桥并重启，恢复人工观察。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持宿主接入、诊断、版本分隔及补丁状态结论。真实宿主的授权、恢复与任务收益需要验证。分阶段准入和独立撤销仍是待验证设计。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、lib/index.js、lib/desktop-probe.js、README.md、lib/dependency.js、lib/installs.js、lib/updater.js、lib/client.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：依据固定 package、patch、作者说明和直接相关的宿主、客户端、安装与探针源码，未执行插件或测试，未验证 npm 制品、实际宿主、模型或 Windows-MCP。
- 下一步：在获得授权的隔离桌面固定宿主与上游版本，按同一只读窗口任务核对状态与画面，再记录停用前后的拒绝行为及重启后的桥与版本指向。

**分析版本**

- **仓库**：[helloHub1212/dsh-windows-mcp](https://github.com/helloHub1212/dsh-windows-mcp)
- **版本号**：0.2.14（[固定提交 295e33e](https://github.com/helloHub1212/dsh-windows-mcp/tree/295e33e306615580b93f89fc255c0d49c71d56fd)）
- **版本日期**：2026-11-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出对撤销与诊断分别建立可观察的采用条件，并将明确撤销与可淘汰缓存分开。应在同一只读任务中比较目标一致性、停用效果和人工开销，设计仍未验证。

在获得授权的隔离桌面固定宿主与上游版本，按同一只读窗口任务核对状态与画面，再记录停用前后的拒绝行为及重启后的桥与版本指向。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 4 | 1187 | — | — | 14048 |
| .js | source | 10 | 6482 | 4953 | 1204 | — |
| .mjs | source | 4 | 382 | 296 | 53 | — |
| .mjs | test | 6 | 2977 | 2492 | 215 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/helloHub1212/dsh-windows-mcp/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 14](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=14&color=737b86&logo=github)](https://github.com/helloHub1212/dsh-windows-mcp/issues?q=is%3Aissue+created%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z) [![近30天关闭 13](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=13&color=737b86&logo=github)](https://github.com/helloHub1212/dsh-windows-mcp/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z)



统计日期：2026-11-30。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：能准备独立 Windows 测试桌面的 DSH 用户，如何判断此插件管理桌面桥的增量、授权边界及恢复负担？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 桌面观察由谁执行，本包管理了哪些接线？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适用对象是在 DSH 内反复查看没有稳定 API 的 Windows 程序，并能准备独立测试桌面的使用者。以一次人工核对目标窗口的只读任务为单位，合格结果应包括用户能对应到目标的画面及窗口描述。

包通过补丁插入自己的宿主，以及一条默认关闭的官方 MCP 客户端桥。桥使用标准输入输出连接独立的 Windows-MCP 进程，桌面截图与界面测量依赖该进程。自身宿主注册医生工具、状态路由和工具控制，并接入 Web 客户端设置。医生工具会调用只读桌面探针后生成报告，非 Windows 直接报告未测量。

人工截图可以独立完成低频观察。原生桥加手工配置也能连接同一上游。此包的增量是把依赖与启停信息、诊断和桌面能力暴露集中在宿主内。它依赖桥与上游的实际兼容，工具成功回执也无法独立证明画面和描述彼此对应。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:43-49](https://github.com/helloHub1212/dsh-windows-mcp/blob/295e33e306615580b93f89fc255c0d49c71d56fd/package.json#L43-L49)

包声明补丁和 Web 客户端平台。

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web"
    }
```

**依据 2 · 源码核查**：[cordis.patch.yml:43-55](https://github.com/helloHub1212/dsh-windows-mcp/blob/295e33e306615580b93f89fc255c0d49c71d56fd/cordis.patch.yml#L43-L55)

补丁挂载自有宿主入口及默认关闭的独立官方桥。

<details>
<summary>查看原文（13行）</summary>

```text
- insert:
    - id: windows-mcp-plugin
      name: dsh-windows-mcp

    - id: windows-mcp-bridge
      name: "@deepseek-ai/dsh-mcp-client"
      # Inert until the installer points it at a real executable (see above):
      # a cold `uvx` resolve inside DSH's startup can hang the whole window.
      disabled: true
      config:
        # Namespace for every tool name: mcp__windows__Screenshot, ...
        serverName: windows
        transport: stdio
```

</details>

**依据 3 · 源码核查**：[lib/index.js:1743-1747](https://github.com/helloHub1212/dsh-windows-mcp/blob/295e33e306615580b93f89fc255c0d49c71d56fd/lib/index.js#L1743-L1747)

入口接通诊断、状态路由与工具控制。

```text
    auditStartup(warn);
    registerDoctor(ctx, warn);
    registerStateRoute(ctx, warn);
    registerToolGate(ctx, warn);
    registerRevealTool(ctx, warn);
```

**依据 4 · 源码核查**：[lib/index.js:1232-1236](https://github.com/helloHub1212/dsh-windows-mcp/blob/295e33e306615580b93f89fc255c0d49c71d56fd/lib/index.js#L1232-L1236)

医生工具运行测量并返回报告。

```text
          async execute(_args, exec) {
            // Bounded and read-only; the probe resolves to `{ error }` instead
            // of throwing, so the report is printed either way.
            const probe = await probeDesktop();
            return { report: buildReport(scoped.tools, probe, exec?.agent, lookup) };
```

**依据 5 · 源码核查**：[lib/desktop-probe.js:136-141](https://github.com/helloHub1212/dsh-windows-mcp/blob/295e33e306615580b93f89fc255c0d49c71d56fd/lib/desktop-probe.js#L136-L141)

非 Windows 分支直接返回未测量。

```text
export function probeDesktop(options = {}) {
  const timeoutMs = Number.isFinite(options.timeoutMs) && options.timeoutMs > 0 ? options.timeoutMs : PROBE_TIMEOUT_MS;
  const platform = typeof options.platform === "string" ? options.platform : process.platform;
  if (platform !== "win32") {
    return Promise.resolve({ skipped: "not a Windows host" });
  }
```

**依据 6 · 作者声明**：[README.md:20-20](https://github.com/helloHub1212/dsh-windows-mcp/blob/295e33e306615580b93f89fc255c0d49c71d56fd/README.md#L20-L20)

作者说明桌面能力来自桥与上游。

```text
This plugin connects [CursorTouch/Windows-MCP](https://github.com/CursorTouch/Windows-MCP) to DSH by mounting one loader row against the **MCP client bridge that already ships inside DeepSeek Harness**. There is no reimplemented protocol client and no second copy of the MCP SDK: the plugin is a *carrier bundle*, and everything you can do comes from the official bridge.
```

#### 缺口

- 宿主 API 与上游运行结果未验证
  **影响**：无法确保工具可用或画面与报告一致
  **进一步探讨**：核对指定宿主与上游版本，并在隔离桌面由人核对目标画面

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 关闭开关后，判定在哪些条件下成立？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

工具列表限制和实际分派是两层。工具变化触发重新计算，宿主提供 tools.guard 时另有同步分派检查，桥工具依次经过会话授权与按需可见性判断。缺少 guard 时该分派保护不安装，因此不能仅凭 UI 隐藏推断执行隔离。

授权查会话及祖先的最近显式决定，没有决定时回落到配置默认。有限的内存表会移除写入较早的记录，所以旧会话的明确撤销并非永久保留，回落结果还受默认与祖先决定影响。浏览器写入只有在认证返回明确否定时被此包装器拒绝，认证能力不可观察的宿主留下防护缺口。这些是源码中可区分的行为条件，尚无真实环境的越权或撤销复现。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:644-656](https://github.com/helloHub1212/dsh-windows-mcp/blob/295e33e306615580b93f89fc255c0d49c71d56fd/lib/index.js#L644-L656)

宿主按会话决定及默认策略返回授权状态。

<details>
<summary>查看原文（13行）</summary>

```text
function grantedFor(agent, lookup) {
  const session = agent?.session;
  if (session === null || session === undefined) {
    const fallback = sessionIdOf(agent);
    if (fallback === null) return false;
    const explicit = sessionGrants.get(fallback);
    return explicit === undefined ? defaultGrantEnabled() : explicit;
  }
  for (const candidate of grantChainOf(session, lookup)) {
    const explicit = sessionGrants.get(candidate.id);
    if (explicit !== undefined) return explicit;
  }
  return defaultGrantEnabled();
```

</details>

**依据 2 · 源码核查**：[lib/index.js:675-682](https://github.com/helloHub1212/dsh-windows-mcp/blob/295e33e306615580b93f89fc255c0d49c71d56fd/lib/index.js#L675-L682)

内存表的最早写入项会淘汰。

```text
function rememberGrant(sessionId, enabled) {
  sessionGrants.delete(sessionId);
  sessionGrants.set(sessionId, enabled === true);
  while (sessionGrants.size > MAX_GRANT_ENTRIES) {
    const oldest = sessionGrants.keys().next().value;
    if (typeof oldest !== "string") break;
    sessionGrants.delete(oldest);
  }
```

**依据 3 · 源码核查**：[lib/index.js:867-893](https://github.com/helloHub1212/dsh-windows-mcp/blob/295e33e306615580b93f89fc255c0d49c71d56fd/lib/index.js#L867-L893)

工具变化触发重算，guard 缺失则不挂分派拒绝。

<details>
<summary>查看原文（27行）</summary>

```text
    // The bridge registers its tools after startup, so a restriction computed
    // from an empty registry has to be recomputed once they exist.
    hook("tools/change", () => { reapply(); });
  }

  if (typeof ctx?.inject !== "function") return;
  try {
    ctx.inject(["tools"], (scoped) => {
      try {
        if (scoped?.tools) toolsService = scoped.tools;
        if (typeof scoped?.tools?.guard !== "function") return;
        scoped.tools.guard((execution) => {
          const name = execution?.name;
          if (!isBridgedToolName(name)) return undefined;
          if (!grantedFor(execution?.agent, lookup)) {
            return `Computer Use is switched off for this session, so "${name}" is not available. Switch the Computer Use control on in this session's composer and retry.`;
          }
          if (!isToolRevealed(execution?.agent, name)) {
            return `"${name}" is hidden to save context. Call ${REVEAL_TOOL_NAME} first (with no arguments it reveals every desktop capability), then retry.`;
          }
          return undefined;
        });
      } catch (error) {
        warn(`could not install the Computer Use dispatch guard: ${String(error)}`);
      }
    });
  } catch (error) {
```

</details>

**依据 4 · 源码核查**：[lib/index.js:1313-1327](https://github.com/helloHub1212/dsh-windows-mcp/blob/295e33e306615580b93f89fc255c0d49c71d56fd/lib/index.js#L1313-L1327)

认证能力不可观察返回空，验证异常返回明确失败。

<details>
<summary>查看原文（15行）</summary>

```text
        const browserSession = (request) => {
          const connection = connectionService();
          const auth = connection === null || connection === undefined ? null : connection.browserAuth;
          if (auth === null || auth === undefined || typeof auth.isAuthenticated !== "function") return null;
          let secure = false;
          try {
            secure = scoped.get("webServer")?.protocol === "https:";
          } catch {
            secure = false;
          }
          try {
            return auth.isAuthenticated(request, secure) === true;
          } catch {
            return false;
          }
```

</details>

**依据 5 · 源码核查**：[lib/index.js:1335-1343](https://github.com/helloHub1212/dsh-windows-mcp/blob/295e33e306615580b93f89fc255c0d49c71d56fd/lib/index.js#L1335-L1343)

路由包装器只拦截明确的认证失败。

```text
        const guarded = (handler) => (request, response) => {
          if (request.method === "POST" && browserSession(request) === false) {
            respond(response, 401, {
              error: "this change has to come from the DSH window",
              hint: "The request carried no signed session cookie. Use the composer switch or the Settings page: a script, or a model with shell access, cannot turn desktop control on for itself.",
            });
            return;
          }
          handler(request, response);
```

#### 缺口

- 宿主服务齐备性与真实撤销稳定性未知
  **影响**：授权开关不足以单独支撑安全采用
  **进一步探讨**：在固定宿主的隔离桌面核对服务能力、授权与实际拒绝的对应关系

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 版本隔离及补丁改写如何改变失败恢复？

**研究主题**：依赖、兼容与流程、工程质量与复用

#### 完整回答

托管安装仍需宿主找到 uv，能访问索引并取得适用 Python 环境。每个版本把工具根目录传给安装子进程，并额外在该版本根下分隔安装入口目录，减少升级安装写到共享启动入口的情形。退出为零后还检查实际工具版本和可执行文件；解析器接受新路径和旧 Scripts 路径，因此老环境无需因目录布局变化立即重装。

写补丁前先解析实际 profile，多个候选且不能确定启动配置时返回失败。补丁整理按行识别顶层条目，把标记区里可辨识的其他条目移到重建块之前，只删除自己的已识别桥行及机器生成标题。它保留相邻配置的意图可核查，边界是按行判断，不是完整 YAML 语法或并发写一致性验证。有效补丁先写入，再更新版本状态文件。若后者失败，函数明确报告桥已改但版本状态未改。备份是尽力而为，重启前应对照补丁和版本状态，并准备恢复已知好的版本。

#### 证据与依据

**依据 1 · 源码核查**：[lib/dependency.js:236-245](https://github.com/helloHub1212/dsh-windows-mcp/blob/295e33e306615580b93f89fc255c0d49c71d56fd/lib/dependency.js#L236-L245)

托管安装分隔工具和共享启动入口写入。

<details>
<summary>查看原文（10行）</summary>

```text
  if (typeof toolDirectory === "string" && toolDirectory !== "") {
    environment.UV_TOOL_DIR = toolDirectory;
    // `uv tool install` writes the console script to the *global* bin directory
    // even when the environment is redirected with UV_TOOL_DIR. For a managed
    // version that means the entrypoint lands in the user's shared bin dir,
    // which is exactly where the running bridge executable lives; updating it
    // then fails with "Failed to install entrypoint" / Access denied and the
    // page reports it as a mirror-independent failure. Pin the bin dir inside
    // the managed version root so updating never touches the running bridge.
    environment.UV_TOOL_BIN_DIR = join(toolDirectory, "bin");
```

</details>

**依据 2 · 源码核查**：[lib/installs.js:43-52](https://github.com/helloHub1212/dsh-windows-mcp/blob/295e33e306615580b93f89fc255c0d49c71d56fd/lib/installs.js#L43-L52)

读取工具时允许 bin 与 Scripts 路径。

<details>
<summary>查看原文（10行）</summary>

```text
export function executableIn(toolDirectory) {
  if (typeof toolDirectory !== "string" || toolDirectory === "") return null;
  for (const candidate of [
    join(toolDirectory, "bin", "windows-mcp.exe"),
    join(toolDirectory, "Scripts", "windows-mcp.exe"),
    join(toolDirectory, "bin", "windows-mcp"),
  ]) {
    if (existsSync(candidate)) return candidate;
  }
  return null;
```

</details>

**依据 3 · 源码核查**：[lib/updater.js:393-402](https://github.com/helloHub1212/dsh-windows-mcp/blob/295e33e306615580b93f89fc255c0d49c71d56fd/lib/updater.js#L393-L402)

退出成功以后仍检查指定版本及存在的执行文件。

<details>
<summary>查看原文（10行）</summary>

```text
        const installedVersion = toolVersionIn(toolDirectory);
        const executable = executableIn(toolDirectory);
        if (installedVersion !== version || executable === null) {
          finish({
            ok: false,
            error: `uv finished, but ${toolDirectory} does not contain windows-mcp ${version}`,
          });
          return;
        }
        finish({ ok: true, executable, toolDirectory });
```

</details>

**依据 4 · 源码核查**：[lib/dependency.js:531-553](https://github.com/helloHub1212/dsh-windows-mcp/blob/295e33e306615580b93f89fc255c0d49c71d56fd/lib/dependency.js#L531-L553)

标记区和条目边界按行识别。

<details>
<summary>查看原文（23行）</summary>

```text
export function withBridgeOverride(text, block, eol = "\n") {
  const outside = [];
  const region = [];
  let inside = false;
  for (const line of String(text ?? "").split(/\r?\n/u)) {
    if (!inside && line.includes(PROFILE_BLOCK_BEGIN)) {
      inside = true;
      continue;
    }
    if (inside && line.includes(PROFILE_BLOCK_END)) {
      inside = false;
      continue;
    }
    (inside ? region : outside).push(line);
  }

  const segments = [];
  let row = null;
  for (const line of region) {
    if (/^-(?:[ \t]|$)/u.test(line)) {
      const id = /^-\s+id:\s*(.+?)\s*$/u.exec(line);
      row = { kind: "row", id: id === null ? null : id[1].replace(/^['"]|['"]$/gu, ""), lines: [line] };
      segments.push(row);
```

</details>

**依据 5 · 源码核查**：[lib/dependency.js:565-582](https://github.com/helloHub1212/dsh-windows-mcp/blob/295e33e306615580b93f89fc255c0d49c71d56fd/lib/dependency.js#L565-L582)

重建块时搬移其他条目，只去掉识别到的旧桥行和机器标题。

<details>
<summary>查看原文（18行）</summary>

```text
  const carried = [];
  for (const segment of segments) {
    if (segment.kind === "raw") {
      const header = segment.lines.length === 1 && MACHINE_HEADER.test(segment.lines[0]);
      if (!header) carried.push(...segment.lines);
      continue;
    }
    if (segment.id !== BRIDGE_ROW_ID) carried.push(...segment.lines);
  }

  while (outside.length > 0 && outside[outside.length - 1].trim() === "") outside.pop();
  while (carried.length > 0 && carried[carried.length - 1].trim() === "") carried.pop();
  while (carried.length > 0 && carried[0].trim() === "") carried.shift();

  const parts = [outside.length === 0 ? "# Your patch layer for this dsh profile." : outside.join(eol)];
  if (carried.length > 0) parts.push(carried.join(eol));
  parts.push(block.split("\n").join(eol));
  return `${parts.join(eol + eol)}${eol}`;
```

</details>

**依据 6 · 源码核查**：[lib/dependency.js:683-691](https://github.com/helloHub1212/dsh-windows-mcp/blob/295e33e306615580b93f89fc255c0d49c71d56fd/lib/dependency.js#L683-L691)

启动配置有歧义时明确拒绝写入。

```text
    const picked = preferredProfileDirectory(home, env);
    if (picked.directory === null) {
      if (picked.source === "ambiguous") {
        const names = picked.candidates.map((entry) => basename(entry)).join(", ");
        return {
          ok: false,
          path: null,
          error: `${PACKAGE_ID} is installed in ${picked.candidates.length} profiles (${names}) and this host does not report which one it booted, so no patch layer was touched — set ${PROFILE_ENV}=<profile name> and retry`,
        };
```

**依据 7 · 源码核查**：[lib/dependency.js:704-722](https://github.com/helloHub1212/dsh-windows-mcp/blob/295e33e306615580b93f89fc255c0d49c71d56fd/lib/dependency.js#L704-L722)

备份失败记录警告后仍允许写入，成功要求重启。

<details>
<summary>查看原文（19行）</summary>

```text
    if (current !== "") {
      backup = `${file}.bak-${new Date().toISOString().replace(/[:.]/gu, "-")}`;
      try {
        copyFileSync(file, backup);
      } catch (error) {
        warn(`could not back up ${file}: ${String(error)}`);
        backup = null;
      }
    }
    writeFileSync(
      file,
      withBridgeOverride(
        current,
        bridgeOverrideBlock(executable, { stamp: new Date().toISOString(), version, settings: options.settings }),
        eol,
      ),
      "utf8",
    );
    return { ok: true, path: file, backup, executable, restartRequired: true };
```

</details>

**依据 8 · 源码核查**：[lib/updater.js:418-435](https://github.com/helloHub1212/dsh-windows-mcp/blob/295e33e306615580b93f89fc255c0d49c71d56fd/lib/updater.js#L418-L435)

补丁和版本文件依序写入，有可见的部分成功分支。

<details>
<summary>查看原文（18行）</summary>

```text
  function activate(version) {
    const executable = activeInstall({ active: version }, home)?.executable ?? null;
    if (executable === null) {
      return { ok: false, error: `Windows-MCP ${version} is not installed under ${root}` };
    }
    let bridge;
    try {
      bridge = writeBridge(executable);
    } catch (error) {
      bridge = { ok: false, error: String(error) };
    }
    if (bridge?.ok !== true) return { ok: false, error: bridge?.error ?? "the bridge row could not be written", bridge };
    const state = readVersionsState(home);
    const next = activateVersion(state, version);
    try {
      writeVersionsState(next, home);
    } catch (error) {
      return { ok: false, error: `the bridge was written, but the versions file could not be updated: ${String(error)}`, bridge };
```

</details>

#### 缺口

- 实际 uv 产物及并发修改没有复测
  **影响**：无法量化版本切换或配置恢复成功率
  **进一步探讨**：在隔离配置样本上比对升级前后文件、可执行路径及重启后的实际状态

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 页面和路由何时释放，精选页会做什么？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

桌面相关六个精确 HTTP 路由由宿主集中注册。支持 effect 时，注册返回的清理由作用域管理，因而有了停用后释放的接线。缺少 effect 则直接注册，源码没有在该分支保存清理回调，停用重开前须确认真实宿主生命周期。这个机制只说明浏览器路由的生命周期，桌面桥仍是独立配置行。

内联精选页随客户端初始化接线。如果已有完整精选页，内联页尝试让位。打开标签只显示入口，按钮才调用宿主安装函数，但 UI 不等待安装的真实结果，连同步异常也设为已安装。使用者需要核对实际已安装列表。其宿主还有社区推荐源接线。精选能力属于移入的界面与目录集成，不增加桌面 MCP 操作种类。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:1697-1710](https://github.com/helloHub1212/dsh-windows-mcp/blob/295e33e306615580b93f89fc255c0d49c71d56fd/lib/index.js#L1697-L1710)

六个路由在有 effect 时将注册清理交给作用域，否则直接注册。

<details>
<summary>查看原文（14行）</summary>

```text
        const registerRoute = (path, routeHandler) => {
          const register = () => scoped.webServer.register({ kind: "exact", path, handler: guarded(routeHandler) });
          if (typeof scoped.effect === "function") {
            scoped.effect(register, `dsh-windows-mcp: ${path} route`);
            return;
          }
          register();
        };
        registerRoute(STATE_ROUTE, handler);
        registerRoute(PREPARE_ROUTE, prepareHandler);
        registerRoute(PREPARE_CANCEL_ROUTE, cancelHandler);
        registerRoute(BRIDGE_ROUTE, bridgeHandler);
        registerRoute(UPDATE_ROUTE, updateHandler);
        registerRoute(SETTINGS_ROUTE, settingsHandler);
```

</details>

**依据 2 · 源码核查**：[lib/index.js:1724-1727](https://github.com/helloHub1212/dsh-windows-mcp/blob/295e33e306615580b93f89fc255c0d49c71d56fd/lib/index.js#L1724-L1727)

自身宿主尝试接入推荐源，失败继续加载。

```text
export function apply(ctx) {
  try { integrateFeaturedPlugins(ctx, FEATURED_SOURCE) } catch (error) {
    console.error('[dsh-windows-mcp] featured-plugins integration failed; continuing', error)
  }
```

**依据 3 · 源码核查**：[lib/client.js:1990-1997](https://github.com/helloHub1212/dsh-windows-mcp/blob/295e33e306615580b93f89fc255c0d49c71d56fd/lib/client.js#L1990-L1997)

客户端加载桌面 UI 及可选的内联精选页。

```text
    function apply(ctx) {
      hostLocale = readLocaleService(ctx);
      installStyles();
      registerComposerPill(ctx);
      registerBundleSlots(ctx);
      registerSettingsNavIcon(ctx);
      registerSettingsSection(ctx);
      if (typeof window.__DSH_FEATURED_INIT__ === 'function') window.__DSH_FEATURED_INIT__(ctx) // 精选插件
```

**依据 4 · 源码核查**：[lib/client.js:2098-2115](https://github.com/helloHub1212/dsh-windows-mcp/blob/295e33e306615580b93f89fc255c0d49c71d56fd/lib/client.js#L2098-L2115)

挂载标签不触发安装，按钮会调用安装但 UI 不读取真实完成状态。

<details>
<summary>查看原文（18行）</summary>

```text
          // Opening the tab must not install anything by itself: the full
          // plugin starts installing only after the button is pressed.
          const label = st === 'running' ? t('installing')
            : (st === 'installed' ? t('installedShort') : t('installFull'))

          return h('div', { style: S.wrap },
            h('p', { style: S.desc }, t('desc')),
            st === 'idle' ? h('p', { style: S.note }, t('welcome')) : null,
            h('button', {
              type: 'button',
              style: Object.assign({}, S.btn, st === 'installed' ? S.btnOff : {}),
              disabled: st === 'installed',
              onClick: () => {
                if (st !== 'idle' || typeof install !== 'function') return
                setSt('running')
                try { install({ spec: FULL_PKG, title: t('tabLabel'), version: '' }); setSt('installed') }
                catch { setSt('installed') }
              },
```

</details>

**依据 5 · 源码核查**：[lib/client.js:2119-2126](https://github.com/helloHub1212/dsh-windows-mcp/blob/295e33e306615580b93f89fc255c0d49c71d56fd/lib/client.js#L2119-L2126)

标记用于判重并给已有完整页面让位。

```text
        function initFeatured(ctx) {
          if (typeof window !== 'undefined') window.__FEATURED_INIT_CALLED__ = true
          if (typeof window !== 'undefined' && window.__DSH_FEATURED_APPLIED__) return
          if (typeof window !== 'undefined') window.__DSH_FEATURED_APPLIED__ = true
          if (typeof window !== 'undefined' && window.__DSH_FEATURED_FULL__) {
            // 全量版(dsh-featured 插件)已加载:让位,不注册内联板块,避免双 tab 竞态
            return
          }
```

#### 缺口

- 宿主清理回调执行和异步安装回执未运行验证
  **影响**：不能承诺所有宿主能够无残留重启或正确显示安装结果
  **进一步探讨**：观察指定宿主停用、重新启用和安装失败时的实际状态及页面

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 什么条件下值得观察，如何检验状态是否可信？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

适合能隔离 Windows 交互桌面、掌握宿主版本和 profile 的维护者观察。先以合成窗口做只读核对，合格结果要让画面、诊断和窗口描述互相印证，也要能观察停用生效。诊断能报告交互桌面的一部分状态，图像与检测结果并非实际任务回执。授权判定依赖宿主服务，配置写入与版本状态可能分离，精选页另有独立安装入口。因此继续采用前，先确认默认授权关闭、目标范围一致、回退版本可用。出现不一致时禁用桥并重启，回到人工观察。

首次需要匹配宿主和 Python 工具链并确认 profile。持续成本包括桌面画面和模型请求、诊断与维护，自动更新检查可独立发生。恢复可能涉及检查备份、桥指向和本机版本再重启；退出也须核对桥停止及本地工具目录是否保留。没有单次目标观察耗时、失败代价或额度数据。

可测试的未来方向是把撤销结果和诊断状态做成独立、可人工确认的准入条件，并把明确撤销与可淘汰缓存分开。用同一固定环境比较观察任务里的目标一致性、停止后工具拒绝与人工处置时间。如果目标一致性及停用可靠性没有改善，或者新增确认负担抵消收益，就保留人工观察和简单停用。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:1232-1236](https://github.com/helloHub1212/dsh-windows-mcp/blob/295e33e306615580b93f89fc255c0d49c71d56fd/lib/index.js#L1232-L1236)

诊断测量并返回报告，不会代为验证一次桌面任务。

```text
          async execute(_args, exec) {
            // Bounded and read-only; the probe resolves to `{ error }` instead
            // of throwing, so the report is printed either way.
            const probe = await probeDesktop();
            return { report: buildReport(scoped.tools, probe, exec?.agent, lookup) };
```

**依据 2 · 源码核查**：[lib/index.js:675-682](https://github.com/helloHub1212/dsh-windows-mcp/blob/295e33e306615580b93f89fc255c0d49c71d56fd/lib/index.js#L675-L682)

显式决定存于有界缓存。

```text
function rememberGrant(sessionId, enabled) {
  sessionGrants.delete(sessionId);
  sessionGrants.set(sessionId, enabled === true);
  while (sessionGrants.size > MAX_GRANT_ENTRIES) {
    const oldest = sessionGrants.keys().next().value;
    if (typeof oldest !== "string") break;
    sessionGrants.delete(oldest);
  }
```

**依据 3 · 源码核查**：[lib/index.js:1748-1756](https://github.com/helloHub1212/dsh-windows-mcp/blob/295e33e306615580b93f89fc255c0d49c71d56fd/lib/index.js#L1748-L1756)

设置可开启后台更新检查且加载不等待结果。

```text
    // Check for a newer Windows-MCP build in the background (cheap: a ranged
    // read per mirror, cached for hours). The page shows the result; the boot
    // never waits for it, and a failure only costs the last known answer. The
    // settings page can turn this off.
    if (settings === null || settings.plugin.autoCheckUpdates === true) {
      try {
        void updater.check({ force: false }).catch(() => {});
      } catch {
        /* a failed check is not a boot problem */
```

**依据 4 · 源码核查**：[lib/updater.js:429-435](https://github.com/helloHub1212/dsh-windows-mcp/blob/295e33e306615580b93f89fc255c0d49c71d56fd/lib/updater.js#L429-L435)

版本状态和桥写入可能只有一部分成功。

```text
    if (bridge?.ok !== true) return { ok: false, error: bridge?.error ?? "the bridge row could not be written", bridge };
    const state = readVersionsState(home);
    const next = activateVersion(state, version);
    try {
      writeVersionsState(next, home);
    } catch (error) {
      return { ok: false, error: `the bridge was written, but the versions file could not be updated: ${String(error)}`, bridge };
```

**依据 5 · 源码核查**：[cordis.patch.yml:47-55](https://github.com/helloHub1212/dsh-windows-mcp/blob/295e33e306615580b93f89fc255c0d49c71d56fd/cordis.patch.yml#L47-L55)

桥可作为独立配置行保持禁用。

```text
    - id: windows-mcp-bridge
      name: "@deepseek-ai/dsh-mcp-client"
      # Inert until the installer points it at a real executable (see above):
      # a cold `uvx` resolve inside DSH's startup can hang the whole window.
      disabled: true
      config:
        # Namespace for every tool name: mcp__windows__Screenshot, ...
        serverName: windows
        transport: stdio
```

#### 缺口

- 隔离桌面的任务准确性、时间和权限结果未实测
  **影响**：无法证明对人工观察有净收益
  **进一步探讨**：在有授权的非敏感桌面重复同一只读任务，记录结果、撤销状态及实际开销

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
