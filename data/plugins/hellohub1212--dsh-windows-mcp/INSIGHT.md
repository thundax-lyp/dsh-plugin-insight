# dsh-windows-mcp

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[bd70644](https://github.com/helloHub1212/dsh-windows-mcp/tree/bd706441898c74d67e4f0e374e29094d12ff4965)

<!-- BEGIN META -->
[![GitHub ★ 3,867](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3%2C867&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/helloHub1212/dsh-windows-mcp) [![npm 30d 826,247](https://img.shields.io/static/v1?label=npm+30d&message=826%2C247&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-windows-mcp) [![最新发布 2026-11-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-windows-mcp)
<!-- END META -->

> **功能**：通过 DSH 官方 MCP 桥接入 Windows 桌面工具，提供依赖诊断与会话控制。

> **亮点**：把当前配置、启动时设置和已注册工具分开呈现，便于识别保存后仍待重启的状态。[Q03](#research-q03)

> **主要限制**：工具隐藏和执行拦截依赖不同宿主接口。关闭后还需确认实际分派结果。[Q02](#research-q02)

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
  - [Q01 · 安装根包能否立刻操作桌面？](#detail-section-11)
  - [Q02 · 会话选择怎样约束工具展示与实际分派？](#detail-section-12)
  - [Q03 · 保存后哪些变化还要重启确认？](#detail-section-13)
  - [Q04 · 诊断能否代替一次真实任务，如何决定试用范围？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：Windows 测试环境维护者可检查桌面工具为何没有出现在会话中。[Q04](#research-q04)

手工配置官方桥也能连接外部工具，窗口内容可以由操作员直接确认。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 桥接诊断 | 查看注册与窗口统计 | 不能确认目标身份 |
| 会话控制 | 限制工具暴露 | 依赖宿主接口 |
| 设置提示 | 区分保存与重启 | 不证明外部进程就绪 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Windows 与可交互桌面 | 桌面任务必需 | 提供窗口 | 探测不代表可操控 |
| 宿主认证与分派检查 | 受控采用必需 | 管理会话权限 | 缺失时暂停采用 |
| 官方桥及外部程序 | 调用必需 | 连接工具 | 主界面仍可能正常启动 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理员记录原配置 | 默认保持关闭 |
| 加载 | 查看配置来源和程序状态 | 程序缺失时停止 |
| 核查 | 比较启动快照和注册清单 | 提示重启时检查配置差异 |
| 验收 | 复核隔离环境的撤销记录 | 结果不明回到人工操作 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 程序和桌面资源 | 核对宿主与依赖 | 安装耗时未知 |
| 持续使用 | 图像令牌与探测资源 | 核对目标窗口 | 费用未测 |
| 失败恢复 | 重启和重试资源 | 恢复配置并确认授权 | 耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 连接排查 | 可核对注册数量 | 目标窗口操作是否成功 |
| 配置判断 | 可显示重启提示 | 实际外部服务状态 |

> **思考**：工具隐藏和执行拦截依赖不同宿主接口。关闭后还需确认实际分派结果。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把当前配置、启动时设置和已注册工具分开呈现，便于识别保存后仍待重启的状态。[Q03](#research-q03)

把期望值与启动快照分开适合迁移到需重启的配置界面，但仍要防止把写入成功解释成进程已更新。

<a id="detail-section-5"></a>

### 1.4 主要限制

工具隐藏和执行拦截依赖不同宿主接口。关闭后还需确认实际分派结果。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

暂不在日常桌面启用。先让管理员核对认证、分派检查和原配置恢复记录，窗口统计仅作辅助。[Q02](#research-q02)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持控制和诊断路径。真实撤销效果及新提示的价值未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、lib/index.js、lib/settings.js、lib/client.js、lib/desktop-probe.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅核查插件层与桥配置，未运行 Windows-MCP 或真实桌面任务。
- 下一步：在隔离测试记录中分别核对工具可见性、授权撤回和目标结果。

**分析版本**

- **仓库**：[helloHub1212/dsh-windows-mcp](https://github.com/helloHub1212/dsh-windows-mcp)
- **版本号**：0.2.24（[固定提交 bd70644](https://github.com/helloHub1212/dsh-windows-mcp/tree/bd706441898c74d67e4f0e374e29094d12ff4965)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可将目标窗口与控制状态放在一起供人复核，观察误判是否下降。[Q04](#research-q04)

在隔离测试记录中分别核对工具可见性、授权撤回和目标结果。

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

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/helloHub1212/dsh-windows-mcp/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 13](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=13&color=737b86&logo=github)](https://github.com/helloHub1212/dsh-windows-mcp/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 13](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=13&color=737b86&logo=github)](https://github.com/helloHub1212/dsh-windows-mcp/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：Windows 用户能否辨别桌面工具已配置、已授权和真正生效？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 安装根包能否立刻操作桌面？

**研究主题**：功能与机制、依赖、兼容与流程、贡献与相对优势

#### 完整回答

安装只提供接线。补丁同时插入自有插件和 DSH 官方 MCP 客户端，后者默认关闭。主入口会加载设置、准备更新器、注册诊断、子代理和控制路由。即使这些都能加载，桌面工具仍取决于外部 Windows-MCP 程序、可用的宿主桥和实际配置。补丁允许启动错误并设置有限重连，所以能打开 DSH 也不证明桌面连接正常。

相对手工维护官方桥配置，增量在于把准备依赖与宿主启动分开，并能查看当前注册结果。截图和窗口操作来自外部工具，不能计为插件独有实现。无需自动化或只有一次截图的用户直接使用系统功能更简单。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:3-8](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/package.json#L3-L8)

项目说明和宿主入口。

```text
  "version": "0.2.24",
  "description": "Windows desktop automation for DeepSeek Harness — plugs CursorTouch/Windows-MCP (screenshot, UI automation, input, clipboard, processes, registry) into DSH through the official MCP client bridge.",
  "license": "MIT",
  "author": "dsh-windows-mcp contributors",
  "type": "module",
  "main": "./lib/index.js",
```

**依据 2 · 源码核查**：[package.json:43-46](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/package.json#L43-L46)

声明补丁路径。

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
```

**依据 3 · 源码核查**：[cordis.patch.yml:43-55](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/cordis.patch.yml#L43-L55)

宿主与默认关闭的桥。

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

**依据 4 · 源码核查**：[cordis.patch.yml:74-81](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/cordis.patch.yml#L74-L81)

启动错误策略及重连次数。

```text
        toolCallTimeoutMs: 120000
        # Belt and braces: a missing Windows-MCP must never fail the profile.
        failOnStartupError: false
        reconnect:
          enabled: true
          initialDelayMs: 500
          maxDelayMs: 30000
          maxAttempts: 10
```

**依据 5 · 源码核查**：[lib/index.js:2277-2299](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L2277-L2299)

加载配置并注册各入口。

<details>
<summary>查看原文（23行）</summary>

```text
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
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 会话选择怎样约束工具展示与实际分派？

**研究主题**：缺陷与关键质疑、工程质量与复用、功能与机制

#### 完整回答

状态更新携带会话号与布尔值，记录决定后重新计算工具限制。进程内最多记住 256 项，先查会话链上的显式决定，再看设置默认值。出厂默认关闭，但用户能改变这个默认值。旧决定被移出或重启后，实际权限必须重新确认。

展示层依据宿主可限制名单构造拒绝项。分派层另行检查当前授权与工具是否已展开。两者的宿主接口不同，工具消失并不能证明调用一定被拒绝。设置变更还依赖宿主提供浏览器认证。采用前需要管理员确认这些服务具备预期语义；条件未确认时不应把桌面交给模型。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:1954-1964](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L1954-L1964)

状态校验、记录及刷新。

<details>
<summary>查看原文（11行）</summary>

```text
            const sessionId = typeof next?.sessionId === "string" ? next.sessionId.trim().slice(0, 128) : "";
            if (typeof next?.enabled !== "boolean" || sessionId === "") {
              respond(response, 400, {
                error: "expected { enabled: boolean, sessionId: string }",
                hint: "the switch belongs to one conversation: a host-wide write would silently move every other window too",
              });
              return;
            }
            rememberGrant(sessionId, next.enabled);
            if (reapplyToolGate !== null) reapplyToolGate();
            respond(response, 200, snapshot(sessionId));
```

</details>

**依据 2 · 源码核查**：[lib/index.js:417-418](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L417-L418)

决定容量。

```text
/** Upper bound on remembered decisions; see `rememberGrant()`. */
const MAX_GRANT_ENTRIES = 256;
```

**依据 3 · 源码核查**：[lib/index.js:869-875](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L869-L875)

淘汰最早记录。

```text
  sessionGrants.delete(sessionId);
  sessionGrants.set(sessionId, enabled === true);
  while (sessionGrants.size > MAX_GRANT_ENTRIES) {
    const oldest = sessionGrants.keys().next().value;
    if (typeof oldest !== "string") break;
    sessionGrants.delete(oldest);
  }
```

**依据 4 · 源码核查**：[lib/index.js:837-849](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L837-L849)

沿会话链回退。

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

**依据 5 · 源码核查**：[lib/settings.js:55-57](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/settings.js#L55-L57)

出厂配置。

```text
    // ships off so a fresh install grants the desktop to nobody by accident.
    defaultGrant: false,
    // Set once the first-run welcome has been dismissed. Browser storage is
```

**依据 6 · 源码核查**：[lib/index.js:553-555](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L553-L555)

运行时读取设置默认。

```text
function defaultGrantEnabled() {
  return settings !== null && settings.plugin !== undefined && settings.plugin.defaultGrant === true;
}
```

**依据 7 · 源码核查**：[lib/index.js:960-964](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L960-L964)

读取可限制的工具名。

```text
        if (typeof candidate.view !== "function") continue;
        const view = candidate.view(agent);
        const names = view?.restrictableNames;
        if (names instanceof Set) return [...names];
        if (Array.isArray(names)) return names.filter((name) => typeof name === "string");
```

**依据 8 · 源码核查**：[lib/index.js:1022-1026](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L1022-L1026)

生成拒绝项。

```text
      if (!isBridgedToolName(name)) continue;
      if (granted && isToolRevealed(agent, name)) continue;
      deny.push(name);
    }
    return deny;
```

**依据 9 · 源码核查**：[lib/index.js:1055-1066](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L1055-L1066)

作用域应用限制。

<details>
<summary>查看原文（12行）</summary>

```text
      if (typeof scoped?.restrict !== "function") return;
      const deny = denyFor(agent);
      if (deny === null) return;
      const key = deny.slice().sort().join(",");
      const previous = applied.get(agent);
      if (previous !== undefined && previous.key === key) return;
      release(agent);
      if (deny.length === 0) return;
      try {
        applied.set(agent, { key, dispose: scoped.restrict({ deny }) });
      } catch (error) {
        warn(`could not restrict desktop tools: ${String(error)}`);
```

</details>

**依据 10 · 源码核查**：[lib/index.js:1161-1163](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L1161-L1163)

分派保护需要宿主接口。

```text
        if (typeof scoped?.tools?.guard !== "function") return;
        scoped.tools.guard((execution) => {
          const name = execution?.name;
```

**依据 11 · 源码核查**：[lib/index.js:1176-1183](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L1176-L1183)

分派再次核对授权及展开状态。

```text
          if (!isBridgedToolName(name)) return undefined;
          if (!grantedFor(execution?.agent, lookup)) {
            return `Computer Use is switched off for this session, so "${name}" is not available. Switch the Computer Use control on in this session's composer and retry.`;
          }
          if (!isToolRevealed(execution?.agent, name)) {
            return `"${name}" is hidden to save context. Call ${REVEAL_TOOL_NAME} first (with no arguments it reveals every desktop capability), then retry.`;
          }
          return undefined;
```

**依据 12 · 源码核查**：[lib/index.js:1755-1759](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L1755-L1759)

认证依赖宿主服务。

```text
        const browserSession = (request) => {
          const connection = connectionService();
          const auth = connection === null || connection === undefined ? null : connection.browserAuth;
          if (auth === null || auth === undefined || typeof auth.isAuthenticated !== "function") return null;
          let secure = false;
```

**依据 13 · 源码核查**：[lib/index.js:1777-1785](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L1777-L1785)

变更请求的认证判断。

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

- 目标 DSH 版本的认证与分派行为未验证。
  **影响**：无法据菜单状态推断控制已撤回。
  **进一步探讨**：由管理员在无敏感数据的隔离环境核验授权前后实际分派记录。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 保存后哪些变化还要重启确认？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

插件启动时记住所选补丁文本。选择器检查配置目录和专属标记，缺少标记就回到随包文件。设置保存时先规范化并刷新内存限制，随后才判断是否要写桥。若找不到可执行程序，返回里甚至能同时看到顶层成功和桥写入失败。找到程序时还要单独检查覆盖写入结果。

界面根据期望设置与启动快照的比较提示重启，当前文件值则单独读取。因此文件更新后提示仍在可能完全合理。反过来，配置相符也只说明两个文本层面的设置相符，不能证明桥已连接。应在重启后核对实际配置来源、注册工具和诊断结果。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:398-411](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L398-L411)

配置文件选择及回退。

<details>
<summary>查看原文（14行）</summary>

```text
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
```

</details>

**依据 2 · 源码核查**：[lib/index.js:2279-2280](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L2279-L2280)

启动时记录。

```text
    settings = readSettings(stateDirectory);
    bootPatchText = effectivePatchSource().text;
```

**依据 3 · 源码核查**：[lib/index.js:2146-2153](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L2146-L2153)

规范化与重算先行。

```text
            const incoming = body !== null && typeof body === "object" && body.settings !== null && typeof body.settings === "object" ? body.settings : body;
            const normalized = normalizeSettings(incoming);
            const stored = writeSettings(normalized.settings, stateDirectory);
            settings = stored.settings;
            if (reapplyToolGate !== null) reapplyToolGate();
            const wanted = bridgeSettingsOf(settings);
            if (bridgeSettingsMatch(settings, effectivePatchSource().text)) {
              await respondSettings(response, 200, {
```

**依据 4 · 源码核查**：[lib/index.js:2164-2186](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L2164-L2186)

程序缺失或写入后的不同回执。

<details>
<summary>查看原文（23行）</summary>

```text
            if (executable === null) {
              await respondSettings(response, 200, {
                ok: true,
                saved: stored.written,
                problems: normalized.problems,
                write: { ok: false, error: "Windows-MCP is not installed yet, so the bridge row was left untouched" },
                ...settingsView(),
              });
              return;
            }
            const written = writeBridgeOverride(executable, {
              warn,
              version: selfVersion(),
              settings: wanted,
              authoritative: true,
            });
            await respondSettings(response, 200, {
              ok: written.ok === true,
              saved: stored.written,
              problems: normalized.problems,
              write: written,
              ...settingsView(),
            });
```

</details>

**依据 5 · 源码核查**：[lib/index.js:1814-1824](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L1814-L1824)

分别读取当前文件和启动比较结果。

<details>
<summary>查看原文（11行）</summary>

```text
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
          };
```

</details>

**依据 6 · 源码核查**：[lib/client.js:1985-1990](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/client.js#L1985-L1990)

用户可见的重启提示。

```text
      if (ready.restartRequired && host.saved.phase !== "saving") {
        notes.push(React.createElement("span", { key: "restart", className: "dwmc-warn" }, t.settingsRestart));
      }
      if (host.saved.body && Array.isArray(host.saved.body.problems) && host.saved.body.problems.length > 0) {
        notes.push(React.createElement("span", { key: "ignored", className: "dwmc-warn" }, t.settingsIgnored + " " + host.saved.body.problems.join(", ")));
      }
```

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 诊断能否代替一次真实任务，如何决定试用范围？

**研究主题**：场景与需求、效果与总成本、采用判断、新假设与验证

#### 完整回答

需要反复确认 Windows 测试环境是否具备自动化条件的维护者，可用诊断合并查看注册数量、窗口统计和显示缩放。探测出错会显示未测。即使枚举出多个窗口，也没有验证目标窗口就是本次要处理的文档，更没有证明最终内容正确。

目前宜观察。管理员需要维护程序、桥及授权，操作员还得逐次核对目标与结果。若准入条件满足，可用隔离样例把原诊断与分别显示会话决定、桥生效状态和目标窗口的原型作对照。按正确识别目标且撤销成功的任务统计误判、人工复核时间与图像调用费用。若误判不降或核验更慢，就保留人工检查。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:1674-1679](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L1674-L1679)

探测后组装报告。

```text
          async execute(_args, exec) {
            // Bounded and read-only; the probe resolves to `{ error }` instead
            // of throwing, so the report is printed either way.
            const probe = await probeDesktop();
            return { report: buildReport(scoped.tools, probe, exec?.agent, lookup) };
          },
```

**依据 2 · 源码核查**：[lib/index.js:1410-1418](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/index.js#L1410-L1418)

报告注册数量。

```text
  const inventory = toolInventory(tools);
  if (inventory !== null) {
    lines.push(`tools          : ${inventory.total} registered, ${inventory.bridged.length} bridged`);
    lines.push(
      `  bridged      : ${inventory.bridged.length === 0 ? "NONE — the bridge did not register any windows tool" : inventory.bridged.join(", ")}`,
    );
    if (inventory.bridged.length === 0) {
      advice.push(
        "No `mcp__windows__*` tool is registered. The bridge row ships disabled so DSH can boot on any network; install the dependency from Settings → Desktop, then restart DSH. If it is installed already, check the effective row below for `disabled`/`command` and the host log for `mcp-client(windows)` lines.",
```

**依据 3 · 源码核查**：[lib/desktop-probe.js:92-109](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/lib/desktop-probe.js#L92-L109)

探测边界和窗口统计。

<details>
<summary>查看原文（18行）</summary>

```text
export function describeProbe(probe) {
  if (probe === null || probe === undefined) {
    return { line: "not measured", notes: [] };
  }
  if (typeof probe.error === "string") {
    return { line: `not measured (${probe.error})`, notes: [] };
  }
  if (typeof probe.skipped === "string") {
    return { line: `not measured (${probe.skipped})`, notes: [] };
  }

  const uia = probe.uiaWindows;
  const handles = probe.windowHandles;
  const scale = probe.displayScale;
  const parts = [];
  parts.push(uia === null || uia === undefined ? "UI Automation unavailable" : `UI Automation sees ${uia} top-level window(s)`);
  if (handles !== null && handles !== undefined) parts.push(`${handles} window handle(s)`);
  if (scale !== null && scale !== undefined) parts.push(`display scale ${Math.round(scale * 100)}%`);
```

</details>

**依据 4 · 源码核查**：[cordis.patch.yml:88-90](https://github.com/helloHub1212/dsh-windows-mcp/blob/bd706441898c74d67e4f0e374e29094d12ff4965/cordis.patch.yml#L88-L90)

截图缩放影响细节和资源。

```text
          # Downscale screenshots (0.1–1.0) to cut image tokens. Lower it to
          # 0.5 if your budget is tight; raise it if small UI text is unreadable.
          WINDOWS_MCP_SCREENSHOT_SCALE: "0.75"
```

#### 缺口

- 缺少目标窗口和撤销结果的独立对照。
  **影响**：不能估计误操作损失与单位成本。
  **进一步探讨**：用无敏感内容的样例比较人工确认和诊断辅助的错误数。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
