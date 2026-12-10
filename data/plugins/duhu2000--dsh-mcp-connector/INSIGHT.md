# MCP Connector

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[daabfde](https://github.com/duhu2000/dsh-mcp-connector/tree/daabfdea5f0bc470b983f14cf90f52d1715900b6)

<!-- BEGIN META -->
[![GitHub ★ 158](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=158&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/duhu2000/dsh-mcp-connector) [![npm 30d 67,700](https://img.shields.io/static/v1?label=npm+30d&message=67%2C700&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mcp-connector) [![最新发布 2026-12-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mcp-connector)
<!-- END META -->

> **功能**：在 DSH 编辑、授权和发现 MCP 连接，按工作区控制工具，并预览 JSON 导入。

> **亮点**：[Q01](#research-q01) 与 [Q03](#research-q03) 把导入复核、注册与实际工作区组织在一起。

> **主要限制**：[Q02](#research-q02) 的授权回执、[Q03](#research-q03) 的宿主 guard 均需要运行时验证，目录成功不能证明业务可访问。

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
  - [Q01 · JSON 导入怎样落到正确 DSH 工作区？](#detail-section-11)
  - [Q02 · 授权回执能说明什么？](#detail-section-12)
  - [Q03 · 切换工作区后 Smart 模式与会话工具怎样重算？](#detail-section-13)
  - [Q04 · 预览启用和共享、授权迁移有何区别？](#detail-section-14)
  - [Q05 · 如何证明一个已授权的连接值得迁移？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护多个已有使用权限的 MCP 服务，需要在正确工作区找到可核对的工具。

手工维护 DSH MCP 条目，并在各会话检查工具可用。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

#### 可用能力

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 导入 | 预览、测试、启用 | 测试存在进程或网络影响 |
| 作用域 | 选择工作区和激活 | 依赖宿主守卫和真实权限 |

**流程与依赖**

#### 启动与依赖

| 依赖 | 用途 | 缺失时 |
| --- | --- | --- |
| DSH 和实际工具守卫 | 挂载客户端与 project scope | 无法保证同样范围 |
| 有权使用的 MCP 服务 | 真实业务工具调用 | 握手或授权可能失败 |

#### 启动步骤

| 步骤 | 动作 | 验收 |
| --- | --- | --- |
| 预览 | 选一个已授权测试服务 | 身份、工作区可核 |
| 验证 | 连通并实际只读查询 | 返回可追溯且无其他 workspace 条目 |
| 完成 | 核撤销或停用 | 工具在该范围退出 |

**效果与成本**

#### 成本

| 阶段 | 资源 | 人工与未知 |
| --- | --- | --- |
| 初设 | 安装、服务及授权依赖 | 逐项核对状态 |
| 持续 | 续期、日志与模型工具调用 | 真实成本未测 |

#### 效果

| 结果 | 证据 | 未知 |
| --- | --- | --- |
| 目录装配 | 原生工具与范围 | 当前兼容性 |
| 状态核对 | 预览启用与进度 | 真实业务范围和成本 |

> **思考**：[Q02](#research-q02) 的授权回执、[Q03](#research-q03) 的宿主 guard 均需要运行时验证，目录成功不能证明业务可访问。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 与 [Q03](#research-q03) 把导入复核、注册与实际工作区组织在一起。

[Q01](#research-q01) 分开了预览、测试和提交，[Q03](#research-q03) 响应工作区变化刷新。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的授权回执、[Q03](#research-q03) 的宿主 guard 均需要运行时验证，目录成功不能证明业务可访问。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 继续小组样本试用，独立检查实际查询与停用。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

0.2.125 已核查 JSON 预览、取消与工作区装配。既有共享及权限限制保留，未做宿主实跑。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、lib/index.js、lib/connectors/oauth-connector.js、lib/credentialed-fetch.js、CHANGELOG.md、lib/session-injection.js、lib/shareable-connection-template.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：与最后成功源码 59d8b2c7cd2b2f07e934a31929b343840691da76 对照。未实际安装、启动外部 MCP、登录或导入用户配置。
- 下一步：用已授权隔离样本验收导入、只读查询、切换和撤销。

**分析版本**

- **仓库**：[duhu2000/dsh-mcp-connector](https://github.com/duhu2000/dsh-mcp-connector)
- **版本号**：0.2.125（[固定提交 daabfde](https://github.com/duhu2000/dsh-mcp-connector/tree/daabfdea5f0bc470b983f14cf90f52d1715900b6)）
- **版本日期**：2026-12-09（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 将用户动作、精确工具和工作区绑定到短期回执，并对照误判。

用已授权隔离样本验收导入、只读查询、切换和撤销。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 38 | 4766 | — | — | 88805 |
| .cjs | example | 1 | 20 | 18 | 1 | — |
| .mjs | example | 17 | 1053 | 1012 | 34 | — |
| .js | source | 86 | 23950 | 21015 | 1756 | — |
| .mjs | source | 34 | 4234 | 3781 | 236 | — |
| .mjs | test | 118 | 26931 | 24674 | 822 | — |
| .cjs | source | 1 | 45 | 41 | 0 | — |
| .md | example | 1 | 8 | — | — | 69 |
| .js | test | 1 | 87 | 84 | 6 | — |
| .cjs | test | 1 | 61 | 55 | 0 | — |

</details>

**活跃度**

[![Issue 未关闭 27](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=27&color=737b86&logo=github)](https://github.com/duhu2000/dsh-mcp-connector/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 23](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=23&color=737b86&logo=github)](https://github.com/duhu2000/dsh-mcp-connector/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 16](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=16&color=737b86&logo=github)](https://github.com/duhu2000/dsh-mcp-connector/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查 0.2.125 的授权回执、装配、工作区与导入变化。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · JSON 导入怎样落到正确 DSH 工作区？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

旧稿的目录卡、授权、宿主条目与实查仍按四步验收。0.2.125 为 JSON 增加预览、测试、选择启用。预览只输出展示项目；测试可启动受控 stdio 或发 HTTP 探测，所以读取预览与点测试有不同外部影响；通过时仍处待启用。确认时重新分析源和选择，任务队列内重复校验并按 scope 提交。切换工作区后应重新确认工具可用性。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:2856-2884](https://github.com/duhu2000/dsh-mcp-connector/blob/daabfdea5f0bc470b983f14cf90f52d1715900b6/lib/index.js#L2856-L2884)

预览、测试与启用。

<details>
<summary>查看原文（29行）</summary>

```text
    async previewJsonImport(input) {
      try {
        const entries = analyzeJsonImport(input);
        return { ok: true, detail: { entries: entries.map(entry => entry.display) } };
      } catch (error) { return importError(error); }
    },

    async testJsonImport(input) {
      try {
        const [record] = reviewedImportRecords(analyzeJsonImport(input), [input.selection]);
        const probe = record.transport === 'stdio'
          ? { kind: await probeImportedStdio(record, config.requestTimeoutMs) }
          : await validateConnectionRecord(record, { timeoutMs: config.requestTimeoutMs, t });
        const { kind } = probe;
        if (kind === 'redirect') {
          return { ok: false, message: probe.message, detail: { kind, code: probe.code } };
        }
        return kind === 'connected'
          ? { ok: true, message: t('测试通过，等待启用') }
          : { ok: false, message: t('测试失败（{kind}）', { kind }), detail: { kind } };
      } catch (error) { return importError(error); }
    },

    async enableJsonImport(input) {
      try {
        const verifyReview = () => reviewedImportRecords(analyzeJsonImport(input), input.selection);
        const records = verifyReview();
        return await queueJsonImport(records, () => commitJsonImport(verifyReview(), [], validateScopeTarget(input), verifyReview));
      } catch (error) { return importError(error); }
```

</details>

**依据 2 · 源码核查**：[lib/index.js:325-354](https://github.com/duhu2000/dsh-mcp-connector/blob/daabfdea5f0bc470b983f14cf90f52d1715900b6/lib/index.js#L325-L354)

实时解析工作区和项目守卫前提。

<details>
<summary>查看原文（30行）</summary>

```text
  }

  const liveWorkspace = createLiveWorkspaceTracker(ctx, {
    logger,
    onDirectoryChange: () => {
      hostScopes.refresh();
      hostSessionInjection.refresh();
    },
  });

  function workspaceIdForAgent(agent) {
    return liveWorkspace.resolveWorkspaceId(agent, { workspaces: workspaceList() });
  }

  function workspaceNames() {
    return new Map(workspaceList().map((workspace) => [String(workspace.id), workspace.title || String(workspace.id)]));
  }

  function validateScopeTarget(input = {}) {
    const target = normalizeScopeTarget({
      scope: input.scope ?? 'global',
      workspaceId: input.workspaceId,
      workspaceIds: input.workspaceIds,
    }, { t });
    if (target.scope === 'project') {
      if (!hostScopes.capabilities().executionGuard) {
        throw new Error(t('当前 DSH Host 不支持 tools.guard，不能安全启用 project 作用域'));
      }
      for (const id of target.workspaceIds ?? [target.workspaceId]) {
        const workspace = ctx.workspaceRegistry?.get?.(id);
```

</details>

#### 缺口

- 未对实际导入和两工作区切换运行
  **影响**：不能保证每个宿主兼容
  **进一步探讨**：用本地模拟服务比较预览、启用和实际可见。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 授权回执能说明什么？

**研究主题**：功能与机制、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

旧稿关于带凭据重定向和 Windows stdio 错误分类仍适用。新版加入浏览器回调和凭据验证阶段的进度、取消和超时说明。源码在收到回调时核 state，兑换前后检查取消，最终关闭本地监听器；若令牌没有可提取资源字段，连接器会保留候选范围，因此仍须按提供方实际授权和工具调用判断。作者说明历史存档未获权限时能保留其他服务，此项仍需独立验收。

#### 证据与依据

**依据 1 · 源码核查**：[lib/connectors/oauth-connector.js:178-220](https://github.com/duhu2000/dsh-mcp-connector/blob/daabfdea5f0bc470b983f14cf90f52d1715900b6/lib/connectors/oauth-connector.js#L178-L220)

回调、取消、令牌与服务范围。

<details>
<summary>查看原文（43行）</summary>

```text
    const { code, state: returnedState } = await atOAuthStage(
      'authorization-callback',
      () => callback.waitForCallback(),
    );
    if (returnedState !== state) {
      const error = new Error('OAuth callback state mismatch — aborting (possible CSRF)');
      error.oauthStage = 'authorization-callback';
      error.oauthStageLabel = OAUTH_STAGE_LABELS['authorization-callback'];
      throw error;
    }

    signal?.throwIfAborted();
    onStage?.('received');
    const token = await atOAuthStage('token-exchange', () => exchangeCode(metadata.tokenEndpoint, {
      clientId: registration.clientId,
      clientSecret: registration.clientSecret,
      tokenEndpointAuthMethod: registration.tokenEndpointAuthMethod,
      code,
      redirectUri: callback.url,
      codeVerifier: verifier,
      resource: entryResource,
      scope: connector.auth.scope,
      timeoutMs: config.requestTimeoutMs,
    }));

    signal?.throwIfAborted();
    // 按 token 实际授权范围过滤 server；非 JWT / 无 resource claim 时 fallback 全部
    const grantedUrls = extractTokenResources(token.accessToken);
    let grantedKeys;
    let grantedResources;
    if (grantedUrls) {
      const granted = new Set(grantedUrls);
      const grantedServers = connector.servers.filter((s) => granted.has(s.oauthResource ?? s.url));
      grantedKeys = grantedServers.map((s) => s.serverKey);
      grantedResources = [...new Set(grantedServers.map((s) => s.oauthResource ?? s.url).filter(Boolean))];
      if (grantedKeys.length === 0) {
        grantedKeys = [entryServer.serverKey];
        grantedResources = [entryServer.url];
      }
    } else {
      grantedKeys = connector.servers.map((s) => s.serverKey);
      grantedResources = [...new Set(connector.servers.map((s) => s.oauthResource ?? s.url).filter(Boolean))];
    }
```

</details>

**依据 2 · 源码核查**：[lib/connectors/oauth-connector.js:235-237](https://github.com/duhu2000/dsh-mcp-connector/blob/daabfdea5f0bc470b983f14cf90f52d1715900b6/lib/connectors/oauth-connector.js#L235-L237)

退出关闭监听。

```text
  } finally {
    await callback.close().catch((error) => logger?.warn(`close OAuth callback listener failed: ${error.message}`));
  }
```

**依据 3 · 源码核查**：[lib/credentialed-fetch.js:100-130](https://github.com/duhu2000/dsh-mcp-connector/blob/daabfdea5f0bc470b983f14cf90f52d1715900b6/lib/credentialed-fetch.js#L100-L130)

重定向与响应判断。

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

**依据 4 · 作者声明**：[CHANGELOG.md:3-9](https://github.com/duhu2000/dsh-mcp-connector/blob/daabfdea5f0bc470b983f14cf90f52d1715900b6/CHANGELOG.md#L3-L9)

作者标注授权进度和服务范围。

```text
## 0.2.125 - 2026-12-03

- 企查查·企业工商连接时可查看浏览器回调和凭据验证进度。等待授权可主动取消，取消或超时后可退出或重新连接。本机收到有效回调后，可在回执页复制示例提问。
- 历史存档未包含在授权范围内，或企查查明确返回历史服务无权限时，可继续使用其他已授权服务。完成企业实名认证后，可在连接结果页重新检查历史存档。
- Web 端导入 MCP JSON 配置时可预览并选择要启用的连接。桌面端在插件更新按钮下提供操作指引。
- 修正切换工作区后工具作用域的识别，并恢复兼容宿主版本的会话工具注入。增强远程配置下载校验。
- 更新中英文展示素材、连接器目录统计和 npm 下载趋势图。
```

#### 缺口

- 未真实登录或查询独立授权范围
  **影响**：不能推断授权完成或服务可用
  **进一步探讨**：在本地模拟不同回调和取消时序。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 切换工作区后 Smart 模式与会话工具怎样重算？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

原稿的精确工具名、版本校验和模型确认参数仍适用。运行期工作区变更会刷新 scope 与会话注入，旧宿主是否能开启 project scope 看执行守卫能力。Smart 生产入口再按连接是否可用、实时工作区、策略允许和手工激活判断；外部服务是否真的只读需要独立证据。插件 mount 各 Agent 的控制器并保存处置函数，重载后可以刷新，但无真实跨会话验收。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:306-346](https://github.com/duhu2000/dsh-mcp-connector/blob/daabfdea5f0bc470b983f14cf90f52d1715900b6/lib/index.js#L306-L346)

工作区计算和刷新。

<details>
<summary>查看原文（41行）</summary>

```text
  const hostSessionInjection = createSessionToolInjectionController(ctx, {
    getRecords: () => state.connections.values(),
    workspaceIdForAgent,
    isRecordVisible: (record, agent) => connectionVisibleInWorkspace(
      connectionScopes.binding(record.key),
      workspaceIdForAgent(agent),
    ),
    isToolAllowed: (publicName) => hostGovernance.inspect(publicName)?.policy.effect !== 'deny',
    logger,
    t,
  });

  function workspaceList() {
    try {
      return typeof ctx.workspaceRegistry?.list === 'function' ? ctx.workspaceRegistry.list() : [];
    } catch (error) {
      logger.warn(`workspace list unavailable: ${error.message}`);
      return [];
    }
  }

  const liveWorkspace = createLiveWorkspaceTracker(ctx, {
    logger,
    onDirectoryChange: () => {
      hostScopes.refresh();
      hostSessionInjection.refresh();
    },
  });

  function workspaceIdForAgent(agent) {
    return liveWorkspace.resolveWorkspaceId(agent, { workspaces: workspaceList() });
  }

  function workspaceNames() {
    return new Map(workspaceList().map((workspace) => [String(workspace.id), workspace.title || String(workspace.id)]));
  }

  function validateScopeTarget(input = {}) {
    const target = normalizeScopeTarget({
      scope: input.scope ?? 'global',
      workspaceId: input.workspaceId,
```

</details>

**依据 2 · 源码核查**：[lib/index.js:4180-4204](https://github.com/duhu2000/dsh-mcp-connector/blob/daabfdea5f0bc470b983f14cf90f52d1715900b6/lib/index.js#L4180-L4204)

Agent 挂载、注销和刷新。

<details>
<summary>查看原文（25行）</summary>

```text

  // 官方 Host 边界：每个 Agent 在首轮 prompt 组装前安装 schema/lookup/dispatch
  // restriction；全局 guard 已在 controller 构造时注册，始终作为执行兜底。
  if (typeof ctx.inject === 'function') {
    try {
      ctx.inject(['agents'], (agentCtx) => {
        agentCtx.effect(() => {
          const disposeGovernance = hostGovernance.mountAgents(agentCtx);
          const disposeScopes = hostScopes.mountAgents(agentCtx);
          const disposeSessionInjection = hostSessionInjection.mountAgents(agentCtx);
          return () => {
            disposeSessionInjection?.();
            disposeScopes?.();
            disposeGovernance?.();
          };
        }, 'mcp-connector.governance-and-scopes()');
      });
    } catch (error) {
      logger.warn(`MCP governance agent visibility unavailable: ${error.message}`);
    }
  }
  hostGovernance.refresh();
  hostScopes.refresh();
  hostSessionInjection.refresh();

```

</details>

**依据 3 · 源码核查**：[lib/index.js:4304-4322](https://github.com/duhu2000/dsh-mcp-connector/blob/daabfdea5f0bc470b983f14cf90f52d1715900b6/lib/index.js#L4304-L4322)

Smart 决策依赖。

<details>
<summary>查看原文（19行）</summary>

```text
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

**依据 4 · 源码核查**：[lib/session-injection.js:339-362](https://github.com/duhu2000/dsh-mcp-connector/blob/daabfdea5f0bc470b983f14cf90f52d1715900b6/lib/session-injection.js#L339-L362)

会话激活的预览和修订约束。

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

#### 缺口

- 未验证宿主在切换时实际清旧工具
  **影响**：会话边界和已有授权不会从静态注册得出
  **进一步探讨**：双工作区对照允许、拒绝和重载后的工具集。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 预览启用和共享、授权迁移有何区别？

**研究主题**：工程质量与复用、效果与总成本、缺陷与关键质疑

#### 完整回答

新 JSON 流程会探测选定的传输并在实际启用前重算选择，其证明范围限于相应连接，不能代替实例授权。旧稿的共享模板只复制被允许的描述、迁移需核旧来源与授权、草稿由宿主保留避免覆盖的限制依旧。外部 JSON 的内容先按自己的配置身份和工作区检查。授权的来源和本地配置需分别退出，不能凭导入成功推断已经查询结果。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:2863-2884](https://github.com/duhu2000/dsh-mcp-connector/blob/daabfdea5f0bc470b983f14cf90f52d1715900b6/lib/index.js#L2863-L2884)

测试与启用的分工。

<details>
<summary>查看原文（22行）</summary>

```text
    async testJsonImport(input) {
      try {
        const [record] = reviewedImportRecords(analyzeJsonImport(input), [input.selection]);
        const probe = record.transport === 'stdio'
          ? { kind: await probeImportedStdio(record, config.requestTimeoutMs) }
          : await validateConnectionRecord(record, { timeoutMs: config.requestTimeoutMs, t });
        const { kind } = probe;
        if (kind === 'redirect') {
          return { ok: false, message: probe.message, detail: { kind, code: probe.code } };
        }
        return kind === 'connected'
          ? { ok: true, message: t('测试通过，等待启用') }
          : { ok: false, message: t('测试失败（{kind}）', { kind }), detail: { kind } };
      } catch (error) { return importError(error); }
    },

    async enableJsonImport(input) {
      try {
        const verifyReview = () => reviewedImportRecords(analyzeJsonImport(input), input.selection);
        const records = verifyReview();
        return await queueJsonImport(records, () => commitJsonImport(verifyReview(), [], validateScopeTarget(input), verifyReview));
      } catch (error) { return importError(error); }
```

</details>

**依据 2 · 源码核查**：[lib/shareable-connection-template.js:207-239](https://github.com/duhu2000/dsh-mcp-connector/blob/daabfdea5f0bc470b983f14cf90f52d1715900b6/lib/shareable-connection-template.js#L207-L239)

共享配置范围。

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

**依据 3 · 源码核查**：[lib/shareable-connection-template.js:378-393](https://github.com/duhu2000/dsh-mcp-connector/blob/daabfdea5f0bc470b983f14cf90f52d1715900b6/lib/shareable-connection-template.js#L378-L393)

模板导入处理。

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

**依据 4 · 作者声明**：[CHANGELOG.md:5-8](https://github.com/duhu2000/dsh-mcp-connector/blob/daabfdea5f0bc470b983f14cf90f52d1715900b6/CHANGELOG.md#L5-L8)

新版 UI、范围和下载校验来源。

```text
- 企查查·企业工商连接时可查看浏览器回调和凭据验证进度。等待授权可主动取消，取消或超时后可退出或重新连接。本机收到有效回调后，可在回执页复制示例提问。
- 历史存档未包含在授权范围内，或企查查明确返回历史服务无权限时，可继续使用其他已授权服务。完成企业实名认证后，可在连接结果页重新检查历史存档。
- Web 端导入 MCP JSON 配置时可预览并选择要启用的连接。桌面端在插件更新按钮下提供操作指引。
- 修正切换工作区后工具作用域的识别，并恢复兼容宿主版本的会话工具注入。增强远程配置下载校验。
```

#### 缺口

- 未测试桌面端或带草稿的外部配置
  **影响**：预览与最后生效结果可能需逐项查
  **进一步探讨**：保存配置、作用域和回执进行本地对照。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 如何证明一个已授权的连接值得迁移？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

维持原版先验收单个有权使用的只读连接。在两个隔离工作区对照预览、选择启用、连接发现、实际结果以及取消或停用后行为。把精确会话 ID、工具名、确认来源和状态 revision 纳入独立短期回执，用重复授权、切换工作区、已激活工具移除的样本检验能否减少范围误判，若成本超过手工核对就使用宿主原有流程。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:325-354](https://github.com/duhu2000/dsh-mcp-connector/blob/daabfdea5f0bc470b983f14cf90f52d1715900b6/lib/index.js#L325-L354)

范围动态刷新与项目守卫。

<details>
<summary>查看原文（30行）</summary>

```text
  }

  const liveWorkspace = createLiveWorkspaceTracker(ctx, {
    logger,
    onDirectoryChange: () => {
      hostScopes.refresh();
      hostSessionInjection.refresh();
    },
  });

  function workspaceIdForAgent(agent) {
    return liveWorkspace.resolveWorkspaceId(agent, { workspaces: workspaceList() });
  }

  function workspaceNames() {
    return new Map(workspaceList().map((workspace) => [String(workspace.id), workspace.title || String(workspace.id)]));
  }

  function validateScopeTarget(input = {}) {
    const target = normalizeScopeTarget({
      scope: input.scope ?? 'global',
      workspaceId: input.workspaceId,
      workspaceIds: input.workspaceIds,
    }, { t });
    if (target.scope === 'project') {
      if (!hostScopes.capabilities().executionGuard) {
        throw new Error(t('当前 DSH Host 不支持 tools.guard，不能安全启用 project 作用域'));
      }
      for (const id of target.workspaceIds ?? [target.workspaceId]) {
        const workspace = ctx.workspaceRegistry?.get?.(id);
```

</details>

**依据 2 · 源码核查**：[lib/index.js:2856-2884](https://github.com/duhu2000/dsh-mcp-connector/blob/daabfdea5f0bc470b983f14cf90f52d1715900b6/lib/index.js#L2856-L2884)

预览和启用分界。

<details>
<summary>查看原文（29行）</summary>

```text
    async previewJsonImport(input) {
      try {
        const entries = analyzeJsonImport(input);
        return { ok: true, detail: { entries: entries.map(entry => entry.display) } };
      } catch (error) { return importError(error); }
    },

    async testJsonImport(input) {
      try {
        const [record] = reviewedImportRecords(analyzeJsonImport(input), [input.selection]);
        const probe = record.transport === 'stdio'
          ? { kind: await probeImportedStdio(record, config.requestTimeoutMs) }
          : await validateConnectionRecord(record, { timeoutMs: config.requestTimeoutMs, t });
        const { kind } = probe;
        if (kind === 'redirect') {
          return { ok: false, message: probe.message, detail: { kind, code: probe.code } };
        }
        return kind === 'connected'
          ? { ok: true, message: t('测试通过，等待启用') }
          : { ok: false, message: t('测试失败（{kind}）', { kind }), detail: { kind } };
      } catch (error) { return importError(error); }
    },

    async enableJsonImport(input) {
      try {
        const verifyReview = () => reviewedImportRecords(analyzeJsonImport(input), input.selection);
        const records = verifyReview();
        return await queueJsonImport(records, () => commitJsonImport(verifyReview(), [], validateScopeTarget(input), verifyReview));
      } catch (error) { return importError(error); }
```

</details>

**依据 3 · 源码核查**：[lib/session-injection.js:339-362](https://github.com/duhu2000/dsh-mcp-connector/blob/daabfdea5f0bc470b983f14cf90f52d1715900b6/lib/session-injection.js#L339-L362)

激活确认和作用域状态。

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

#### 缺口

- 未做真实业务查询或撤权验证
  **影响**：故障处理和人工成本还未知
  **进一步探讨**：以前后同组本地示例比较误判与排查耗时。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
