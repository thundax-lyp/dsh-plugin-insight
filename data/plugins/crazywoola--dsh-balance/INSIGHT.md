# DSH Balance

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[1af5450](https://github.com/crazywoola/dsh-balance/tree/1af5450e06f068492439b1cf4e60c9417caa6f16)

<!-- BEGIN META -->
[![GitHub ★ 29](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=29&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/crazywoola/dsh-balance) [![npm 30d 2,731](https://img.shields.io/static/v1?label=npm+30d&message=2%2C731&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@pinkbanana/dsh-balance) [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@pinkbanana/dsh-balance)
<!-- END META -->

> **功能**：在 DeepSeek Harness 查询多供应方账户余额和模型，并按会话汇总本地用量及参考费用。

> **亮点**：将认证的账户信息和本地会话摘要放进可回查界面，保留来源、币种和未计价原因，见 [Q01](#research-q01)、[Q02](#research-q02)。

> **主要限制**：缓存、历史读取和费率覆盖影响金额。按近期分桶样本模拟的下轮费用有额外假设，见 [Q02](#research-q02)、[Q03](#research-q03)。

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
  - [Q01 · 余额和会话用量各从哪里来？](#detail-section-11)
  - [Q02 · 历史每项费用何时可估，缺信息怎样显示？](#detail-section-12)
  - [Q03 · 下一轮估算和压缩比较由什么驱动？](#detail-section-13)
  - [Q04 · 怎样试用而不让仪表盘代替对账？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：面向频繁多模型调用的 DSH 用户，查看余额与每个会话的参考用量。

供应商后台能对账，但用户要从不同服务选择模型并和本地会话手工关联。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 账户余额 | 查看支持供应方的余额 | 需要适用凭据及实时来源 | 
 | 本地用量 | 对比模型、会话和日期 | 依赖已记录事件和匹配价格 | 
 | 下轮费用估算 | 比较候选时段或使用模式 | 依赖样本，不修改模型状态 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | DSH Web、凭据与会话持久化 | 是 | 注册路由和读取宿主记录 | 无面板、余额或正确用量 | 
 | 供应方余额权限 | 余额需要 | 获取实时账户信息 | 返回不支持或无凭据 | 
 | 已确认价格和 usage | 估价需要 | 计算交易参考值 | 保留未计价 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 配置 | 验明宿主与试用账户 | 余额可对照官方 | 
 | 查记录 | 找一个会话中的请求 | provider、model、时间和费用来源一致 | 
 | 比较 | 模拟下轮并核对实际 | 误差或访问范围不受控就停止 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 现有账户与宿主 | 配置权限、费率及汇率 | 准备时间未知 | 
 | 持续 | 余额请求、历史读取与缓存 | 对账和处理旧记录 | 频率及 API 成本未知 | 
 | 失败 | 可能保留不完整用量 | 核对原因和恢复范围 | 宿主或上游可用性未知 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 余额展示 | 缓存与 live 来源可见 | 是否和供应商此刻一致 | 
 | 请求归因 | 固定事件及价格规则 | 折扣、税费和账单误差 | 
 | 下轮估算 | 有历史形状和情景模型 | 实际现金与质量影响 |

> **思考**：缓存、历史读取和费率覆盖影响金额。按近期分桶样本模拟的下轮费用有额外假设，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将认证的账户信息和本地会话摘要放进可回查界面，保留来源、币种和未计价原因，见 [Q01](#research-q01)、[Q02](#research-q02)。

保留无法计价的原因及缓存来源，使界面能够表达缺测。估算值与供应商实际结算采用独立路径。

<a id="detail-section-5"></a>

### 1.4 主要限制

缓存、历史读取和费率覆盖影响金额。按近期分桶样本模拟的下轮费用有额外假设，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

先在本机用一个可核对会话比较本地用量明细与供应商后台。提供方、币种或费率不能解释时回到官方账单，见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持余额、用量、时点价格及条件估算。上游可用性、账户账单和实际误差未验证。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、src/advice.ts、src/billing.ts、src/client/index.tsx、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只读固定宿主支路、余额、用量和估算，没有查询真实账户或调用付费服务。
- 下一步：用一条有真实回执的已授权请求核对缓存、会话元数据、费率和用量边界。

**分析版本**

- **仓库**：[crazywoola/dsh-balance](https://github.com/crazywoola/dsh-balance)
- **版本号**：0.17.0（[固定提交 1af5450](https://github.com/crazywoola/dsh-balance/tree/1af5450e06f068492439b1cf4e60c9417caa6f16)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

把未计价原因和费率生效信息加入可追溯核对流程，验证可否减少把参考金额错当结算金额，见 [Q04](#research-q04)。

用一条有真实回执的已授权请求核对缓存、会话元数据、费率和用量边界。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 6 | 756 | — | — | 13968 |
| .js | source | 1 | 26 | 21 | 5 | — |
| .mjs | source | 2 | 77 | 66 | 1 | — |
| .jsx | source | 1 | 138 | 137 | 0 | — |
| .ts | source | 18 | 4112 | 3635 | 209 | — |
| .tsx | source | 11 | 1803 | 1651 | 34 | — |
| .ts | test | 18 | 3353 | 3036 | 83 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/crazywoola/dsh-balance/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/crazywoola/dsh-balance/issues?q=is%3Aissue+created%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/crazywoola/dsh-balance/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：怎样用本地会话记录看参考费用，并与账户余额、官方账单和下一轮估算保持一致口径？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 余额和会话用量各从哪里来？

**研究主题**：场景与需求、贡献与相对优势、功能与机制、依赖、兼容与流程

#### 完整回答

经常在同一 DSH 宿主跨多个模型的人，可从设置、侧栏和会话页面看当前供应方的账户余额及历史用量。余额处理先确认提供方有支持的 API，按提供方使用有效缓存或从宿主凭据解析后向上游查询，成功响应附查询时刻和来源。Tokener 这类未支持接口的供应方返回明确提示。账户余额是上游回执，历史用量则来自本机的会话持久化记录。这比每次打开多个供应商后台多了同一模型会话的归因，但账单仍要向供应方核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.tsx:136-174](https://github.com/crazywoola/dsh-balance/blob/1af5450e06f068492439b1cf4e60c9417caa6f16/src/client/index.tsx#L136-L174)

绑定实际的设置、侧栏和会话导航。

<details>
<summary>查看原文（39行）</summary>

```text
  ctx.slots.inject('main', () => ctx.slots.register({
    name: 'main',
    key: 'dsh-usage',
    locale: LOCALE_NS,
    inject: (): UsageTabInjected => ({ loadUsage, loadAdvice }),
  }, UsagePage))

  ctx.slots.inject('sidebar.panellist', () => ctx.slots.register({
    name: 'sidebar.panellist',
    id: 'dsh-usage',
    order: 10,
    label: () => t('nav.usage'),
    locale: LOCALE_NS,
  }, UsagePanelIcon))

  ctx.slots.inject('settings.section', () => ctx.slots.register({
    name: 'settings.section',
    id: 'deepseek-balance',
    order: 21,
    label: () => t('nav.balance'),
    locale: LOCALE_NS,
    inject: (): DeepSeekPanelInjected => ({ loadBalance, loadModels, loadUsage }),
  }, DeepSeekPanel))

  ctx.slots.inject('conversation.view', () => ctx.slots.register({
    name: 'conversation.view',
    id: 'deepseek-billing',
    order: 30,
    label: () => t('billing.tab'),
    locale: LOCALE_NS,
    inject: (): UsageTabInjected => ({ loadUsage, loadAdvice }),
  }, BillingView))

  ctx.slots.inject('conversation.composer.dock', () => ctx.slots.register({
    name: 'conversation.composer.dock',
    id: 'deepseek-balance',
    order: 10,
    locale: LOCALE_NS,
    inject: (sessionId): BalanceDockInjected => ({ loadBalance, loadAdvice, selection: ctx.modelDirectories.directoryFor(sessionId) }),
```

</details>

**依据 2 · 源码核查**：[src/index.ts:279-331](https://github.com/crazywoola/dsh-balance/blob/1af5450e06f068492439b1cf4e60c9417caa6f16/src/index.ts#L279-L331)

余额权限、供应方、缓存、凭据及响应。

<details>
<summary>查看原文（53行）</summary>

```text
    if (req.method !== 'GET') {
      res.setHeader('allow', 'GET')
      sendJson(res, 405, { ok: false, code: 'METHOD_NOT_ALLOWED', message: '仅支持 GET 请求' })
      return
    }
    if (!config.allowRemote && !isLoopbackRequest(req)) {
      sendJson(res, 403, { ok: false, code: 'FORBIDDEN', message: '余额查询仅允许从本机访问' })
      return
    }

    const requestUrl = new URL(req.url ?? BALANCE_ROUTE, 'http://localhost')
    const provider = findBalanceProvider(requestUrl.searchParams.get('provider') ?? 'deepseek')
    if (provider === undefined) {
      sendJson(res, 400, { ok: false, code: 'UNSUPPORTED_PROVIDER', message: '不支持此提供方的余额查询' })
      return
    }
    if (!provider.supportsBalance) {
      sendJson(res, 400, { ok: false, code: 'BALANCE_NOT_SUPPORTED', message: '此提供方尚未公开余额查询 API，请在官方控制台查看余额' })
      return
    }
    const settings = providerConfigs.get(provider.id)!
    const forceRefresh = requestUrl.searchParams.get('refresh') === '1'
    const cached = balanceCache.get(provider.id)
    if (!forceRefresh && cached !== undefined && cached.expiresAt > Date.now()) {
      sendJson(res, 200, decorateBalance(config, { ...cached.value, source: 'cache' }, balanceHistory.get(provider.id) ?? []))
      return
    }

    try {
      const credential = await ctx.credentials.resolve(credentialRef(settings.apiKeyRef))
      if (credential === undefined) {
        sendJson(res, 401, {
          ok: false,
          code: 'MISSING_API_KEY',
          message: `未配置 ${settings.apiKeyRef}，请配置 ${provider.name} 余额查询凭据`,
        })
        return
      }
      const result = await queryProviderBalance(provider.id, {
        apiKey: credential.value,
        baseUrl: settings.baseUrl,
        timeoutMs: config.timeoutMs,
      })
      const value: BalanceSuccess = {
        ok: true,
        ...result,
        provider: provider.id,
        fetchedAt: new Date().toISOString(),
        source: 'live',
      }
      balanceCache.set(provider.id, { expiresAt: Date.now() + config.cacheMs, value })
      const history = recordBalanceHistory(balanceHistory, provider.id, value)
      sendJson(res, 200, decorateBalance(config, value, history))
```

</details>

**依据 3 · 源码核查**：[src/index.ts:420-437](https://github.com/crazywoola/dsh-balance/blob/1af5450e06f068492439b1cf4e60c9417caa6f16/src/index.ts#L420-L437)

用量从会话列表和修订缓存取得。

<details>
<summary>查看原文（18行）</summary>

```text
      const allSnapshots = await ctx.sessionPersistence.list()
      usageReader.prune(allSnapshots)
      const snapshots = query.scope === 'session'
        ? allSnapshots.filter(snapshot => String(snapshot.header.id) === query.sessionId)
        : allSnapshots
      if (query.scope === 'session' && snapshots.length === 0) {
        sendJson(res, 404, usageFailure('SESSION_NOT_FOUND', '找不到指定会话'))
        return
      }

      const revisionKey = snapshots
        .map(snapshot => `${String(snapshot.header.id)}:${JSON.stringify(snapshot.revision)}`)
        .sort()
        .join('|')
      const cacheQuery = { ...query, refresh: false }
      const cacheKey = JSON.stringify({ revisionKey, ...cacheQuery, usdToCny: normalizeUsdToCny(config.usdToCny) })
      if (!query.refresh && cachedUsage !== undefined && cachedUsage.key === cacheKey && cachedUsage.expiresAt > Date.now()) {
        sendJson(res, 200, { ...cachedUsage.value, source: 'cache' })
```

</details>

#### 缺口

- 不同提供方账户和真实价格未验证
  **影响**：不把项目数据显示为正式账单
  **进一步探讨**：用一个批准的测试账户，核对来源和查询时间

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 历史每项费用何时可估，缺信息怎样显示？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

结算事件优先用已完成消息的供应方／模型来源，若缺少才回退请求元数据，尽量避免换模型时误归旧请求。直接 usage 优先，其后读末尾流 usage，必要时沿用同一步上次样本。若缺 usage、元数据、价格或有不可计的缓存维度则保留未计价原因；计算出零时才标为免费。总览遇到部分历史会话不可读可以继续，指定会话读取失败则报错；统计覆盖要查看读到的范围。源码显示支持区分币种和配置汇率，实际账单可能有折扣、税费或生效价不一致。

#### 证据与依据

**依据 1 · 源码核查**：[src/billing.ts:607-643](https://github.com/crazywoola/dsh-balance/blob/1af5450e06f068492439b1cf4e60c9417caa6f16/src/billing.ts#L607-L643)

模型来源、用量优先级和未计价条件。

<details>
<summary>查看原文（37行）</summary>

```text
    // The completed message records the actual call, even if selection changed in flight.
    const metadata = messageMetadata(event) ?? request?.metadata ?? latestRequest
    const provider = metadata === undefined ? null : (findBalanceProvider(metadata.provider)?.id ?? metadata.provider)
    const model = metadata?.model ?? null
    const time = request?.time ?? event.time

    // Match Harness: direct usage takes precedence; otherwise the last stream sample wins.
    const sample = event.data.stream?.slice().reverse().find(item => item.type === 'chunk' && item.chunk.type === 'usage')
    const streamUsage = sample?.type === 'chunk' && sample.chunk.type === 'usage' ? sample.chunk.usage : undefined
    const key = stepKey(event.data.turn, event.data.step)
    const previousUsage = replacement?.key === key ? records[replacement.index]?.usage : undefined
    const usage = readUsage(event.type === 'assistant/message' ? event.data.usage ?? streamUsage : streamUsage) ?? previousUsage
    const inputTokens = usage?.inputTokens ?? 0
    const outputTokens = usage?.outputTokens ?? 0
    const cacheReadTokens = usage?.cacheReadTokens ?? 0
    const cacheWriteTokens = usage?.cacheWriteTokens ?? 0
    let costUsd: number | null = null
    let costCny: number | undefined
    let pricingVersion: string | undefined
    let billingStatus: BillingStatus = 'unpriced'
    let unknownReason: BillingUnknownReason | undefined
    if (usage === undefined) unknownReason = 'missing-usage'
    else if (provider === null || model === null) unknownReason = 'missing-request-metadata'
    else {
      const price = resolveBillingPrice(provider, model, time, options.pricingOverrides ?? [])
      if (price === undefined) unknownReason = findBalanceProvider(provider) !== undefined ? 'unknown-model' : 'unknown-provider'
      else if (provider === 'tokener' && usage.cacheWriteTokens > 0) unknownReason = 'unknown-cache-write-price'
      else if (provider === 'tokener' && price.currency !== 'CNY' && price.unpublishedCacheRead && usage.cacheReadTokens > 0) {
        unknownReason = 'unknown-cache-read-price'
      }
      else {
        const cost = calculateRequestCost(usage, price, time)
        if (price.currency === 'CNY') costCny = cost
        else costUsd = cost
        pricingVersion = price.pricingVersion
        billingStatus = cost === 0 ? 'free' : 'priced'
      }
```

</details>

**依据 2 · 源码核查**：[src/billing.ts:646-666](https://github.com/crazywoola/dsh-balance/blob/1af5450e06f068492439b1cf4e60c9417caa6f16/src/billing.ts#L646-L666)

保留原字段、缺口与重试边界的记录。

<details>
<summary>查看原文（21行）</summary>

```text
    const record: UsageRequestRecord = {
      sessionId,
      seq: event.seq,
      turn: event.data.turn,
      step: event.data.step,
      time: new Date(time).toISOString(),
      provider,
      model,
      ...(usage === undefined ? {} : { usage }),
      inputTokens,
      outputTokens,
      cacheReadTokens,
      cacheWriteTokens,
      costUsd,
      billingStatus,
      ...(costCny === undefined ? {} : { costCny }),
      ...(pricingVersion === undefined ? {} : { pricingVersion }),
      ...(unknownReason === undefined ? {} : { unknownReason }),
    }
    // Multiple settlements of one attempt replace its previous sample. A retry
    // boundary clears this slot so a distinct model call is counted separately.
```

</details>

**依据 3 · 源码核查**：[src/index.ts:420-449](https://github.com/crazywoola/dsh-balance/blob/1af5450e06f068492439b1cf4e60c9417caa6f16/src/index.ts#L420-L449)

按会话、修订缓存与读取失败分流。

<details>
<summary>查看原文（30行）</summary>

```text
      const allSnapshots = await ctx.sessionPersistence.list()
      usageReader.prune(allSnapshots)
      const snapshots = query.scope === 'session'
        ? allSnapshots.filter(snapshot => String(snapshot.header.id) === query.sessionId)
        : allSnapshots
      if (query.scope === 'session' && snapshots.length === 0) {
        sendJson(res, 404, usageFailure('SESSION_NOT_FOUND', '找不到指定会话'))
        return
      }

      const revisionKey = snapshots
        .map(snapshot => `${String(snapshot.header.id)}:${JSON.stringify(snapshot.revision)}`)
        .sort()
        .join('|')
      const cacheQuery = { ...query, refresh: false }
      const cacheKey = JSON.stringify({ revisionKey, ...cacheQuery, usdToCny: normalizeUsdToCny(config.usdToCny) })
      if (!query.refresh && cachedUsage !== undefined && cachedUsage.key === cacheKey && cachedUsage.expiresAt > Date.now()) {
        sendJson(res, 200, { ...cachedUsage.value, source: 'cache' })
        return
      }

      const sessionReads = await mapWithConcurrency(snapshots, 4, async (snapshot) => {
        try {
          return await usageReader.read(snapshot, query.refresh, pricingOverrides)
        } catch {
          if (query.scope === 'session') throw new Error('Selected session usage could not be read')
          // One unsupported historical log must not hide the other sessions.
          // Do not expose raw storage errors, which may include message content.
          ctx.logger.warn(`Usage statistics excluded unreadable session ${String(snapshot.header.id)}`)
          return undefined
```

</details>

**依据 4 · 源码核查**：[src/billing.ts:434-443](https://github.com/crazywoola/dsh-balance/blob/1af5450e06f068492439b1cf4e60c9417caa6f16/src/billing.ts#L434-L443)

美元、原生人民币与指定汇率区分。

<details>
<summary>查看原文（10行）</summary>

```text
function toTotals(value: MutableTotals, usdToCny: number | null): UsageTotals {
  const costUsd = roundMoney(value.costUsd)
  const nativeCostCny = roundMoney(value.nativeCostCny)
  return {
    ...value,
    costUsd,
    nativeCostCny,
    costCny: usdToCny === null && value.cnyPricedRequests === 0 ? null : roundMoney(nativeCostCny + costUsd * (usdToCny ?? 0)),
    hasCompleteCnyTotal: usdToCny !== null || costUsd === 0,
  }
```

</details>

#### 缺口

- 无真实账单逐项交叉验证
  **影响**：不能用已解析笔数视为全部消费
  **进一步探讨**：先用一条可核实记录比较 provider、时刻、usage、是否计价及币种

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 下一轮估算和压缩比较由什么驱动？

**研究主题**：功能与机制、工程质量与复用、效果与总成本、缺陷与关键质疑

#### 完整回答

宿主读取一个指定会话，用近期已计费样本各 token 类别的中位数组合构造估算，不要求某一真实请求已经正好长这样。比较同模型当前、下一时段、清空缓存的会话和压缩，压缩包含一次摘要及压缩后首轮。替代候选由历史曾出现的模型、显式比较目标，以及当前配置和历史供应方的内置模型表共同生成，再过滤不可估价或重复项。候选可计价不代表当前账号能连上。该接口读本地评估及宿主配置，不执行换模型或摘要，所以显示的便宜选项并不代表任务质量或账单确定改善。比较前还需确认当前日期时区、配置费率、上下文规模及缓存命中假设。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:548-560](https://github.com/crazywoola/dsh-balance/blob/1af5450e06f068492439b1cf4e60c9417caa6f16/src/index.ts#L548-L560)

实际估算传入本地会话记录和配置。

<details>
<summary>查看原文（13行）</summary>

```text
      const source = await usageReader.read(snapshot, parsedQuery.refresh, pricingOverrides)
      const usdToCny = normalizeUsdToCny(config.usdToCny)
      const value: AdviceSuccess = buildAdvice({
        sessionId: parsedQuery.sessionId,
        records: source.records,
        ...(parsedQuery.current === undefined ? {} : { current: parsedQuery.current }),
        ...(parsedQuery.compare.length > 0 ? { compare: parsedQuery.compare } : {}),
        configuredProviders: await listConfiguredProviders(),
        pricingOverrides,
        ...(usdToCny === undefined ? {} : { usdToCny }),
        at: new Date(),
      })
      sendJson(res, 200, value)
```

</details>

**依据 2 · 源码核查**：[src/advice.ts:207-215](https://github.com/crazywoola/dsh-balance/blob/1af5450e06f068492439b1cf4e60c9417caa6f16/src/advice.ts#L207-L215)

按各 token 类别独立算中位数。

```text
/** Per-bucket median of the sample; fields are independent and may not match any one request. */
export function medianTokenShape(records: readonly UsageRequestRecord[]): BillingUsage | undefined {
  if (records.length === 0) return undefined
  return {
    inputTokens: medianTokens(records.map(record => record.inputTokens)),
    outputTokens: medianTokens(records.map(record => record.outputTokens)),
    cacheReadTokens: medianTokens(records.map(record => record.cacheReadTokens)),
    cacheWriteTokens: medianTokens(records.map(record => record.cacheWriteTokens)),
  }
```

**依据 3 · 源码核查**：[src/advice.ts:313-349](https://github.com/crazywoola/dsh-balance/blob/1af5450e06f068492439b1cf4e60c9417caa6f16/src/advice.ts#L313-L349)

选择样本并模拟当前、切换、重开及压缩。

<details>
<summary>查看原文（37行）</summary>

```text
export function buildAdvice(input: AdviceInput): AdviceSuccess {
  const at = input.at ?? new Date()
  const sampleLimit = input.sampleLimit ?? ADVICE_SAMPLE_LIMIT
  const overrides = input.pricingOverrides ?? []
  const usdToCny = input.usdToCny
  const sample = recentPricedRequests(input.records, sampleLimit)
  const tokenShape = medianTokenShape(sample)
  const current = resolveCurrent(input.records, input.current)
  const configured = new Set(
    (input.configuredProviders ?? []).map(id => findBalanceProvider(id)?.id ?? id),
  )
  for (const record of input.records) {
    const provider = record.provider === null ? undefined : findBalanceProvider(record.provider)?.id
    if (provider !== undefined) configured.add(provider)
  }
  if (current !== undefined) configured.add(findBalanceProvider(current.provider)?.id ?? current.provider)

  const now = current !== undefined && tokenShape !== undefined
    ? estimate('now', current.provider, current.model, tokenShape, at, overrides, usdToCny)
    : undefined
  const nextChange = current === undefined ? undefined : nextChangeFor(current.provider, current.model, at, overrides)
  const afterChange = current !== undefined && tokenShape !== undefined && nextChange !== undefined
    ? estimate('after-change', current.provider, current.model, tokenShape, nextChange, overrides, usdToCny)
    : undefined
  const fresh = current !== undefined && tokenShape !== undefined
    ? estimate('fresh', current.provider, current.model, freshSessionUsage(tokenShape), at, overrides, usdToCny)
    : undefined

  let compact: AdviceEstimate | undefined
  if (current !== undefined && tokenShape !== undefined && tokenShape.inputTokens + tokenShape.cacheReadTokens > 0) {
    const prefixes = input.records.filter(record => record.billingStatus === 'priced' && record.cacheReadTokens > 0).map(record => record.cacheReadTokens)
    const prefix = prefixes.length === 0 ? 0 : Math.min(...prefixes)
    const summarizer = compactSummarizerUsage(tokenShape)
    const summarizerCost = estimate('compact', current.provider, current.model, summarizer, at, overrides, usdToCny)
    const after = estimate('compact', current.provider, current.model, postCompactUsage(tokenShape, prefix, summarizer.outputTokens), at, overrides, usdToCny)
    if (summarizerCost !== undefined && after !== undefined) compact = addEstimates(summarizerCost, after)
  }
```

</details>

**依据 4 · 源码核查**：[src/advice.ts:386-409](https://github.com/crazywoola/dsh-balance/blob/1af5450e06f068492439b1cf4e60c9417caa6f16/src/advice.ts#L386-L409)

可比条件、边界及选择。

<details>
<summary>查看原文（24行）</summary>

```text
  const estimates = [now, afterChange, fresh, compact, ...alternatives]
  const usedStep5Standard = estimates.some(item =>
    item?.provider === 'stepfun' && item.model === 'step-5-preview' && item.pricingVersion !== 'stepfun-reference-2026-09-30')
  const usedTokener = estimates.some(item => item?.provider === 'tokener')
  const omittedCurrent = current !== undefined && tokenShape !== undefined && now === undefined
  const omittedAlternatives = tokenShape !== undefined && candidates.some(candidate =>
    estimate('alternative', candidate.provider, candidate.model, tokenShape, at, overrides, usdToCny) === undefined)
  const omittedUnpriced = omittedCurrent || omittedAlternatives

  const caveats: AdviceCaveat[] = ['estimate-not-a-bill']
  if (sample.length > 0) caveats.push('shape-may-differ')
  else caveats.push('no-priced-sample')
  if (usedStep5Standard) caveats.push('stepfun-grandfathering')
  if (usedTokener) caveats.push('tokener-snapshot')
  if (omittedUnpriced) caveats.push('unpriced-omitted')
  if (compact !== undefined) caveats.push('compact-assumptions')
  if (isBeyondHolidayCalendar(at)) caveats.push('holiday-calendar-stale')

  const cheapest = cheapestStep([['now', now], ['after-change', afterChange], ['fresh', fresh], ['compact', compact]])

  // Catalog versions are collected from estimates actually shown, not unused tables.
  const catalogEntries = [...new Map(
    [now, afterChange, fresh, compact, ...alternatives]
      .filter((item): item is AdviceEstimate => item !== undefined)
```

</details>

**依据 5 · 源码核查**：[src/advice.ts:351-379](https://github.com/crazywoola/dsh-balance/blob/1af5450e06f068492439b1cf4e60c9417caa6f16/src/advice.ts#L351-L379)

候选从历史、显式比较和配置／已见供应方模型表汇集，仅按估价可用及重复情况过滤。

<details>
<summary>查看原文（29行）</summary>

```text
  const candidates: { provider: string; model: string }[] = []
  const push = (value: { provider: string; model: string }) => {
    const provider = findBalanceProvider(value.provider)?.id ?? value.provider
    const model = value.model
    if (model.trim().length === 0) return
    if (current !== undefined && sameTarget({ provider, model }, current)) return
    if (candidates.some(item => sameTarget(item, { provider, model }))) return
    candidates.push({ provider, model })
  }
  for (const record of input.records) {
    const value = providerModel(record)
    if (value !== undefined) push(value)
  }
  for (const value of input.compare ?? []) push(value)
  for (const provider of configured) {
    for (const model of ADVICE_CATALOG_MODELS[provider] ?? []) push({ provider, model })
  }

  const alternatives: AdviceEstimate[] = []
  const seen = new Set<string>()
  if (tokenShape !== undefined) {
    for (const candidate of candidates) {
      const value = estimate('alternative', candidate.provider, candidate.model, tokenShape, at, overrides, usdToCny)
      if (value === undefined) continue
      const identity = priceIdentity(value)
      if (now !== undefined && priceIdentity({ ...value, provider: now.provider }) === priceIdentity(now) && value.provider === now.provider) continue
      if (seen.has(identity)) continue
      seen.add(identity)
      alternatives.push(value)
```

</details>

#### 缺口

- 下轮真实输入、计价、输出质量与缓存不能提前证实
  **影响**：不建议仅凭估算换模型或压缩
  **进一步探讨**：对照同固定任务估算与实际轨迹，验收误差及结果质量

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样试用而不让仪表盘代替对账？

**研究主题**：采用判断、依赖、兼容与流程、效果与总成本、新假设与验证

#### 完整回答

可在本机专用 profile 做一个固定请求，对照供应商后台金额、插件 provider/model、请求明细和缺口，再考虑周或月汇总。Web 处理器默认限制本地请求，开启远程模式改变数据可见范围，需要另外核验宿主实际访问控制；导出的是用量元数据，也按项目授权处理。首次配置凭据和可验证价格，持续额外消耗查询和本机历史扫描，出错需查过期缓存及部分会话，金额与时间未知。可把缺口覆盖率、费率生效日与合格样本放进核对页，对比是否减少把未计价误认为免费的次数，若无改善就继续对照原官方后台。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:279-305](https://github.com/crazywoola/dsh-balance/blob/1af5450e06f068492439b1cf4e60c9417caa6f16/src/index.ts#L279-L305)

默认本地及缓存。

<details>
<summary>查看原文（27行）</summary>

```text
    if (req.method !== 'GET') {
      res.setHeader('allow', 'GET')
      sendJson(res, 405, { ok: false, code: 'METHOD_NOT_ALLOWED', message: '仅支持 GET 请求' })
      return
    }
    if (!config.allowRemote && !isLoopbackRequest(req)) {
      sendJson(res, 403, { ok: false, code: 'FORBIDDEN', message: '余额查询仅允许从本机访问' })
      return
    }

    const requestUrl = new URL(req.url ?? BALANCE_ROUTE, 'http://localhost')
    const provider = findBalanceProvider(requestUrl.searchParams.get('provider') ?? 'deepseek')
    if (provider === undefined) {
      sendJson(res, 400, { ok: false, code: 'UNSUPPORTED_PROVIDER', message: '不支持此提供方的余额查询' })
      return
    }
    if (!provider.supportsBalance) {
      sendJson(res, 400, { ok: false, code: 'BALANCE_NOT_SUPPORTED', message: '此提供方尚未公开余额查询 API，请在官方控制台查看余额' })
      return
    }
    const settings = providerConfigs.get(provider.id)!
    const forceRefresh = requestUrl.searchParams.get('refresh') === '1'
    const cached = balanceCache.get(provider.id)
    if (!forceRefresh && cached !== undefined && cached.expiresAt > Date.now()) {
      sendJson(res, 200, decorateBalance(config, { ...cached.value, source: 'cache' }, balanceHistory.get(provider.id) ?? []))
      return
    }
```

</details>

**依据 2 · 源码核查**：[src/index.ts:400-449](https://github.com/crazywoola/dsh-balance/blob/1af5450e06f068492439b1cf4e60c9417caa6f16/src/index.ts#L400-L449)

用量范围与错误处理。

<details>
<summary>查看原文（50行）</summary>

```text
  const usageHandler = async (req: IncomingMessage, res: ServerResponse): Promise<void> => {
    if (req.method !== 'GET') {
      res.setHeader('allow', 'GET')
      sendJson(res, 405, usageFailure('METHOD_NOT_ALLOWED', '仅支持 GET 请求'))
      return
    }
    if (!config.allowRemote && !isLoopbackRequest(req)) {
      sendJson(res, 403, usageFailure('FORBIDDEN', '消费统计仅允许从本机访问'))
      return
    }

    const requestUrl = new URL(req.url ?? USAGE_ROUTE, 'http://localhost')
    const parsedQuery = parseUsageQuery(requestUrl)
    if ('code' in parsedQuery) {
      sendJson(res, 400, parsedQuery)
      return
    }
    const query = parsedQuery

    try {
      const allSnapshots = await ctx.sessionPersistence.list()
      usageReader.prune(allSnapshots)
      const snapshots = query.scope === 'session'
        ? allSnapshots.filter(snapshot => String(snapshot.header.id) === query.sessionId)
        : allSnapshots
      if (query.scope === 'session' && snapshots.length === 0) {
        sendJson(res, 404, usageFailure('SESSION_NOT_FOUND', '找不到指定会话'))
        return
      }

      const revisionKey = snapshots
        .map(snapshot => `${String(snapshot.header.id)}:${JSON.stringify(snapshot.revision)}`)
        .sort()
        .join('|')
      const cacheQuery = { ...query, refresh: false }
      const cacheKey = JSON.stringify({ revisionKey, ...cacheQuery, usdToCny: normalizeUsdToCny(config.usdToCny) })
      if (!query.refresh && cachedUsage !== undefined && cachedUsage.key === cacheKey && cachedUsage.expiresAt > Date.now()) {
        sendJson(res, 200, { ...cachedUsage.value, source: 'cache' })
        return
      }

      const sessionReads = await mapWithConcurrency(snapshots, 4, async (snapshot) => {
        try {
          return await usageReader.read(snapshot, query.refresh, pricingOverrides)
        } catch {
          if (query.scope === 'session') throw new Error('Selected session usage could not be read')
          // One unsupported historical log must not hide the other sessions.
          // Do not expose raw storage errors, which may include message content.
          ctx.logger.warn(`Usage statistics excluded unreadable session ${String(snapshot.header.id)}`)
          return undefined
```

</details>

**依据 3 · 源码核查**：[src/billing.ts:623-643](https://github.com/crazywoola/dsh-balance/blob/1af5450e06f068492439b1cf4e60c9417caa6f16/src/billing.ts#L623-L643)

不完整价格或 usage 的明确状态。

<details>
<summary>查看原文（21行）</summary>

```text
    let costUsd: number | null = null
    let costCny: number | undefined
    let pricingVersion: string | undefined
    let billingStatus: BillingStatus = 'unpriced'
    let unknownReason: BillingUnknownReason | undefined
    if (usage === undefined) unknownReason = 'missing-usage'
    else if (provider === null || model === null) unknownReason = 'missing-request-metadata'
    else {
      const price = resolveBillingPrice(provider, model, time, options.pricingOverrides ?? [])
      if (price === undefined) unknownReason = findBalanceProvider(provider) !== undefined ? 'unknown-model' : 'unknown-provider'
      else if (provider === 'tokener' && usage.cacheWriteTokens > 0) unknownReason = 'unknown-cache-write-price'
      else if (provider === 'tokener' && price.currency !== 'CNY' && price.unpublishedCacheRead && usage.cacheReadTokens > 0) {
        unknownReason = 'unknown-cache-read-price'
      }
      else {
        const cost = calculateRequestCost(usage, price, time)
        if (price.currency === 'CNY') costCny = cost
        else costUsd = cost
        pricingVersion = price.pricingVersion
        billingStatus = cost === 0 ? 'free' : 'priced'
      }
```

</details>

**依据 4 · 作者声明**：[README.md:25-29](https://github.com/crazywoola/dsh-balance/blob/1af5450e06f068492439b1cf4e60c9417caa6f16/README.md#L25-L29)

作者描述估算及导出。

```text
- 统计页「会话」分类中点击任一会话，下钻查看该会话的完整请求明细，可随时返回总览
- 按本会话近期已计费请求的 token 构成估算下轮费用：当前时段、下个峰谷切换后、新开会话（全部未命中缓存）、现在 /compact（摘要请求 + 压缩后首轮；摘要长度按约 4,000 tokens 假设），以及本 Harness 已配置且可计价的其他官方模型；同时给出继续本会话相对新开因缓存节省的费用。这是估算而非官方账单，不会自动换模型，也不会把会话内容送出本机。计算细节见 [估算是怎么算的](./docs/estimates.md)
- 一键导出当前视图为 JSON 或 CSV（总览导出所选分类或完整摘要，会话导出请求级记录），数据不离开本机
- 统计页可直接填写 USD→CNY 汇率（存于浏览器 localStorage，无需重启）；插件配置 `usdToCny` 优先生效
- 配置 `pricingOverrides` 可用自定义费率替换内置价格（按 provider + model 匹配，支持生效时间），模型列表与计费估算同步生效
```

#### 缺口

- 真实服务兼容、账户费率和导出处理未测
  **影响**：只可用于有条件观察及估算
  **进一步探讨**：固定少量请求查供应方官方回执、显示数量和原因后再决定安装范围

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
