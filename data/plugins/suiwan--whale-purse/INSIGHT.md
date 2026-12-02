# Whale Purse

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[2dd878c](https://github.com/Suiwan/whale-purse/tree/2dd878c5cf7874ba0566e9e38f28aedaf55ad195)

<!-- BEGIN META -->
[![GitHub ★ 30](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=30&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Suiwan/whale-purse)
<!-- END META -->

> **功能**：在 DSH Web 以可拖拽桌宠显示 DeepSeek 账户余额、会话用量估算和预算提示。

> **亮点**：把账户查询与宿主分支、模型和时段估算放进一个浮层，减少在工作时切换页面。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：会话金额依赖投影和费率，缺失模型时可用默认值，历史可能读不全。余额与会话金额适合分别核对。[Q02](#research-q02)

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
  - [Q01 · 余额和当前会话用量如何在 DSH 页面分别显示？](#detail-section-11)
  - [Q02 · 估算怎样处理模型、价格及分支历史，能用作账单吗？](#detail-section-12)
  - [Q03 · 凭据和历史信息分别留在哪里，停用后要检查什么？](#detail-section-13)
  - [Q04 · 谁值得试，怎样对照官方界面证伪预算便利？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：经常在本地 DSH 用 DeepSeek 的用户可以在工作时查看用量和余额状态。

供应商后台查余额和账单，宿主统计查 token，两处信息分别核对。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 余额查询 | 显示账户余额 | 需要授权服务端点 |
| 会话估算 | 计算模型和时段的量价 | 投影和费率存在误差 |
| 历史预算提示 | 展示最近会话负担 | 受持久服务覆盖限制 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 本地 DSH Web profile | 必需 | 宿主与浮层挂载 | 不能在页面显示 |
| 授权账户和可信端点 | 余额查询需要 | 读取余额 | 余额不可用 |
| 会话事件和费率 | 估算需要 | 计算会话费用 | 覆盖不足时退回人工查账 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 挂载 | 用户给测试 profile 配置手工插件行 | 页面显示控件 |
| 核对 | 比较同账户返回和会话用量 | 区分实际余额和估算 |
| 暂停 | 卸载或停用后查剩余设置 | 用账户页保留实际结算 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 本地 DSH 和网络 | 手工 profile 与账户绑定 | 耗时未知 |
| 持续 | 轮询、历史读取与价格抓取 | 核模型、费率和账单 | 负载未测 |
| 失败恢复 | 账户页仍可查询 | 停用并检查原始结算 | 恢复时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 工作中查看 | 浮层直接给出独立查询 | 节时 |
| 预算提示 | 以会话汇总阈值提示 | 账单准确性及是否减少超支 |

> **思考**：会话金额依赖投影和费率，缺失模型时可用默认值，历史可能读不全。余额与会话金额适合分别核对。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把账户查询与宿主分支、模型和时段估算放进一个浮层，减少在工作时切换页面。[Q01](#research-q01) [Q02](#research-q02)

活动和持久会话去重，按会话与事件尾部缓存。默认价格、显示与供应商实际收费分别检查。

<a id="detail-section-5"></a>

### 1.4 主要限制

会话金额依赖投影和费率，缺失模型时可用默认值，历史可能读不全。余额与会话金额适合分别核对。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用已获授权的测试账户对照供应商余额与 DSH 统计。遇到不一致先检查模型和费率，保留官方结算作为依据。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持手工挂载、余额查询和多种本地估算。浏览器、账户出口与真实账单未做验证。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、lib/index.js、lib/client.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码，仅核本地组件实际接线；未进行账户查询、宿主或浏览器试验。
- 下一步：使用虚构会话比较活动和持久日志、分支、不同模型和未知费率。

**分析版本**

- **仓库**：[Suiwan/whale-purse](https://github.com/Suiwan/whale-purse)
- **版本号**：1.0.0（[固定提交 2dd878c](https://github.com/Suiwan/whale-purse/tree/2dd878c5cf7874ba0566e9e38f28aedaf55ad195)）
- **版本日期**：2026-10-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

在预算提示同时展示模型归因、费率来源和覆盖范围，测试能否减少把估算当结算的错误。[Q04](#research-q04)

使用虚构会话比较活动和持久日志、分支、不同模型和未知费率。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 2 | 138 | — | — | 1891 |
| .js | source | 2 | 2402 | 2015 | 242 | — |
| .mjs | source | 3 | 231 | 181 | 25 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/Suiwan/whale-purse/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/Suiwan/whale-purse/issues?q=is%3Aissue+created%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z)

暂未获取：近30天关闭。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：频繁用 DeepSeek 的 DSH Web 用户能从浮层分辨余额与本会话估算吗，哪些限制会影响预算决定？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 余额和当前会话用量如何在 DSH 页面分别显示？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

频繁使用 DeepSeek 的开发者原本可分别查余额页面和宿主的会话统计。手工挂载同名 profile 后，宿主注册账户余额及按会话请求的估算路由，浏览器在 shell.overlay 里渲染浮层与双页。余额读取使用缓存窗口且合并并发查询，通过命中服务端数据才得到余额；完全关闭时返回 disabled 状态。会话成本则取具体会话并独立计算，不能拿其中之一确认另一个。增量是将两条读取路径放到操作中可见的位置。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:535-561](https://github.com/Suiwan/whale-purse/blob/2dd878c5cf7874ba0566e9e38f28aedaf55ad195/lib/index.js#L535-L561)

余额缓存、关闭和并发合并。

<details>
<summary>查看原文（27行）</summary>

```text
  /** RPC/HTTP：最近的余额视图；缓存窗口内直接返回，并发查询去重。 */
  async view() {
    if (!this.enabled) return { fetchedAt: Date.now(), available: false, balances: [], error: 'disabled' }
    const now = Date.now()
    if (this.cached !== undefined && now - this.cachedAt < this.refreshIntervalMs && this.refreshIntervalMs > 0) {
      return this.cached
    }
    if (this.inflight !== undefined) return this.inflight
    /** 缓存窗口从“发起请求”起算：否则客户端按 refreshIntervalSeconds 精确轮询时，响应耗时会让下一次轮询总是命中旧缓存，实际刷新周期翻倍。 */
    const startedAt = now
    this.inflight = this.query().then((view) => {
      this.cached = view
      this.cachedAt = startedAt
      return view
    }).finally(() => {
      this.inflight = undefined
    })
    return this.inflight
  }

  /** 强制刷新（绕过缓存窗口）。 */
  async refresh() {
    const view = await this.query()
    this.cached = view
    this.cachedAt = Date.now()
    return view
  }
```

</details>

**依据 2 · 源码核查**：[lib/index.js:1031-1045](https://github.com/Suiwan/whale-purse/blob/2dd878c5cf7874ba0566e9e38f28aedaf55ad195/lib/index.js#L1031-L1045)

启动及余额入口。

<details>
<summary>查看原文（15行）</summary>

```text
export function apply(ctx, config = {}) {
  const service = new BalanceService(ctx, config)
  /** 暴露给其它插件/诊断用。 */
  ctx.provide('whalePurse', service)

  const resolveSession = (id) => {
    const sessions = ctx.get('sessions')
    const session = sessions !== undefined && typeof sessions.get === 'function' ? sessions.get(id) : undefined
    if (session === undefined) return undefined
    return { session, cost: service.sessionCost(session) }
  }

  const routes = [
    getRoute('/api/whale-purse/balance', () => service.view()),
    getRoute('/api/whale-purse/balance/refresh', () => service.refresh()),
```

</details>

**依据 3 · 源码核查**：[lib/index.js:1070-1076](https://github.com/Suiwan/whale-purse/blob/2dd878c5cf7874ba0566e9e38f28aedaf55ad195/lib/index.js#L1070-L1076)

当前会话独立解析并返回估算。

```text
    getRequestRoute('/api/whale-purse/balance/cost', (req) => {
      const id = sessionParam(req)
      if (id === undefined) return { ok: false, error: 'missing-session' }
      const resolved = resolveSession(id)
      if (resolved === undefined) return { ok: false, error: 'unknown-session' }
      return { ok: true, ...resolved.cost }
    }),
```

**依据 4 · 源码核查**：[lib/client.js:1261-1279](https://github.com/Suiwan/whale-purse/blob/2dd878c5cf7874ba0566e9e38f28aedaf55ad195/lib/client.js#L1261-L1279)

浮层注册和新版插槽兼容分支。

<details>
<summary>查看原文（19行）</summary>

```text
    function apply(ctx) {
      installCss()
      ctx.effect(() => ctx.locale.register(NS, { zh, en }), 'whale-purse: dictionaries')
      ctx.inject(['slots', 'sessions'], (scope) => {
        scope.effect(() => {
          const register = () => scope.slots.register({
            name: 'shell.overlay',
            id: 'whale-purse',
            order: 130,
            locale: NS,
            inject: () => ({ sessions: scope.get('sessions') }),
          }, UsageMeter)
          // DSH 0.2+ 要求插槽先由父条目的 children 表声明，注册必须等声明就绪；
          // 抢在声明前直接 register 会抛 SlotOwnershipError，且该错误被宿主吞掉
          // （桌宠静默消失）。0.1.x 的 slots 服务没有 inject，保持直接注册。
          return typeof scope.slots.inject === 'function'
            ? scope.slots.inject('shell.overlay', register)
            : register()
        }, 'whale-purse: shell overlay registration')
```

</details>

#### 缺口

- 未验证浏览器实际浮层和主机版本
  **影响**：可见性及手工配置成功率未知
  **进一步探讨**：用一次性 profile 核对余额与当前会话是否分别刷新。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 估算怎样处理模型、价格及分支历史，能用作账单吗？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

已落盘的 assistant 用量按事件时间分档并归到模型。进行中增量来自实时投影减去已知总量，按当前档估计。分支继承的 seed 在事件扫描及投影分别扣除。自动识别无有效请求头时以 flash 兜底，明确非 DeepSeek 模型的在途部分不估算。费率刷新可用部分旧值或内置预设，历史汇总可能只覆盖 live 会话；支持持久服务时才尝试补查，而且会跳过读取失败的个别会话。切换模型、丢失请求头、费率缓存和覆盖缺失时均不能把预算提示当作精确结账。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:519-532](https://github.com/Suiwan/whale-purse/blob/2dd878c5cf7874ba0566e9e38f28aedaf55ad195/lib/index.js#L519-L532)

模型识别和 flash 兜底。

<details>
<summary>查看原文（14行）</summary>

```text
    if (this.model === 'pro' || this.model === 'flash') return this.model
    const events = session?.events
    if (Array.isArray(events)) {
      const boundary = seedStartSeq(session)
      for (let i = events.length - 1; i >= 0; i--) {
        const event = events[i]
        if (event?.type !== 'request/header') continue
        if (isSeedEvent(event, boundary)) continue
        const model = this.headerModelOf(event)
        if (model === 'other') return 'other'
        if (model !== undefined) return model
      }
    }
    return 'flash'
```

</details>

**依据 2 · 源码核查**：[lib/index.js:563-575](https://github.com/Suiwan/whale-purse/blob/2dd878c5cf7874ba0566e9e38f28aedaf55ad195/lib/index.js#L563-L575)

费率抓取不全或失败的预设。

<details>
<summary>查看原文（13行）</summary>

```text
  /** 重新抓取官方定价页；只覆盖抓取到的部分，缺失部分沿用上一快照/内置预设。 */
  async refreshPricing() {
    const snapshot = await fetchPricing()
    const previous = this.pricingSnapshot
    if (snapshot.current !== undefined || snapshot.peak !== undefined) {
      this.pricingSnapshot = {
        fetchedAt: snapshot.fetchedAt,
        current: snapshot.current ?? previous?.current ?? CURRENT_PRESETS,
        peak: snapshot.peak ?? previous?.peak ?? PEAK_PRESETS,
      }
    } else {
      this.pricingSnapshot = { fetchedAt: snapshot.fetchedAt, current: CURRENT_PRESETS, peak: PEAK_PRESETS, error: snapshot.error }
    }
```

</details>

**依据 3 · 源码核查**：[lib/index.js:615-632](https://github.com/Suiwan/whale-purse/blob/2dd878c5cf7874ba0566e9e38f28aedaf55ad195/lib/index.js#L615-L632)

落盘事件分档及 seed 排除。

<details>
<summary>查看原文（18行）</summary>

```text
      const band = this.pricesFor(currentModel, time > 0 ? time : Date.now()).band
      const buckets = tokenBucketsOf(usage)
      addTokenBuckets(fullTotals, buckets)
      // 分支会话里 seed 部分已经在父会话计过费，只累计 seed 之后的新增消息。
      if (isSeedEvent(event, boundary)) continue
      addTokenBuckets(totals, buckets)
      addTokenBuckets(byBand[band][currentModel], buckets)
    }
    const entry = {
      eventCount: events.length,
      lastEvent,
      boundary,
      pricingSnapshot: this.pricingSnapshot,
      totals,
      byBand,
      fullTotals,
      seedTotals: subtractTokenBuckets(fullTotals, totals),
    }
```

</details>

**依据 4 · 源码核查**：[lib/index.js:642-679](https://github.com/Suiwan/whale-purse/blob/2dd878c5cf7874ba0566e9e38f28aedaf55ad195/lib/index.js#L642-L679)

实时投影扣除和金额计算。

<details>
<summary>查看原文（38行）</summary>

```text
  sessionCost(session) {
    const finalized = this.finalizedUsage(session)
    const sessionModel = this.sessionModel(session)
    const registry = this.ctx.get('sessionProjections')
    let projected
    if (registry !== undefined && typeof registry.snapshot === 'function') {
      const value = registry.snapshot(session)?.values?.tokenUsage
      if (value !== null && typeof value === 'object') projected = projectionBucketsOf(value)
    }
    // 分支会话的 tokenUsage 投影也包含 seed 历史，这里把 seed 用量扣掉，
    // 让「本会话」只反映新建分支后实际新产生的 token/花费。
    if (projected !== undefined && finalized?.seedTotals !== undefined) {
      projected = subtractTokenBuckets(projected, finalized.seedTotals)
    }
    const totals = projected ?? finalized?.totals ?? emptyTokenBuckets()
    const live = projected !== undefined && finalized !== undefined
      ? subtractTokenBuckets(projected, finalized.totals)
      : projected ?? emptyTokenBuckets()
    // 会话当前模型非 DeepSeek：不估算花费。已落盘的 DeepSeek 用量（混合会话里
    // 切到其它模型之前的部分）仍按实际模型计价，进行中/投影部分不计。
    const nonDeepSeek = sessionModel === 'other'
    const currentPrices = nonDeepSeek ? undefined : this.pricesFor(sessionModel, Date.now())
    const breakdown = { input: 0, cacheRead: 0, cacheWrite: 0, output: 0 }
    if (finalized !== undefined) {
      for (const band of ['standard', 'off-peak', 'peak']) {
        for (const model of ['flash', 'pro']) {
          addBucketCost(breakdown, finalized.byBand[band][model], this.pricesForBand(model, band))
        }
      }
    }
    if (currentPrices !== undefined) addBucketCost(breakdown, live, currentPrices)
    const cost = breakdown.input + breakdown.cacheRead + breakdown.cacheWrite + breakdown.output
    return {
      uncachedInputTokens: totals.uncachedInputTokens,
      outputTokens: totals.outputTokens,
      cacheReadTokens: totals.cacheReadTokens,
      cacheWriteTokens: totals.cacheWriteTokens,
      cost,
```

</details>

**依据 5 · 源码核查**：[lib/index.js:816-846](https://github.com/Suiwan/whale-purse/blob/2dd878c5cf7874ba0566e9e38f28aedaf55ad195/lib/index.js#L816-L846)

持久事件尝试与失败跳过。

<details>
<summary>查看原文（31行）</summary>

```text
    let coverage = 'live'
    const persistence = this.ctx.get('sessionPersistence')
    if (persistence !== undefined && typeof persistence.readFrom === 'function') {
      try {
        const hasSnapshots = typeof persistence.listSnapshots === 'function'
        const hasList = typeof persistence.list === 'function'
        if (hasSnapshots || hasList) {
          coverage = 'live+persisted'
          const snapshots = hasSnapshots
            ? await persistence.listSnapshots()
            : (await persistence.list()).map((header) => ({ header }))
          for (const snapshot of snapshots) {
            const id = snapshot.header?.id
            if (id === undefined) continue
            const key = String(id)
            if (seen.has(key)) continue
            const cached = this.persistedEventCache.get(key)
            let events
            if (cached !== undefined && snapshot.revision !== undefined && cached.revision === snapshot.revision) {
              events = cached.events
            } else {
              try {
                const read = await persistence.readFrom(id, 0)
                events = Array.isArray(read?.events) ? read.events : []
                this.persistedEventCache.set(key, { revision: snapshot.revision, events })
              } catch {
                continue
              }
            }
            seen.add(key)
            foldEvents(events, seedStartSeq(snapshot?.header ?? snapshot) || seedStartSeq({ events }))
```

</details>

#### 缺口

- 没有与供应商结算明细做逐会话对账
  **影响**：预算提示可作为方向信息，不能用来记账
  **进一步探讨**：用公开可核费率与虚构事件核验分支、缺失头和混用模型后再与已授权账单对照。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 凭据和历史信息分别留在哪里，停用后要检查什么？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、效果与总成本

#### 完整回答

余额须经宿主凭据解析。查不到时路径继续到启动环境与进程环境，拿到非空值后以 Bearer 发往配置指定的服务端点。使用自定义 URL 时先确认收件端和账号，避免把一套账户的余额解释为别的环境。浏览器上的预算值来自本地估算；由宿主读取实时或持久会话统计，团队部署应检查路由出现在何处及访问范围。卸载会注销路由和服务，用户配置和浮层位置可能另存，宜回到人工账户管理核对。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:937-948](https://github.com/Suiwan/whale-purse/blob/2dd878c5cf7874ba0566e9e38f28aedaf55ad195/lib/index.js#L937-L948)

宿主分层凭据来源。

<details>
<summary>查看原文（12行）</summary>

```text
  async resolveApiKey() {
    const credentials = this.ctx.get('credentials')
    if (credentials !== undefined && typeof credentials.resolve === 'function') {
      const hit = await credentials.resolve(this.apiKeyEnv)
      if (hit !== undefined && typeof hit.value === 'string' && hit.value.length > 0) return hit.value
    }
    const launchEnvironment = this.ctx.get('launchEnvironment')
    const ambient = launchEnvironment?.get?.(String(this.apiKeyEnv))
    if (ambient !== undefined && typeof ambient.value === 'string' && ambient.value.length > 0) return ambient.value
    const env = process.env[this.apiKeyEnv]
    if (typeof env === 'string' && env.length > 0) return env
    return undefined
```

</details>

**依据 2 · 源码核查**：[lib/index.js:869-895](https://github.com/Suiwan/whale-purse/blob/2dd878c5cf7874ba0566e9e38f28aedaf55ad195/lib/index.js#L869-L895)

余额请求端点、授权和请求超时。

<details>
<summary>查看原文（27行）</summary>

```text
  /** 查询官方 Get User Balance。 */
  async query() {
    const fetchedAt = Date.now()
    try {
      const key = await this.resolveApiKey()
      if (key === undefined) {
        return {
          fetchedAt,
          available: false,
          balances: [],
          error: `no API key (store ${this.apiKeyEnv} via the credentials seam, or export it in the environment)`,
        }
      }
      const { origin, prefix } = parseBaseUrl(this.baseUrl)
      const url = `${origin}${prefix}/user/balance`
      const controller = new AbortController()
      const timer = setTimeout(() => controller.abort(), 15_000)
      let response
      try {
        response = await fetch(url, {
          method: 'GET',
          headers: { authorization: `Bearer ${key}`, accept: 'application/json' },
          signal: controller.signal,
        })
      } finally {
        clearTimeout(timer)
      }
```

</details>

**依据 3 · 源码核查**：[lib/index.js:1098-1115](https://github.com/Suiwan/whale-purse/blob/2dd878c5cf7874ba0566e9e38f28aedaf55ad195/lib/index.js#L1098-L1115)

注销路由与服务。

<details>
<summary>查看原文（18行）</summary>

```text
  ]

  const registerRoutes = () => {
    const disposers = routes.map((route) => ctx.webServer.register(route))
    return () => {
      for (const dispose of disposers) {
        try { dispose() } catch { /* 卸载时尽力而为 */ }
      }
    }
  }

  let disposeRoutes = registerRoutes()
  if (typeof ctx.effect === 'function') ctx.effect(() => disposeRoutes, 'whale-purse: routes')

  return () => {
    disposeRoutes()
    disposeRoutes = () => {}
    service.dispose()
```

</details>

**依据 4 · 作者声明**：[README.md:54-66](https://github.com/Suiwan/whale-purse/blob/2dd878c5cf7874ba0566e9e38f28aedaf55ad195/README.md#L54-L66)

作者的配置存储说明。

<details>
<summary>查看原文（13行）</summary>

```text
余额接口需要能解析到 `DEEPSEEK_API_KEY`（凭据缝 → 启动环境 → `process.env`，逐层回退）。

> 推荐在鲸鱼娘面板右上角点 **⚙ 设置** 修改 `model`、低余额阈值、今日预算；保存后写入 `~/.dsh/whale-purse.settings.json`，优先级高于下面 YAML 里的同名配置，无需重启。

## 配置

| 字段 | 默认 | 说明 |
| --- | --- | --- |
| `model` | `auto` | 计价模型：`auto`（按会话实际请求头识别；非 DeepSeek 模型不估算花费）/ `pro` / `flash` |
| `refreshIntervalSeconds` | `30` | 余额轮询间隔（秒） |
| `apiKeyEnv` | `DEEPSEEK_API_KEY` | API key 的环境变量名 |
| `baseUrl` | `https://api.deepseek.com` | 余额接口 base URL |
| `pricingRefreshHours` | `6` | 官方定价页抓取间隔（小时） |
```

</details>

#### 缺口

- 实际 HTTP 暴露、过滤及使用费用待验证
  **影响**：不宜依据浮层决定账户权限或财务动作
  **进一步探讨**：在单机 profile 检查服务所见、显示时延和停用前后状态。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 谁值得试，怎样对照官方界面证伪预算便利？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

已有本地 DSH Web 和可确认账户权限的用户可用非生产配置，先以供应商余额页面和宿主原生用量为基线。分别检查余额刷新、事件估算和同会话分支的重复量，并测手工检查时间。若缺模型或费率来源的状态经常被忽略，可以评估在阈值旁同时展示模型归因、价格来源和历史覆盖的做法。若异常时仍把粗估当结算，或查看耗时没有降低，停用浮层并改回供应商页面。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:642-679](https://github.com/Suiwan/whale-purse/blob/2dd878c5cf7874ba0566e9e38f28aedaf55ad195/lib/index.js#L642-L679)

估算聚合及可区分的计价输入。

<details>
<summary>查看原文（38行）</summary>

```text
  sessionCost(session) {
    const finalized = this.finalizedUsage(session)
    const sessionModel = this.sessionModel(session)
    const registry = this.ctx.get('sessionProjections')
    let projected
    if (registry !== undefined && typeof registry.snapshot === 'function') {
      const value = registry.snapshot(session)?.values?.tokenUsage
      if (value !== null && typeof value === 'object') projected = projectionBucketsOf(value)
    }
    // 分支会话的 tokenUsage 投影也包含 seed 历史，这里把 seed 用量扣掉，
    // 让「本会话」只反映新建分支后实际新产生的 token/花费。
    if (projected !== undefined && finalized?.seedTotals !== undefined) {
      projected = subtractTokenBuckets(projected, finalized.seedTotals)
    }
    const totals = projected ?? finalized?.totals ?? emptyTokenBuckets()
    const live = projected !== undefined && finalized !== undefined
      ? subtractTokenBuckets(projected, finalized.totals)
      : projected ?? emptyTokenBuckets()
    // 会话当前模型非 DeepSeek：不估算花费。已落盘的 DeepSeek 用量（混合会话里
    // 切到其它模型之前的部分）仍按实际模型计价，进行中/投影部分不计。
    const nonDeepSeek = sessionModel === 'other'
    const currentPrices = nonDeepSeek ? undefined : this.pricesFor(sessionModel, Date.now())
    const breakdown = { input: 0, cacheRead: 0, cacheWrite: 0, output: 0 }
    if (finalized !== undefined) {
      for (const band of ['standard', 'off-peak', 'peak']) {
        for (const model of ['flash', 'pro']) {
          addBucketCost(breakdown, finalized.byBand[band][model], this.pricesForBand(model, band))
        }
      }
    }
    if (currentPrices !== undefined) addBucketCost(breakdown, live, currentPrices)
    const cost = breakdown.input + breakdown.cacheRead + breakdown.cacheWrite + breakdown.output
    return {
      uncachedInputTokens: totals.uncachedInputTokens,
      outputTokens: totals.outputTokens,
      cacheReadTokens: totals.cacheReadTokens,
      cacheWriteTokens: totals.cacheWriteTokens,
      cost,
```

</details>

**依据 2 · 源码核查**：[lib/index.js:816-846](https://github.com/Suiwan/whale-purse/blob/2dd878c5cf7874ba0566e9e38f28aedaf55ad195/lib/index.js#L816-L846)

历史覆盖取决于主机与各条读回。

<details>
<summary>查看原文（31行）</summary>

```text
    let coverage = 'live'
    const persistence = this.ctx.get('sessionPersistence')
    if (persistence !== undefined && typeof persistence.readFrom === 'function') {
      try {
        const hasSnapshots = typeof persistence.listSnapshots === 'function'
        const hasList = typeof persistence.list === 'function'
        if (hasSnapshots || hasList) {
          coverage = 'live+persisted'
          const snapshots = hasSnapshots
            ? await persistence.listSnapshots()
            : (await persistence.list()).map((header) => ({ header }))
          for (const snapshot of snapshots) {
            const id = snapshot.header?.id
            if (id === undefined) continue
            const key = String(id)
            if (seen.has(key)) continue
            const cached = this.persistedEventCache.get(key)
            let events
            if (cached !== undefined && snapshot.revision !== undefined && cached.revision === snapshot.revision) {
              events = cached.events
            } else {
              try {
                const read = await persistence.readFrom(id, 0)
                events = Array.isArray(read?.events) ? read.events : []
                this.persistedEventCache.set(key, { revision: snapshot.revision, events })
              } catch {
                continue
              }
            }
            seen.add(key)
            foldEvents(events, seedStartSeq(snapshot?.header ?? snapshot) || seedStartSeq({ events }))
```

</details>

**依据 3 · 源码核查**：[lib/index.js:863-866](https://github.com/Suiwan/whale-purse/blob/2dd878c5cf7874ba0566e9e38f28aedaf55ad195/lib/index.js#L863-L866)

预算只是比较并输出状态。

```text
      budget: this.dailyBudget,
      budgetExceeded: this.dailyBudget !== undefined && todayCost > this.dailyBudget,
      items,
    }
```

#### 缺口

- 无同任务的对账、配置和阅读试验
  **影响**：只能做轻量观察
  **进一步探讨**：比较两套页面的账单偏差辨识率与核对时间。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
