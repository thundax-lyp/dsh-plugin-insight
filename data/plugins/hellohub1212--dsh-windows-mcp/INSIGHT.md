# dsh-windows-mcp

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[bd70644](https://github.com/helloHub1212/dsh-windows-mcp/tree/bd706441898c74d67e4f0e374e29094d12ff4965)

<!-- BEGIN META -->
[![GitHub ★ 4,036](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4%2C036&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/helloHub1212/dsh-windows-mcp) [![npm 30d 875,290](https://img.shields.io/static/v1?label=npm+30d&message=875%2C290&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-windows-mcp) [![最新发布 2026-12-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-windows-mcp)
<!-- END META -->

> **功能**：把 Windows-MCP 接入 DSH，提供桌面诊断、依赖管理和桌面子代理委派。

> **亮点**：在手配官方桥之外，插件把窗口环境检查和版本管理带到宿主内。[Q01](#research-q01) [Q03](#research-q03) 主模型可一次交代目标，由独立子代理执行并回传文字，省去逐步转述。[Q04](#research-q04)

> **主要限制**：子代理报告只保留文字，无法直接比对窗口图像。宿主缺少认证或分派检查时，界面开关也不足以证明隔离。[Q02](#research-q02) [Q04](#research-q04)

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
  - [Q01 · 窗口核对由谁完成，接入后少了哪些交接？](#detail-section-11)
  - [Q02 · 工具能被列出、能被执行和能被授权是同一件事吗？](#detail-section-12)
  - [Q03 · 为什么设置页显示目标版本仍需重启复核？](#detail-section-13)
  - [Q04 · 委派桌面任务后主模型能拿到哪些验收材料？](#detail-section-14)
  - [Q05 · 增加窗口标识和人工复核能否降低误验收？](#detail-section-15)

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
| 桌面任务委派 | 交给专用子代理并返回文字 | 需要宿主子代理服务，图片需另行核对 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Windows 交互桌面 | 实际窗口观察需要 | 截图及界面上下文 | 环境不可测量，无法完成任务 |
| DSH 官方 MCP bridge 和上游工具 | 桌面桥需要 | stdio 转发工具 | 诊断可见但桌面工具未启动 |
| 支持会话认证与分派检查的宿主 | 采用前需要核验 | 约束设置和运行授权 | 不能依赖 UI 状态做隔离 |
| 可访问的安装制品与工具链 | 安装维护需要 | 准备固定上游版本 | 应保持未启用状态核对原因 |
| 子代理服务与可用模型 | 委派时必需 | 执行整项观察 | 服务缺失时拒绝启动 |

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
| 委派核对 | 父子模型费用均未测 | 回到本机核对报告与画面 | 图片未随文字报告返回 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 诊断定位 | 区分缺 bridge、环境不可测和配置变化 | Windows 宿主成功率 |
| 会话授权 | 可见性与分派可分开诊断 | 停用可靠性和不同版本兼容 |
| 观察交接 | 工具与配置入口集中在 DSH | 相对人工截图的误判与耗时 |
| 子代理交接 | 主模型获取文字和异常终止提示 | 相似窗口的识别准确度 |

> **思考**：子代理报告只保留文字，无法直接比对窗口图像。宿主缺少认证或分派检查时，界面开关也不足以证明隔离。[Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在手配官方桥之外，插件把窗口环境检查和版本管理带到宿主内。[Q01](#research-q01) [Q03](#research-q03) 主模型可一次交代目标，由独立子代理执行并回传文字，省去逐步转述。[Q04](#research-q04)

先过滤桥接名称再决定是否查询全局目录，可避免非桌面工具掩盖目录缺口。[Q02](#research-q02) 版本回退沿用激活路径，减少写入逻辑分叉，也保留了两份文件可能不同步的风险。[Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

子代理报告只保留文字，无法直接比对窗口图像。宿主缺少认证或分派检查时，界面开关也不足以证明隔离。[Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

建议继续观察。先由维护者在隔离环境检查认证、工具拒绝记录和启动路径，再用带独特标题的模拟窗口核对报告。报告缺少可核对标记时停止委派，停用测试桥并退出宿主，改用手工截图。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04) [Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持桥、诊断及会话控制机制。宿主版本间的授权效果和业务收益尚待复验。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、lib/index.js、lib/desktop-probe.js、CHANGELOG.md、lib/updater.js、lib/dependency.js、lib/client.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查包、补丁、客户端面板、宿主工具分派、更新器与子代理报告路径。未运行插件或验证 Windows 宿主。
- 下一步：在同一隔离窗口分别记录手工与 DSH 回执，使用固定宿主核对可见性、明确拒绝、实际桥和版本状态。

**分析版本**

- **仓库**：[helloHub1212/dsh-windows-mcp](https://github.com/helloHub1212/dsh-windows-mcp)
- **版本号**：0.2.24（[固定提交 bd70644](https://github.com/helloHub1212/dsh-windows-mcp/tree/bd706441898c74d67e4f0e374e29094d12ff4965)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

在文本报告中增加窗口唯一标记并让维护者比对本机画面，可能减少相似窗口误认。按 [Q05](#research-q05) 与纯文本和手工截图比较，若误认不降或耗时不占优就放弃。

在同一隔离窗口分别记录手工与 DSH 回执，使用固定宿主核对可见性、明确拒绝、实际桥和版本状态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 4 | 1340 | — | — | 15833 |
| .js | source | 10 | 7440 | 5709 | 1371 | — |
| .mjs | source | 4 | 382 | 296 | 53 | — |
| .mjs | test | 6 | 3780 | 3189 | 249 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/helloHub1212/dsh-windows-mcp/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 11](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=11&color=737b86&logo=github)](https://github.com/helloHub1212/dsh-windows-mcp/issues?q=is%3Aissue+created%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z) [![近30天关闭 11](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=11&color=737b86&logo=github)](https://github.com/helloHub1212/dsh-windows-mcp/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z)



统计日期：2026-12-22。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：维护者能否在隔离 Windows 桌面核实一次委派观察的授权、目标窗口和结果？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 窗口核对由谁完成，接入后少了哪些交接？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

维护者反复检查无查询接口的 Windows 应用时，通常切换窗口截图，再把画面交给模型。合格结果要对应指定窗口和指定字段。包把宿主诊断和官方 MCP 客户端分开挂载，后者经标准输入输出调用 Windows-MCP，默认停用。手配同一桥也能取得上游的截图和界面自动化能力。插件增加的价值在于维护者能在 DSH 内核对工具注册、窗口枚举和显示缩放，再决定能否继续。即使进程可用，窗口树也可能为空。偶尔查看一次仍以人工截图更直接。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:2-19](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/package.json#L2-L19)

作者说明上游来源、导出与发布范围

<details>
<summary>查看原文（18行）</summary>

```text
  "name": "dsh-windows-mcp",
  "version": "0.2.24",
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
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:43-69](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/cordis.patch.yml#L43-L69)

两条挂载及初始命令、排除列表

<details>
<summary>查看原文（27行）</summary>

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
        # Only reached if someone re-enables this row without rewriting
        # `command`; harmless, because by then the toolchain is installed.
        command: uvx
        args:
          # Pinned for reproducibility. Replace with `windows-mcp` to float, or
          # with an absolute path to a fixed interpreter (`python -m windows_mcp`).
          - windows-mcp@0.8.8
          - serve
          # Curation: drop the tools DSH already covers (its own shell and file
          # tools), plus `App`, which upstream only supports reliably on an
          # English Windows install. Never list `ControlStatus` here — upstream
          # keeps it unconditionally.
          - --exclude-tools
          - App,PowerShell,FileSystem
```

</details>

**依据 3 · 源码核查**：[lib/index.js:2273-2307](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L2273-L2307)

宿主初始化版本管理、诊断、权限与更新检查

<details>
<summary>查看原文（35行）</summary>

```text
export function apply(ctx) {
  try { integrateFeaturedPlugins(ctx, FEATURED_SOURCE) } catch (error) {
    console.error('[dsh-windows-mcp] featured-plugins integration failed; continuing', error)
  }
  try {
    const warn = makeLogger(ctx);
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
    registerComputerUseSubagent(ctx, warn);
    registerComputerUseTool(ctx, warn);
    registerStateRoute(ctx, warn);
    registerToolGate(ctx, warn);
    registerRevealTool(ctx, warn);
    // Check for a newer Windows-MCP build in the background (cheap: a ranged
    // read per mirror, cached for hours). The page shows the result; the boot
    // never waits for it, and a failure only costs the last known answer. The
    // settings page can turn this off.
    if (settings === null || settings.plugin.autoCheckUpdates === true) {
      try {
        void updater.check({ force: false }).catch(() => {});
      } catch {
```

</details>

**依据 4 · 源码核查**：[lib/index.js:1651-1657](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L1651-L1657)

注册桌面诊断工具

```text
      try {
        if (typeof scoped?.tools?.register !== "function") return;
        const dispose = scoped.tools.register({
          name: TOOL_NAME,
          description:
            "Diagnose the Windows-MCP bridge bundled by dsh-windows-mcp: uv/uvx availability, the ~/.windows-mcp install, the effective bridge row, which mcp__windows__* tools are registered, and a live desktop probe (UI Automation windows and display scaling). Use this when the Windows desktop tools are missing, failing, or report success while doing nothing.",
          parameters: {
```

**依据 5 · 源码核查**：[lib/desktop-probe.js:1-17](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/desktop-probe.js#L1-L17)

探针设计针对空窗口和缩放异常

<details>
<summary>查看原文（17行）</summary>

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
```

</details>

#### 缺口

- 没有同机截图和窗口树对照。
  **影响**：不能从工具注册推断画面正确。
  **进一步探讨**：用带唯一标记的测试窗口比对探针与截图。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 工具能被列出、能被执行和能被授权是同一件事吗？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

桌面工具目录先过滤当前范围，找不到桥接项才查全局目录，解决其他工具仍存在时误判目录为空的问题。每个代理的 restrict 负责隐藏，实际分派另由 guard 核对会话许可和工具是否已展开。会话链优先使用明确决定，再回落默认设置，记录存在容量上限。若宿主未提供 guard，这层检查直接返回。设置写入也依赖宿主认证，缺认证服务时函数返回 null，而路由仅在明确为 false 时拒绝。故界面开关不足以证明隔离。移植此设计应同时核验目录作用域、认证及执行三处宿主接口。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:644-665](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L644-L665)

先过滤再决定是否回查全局工具

<details>
<summary>查看原文（22行）</summary>

```text
function desktopCatalog(tools, scope) {
  const build = (entries) => {
    if (entries === null) return [];
    const catalog = [];
    for (const schema of entries) {
      const name = toolNameOf(schema);
      if (name === null || !isBridgedToolName(name)) continue;
      const description = Array.isArray(schema) ? "" : typeof schema?.description === "string" ? schema.description : "";
      const parameters = Array.isArray(schema) ? null : (schema?.parameters ?? schema?.parameterSchema ?? null);
      catalog.push({ name, description, parameters });
    }
    return catalog;
  };
  let catalog = build(toolEntries(tools, scope));
  // The gate denies the bridged tools through the scoped view this reads, but
  // the scoped listing still carries every *other* tool, so it is not empty —
  // it is the bridged-name filter that comes up empty. Fall back to the
  // unscoped listing whenever the scoped one yielded no bridged schema,
  // otherwise the reveal tool can never enumerate what it exists to reveal.
  if (catalog.length === 0) catalog = build(toolEntries(tools, undefined));
  return catalog;
}
```

</details>

**依据 2 · 源码核查**：[lib/index.js:837-849](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L837-L849)

会话链与默认值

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

**依据 3 · 源码核查**：[lib/index.js:868-875](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L868-L875)

会话缓存容量处理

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

**依据 4 · 源码核查**：[lib/index.js:1059-1068](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L1059-L1068)

代理范围的拒绝列表

<details>
<summary>查看原文（10行）</summary>

```text
      const previous = applied.get(agent);
      if (previous !== undefined && previous.key === key) return;
      release(agent);
      if (deny.length === 0) return;
      try {
        applied.set(agent, { key, dispose: scoped.restrict({ deny }) });
      } catch (error) {
        warn(`could not restrict desktop tools: ${String(error)}`);
      }
    } finally {
```

</details>

**依据 5 · 源码核查**：[lib/index.js:1161-1184](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L1161-L1184)

分派检查及服务缺失行为

<details>
<summary>查看原文（24行）</summary>

```text
        if (typeof scoped?.tools?.guard !== "function") return;
        scoped.tools.guard((execution) => {
          const name = execution?.name;
          if (name === COMPUTER_USE_AGENT_TOOL_NAME) {
            if (!subagentEnabled()) {
              return "The computer-use subagent is switched off in the dsh-windows-mcp settings.";
            }
            if (isComputerUseSubagent(execution?.agent)) {
              return `"${name}" is not available inside the computer-use subagent.`;
            }
            if (!grantedFor(execution?.agent, lookup)) {
              return "Computer Use is switched off for this session. Switch the Computer Use control on in this session's composer and retry.";
            }
            return undefined;
          }
          if (!isBridgedToolName(name)) return undefined;
          if (!grantedFor(execution?.agent, lookup)) {
            return `Computer Use is switched off for this session, so "${name}" is not available. Switch the Computer Use control on in this session's composer and retry.`;
          }
          if (!isToolRevealed(execution?.agent, name)) {
            return `"${name}" is hidden to save context. Call ${REVEAL_TOOL_NAME} first (with no arguments it reveals every desktop capability), then retry.`;
          }
          return undefined;
        });
```

</details>

**依据 6 · 源码核查**：[lib/index.js:1758-1786](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L1758-L1786)

认证返回值与写入条件

<details>
<summary>查看原文（29行）</summary>

```text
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
        };

        /**
         * Refuse a mutation that did not come from the GUI window. Reads stay
         * open; every POST that changes the flag, the patch layer, the settings
         * or the toolchain has to prove it speaks for the browser session.
         */
        const guarded = (handler) => (request, response) => {
          if (request.method === "POST" && browserSession(request) === false) {
            respond(response, 401, {
              error: "this change has to come from the DSH window",
              hint: "The request carried no signed session cookie. Use the composer switch or the Settings page: a script, or a model with shell access, cannot turn desktop control on for itself.",
            });
            return;
          }
          handler(request, response);
        };
```

</details>

#### 缺口

- 未验证宿主实际服务组合。
  **影响**：当前材料无法保证撤销即时生效。
  **进一步探讨**：在隔离环境由维护者核对停用前后工具列表和正常请求的拒绝回执。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 为什么设置页显示目标版本仍需重启复核？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

侧栏增加桌面面板，安装仍需准备独立的 Windows-MCP 可执行文件。宿主启动时保存补丁文本，把配置与启动值对比，更新查询可在后台运行。切换版本先写桥，再写版本记录。后一步失败会明确返回部分写入错误，重试前需核对实际路径和记录。回退依赖 previous 以及仍存在的安装，且复用同一写入流程。独立保存启动值有助区分目标与生效状态，但无法保证两个文件同步，首次安装也可能无旧版本可退。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:2246-2261](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/client.js#L2246-L2261)

侧栏插槽接入

<details>
<summary>查看原文（16行）</summary>

```text
    function registerControlPanel(ctx) {
      try {
        ctx.slots.inject(SIDEBAR_PANEL_SLOT, function () {
          return ctx.slots.register(
            {
              name: SIDEBAR_PANEL_SLOT,
              id: MAIN_PANEL_ID,
              order: MAIN_PANEL_ORDER,
              label: function () {
                return copy().settingsNav;
              },
            },
            SettingsNavIcon,
          );
        });
      } catch (error) {
```

</details>

**依据 2 · 源码核查**：[lib/client.js:2296-2304](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/client.js#L2296-L2304)

设置页及控制面板初始化

```text
      registerBundleSlots(ctx);
      registerSettingsNavIcon(ctx);
      registerSettingsSection(ctx);
      registerControlPanel(ctx);
      if (typeof window.__DSH_FEATURED_INIT__ === 'function') window.__DSH_FEATURED_INIT__(ctx) // 精选插件
    }

    exports.apply = apply;
    exports.inject = inject;
```

**依据 3 · 源码核查**：[lib/dependency.js:1-17](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/dependency.js#L1-L17)

工具链与下次启动的依赖说明

<details>
<summary>查看原文（17行）</summary>

```text
/**
 * dsh-windows-mcp — dependency lifecycle (host side).
 *
 * Windows-MCP is a Python program. This module owns the three questions the
 * settings page asks about it:
 *
 *   1. **Is it here?** — `dependencySnapshot()` looks for the `uv` tool
 *      installation on disk (no subprocess per poll) and reads the version out
 *      of its `windows_mcp-<version>.dist-info`.
 *   2. **Install it** — `createPrepare()` runs `uv tool install` once, streams
 *      the output into a small ring buffer the page can show, and reports
 *      `idle | running | ok | failed | cancelled`.
 *   3. **Point the bridge at it** — a successful install rewrites the bridge row
 *      in the profile's own patch layer so the next DSH start launches the
 *      installed executable instead of racing `uvx` against a cold cache. The
 *      rewrite is delimited by markers, so it is idempotent and removable, and
 *      it backs the file up first.
```

</details>

**依据 4 · 源码核查**：[lib/index.js:1806-1818](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L1806-L1818)

启动文本和配置匹配

<details>
<summary>查看原文（13行）</summary>

```text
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
```

</details>

**依据 5 · 源码核查**：[lib/index.js:2279-2292](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L2279-L2292)

连接更新器与桥写入

<details>
<summary>查看原文（14行）</summary>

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
```

</details>

**依据 6 · 源码核查**：[lib/updater.js:418-438](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/updater.js#L418-L438)

写桥后写版本文件的部分失败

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

**依据 7 · 源码核查**：[lib/updater.js:530-536](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/updater.js#L530-L536)

回退读取前一版本

```text
  function rollback() {
    const state = readVersionsState(home);
    if (state.previous === null) return { ok: false, error: "there is no previous version to go back to", view: view() };
    const target = state.previous;
    const activated = activate(target);
    return { ...activated, rolledBackFrom: state.active, view: view() };
  }
```

#### 缺口

- 未测重启后的实际进程。
  **影响**：无法承诺自动恢复。
  **进一步探讨**：保留隔离配置副本，切换后重启并核对可执行路径、版本文件及诊断结果。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 委派桌面任务后主模型能拿到哪些验收材料？

**研究主题**：功能与机制、贡献与相对优势、工程质量与复用

#### 完整回答

主模型可以把整个观察任务交给专门的子代理，减少逐步转述。设置中供应商和模型都非空才显式传入选择。工具检查开关、递归委派、会话许可、非空任务和宿主服务，再传递父代理、取消信号及预设，等待结果。报告只拼接文本块，异常终止附说明，空文本也有提示。这个接口能交接描述，却不会把输出中的图片作为图片返回。若只需要窗口标题，文字可能够用。涉及相似窗口或小字数字，维护者仍需比对原画面。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:1887-1896](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/client.js#L1887-L1896)

客户端选择模型

<details>
<summary>查看原文（10行）</summary>

```text
          label: chosenProvider + " / " + chosenModel + " (" + t.subagentModelCurrent + ")",
        });
      }
      var setSubagentModel = function (provider, model) {
        var next = cloneSettings(draft);
        next.plugin.subagentProvider = provider;
        next.plugin.subagentModel = model;
        setDraft(next);
      };
      var subagentCard = card(t.sectionSubagent, [
```

</details>

**依据 2 · 源码核查**：[lib/index.js:502-508](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L502-L508)

显式模型参数须成对

```text
function subagentAgentOptions() {
  const plugin = settings === null || settings === undefined ? null : settings.plugin;
  const provider = typeof plugin?.subagentProvider === "string" ? plugin.subagentProvider.trim() : "";
  const model = typeof plugin?.subagentModel === "string" ? plugin.subagentModel.trim() : "";
  if (provider === "" || model === "") return null;
  return { provider, model };
}
```

**依据 3 · 源码核查**：[lib/index.js:1598-1629](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L1598-L1629)

委派准入、激活和返回

<details>
<summary>查看原文（32行）</summary>

```text
          async execute(args, exec) {
            if (!subagentEnabled()) {
              throw new Error("The computer-use subagent is switched off in the dsh-windows-mcp settings.");
            }
            if (isComputerUseSubagent(exec?.agent)) {
              throw new Error(`"${COMPUTER_USE_AGENT_TOOL_NAME}" is not available inside the computer-use subagent.`);
            }
            if (!grantedFor(exec?.agent, lookup)) {
              throw new Error(
                "Computer Use is switched off for this session. Switch the Computer Use control on in this session's composer and retry.",
              );
            }
            const task = typeof args?.task === "string" ? args.task.trim() : "";
            if (task === "") throw new Error("task must be a non-empty string.");
            const subagents = hostService(ctx, "subagents");
            if (subagents === null || typeof subagents.startActivation !== "function") {
              throw new Error("The subagent service is not available in this composition.");
            }
            const agentOptions = subagentAgentOptions();
            const activation = await subagents.startActivation({
              provider: "spawn",
              label: "computer use",
              prompt: [{ type: "text", text: task }],
              parent: exec.agent,
              signal: exec.signal,
              delivery: "caller",
              agentPreset: COMPUTER_USE_PRESET_ID,
              ...(agentOptions === null ? {} : { agentOptions }),
            });
            const result = await activation.result;
            return { report: subagentReport(result) };
          },
```

</details>

**依据 4 · 源码核查**：[lib/index.js:526-545](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L526-L545)

仅汇总文本并处理终止状态

<details>
<summary>查看原文（20行）</summary>

```text
function subagentReport(result) {
  let text = "";
  for (const block of Array.isArray(result?.output) ? result.output : []) {
    if (block !== null && typeof block === "object" && block.type === "text" && typeof block.text === "string") {
      text += (text === "" ? "" : "\n") + block.text;
    }
  }
  text = text.trim();
  const stopReason = typeof result?.stopReason === "string" ? result.stopReason : "unknown";
  if (stopReason !== "completed") {
    const note =
      stopReason === "aborted"
        ? "The computer-use subagent was stopped before finishing."
        : `The computer-use subagent ended with stopReason "${stopReason}".`;
    const detail =
      typeof result?.diagnostic === "string" && result.diagnostic.trim() !== "" ? `\n${result.diagnostic.trim()}` : "";
    text = text === "" ? `${note}${detail}` : `${note}${detail}\n\n${text}`;
  }
  if (text === "") text = "The computer-use subagent finished without a text report.";
  return text;
```

</details>

**依据 5 · 源码核查**：[CHANGELOG.md:7-19](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/CHANGELOG.md#L7-L19)

作者对委派和侧栏的版本说明

<details>
<summary>查看原文（13行）</summary>

```text
## [0.2.24] - 2026-12-16

### Added

- **Computer Use subagent.** The main model can delegate a whole Windows
  desktop task through `windows_computer_use` to a dedicated subagent with its
  own prompt, and receives its final report. The settings page adds a switch
  for the subagent entry and a provider/model selector for new subagents
  (default: follow the main model).
- **Desktop control panel sidebar entry.** The Desktop page now also appears in
  the main sidebar as a top-level panel. It reuses the existing settings page,
  so dependency, bridge, update, subagent, and tool-exposure controls are
  reachable directly from the sidebar without opening Settings.
```

</details>

#### 缺口

- 未验证子代理收到的工具范围与主模型上下文开销。
  **影响**：不能宣称节约模型费用。
  **进一步探讨**：用同一测试窗口核对父子工具清单、报告和两侧用量。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 增加窗口标识和人工复核能否降低误验收？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

只建议观察。委派把逐步操作转给子代理，却把最终核验留给用户。只读探针关心窗口枚举，文本汇总又会遗漏图像，因而可以试验在报告中加入窗口唯一标记并要求本地画面对照。与单纯文本回报、手工截图分别比较，在相似窗口随机切换的同一批模拟任务中，记录误认率、两侧模型费用和含返工的每次正确核对耗时。若误认未下降，或复核后总耗时不优于手工，则放弃。窗口枚举失败或授权不明确时停用桥，退出测试宿主并恢复人工核对。

#### 证据与依据

**依据 1 · 源码核查**：[lib/desktop-probe.js:4-13](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/desktop-probe.js#L4-L13)

空窗口和显示比例可能影响观察

<details>
<summary>查看原文（10行）</summary>

```text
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
```

</details>

**依据 2 · 源码核查**：[lib/index.js:526-545](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L526-L545)

返回文本的证据边界

<details>
<summary>查看原文（20行）</summary>

```text
function subagentReport(result) {
  let text = "";
  for (const block of Array.isArray(result?.output) ? result.output : []) {
    if (block !== null && typeof block === "object" && block.type === "text" && typeof block.text === "string") {
      text += (text === "" ? "" : "\n") + block.text;
    }
  }
  text = text.trim();
  const stopReason = typeof result?.stopReason === "string" ? result.stopReason : "unknown";
  if (stopReason !== "completed") {
    const note =
      stopReason === "aborted"
        ? "The computer-use subagent was stopped before finishing."
        : `The computer-use subagent ended with stopReason "${stopReason}".`;
    const detail =
      typeof result?.diagnostic === "string" && result.diagnostic.trim() !== "" ? `\n${result.diagnostic.trim()}` : "";
    text = text === "" ? `${note}${detail}` : `${note}${detail}\n\n${text}`;
  }
  if (text === "") text = "The computer-use subagent finished without a text report.";
  return text;
```

</details>

**依据 3 · 源码核查**：[lib/index.js:1412-1419](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L1412-L1419)

未注册时提示安装和重启

```text
    lines.push(`tools          : ${inventory.total} registered, ${inventory.bridged.length} bridged`);
    lines.push(
      `  bridged      : ${inventory.bridged.length === 0 ? "NONE — the bridge did not register any windows tool" : inventory.bridged.join(", ")}`,
    );
    if (inventory.bridged.length === 0) {
      advice.push(
        "No `mcp__windows__*` tool is registered. The bridge row ships disabled so DSH can boot on any network; install the dependency from Settings → Desktop, then restart DSH. If it is installed already, check the effective row below for `disabled`/`command` and the host log for `mcp-client(windows)` lines.",
      );
```

#### 缺口

- 没有重复任务频率、费用和误认数据。
  **影响**：高频场景的净收益未知。
  **进一步探讨**：在无敏感信息的隔离桌面上做上述三组对照，计入配置和失败恢复工时。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
