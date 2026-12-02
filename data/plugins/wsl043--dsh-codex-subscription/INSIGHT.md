# DSH Codex 订阅适配器

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[c687b25](https://github.com/WSL043/dsh-codex-subscription/tree/c687b25f1cf254a6373955350df23fedd1d11039)

<!-- BEGIN META -->
[![GitHub ★ 556](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=556&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/WSL043/dsh-codex-subscription) [![npm 30d 45,753](https://img.shields.io/static/v1?label=npm+30d&message=45%2C753&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-codex-subscription) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-codex-subscription)
<!-- END META -->

> **功能**：在 DSH 使用已授权的 Codex 模型和配套目录。

> **亮点**：将目录、适配器挂卸和状态接入宿主。[Q01](#research-q01)

> **主要限制**：账号状态、目录和附加连接器的权限需要分别核查。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 订阅模型和目录如何装入 DSH？](#detail-section-11)
  - [Q02 · 账号变化怎样保护旧目录与读数？](#detail-section-12)
  - [Q03 · 连接器与本地桥的权限边界在哪里？](#detail-section-13)
  - [Q04 · 怎样核一次低成本单路试用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有合法订阅且需辨识模型状态的 DSH 维护者

使用官方 Codex 入口。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 订阅模型 | 通过宿主调用 | 需正规订阅和许可 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与合法订阅 | 必需 | 模型与目录 | 回原入口 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 观察 | 单路及离线账号 | 核目录与归属 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 模型与宿主 | 配置与统一审计 | 未量化 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 目录 | 支持刷新及撤回 | 真实使用未测 |

> **思考**：账号状态、目录和附加连接器的权限需要分别核查。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将目录、适配器挂卸和状态接入宿主。[Q01](#research-q01)

宿主注册订阅适配器，目录和连接器独立维护。

<a id="detail-section-5"></a>

### 1.4 主要限制

账号状态、目录和附加连接器的权限需要分别核查。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

有正规订阅的 DSH 用户可先用离线目录观察可见模型。相比离开 DSH 去原应用，插件把模型与目录状态接在宿主当前会话。若授权、目录或费用归属不清，就回官方入口。 [Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码核查。现场运行、耗时、服务和成本未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/index.js、src/model-catalog.js、src/account-transition.js、src/connectors.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究固定组件与已引证的直接依赖。
- 下一步：先固定官方允许的一个模型和一个账号，验证目录与请求回执能否对应，比较原官方入口和 DSH。退出撤适配器并核可见选项，没有授权、费用或账号关联证据时回原入口。用两虚构账号测试切换后的旧目录迟到，以观察是否减少误归属。

**分析版本**

- **仓库**：[WSL043/dsh-codex-subscription](https://github.com/WSL043/dsh-codex-subscription)
- **版本号**：3.2.37（[固定提交 c687b25](https://github.com/WSL043/dsh-codex-subscription/tree/c687b25f1cf254a6373955350df23fedd1d11039)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

用延迟样本核旧目录是否被误挂到新身份。[Q04](#research-q04)

先固定官方允许的一个模型和一个账号，验证目录与请求回执能否对应，比较原官方入口和 DSH。退出撤适配器并核可见选项，没有授权、费用或账号关联证据时回原入口。用两虚构账号测试切换后的旧目录迟到，以观察是否减少误归属。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 35 | 2546 | 2277 | 153 | — |
| .cjs | source | 1 | 65 | 63 | 2 | — |
| .md | source | 65 | 7164 | — | — | 115456 |
| .js | source | 200 | 84724 | 80243 | 5085 | — |
| .jsx | source | 50 | 7127 | 6816 | 121 | — |
| .mjs | test | 199 | 31922 | 29440 | 634 | — |
| .jsx | test | 2 | 267 | 261 | 2 | — |
| .md | example | 1 | 12 | — | — | 106 |
| .mjs | example | 1 | 96 | 88 | 3 | — |
| .cjs | test | 1 | 92 | 90 | 4 | — |
| .md | test | 1 | 22 | — | — | 313 |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/WSL043/dsh-codex-subscription/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 47](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=47&color=737b86&logo=github)](https://github.com/WSL043/dsh-codex-subscription/issues?q=is%3Aissue+created%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z) [![近30天关闭 47](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=47&color=737b86&logo=github)](https://github.com/WSL043/dsh-codex-subscription/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 使用已授权的 Codex 模型和配套目录。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 订阅模型和目录如何装入 DSH？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

有合法订阅的 DSH 用户可以用固定适配器查看其模型。注册后异步刷新目录，退出时取消刷新、撤适配器及清目录。目录失败和空目录单列状态，不可作官方模型授权证明。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:631-646](https://github.com/WSL043/dsh-codex-subscription/blob/c687b25f1cf254a6373955350df23fedd1d11039/src/index.js#L631-L646)

实际适配器注册、刷新和撤载。

<details>
<summary>查看原文（16行）</summary>

```text
    const lifetime = new AbortController()
    const defaults = withDefaultReasoningEffort(ultra.wrapAdapter(observeAdapter(reasoning.wrapAdapter(compaction.wrapAdapter(provider.wrapRetryAdapter(adapter))), provider)), {
      preference: () => settings.get()[DEFAULT_REASONING_EFFORT_FIELD],
      modelDefault: id => modelCatalog.metadata(id)?.defaultReasoningEffort,
    })
    const readyAdapter = withModelCatalogReady(hiddenDirectory.wrap(defaults), modelCatalog, { signal: lifetime.signal })
    const disposeAdapter = ctx.llm.registerAdapter([PROVIDER], readyAdapter)
    // Defer credential work until the synchronous apply() has installed resolveAuth.
    void Promise.resolve().then(() => modelCatalog.refresh({ signal: lifetime.signal }))
      .catch(error => { if (!lifetime.signal.aborted) ctx.logger?.debug?.('could not refresh Codex model catalog (%s)', error?.code ?? error?.name ?? 'unknown error') })
    return () => {
      lifetime.abort()
      disposeAdapter?.()
      modelCatalog.clear()
    }
  }, 'codex-subscription: official model catalog')
```

</details>

**依据 2 · 源码核查**：[src/model-catalog.js:386-414](https://github.com/WSL043/dsh-codex-subscription/blob/c687b25f1cf254a6373955350df23fedd1d11039/src/model-catalog.js#L386-L414)

目录失败、重试与清除。

<details>
<summary>查看原文（29行）</summary>

```text
    flight.promise = flight.promise.then(value => {
      if (current(flight)) { retries = 0; stopRetry() }
      return value
    }, error => {
      if (flight.generation === generation) {
        refreshStatus = signal?.aborted ? 'idle' : 'failed'
        if (!signal?.aborted && !isRestrictionFailureMessage(error?.message)) scheduleRetry(flight.generation)
      }
      throw error
    }).finally(() => { if (refreshing === flight) refreshing = undefined })
    return flight.promise
  }
  return Object.freeze({
    initialize, refresh,
    getModels: () => models ?? [], metadata: id => metadata.get(id),
    reviewModel: id => officialReviewModel(rawCatalog, id), revision: () => revision,
    capabilityGaps: () => [...metadata.values()].filter(model => model.unsupported && /^[a-z][a-z0-9._-]{0,79}$/u.test(model.id)).slice(0, 20).map(model => ({ model: model.id, ...structuredClone(model.unsupported) })),
    status: () => ({ source, refresh: refreshStatus }),
    flushCache: () => Promise.all([...writes].map(flight => flight.promise.catch(() => {}))),
    clear() {
      generation += 1; writeSequence += 1
      initializing?.controller.abort(cancelled()); refreshing?.controller.abort(cancelled())
      for (const flight of writes) flight.controller.abort(cancelled())
      initializing = refreshing = undefined
      stopRetry(); retries = 0; initialized = false
      models = rawCatalog = etag = accountId = undefined
      metadata = new Map(); source = 'unavailable'; refreshStatus = 'idle'
      revision += 1; notify()
    },
```

</details>

#### 缺口

- 新版现网目录和访问资格未核
  **影响**：模型出现不等于可调用
  **进一步探讨**：以离线目录替身核刷新失败与只读查询

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 账号变化怎样保护旧目录与读数？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

切换清理账号范围内的模型和状态读数，清理各步骤分开收敛，失败记录诊断。目录清除增加代次并取消旧后台读写，旧任务不能当新账号目录。旧稿的凭据写入身份应由实际账号服务另验，本轮不访问凭据。

#### 证据与依据

**依据 1 · 源码核查**：[src/account-transition.js:48-70](https://github.com/WSL043/dsh-codex-subscription/blob/c687b25f1cf254a6373955350df23fedd1d11039/src/account-transition.js#L48-L70)

账号读数清理、诊断与异步刷新。

<details>
<summary>查看原文（23行）</summary>

```text
    () => planHistoryReader?.clear?.(),
    () => usageProfileReader?.clear?.(),
    () => resetCreditService?.clear?.(),
    () => modelCatalog?.clear?.(),
    () => onAccountChanged?.(endpoint, payload?.id),
  ]
  if (endpoint === 'logout') tasks.push(() => usageReader?.clear?.(), () => accountUsageReader?.clear?.())
  if (endpoint === 'login/status') tasks.push(() => accountUsageReader?.clear?.())
  if (endpoint === 'account/remove' && typeof payload?.id === 'string') tasks.push(() => usageReader?.clearScope?.(payload.id))
  // A failover switch names no endpoint: it still has to drop every account-scoped
  // reading, and it must not clear the per-account usage readers, whose caches are
  // keyed by account id and stay valid for the accounts that did not change.
  const outcomes = await Promise.allSettled(tasks.map(task => Promise.resolve().then(task)))
  const shouldRefresh = refreshCatalog && endpoint !== 'logout'
  const catalogOutcomes = shouldRefresh
    ? await Promise.allSettled([Promise.resolve().then(() => modelCatalog?.initialize?.())])
    : []
  if ([...outcomes, ...catalogOutcomes].some(value => value.status === 'rejected')) {
    try { onCleanupFailure?.() } catch { /* diagnostics must not change the account result */ }
  }
  // The reload joins the transition but must not delay it: the switch has committed
  // and a slow catalogue read is exactly what a first request after it can wait on.
  if (shouldRefresh) void Promise.resolve().then(() => modelCatalog?.refresh?.({ signal: undefined })).catch(() => {})
```

</details>

**依据 2 · 源码核查**：[src/model-catalog.js:398-413](https://github.com/WSL043/dsh-codex-subscription/blob/c687b25f1cf254a6373955350df23fedd1d11039/src/model-catalog.js#L398-L413)

代次与取消旧任务。

<details>
<summary>查看原文（16行）</summary>

```text
  return Object.freeze({
    initialize, refresh,
    getModels: () => models ?? [], metadata: id => metadata.get(id),
    reviewModel: id => officialReviewModel(rawCatalog, id), revision: () => revision,
    capabilityGaps: () => [...metadata.values()].filter(model => model.unsupported && /^[a-z][a-z0-9._-]{0,79}$/u.test(model.id)).slice(0, 20).map(model => ({ model: model.id, ...structuredClone(model.unsupported) })),
    status: () => ({ source, refresh: refreshStatus }),
    flushCache: () => Promise.all([...writes].map(flight => flight.promise.catch(() => {}))),
    clear() {
      generation += 1; writeSequence += 1
      initializing?.controller.abort(cancelled()); refreshing?.controller.abort(cancelled())
      for (const flight of writes) flight.controller.abort(cancelled())
      initializing = refreshing = undefined
      stopRetry(); retries = 0; initialized = false
      models = rawCatalog = etag = accountId = undefined
      metadata = new Map(); source = 'unavailable'; refreshStatus = 'idle'
      revision += 1; notify()
```

</details>

#### 缺口

- 账号级凭据持久化与取消时序未运行
  **影响**：界面目录一致不能证明所有数据已换到新身份
  **进一步探讨**：用两个虚构账号和迟到目录对照望见的模型与状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 连接器与本地桥的权限边界在哪里？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

固定宿主把订阅传输和相关界面接起来。连接器出现有实际授权前置；对于进入用户审批的写请求，审批缺席或取消报错。客户端的模式可见性不能替代按功能、账号和宿主构成实测，尤其模型服务和额外连接器权限各自核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:1161-1167](https://github.com/WSL043/dsh-codex-subscription/blob/c687b25f1cf254a6373955350df23fedd1d11039/src/index.js#L1161-L1167)

偏好工具和传输入口。

```text
  ctx.effect(() => ctx.tools.register(createSubscriptionPreferencesTool(handler, () => ctx.get?.('approval'))),
    'codex-subscription: response preferences tool')

  ctx.inject(['connection'], connectionContext => connectionContext.effect(
    () => registerSubscriptionTransport(connectionContext.connection, handler),
    'codex-subscription: DSH-trusted account RPC',
  ))
```

**依据 2 · 源码核查**：[src/connectors.js:298-301](https://github.com/WSL043/dsh-codex-subscription/blob/c687b25f1cf254a6373955350df23fedd1d11039/src/connectors.js#L298-L301)

审批缺席及取消拒绝写入。

```text
        if (typeof approval?.request !== 'function') throw new Error('DSH approval is unavailable in this session. The connector did not write.')
        const account = await describeAccount(exec.signal)
        const outcome = await approval.request({ agent: exec.agent, toolName: tool.name, callId: exec.callId, reason: `ChatGPT connector account: ${account}\n${tool.connector}: ${clip(oneLine(tool.description), 160)} Arguments: ${clip(JSON.stringify(input), 400)}`, signal: exec.signal })
        if (outcome === 'cancelled') throw new Error('DSH cancelled the approval request. The connector did not write.')
```

#### 缺口

- 移动桥及连接器权限未运行
  **影响**：页面可见能力可能超出实际授权范围
  **进一步探讨**：只接离线替身核禁用、拒绝及模型只读请求

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样核一次低成本单路试用？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

先固定官方允许的一个模型和一个账号，验证目录与请求回执能否对应，比较原官方入口和 DSH。退出撤适配器并核可见选项，没有授权、费用或账号关联证据时回原入口。用两虚构账号测试切换后的旧目录迟到，以观察是否减少误归属。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:637-645](https://github.com/WSL043/dsh-codex-subscription/blob/c687b25f1cf254a6373955350df23fedd1d11039/src/index.js#L637-L645)

适配器挂卸和清目录。

```text
    const disposeAdapter = ctx.llm.registerAdapter([PROVIDER], readyAdapter)
    // Defer credential work until the synchronous apply() has installed resolveAuth.
    void Promise.resolve().then(() => modelCatalog.refresh({ signal: lifetime.signal }))
      .catch(error => { if (!lifetime.signal.aborted) ctx.logger?.debug?.('could not refresh Codex model catalog (%s)', error?.code ?? error?.name ?? 'unknown error') })
    return () => {
      lifetime.abort()
      disposeAdapter?.()
      modelCatalog.clear()
    }
```

**依据 2 · 源码核查**：[src/account-transition.js:60-70](https://github.com/WSL043/dsh-codex-subscription/blob/c687b25f1cf254a6373955350df23fedd1d11039/src/account-transition.js#L60-L70)

刷新不阻塞变更回执。

<details>
<summary>查看原文（11行）</summary>

```text
  const outcomes = await Promise.allSettled(tasks.map(task => Promise.resolve().then(task)))
  const shouldRefresh = refreshCatalog && endpoint !== 'logout'
  const catalogOutcomes = shouldRefresh
    ? await Promise.allSettled([Promise.resolve().then(() => modelCatalog?.initialize?.())])
    : []
  if ([...outcomes, ...catalogOutcomes].some(value => value.status === 'rejected')) {
    try { onCleanupFailure?.() } catch { /* diagnostics must not change the account result */ }
  }
  // The reload joins the transition but must not delay it: the switch has committed
  // and a slow catalogue read is exactly what a first request after it can wait on.
  if (shouldRefresh) void Promise.resolve().then(() => modelCatalog?.refresh?.({ signal: undefined })).catch(() => {})
```

</details>

#### 缺口

- 实际上游费用和账号归属未测
  **影响**：切换成功不表示模型费用即时完整
  **进一步探讨**：在离线记录核迟到目录，再由账号所有者核原服务账单

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
