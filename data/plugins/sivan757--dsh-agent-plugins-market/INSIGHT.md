# DSH Agent Plugins Market

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[b79f5d1](https://github.com/Sivan757/dsh-agent-plugins-market/tree/b79f5d13072c96f6ab53e8f1244be1884e16892f)

<!-- BEGIN META -->
[![GitHub ★ 24](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=24&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Sivan757/dsh-agent-plugins-market) [![npm 30d 8,523](https://img.shields.io/static/v1?label=npm+30d&message=8%2C523&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agent-plugins-market) [![最新发布 2026-11-20](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-20&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agent-plugins-market)
<!-- END META -->

> **功能**：在 DSH 中管理复合插件目录及其会话和宿主运行界面。

> **亮点**：根包导入 market-bundle。目录路由可调用安装、卸载或启用。宿主资源层还挂 provider，把所选套件资源接入 DSH，而不是只有页面链接。 见 [Q01](#research-q01)。

> **主要限制**：全局 provider 供应默认资源，另有 agent 级输出样式和角色挂接。MCP 健康检查被设计为进程层，服务重名由已知工具名称协作判断。不同运行域需要分别核查。 见 [Q02](#research-q02)。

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
  - [Q01 · 市场路径能动哪些状态？](#detail-section-11)
  - [Q02 · 套件接入是否在所有作用域等同？](#detail-section-12)
  - [Q03 · 市场状态修改有哪些明示保护？](#detail-section-13)
  - [Q04 · 何时值得从人工移植改用目录？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：授权维护者评估已有多类扩展能否作为套件在 DSH 管理

独立检查并手工移植一项获准资源

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | Skill | 可向宿主提供资源 Skill。 | 发布治理与身份未验证 | 
 | 模型工具 | 角色及工具登记协作。 | 发布治理与身份未验证 | 
 | Host 路由 | 市场目录与套件操作。 | 发布治理与身份未验证 | 
 | 界面 | 资源和市场设置入口。 | 发布治理与身份未验证 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 宿主与相关资源 | 必需 | 兼容 DSH、扩展来源、资源格式和实际运行权限 | 回独立检查并手工移植一项获准资源 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 选择任务 | 授权维护者评估已有多类扩展能否作为套件在 DSH 管理 | 固定插件载入 | 
 | 对照 | 按一次选择、来源证明和能否撤销对照 | 保留人工路径 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 兼容 DSH、扩展来源、资源格式和实际运行权限 | 验收入口 | 实际时间未知 | 
 | 持续 | 全局 provider 供应默认资源，另有 agent 级输出样式和角色挂接。MCP 健康检查被设计为进程层，服务重名由已知工具名称协作判断。不同运行域需要分别核查。 | 观察实际收益 | 耗时待测 | 
 | 退出 | 独立检查并手工移植一项获准资源 | 核对现场状态 | 可独立走人工 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 主要任务 | 根包装配市场管理、资源 provider 及作用域化运行边界 | 运维和退出成本未知 |

> **思考**：全局 provider 供应默认资源，另有 agent 级输出样式和角色挂接。MCP 健康检查被设计为进程层，服务重名由已知工具名称协作判断。不同运行域需要分别核查。 见 [Q02](#research-q02)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：根包导入 market-bundle。目录路由可调用安装、卸载或启用。宿主资源层还挂 provider，把所选套件资源接入 DSH，而不是只有页面链接。 见 [Q01](#research-q01)。

宿主套件路由在接受修改前经过可信请求检查；市场关闭时不会挂市场路由，但保留资源窗口相关路由。安装及外部扩展的身份、版本审查与实际权限需要单独验证。 见 [Q03](#research-q03)。

<a id="detail-section-5"></a>

### 1.4 主要限制

全局 provider 供应默认资源，另有 agent 级输出样式和角色挂接。MCP 健康检查被设计为进程层，服务重名由已知工具名称协作判断。不同运行域需要分别核查。 见 [Q02](#research-q02)。

<a id="detail-section-6"></a>

### 1.5 使用建议

管理已审核扩展的 DSH 维护者可观察该市场对单项 Skill 的接入。比手工迁移多套件选择和宿主 provider 挂接。来源身份、运行权限或卸载结果不明确时回独立审查和手工流程。 见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对固定源码中的入口、行为与限制，实际运行待验证。

- 已检查：作者 README、包清单、源码路径 index.ts、packages/market-bundle/src/index.ts、packages/market-bundle/src/routes.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定选中根包；限报告列出的能力。
- 下一步：按一次选择、来源证明和能否撤销对照

**分析版本**

- **仓库**：[Sivan757/dsh-agent-plugins-market](https://github.com/Sivan757/dsh-agent-plugins-market)
- **版本号**：0.16.1（[固定提交 b79f5d1](https://github.com/Sivan757/dsh-agent-plugins-market/tree/b79f5d13072c96f6ab53e8f1244be1884e16892f)）
- **版本日期**：2026-11-20（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

按一次选择、来源证明和能否撤销对照 见 [Q04](#research-q04)。

按一次选择、来源证明和能否撤销对照

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 714 | 63766 | — | — | 845164 |
| .cjs | source | 4 | 393 | 351 | 20 | — |
| .mts | source | 1 | 117 | 110 | 7 | — |
| .ts | source | 260 | 46175 | 29340 | 14261 | — |
| .mjs | source | 26 | 4548 | 3273 | 1002 | — |
| .ts | test | 314 | 61246 | 50960 | 6144 | — |
| .md | example | 47 | 3640 | — | — | 10960 |
| .tsx | source | 48 | 10953 | 8529 | 2076 | — |
| .js | source | 13 | 5355 | 4912 | 295 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/Sivan757/dsh-agent-plugins-market/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=4&color=737b86&logo=github)](https://github.com/Sivan757/dsh-agent-plugins-market/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/Sivan757/dsh-agent-plugins-market/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：授权维护者评估已有多类扩展能否作为套件在 DSH 管理能否通过固定入口完成该任务？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 市场路径能动哪些状态？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

根包导入 market-bundle。目录路由可调用安装、卸载或启用。宿主资源层还挂 provider，把所选套件资源接入 DSH，而不是只有页面链接。

#### 证据与依据

**依据 1 · 源码核查**：[index.ts:1-2](https://github.com/Sivan757/dsh-agent-plugins-market/blob/b79f5d13072c96f6ab53e8f1244be1884e16892f/index.ts#L1-L2)

根导出。

```text
/** Public installation entry; domain ownership lives in private workspace packages. */
export * from './packages/market-bundle/src/index.js'
```

**依据 2 · 源码核查**：[packages/market-bundle/src/routes.ts:438-455](https://github.com/Sivan757/dsh-agent-plugins-market/blob/b79f5d13072c96f6ab53e8f1244be1884e16892f/packages/market-bundle/src/routes.ts#L438-L455)

运行中目录的管理动作。

<details>
<summary>查看原文（18行）</summary>

```text
  post(MARKET_ROUTES.install, async body => {
    const { sourceId, suiteId } = parseTarget(body)
    await manager.install(sourceId, suiteId)
    return {}
  })

  post(MARKET_ROUTES.uninstall, async body => {
    const { sourceId, suiteId } = parseTarget(body)
    await manager.uninstall(sourceId, suiteId)
    return {}
  })

  post(MARKET_ROUTES.setEnabled, async body => {
    const { sourceId, suiteId } = parseTarget(body)
    const enabled = body['enabled']
    if (typeof enabled !== 'boolean') throw new Error('missing boolean enabled')
    await manager.setEnabled(sourceId, suiteId, enabled)
    return {}
```

</details>

**依据 3 · 源码核查**：[packages/market-bundle/src/index.ts:507-519](https://github.com/Sivan757/dsh-agent-plugins-market/blob/b79f5d13072c96f6ab53e8f1244be1884e16892f/packages/market-bundle/src/index.ts#L507-L519)

provider 和角色入口。

<details>
<summary>查看原文（13行）</summary>

```text
  // The global provider supplies defaults; agent-scoped providers enforce saved preset choices.
  ctx.skills.registerProvider(control => {
    userPanelControl = control
    return new UserPanelSkillProvider(panels.skills)
  })

  // One role surface, over the host's own subagent seam. The host derives Team
  // membership from the subagent tree, so a role child is a Team member wherever
  // collaboration is on, and this mount needs no Team service of its own.
  const listRoles = sessionExtensions.roles

  ctx.inject(['tools', 'llm', 'subagents', 'agents', 'systemPrompt'], hostCtx => {
    hostCtx.effect(() => mountAgentRoleTool(hostCtx, listRoles), 'dsh-agent-plugins-market: agent role routing')
```

</details>

#### 缺口

- 跨格式真实覆盖未验
  **影响**：人工检查并移植一项资源
  **进一步探讨**：比较已获准的一项简单 Skill

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 套件接入是否在所有作用域等同？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

全局 provider 供应默认资源，另有 agent 级输出样式和角色挂接。MCP 健康检查被设计为进程层，服务重名由已知工具名称协作判断。不同运行域需要分别核查。

#### 证据与依据

**依据 1 · 源码核查**：[packages/market-bundle/src/index.ts:493-519](https://github.com/Sivan757/dsh-agent-plugins-market/blob/b79f5d13072c96f6ab53e8f1244be1884e16892f/packages/market-bundle/src/index.ts#L493-L519)

注册及资源作用域。

<details>
<summary>查看原文（27行）</summary>

```text
  ctx.inject(['tools'], toolsCtx => {
    toolsRegistry = (toolsCtx as unknown as { tools: unknown }).tools
    // Foreign-namespace guard: a native host MCP client (or another plugin)
    // owning `mcp__<serverName>__` names makes the mount registry skip its
    // own server with a clear diagnostic instead of failing mid-registration.
    runtime.setMcpToolNamesProvider(() => inspectToolRegistry(toolsRegistry).map(tool => tool.name))
  })

  void Promise.resolve()
    .then(async () => {
      await scheduler.request()
    })
    .catch(() => {})

  // The global provider supplies defaults; agent-scoped providers enforce saved preset choices.
  ctx.skills.registerProvider(control => {
    userPanelControl = control
    return new UserPanelSkillProvider(panels.skills)
  })

  // One role surface, over the host's own subagent seam. The host derives Team
  // membership from the subagent tree, so a role child is a Team member wherever
  // collaboration is on, and this mount needs no Team service of its own.
  const listRoles = sessionExtensions.roles

  ctx.inject(['tools', 'llm', 'subagents', 'agents', 'systemPrompt'], hostCtx => {
    hostCtx.effect(() => mountAgentRoleTool(hostCtx, listRoles), 'dsh-agent-plugins-market: agent role routing')
```

</details>

**依据 2 · 源码核查**：[packages/market-bundle/src/index.ts:522-540](https://github.com/Sivan757/dsh-agent-plugins-market/blob/b79f5d13072c96f6ab53e8f1244be1884e16892f/packages/market-bundle/src/index.ts#L522-L540)

agent 和进程层界线。

<details>
<summary>查看原文（19行）</summary>

```text
  // The output-style section is per agent: a selection belongs to a workspace,
  // and a child agent can run in a different one. It mounts on the root context
  // because the events it follows are root events; each registration lands on
  // the agent's own scope.
  ctx.inject(['agents', 'systemPrompt'], hostCtx => {
    hostCtx.effect(() => mountOutputStyleSection(hostCtx, outputStyles), 'dsh-agent-plugins-market: output style section')
  })

  // The health section is process-wide: MCP mounts belong to the process, not to
  // a workspace, so every agent reads the same list of missing tools.
  ctx.inject(['systemPrompt'], hostCtx => {
    hostCtx.effect(() => mountMcpHealthSection(hostCtx, () => mcpHealth.unhealthy()), 'dsh-agent-plugins-market: mcp health section')
  })

  // One notice per transition reaches every live session, idle or running.
  // inject() never starts a turn, so an idle session carries the account until
  // the request that would have used the missing tools.
  ctx.inject(['agents'], hostCtx => {
    hostCtx.effect(() => mountMcpHealthNotices(hostCtx, mcpHealth, { locale: () => localePreference }), 'dsh-agent-plugins-market: mcp health notices')
```

</details>

#### 缺口

- 各种来源的兼容及隔离未知
  **影响**：独立安装一个已审查 Skill
  **进一步探讨**：对照工作区、agent 与宿主可见资源

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 市场状态修改有哪些明示保护？

**研究主题**：依赖、兼容与流程、工程质量与复用

#### 完整回答

宿主套件路由在接受修改前经过可信请求检查；市场关闭时不会挂市场路由，但保留资源窗口相关路由。安装及外部扩展的身份、版本审查与实际权限需要单独验证。

#### 证据与依据

**依据 1 · 源码核查**：[packages/market-bundle/src/routes.ts:95-108](https://github.com/Sivan757/dsh-agent-plugins-market/blob/b79f5d13072c96f6ab53e8f1244be1884e16892f/packages/market-bundle/src/routes.ts#L95-L108)

变更前条件检查。

<details>
<summary>查看原文（14行）</summary>

```text
  const post = (path: string, handler: JsonAction) => {
    disposers.push(
      host.webServer.register({
        kind: 'exact',
        path,
        handler: (request, response) => {
          if (!isTrustedMutation(request, requestTrustAuthoritiesOf(hostCtx))) {
            sendJson(response, 403, { ok: false, error: 'cross-origin request rejected' })
            return
          }
          void (async () => {
            const body = await readJsonBody(request)
            if (body === undefined) {
              sendJson(response, 400, { ok: false, error: 'invalid JSON body' })
```

</details>

**依据 2 · 源码核查**：[packages/market-bundle/src/index.ts:543-556](https://github.com/Sivan757/dsh-agent-plugins-market/blob/b79f5d13072c96f6ab53e8f1244be1884e16892f/packages/market-bundle/src/index.ts#L543-L556)

路由作用域和装载。

<details>
<summary>查看原文（14行）</summary>

```text
  ctx.inject(['webServer', 'loader'], hostCtx => {
    // With the market switch off the market routes never mount, so the panel
    // is unreachable for this workspace until the switch returns on and the
    // refresh chain remounts them. The resource-window routes stay mounted
    // either way: the window is the meta-surface that owns all six switches,
    // and taking it down with one of them would strand the user.
    hostCtx.effect(() => {
      const disposeSuite = mountSuiteRoutes(hostCtx, catalog, resources, surfaceToggles, sessionExtensions.session())
      const disposeTabLayout = mountTabLayoutRoutes(hostCtx, tabLayout)
      const disposeInstructions = mountInstructionRoutes(hostCtx, {
        limits: instructionLimits,
        ...(sessionExtensions.session() === undefined ? {} : { session: sessionExtensions.session() })
      })
      const disposeOutputStyles = mountOutputStyleRoutes(hostCtx, {
```

</details>

#### 缺口

- 发布治理与身份未验证
  **影响**：保留独立审核
  **进一步探讨**：只核对固定来源及资源清单

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时值得从人工移植改用目录？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

用已审核且无外部运行依赖的 Skill 做受控对照，比对配置、会话可发现性与卸载后的残留。其他资源类型不据此推定。

#### 证据与依据

**依据 1 · 源码核查**：[packages/market-bundle/src/index.ts:507-511](https://github.com/Sivan757/dsh-agent-plugins-market/blob/b79f5d13072c96f6ab53e8f1244be1884e16892f/packages/market-bundle/src/index.ts#L507-L511)

资源 provider。

```text
  // The global provider supplies defaults; agent-scoped providers enforce saved preset choices.
  ctx.skills.registerProvider(control => {
    userPanelControl = control
    return new UserPanelSkillProvider(panels.skills)
  })
```

**依据 2 · 源码核查**：[packages/market-bundle/src/routes.ts:438-455](https://github.com/Sivan757/dsh-agent-plugins-market/blob/b79f5d13072c96f6ab53e8f1244be1884e16892f/packages/market-bundle/src/routes.ts#L438-L455)

单独改变状态的入口。

<details>
<summary>查看原文（18行）</summary>

```text
  post(MARKET_ROUTES.install, async body => {
    const { sourceId, suiteId } = parseTarget(body)
    await manager.install(sourceId, suiteId)
    return {}
  })

  post(MARKET_ROUTES.uninstall, async body => {
    const { sourceId, suiteId } = parseTarget(body)
    await manager.uninstall(sourceId, suiteId)
    return {}
  })

  post(MARKET_ROUTES.setEnabled, async body => {
    const { sourceId, suiteId } = parseTarget(body)
    const enabled = body['enabled']
    if (typeof enabled !== 'boolean') throw new Error('missing boolean enabled')
    await manager.setEnabled(sourceId, suiteId, enabled)
    return {}
```

</details>

#### 缺口

- 运维和退出成本未知
  **影响**：继续人工移植
  **进一步探讨**：按一次选择、来源证明和能否撤销对照

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
