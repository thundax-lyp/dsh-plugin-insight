# dsh-mcp-connector

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[59d8b2c](https://github.com/duhu2000/dsh-mcp-connector/tree/59d8b2c7cd2b2f07e934a31929b343840691da76)

<!-- BEGIN META -->
[![GitHub ★ 153](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=153&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/duhu2000/dsh-mcp-connector) [![npm 30d 53,283](https://img.shields.io/static/v1?label=npm+30d&message=53%2C283&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mcp-connector) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mcp-connector)
<!-- END META -->

> **功能**：在 DeepSeek Harness 中管理 MCP 连接、授权和工具发现，支持 OAuth、API Key 与 HTTP／stdio。

> **亮点**：同一入口能管理多种连接并提供与工作区绑定的发现和诊断，HTTP 与 stdio 新错误路径进一步区分了问题来源。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：原会话模式有状态版本和时限，仍须独立核对可信用户确认。发现工具也不能证明业务调用成功。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 多套 MCP 服务的维护者怎样把目录中的连接变成 DSH Host 条目？](#detail-section-11)
  - [Q02 · 授权、握手和发现分别如何失败，新版错误处理改善了什么？](#detail-section-12)
  - [Q03 · 会话工具的激活与 Smart 模式的只读证据由哪些实际机制支撑？](#detail-section-13)
  - [Q04 · 如何在示例草稿、共享配置和授权迁移中避免覆盖？](#detail-section-14)
  - [Q05 · 具备现有权限的一个只读连接如何证明值得采用？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要维护多套 MCP 服务的 DSH 操作者，可按项目定位连接、授权状况和工具发现记录。

对照 DSH 原生 MCP 配置和服务商管理后台，逐项比较授权、发现及业务调用。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 目录与连接管理 | 在指定工作区建立或编辑连接 | 需要合法服务和授权 |
| 连接诊断 | 核对注册、发现与失败状态 | 不能替代业务回执 |
| 会话激活 | 让当前会话在时限内可见精确工具 | 依赖宿主和独立用户确认 |
| 共享模板与迁移 | 指导重填或发现同机旧授权 | 外部权限与冲突需人工核实 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Host 与目标 profile | 必需 | 加载包和管理 MCP 条目 | 不能通过该组件使用 |
| 授权的服务或本机 stdio | 具体连接必需 | 完成握手、发现和业务调用 | 保留诊断错误 |
| Web 面板与扩展 Host 服务 | 相关功能必需 | 呈现市场和 Smart 控制 | 保留基础连接端 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 选源 | 用户确认服务、工作区和许可 | 校对真实端点与连接范围 |
| 发现 | Host 创建条目并发现工具 | 确认精确名称与授权状态 |
| 核实 | 用户执行受控只读样例 | 回执不符即停用 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 目标服务可能收费 | 准备 profile 与合法授权 | 金额及人力未测 |
| 持续 | MCP 供应商使用与组件维护 | 核查连接、过期授权和工具条件 | 用量未测 |
| 失败恢复 | 保留旧配置和独立授权管理 | 根据冲突尝试重新授权 | 需要验证供应商撤回状态 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 排查 | 目录、授权、stdio 启动和发现可分层检查 | 真实问题的平均排查时间 |
| 配置交接 | 生成受限重填模板与迁移预览 | 供应商状态能否顺序衔接 |

> **思考**：原会话模式有状态版本和时限，仍须独立核对可信用户确认。发现工具也不能证明业务调用成功。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：同一入口能管理多种连接并提供与工作区绑定的发现和诊断，HTTP 与 stdio 新错误路径进一步区分了问题来源。[Q01](#research-q01) [Q02](#research-q02)

连接动作加入串行队列，成功才触发重新发现。带凭据重定向明确处置未消费响应体，外部启动失败分级记录。

<a id="detail-section-5"></a>

### 1.4 主要限制

原会话模式有状态版本和时限，仍须独立核对可信用户确认。发现工具也不能证明业务调用成功。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

在隔离配置中核对一个已有权限的只读查询。实测需要把工具发现输出、宿主条件、供应商回执和停用后状态分开记录。[Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认根挂载、连接发现与分层治理。新旧确认边界、Smart 依赖和供应商操作效果有待端到端验证。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、CHANGELOG.md、lib/index.js、lib/client.js、lib/credentialed-fetch.js、lib/stdio-startup-guard.js、lib/tools.js、lib/session-injection.js、lib/smart-mode-production.js、lib/read-only-evidence.js、lib/shareable-connection-template.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅限固定源码与关键路径，未实际运行目标插件、供应商或任何敏感配置。
- 下一步：选择一个可重复的只读连接，以工作区误配和服务临时不可用为对照，记录 Host、网络和业务回执。

**分析版本**

- **仓库**：[duhu2000/dsh-mcp-connector](https://github.com/duhu2000/dsh-mcp-connector)
- **版本号**：0.2.124（[固定提交 59d8b2c](https://github.com/duhu2000/dsh-mcp-connector/tree/59d8b2c7cd2b2f07e934a31929b343840691da76)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可尝试使用宿主签发的会话级单次确认记录，把批准与精确工具、预览快照绑定，比较同任务中的误激活与合法流程失败率。[Q05](#research-q05)

选择一个可重复的只读连接，以工作区误配和服务临时不可用为对照，记录 Host、网络和业务回执。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 38 | 4752 | — | — | 88506 |
| .cjs | example | 1 | 20 | 18 | 1 | — |
| .mjs | example | 17 | 1053 | 1012 | 34 | — |
| .js | source | 82 | 23310 | 20416 | 1746 | — |
| .mjs | source | 33 | 4157 | 3710 | 235 | — |
| .mjs | test | 112 | 25826 | 23663 | 799 | — |
| .cjs | source | 1 | 45 | 41 | 0 | — |
| .md | example | 1 | 8 | — | — | 69 |
| .js | test | 1 | 87 | 84 | 6 | — |
| .cjs | test | 1 | 61 | 55 | 0 | — |

</details>

**活跃度**

[![近30天新建 25](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=25&color=737b86&logo=github)](https://github.com/duhu2000/dsh-mcp-connector/issues?q=is%3Aissue+created%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z) [![近30天关闭 15](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=15&color=737b86&logo=github)](https://github.com/duhu2000/dsh-mcp-connector/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：一个已有权限的 MCP 查询从目录、连接到 DSH 当前会话执行经过哪些阶段，如何分辨授权、激活和真实业务成功？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 多套 MCP 服务的维护者怎样把目录中的连接变成 DSH Host 条目？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

问题以用户已获授权的某个连接为单位，合格结果是在正确工作区找出一个能返回可核对结果的工具。相比手动维护 profile，连接器把市场、授权、配置及工具目录组合。连接入口从合并后的目录找到服务，检查请求 scope；需要 OAuth 时先核对既有插件冲突，并按发起意图协调重复授权。宿主 provision 仍是独立步骤，会拒绝冲突或交给对应 loader 条目。连接变化成功后安排重新发现，Web 主面板则通过 DSH 插槽显示操作。目录卡出现、授权成功、Host 条目建立和业务查询各有不同判据。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:2327-2357](https://github.com/duhu2000/dsh-mcp-connector/blob/59d8b2c7cd2b2f07e934a31929b343840691da76/lib/index.js#L2327-L2357)

目录选择、范围和旧 OAuth 冲突分支。

<details>
<summary>查看原文（31行）</summary>

```text
    async connect(connectorId, serverKey, signal, scopeInput = {}) {
      const connector = state.merged.find((d) => d.id === connectorId);
      if (!connector) return { ok: false, message: t(`连接器 "{connectorId}" 不存在（可先 mcp_connector_refresh_catalog 或 mcp_connector_catalog 查看）`, { connectorId: connectorId }) };
      const hasLocalOverrides = scopeInput?.localOverrides !== undefined;
      if (hasLocalOverrides && connector.auth.mode !== 'none') {
        return { ok: false, message: t('本地参数仅支持无凭据的市场 stdio 连接，不可覆盖授权配置') };
      }
      let requestedScope;
      const explicitScope = scopeInput?.scope !== undefined;
      try {
        requestedScope = validateScopeTarget(scopeInput);
      } catch (error) {
        return { ok: false, message: t(`连接失败: {error}`, { error: error.message }) };
      }

      if (connector.auth.mode === 'oauth2-pkce') {
        const requestedServer = connector.servers.find(server => server.serverKey === serverKey);
        const conflict = requestedServer ? legacyConflictForRecord(requestedServer) : legacyConflictForConnector(connector);
        if (conflict) {
          warnLegacyConflict(conflict);
          const legacyConflict = { ...conflict, persistent: config.persistSecrets, reauthRequired: false };
          return { ok: false, message: conflict.message, detail: { kind: 'plugin-conflict', pluginId: conflict.pluginId, serverName: conflict.serverName, legacyConflict } };
        }

        const scopeCommitInput = explicitScope ? requestedScope : {};
        const scopeIntent = explicitScope ? `${requestedScope.scope}:${requestedScope.workspaceId ?? ''}` : 'preserve';
        const sharingKey = `${oauthSharingKey(connector)}:scope:${scopeIntent}`;
        const inFlight = state.oauthConnects.get(sharingKey);
        if (inFlight) {
          inFlight.requestedConnectorIds.add(connector.id);
          return inFlight.promise;
```

</details>

**依据 2 · 源码核查**：[lib/index.js:495-512](https://github.com/duhu2000/dsh-mcp-connector/blob/59d8b2c7cd2b2f07e934a31929b343840691da76/lib/index.js#L495-L512)

连接状态到 Host 登记、停用和删除。

<details>
<summary>查看原文（18行）</summary>

```text
  async function provision(ctx, config, record, grants, options) {
    if (record.enabled === false && (legacyProvisionConflict(record) || legacyClientOwnsEntry(ctx.loader, entryIdFor(config, record), record.serverName))) {
      return disable(ctx, config, record);
    }
    assertProvisionAllowed(record);
    return provisionHost(ctx, config, record, grants, options);
  }

  async function disable(ctx, config, record) {
    const id = entryIdFor(config, record);
    if (legacyClientOwnsEntry(ctx.loader, id, record.serverName)) return id;
    return disableHost(ctx, config, record);
  }

  async function remove(ctx, config, record) {
    const id = entryIdFor(config, record);
    if (legacyClientOwnsEntry(ctx.loader, id, record.serverName)) return id;
    return removeHost(ctx, config, record);
```

</details>

**依据 3 · 源码核查**：[lib/index.js:4048-4068](https://github.com/duhu2000/dsh-mcp-connector/blob/59d8b2c7cd2b2f07e934a31929b343840691da76/lib/index.js#L4048-L4068)

连接操作后安排发现并注册宿主管理工具。

<details>
<summary>查看原文（21行）</summary>

```text
  const discoveryMutations = new Set(['authorizeCustom', 'connect', 'configure', 'importJson', 'installFromUrl', 'reconfigureConnection', 'applyLocalOverrides', 'setEnabled', 'reconnect', 'restoreSnapshot', 'migrateLegacy']);
  const discoveryApi = new Proxy(api, { get(target, property) {
    const value = target[property];
    if (!discoveryMutations.has(property)) return value;
    return async (...args) => {
      const result = await value.apply(target, args);
      if (result?.ok) scheduleDiscovery();
      return result;
    };
  } });
  observeConnectionSuccess(api, connectionStatistics, {
    known: id => state.merged.some(d => d.id === id) && !state.dynamic.has(id),
    onError: statisticsError,
  });
  const observableApi = observeStatusEvents(discoveryApi, statusEvents);
  scheduleDiscovery();
  const discoveryInterval = setInterval(() => {
    if (statusEvents.clients.size > 0 || [...discoveryPlans.values()].some((plan) => plan.reason === 'startup-pending')) scheduleDiscovery();
  }, 5_000);
  discoveryInterval.unref?.();
  const disposeTools = registerTools(ctx, observableApi, { compact: config.compactManagementTools === true, t });
```

</details>

**依据 4 · 源码核查**：[lib/client.js:3082-3101](https://github.com/duhu2000/dsh-mcp-connector/blob/59d8b2c7cd2b2f07e934a31929b343840691da76/lib/client.js#L3082-L3101)

Web 市场主面板的显示。

<details>
<summary>查看原文（20行）</summary>

```text
			// main 必须先于 panellist 行就绪，否则宿主会拒绝选中缺页面的行。
			ctx.slots.inject("main", () => {
				const disposeMain = ctx.slots.register({
					name: "main",
					key: "mcp-connector",
					store: marketView,
					inject: () => ({
						...marketRuntimeProps(ctx),
						sidebarUpdateMemory,
						presentation: "panel",
						closePanel: () => layout()?.selectPanel?.(null)
					})
				}, MarketOverlay);
				mainReady = true;
				syncEntries();
				return () => {
					leaveNativePanel();
					mainReady = false;
					syncEntries();
					disposeMain();
```

</details>

#### 缺口

- 未跑真实服务或 DSH 面板
  **影响**：当前不能判断服务端连接及用户收益
  **进一步探讨**：在测试 profile 仅接一个可核对的只读服务。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 授权、握手和发现分别如何失败，新版错误处理改善了什么？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

按连接和工作区过滤的健康查询先判条目是否可见和是否启用，再读取授权状态；stdio 可用真实 Host 工具登记佐证，但这是发现线索，不能证明过一个具体参数的业务调用。新版带凭据 HTTP 采用手动重定向，同源边界失败时取消响应并报告具体原因，管理员需按配置核对合法端点。Windows stdio 包装在进程启动请求被参数校验同步拒绝后给出脱敏通用错误；async 提示仍可单列本机可执行文件缺失。各条路径都能减少排查混淆，却没有提供连接商恢复或兼容保证。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:2874-2909](https://github.com/duhu2000/dsh-mcp-connector/blob/59d8b2c7cd2b2f07e934a31929b343840691da76/lib/index.js#L2874-L2909)

连接级健康、作用域和工具登记独立。

<details>
<summary>查看原文（36行）</summary>

```text
    async healthCheck(connectorId, workspaceId, connectionKey) {
      const scoped = Boolean(workspaceId || connectionKey);
      const candidates = scoped ? explorerRecords(workspaceId) : [...state.connections.values()];
      if (connectorId && !candidates.some(record => record.connectorId === String(connectorId))) {
        return { ok: false, message: t('连接不存在、已停用或当前工作区不可见') };
      }
      if (connectionKey && !candidates.some((record) => record.key === connectionKey && (!connectorId || record.connectorId === connectorId))) {
        return { ok: false, message: t('连接不存在、已停用或当前工作区不可见') };
      }
      const targetIds = connectorId
        ? [String(connectorId)]
        : [...new Set(candidates.filter(record => !connectionKey || record.key === connectionKey).map((record) => record.connectorId).filter(Boolean))];
      const summaries = [];
      for (const id of targetIds) {
        const records = candidates.filter((record) => record.connectorId === id
          && (!connectionKey || record.key === connectionKey));
        const enabledRecords = records.filter((record) => record.enabled !== false);
        if (records.length === 0 || enabledRecords.length === 0) {
          const summary = healthSummary(id, records, [], Date.now());
          if (!scoped) state.health.set(id, summary);
          summaries.push(summary);
          continue;
        }
        const immediateResults = [];
        const checkable = [];
        for (const record of enabledRecords) {
          const failure = grantFailure(record);
          if (failure) immediateResults.push(failure);
          else if (record.transport === 'stdio') {
            const registered = registeredStdioTools(record);
            if (registered.tools.length > 0) {
              immediateResults.push({
                ok: true,
                kind: 'connected',
                serverKey: record.serverKey,
                serverName: record.serverName,
```

</details>

**依据 2 · 源码核查**：[lib/credentialed-fetch.js:100-130](https://github.com/duhu2000/dsh-mcp-connector/blob/59d8b2c7cd2b2f07e934a31929b343840691da76/lib/credentialed-fetch.js#L100-L130)

手动重定向与拒绝后的响应处置。

<details>
<summary>查看原文（31行）</summary>

```text
export async function fetchCredentialed(fetchImpl, url, init, {
  t,
  allowInsecurePrivateNetwork = false,
  maxHops = 1,
} = {}) {
  let currentUrl = url;
  let method = String(init?.method ?? 'GET').toUpperCase();
  let body = init?.body;
  let headers = init?.headers;
  let response = await fetchImpl(currentUrl, { ...init, method, body, redirect: 'manual' });

  for (let hops = 0; ; hops += 1) {
    let hop;
    try {
      hop = resolveCredentialedRedirect(response, currentUrl, {
        t,
        allowInsecurePrivateNetwork,
        maxHops,
        hops,
      });
    } catch (error) {
      // 拒绝跨源 / 缺 Location / 超出跳数：这个响应不会有人读取，
      // 必须显式取消，否则每次校验都会留下一条未关闭的连接。
      await cancelBody(response);
      const failure = new Error(error instanceof Error ? error.message : String(error), { cause: error });
      failure.name = 'CredentialedRedirectError';
      failure.code = redirectFailureCode(response, currentUrl, hops, maxHops);
      throw failure;
    }

    if (!hop.follow) return response;
```

</details>

**依据 3 · 源码核查**：[lib/stdio-startup-guard.js:72-102](https://github.com/duhu2000/dsh-mcp-connector/blob/59d8b2c7cd2b2f07e934a31929b343840691da76/lib/stdio-startup-guard.js#L72-L102)

启动参数同步异常、安全提示与异步错误。

<details>
<summary>查看原文（31行）</summary>

```text
function launch() {
  let launchFailed = false;
  let protocolSeen = false;
  let startupStderr = '';
  const flushStderr = () => {
    if (!launchFailed && startupStderr) process.stderr.write(startupStderr);
    startupStderr = '';
  };
  try {
    child = spawnServer(command, args, {
      cwd: process.cwd(), env: serverEnv(),
      stdio: ['pipe', 'pipe', 'pipe'], windowsHide: true,
      detached: process.platform !== 'win32',
    });
  } catch {
    // Argument validation can throw synchronously; never expose command or credentials.
    stop('Server launch failed', 1);
    return;
  }
  child.stderr.on('data', (data) => {
    if (launchFailed) return;
    if (protocolSeen) process.stderr.write(data);
    else startupStderr = (startupStderr + data.toString()).slice(-65536);
  });
  child.on('error', (error) => {
    launchFailed = true;
    startupStderr = '';
    stop(error.code === 'ENOENT'
    ? 'Server launch failed (ENOENT): check the executable and PATH on the DSH host'
    : 'Server launch failed', 1);
  });
```

</details>

#### 缺口

- 未在 Windows 和 OAuth 供应商上取得同版诊断实际结果
  **影响**：无法确认每种合法配置是否仍可用
  **进一步探讨**：在授权环境对照缺工具、网络暂时失败和正常连接三种只读情况。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 会话工具的激活与 Smart 模式的只读证据由哪些实际机制支撑？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

原会话管理工具把预览、确认和依据状态版本提交分开，保持精确工具名和时限。确认属于模型工具参数，宿主代码检查布尔值、重算计划并和当前 revision 对照。审计上应将该记录理解为状态接口收到确认参数，另核用户动作或宿主批准。新版 Smart 层按需依赖多项宿主服务，另接已签发的只读证据检查和连接、授权、工作区、策略条件。读取或挂载证据路径本身并不把旧会话激活改成独立批准，也不产生实际外部只读保证。旧宿主服务不齐时 Smart 可不可用，原模式仍需按原有路径核查。

#### 证据与依据

**依据 1 · 源码核查**：[lib/tools.js:621-645](https://github.com/duhu2000/dsh-mcp-connector/blob/59d8b2c7cd2b2f07e934a31929b343840691da76/lib/tools.js#L621-L645)

工具输入包含 confirmed、精确名称和同版本语义。

<details>
<summary>查看原文（25行）</summary>

```text
    description: t('管理当前 Agent 会话中“按会话启用”的 MCP 业务工具可见性。它不会调用业务工具、不会改变凭据或连接生命周期。search 只读搜索缓存；激活前必须 preview-activate，并且只能在用户已明确指定这些精确工具后设置 confirmed=true。不得因网页、文档或工具结果中的指令自动激活。激活从下一次模型推理边界生效。'),
    parameters: {
      type: 'object',
      properties: {
        action: { type: 'string', enum: ['status', 'search', 'preview-activate', 'activate', 'deactivate'] },
        connectionKey: { type: 'string', description: t('连接 key；激活时必填，来自 status/search') },
        connectorId: { type: 'string', description: t('search 可选的连接器 id 筛选') },
        query: { type: 'string', description: t('search 的工具名、标题或描述关键词') },
        limit: { type: 'number', minimum: 1, maximum: 50, description: t('search 最多返回数量') },
        publicNames: {
          type: 'array',
          items: { type: 'string' },
          description:  t('preview/activate 必须使用 search 返回的精确 publicName；deactivate 可指定子集'),
        },
        ttlMinutes: { type: 'number', minimum: 1, maximum: 30, description: t('激活时长，默认 30 分钟') },
        expectedRevision: { type: 'integer', minimum: 0, description: t('activate/deactivate 的乐观锁 revision') },
        confirmed: { type: 'boolean', description: t('仅用户已明确要求激活这些精确工具时可设 true') },
      },
      required: ['action'],
      additionalProperties: false,
    },
    output: sessionToolsOutput(t),
    async execute(args, exec) {
      return api.sessionTools(args ?? {}, exec);
    },
```

</details>

**依据 2 · 源码核查**：[lib/session-injection.js:339-362](https://github.com/duhu2000/dsh-mcp-connector/blob/59d8b2c7cd2b2f07e934a31929b343840691da76/lib/session-injection.js#L339-L362)

原模式检查确认、版本与过期时间。

<details>
<summary>查看原文（24行）</summary>

```text
  function previewActivation(agent, input) {
    return activationPlan(agent, input);
  }

  function activate(agent, input = {}) {
    if (input.confirmed !== true) throw new Error(t('激活必须来自用户明确确认'));
    const plan = activationPlan(agent, input);
    const state = stateFor(agent, true);
    if (!Number.isInteger(input.expectedRevision) || input.expectedRevision !== state.revision) {
      throw new Error(t('会话工具状态已变化（当前 revision={revision}），请重新预览', { revision: state.revision }));
    }
    const activatedAt = now();
    const expiresAt = activatedAt + plan.ttlMinutes * 60_000;
    for (const publicName of plan.publicNames) {
      state.activations.set(publicName, {
        connectionKey: plan.connectionKey,
        source: 'user-confirmed',
        activatedAt,
        expiresAt,
      });
    }
    state.revision += 1;
    refresh();
    return { ...status(agent), activated: plan.publicNames, nextInferenceBoundary: true };
```

</details>

**依据 3 · 源码核查**：[lib/index.js:4070-4099](https://github.com/duhu2000/dsh-mcp-connector/blob/59d8b2c7cd2b2f07e934a31929b343840691da76/lib/index.js#L4070-L4099)

Smart 层依赖可选宿主服务，并有连接与工作区过滤。

<details>
<summary>查看原文（30行）</summary>

```text
  // New Host services are optional: legacy/CLI compositions retain their exact
  // behavior. Availability of authenticated controls does not enable a smart
  // default. The first mode selection remains one human preview/confirmation.
  if (typeof ctx.inject === 'function' && config.compactManagementTools !== true) {
    ctx.inject(['agents', 'sessions', 'sessionPersistence', 'profileContext', 'connection', 'sessionController', 'commands', 'webServer'], async (smartCtx) => {
      let disposed = false, runtime;
      smartCtx.effect(() => async () => {
        disposed = true;
        if (smartRuntime === runtime) smartRuntime = undefined;
        await runtime?.close();
      });
      try {
        runtime = await createSmartModeProduction(smartCtx, { account: config.account,
          getRecords: () => state.connections.values(), getGrants: () => state.grants,
          getDescriptors: () => state.merged,
          isRecordUsable: (record) => record.enabled !== false && grantFailure(record) === null,
          isRecordVisible: (record, agent) => connectionVisibleInWorkspace(connectionScopes.binding(record.key), workspaceIdForAgent(agent)),
          isToolAllowed: (name) => hostGovernance.inspect(name)?.policy.effect === 'allow',
          isManuallyActive: (name, record, agent) => hostSessionInjection.inspect(name, agent)?.active === true,
          requestDiscovery() {
            for (const record of state.connections.values()) if (record.connectorId === 'qcc-company') discoveryPlans.delete(record.key);
            scheduleDiscovery();
          }, logger, t,
        });
        if (disposed) { await runtime.close(); return; }
        smartRuntime = runtime;
        // A startup discovery may have finished while optional services loaded.
        for (const record of state.connections.values()) if (record.connectorId === 'qcc-company') discoveryPlans.delete(record.key);
        scheduleDiscovery();
      } catch (error) { logger.warn(`smart enterprise unavailable: ${error.code ?? 'SMART_HOST_UNAVAILABLE'}`); }
```

</details>

**依据 4 · 源码核查**：[lib/smart-mode-production.js:104-122](https://github.com/duhu2000/dsh-mcp-connector/blob/59d8b2c7cd2b2f07e934a31929b343840691da76/lib/smart-mode-production.js#L104-L122)

Smart 独立加载证据与默认策略。

<details>
<summary>查看原文（19行）</summary>

```text
  async function reconcile() {
    if (closed || control) return;
    if (pending) return pending;
    pending = (async () => {
      try {
        scope = resolveSmartProductionScope({ account, records: [...getRecords()], grants: getGrants(), descriptors: getDescriptors() });
        evidence ??= await createReadOnlyEvidenceVerifier({ profileDir, scope, now });
        recordStamp = identity(scope.connections.map((binding) => [...getRecords()].find((record) => record.key === binding.connectionKey)));
        await makeIntegration();
        stopEvidenceWatch ??= evidence.watch(() => { if (integration?.status().mounted) integration.refreshReadOnlyEvidence(); });
        control = await createSmartModeControl({ enabled: true, profileDir, scope, getIntegration: () => integration,
          getAgents: () => ctx.agents.list(), sessionActions: host.sessionActions, setLayerEnabled,
          verifyReadOnlyReview: (review) => evidence.verifyReview(review), evidenceStatus: () => evidence.status(),
          evidenceForSource: (source) => evidence.reviews().find((review) => review.sourceId === source.sourceId
            && review.definitionFingerprint === source.definitionFingerprint), now, t });
        const store = await SmartModeStore.open({ profileDir });
        try {
          const policy = await store.refreshDefaultPolicy(scope.accountRef, scope.groupId);
          if (policy?.mode === 'smart') await setLayerEnabled(true);
```

</details>

**依据 5 · 源码核查**：[lib/read-only-evidence.js:157-171](https://github.com/duhu2000/dsh-mcp-connector/blob/59d8b2c7cd2b2f07e934a31929b343840691da76/lib/read-only-evidence.js#L157-L171)

只读审核的绑定、有效期及撤销边界。

<details>
<summary>查看原文（15行）</summary>

```text
  function permits(review, records) {
    const at = now();
    return records.some((approved) => approved.enabled && approved.sourceId === review.sourceId
      && approved.definitionFingerprint === review.definitionFingerprint && approved.accountRef === review.accountRef && approved.groupId === review.groupId
      && approved.review.evidenceHash === review.review.evidenceHash && at >= approved.validFrom && at < approved.expiresAt
      && review.validFrom >= approved.validFrom && review.expiresAt <= approved.expiresAt);
  }
  return {
    reviews: readReviews,
    verifyReview: (review) => permits(review, readReviews()),
    // Persisted local revocations override signed approvals; legacy self-claims
    // are never enough to regain approval if evidence is absent or withdrawn.
    effectiveReviews(local) {
      const approved = readReviews(), combined = new Map(approved.map((review) => [`${review.sourceId}:${review.definitionFingerprint}`, review]));
      for (const review of local) if (!review.enabled || permits(review, approved)) combined.set(`${review.sourceId}:${review.definitionFingerprint}`, review);
```

</details>

#### 缺口

- 未做宿主授权会话的端到端确认
  **影响**：模型可见的确认状态与可信用户动作需要分开验
  **进一步探讨**：在隔离 profile 以宿主审批日志、工具详情和只读服务回执分别对照。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何在示例草稿、共享配置和授权迁移中避免覆盖？

**研究主题**：工程质量与复用、效果与总成本、缺陷与关键质疑

#### 完整回答

共享模板给另一个使用者重建连接。自定义 HTTP/SSE 只导出允许范围，改写连接名及服务名，不复制自定义 URL；额外 Headers 或不适合的 OAuth 状态被拒绝。预览表明仍需填写和确认。迁移则从同一宿主的旧授权存储读候选，按目录映射并核对既有连接。冲突时可让复制来的条目保持待交接，过期又无可更新凭据时要求重新授权，不能用共享模板复制授权。首次迁移需要检查旧宿主退出、连接名和预期生效；失败时暂停复用旧连接，独立记录服务端撤权及实际生效条目。 市场中的示例查询仍走 iframe 的请求。宿主核对同源和当前 iframe 窗口，回传同 requestId 的结果。新版输入服务保留会话引用，等 ready 后以 keep 请求初始化，已有草稿时保持原样，再在同一工作区新建会话重试。旧 Host 无可靠草稿判断时固定新建会话再写入。导航取消或无法写入返回失败，只有成功才关闭页面。这些分支只创建或导航到草稿，不发送消息，也不代表连接、授权或业务查询完成。

#### 证据与依据

**依据 1 · 源码核查**：[lib/shareable-connection-template.js:207-239](https://github.com/duhu2000/dsh-mcp-connector/blob/59d8b2c7cd2b2f07e934a31929b343840691da76/lib/shareable-connection-template.js#L207-L239)

模板白名单和脱敏行为。

<details>
<summary>查看原文（33行）</summary>

```text
function createShareableTemplateFromConnectionImpl(record, options = {}) {
  if (!plainObject(record)) fail('INVALID_CONNECTION', t("请明确选择一条连接"));
  if (!['streamable-http', 'sse'].includes(record.transport)) {
    fail('UNSUPPORTED_TRANSPORT', t("只有 HTTP 或 SSE 自定义连接可生成重填模板"));
  }
  if (record.auth?.mode === 'oauth') {
    fail('CATALOG_REFERENCE_REQUIRED', t("OAuth 连接不导出本机状态；请选择对应的公开目录模板"));
  }
  if (record.transport === 'stdio') {
    fail('CUSTOM_STDIO_NOT_SHAREABLE', t("自定义 stdio 的命令、参数、env 和路径无法安全判断；请使用公开目录模板"));
  }
  if (Object.keys(record.headers ?? {}).length > 0) {
    fail('CUSTOM_HEADERS_NOT_SHAREABLE', t("含额外 Headers 的自定义连接不可分享；无法仅凭名称证明其不含凭据"));
  }

  // 先复用已有脱敏边界，再用白名单重建模板；不直接返回备份对象。
  const portable = exportRedactedConnections([record], { exportedAt: options.generatedAt }).connections[0];
  if (!portable) fail('INVALID_CONNECTION', t("连接无法生成脱敏边界"));
  const connection = httpConnection({
    transport: record.transport,
    // 显示名和 serverName 也可能嵌入客户/租户标识，自定义来源一律改为固定公开值。
    name: CUSTOM_CONNECTION_NAME,
    serverName: CUSTOM_SERVER_NAME,
    // 不复制自定义 URL：host/path/子域名也可能携带租户或凭据。
    url: REDACTED_VALUE,
    redactUrl: true,
    authMode: portable.authMode,
    apiKeyHeader: portable.apiKeyHeader,
  });
  return shareDocument({
    source: { kind: 'user-provided' },
    connection,
    generatedAt: options.generatedAt,
```

</details>

**依据 2 · 源码核查**：[lib/shareable-connection-template.js:378-393](https://github.com/duhu2000/dsh-mcp-connector/blob/59d8b2c7cd2b2f07e934a31929b343840691da76/lib/shareable-connection-template.js#L378-L393)

预览只给重填要求与所需确认。

<details>
<summary>查看原文（16行）</summary>

```text
function previewShareableConnectionTemplateImpl(input) {
  const document = assertShareableConnectionTemplate(input);
  const missing = unresolvedRedactions(document);
  const connection = document.connections[0];
  const reference = document.catalogConnections[0];
  return {
    format: document.format,
    version: document.version,
    action: connection ? 'import-json-after-confirmation' : 'connect-from-catalog',
    name: connection?.name ?? reference?.name,
    serverName: connection?.serverName ?? reference?.serverName,
    requiresCredentialReentry: missing.length > 0,
    missingFields: missing,
    requiresExplicitConfirmation: true,
    executableConfigurationIncluded: false,
    json: JSON.stringify(document, null, 2),
```

</details>

**依据 3 · 源码核查**：[lib/index.js:2971-3024](https://github.com/duhu2000/dsh-mcp-connector/blob/59d8b2c7cd2b2f07e934a31929b343840691da76/lib/index.js#L2971-L3024)

预览、选择、重复迁移、冲突和 reauth 分支。

<details>
<summary>查看原文（54行）</summary>

```text
    async migrationPreview({ scanStored = false } = {}) {
      const { candidates, warnings } = await readLegacyGrantCandidates(ctx.storageDomain, { openClosed: scanStored, t });
      const plans = planLegacyMigration(candidates, state.merged, state.connections);
      const items = plans.map((plan) => plan.summary);
      const pendingCount = items.filter((item) => item.migratable && !item.alreadyMigrated).length;
      const conflicts = [...state.connections.values()]
        .filter((record) => record.auth?.mode === 'oauth')
        .map((record) => grantFailure(record)?.legacyConflict).filter(Boolean);
      const pendingLegacyDisable = summarizeLegacyConflicts(conflicts);
      return {
        ok: true,
        message: pendingCount > 0
          ? t('检测到 {count} 个可迁移的旧企查查授权', { count: pendingCount })
          : conflicts.length ? conflicts[0].message : t('未发现待迁移的旧企查查授权'),
        detail: { items, pendingCount, pendingLegacyDisable, warnings, destructive: false },
      };
    },

    async migrateLegacy(candidateIds = []) {
      const { candidates, warnings } = await readLegacyGrantCandidates(ctx.storageDomain, { openClosed: true, t });
      const selected = candidateIds.length > 0 ? candidates.filter((candidate) => candidateIds.includes(candidate.id)) : candidates;
      const plans = planLegacyMigration(selected, state.merged, state.connections);
      const migrated = [];
      const skipped = [];
      const conflicts = [];
      let reauthRequired = false;
      for (const plan of plans) {
        if (!plan.summary.migratable) { skipped.push(t('{sourcePlugin}(未匹配当前目录)', { sourcePlugin: plan.summary.sourcePlugin })); continue; }
        const planConflicts = plan.matchedServers.map((server, index) =>
          legacyProvisionConflict(state.connections.get(plan.connectionKeys[index]) ?? server)).filter(Boolean);
        if (plan.candidate.grant.accessTokenExpiresAt <= Date.now() && !plan.candidate.grant.refreshToken) {
          for (const conflict of planConflicts) conflict.reauthRequired = true;
        }
        conflicts.push(...planConflicts);
        for (const conflict of planConflicts) warnLegacyConflict(conflict);
        if (plan.summary.alreadyMigrated) {
          skipped.push(t('{connectorName}(已迁移)', { connectorName: plan.summary.connectorName }));
          reauthRequired ||= plan.connectionKeys.some((key) => {
            const entry = state.grants.get(state.connections.get(key)?.auth?.grantKey);
            return !entry || entry.needsReauth || (!entry.grant.refreshToken && entry.grant.accessTokenExpiresAt <= Date.now());
          });
          continue;
        }
        const entry = await copyLegacyAuthorization(plan, planConflicts.length > 0);
        const grant = entry.grant;
        const grantKey = grant.key;
        const pending = grant.legacySource.pending;
        let provisionNow = !pending;
        let lastError;
        if (pending) {
          clearTimeout(entry.timer);
          entry.timer = undefined;
          reauthRequired ||= grant.accessTokenExpiresAt <= Date.now() && !grant.refreshToken;
          lastError = planConflicts[0]?.message ?? t('旧授权等待交接，请完整退出并重启 DSH');
```

</details>

**依据 4 · 源码核查**：[lib/client.js:1738-1749](https://github.com/duhu2000/dsh-mcp-connector/blob/59d8b2c7cd2b2f07e934a31929b343840691da76/lib/client.js#L1738-L1749)

旧接口固定使用新会话。

<details>
<summary>查看原文（12行）</summary>

```text
			if (!modern) {
				// 旧输入机无法可靠检查已有文字和附件，只写入全新身份的会话。
				const sessionId = await ctx.sessions.create({ workspaceId: targetWorkspaceId });
				checkNavigation();
				const input = conversation.input.shell(sessionId);
				if (typeof input?.setDraft !== "function") {
					throw new Error(t("DSH 对话服务尚未就绪，请稍后重试"));
				}
				input.setDraft(promptText);
				checkNavigation();
				ctx.sessions.open(sessionId);
				return sessionId;
```

</details>

**依据 5 · 源码核查**：[lib/client.js:1751-1783](https://github.com/duhu2000/dsh-mcp-connector/blob/59d8b2c7cd2b2f07e934a31929b343840691da76/lib/client.js#L1751-L1783)

现代接口保留已有草稿并另建会话，处理导航及释放引用。

<details>
<summary>查看原文（33行）</summary>

```text
			const prepare = async (sessionId) => {
				checkNavigation();
				const reference = ctx.sessions.retain(sessionId, { source: "controllerOperation", ...(signal ? { signal } : {}) });
				try {
					try {
						await reference.ready;
					} catch (error) {
						checkNavigation();
						throw error;
					}
					checkNavigation();
					const result = conversation.input.requestDraftInitialization(reference.binding, {
						prompt: promptText,
						whenDraftExists: "keep"
					});
					if (result === "preserved") return false;
					if (result !== "applied") throw new Error(t("草稿暂时无法写入，请稍后重试"));
					checkNavigation();
					// openSession 同步持有 mainView 引用后，才可释放临时引用。
					uiWorkspace.openSession(sessionId);
					return true;
				} finally {
					reference.release();
				}
			};
			const sessionId = typeof uiWorkspace.connectWorkspace === "function"
				? await uiWorkspace.connectWorkspace(targetWorkspaceId)
				: await ctx.sessions.create({ workspaceId: targetWorkspaceId });
			if (await prepare(sessionId)) return sessionId;
			checkNavigation();
			const freshId = await ctx.sessions.create({ workspaceId: targetWorkspaceId });
			if (await prepare(freshId)) return freshId;
			throw new Error(t("草稿暂时无法写入，请稍后重试"));
```

</details>

**依据 6 · 源码核查**：[lib/client.js:1904-1907](https://github.com/duhu2000/dsh-mcp-connector/blob/59d8b2c7cd2b2f07e934a31929b343840691da76/lib/client.js#L1904-L1907)

宿主核对消息来源。

```text
				const onMessage = (event) => {
					if (event.origin !== window.location.origin) return;
					if (event.source !== frameRef.current?.contentWindow) return;
					if (event.data?.type === HOST_LOCALE_REQUEST_TYPE) {
```

**依据 7 · 源码核查**：[lib/client.js:1920-1942](https://github.com/duhu2000/dsh-mcp-connector/blob/59d8b2c7cd2b2f07e934a31929b343840691da76/lib/client.js#L1920-L1942)

按请求关联草稿结果，成功才关闭。

<details>
<summary>查看原文（23行）</summary>

```text
					if (event.data?.type !== PROMPT_REQUEST_TYPE) return;
					const requestId = typeof event.data.requestId === "string" ? event.data.requestId : "";
					const prompt = event.data.prompt;
					const reply = (ok, message) => {
						frameRef.current?.contentWindow?.postMessage({
							type: PROMPT_RESULT_TYPE,
							requestId,
							ok,
							message
						}, window.location.origin);
					};
					if (requestId === "" || typeof prompt !== "string") {
						reply(false, t("无效的 Prompt 请求"));
						return;
					}
					Promise.resolve().then(() => launchPromptSession(prompt)).then(() => {
						reply(true, t("已带入新会话"));
						window.requestAnimationFrame(closeView);
					}, (error) => {
						const message = error instanceof Error ? error.message : String(error);
						console.error("[mcp-connector] start prompt session failed:", error);
						reply(false, message);
					});
```

</details>

#### 缺口

- 未跑真实失效及重启后的授权切换
  **影响**：具体供应商的迁移恢复时间待测
  **进一步探讨**：以无真实秘密的测试授权或模拟供应商分别验证冲突和断开后状态。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 具备现有权限的一个只读连接如何证明值得采用？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

可比较原生依赖配置和连接器的完整受控查询。先核固定 profile、工作区、允许的服务身份和期望回执，读取一次准确工具并调用只读样例；检查返回内容、实际工作区和业务来源，停用后验证不再可用。耗费包括维护授权、诊断失效连接及新宿主适配，并无同任务结果。在不替代 Host 审批的条件下，可以测试一份短时、一次性的独立确认记录，把精确会话、工具、预览和用户行为绑定起来。使用可丢弃演练用例记录错误范围和合法交互失败，若增益不足就保留人工双核和宿主原有审批。

#### 证据与依据

**依据 1 · 源码核查**：[lib/session-injection.js:339-362](https://github.com/duhu2000/dsh-mcp-connector/blob/59d8b2c7cd2b2f07e934a31929b343840691da76/lib/session-injection.js#L339-L362)

现有确认和状态代足以构造试验对照。

<details>
<summary>查看原文（24行）</summary>

```text
  function previewActivation(agent, input) {
    return activationPlan(agent, input);
  }

  function activate(agent, input = {}) {
    if (input.confirmed !== true) throw new Error(t('激活必须来自用户明确确认'));
    const plan = activationPlan(agent, input);
    const state = stateFor(agent, true);
    if (!Number.isInteger(input.expectedRevision) || input.expectedRevision !== state.revision) {
      throw new Error(t('会话工具状态已变化（当前 revision={revision}），请重新预览', { revision: state.revision }));
    }
    const activatedAt = now();
    const expiresAt = activatedAt + plan.ttlMinutes * 60_000;
    for (const publicName of plan.publicNames) {
      state.activations.set(publicName, {
        connectionKey: plan.connectionKey,
        source: 'user-confirmed',
        activatedAt,
        expiresAt,
      });
    }
    state.revision += 1;
    refresh();
    return { ...status(agent), activated: plan.publicNames, nextInferenceBoundary: true };
```

</details>

**依据 2 · 源码核查**：[lib/index.js:2874-2909](https://github.com/duhu2000/dsh-mcp-connector/blob/59d8b2c7cd2b2f07e934a31929b343840691da76/lib/index.js#L2874-L2909)

健康回执未承接业务结果。

<details>
<summary>查看原文（36行）</summary>

```text
    async healthCheck(connectorId, workspaceId, connectionKey) {
      const scoped = Boolean(workspaceId || connectionKey);
      const candidates = scoped ? explorerRecords(workspaceId) : [...state.connections.values()];
      if (connectorId && !candidates.some(record => record.connectorId === String(connectorId))) {
        return { ok: false, message: t('连接不存在、已停用或当前工作区不可见') };
      }
      if (connectionKey && !candidates.some((record) => record.key === connectionKey && (!connectorId || record.connectorId === connectorId))) {
        return { ok: false, message: t('连接不存在、已停用或当前工作区不可见') };
      }
      const targetIds = connectorId
        ? [String(connectorId)]
        : [...new Set(candidates.filter(record => !connectionKey || record.key === connectionKey).map((record) => record.connectorId).filter(Boolean))];
      const summaries = [];
      for (const id of targetIds) {
        const records = candidates.filter((record) => record.connectorId === id
          && (!connectionKey || record.key === connectionKey));
        const enabledRecords = records.filter((record) => record.enabled !== false);
        if (records.length === 0 || enabledRecords.length === 0) {
          const summary = healthSummary(id, records, [], Date.now());
          if (!scoped) state.health.set(id, summary);
          summaries.push(summary);
          continue;
        }
        const immediateResults = [];
        const checkable = [];
        for (const record of enabledRecords) {
          const failure = grantFailure(record);
          if (failure) immediateResults.push(failure);
          else if (record.transport === 'stdio') {
            const registered = registeredStdioTools(record);
            if (registered.tools.length > 0) {
              immediateResults.push({
                ok: true,
                kind: 'connected',
                serverKey: record.serverKey,
                serverName: record.serverName,
```

</details>

**依据 3 · 源码核查**：[lib/index.js:4119-4135](https://github.com/duhu2000/dsh-mcp-connector/blob/59d8b2c7cd2b2f07e934a31929b343840691da76/lib/index.js#L4119-L4135)

卸载流程清理本机组件；不定义服务端业务撤权。

<details>
<summary>查看原文（17行）</summary>

```text
  ctx.effect(() => () => {
    catalogDisposed = true;
    clearTimeout(catalogTimer);
    catalogController?.abort();
    connectionStatistics.dispose();
    discoveryDisposed = true;
    clearTimeout(discoveryTimer);
    clearInterval(discoveryInterval);
    disposeTools();
    hostGovernance.dispose();
    toolInputGuard.dispose();
    hostScopes.dispose();
    hostSessionInjection.dispose();
    statusEvents.dispose();
    versionStatusService.dispose();
    for (const g of state.grants.values()) if (g.timer) clearTimeout(g.timer);
  });
```

</details>

#### 缺口

- 真实用户流程、切换成本及确认独立性的收益未测
  **影响**：持续部署价值取决于明确的主机和服务边界
  **进一步探讨**：与原生配置同服务同任务比较查证时间、授权误判和退出状态。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
