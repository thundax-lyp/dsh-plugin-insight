# dsh-mnemon

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[4f2739f](https://github.com/omdsh-dev/dsh-mnemon/tree/4f2739ff697bf52466ab52655b7738ab4f085ff3)

<!-- BEGIN META -->
[![GitHub ★ 1,176](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C176&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/dsh-mnemon) [![npm 30d 163,428](https://img.shields.io/static/v1?label=npm+30d&message=163%2C428&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mnemon) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mnemon)
<!-- END META -->

> **功能**：为 DSH 提供分层记忆、回合视图、受控查询与写入，并为项目保存可复用资料。

> **亮点**：[Q01](#research-q01) 把偏好、项目资料与耐久记忆组合进可按回合查询的 View。[Q02](#research-q02) 可按会话选择是否冻结快照，并保留边界变化判定。

> **主要限制**：[Q03](#research-q03) 默认存储仍可能共享，回合 View 不能代替审查物理与外部范围。[Q02](#research-q02) 冻结配置也可能延迟新事实进入当前前缀。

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
  - [Q01 · 怎样把可重用记忆接到 DSH 的一个真实回合？](#detail-section-11)
  - [Q02 · 会话快照冻结是否等于整个会话都使用同一份记忆？](#detail-section-12)
  - [Q03 · 工作区路径修复能解决什么，哪些数据仍可能跨工作区？](#detail-section-13)
  - [Q04 · 重启自动备份与设置迁移会产生哪些额外状态和风险？](#detail-section-14)
  - [Q05 · 怎样验证这些控制能带来跨会话收益而不过期或串项目？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：反复交接同一 DSH 项目的人需要跨会话找到旧决策和偏好。合格结果是选中正确项目、能追到来源并核对写入状态。

手工维护项目说明并在新会话按需附加。简单场景的字段少，人工归属核对可能更省；复杂场景有重复重贴和筛选的负担。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 回合路由与动作 | 复用或管理已授权记忆 | 须在有效 View，核对回执完成状态 |
| 会话快照 | 控制长会话记忆变化 | 边界或检查点变化可触发重算 |
| 工作区存储 | 分开记录项目资料 | 全局来源仍可能共享 |
| 自动备份 | 维护已启用的 Git 副本 | 要有可写配置及明确目标和结果 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 匹配的 DSH、Node 和宿主服务 | 必需 | 挂载 Host | 无法确认加载 |
| 来源与目录配置 | 对应功能必要 | 建立实际 View 与物理边界 | 可能共享或无对应记忆 |
| 可选 Provider 和远端 Git | 对应服务必需 | 外部召回与备份 | 可关掉并保留本地试用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 配置 | 用户选独立 profile、目录与来源 | 可分别找到实际存储根 |
| 比较 | 用户在两个工作区查询虚构决策 | 答案来源与工作区匹配 |
| 回查 | 用户检查回执与变更后引用 | 串项目或状态不明时回人工 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次使用 | 宿主、磁盘和可选服务 | 配置来源，清点目录 | 耗时未知 |
| 持续使用 | 检索词元、存储与外部请求 | 核对来源、回执及过期事实 | 实际增量未知 |
| 失败恢复 | 可能需备份仓库与额外核查 | 停写、核对目录和恢复设置 | 未实测恢复时间 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 跨会话复用 | 回合分层读写 | 同题正确率与人工节省 |
| 记忆稳定性 | 可选冻结与边界守卫 | 缓存收益及过期代价 |
| 恢复 | 重启排期与设置迁移入口 | 实际远端和数据治理成效 |

> **思考**：[Q03](#research-q03) 默认存储仍可能共享，回合 View 不能代替审查物理与外部范围。[Q02](#research-q02) 冻结配置也可能延迟新事实进入当前前缀。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把偏好、项目资料与耐久记忆组合进可按回合查询的 View。[Q02](#research-q02) 可按会话选择是否冻结快照，并保留边界变化判定。

将当前回合的代际固定与数据物理范围分开，设置迁移拒绝歧义，备份状态区分提交和推送。没有验收真实启动及退出。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 默认存储仍可能共享，回合 View 不能代替审查物理与外部范围。[Q02](#research-q02) 冻结配置也可能延迟新事实进入当前前缀。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 仅从两份隔离的工作区与虚构决策开始，暂关外部来源和 Git。复核实际作用目录、读取来源及写入凭据。若结果串项目或找不到原件，停用自动写入并切回人工。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持回合路由、冻结条件、存储配置和恢复机制。实际宿主数据边界、召回质量和备份效果待验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/host/plugin.ts、src/host/tools.ts、src/core/turns.ts、src/host/config/normalize.ts、src/host/lifecycle.ts、src/host/memory-snapshot.ts、src/host/config/paths.ts、src/sdk/workspace-storage.ts、src/host/source-session.ts、plugins/dsh-mnemon-source-documents/src/source.ts、plugins/dsh-mnemon-source-documents/tests/source.spec.ts、src/host/auto-backup.ts、src/host/config/facade.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包及 Starter 所挂载的相关组件，核查实际根 Host、快照、工作区路径与恢复；未独立评估每个 provider。
- 下一步：检查固定代码及作者测试断言，未安装插件、运行测试或联机备份。

**分析版本**

- **仓库**：[omdsh-dev/dsh-mnemon](https://github.com/omdsh-dev/dsh-mnemon)
- **版本号**：0.5.58（[固定提交 4f2739f](https://github.com/omdsh-dev/dsh-mnemon/tree/4f2739ff697bf52466ab52655b7738ab4f085ff3)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 当用户可见提示包含来源版本和复核时间时，可能减少过期引用，需与手工和不同快照模式同题检验。

检查固定代码及作者测试断言，未安装插件、运行测试或联机备份。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 151 | 12764 | — | — | 274704 |
| .mjs | source | 22 | 4207 | 3971 | 44 | — |
| .ts | source | 350 | 56912 | 53026 | 114 | — |
| .ts | test | 119 | 53938 | 48965 | 1303 | — |
| .tsx | source | 78 | 16153 | 15120 | 8 | — |
| .tsx | test | 21 | 16849 | 15154 | 443 | — |
| .mjs | example | 31 | 3482 | 3280 | 72 | — |
| .cjs | example | 1 | 18 | 17 | 0 | — |
| .ts | example | 19 | 1898 | 1764 | 50 | — |
| .tsx | example | 2 | 182 | 169 | 4 | — |
| .mjs | test | 7 | 2216 | 1971 | 110 | — |
| .md | example | 4 | 40 | — | — | 217 |

</details>

**活跃度**

[![近30天关闭 92](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=92&color=737b86&logo=github)](https://github.com/omdsh-dev/dsh-mnemon/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z)

暂未获取：Issue 未关闭、近30天新建。

统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断 Starter 如何跨会话重用可核对记忆，以及会话快照、工作区路径和重启恢复怎样影响采用。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 怎样把可重用记忆接到 DSH 的一个真实回合？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

同一项目跨会话反复交接时，使用者希望旧决策和偏好能按需引用而不重贴整份说明。根 Starter 加载 Host 和分包来源，Host 注入宿主设置、命令、Agent 和工具服务。工具拒绝本回合未提供的路由 ID，执行管理器在已固定的代际和视图内读取；写路径检查全局启用状态和供给的动作，把 provider 凭据返回给调用者。相比手工附上下文，可以按已授权来源查询并查看结果和写入回执。用户仍要核对原始来源与最终持久化，收到回执本身不能推成写入成功。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:118-133](https://github.com/omdsh-dev/dsh-mnemon/blob/4f2739ff697bf52466ab52655b7738ab4f085ff3/package.json#L118-L133)

根包宿主与 Web 声明。

<details>
<summary>查看原文（16行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-connection",
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-client-ui-layout",
        "@deepseek-ai/dsh-client-ui-sidebar",
        "@deepseek-ai/dsh-client-ui-renderer",
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-ui-session",
        "@deepseek-ai/dsh-client-locale"
      ],
      "platform": "web"
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:30-62](https://github.com/omdsh-dev/dsh-mnemon/blob/4f2739ff697bf52466ab52655b7738ab4f085ff3/cordis.patch.yml#L30-L62)

Starter 的根模块及默认来源。

<details>
<summary>查看原文（33行）</summary>

```text
      config:
        - id: mnemon
          # Core/Host and default settings. Sources own their independent Entries.
          name: dsh-mnemon
          config:
            routingGuidance: true
            lifecycleEnabled: true
            recallMode: guided
            writebackMode: guided
            idleReviewMs: 30000
            tabEnabled: true
            writeEnabled: true
            remoteAccess: read-only
            timeoutMs: 10000
            defaultRecallLimit: 10
            embedding:
              enabled: false
              endpoint: http://localhost:11434
              model: nomic-embed-text
            recallQuality:
              policy: strict-v1
              lowScoreThreshold: 0.25
              highScoreThreshold: 0.6
              candidateMultiplier: 3
              maxMediumResults: 4
              maxRankedResults: 4
              maxUnknownResults: 2
        - id: mnemon-source-runtime
          name: dsh-mnemon-source-runtime
        - id: mnemon-source-documents
          name: dsh-mnemon-source-documents
        - id: mnemon-source-memory-spaces
          name: dsh-mnemon-source-memory-spaces
```

</details>

**依据 3 · 源码核查**：[src/host/plugin.ts:164-180](https://github.com/omdsh-dev/dsh-mnemon/blob/4f2739ff697bf52466ab52655b7738ab4f085ff3/src/host/plugin.ts#L164-L180)

根 Host 工具、生命周期和审批注册。

<details>
<summary>查看原文（17行）</summary>

```text
  ctx.effect(() => {
    const stop = lifecycle.start()
    return async () => {
      stop()
      await skills.dispose()
      await coordinator.dispose()
      runtime.dispose()
    }
  }, 'dsh-mnemon.lifecycle-root()')
  ctx.effect(() => {
    const loader = ctx.get('loader') as { await?(): Promise<unknown> } | undefined
    return registerTools(ctx, runtime, coordinator, extensions, loader?.await?.())
  }, 'dsh-mnemon: Source tool lifecycle')
  registerCommands(ctx.commands, runtime, coordinator)
  ctx.effect(() => registerMemoryWriteApproval(ctx, runtime), 'dsh-mnemon: memory write approval')
  registerGuidance(ctx, resolved, runtime)
  ctx.inject(['connection', 'webServer'], (webContext) => {
```

</details>

**依据 4 · 源码核查**：[src/host/tools.ts:137-186](https://github.com/omdsh-dev/dsh-mnemon/blob/4f2739ff697bf52466ab52655b7738ab4f085ff3/src/host/tools.ts#L137-L186)

读路由和写动作入口。

<details>
<summary>查看原文（50行）</summary>

```text
function registerViewTools(ctx: HostContextShape, { runtimeFor, config, composableTurn }: ToolHelpers, coordinator: MnemonSubagentCoordinator): void {
  ctx.tools.register(definition({
    name: 'mnemon_view_route',
    description: 'Execute one exact Route offered in the current MNEMON VIEW ROUTES envelope. Use only ids present in that envelope; the Host binds the request to its hidden ReadGrant, enforces call/result/character budgets, and returns Evidence.',
    parameters: {
      type: 'object',
      properties: {
        routeId: { type: 'string', description: 'Exact View Route id.' },
        input: { type: 'object', additionalProperties: true, description: 'Route-specific JSON input described by the offered Route.' },
      },
      required: ['routeId', 'input'],
    },
    output: { schema: JSON_OBJECT_OUTPUT, render: (_args: unknown, value: unknown) => text(value),
      presentationMeta: memoryReadPresentation(undefined, 'view-route', 'routeId') },
    execute: async (args: { routeId: string; input: MemoryJsonValue }, exec: ToolExecution) => {
      const { manager, turn } = composableTurn(exec)
      const refusal = unofferedViewId(runtimeFor(exec), turn, 'route', args.routeId, exec.agent)
      if (refusal !== undefined) throw new Error(refusal)
      const evidence = await manager.executeRoute(turn.turnId, args.routeId, args.input, exec.signal)
      return evidence.output ?? evidence
    },
    presentCall: (args: { routeId: string }) => ({ card: 'generic', title: 'Query composable memory', kind: 'search', rawInput: args.routeId }),
    presentResult: () => ({ card: 'generic', title: 'Composable memory evidence ready' }),
  } as never))

  ctx.tools.register(definition({
    name: 'mnemon_view_action',
    description: 'Execute one exact Action offered in the current MNEMON VIEW ROUTES envelope. The Host rechecks write policy and authority at call time and returns a mutation Receipt; an offer is never itself authorization.',
    parameters: {
      type: 'object',
      properties: {
        offerId: { type: 'string', description: 'Exact View ActionOffer id.' },
        input: { type: 'object', additionalProperties: true, description: 'Action-specific JSON input described by the offered Action.' },
      },
      required: ['offerId', 'input'],
    },
    output: { schema: JSON_OBJECT_OUTPUT, render: (_args: unknown, value: unknown) => text(value),
      presentationMeta: memoryWritePresentation(undefined, 'view-action', 'offerId') },
    execute: (args: { offerId: string; input: MemoryJsonValue }, exec: ToolExecution) => {
      if (!config.writeEnabled) throw new Error('dsh-mnemon is configured read-only (writeEnabled: false)')
      const agent = requireAgent(exec)
      const graph = runtimeFor(exec)
      const turn = graph.composableTurns.activeTurn(agent.id)
      const refusal = turn === undefined ? undefined : unofferedViewId(graph, turn, 'action', args.offerId, exec.agent)
      if (refusal !== undefined) throw new Error(refusal)
      const offer = turn?.view.actionOffers.find(candidate => candidate.id === args.offerId)
      const source = offer === undefined ? undefined : graph.memoryComposition.generation(turn!.view.runtimeGeneration)?.sourceInstances()
        .find(candidate => candidate.sourceInstanceKey === offer.sourceInstanceKey)
      const receipt = coordinator.action(agent, args.offerId, args.input, exec.signal)
      return source?.sourceTypeId === 'documents' ? receipt.then(documentActionReceipt) : receipt
```

</details>

**依据 5 · 源码核查**：[src/core/turns.ts:175-198](https://github.com/omdsh-dev/dsh-mnemon/blob/4f2739ff697bf52466ab52655b7738ab4f085ff3/src/core/turns.ts#L175-L198)

固定代际租约下执行，完成后释放。

<details>
<summary>查看原文（24行）</summary>

```text
    const view = this.get(viewId)
    if (view === undefined) throw new Error(`Composable Memory View is not pinned: ${viewId}`)
    return createMemoryWake(view, bindings)
  }

  async executeRoute(turnId: string, routeId: string, input: MemoryJsonValue, signal?: AbortSignal): Promise<MemoryEvidence> {
    const stored = this.requireTurn(turnId)
    const operation = this.generations.acquire(stored.lease.id)
    try { return await operation.generation.executeRoute(stored.context.view, routeId, input, signal, DEFAULT_MEMORY_VIEW_BUDGET, stored.context) }
    finally { operation.release() }
  }

  async executeAction(
    turnId: string,
    offerId: string,
    input: MemoryJsonValue,
    authorize: (offer: MemoryActionOffer) => boolean | Promise<boolean>,
    signal?: AbortSignal,
  ): Promise<MemoryMutationReceipt> {
    const stored = this.requireTurn(turnId)
    const operation = this.generations.acquire(stored.lease.id)
    try { return await operation.generation.executeAction(stored.context.view, offerId, input, authorize, signal, stored.context) }
    finally { operation.release() }
  }
```

</details>

#### 缺口

- 真实宿主召回质量和写入结果未测
  **影响**：跨会话复用及降低人工核对仍是条件性判断
  **进一步探讨**：在非敏感回合按来源记录查询命中、拒绝和回执完成状态

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 会话快照冻结是否等于整个会话都使用同一份记忆？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

默认刷新策略仍是 on-change；可选 session-start 将冻结信号传给计划器。能沿用旧快照须同时满足当前文本存在、非显式 checkpoint、边界与分支可见性都相同等条件。显式 checkpoint 或这些条件失效时，逻辑会按兼容性重新判定保留或替换。冻结针对会话投影的快照事件，当前 View 的读取仍绑定回合；它也不能隔离物理数据目录。对稳定偏好可以思考减少前缀反复变更，对经常修订的项目说明则有旧事实继续可见的取舍。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/config/normalize.ts:154-163](https://github.com/omdsh-dev/dsh-mnemon/blob/4f2739ff697bf52466ab52655b7738ab4f085ff3/src/host/config/normalize.ts#L154-L163)

默认 on-change 并只接受两种模式。

<details>
<summary>查看原文（10行）</summary>

```text
  const snapshotRefresh = value?.snapshotRefresh ?? 'on-change'
  if (snapshotRefresh !== 'on-change' && snapshotRefresh !== 'session-start') {
    throw new Error('dsh-mnemon: Runtime snapshotRefresh must be "on-change" or "session-start"')
  }
  return {
    bm25Recall,
    indexPush,
    deferLowPriority,
    inheritToSubagents,
    snapshotRefresh,
```

</details>

**依据 2 · 源码核查**：[src/host/lifecycle.ts:545-552](https://github.com/omdsh-dev/dsh-mnemon/blob/4f2739ff697bf52466ab52655b7738ab4f085ff3/src/host/lifecycle.ts#L545-L552)

将会话策略转为冻结标志。

```text
  private planSnapshot(options: MemorySnapshotOptions): ReturnType<typeof prepareMemorySnapshot> {
    const presentation = options.recall?.view.view
    const view = presentation ?? this.memoryTurn?.current?.context.view
    const wake = this.config.lifecycleEnabled && !this.memoryTurn?.excluded ? this.memoryWake(presentation) : undefined
    const ranges = wake === undefined ? undefined : runtimeSnapshotRanges(wake)
    const refresh = this.config.runtimeMemory.snapshotRefresh
    return prepareMemorySnapshot(this.agent.session, wake?.text, wake === undefined ? undefined : memorySnapshotState(view, refresh),
      { ...options, freeze: refresh === 'session-start', ...(ranges === undefined ? {} : { runtimeRanges: ranges }) })
```

**依据 3 · 源码核查**：[src/host/memory-snapshot.ts:149-179](https://github.com/omdsh-dev/dsh-mnemon/blob/4f2739ff697bf52466ab52655b7738ab4f085ff3/src/host/memory-snapshot.ts#L149-L179)

旧快照的冻结、兼容性、显式检查点与替换。

<details>
<summary>查看原文（31行）</summary>

```text
  })
  const latest = snapshots.at(-1)
  const freeze = options.freeze === true
  const frozen = freeze && options.checkpoint !== true && current !== undefined
    && state?.branchVisibility !== undefined && snapshots.length > 0
    && snapshots.every(snapshot => snapshot.state?.boundary === state.boundary
      && snapshot.state?.branchVisibility === state.branchVisibility)
  const appendOnly = options.deferRetirement === true && state?.branchVisibility !== undefined
    && (options.runtimeRanges?.length ?? 0) > 0 && snapshots.every(snapshot =>
      snapshot.state?.branchVisibility === state.branchVisibility && (snapshot.runtimeRanges?.length ?? 0) > 0)
  const compatible = state !== undefined && snapshots.every(snapshot => snapshot.state?.boundary === state.boundary
    && (!freeze || snapshot.state.branchVisibility === state.branchVisibility)
    && (appendOnly || retainsSnapshotEntries(snapshot.state.entries, state.entries)))
  const unchanged = current !== undefined && latest?.text === current
  const count = snapshots.length + (unchanged ? 0 : 1)
  const withinBudget = appendOnly || (count <= MAX_SNAPSHOTS && (count <= 1
    || snapshots.reduce((total, snapshot) => total + Buffer.byteLength(snapshot.text, 'utf8'), 0)
      + (unchanged || current === undefined ? 0 : Buffer.byteLength(current, 'utf8')) <= MAX_SNAPSHOT_BYTES))
  const retained = current === undefined ? []
    : frozen ? snapshots
    : options.checkpoint === true ? unchanged && state !== undefined && latest?.state?.boundary === state.boundary
      && (!freeze || latest.state.branchVisibility === state.branchVisibility)
      && retainsSnapshotEntries(latest.state.entries, state.entries) ? [latest] : []
    : compatible && withinBudget ? snapshots
    : state === undefined && unchanged ? [latest!] : []
  const recall = prepareBm25Recall(recalls, options.recall?.view, options.recall?.query, options.recall?.checkpoint === true)
  const stale = [...snapshots.filter(snapshot => !retained.includes(snapshot)).map(snapshot => snapshot.seq), ...unreadableRecalls, ...recall.retire]
  const message = current === undefined || frozen || (unchanged && retained.includes(latest!))
    ? undefined : createPluginMessage(current, 'memory-snapshot', {
        ...(state === undefined ? {} : { snapshot: state }),
        ...(options.runtimeRanges === undefined ? {} : { runtimeRanges: options.runtimeRanges }),
```

</details>

#### 缺口

- 没有测前缀稳定、缓存命中和引用时效
  **影响**：不能宣称冻结节约 token 或提高正确率
  **进一步探讨**：对比两模式在修改记忆及切换分支后的前缀变化与过时引用

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 工作区路径修复能解决什么，哪些数据仍可能跨工作区？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、场景与需求

#### 完整回答

无旧自定义目录且未选 scope 时，根仍默认 global。workspace 使用项目内 .mnemon，workspaces 用标准化路径生成独立目录；另有各来源分别配置共享 global 的选项。Documents 检查 workspaceId 是否全为空白，但保留合法路径原字符串，避免把末尾空格的目录归到另一个名字。源码测试对该路径断言创建、搜索、管理回读以及拒绝全空白 scope，测试明确跳过 Windows。回合 scope 通过严格相等约束访问绑定，但逻辑 scope、实际磁盘目录与外部 provider 权限必须分开核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/config/normalize.ts:210-226](https://github.com/omdsh-dev/dsh-mnemon/blob/4f2739ff697bf52466ab52655b7738ab4f085ff3/src/host/config/normalize.ts#L210-L226)

默认全局和来源独立 scope。

<details>
<summary>查看原文（17行）</summary>

```text
  if (config.memoryView !== undefined) validateMemoryViewPreferences(config.memoryView)
  const cliPath = optionalText(config.cliPath)
  const legacyDataDir = optionalText(config.dataDir)
  const legacyPacks = resolveCustomPacks(config.customPacks, legacyDataDir)
  const requestedPackId = optionalText(config.customPackId)
  if (requestedPackId !== undefined && !CUSTOM_PACK_ID.test(requestedPackId)) throw new Error('dsh-mnemon: customPackId is invalid')
  const store = optionalText(config.store)
  const storageScope = config.storageScope ?? (legacyDataDir === undefined && legacyPacks.length === 0 ? 'global' : 'custom')
  if (!['global', 'workspace', 'custom', 'workspaces'].includes(storageScope)) throw new Error('dsh-mnemon: unsupported storageScope')
  const runtimeUserScope = config.runtimeUserScope ?? 'storage'
  if (runtimeUserScope !== 'storage' && runtimeUserScope !== 'global') throw new Error(`dsh-mnemon: unsupported Runtime USER.md scope: ${String(runtimeUserScope)}`)
  const documentsScope = config.documentsScope ?? 'storage'
  if (documentsScope !== 'storage' && documentsScope !== 'global') throw new Error(`dsh-mnemon: unsupported Documents scope: ${String(documentsScope)}`)
  const memorySpacesScope = config.memorySpacesScope ?? 'storage'
  if (memorySpacesScope !== 'storage' && memorySpacesScope !== 'global') throw new Error(`dsh-mnemon: unsupported Memory Spaces scope: ${String(memorySpacesScope)}`)
  const confirmWrites = config.confirmWrites ?? false
  if (typeof confirmWrites !== 'boolean') throw new Error('dsh-mnemon: confirmWrites must be a boolean')
```

</details>

**依据 2 · 源码核查**：[src/host/config/paths.ts:30-54](https://github.com/omdsh-dev/dsh-mnemon/blob/4f2739ff697bf52466ab52655b7738ab4f085ff3/src/host/config/paths.ts#L30-L54)

global、workspace、workspaces 与目录锁绑定。

<details>
<summary>查看原文（25行）</summary>

```text
export function resolveGlobalDataDir(env: NodeJS.ProcessEnv = process.env, home = homedir()): string {
  const configured = env.MNEMON_DATA_DIR?.trim()
  return resolve(expandUserPath(configured || '~/.mnemon', home))
}

function expandDirectory(value: string): string {
  return resolve(expandUserPath(value))
}

function storageDirectory(config: Pick<ResolvedConfig, 'storageScope' | 'dataDir'>, workspaceRoot?: string): string {
  const globalRoot = resolveGlobalDataDir()
  switch (config.storageScope) {
    case 'global': return globalRoot
    case 'custom': return expandDirectory(config.dataDir!)
    case 'workspace': return resolve(workspaceRoot ?? process.cwd(), '.mnemon')
    case 'workspaces': return join(config.dataDir === undefined ? globalRoot : expandDirectory(config.dataDir), 'workspaces', workspaceStorageId(resolve(workspaceRoot ?? process.cwd())))
  }
}

export function createStorageRoot(config: Pick<ResolvedConfig, 'storageScope' | 'dataDir'>, workspaceRoot?: string): StorageRoot {
  const directory = storageDirectory(config, workspaceRoot)
  return {
    effectiveDataDir: () => directory,
    withExclusive: operation => withMemoryStorageLock(directory, operation),
  }
```

</details>

**依据 3 · 源码核查**：[src/sdk/workspace-storage.ts:5-29](https://github.com/omdsh-dev/dsh-mnemon/blob/4f2739ff697bf52466ab52655b7738ab4f085ff3/src/sdk/workspace-storage.ts#L5-L29)

规范化路径保留实际目录路径并哈希。

<details>
<summary>查看原文（25行）</summary>

```text
export function canonicalWorkspacePath(workspacePath: string): string {
  if (!isAbsolute(workspacePath) || workspacePath.includes('\0')) throw new Error('Workspace path must be absolute')
  let parent = resolve(workspacePath)
  const suffix: string[] = []
  for (;;) {
    let real: string
    try { real = realpathSync.native(parent) }
    catch (error) {
      if ((error as NodeJS.ErrnoException).code !== 'ENOENT') throw error
      const next = dirname(parent)
      if (next === parent) throw error
      suffix.unshift(parent.slice(next.length).replace(/^[/\\]+/u, ''))
      parent = next
      continue
    }
    if (suffix.length > 0 && !statSync(real).isDirectory()) {
      throw Object.assign(new Error(`ENOTDIR: not a directory, realpath '${parent}'`), { code: 'ENOTDIR', path: parent, syscall: 'realpath' })
    }
    return join(real, ...suffix)
  }
}

export function workspaceStorageId(workspacePath: string): string {
  return createHash('sha256').update(canonicalWorkspacePath(workspacePath)).digest('hex')
}
```

</details>

**依据 4 · 源码核查**：[src/host/source-session.ts:18-21](https://github.com/omdsh-dev/dsh-mnemon/blob/4f2739ff697bf52466ab52655b7738ab4f085ff3/src/host/source-session.ts#L18-L21)

只接受与固定回合相同的 scope。

```text
  forTurn(turn: ComposableMemoryTurn): SourceSession {
    if (turn.scope.agentId !== this.scope.agentId || turn.scope.sessionId !== this.scope.sessionId
      || turn.scope.storage !== this.scope.storage || turn.scope.workspaceId !== this.scope.workspaceId) throw new Error('Source session scope does not match the pinned turn')
    return new SourceSession(this.generations, this.turns, this.typeId, this.scope, turn, this.instanceKey, this.generation)
```

**依据 5 · 源码核查**：[plugins/dsh-mnemon-source-documents/src/source.ts:10-18](https://github.com/omdsh-dev/dsh-mnemon/blob/4f2739ff697bf52466ab52655b7738ab4f085ff3/plugins/dsh-mnemon-source-documents/src/source.ts#L10-L18)

仅用 trim 判空，不更改合法路径。

```text
function workspace(scope: { workspaceId?: string }): string | undefined {
  const value = scope.workspaceId
  return value === undefined || value.trim() === '' ? undefined : value
}

function grantIds(grant: MemoryReadGrant, includeArchived = false): string[] {
  const value = record(grant.value, 'Documents ReadGrant')
  return [...(stringArray(value.documentIds, 'documentIds', 10_000) ?? []),
    ...(includeArchived ? stringArray(value.archivedDocumentIds, 'archivedDocumentIds', 10_000) ?? [] : [])]
```

**依据 6 · 源码核查**：[plugins/dsh-mnemon-source-documents/tests/source.spec.ts:93-121](https://github.com/omdsh-dev/dsh-mnemon/blob/4f2739ff697bf52466ab52655b7738ab4f085ff3/plugins/dsh-mnemon-source-documents/tests/source.spec.ts#L93-L121)

非 Windows 的固定源码测试断言。

<details>
<summary>查看原文（29行）</summary>

```text
  it.skipIf(process.platform === 'win32')('serves facts, routes, search, and management when the workspace path ends with whitespace', async () => {
    const directory = mkdtempSync(join(tmpdir(), 'mnemon-documents-trailing-space-'))
    const workspace = join(directory, 'ws-trailing ')
    mkdirSync(workspace)
    const runner = new MemoryCompositionRunner()
    try {
      await runner.mount(strategy, { instanceId: 'strategy' })
      await runner.mount(plugin, { instanceId: 'work', config: { dataDir: join(directory, 'data') } })
      const scope = { storage: 'custom' as const, workspaceId: workspace }
      const first = await runner.beginTurn({ scope })
      try {
        expect(first.view.diagnostics ?? []).toEqual([])
        expect(first.view.routes.map(route => route.sourceRouteId)).toEqual(['search'])
        const offer = first.view.actionOffers.find(value => value.sourceActionId === 'create')!
        const receipt = await first.executeAction(offer.id, { title: 'Trailing space doc', content: 'trailing-space sentinel' }, () => true)
        expect(receipt.status).toBe('succeeded')
      } finally { first.release() }
      const next = await runner.beginTurn({ scope })
      try {
        const route = next.view.routes.find(value => value.sourceRouteId === 'search')!
        const evidence = await next.executeRoute(route.id, { query: 'trailing-space' })
        expect(evidence.items).toHaveLength(1)
      } finally { next.release() }
      const managed = await runner.executeManagement({
        sourceInstanceKey: 'source:work', scope, mode: 'read', operation: 'snapshot', input: null, confirmed: false,
      })
      expect(managed.value).toMatchObject({ workspaceRoot: workspace, activeCount: 1 })
      await expect(runner.executeManagement({
        sourceInstanceKey: 'source:work', scope: { storage: 'custom', workspaceId: '   ' }, mode: 'read', operation: 'snapshot', input: null, confirmed: false,
```

</details>

#### 缺口

- 未在两个实际工作区检查磁盘、召回和远端权限
  **影响**：允许全局来源时存在跨工作区共享的条件
  **进一步探讨**：用隔离目录和两条不同的虚构事实检查 View、文件位置及召回归属

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 重启自动备份与设置迁移会产生哪些额外状态和风险？

**研究主题**：工程质量与复用、效果与总成本、依赖、兼容与流程

#### 完整回答

自动 Git 备份默认关闭。启用同步和正周期后，调度器读取已保存运行时间，再与本进程尝试时间择较新者排期。若有远端且可写会请求 push，回报区分本地提交标识、推送状态及错误；无仓库或只读时分开处理。配置或退出会取消定时任务和正在等待的操作，取消时外部副作用仍须按真实回执核查。设置恢复在宿主原生导入未结束时等待，读取受限大小的历史备份，拒绝含歧义的 Entry 并按新配置预览后再应用。该改动帮助重启恢复，但会引入数据出口、远端授权和迁移维护，试用宜从禁用同步和无外部来源开始。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/config/normalize.ts:258-268](https://github.com/omdsh-dev/dsh-mnemon/blob/4f2739ff697bf52466ab52655b7738ab4f085ff3/src/host/config/normalize.ts#L258-L268)

默认禁用同步。

<details>
<summary>查看原文（11行）</summary>

```text
    lifecycleEnabled: config.lifecycleEnabled ?? true,
    recallMode: config.recallMode ?? 'guided',
    writebackMode: config.writebackMode ?? 'guided',
    idleReviewMs: boundedInteger(config.idleReviewMs, DEFAULT_IDLE_REVIEW_MS, MIN_IDLE_REVIEW_MS, MAX_IDLE_REVIEW_MS, 'idleReviewMs'),
    idleReview: IdleReviewSchema(config.idleReview ?? {}),
    conversationInteraction: resolveInteractionConfig(config.conversationInteraction),
    skills: resolveSkillsConfig(config.skills),
    persistenceStrategy: resolvePersistenceStrategy(config.persistenceStrategy),
    taskAgentModel: resolveTaskAgentModel(config.taskAgentModel),
    subagentProviderNames: resolveSubagentProviderNames(config.subagentProviderNames),
    syncEnabled: config.syncEnabled ?? false,
```

</details>

**依据 2 · 源码核查**：[src/host/auto-backup.ts:55-90](https://github.com/omdsh-dev/dsh-mnemon/blob/4f2739ff697bf52466ab52655b7738ab4f085ff3/src/host/auto-backup.ts#L55-L90)

配置、持久基准和重启后排期。

<details>
<summary>查看原文（36行）</summary>

```text
  private readSettings(): { minutes: number; hasRepository: boolean } {
    if (!this.runtime.config.syncEnabled) return { minutes: 0, hasRepository: false }
    try {
      const settings = this.runtime.sync.settings().read()
      return { minutes: settings.autoBackupMinutes, hasRepository: settings.repoUrl !== undefined }
    } catch {
      return { minutes: 0, hasRepository: false }
    }
  }

  private persistedLastRunAt(nowMs: number): number | undefined {
    const last = this.runtime.sync.lastRun()
    if (last === undefined) return undefined
    const at = Date.parse(last.at)
    return Number.isFinite(at) && at <= nowMs ? at : undefined
  }

  private schedule(): void {
    if (this.stopped || this.running || this.timer !== undefined) return
    const { minutes, hasRepository } = this.readSettings()
    if (minutes <= 0) {
      this.nextRunAt = undefined
      return
    }
    const nowMs = this.now().getTime()
    const intervalMs = minutes * MINUTE_MS
    const persisted = hasRepository ? this.persistedLastRunAt(nowMs) : undefined
    const baseline = this.lastAttemptAt !== undefined && this.lastAttemptAt <= nowMs
      ? persisted === undefined ? this.lastAttemptAt : Math.max(persisted, this.lastAttemptAt)
      : persisted ?? nowMs
    const waitMs = Math.max(0, baseline + intervalMs - nowMs)
    this.nextRunAt = nowMs + waitMs
    this.timer = setTimeout(() => {
      this.timer = undefined
      void this.run()
    }, waitMs)
```

</details>

**依据 3 · 源码核查**：[src/host/auto-backup.ts:93-137](https://github.com/omdsh-dev/dsh-mnemon/blob/4f2739ff697bf52466ab52655b7738ab4f085ff3/src/host/auto-backup.ts#L93-L137)

取消、备份发起、推送状态和失败处理。

<details>
<summary>查看原文（45行）</summary>

```text
  private cancel(): void {
    if (this.timer !== undefined) {
      clearTimeout(this.timer)
      this.timer = undefined
    }
    this.nextRunAt = undefined
    this.controller?.abort()
    this.controller = undefined
  }

  private async run(): Promise<void> {
    if (this.stopped || this.running) return
    const sync = this.runtime.sync
    this.running = true
    const controller = new AbortController()
    this.controller = controller
    try {
      const settings = sync.settings().read()
      if (settings.repoUrl === undefined) {
        this.lastError = undefined
        this.lastFailure = undefined
      } else if (!this.runtime.config.writeEnabled) {
        this.lastError = 'dsh-mnemon is configured read-only'
        this.lastFailure = undefined
      } else {
        const result = await sync.push({ signal: controller.signal })
        this.lastAt = this.now().toISOString()
        this.lastCommit = result.commit
        this.lastPushed = result.pushed
        this.lastError = result.pushed ? undefined : result.committed ? result.reason : undefined
        this.lastFailure = this.lastError === undefined ? undefined : result.failure
      }
    } catch (error) {
      const message = error instanceof Error ? error.message : String(error)
      const reason = error instanceof Error ? (error as { reason?: unknown }).reason : undefined
      if (!this.stopped && !controller.signal.aborted && reason !== 'busy' && !message.includes(BUSY_MESSAGE)) {
        this.lastError = message
        this.lastFailure = typeof reason === 'string' ? reason as MnemonSyncFailureReason : undefined
        console.warn('dsh-mnemon: automatic Git backup failed', error)
      }
    } finally {
      this.running = false
      if (this.controller === controller) this.controller = undefined
      if (!this.stopped && !controller.signal.aborted) this.lastAttemptAt = this.now().getTime()
      this.schedule()
```

</details>

**依据 4 · 源码核查**：[src/host/config/facade.ts:294-337](https://github.com/omdsh-dev/dsh-mnemon/blob/4f2739ff697bf52466ab52655b7738ab4f085ff3/src/host/config/facade.ts#L294-L337)

迁移门槛、保留备份、歧义处理和真实写入。

<details>
<summary>查看原文（44行）</summary>

```text
    const entry = this.owner?.entry
    if (!this.writable || profile?.home === undefined || entry === undefined) return
    if (this.nativeImportPending) {
      console.warn('dsh-mnemon: DSH is importing settings.yaml; restart once to recover retained Mnemon UI and plugin preferences')
      return
    }
    if (plainHostConfig(this.owner?.config ?? this.input).legacySettingsImported) return
    const viewNamespace = [...this.registrations.keys()].find(namespace => namespace.startsWith('mnemon-view'))
    if (viewNamespace === undefined) return
    const legacyNamespace = viewNamespace.replace(/^mnemon-view/u, 'mnemon-plugins')
    const backup = join(profile.home, 'settings.yaml.imported')
    let text: string
    try {
      if ((await stat(backup)).size > 1024 * 1024) throw new Error('Legacy settings backup exceeds the import limit')
      text = await readFile(backup, 'utf8')
    } catch (error) {
      if (typeof error === 'object' && error !== null && 'code' in error && error.code === 'ENOENT') return
      throw error
    }
    const sections: unknown = profileYaml(text)
    const plan = () => {
      const configuration = this.editor!.configuration().find(item => item.entry === entry)
      if (configuration === undefined) throw new Error('Mnemon profile entry is no longer editable')
      const document: unknown = profileYaml(readFileSync(this.editor!.documentPath, 'utf8'))
      const entryOverrides = Array.isArray(document) ? document.flatMap(value => {
        const row = objectRecord(value)
        if (typeof row.id !== 'string') return []
        const entries = this.editor!.entries().filter(candidate => candidate.options.id === row.id)
        if (entries.length > 1) throw new Error('Legacy settings import requires unambiguous profile Entry ids')
        return [{ id: entries[0]?.id ?? row.id, ...('disabled' in row ? { disabled: row.disabled } : {}), ...('config' in row ? { config: row.config } : {}) }]
      }) : []
      return planLegacySettingsImport({ entryId: entry.options.id, viewNamespace, legacyNamespace, sections, currentOverride: configuration.override, entryOverrides, sourceEntryIds })
    }
    const preview = plan()
    if (Object.keys(preview.patch).length === 0) {
      if (preview.diagnostics.length > 0) console.warn('dsh-mnemon: legacy settings were not imported; retained backup requires review')
      return
    }
    if (this.closed) return
    await this.editor!.edit(entry, current => {
      if (this.closed) throw new Error('Mnemon settings are disposed')
      const next = plan()
      return { ...current, ...next.patch }
    })
```

</details>

#### 缺口

- 实际远端恢复和迁移回放未完成
  **影响**：无法评估数据保留、恢复耗时与写入授权是否满足团队要求
  **进一步探讨**：对仅含合成记录的本地测试仓库复核去向、回执及退出，再联系授权人判断是否启用远端

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎样验证这些控制能带来跨会话收益而不过期或串项目？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

给两个隔离工作区放不同的虚构决策和一条会变更的偏好，关外部来源和 Git，将手工项目说明、默认刷新和冻结模式分别做同题比较。记录正确归属、原件定位、状态回执、上下文用量、人工核对时间和 stale 引用。一个待验证假设是把原始版本与复核时间加入用户可见的采用提醒，可在保留插件复用的同时减少旧决策沿用。若出现跨项目引用、错误写入回执，或核对后仍比手工说明慢，则回退人工选材；不据源码估算金额或节省。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/memory-snapshot.ts:151-177](https://github.com/omdsh-dev/dsh-mnemon/blob/4f2739ff697bf52466ab52655b7738ab4f085ff3/src/host/memory-snapshot.ts#L151-L177)

快照模式提供可对照机制。

<details>
<summary>查看原文（27行）</summary>

```text
  const freeze = options.freeze === true
  const frozen = freeze && options.checkpoint !== true && current !== undefined
    && state?.branchVisibility !== undefined && snapshots.length > 0
    && snapshots.every(snapshot => snapshot.state?.boundary === state.boundary
      && snapshot.state?.branchVisibility === state.branchVisibility)
  const appendOnly = options.deferRetirement === true && state?.branchVisibility !== undefined
    && (options.runtimeRanges?.length ?? 0) > 0 && snapshots.every(snapshot =>
      snapshot.state?.branchVisibility === state.branchVisibility && (snapshot.runtimeRanges?.length ?? 0) > 0)
  const compatible = state !== undefined && snapshots.every(snapshot => snapshot.state?.boundary === state.boundary
    && (!freeze || snapshot.state.branchVisibility === state.branchVisibility)
    && (appendOnly || retainsSnapshotEntries(snapshot.state.entries, state.entries)))
  const unchanged = current !== undefined && latest?.text === current
  const count = snapshots.length + (unchanged ? 0 : 1)
  const withinBudget = appendOnly || (count <= MAX_SNAPSHOTS && (count <= 1
    || snapshots.reduce((total, snapshot) => total + Buffer.byteLength(snapshot.text, 'utf8'), 0)
      + (unchanged || current === undefined ? 0 : Buffer.byteLength(current, 'utf8')) <= MAX_SNAPSHOT_BYTES))
  const retained = current === undefined ? []
    : frozen ? snapshots
    : options.checkpoint === true ? unchanged && state !== undefined && latest?.state?.boundary === state.boundary
      && (!freeze || latest.state.branchVisibility === state.branchVisibility)
      && retainsSnapshotEntries(latest.state.entries, state.entries) ? [latest] : []
    : compatible && withinBudget ? snapshots
    : state === undefined && unchanged ? [latest!] : []
  const recall = prepareBm25Recall(recalls, options.recall?.view, options.recall?.query, options.recall?.checkpoint === true)
  const stale = [...snapshots.filter(snapshot => !retained.includes(snapshot)).map(snapshot => snapshot.seq), ...unreadableRecalls, ...recall.retire]
  const message = current === undefined || frozen || (unchanged && retained.includes(latest!))
    ? undefined : createPluginMessage(current, 'memory-snapshot', {
```

</details>

**依据 2 · 源码核查**：[src/core/turns.ts:180-198](https://github.com/omdsh-dev/dsh-mnemon/blob/4f2739ff697bf52466ab52655b7738ab4f085ff3/src/core/turns.ts#L180-L198)

可核对的读和写结果。

<details>
<summary>查看原文（19行）</summary>

```text
  async executeRoute(turnId: string, routeId: string, input: MemoryJsonValue, signal?: AbortSignal): Promise<MemoryEvidence> {
    const stored = this.requireTurn(turnId)
    const operation = this.generations.acquire(stored.lease.id)
    try { return await operation.generation.executeRoute(stored.context.view, routeId, input, signal, DEFAULT_MEMORY_VIEW_BUDGET, stored.context) }
    finally { operation.release() }
  }

  async executeAction(
    turnId: string,
    offerId: string,
    input: MemoryJsonValue,
    authorize: (offer: MemoryActionOffer) => boolean | Promise<boolean>,
    signal?: AbortSignal,
  ): Promise<MemoryMutationReceipt> {
    const stored = this.requireTurn(turnId)
    const operation = this.generations.acquire(stored.lease.id)
    try { return await operation.generation.executeAction(stored.context.view, offerId, input, authorize, signal, stored.context) }
    finally { operation.release() }
  }
```

</details>

**依据 3 · 源码核查**：[src/host/config/paths.ts:39-54](https://github.com/omdsh-dev/dsh-mnemon/blob/4f2739ff697bf52466ab52655b7738ab4f085ff3/src/host/config/paths.ts#L39-L54)

可先选物理工作目录。

<details>
<summary>查看原文（16行）</summary>

```text
function storageDirectory(config: Pick<ResolvedConfig, 'storageScope' | 'dataDir'>, workspaceRoot?: string): string {
  const globalRoot = resolveGlobalDataDir()
  switch (config.storageScope) {
    case 'global': return globalRoot
    case 'custom': return expandDirectory(config.dataDir!)
    case 'workspace': return resolve(workspaceRoot ?? process.cwd(), '.mnemon')
    case 'workspaces': return join(config.dataDir === undefined ? globalRoot : expandDirectory(config.dataDir), 'workspaces', workspaceStorageId(resolve(workspaceRoot ?? process.cwd())))
  }
}

export function createStorageRoot(config: Pick<ResolvedConfig, 'storageScope' | 'dataDir'>, workspaceRoot?: string): StorageRoot {
  const directory = storageDirectory(config, workspaceRoot)
  return {
    effectiveDataDir: () => directory,
    withExclusive: operation => withMemoryStorageLock(directory, operation),
  }
```

</details>

#### 缺口

- 没有同题的人工以及冻结成本数据
  **影响**：无依据把机制外推到团队普遍节省
  **进一步探讨**：先以单个项目进行良性对照并记录核对时间及相同任务成功率

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
