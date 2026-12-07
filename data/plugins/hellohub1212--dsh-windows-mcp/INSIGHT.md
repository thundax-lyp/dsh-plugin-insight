# dsh-windows-mcp

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[334506b](https://github.com/helloHub1212/dsh-windows-mcp/tree/334506b259653eb93eeeec3c5c1652a31441acd5)

<!-- BEGIN META -->
[![GitHub ★ 3,381](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3%2C381&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/helloHub1212/dsh-windows-mcp) [![npm 30d 826,247](https://img.shields.io/static/v1?label=npm+30d&message=826%2C247&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-windows-mcp) [![最新发布 2026-11-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-windows-mcp)
<!-- END META -->

> **功能**：将 Windows-MCP 桌面工具接入 DeepSeek Harness，提供依赖维护、窗口诊断和会话内工具开关。

> **亮点**：模型的工具可见性与宿主分派保护在源码中有独立接线，新版统一使用宿主可以限制的工具目录，有助于核对暴露状态。[Q02](#research-q02) 启动快照与有效 profile 分开报告后，可区分待重启配置、已安装版本和实际运行的 bridge。[Q03](#research-q03)

> **主要限制**：可见性只是一层。宿主的浏览器认证和执行 guard 能力必须各自核实，而会话决定有容量上限。[Q02](#research-q02) 部分失败也可能使有效配置和活动版本状态不一致。[Q03](#research-q03)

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
  - [Q01 · 谁执行窗口观察，插件提供了哪些接线？](#detail-section-11)
  - [Q02 · 工具不可见和工具不可执行分别由谁保证？](#detail-section-12)
  - [Q03 · 为什么配置、版本和运行状态可能不同步？](#detail-section-13)
  - [Q04 · Web 设置和精选入口按什么时机接入及释放？](#detail-section-14)
  - [Q05 · 哪种隔离观察值得投入，怎样验证与退出？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：能隔离交互桌面的 DSH 维护者，可在一个会话里核对缺少稳定 API 的 Windows 应用窗口。[Q01](#research-q01)

低频可直接手工截图。采用既有宿主桥并手工配置也可连接上游，但依赖版本、观察回执和会话开关需要额外安排。[Q01](#research-q01)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 桌面桥接 | 将上游工具交给 DSH | 取决于实际 Windows 窗口和宿主桥 |
| 只读诊断 | 确认桥和窗口环境 | 不代表任务完成 |
| 会话控制 | 控制模型是否可见及分派工具 | 取决于宿主权限服务 |
| 版本及配置管理 | 检查当前 bridge 的目标 | 配置和活动版本需要分别确认 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Windows 交互桌面 | 实际窗口观察需要 | 截图及界面上下文 | 环境不可测量，无法完成任务 |
| DSH 官方 MCP bridge 和上游工具 | 桌面桥需要 | stdio 转发工具 | 诊断可见但桌面工具未启动 |
| 支持会话认证与分派检查的宿主 | 采用前需要核验 | 约束设置和运行授权 | 不能依赖 UI 状态做隔离 |
| 可访问的安装制品与工具链 | 安装维护需要 | 准备固定上游版本 | 应保持未启用状态核对原因 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备隔离桌面 | 维护者确认宿主、profile 与独立窗口 | 能回读实际启动配置 |
| 确认许可范围 | 维护者复核工具与执行控制 | 无许可时能够看到明确拒绝 |
| 进行只读观察 | 使用者核对画面、窗口和回执 | 三者对应同一对象 |
| 退出 | 维护者停用测试桥并核对状态 | 安全回到人工观察 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 制品下载及本机工具链资源量未知 | 配置独立桌面与宿主控制 | 需要适配 Windows 和 DSH |
| 持续使用 | 截图、模型和检查的用量未知 | 核对目标窗口与许可 | 背景检查独立发生 |
| 失败恢复 | 可能重新拉取适配版本 | 查看桥、版本状态和重启结果 | 部分失败需人工核对 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 诊断定位 | 区分缺 bridge、环境不可测和配置变化 | Windows 宿主成功率 |
| 会话授权 | 可见性与分派可分开诊断 | 停用可靠性和不同版本兼容 |
| 观察交接 | 工具与配置入口集中在 DSH | 相对人工截图的误判与耗时 |

> **思考**：可见性只是一层。宿主的浏览器认证和执行 guard 能力必须各自核实，而会话决定有容量上限。[Q02](#research-q02) 部分失败也可能使有效配置和活动版本状态不一致。[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：模型的工具可见性与宿主分派保护在源码中有独立接线，新版统一使用宿主可以限制的工具目录，有助于核对暴露状态。[Q02](#research-q02) 启动快照与有效 profile 分开报告后，可区分待重启配置、已安装版本和实际运行的 bridge。[Q03](#research-q03)

同一宿主工具视图同时用作限制校验和诊断输入，减少因 API 迁移误报空目录。保存启动配置快照让设置明确区分写入和已生效。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

可见性只是一层。宿主的浏览器认证和执行 guard 能力必须各自核实，而会话决定有容量上限。[Q02](#research-q02) 部分失败也可能使有效配置和活动版本状态不一致。[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用非敏感的隔离 Windows 测试桌面做只读观察。检查默认关闭时不会分派，并核对允许后观察到的窗口与任务目标。发生不一致时停用测试桥，确认宿主退出后回到人工观察。[Q02](#research-q02) [Q03](#research-q03) [Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持桥、诊断及会话控制机制。宿主版本间的授权效果和业务收益尚待复验。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、lib/index.js、lib/desktop-probe.js、CHANGELOG.md、lib/updater.js、lib/dependency.js、lib/client.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查宿主桥接、状态与授权层，以及只读窗口诊断。未运行目标代码、未连接真实桌面或测试宿主。
- 下一步：在同一隔离窗口分别记录手工与 DSH 回执，使用固定宿主核对可见性、明确拒绝、实际桥和版本状态。

**分析版本**

- **仓库**：[helloHub1212/dsh-windows-mcp](https://github.com/helloHub1212/dsh-windows-mcp)
- **版本号**：0.2.19（[固定提交 334506b](https://github.com/helloHub1212/dsh-windows-mcp/tree/334506b259653eb93eeeec3c5c1652a31441acd5)）
- **版本日期**：2026-12-05（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

待验证的是分别呈现撤销回执、宿主工具可见性和目标窗口身份，能否减少普通用户误判。按 [Q05](#research-q05) 对照两类状态界面，误判或处置负担不降即放弃该设计。

在同一隔离窗口分别记录手工与 DSH 回执，使用固定宿主核对可见性、明确拒绝、实际桥和版本状态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 4 | 1263 | — | — | 14983 |
| .js | source | 10 | 6801 | 5179 | 1283 | — |
| .mjs | source | 4 | 382 | 296 | 53 | — |
| .mjs | test | 6 | 3308 | 2776 | 231 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/helloHub1212/dsh-windows-mcp/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 19](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=19&color=737b86&logo=github)](https://github.com/helloHub1212/dsh-windows-mcp/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 17](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=17&color=737b86&logo=github)](https://github.com/helloHub1212/dsh-windows-mcp/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：能隔离 Windows 交互桌面的 DSH 维护者，能否把只读窗口观察与诊断放到同一工作流，并证实会话许可、配置和实际桥状态一致？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 谁执行窗口观察，插件提供了哪些接线？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

有些 Windows 应用缺少便于查询的 API。需要反复查看这类窗口、并能准备独立交互桌面的维护者，可以把 DSH 会话内的一次只读观察当成测试任务。包通过补丁分别挂载本地配置诊断模块与 DSH 自带的官方 MCP bridge；后者通过 stdio 连接独立 Windows-MCP 子进程，启动时默认禁用。窗口截图和 UI Automation 由上游进程实现。插件的实际增量是把安装准备、诊断和会话控制集中到 DSH，无需用户把每段诊断手工接起来。医生工具的只读探针可以测量窗口枚举和缩放，失败会被解释为不可测量或异常。人工截图仍是低频观察的简洁方案；在真实窗口上还需核对截图、窗口描述和任务对象的一致性。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:2-20](https://github.com/helloHub1212/dsh-windows-mcp/blob/334506b259653eb93eeeec3c5c1652a31441acd5/package.json#L2-L20)

作者用途、双端入口与制品范围

<details>
<summary>查看原文（19行）</summary>

```text
  "name": "dsh-windows-mcp",
  "version": "0.2.19",
  "description": "Windows desktop automation for DeepSeek Harness — plugs CursorTouch/Windows-MCP (screenshot, UI automation, input, clipboard, processes, registry) into DSH through the official MCP client bridge.",
  "license": "MIT",
  "author": "dsh-windows-mcp contributors",
  "type": "module",
  "main": "./lib/index.js",
  "exports": {
    ".": "./lib/index.js",
    "./client": "./lib/client.js",
    "./package.json": "./package.json"
  },
  "files": [
    "lib",
    "cordis.patch.yml",
    "README.md",
    "README.zh.md",
    "CHANGELOG.md",
    "LICENSE"
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:43-55](https://github.com/helloHub1212/dsh-windows-mcp/blob/334506b259653eb93eeeec3c5c1652a31441acd5/cordis.patch.yml#L43-L55)

挂载诊断模块与默认关闭的官方 stdio bridge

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

**依据 3 · 源码核查**：[lib/index.js:1887-1908](https://github.com/helloHub1212/dsh-windows-mcp/blob/334506b259653eb93eeeec3c5c1652a31441acd5/lib/index.js#L1887-L1908)

宿主管理器、诊断、设置路由和工具控制接线

<details>
<summary>查看原文（22行）</summary>

```text
    settings = readSettings(stateDirectory);
    bootPatchText = effectivePatchSource().text;
    updater = createUpdater({
      warn,
      resolver: which,
      pinned: windowsMcpVersionPin(readText(patchPath)),
      preferredMirror: () => (settings === null ? "auto" : settings.plugin.preferredMirror),
      writeBridge: (executable) =>
        writeBridgeOverride(executable, {
          warn,
          version: selfVersion(),
          settings: settings === null ? null : bridgeSettingsOf(settings),
        }),
    });
    auditStartup(warn);
    registerDoctor(ctx, warn);
    registerStateRoute(ctx, warn);
    registerToolGate(ctx, warn);
    registerRevealTool(ctx, warn);
    // Check for a newer Windows-MCP build in the background (cheap: a ranged
    // read per mirror, cached for hours). The page shows the result; the boot
    // never waits for it, and a failure only costs the last known answer. The
```

</details>

**依据 4 · 源码核查**：[lib/desktop-probe.js:1-18](https://github.com/helloHub1212/dsh-windows-mcp/blob/334506b259653eb93eeeec3c5c1652a31441acd5/lib/desktop-probe.js#L1-L18)

只读、有限时长的 Windows 环境诊断边界

<details>
<summary>查看原文（18行）</summary>

```text
/**
 * Live desktop probes for `windows_mcp_doctor`.
 *
 * The configuration checks in `lib/index.js` cannot see the failure this module
 * exists for: upstream Windows-MCP can report every tool call as successful
 * while its UI Automation state is empty, so `Snapshot` prints "No windows
 * found" and `Move`/`Click` do nothing. The only honest way to separate that
 * from an installation problem is to measure the session directly:
 *
 * - how many top-level windows UI Automation can enumerate (the empty list is
 *   the known symptom of upstream CursorTouch/Windows-MCP#607), and
 * - the display scale, because the same upstream issue divides absolute
 *   coordinates by it on high-DPI setups.
 *
 * Everything here is read-only, best effort and bounded: a fixed PowerShell
 * script, no interpolation, a hard timeout, and a probe that resolves to an
 * error description instead of throwing. A host without PowerShell simply gets
 * "not measured".
```

</details>

#### 缺口

- 未实测固定版本 Windows UIA 与截图一致性。
  **影响**：诊断可辨别问题所在层，不能代替目标窗口交接。
  **进一步探讨**：在无敏感信息的测试窗口比较手工截图、窗口描述和医生工具回执。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 工具不可见和工具不可执行分别由谁保证？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

会话写入决定由宿主浏览器会话认定，工具可见性由 agent 范围限制接管，支持分派 guard 的宿主另有执行检查。新版优先读取宿主工具运行时与 restrict 同口径的可限制项目录，旧 API 经兼容分支读取；运行时完全不可观察时，医生与能力列表保留未知，不能从看不见直接推断桥没注册。同样，工具晚注册后会重算限制。会话允许或拒绝决定有容量上限，并会向祖先或默认决定回落；明确撤销无法只凭表象当作永久的防护。浏览器认证和分派 guard 的实际存在是采用硬条件，源码显示缺少它们时无法建立同等保障。应按固定宿主分别检查开关状态、工具可见性和明确拒绝的审计结果。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:797-832](https://github.com/helloHub1212/dsh-windows-mcp/blob/334506b259653eb93eeeec3c5c1652a31441acd5/lib/index.js#L797-L832)

新版从宿主承认的限制范围读取工具名，保持旧接口兼容

<details>
<summary>查看原文（36行）</summary>

```text

  /**
   * Global tools this build is willing to restrict for this agent.
   *
   * `restrict()` validates its names against `view(scope).restrictableNames`,
   * so taking the candidates from that same view cannot produce an unknown
   * name — and it keeps working on 0.2.3, where `schemas()` is gone from the
   * public surface (registry migration guide). An empty answer here used to
   * mean "hide nothing", so every spelling is probed before giving up.
   */
  function restrictableFor(agent) {
    const candidates = [];
    try {
      const scoped = agent?.ctx?.get?.("tools") ?? agent?.ctx?.tools;
      if (scoped !== null && scoped !== undefined) candidates.push(scoped);
    } catch {
      /* fall through to the global service */
    }
    const service = serviceOf();
    if (service !== null && service !== undefined) candidates.push(service);

    for (const candidate of candidates) {
      try {
        if (typeof candidate.view !== "function") continue;
        const view = candidate.view(agent);
        const names = view?.restrictableNames;
        if (names instanceof Set) return [...names];
        if (Array.isArray(names)) return names.filter((name) => typeof name === "string");
      } catch {
        /* try the next candidate */
      }
    }

    const entries = toolEntries(service, agent);
    if (entries === null) return null;
    return entries.map(toolNameOf).filter((name) => name !== null);
```

</details>

**依据 2 · 源码核查**：[lib/index.js:699-744](https://github.com/helloHub1212/dsh-windows-mcp/blob/334506b259653eb93eeeec3c5c1652a31441acd5/lib/index.js#L699-L744)

会话决定向祖先或默认回落，内存决定有限

<details>
<summary>查看原文（46行）</summary>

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
}

/** The grant for one session id, which is what the pill asks the route about. */
function grantedForSessionId(sessionId, lookup) {
  if (typeof sessionId !== "string" || sessionId === "") return false;
  const session = lookup(sessionId);
  if (session === null || session === undefined) {
    const explicit = sessionGrants.get(sessionId);
    return explicit === undefined ? defaultGrantEnabled() : explicit;
  }
  return grantedFor({ session }, lookup);
}

/**
 * Record one session's decision. Re-inserting keeps the map in
 * least-recently-written order and the bound keeps a page that mints session ids
 * from turning the route into a memory amplifier.
 */
function rememberGrant(sessionId, enabled) {
  sessionGrants.delete(sessionId);
  sessionGrants.set(sessionId, enabled === true);
  while (sessionGrants.size > MAX_GRANT_ENTRIES) {
    const oldest = sessionGrants.keys().next().value;
    if (typeof oldest !== "string") break;
    sessionGrants.delete(oldest);
  }
}

/** How many bridged desktop tools this scope can currently see, or null. */
function bridgedToolCount(tools) {
  const inventory = toolInventory(tools);
  return inventory === null ? null : inventory.bridged.length;
}
```

</details>

**依据 3 · 源码核查**：[lib/index.js:949-955](https://github.com/helloHub1212/dsh-windows-mcp/blob/334506b259653eb93eeeec3c5c1652a31441acd5/lib/index.js#L949-L955)

步前与工具变化时重新应用限制

```text
    hook("agent/pre-step", async (payload, next) => {
      try { applyToAgent(payload?.agent); } catch { /* a gate failure must never break the step */ }
      return typeof next === "function" ? next() : undefined;
    });
    // The bridge registers its tools after startup, so a restriction computed
    // from an empty registry has to be recomputed once they exist.
    hook("tools/change", () => { reapply(); });
```

**依据 4 · 源码核查**：[lib/index.js:960-976](https://github.com/helloHub1212/dsh-windows-mcp/blob/334506b259653eb93eeeec3c5c1652a31441acd5/lib/index.js#L960-L976)

宿主有分派 guard 时另装执行保护

<details>
<summary>查看原文（17行）</summary>

```text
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
```

</details>

**依据 5 · 源码核查**：[lib/index.js:1412-1434](https://github.com/helloHub1212/dsh-windows-mcp/blob/334506b259653eb93eeeec3c5c1652a31441acd5/lib/index.js#L1412-L1434)

诊断保留浏览器认证能力不可观察状态

<details>
<summary>查看原文（23行）</summary>

```text
        /** Whether the cookie gate can be enforced here, for the doctor and the page. */
        const gateState = () => {
          const found = connectionService();
          const auth = found === null ? null : found.browserAuth;
          const enforced = auth !== null && auth !== undefined && typeof auth.isAuthenticated === "function";
          return { cookie: enforced ? "enforced" : "unobservable" };
        };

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

**依据 6 · 作者声明**：[CHANGELOG.md:11-21](https://github.com/helloHub1212/dsh-windows-mcp/blob/334506b259653eb93eeeec3c5c1652a31441acd5/CHANGELOG.md#L11-L21)

作者记录新版工具注册表迁移及医生面板表现

<details>
<summary>查看原文（11行）</summary>

```text
- **Lazy tools hides the bridged schemas again on DSH 0.2.3.** The tool
  registry dropped `schemas()` from its public surface; the gate read names
  through that call, so a missing method turned into an empty deny list and all
  eighteen `mcp__windows__*` definitions were sent with the first request. The
  deny list now comes from `view(scope).restrictableNames` — the same view
  `restrict()` validates against — with `definitions()`/`schemas()` as fallbacks,
  so old and new builds are both gated.
- **`doctor` and `windows_desktop` survive the same rename.** The registry probe
  moved into one helper; the tool count and the capability dump no longer read
  as zero when a build stops exposing `schemas()`, and a runtime that offers
  neither spelling says so instead of reporting nothing registered.
```

</details>

#### 缺口

- 缺少真实宿主的撤销和认证回归记录。
  **影响**：UI 不显示工具不足以验收会话授权。
  **进一步探讨**：在授权的隔离环境确认一次明确拒绝、一次会话撤销，并核查两个状态层均收敛。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 为什么配置、版本和运行状态可能不同步？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

包内 carrier 和目标 profile 的有效配置承担不同职能；医生优先报告所选 profile 的配置来源，未发现可识别的层时会说明回退依据，并指出行仍被停用或参数不能启动的情况。设置的待重启状态以本次启动时捕获的有效配置为基准，使新写入配置与运行中 bridge 区分。版本维护在独立目录找可执行目标，先改 bridge，后更新活动版本文件，因此后一步失败仍可能留下新的启动配置。回滚只在存在此前版本时可走同一个激活路径，也有相同的状态分离窗口。写标记段时只按可辨识的条目移除自己的 bridge，源码确有保留其他条目的处理，但本轮没有并发写或任意配置结构下的一致性证据。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:367-390](https://github.com/helloHub1212/dsh-windows-mcp/blob/334506b259653eb93eeeec3c5c1652a31441acd5/lib/index.js#L367-L390)

医生与启动状态使用可识别的 profile 层

<details>
<summary>查看原文（24行）</summary>

```text
 * The patch DSH actually merges at boot: the profile layer, which is where the
 * machine block lives. Reading the carrier instead made the Settings page
 * compare the user's values against a file nothing writes and report "restart
 * to apply" forever, and made `doctor` print rows that were not in effect.
 * @returns `{ path, text, profile }`; falls back to the carrier when no profile
 *   patch exists or it has no machine block yet.
 */
function effectivePatchSource() {
  const carrier = { path: patchPath, text: readText(patchPath), profile: null, reason: "no-profile", candidate: null };
  let picked = null;
  try {
    picked = preferredProfileDirectory(stateDirectory);
  } catch {
    picked = null;
  }
  if (picked === null || typeof picked.directory !== "string" || picked.directory === "") return carrier;
  const profilePath = join(picked.directory, "cordis.patch.yml");
  const text = readText(profilePath);
  if (text === null) return { ...carrier, reason: "no-profile-file", candidate: profilePath };
  if (!text.includes(PROFILE_BLOCK_BEGIN)) return { ...carrier, reason: "no-marker", candidate: profilePath };
  return { path: profilePath, text, profile: picked.directory, reason: "profile", candidate: profilePath };
}

const STATE_ROUTE = "/dsh-windows-mcp/state";
```

</details>

**依据 2 · 源码核查**：[lib/index.js:1218-1242](https://github.com/helloHub1212/dsh-windows-mcp/blob/334506b259653eb93eeeec3c5c1652a31441acd5/lib/index.js#L1218-L1242)

报告指出来源回退与不能启动的已知情况

<details>
<summary>查看原文（25行）</summary>

```text
  lines.push(`effective rows from ${source.path}:`);
  if (source.profile === null) {
    const why =
      source.reason === "no-marker"
        ? `the profile patch at ${source.candidate} has no machine-written marker, so rows outside it are ignored`
        : source.reason === "no-profile-file"
          ? `there is no profile patch at ${source.candidate}`
          : "no profile directory could be resolved";
    lines.push(`  (no profile layer is in effect — ${why}; the rows below are the carrier defaults)`);
    if (source.reason === "no-marker") {
      advice.push(
        "A profile patch exists but has no machine-written marker, so a hand-written bridge row in it is ignored. Write the row from Settings → Desktop, or wrap it in `# >>> dsh-windows-mcp ...` / `# <<< dsh-windows-mcp <<<`.",
      );
    }
  }
  lines.push(block === null ? "  (cordis.patch.yml missing or has no windows-mcp-bridge row!)" : block);
  if (block === null) {
    advice.push("cordis.patch.yml is missing or corrupt — reinstall the plugin package.");
  } else if (/^\s*disabled:\s*true\b/mu.test(block)) {
    advice.push("The effective bridge row still says `disabled: true`, so DSH never starts the bridge. Install the dependency from Settings → Desktop, then restart.");
  } else if (/-m["']?\s*,?\s*["']?stdio/iu.test(block)) {
    advice.push(
      "The bridge `args` pass `-m stdio`; `windows-mcp serve` accepts `--transport stdio` and exits immediately on `-m`, which looks exactly like `0 bridged`. Fix the row in Settings → Desktop.",
    );
  }
```

</details>

**依据 3 · 源码核查**：[lib/index.js:1470-1488](https://github.com/helloHub1212/dsh-windows-mcp/blob/334506b259653eb93eeeec3c5c1652a31441acd5/lib/index.js#L1470-L1488)

以启动时快照核对环境是否需重启

<details>
<summary>查看原文（19行）</summary>

```text
         * Settings plus what the profile patch actually says: the two only
         * match after a restart, because the MCP client reads its row at boot.
         */
        const settingsView = () => {
          const current = settings === null ? normalizeSettings(null).settings : settings;
          // The running bridge read its row at boot. Comparing the stored
          // settings with that snapshot is what "restart to apply" means;
          // comparing against the file would hide a pending restart because the
          // write already changed the file.
          const bootText = bootPatchText === null ? effectivePatchSource().text : bootPatchText;
          const applied = bridgeSettingsMatch(current, bootText);
          return {
            settings: current,
            // The page offers Restore defaults, so it needs the values to restore.
            defaults: defaultSettings(),
            bridge: readBridgeSettings(effectivePatchSource().text),
            applied,
            restartRequired: !applied,
            pluginVersion: selfVersion(),
```

</details>

**依据 4 · 源码核查**：[lib/updater.js:418-438](https://github.com/helloHub1212/dsh-windows-mcp/blob/334506b259653eb93eeeec3c5c1652a31441acd5/lib/updater.js#L418-L438)

先写桥再更新活动版本状态并暴露部分失败

<details>
<summary>查看原文（21行）</summary>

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
    }
    installState.bridge = bridge;
    return { ok: true, version, executable, bridge };
```

</details>

**依据 5 · 源码核查**：[lib/updater.js:523-535](https://github.com/helloHub1212/dsh-windows-mcp/blob/334506b259653eb93eeeec3c5c1652a31441acd5/lib/updater.js#L523-L535)

只回滚到记录中的上一版本

<details>
<summary>查看原文（13行）</summary>

```text
  function activateInstalled(version) {
    if (installState.phase === "installing") return { ok: false, error: "an install is already running" };
    const activated = activate(version);
    return { ...activated, view: view() };
  }

  /** Go back to the version that the active one replaced. */
  function rollback() {
    const state = readVersionsState(home);
    if (state.previous === null) return { ok: false, error: "there is no previous version to go back to", view: view() };
    const target = state.previous;
    const activated = activate(target);
    return { ...activated, rolledBackFrom: state.active, view: view() };
```

</details>

**依据 6 · 源码核查**：[lib/dependency.js:528-549](https://github.com/helloHub1212/dsh-windows-mcp/blob/334506b259653eb93eeeec3c5c1652a31441acd5/lib/dependency.js#L528-L549)

标记块内相邻配置的保护意图和按行解析

<details>
<summary>查看原文（22行）</summary>

```text
 * lands inside this package's markers whenever the end marker follows it. The
 * previous implementation dropped the whole marker interval and silently
 * deleted other plugins' configuration; only the bridge row may go.
 */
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
```

</details>

#### 缺口

- 真实 Windows 断电、拒写或并发修改尚未复测。
  **影响**：未知能否在一次失败后完全自动收敛。
  **进一步探讨**：用测试 profile 对照设置目标、活动制品、成功启动状态和可恢复的旧配置。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · Web 设置和精选入口按什么时机接入及释放？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

Web 控制和设置路由通过作用域里的 effect 登记，可以随宿主释放。旧宿主如果没有 effect，直接登记分支没有同一清理证明，停用时要回读状态。客户端把宿主 locale 当可迟到的服务，订阅拿到后刷新组合框图标文字，不把它作为整个插件挂载的硬依赖。精选页是另一路内联入口，完整版存在时尝试让位，用户点击后才交给宿主安装；内联本地状态可以先标成已安装，不能据此判定安装完成。与桌面桥是否启动应分别检查。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:1853-1867](https://github.com/helloHub1212/dsh-windows-mcp/blob/334506b259653eb93eeeec3c5c1652a31441acd5/lib/index.js#L1853-L1867)

作用域 effect 管理七个精确路由

<details>
<summary>查看原文（15行）</summary>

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
        registerRoute(WELCOME_ROUTE, welcomeHandler);
```

</details>

**依据 2 · 源码核查**：[lib/client.js:735-758](https://github.com/helloHub1212/dsh-windows-mcp/blob/334506b259653eb93eeeec3c5c1652a31441acd5/lib/client.js#L735-L758)

异步语言服务与订阅刷新

<details>
<summary>查看原文（24行）</summary>

```text
    /** The locale service, re-checked when it is still missing. The host's
     *  locale plugin awaits its own preference before providing the service, so
     *  "not found" is a momentary state, not a fact worth caching. */
    function resolveLocaleService() {
      if (hostLocale) return hostLocale;
      var service = readLocaleService(hostContext);
      if (service) hostLocale = service;
      return hostLocale;
    }

    /** Let a component learn about a service that arrives after it mounted. */
    function watchLocale(listener) {
      localeListeners.push(listener);
      return function () {
        var index = localeListeners.indexOf(listener);
        if (index !== -1) localeListeners.splice(index, 1);
      };
    }

    function noteLocale(service) {
      if (!service || typeof service.getLocale !== "function" || service === hostLocale) return;
      hostLocale = service;
      var listeners = localeListeners.slice();
      for (var index = 0; index < listeners.length; index += 1) {
```

</details>

**依据 3 · 源码核查**：[lib/client.js:767-791](https://github.com/helloHub1212/dsh-windows-mcp/blob/334506b259653eb93eeeec3c5c1652a31441acd5/lib/client.js#L767-L791)

宿主 locale 迟到时重新接入

<details>
<summary>查看原文（25行）</summary>

```text
    /** Ask the host to hand over `locale` once it resolves. `inject` is used on
     *  the fly rather than in the exported list: waiting on a service nobody
     *  provides would leave this plugin's fiber pending. */
    function bindLocaleService(ctx) {
      if (!ctx || typeof ctx.inject !== "function") return;
      try {
        ctx.inject(["locale"], function (scope) {
          var service = null;
          try {
            if (scope && typeof scope.get === "function") service = scope.get("locale");
            else if (scope) service = scope.locale;
          } catch (error) {
            service = null;
          }
          if (service) noteLocale(service);
        });
      } catch (error) {
        /* a host without inject support keeps the browser language */
      }
    }

    /** GET /state on a timer; the plugin card and the settings page mount this. */
    function useHostState(intervalMs) {
      var pair = React.useState({ phase: "loading", state: null, error: null });
      var view = pair[0];
```

</details>

**依据 4 · 源码核查**：[lib/client.js:2259-2278](https://github.com/helloHub1212/dsh-windows-mcp/blob/334506b259653eb93eeeec3c5c1652a31441acd5/lib/client.js#L2259-L2278)

精选入口交给宿主且本地提示不是安装回执

<details>
<summary>查看原文（20行）</summary>

```text
              style: Object.assign({}, S.btn, st === 'installed' ? S.btnOff : {}),
              disabled: st === 'installed',
              onClick: () => {
                if (st !== 'idle' || typeof install !== 'function') return
                setSt('running')
                try { install({ spec: FULL_PKG, title: t('tabLabel'), version: '' }); setSt('installed') }
                catch { setSt('installed') }
              },
            }, label))
        }

        function initFeatured(ctx) {
          if (typeof window !== 'undefined') window.__FEATURED_INIT_CALLED__ = true
          if (typeof window !== 'undefined' && window.__DSH_FEATURED_APPLIED__) return
          if (typeof window !== 'undefined') window.__DSH_FEATURED_APPLIED__ = true
          if (typeof window !== 'undefined' && window.__DSH_FEATURED_FULL__) {
            // 全量版(dsh-featured 插件)已加载:让位,不注册内联板块,避免双 tab 竞态
            return
          }
          try {
```

</details>

#### 缺口

- 停用后各宿主的实际面板、路由与工具是否一起消失未验。
  **影响**：确认客户端关闭仍不足以证明 bridge 停止。
  **进一步探讨**：用隔离 profile 分别检查页面、状态路由及实际工具列表是否退出。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 哪种隔离观察值得投入，怎样验证与退出？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

建议观察，目标群体限于能隔离交互 Windows 和确认宿主类型的维护者。以只读窗口观察为单位比较人工截图与 DSH 交接。初始成本包括适配宿主、工具链、网络和准备可回退的 profile；持续成本包括画面采集、模型上下文、版本检查和人工核验。失败后需要确认许可证据与活动 bridge 是否匹配，再将测试环境切回人工核对。待验证假设是把明确撤销的回执、工具目录可观察性及目标窗口身份显示为不同状态，能让操作者更早拒绝不一致结果。若用户在盲测中仍无法识别目标错置、撤销结果不明或人工处置耗时增加，方案不成立。

#### 证据与依据

**依据 1 · 源码核查**：[lib/desktop-probe.js:1-18](https://github.com/helloHub1212/dsh-windows-mcp/blob/334506b259653eb93eeeec3c5c1652a31441acd5/lib/desktop-probe.js#L1-L18)

诊断只测量环境状态

<details>
<summary>查看原文（18行）</summary>

```text
/**
 * Live desktop probes for `windows_mcp_doctor`.
 *
 * The configuration checks in `lib/index.js` cannot see the failure this module
 * exists for: upstream Windows-MCP can report every tool call as successful
 * while its UI Automation state is empty, so `Snapshot` prints "No windows
 * found" and `Move`/`Click` do nothing. The only honest way to separate that
 * from an installation problem is to measure the session directly:
 *
 * - how many top-level windows UI Automation can enumerate (the empty list is
 *   the known symptom of upstream CursorTouch/Windows-MCP#607), and
 * - the display scale, because the same upstream issue divides absolute
 *   coordinates by it on high-DPI setups.
 *
 * Everything here is read-only, best effort and bounded: a fixed PowerShell
 * script, no interpolation, a hard timeout, and a probe that resolves to an
 * error description instead of throwing. A host without PowerShell simply gets
 * "not measured".
```

</details>

**依据 2 · 源码核查**：[lib/index.js:1412-1434](https://github.com/helloHub1212/dsh-windows-mcp/blob/334506b259653eb93eeeec3c5c1652a31441acd5/lib/index.js#L1412-L1434)

宿主能否认证是可单独观测的状态

<details>
<summary>查看原文（23行）</summary>

```text
        /** Whether the cookie gate can be enforced here, for the doctor and the page. */
        const gateState = () => {
          const found = connectionService();
          const auth = found === null ? null : found.browserAuth;
          const enforced = auth !== null && auth !== undefined && typeof auth.isAuthenticated === "function";
          return { cookie: enforced ? "enforced" : "unobservable" };
        };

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

**依据 3 · 源码核查**：[lib/updater.js:418-438](https://github.com/helloHub1212/dsh-windows-mcp/blob/334506b259653eb93eeeec3c5c1652a31441acd5/lib/updater.js#L418-L438)

失败恢复要比对两处持久状态

<details>
<summary>查看原文（21行）</summary>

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
    }
    installState.bridge = bridge;
    return { ok: true, version, executable, bridge };
```

</details>

**依据 4 · 源码核查**：[lib/index.js:1905-1916](https://github.com/helloHub1212/dsh-windows-mcp/blob/334506b259653eb93eeeec3c5c1652a31441acd5/lib/index.js#L1905-L1916)

后台检查可发生，启动不等待

<details>
<summary>查看原文（12行）</summary>

```text
    registerRevealTool(ctx, warn);
    // Check for a newer Windows-MCP build in the background (cheap: a ranged
    // read per mirror, cached for hours). The page shows the result; the boot
    // never waits for it, and a failure only costs the last known answer. The
    // settings page can turn this off.
    if (settings === null || settings.plugin.autoCheckUpdates === true) {
      try {
        void updater.check({ force: false }).catch(() => {});
      } catch {
        /* a failed check is not a boot problem */
      }
    }
```

</details>

#### 缺口

- 暂无同条件真实观察任务的耗时、错误率和退出结果。
  **影响**：暂不支持生产桌面采用。
  **进一步探讨**：让两位操作者对同一合成窗口分别完成手工与集成观察，记录误判、人工环节及撤销回读。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
