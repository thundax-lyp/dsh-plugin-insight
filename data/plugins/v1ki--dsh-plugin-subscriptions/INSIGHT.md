# dsh-plugin-subscriptions

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[a48f740](https://github.com/V1ki/dsh-plugin-subscriptions/tree/a48f74076eac777257d861a042845e378029ff6a)

<!-- BEGIN META -->
[![GitHub ★ 657](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=657&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/V1ki/dsh-plugin-subscriptions) [![npm 30d 20,195](https://img.shields.io/static/v1?label=npm+30d&message=20%2C195&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-subscriptions) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-subscriptions)
<!-- END META -->

> **功能**：将多个已有订阅账号的模型接入 DSH，提供账号配置、可选模型池与本地用量看板。

> **亮点**：统一账号模型入口，按数据形态给文本和图像设置不同的回退边界，并建立本地用量观察。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

> **主要限制**：首个内容前何时回退不能说明请求未到提供方；用量看板不覆盖宿主之外的账户使用。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 什么场景值得接入统一订阅面板，账号与宿主如何联结？](#detail-section-11)
  - [Q02 · 文本与图像池采用什么不同的回退边界？](#detail-section-12)
  - [Q03 · 看板数据来自哪里，能否作为提供方账单？](#detail-section-13)
  - [Q04 · 先接入什么，失败后如何退出？](#detail-section-14)
  - [Q05 · 在入池前显式解释可能接收数据的账号能否减少误用？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：频繁在多个已有授权订阅间切换的 DSH 用户，可以统一选择账号模型并核查用量来源。[Q01](#research-q01)

分别使用官方应用或单账号直连，能更直接确认服务接收者。统一宿主入口适合有多账号且数据政策相同的任务。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 模型账号适配 | 在宿主统一使用已有订阅 | 依赖真实授权，部分服务需显式开启 |
| 文本与图像池 | 对有限失败切换候选 | 不确认前一账号是否接收数据 |
| 用量观察 | 汇总本地请求和时间窗口 | 账单和宿主外使用需另核对 |

#### 启动与依赖

| 依赖与条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| DSH llm | 必需 | 加载模型适配器 | 宿主不接入模型 |
| 账号授权及网络 | 必需 | 调用对应提供方 | 拒绝或等待登录 |
| sessionQuery 和 sessionPersistence | 补旧历史时需要 | 扫描过去会话记录 | 看板可能缺过去的用量 |
| Web 客户端服务 | 使用设置与看板时需要 | 装载界面 | 可退回限定宿主指令或原官方端 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 1 | 用户确认宿主和账号允许的使用范围 | 明确数据授权及模型可见 |
| 2 | 仅接一个账号验证模型和本地记录 | 错误时回官方应用核对 |
| 3 | 有一致数据边界时再考虑回退 | 无法明确接收方则不启池 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 取决于已有订阅和网络 | 设定账号与宿主 | 无成本估价 |
| 持续 | 配额与计算按提供方规则 | 维护登录、路由及数据范围 | 账单尚未独立试验 |
| 失败恢复 | 重试计费状态可能未知 | 从池回到直连并核对记录 | 各服务商差异未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 统一接入 | 适配器和设置页接线 | 日常维护耗时改善 |
| 有限回退 | 以内容和明确拒绝划界 | 对真实稳定性和账单的影响 |
| 本地用量 | 从快照和旧宿主会话合并 | 全渠道账单一致性 |

> **思考**：首个内容前何时回退不能说明请求未到提供方；用量看板不覆盖宿主之外的账户使用。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：统一账号模型入口，按数据形态给文本和图像设置不同的回退边界，并建立本地用量观察。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

图像与文本健康状态分离，流结果不会拼接失败成员后续内容。历史扫描待宿主能力齐备才触发，按窗口归并而保留账号缺口。

<a id="detail-section-5"></a>

### 1.4 主要限制

首个内容前何时回退不能说明请求未到提供方；用量看板不覆盖宿主之外的账户使用。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用单账号验证非敏感任务、模型和回执。数据与授权范围没有确认时留在直连，状态未知回到提供方界面核对。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码证明宿主接线、回退及用量汇总。未做真实账号、宿主和账单核对。

- 已检查：作者 README、包清单、源码路径 README.zh.md、package.json、cordis.patch.yml、tsdown.config.ts、src/index.ts、src/provider-settings.ts、src/client/index.ts、src/auth/store.ts、src/providers/pool.ts、src/providers/image-pool.ts、src/usage/usage-rpc.ts、src/usage/usage-dashboard.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：代表性源码检查。未访问真实账号、运行宿主、核对提供方条款或账单；95 个提交中的每个提供方协议适配未逐项验收。
- 下一步：对单账号、明确池拒绝、已有输出失败、早期数据缺口各建夹具，检查订阅页与官方账单的差异。

**分析版本**

- **仓库**：[V1ki/dsh-plugin-subscriptions](https://github.com/V1ki/dsh-plugin-subscriptions)
- **版本号**：0.9.16（[固定提交 a48f740](https://github.com/V1ki/dsh-plugin-subscriptions/tree/a48f74076eac777257d861a042845e378029ff6a)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

面向用户显示潜在数据接收对象与脱敏重试记录，可能降低误用，需对照用户理解与信息暴露。[Q05](#research-q05)

对单账号、明确池拒绝、已有输出失败、早期数据缺口各建夹具，检查订阅页与官方账单的差异。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 20 | 1907 | — | — | 33769 |
| .mjs | source | 2 | 466 | 404 | 61 | — |
| .ts | source | 88 | 28805 | 21179 | 6035 | — |
| .tsx | source | 23 | 6596 | 5648 | 622 | — |
| .tsx | test | 7 | 276 | 265 | 1 | — |
| .mjs | test | 8 | 1466 | 1422 | 37 | — |
| .ts | test | 81 | 21060 | 18513 | 1223 | — |
| .ts | example | 4 | 317 | 308 | 9 | — |

</details>

**活跃度**

[![Issue 未关闭 13](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=13&color=737b86&logo=github)](https://github.com/V1ki/dsh-plugin-subscriptions/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 27](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=27&color=737b86&logo=github)](https://github.com/V1ki/dsh-plugin-subscriptions/issues?q=is%3Aissue+created%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z) [![近30天关闭 27](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=27&color=737b86&logo=github)](https://github.com/V1ki/dsh-plugin-subscriptions/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z)



统计日期：2026-12-03。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：已有合规订阅账号的使用者可否在 DSH 里稳定管理模型、适度回退并对照用量，哪些转移与历史推断需要收紧？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 什么场景值得接入统一订阅面板，账号与宿主如何联结？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

已在 DSH 切换多个已有订阅的维护者可以通过同一选择器使用固定账号模型、查看用量，并区分手动入池与直连。注册把账号枚举、可见偏好、可选池和 enabled 函数交给同一个适配器，仍使用已有提供方凭据和账户能力。新版 Antigravity 默认关闭，显式改开关后需要路由重新发布；关停会取消正在等待的流程并使池失效。因此版本升级后不能假设原选项继续可选。与单一官方前端相比，统一查看与本地配置减少几套界面来回切换，服务渠道、授权条款和稳定性不因插件改变。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:10-12](https://github.com/V1ki/dsh-plugin-subscriptions/blob/a48f74076eac777257d861a042845e378029ff6a/cordis.patch.yml#L10-L12)

挂载服务端入口。

```text
- insert:
    - id: llm-subscriptions
      name: dsh-plugin-subscriptions
```

**依据 2 · 源码核查**：[src/index.ts:892-899](https://github.com/V1ki/dsh-plugin-subscriptions/blob/a48f74076eac777257d861a042845e378029ff6a/src/index.ts#L892-L899)

实际适配器接纳账号与偏好并向宿主注册。

```text
  const register = (provider: ProviderId, adapter: AccountAwareAdapter): AdapterRegistrationHandle => {
    const route = new AccountPreferencesAdapter({
      provider, adapter, settings: preferences, pool: () => poolAdapter, onRequestEnd,
      enabled: () => preferences.providerEnabled(provider),
      accounts: async () => (await accountTokens.get(provider)?.list() ?? []).map(({ key, session }) => ({ key, label: accountOf(provider, session) ?? key })),
    })
    memberAdapters.set(provider, route.poolMember())
    return ctx.llm.registerAdapter([provider], route)
```

**依据 3 · 源码核查**：[src/provider-settings.ts:233-236](https://github.com/V1ki/dsh-plugin-subscriptions/blob/a48f74076eac777257d861a042845e378029ff6a/src/provider-settings.ts#L233-L236)

Antigravity 显式 opt-in。

```text
  /** Antigravity is opt-in (disabled by default); every other provider stays enabled. */
  providerEnabled(provider: ProviderId): boolean {
    return provider !== 'antigravity' || this.current.providers.antigravity?.enabled === true
  }
```

**依据 4 · 源码核查**：[src/index.ts:1381-1399](https://github.com/V1ki/dsh-plugin-subscriptions/blob/a48f74076eac777257d861a042845e378029ff6a/src/index.ts#L1381-L1399)

关闭取消未完成登录及刷新池可见路由。

<details>
<summary>查看原文（19行）</summary>

```text
    displayName: provider => preferences.get(provider).displayName,
    visibleModels: provider => preferences.get(provider).visibleModels,
    enabled: provider => preferences.providerEnabled(provider),
    async setEnabled(provider, enabled) {
      if (provider !== 'antigravity') throw new BadRequest('Only Antigravity supports toggling enabled state')
      if (!adapters.has(provider)) throw new BadRequest(`provider ${provider} is not configured`)
      await preferences.setProviderEnabled(provider, enabled)
      if (!enabled) {
        flows.pending(provider)?.cancel()
      }
      poolAdapter?.invalidate()
      for (const [route, handle] of handles) handle.replace([route])
    },
    async get(provider, force) {
      await loadModelDefaults()
      const adapter = adapters.get(provider)
      if (!adapter) throw new BadRequest(`provider ${provider} is not configured`)
      if (!preferences.providerEnabled(provider)) {
        throw new BadRequest(`provider ${provider} is disabled; enable it manually in Settings > Subscriptions first`)
```

</details>

**依据 5 · 源码核查**：[src/client/index.ts:100-129](https://github.com/V1ki/dsh-plugin-subscriptions/blob/a48f74076eac777257d861a042845e378029ff6a/src/client/index.ts#L100-L129)

设置和订阅页面使用宿主连接及插槽。

<details>
<summary>查看原文（30行）</summary>

```text
  const connection = ctx.get('connection') as unknown as ConnectionHandle
  const t = ctx.locale.bind(NS) as SubscriptionsSectionInjected['t']
  const injected = (): SubscriptionsSectionInjected => ({ rpc: connection.rpc, t })
  ctx.slots.inject('settings.section', () => ctx.slots.register({
    name: 'settings.section',
    id: 'subscriptions',
    order: 90,
    // A thunk re-evaluated per read, so the nav label follows the active locale.
    label: () => t('nav'),
    inject: injected,
  }, SubscriptionsSection))
  // Wait for the optional host slot; older hosts keep their default icon.
  ctx.slots.inject('settings.section.icon', () => ctx.slots.register({
    name: 'settings.section.icon', id: 'subscriptions',
  }, SubscriptionNavIcon))

  // Register the unified Subscriptions sidebar panel + main page (Top Tabs: Usage & Settings).
  // Both calls stay dormant on older hosts that do not declare these slots.
  const pageInjected = (): SubscriptionsPageInjected => ({ rpc: connection.rpc, t })
  ctx.slots.inject('sidebar.panellist', () => ctx.slots.register({
    name: 'sidebar.panellist',
    id: SUBSCRIPTIONS_PANEL_ID,
    order: 20,
    label: () => t('nav'),
  }, SubscriptionNavIcon))
  ctx.slots.inject('main', () => ctx.slots.register({
    name: 'main',
    key: SUBSCRIPTIONS_PANEL_ID,
    inject: pageInjected,
  }, SubscriptionsPage))
```

</details>

#### 缺口

- 第三方账号管理负担尚未对照
  **影响**：不清楚使用率与节时
  **进一步探讨**：挑同一组合法账号的非敏感多模型任务对照宿主与原前端。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 文本与图像池采用什么不同的回退边界？

**研究主题**：缺陷与关键质疑、功能与机制、工程质量与复用

#### 完整回答

文本池允许在见到使用量元数据后、首个实际内容之前基于错误类别另选成员；模型一旦输出，后续失败原样返回并释放迭代器，避免拼接两个结果。首包前也可能有第三方已经收到请求或计量。图像将健康状态与文本分离，使用账号独立冷却及会话粘性；没有登录时提供登录提示，配置关闭池则只剩第一候选。在收到明确认证或配额等拒绝时可尝试另一个成员，但超时或不明确的服务端失败直接抛出，避免已产生图片和账单时重复提交。工具由 tools 服务可用后才注册。两条路径都不构成数据隔离或 exactly-once 保证，应限制候选在同一可接受数据边界内。

#### 证据与依据

**依据 1 · 源码核查**：[src/providers/pool.ts:270-319](https://github.com/V1ki/dsh-plugin-subscriptions/blob/a48f74076eac777257d861a042845e378029ff6a/src/providers/pool.ts#L270-L319)

文本首段前回退界限、用量元数据与分类。

<details>
<summary>查看原文（50行）</summary>

```text
      options.signal?.throwIfAborted()
      const adapter = this.options.adapters[member.provider]
      if (adapter === undefined) continue
      tried += 1
      const iterator = streamAccountWithReplay(
        adapter, { ...options, provider: member.provider }, member.account, member.model, this.options.onRequestEnd,
      )[Symbol.asyncIterator]()
      let first: IteratorResult<StreamChunk>
      const leadingUsage: StreamChunk[] = []
      try {
        first = await iterator.next()
        // Usage is metadata, not delivered model content. Empty completions
        // commonly send usage before their terminal failure.
        while (!first.done && first.value.type === 'usage') {
          leadingUsage.push(first.value)
          first = await iterator.next()
        }
        if (first.done === true) {
          throw new LlmError(`${memberLabel(member)} returned an empty stream`, EMPTY_RESPONSE_CODE)
        }
        if (first.value.type === 'finish' && first.value.reason.kind === 'error') {
          const failure = first.value.reason.failure
          throw llmErrorFromFailure(failure)
        }
      } catch (error: unknown) {
        try { await iterator.return?.() } catch { /* preserve the attempt failure */ }
        options.signal?.throwIfAborted()
        const classification = classifyPoolFailure(error, member.provider)
        if (classification.action === 'throw') throw error
        if ('cooldownMs' in classification) {
          this.options.health.markUnavailable(
            classification.scope === 'account'
              ? accountKey(member.provider, member.account)
              : memberKey(member.provider, member.account, member.model),
            classification.cooldownMs,
            classification.reason,
          )
          // Re-poll after quota failure, preserving known exhaustion on other
          // model lanes if that lookup fails. Usage-endpoint cooldowns remain.
          // Transient/auth failures say nothing about quota — keep the cache.
          if (classification.reason === QUOTA_EXCEEDED_CODE || classification.reason === 'RATE_LIMIT') {
            this.options.usage.expire(member.provider, member.account)
          }
        }
        this.options.onWarn(
          `pool "${options.model}": ${memberLabel(member)} failed before any output`
          + ` (${describeFailure(error)}); trying the next member`,
        )
        lastFailure = { member, error }
        if (error instanceof LlmError && error.code === EMPTY_RESPONSE_CODE) emptied.push(member)
```

</details>

**依据 2 · 源码核查**：[src/providers/pool.ts:322-346](https://github.com/V1ki/dsh-plugin-subscriptions/blob/a48f74076eac777257d861a042845e378029ff6a/src/providers/pool.ts#L322-L346)

首段后保留原流及清理。

<details>
<summary>查看原文（25行）</summary>

```text
      this.remember(options.model, options.sessionId, member)
      // Past the first content chunk there is no clean attempt boundary: whatever
      // the member does next (including failing) reaches the caller as-is.
      // The finally closes the member stream when the CALLER walks away
      // early (break / .return()) — manual iteration does not propagate
      // closure the way `yield*` would, and a half-consumed member stream
      // must not linger holding its connection.
      try {
        yield* leadingUsage
        yield first.value
        for (let next = await iterator.next(); next.done !== true; next = await iterator.next()) {
          yield next.value
        }
      } finally {
        try {
          await iterator.return?.()
        } catch {
          // Closing a half-consumed member stream must not mask the outcome.
        }
      }
      return
    }
    const retryNow = emptied.some(member =>
      this.options.health.isMemberAvailable(member.provider, member.account, member.model))
    throw this.exhausted(options.model, members, lastFailure, tried, retryNow)
```

</details>

**依据 3 · 源码核查**：[src/providers/image-pool.ts:34-63](https://github.com/V1ki/dsh-plugin-subscriptions/blob/a48f74076eac777257d861a042845e378029ff6a/src/providers/image-pool.ts#L34-L63)

图像候选、单账号模式与拒绝后同账号刷新。

<details>
<summary>查看原文（30行）</summary>

```text
  async request<S extends ImageSession>(request: ImageAccountRequest<S>): Promise<Response> {
    const { provider, tokens, signal, owner, send, rateLimitReset } = request
    signal.throwIfAborted()
    const accounts = await tokens.list()
    if (accounts.length === 0) {
      await tokens.session() // standard provider-specific login hint
      throw new LlmError('image_generate: no image account is logged in', 'MISSING_CREDENTIAL')
    }
    const pooling = this.options.enabled !== false
    const members = (pooling ? accounts : accounts.slice(0, 1)).map(entry => entry.key)
    const sticky = pooling && owner !== undefined ? this.sticky.get(owner)?.get(provider) : undefined
    const ordered = sticky !== undefined && members.includes(sticky)
      ? [sticky, ...members.filter(key => key !== sticky)] : members
    let lastError: unknown
    for (const account of ordered) {
      signal.throwIfAborted()
      const key = memberKey(provider, account, 'images')
      if (pooling && !this.health.isAvailable(key)) continue
      let failure: LlmError
      try {
        let session = await tokens.session(account)
        signal.throwIfAborted()
        let response = await send(session)
        // Only a definitive unauthorized rejection permits retrying this account.
        if (response.status === 401) {
          await response.body?.cancel()
          session = await tokens.session(account, true)
          signal.throwIfAborted()
          response = await send(session)
        }
```

</details>

**依据 4 · 源码核查**：[src/providers/image-pool.ts:65-94](https://github.com/V1ki/dsh-plugin-subscriptions/blob/a48f74076eac777257d861a042845e378029ff6a/src/providers/image-pool.ts#L65-L94)

图像只在明确可转移错误继续；失败后记录冷却。

<details>
<summary>查看原文（30行）</summary>

```text
        if (response.ok) {
          if (pooling && owner !== undefined) {
            let affinity = this.sticky.get(owner)
            if (affinity === undefined) { affinity = new Map(); this.sticky.set(owner, affinity) }
            affinity.set(provider, account)
          }
          return response
        }
        // Images can be produced despite timeouts/server failures. Switch only on
        // explicit auth/quota/entitlement rejection, never ambiguous transport/5xx.
        failure = await httpLlmError(response, 'image_generate', { rateLimitReset })
        if (![401, 402, 403, 404, 429].includes(response.status)) throw failure
      } catch (error) {
        signal.throwIfAborted()
        if (!(error instanceof LlmError) || ![ACCOUNT_SUSPENDED_CODE, 'AUTH', 'INVALID_CREDENTIAL', 'MISSING_CREDENTIAL', 'RATE_LIMIT', 'HTTP_402', 'HTTP_404'].includes(error.code)) throw error
        failure = error
      }
      if (!pooling) throw failure
      const delay = failure.failure.providerRetryAfterMs ?? (failure.code === 'RATE_LIMIT'
        ? DEFAULT_QUOTA_COOLDOWN_MS
        : [ACCOUNT_SUSPENDED_CODE, 'AUTH', 'INVALID_CREDENTIAL', 'MISSING_CREDENTIAL'].includes(failure.code) ? AUTH_COOLDOWN_MS : TRANSIENT_COOLDOWN_MS)
      this.health.markUnavailable(key, delay, failure.code)
      this.options.onWarn?.(`image pool ${provider}: account ${members.indexOf(account) + 1}/${members.length} rejected (${failure.code}); checking remaining accounts`)
      lastError = failure
    }
    if (lastError !== undefined) throw lastError
    const recovery = this.health.earliestRecovery(new Set(members.map(account => memberKey(provider, account, 'images'))))
    throw new LlmError(`image_generate: all ${provider} image accounts are cooling down`, 'RATE_LIMIT', {
      ...recovery === undefined ? {} : { providerRetryAfterMs: Math.max(0, recovery - Date.now()) },
    })
```

</details>

**依据 5 · 源码核查**：[src/index.ts:1565-1585](https://github.com/V1ki/dsh-plugin-subscriptions/blob/a48f74076eac777257d861a042845e378029ff6a/src/index.ts#L1565-L1585)

图像工具与宿主工具服务实际接线。

<details>
<summary>查看原文（21行）</summary>

```text
  ctx.inject(['tools'], (toolsCtx) => {
    const registeredNames = new Map<string, string>()
    if (grokTokens !== undefined) {
      for (const definition of [
        createXSearchTool({ tokens: grokTokens }),
        createVideoGenerateTool({ tokens: grokTokens }),
      ]) {
        const result = registerWithAlias(toolsCtx.tools, definition)
        if (result !== undefined) registeredNames.set(definition.name, result.name)
      }
    }
    if (codexTokens !== undefined || grokTokens !== undefined) {
      const result = registerWithAlias(toolsCtx.tools, createImageGenerateTool({
        imagePool,
        ...codexTokens === undefined ? {} : { codexTokens },
        ...grokTokens === undefined ? {} : { grokTokens },
        resolveAttachments,
        resolveLlm: () => ctx.get('llm'),
        providerEnabled: (provider, createdAt) => preferences.toolEnabled(provider, 'image_generate', createdAt),
      }))
      if (result !== undefined) registeredNames.set('image_generate', result.name)
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 看板数据来自哪里，能否作为提供方账单？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

用量看板从宿主本地 store 及 provider 快照聚合，并与登录账号列表对应。过去无插件追踪那一段依赖 sessionQuery 和 sessionPersistence 同时可用才扫持久历史；headless 缺其一可没有历史。滑动配额窗可重叠，所以聚合先按 series 合并并按日期／模型选 canonical 候选，不能把各窗直接相加。早期合计明确不能分到单账号。看板是插件观测，用于检查趋势和定位偏差。当前缺样本时不能等同提供方实时余额或收费金额。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:862-890](https://github.com/V1ki/dsh-plugin-subscriptions/blob/a48f74076eac777257d861a042845e378029ff6a/src/index.ts#L862-L890)

本地 store、先前用量和独立请求边界。

<details>
<summary>查看原文（29行）</summary>

```text
  // arrive before it has loaded are applied once it has. Dispose saves what
  // is pending.
  const usageStore = new WindowStore({ onWarn })
  ctx.effect(() => () => usageStore.dispose(), 'dsh-plugin-subscriptions: usage window store')
  // The provider total from before tracking: folded once from DSH's
  // session history, which only `sessionQuery` reads. The service is
  // optional (headless profiles have none), so the scan waits for it.
  // It also waits for `sessionPersistence`: without it `sessionQuery`
  // lists only the live sessions, and a scan then would store a total that
  // misses every stored session and is never recomputed.
  // Leaving either service aborts a running scan, which then writes nothing
  // and is retried at the next startup; dispose waits for a scan already
  // writing, within the shutdown bound.
  const preTracking = new PreTracking({
    onWarn,
    trackingStartedAt: async () => {
      await usageStore.ready
      return usageStore.trackingStartedAt
    },
  })
  ctx.inject(['sessionQuery', 'sessionPersistence'], queryCtx => {
    queryCtx.effect(
      () => preTracking.attach(queryCtx.get('sessionQuery') as HostSessionQuery),
      'dsh-plugin-subscriptions: earlier usage history scan',
    )
  })
  // Usage inspection does not fetch quota or make provider requests.
  const usageService = new UsageService({ store: usageStore, preTracking })
  ctx.effect(() => () => { usageService.dispose() }, 'dsh-plugin-subscriptions: usage service')
```

</details>

**依据 2 · 源码核查**：[src/usage/usage-rpc.ts:158-187](https://github.com/V1ki/dsh-plugin-subscriptions/blob/a48f74076eac777257d861a042845e378029ff6a/src/usage/usage-rpc.ts#L158-L187)

将 provider 快照和登录账号送进聚合器。

<details>
<summary>查看原文（30行）</summary>

```text
    async usageDashboard(payload) {
      if (service.snapshot === undefined) {
        throw new Error('usage dashboard requires UsageService.snapshot')
      }
      const snapshotFn = service.snapshot.bind(service)
      const providerInputs = await Promise.all(USAGE_TRACKED_PROVIDERS.map(async provider => {
        const [snap, loggedIn] = await Promise.all([
          snapshotFn(provider),
          loggedInAccounts(provider),
        ])
        return {
          provider,
          entries: snap.entries,
          loggedIn,
          observed: snap.observed,
          ...snap.clearedAt === undefined ? {} : { clearedAt: snap.clearedAt },
          preTracking: snap.total,
          errors: snap.errors,
          trackingStartedAt: snap.trackingStartedAt,
        }
      }))
      const trackingStartedAt = providerInputs.reduce(
        (min, item) => Math.min(min, item.trackingStartedAt),
        providerInputs[0]?.trackingStartedAt ?? now(),
      )
      return buildUsageDashboard({
        now: now(),
        trackingStartedAt,
        providers: providerInputs,
      }, payload)
```

</details>

**依据 3 · 源码核查**：[src/usage/usage-dashboard.ts:292-320](https://github.com/V1ki/dsh-plugin-subscriptions/blob/a48f74076eac777257d861a042845e378029ff6a/src/usage/usage-dashboard.ts#L292-L320)

合并 series 后按日、模型去重。

<details>
<summary>查看原文（29行）</summary>

```text
function deduplicateAccountDays(entries: readonly (WindowUsageEntry & { kind: ViewKind })[]): DaySums {
  interface SeriesBucket {
    kind: ViewKind
    scope?: string
    days: Map<string, ModelSums>
  }
  const bySeries = new Map<string, SeriesBucket>()
  for (const entry of entries) {
    if (entry.days === undefined) continue
    const key = `${entry.kind}\u0000${entry.scope ?? ''}`
    let bucket = bySeries.get(key)
    if (bucket === undefined) {
      bucket = { kind: entry.kind, ...entry.scope === undefined ? {} : { scope: entry.scope }, days: new Map() }
      bySeries.set(key, bucket)
    }
    for (const [day, models] of Object.entries(entry.days)) {
      const existing = bucket.days.get(day)
      bucket.days.set(day, existing === undefined ? combineModels({}, models) : combineModels(existing, models))
    }
  }

  // Collect best canonical candidate per (day, model) across overlapping series.
  const best = new Map<string, Map<string, SeriesCandidate>>()
  for (const series of bySeries.values()) {
    for (const [day, models] of series.days) {
      let dayMap = best.get(day)
      if (dayMap === undefined) {
        dayMap = new Map()
        best.set(day, dayMap)
```

</details>

**依据 4 · 源码核查**：[src/usage/usage-dashboard.ts:412-429](https://github.com/V1ki/dsh-plugin-subscriptions/blob/a48f74076eac777257d861a042845e378029ff6a/src/usage/usage-dashboard.ts#L412-L429)

早期历史保留无账号归属。

<details>
<summary>查看原文（18行）</summary>

```text
  interface ProcessedAccount {
    key: string
    label?: string
    loggedIn: boolean
    isDefault: boolean
    days: DaySums
    lifetimeTokens: number
  }

  interface ProcessedProvider {
    provider: TrackedProvider
    visibleEntries: (WindowUsageEntry & { kind: ViewKind })[]
    accounts: ProcessedAccount[]
    clearedAt?: number
    preTracking: PreTrackingStatus
    /** Daily sums from before tracking started; no account can be named for them. */
    preTrackingDays: DaySums
    observed: (account: string) => readonly ObservedWindow[]
```

</details>

#### 缺口

- 未与提供方核账且外部调用不在本地事件流
  **影响**：无法证明完整用量与金额一致
  **进一步探讨**：用已知请求量和提供方账单比对各数据来源。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 先接入什么，失败后如何退出？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

应先用一个用户允许数据进入的账号，池关闭，在当前 DSH 和对应提供方条件下验证模型选择及会话。宿主需要 llm，Web 详情另依赖 slots、locale 和连接模块；构建配置由 tsc 产服务端，浏览器侧打包保留宿主外部模块。使用期需要更新授权并核对策略开关，留意本机认证存储和看板历史。使用同一请求做身份状态或池诊断时，账号访问范围应明确，敏感任务先不引入多个候选。无法明确转移数据给哪些账号、观察到余额或错误状况不一致时先停池回直连。现金成本、管理员约束和真实单次执行时间未知。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:24-58](https://github.com/V1ki/dsh-plugin-subscriptions/blob/a48f74076eac777257d861a042845e378029ff6a/package.json#L24-L58)

导出与构建声明。

<details>
<summary>查看原文（35行）</summary>

```text
  "main": "lib/index.js",
  "types": "lib/index.d.ts",
  "exports": {
    ".": {
      "types": "./lib/index.d.ts",
      "default": "./lib/index.js"
    },
    "./client": {
      "types": "./lib/client/index.d.ts",
      "default": "./lib/client.js"
    },
    "./package.json": "./package.json"
  },
  "files": [
    "lib",
    "cordis.patch.yml"
  ],
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-ui-renderer",
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-locale"
      ]
    }
  },
  "scripts": {
    "build": "tsc && tsdown",
    "test": "tsc -p tsconfig.test.json && node --test \"lib-test/test/**/*.spec.js\"",
    "prepare": "tsdown -c tsdown.prepare.config.ts",
    "prepublishOnly": "pnpm build && pnpm test"
```

</details>

**依据 2 · 源码核查**：[tsdown.config.ts:41-58](https://github.com/V1ki/dsh-plugin-subscriptions/blob/a48f74076eac777257d861a042845e378029ff6a/tsdown.config.ts#L41-L58)

浏览器构建与宿主模块边界。

<details>
<summary>查看原文（18行）</summary>

```text
export default defineConfig({
  name: 'dsh-plugin-subscriptions/client',
  entry: { client: 'src/client/index.ts' },
  // Single lib/ artifact dir shared with the tsc-emitted node half;
  // entryFileNames pins the bundle at exactly lib/client.js.
  outDir: 'lib',
  format: 'cjs',
  platform: 'browser',
  // Types ship from tsc (lib/client/index.d.ts); dts here would wrap the
  // banner/footer into .d.cts and break parsing.
  dts: false,
  sourcemap: true,
  clean: false,
  external: [...CLIENT_EXTERNALS],
  // tsdown auto-externalizes package dependencies; anything NOT in the
  // loader module table must inline instead. A require() the table cannot
  // answer is a guaranteed runtime throw.
  noExternal: (id: string) => (CLIENT_EXTERNALS.includes(id) ? undefined : true),
```

</details>

**依据 3 · 源码核查**：[src/auth/store.ts:425-439](https://github.com/V1ki/dsh-plugin-subscriptions/blob/a48f74076eac777257d861a042845e378029ff6a/src/auth/store.ts#L425-L439)

本地凭据写入及权限。

<details>
<summary>查看原文（15行）</summary>

```text
}

/** Persist the whole store atomically with owner-only permissions. */
async function writeStore(store: SessionMap, path: string): Promise<void> {
  await mkdir(dirname(path), { recursive: true })
  const tmp = `${path}.tmp-${process.pid}-${Math.random().toString(36).slice(2)}`
  try {
    await writeFile(tmp, JSON.stringify(store, null, 2), { mode: 0o600 })
    // An existing destination keeps its old mode through rename on some
    // filesystems; enforce 0600 on the source before the swap.
    await chmod(tmp, 0o600)
    await rename(tmp, path)
  } catch (error) {
    await rm(tmp, { force: true })
    throw error
```

</details>

**依据 4 · 作者声明**：[README.zh.md:143-160](https://github.com/V1ki/dsh-plugin-subscriptions/blob/a48f74076eac777257d861a042845e378029ff6a/README.zh.md#L143-L160)

作者说明账号操作与池。

<details>
<summary>查看原文（18行）</summary>

```text
## 使用

1. 启动 `dsh web` 并打开终端输出的 URL。
2. 打开 **设置 → 订阅**，点击对应服务商的**连接**：
   - **Claude**：若曾登录过 Claude Code 会立即导入凭据；否则走浏览器 OAuth。
   - **Codex**、**Grok**、**Antigravity**：在打开的浏览器标签页授权（无浏览器环境可展开手动兜底，粘贴回调 URL 或授权码）。
   - **Copilot**：按提示在 `github.com/login/device` 输入设备码。
3. 在任意会话中打开模型选择器（`/model`）选用已连接订阅下的模型。未登录的服务商不会出现在选择器中，直接请求会清晰返回 `MISSING_CREDENTIAL`。

### 多账号与模型池

每个服务商均支持点击**添加账号**登录多个账号（Claude 区分**浏览器授权**与**导入 Claude Code**，使 OAuth 账号独立刷新而不会与 CLI Keychain 冲突）。账号按身份归档（邮箱 / 登录名，Codex 为 workspace+user）；★ 默认账号服务直连路由。

同一服务商登录**两个及以上账号**时，选择器自动展示各账号目录的去重并集：共有模型在账号间自动故障转移（按会话粘性保持 prompt 缓存），单账号独有模型直接路由到对应账号。所有调度策略均会跳过任一适用窗口已达 `≥100%` 的成员，除非该 Codex 账号仍报告有剩余已购 credits —— 依赖 credits 的 Codex 账号会排在所有仍有套餐额度的账号之后作为最后兜底。

在 **设置 → 订阅 → 对应服务商 → 管理** 中可编辑账号别名、自动 Pool 参与范围、模型白名单以及独立账号模型入口（固定绑定单账号，不做故障转移）。详见 [账号与模型管理](docs/account-management.zh.md) 与 [模型池与限流机制](docs/pool-and-rate-limits.zh.md)。

### 显示名、可见模型、推理档与速度
```

</details>

#### 缺口

- 服务条款和组织约束未逐一核验
  **影响**：采用取决于实际授权与部署
  **进一步探讨**：由账号拥有者核对允许的客户端、区域和数据接收范围。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 在入池前显式解释可能接收数据的账号能否减少误用？

**研究主题**：新假设与验证

#### 完整回答

可验证的改进是在开启池之前列出候选范围，事后只记脱敏标签、失败是否已输出和是否换账号。当前日志记录失败及尝试下一个成员，且用量快照本身不是用户授权证据。实验使用虚构请求，对照单账号、明确拒绝后的转移、已有输出失败和图像未知响应，比较用户能否准确预计接收者和重复提交行为。如果不改善判断，或日志带来新的账号暴露风险，应保持独立策略说明，停止附加日志。

#### 证据与依据

**依据 1 · 源码核查**：[src/providers/pool.ts:294-324](https://github.com/V1ki/dsh-plugin-subscriptions/blob/a48f74076eac777257d861a042845e378029ff6a/src/providers/pool.ts#L294-L324)

首段失败尝试记录与内容边界。

<details>
<summary>查看原文（31行）</summary>

```text
      } catch (error: unknown) {
        try { await iterator.return?.() } catch { /* preserve the attempt failure */ }
        options.signal?.throwIfAborted()
        const classification = classifyPoolFailure(error, member.provider)
        if (classification.action === 'throw') throw error
        if ('cooldownMs' in classification) {
          this.options.health.markUnavailable(
            classification.scope === 'account'
              ? accountKey(member.provider, member.account)
              : memberKey(member.provider, member.account, member.model),
            classification.cooldownMs,
            classification.reason,
          )
          // Re-poll after quota failure, preserving known exhaustion on other
          // model lanes if that lookup fails. Usage-endpoint cooldowns remain.
          // Transient/auth failures say nothing about quota — keep the cache.
          if (classification.reason === QUOTA_EXCEEDED_CODE || classification.reason === 'RATE_LIMIT') {
            this.options.usage.expire(member.provider, member.account)
          }
        }
        this.options.onWarn(
          `pool "${options.model}": ${memberLabel(member)} failed before any output`
          + ` (${describeFailure(error)}); trying the next member`,
        )
        lastFailure = { member, error }
        if (error instanceof LlmError && error.code === EMPTY_RESPONSE_CODE) emptied.push(member)
        continue
      }
      this.remember(options.model, options.sessionId, member)
      // Past the first content chunk there is no clean attempt boundary: whatever
      // the member does next (including failing) reaches the caller as-is.
```

</details>

**依据 2 · 源码核查**：[src/providers/image-pool.ts:73-88](https://github.com/V1ki/dsh-plugin-subscriptions/blob/a48f74076eac777257d861a042845e378029ff6a/src/providers/image-pool.ts#L73-L88)

图像未知响应与冷却日志不同。

<details>
<summary>查看原文（16行）</summary>

```text
        // Images can be produced despite timeouts/server failures. Switch only on
        // explicit auth/quota/entitlement rejection, never ambiguous transport/5xx.
        failure = await httpLlmError(response, 'image_generate', { rateLimitReset })
        if (![401, 402, 403, 404, 429].includes(response.status)) throw failure
      } catch (error) {
        signal.throwIfAborted()
        if (!(error instanceof LlmError) || ![ACCOUNT_SUSPENDED_CODE, 'AUTH', 'INVALID_CREDENTIAL', 'MISSING_CREDENTIAL', 'RATE_LIMIT', 'HTTP_402', 'HTTP_404'].includes(error.code)) throw error
        failure = error
      }
      if (!pooling) throw failure
      const delay = failure.failure.providerRetryAfterMs ?? (failure.code === 'RATE_LIMIT'
        ? DEFAULT_QUOTA_COOLDOWN_MS
        : [ACCOUNT_SUSPENDED_CODE, 'AUTH', 'INVALID_CREDENTIAL', 'MISSING_CREDENTIAL'].includes(failure.code) ? AUTH_COOLDOWN_MS : TRANSIENT_COOLDOWN_MS)
      this.health.markUnavailable(key, delay, failure.code)
      this.options.onWarn?.(`image pool ${provider}: account ${members.indexOf(account) + 1}/${members.length} rejected (${failure.code}); checking remaining accounts`)
      lastError = failure
```

</details>

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
