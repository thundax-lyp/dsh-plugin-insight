# DSH Cost Meter

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[ccb00ce](https://github.com/Han-1413141/dsh-cost-meter/tree/ccb00ce93a8b3d80ffe874f17fabd0a524a70245)

<!-- BEGIN META -->
[![GitHub ★ 800](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=800&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Han-1413141/dsh-cost-meter) [![npm 30d 164,683](https://img.shields.io/static/v1?label=npm+30d&message=164%2C683&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-cost-meter) [![最新发布 2026-12-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-cost-meter)
<!-- END META -->

> **功能**：Host 观察调用和会话用量并记录本地估算，Web 在会话与费用页呈现明细与额度。

> **亮点**：对同一会话合成一次普通和一次嵌套的用量，外层负责归账，内层透传并告知已处理。[Q01](#research-q01)

> **主要限制**：本地补账按日期、模型和原会话日志筛选，已入账数据需吻合日志前缀；独立代理或搜索日志要求先另行同步。[Q02](#research-q02)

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
  - [Q01 · 模型包装和代理参与时，谁负责一次调用？](#detail-section-11)
  - [Q02 · 当前轮漏账在什么情况下可恢复？](#detail-section-12)
  - [Q03 · 会话费用、Plan 等值和配额对账应如何解释？](#detail-section-13)
  - [Q04 · 何时会话对账比人工导出更值得使用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：使用多个模型和订阅渠道的开发者在周度复查时要解释日总账和会话明细的差额。

读原会话日志与供应商账单再手工关联，保留供应商结算作为最终出处。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 对照会话成本与缺失 | 兼容客户端 |
| 事件监听 | 使用已被观察的用量 | 价表和实际渠道可识别 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 目标版本 DSH 与插件入口 | 是 | Host 观察调用和会话用量并记录本地估算，Web 在会话与费用页呈现明细与额度。 | 用原路径 |
| 隔离测试资料 | 验证需要 | 约束观察与变更范围 | 保持观察结论为待证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确定基准 | 读原会话日志与供应商账单再手工关联，保留供应商结算作为最终出处。 | 确认原状态 |
| 检查代表路径 | 重复对账的 DSH 开发者可先核合成用量。 | 代理覆盖判据和结算回执。 |
| 对照和恢复 | 用合成账单比较人工与插件的用量明细，保留未知项。 | 不足以保证节省成本或用于付款决策。 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 兼容环境、合成日志和价表 | 建立对照 | 时间未测 |
| 持续 | 保留会话与供应商参考 | 核渠道分类和缺失 | 费用未知 |
| 恢复 | 只对副本预览补账 | 原供应商结算优先 | 时间未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 现有能力 | 对同一会话合成一次普通和一次嵌套的用量，外层负责归账，内层透传并告知已处理。 | 不足以保证节省成本或用于付款决策。 |
| 假设目标 | 未验证假设：保留调用归因和缺失提示可减少解释差额的时间。 | 没有每周核对耗时和各渠道真实计费确认。 |

> **思考**：本地补账按日期、模型和原会话日志筛选，已入账数据需吻合日志前缀；独立代理或搜索日志要求先另行同步。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：对同一会话合成一次普通和一次嵌套的用量，外层负责归账，内层透传并告知已处理。[Q01](#research-q01)

预览及修复入口。 本地补账按日期、模型和原会话日志筛选，已入账数据需吻合日志前缀；独立代理或搜索日志要求先另行同步。

<a id="detail-section-5"></a>

### 1.4 主要限制

本地补账按日期、模型和原会话日志筛选，已入账数据需吻合日志前缀；独立代理或搜索日志要求先另行同步。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

重复对账的 DSH 开发者可先核合成用量。相比逐行看日志，本地明细提示调用归属和缺口。额度或账本对不上时回原日志和官方账单。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认固定源码中的接线、处理条件和范围，实际运行及采用效果未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/bootstrap.js、src/client/03-settings-panels-main.js、lib/billing-stream.js、lib/billing-storage-cli.js、lib/backfill.js、src/statistics/index.js、CHANGELOG.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码与作者变更；未发送模型请求、访问额度服务或修改任何账本。
- 下一步：用合成账单比较人工与插件的用量明细，保留未知项。

**分析版本**

- **仓库**：[Han-1413141/dsh-cost-meter](https://github.com/Han-1413141/dsh-cost-meter)
- **版本号**：1.9.105（[固定提交 ccb00ce](https://github.com/Han-1413141/dsh-cost-meter/tree/ccb00ce93a8b3d80ffe874f17fabd0a524a70245)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：保留调用归因和缺失提示可减少解释差额的时间。[Q04](#research-q04)

用合成账单比较人工与插件的用量明细，保留未知项。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 394 | 18329 | — | — | 431685 |
| .js | source | 219 | 60335 | 51918 | 7584 | — |
| .mjs | source | 14 | 1195 | 995 | 190 | — |
| .mjs | test | 295 | 51017 | 46986 | 2871 | — |
| .mjs | example | 6 | 263 | 230 | 28 | — |
| .md | example | 1 | 21 | — | — | 175 |
| .js | example | 1 | 3 | 3 | 0 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Han-1413141/dsh-cost-meter/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 90](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=90&color=737b86&logo=github)](https://github.com/Han-1413141/dsh-cost-meter/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 93](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=93&color=737b86&logo=github)](https://github.com/Han-1413141/dsh-cost-meter/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：频繁切换模型的开发者如何把调用归入同一次会话，并判断什么时候只能信供应商账单？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 模型包装和代理参与时，谁负责一次调用？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

对同一会话合成一次普通和一次嵌套的用量，外层负责归账，内层透传并告知已处理。流结束时先看代理是否已覆盖，再按可见用量、请求发起时间与提供方记账。合格结果是解释日账、会话和源回执的差额；没有记录仍要找上游和原日志。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:4-6](https://github.com/Han-1413141/dsh-cost-meter/blob/ccb00ce93a8b3d80ffe874f17fabd0a524a70245/cordis.patch.yml#L4-L6)

挂载费用组件。

```text
- insert:
    - id: cost-meter
      name: dsh-cost-meter
```

**依据 2 · 源码核查**：[src/bootstrap.js:22-30](https://github.com/Han-1413141/dsh-cost-meter/blob/ccb00ce93a8b3d80ffe874f17fabd0a524a70245/src/bootstrap.js#L22-L30)

Host 分环境进入核心逻辑。

```text

export function apply(ctx) {
  clearTimeout(loadingTimer)
  try {
    const profile = ctx.get?.('profileContext')?.name
    if (profile === 'web' || profile === 'desktop') return applyGui(ctx, loadCore, TYPERT)
    return loadCore().apply(ctx)
  } finally { releaseLoading() }
}
```

**依据 3 · 源码核查**：[src/client/03-settings-panels-main.js:1852-1863](https://github.com/Han-1413141/dsh-cost-meter/blob/ccb00ce93a8b3d80ffe874f17fabd0a524a70245/src/client/03-settings-panels-main.js#L1852-L1863)

实际 Web 设置与会话入口。

<details>
<summary>查看原文（12行）</summary>

```text
          open && state && el(BillingStatistics, { state, api, load: api.loadCommandCode }))
      }
      slots.inject('plugins.bundle.config', () => slots.register({
        name: 'plugins.bundle.config', key: 'dsh-cost-meter', inject: injected,
      }, CostSection))
      // 标题栏费用明细入口;输入区下方入口由会话费用行(DockLine)自身承载,整行可点击,不重复注册。
      slots.inject('conversation.session.header.actions', () => slots.register({ name: 'conversation.session.header.actions', id: 'cost-meter-statistics', order: 1, inject: injected }, SessionStatisticsButton))
      // 通用插槽注册去重:共享「失效旧注册→bump gen→注入→生成期护栏→记录 dispose→卸载清理」逻辑。
      const slotActive = () => ({ gen: 0, dispose: null })
      const registerSlot = (active, slotName, options, component, enabled = true) => {
        if (active.dispose !== null) { active.dispose(); active.dispose = null }
        active.gen += 1
```

</details>

**依据 4 · 源码核查**：[lib/billing-stream.js:41-55](https://github.com/Han-1413141/dsh-cost-meter/blob/ccb00ce93a8b3d80ffe874f17fabd0a524a70245/lib/billing-stream.js#L41-L55)

内外层和请求时间。

<details>
<summary>查看原文（15行）</summary>

```text
export function createLlmStreamBilling({ account, now = Date.now, bridge, activity }) {
  return (options, next, onSettled) => {
    const downstream = next()
    // 嵌套内层(包装路由在上层计费流的消费上下文中再发起的 llm/stream):
    // 外层已记账,透传下游流,不再包裹。
    if (llmStreamDepth.getStore() !== undefined) {
      onSettled?.(true) // The outer stream owns billing, including proxy attribution.
      return downstream
    }
    // 峰谷档位按「请求发起」时刻判定:一次流式调用可能跨峰谷边界整点,
    // 按完成时刻归档会把数分钟前发起的请求算进另一个峰位(官方口径为
    // 请求侧计时;实测跨点分歧可达分毛级)。瀑布分发即请求发起时刻。
    const startedAtMs = now()
    const proxy = bridge?.createScope(options, startedAtMs)
    return (async function* costMeterStream() {
```

</details>

**依据 5 · 源码核查**：[lib/billing-stream.js:94-105](https://github.com/Han-1413141/dsh-cost-meter/blob/ccb00ce93a8b3d80ffe874f17fabd0a524a70245/lib/billing-stream.js#L94-L105)

代理覆盖判据和结算回执。

<details>
<summary>查看原文（12行）</summary>

```text
        const covered = proxy ? await proxy.finish(usage) : false
        let handled = covered
        if (usage !== null && !covered) {
          try {
            account(usage, options?.model, options?.sessionId, startedAtMs, options?.provider, responseModel || undefined)
            handled = true
          } catch (error) {
            console.warn(`[dsh-cost-meter] 计费失败: ${String(error)}`)
          }
        }
        onSettled?.(handled)
      }
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 当前轮漏账在什么情况下可恢复？

**研究主题**：缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

本地补账按日期、模型和原会话日志筛选，已入账数据需吻合日志前缀；独立代理或搜索日志要求先另行同步。普通预览返回变动量；写入重新持锁校验，发生并发变化拒绝并提示重预览，然后先备份再落盘。只覆盖可重放且属于当前条件的缺口，不承诺对任意渠道或截断日志完整。

#### 证据与依据

**依据 1 · 源码核查**：[lib/billing-storage-cli.js:23-36](https://github.com/Han-1413141/dsh-cost-meter/blob/ccb00ce93a8b3d80ffe874f17fabd0a524a70245/lib/billing-storage-cli.js#L23-L36)

预览及修复入口。

<details>
<summary>查看原文（14行）</summary>

```text
    if (positionals.length !== 1 || !['clean', 'record-search', 'repair-day', 'restore-day'].includes(positionals[0])) throw Error('Expected command: clean, record-search, repair-day or restore-day')
    const retentionDays = { '7d': 7, '30d': 30, all: 0 }[values['older-than']]
    if (retentionDays === undefined) throw Error('--older-than must be 7d, 30d or all')
    if (values.apply && values['dry-run']) throw Error('--dry-run and --apply cannot be combined')
    const both = !values.streams && !values.groups
    const ledger = values.ledger ? resolve(values.ledger) : join(resolve(process.env.DSH_HOME || join(homedir(), '.dsh')), 'storages', 'cost-meter', 'ledger.json')
    if (['repair-day', 'restore-day'].includes(positionals[0])) {
      const sessionsRoot = resolve(values.sessions ?? join(dirname(ledger), '..', '..', 'sessions'))
      const repair = positionals[0] === 'restore-day' ? restoreDailyModelUsage : repairDailyModelRemainder
      console.log(JSON.stringify(await repair(ledger, sessionsRoot, values), null, 2))
    } else console.log(JSON.stringify(positionals[0] === 'record-search'
      ? recordManualSearchFees(ledger, values)
      : await manageBillionStorage(ledger, { retentionDays, apply: values.apply,
        streams: both || values.streams === true, groups: both || values.groups === true }), null, 2))
```

</details>

**依据 2 · 源码核查**：[lib/backfill.js:1240-1279](https://github.com/Han-1413141/dsh-cost-meter/blob/ccb00ce93a8b3d80ffe874f17fabd0a524a70245/lib/backfill.js#L1240-L1279)

前缀、独立日志、锁和备份。

<details>
<summary>查看原文（40行）</summary>

```text
    const records = await readSessionRecordsAsync(file, { strict: true })
    const id = records.find(row => row.type === 'session')?.id
    if (typeof id !== 'string' || !id || seen.has(id)) throw Error('日志的会话 ID 缺失或重复')
    seen.add(id)
    for (const extra of await billionRecordsFor(path, id)) records.push(extra)
    for (const extra of await nativeSearchRecordsFor(path, id)) records.push(extra)
    const replay = replaySessionRecords(records, ledger.config, dates, true)
    const calls = replay.samples.filter(call => !call.seed && call.providerKey === model && call.pricedAtMs > (before.historyReset?.at ?? 0))
    if (!calls.length) continue
    const saved = sessionRows.get(id)?.byProviderModel?.[model]
    const count = saved?.calls ?? 0
    const prefix = {}
    if (!Number.isSafeInteger(count) || count < 0 || count > calls.length) throw Error('会话调用次数与日志不符：' + id)
    for (const call of calls.slice(0, count)) mergeBucketsInto(prefix, { [model]: { ...call.buckets, calls: 1 } })
    if (!equalRecorded(saved, prefix[model], usageFields)) throw Error('已入账用量与日志前缀不符：' + id)
    if (count === calls.length) continue
    const delta = {}
    for (const call of calls.slice(count)) {
      // External journals have their own durable receipts and recovery.
      if (/^(?:search|billion|ds-bot):/.test(call.key)) throw Error('待补用量含独立计费日志，请先同步该日志：' + id)
      const values = { ...call.buckets, calls: 1, cost: call.cost, apiCost: call.apiCost, ...frozenFields(call) }
      const planId = call.plan ? (planProviderIdOf(call.provider, ledger.config.planBilling, call.model)
        ?? (isRoutedThirdPartyCall(call.provider, call.model, ledger.config.prices) ? 'go' : null)) : null
      additions.push({ date, sessionId: id, atMs: call.pricedAtMs, providerKey: model, values, planId })
      mergeBucketsInto(delta, { [model]: values })
    }
    sessions.push({ id, beforeCalls: count, afterCalls: calls.length, added: delta[model] })
  }
  const result = { date, model, scanned: seen.size, addedCalls: additions.length, sessions, applied: false }
  if (!apply || !additions.length) return result
  return withLedgerLock(path, () => {
    const current = readLedger(path)
    if (!isDeepStrictEqual(current, before)) throw Error('扫描期间账本已变化，请重新预览')
    const backup = path + '.before-restore-day-' + randomUUID() + '.json'
    copyFileSync(path, backup, constants.COPYFILE_EXCL)
    if (day) current.days[date] = ledger.days[date]
    for (const entry of additions) applyAccount(current, entry)
    if (current.balanceRef?.date === date) current.balanceRef = null
    writeDurableJson(path, current)
    return { ...result, applied: true, backup }
```

</details>

#### 缺口

- 实际账本并发、断流和损坏恢复未运行。
  **影响**：补账成功也只确认本地可归并数据，不能当扣款回执。
  **进一步探讨**：只看合成日志和预览，核对前缀不符、重复读取与并发变化拒绝。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 会话费用、Plan 等值和配额对账应如何解释？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

费用统计仍区分 API 与 Plan 等值，报告标记明细缺失。作者说明当前版调整显示精度和矩形图，并新增多种外部额度候选、网关合计与适配验证。显示小数位不扩大原始用量覆盖，配额也不替代供应商扣款。第三方接入和实际授权不在本轮验证范围。

#### 证据与依据

**依据 1 · 源码核查**：[src/statistics/index.js:1409-1420](https://github.com/Han-1413141/dsh-cost-meter/blob/ccb00ce93a8b3d80ffe874f17fabd0a524a70245/src/statistics/index.js#L1409-L1420)

客户端区分总账和明细。

<details>
<summary>查看原文（12行）</summary>

```text
      }
      return el('div', { 'data-billing-export': true },
        el('p', { className: 'cm-stat-sub', style: { marginBottom: 12 } }, text('导出费用、Token、模型和时间，不含对话正文或凭据。', 'Exports costs, tokens, models and timestamps, without conversation text or credentials.')),
        !query.sessionId ? el('label', { style: { display: 'grid', gap: 6, marginBottom: 12 } }, text('导出范围', 'Export range'), el('select', { value: scope, disabled: busy, onChange: event => setScope(event.target.value) },
          el('option', { value: 'current' }, text('当前筛选范围', 'Current filters')), el('option', { value: 'all' }, text('全部保留记录', 'All retained records')))) : el('p', { className: 'cm-stat-sub', style: { marginBottom: 12 } }, text('当前单个对话', 'This conversation')),
        el('label', { style: { display: 'grid', gap: 6, marginBottom: 12 } }, text('文件格式', 'File format'), el('select', { value: format, disabled: busy, onChange: event => setFormat(event.target.value) },
          ...[['csv-summary', text('CSV 汇总（每个对话一行）', 'CSV summary (one row per conversation)')], ['csv-calls', text('CSV 调用明细', 'CSV call details')], ['json', text('JSON 完整记录', 'JSON complete records')]].map(([value, label]) => el('option', { key: value, value }, label)))),
        el('p', { className: 'cm-stat-sub', style: { marginBottom: 16 } }, text('同时保留 API 费用和 Plan 等值。汇总使用账本金额；调用明细缺失或有差异时会标注。', 'Includes API cost and Plan equivalent. Summary uses recorded ledger amounts; missing or differing call details are marked.')),
        error ? el('p', { role: 'alert', style: { marginBottom: 12 } }, error) : null,
        status ? el('p', { role: 'status', style: { marginBottom: 12 } }, status) : null,
        el('div', { className: 'cm-stat-controls' }, button(busy ? text('导出中…', 'Exporting…') : text('导出文件', 'Export file'), start, { disabled: busy }),
          button(busy ? text('取消导出', 'Cancel export') : text('关闭', 'Close'), () => { cancel(); onClose() })))
```

</details>

**依据 2 · 作者声明**：[CHANGELOG.md:5-13](https://github.com/Han-1413141/dsh-cost-meter/blob/ccb00ce93a8b3d80ffe874f17fabd0a524a70245/CHANGELOG.md#L5-L13)

作者说明显示、额度、代理和清理变更。

```text
## [1.9.105] - 2026-12-07

- 会话费用明细和计费统计按显示货币及所设小数位显示金额。只有四舍五入后会变为零的非零费用才增加位数。矩形图按整次会话计算占比，图例合计为 100.0%，小色块可展开查看名称、金额和占比。感谢 @nimeizina 提供人民币换算示例、逐项定位和图表改进建议。[#638](https://github.com/Han-1413141/dsh-cost-meter/issues/638) · [#639](https://github.com/Han-1413141/dsh-cost-meter/issues/639)
- Magpie 网关可逐个显示或隐藏账号，也可合并所选 WorkBuddy 账号的积分。已用与剩余随显示设置切换，套餐、附加积分和总积分分别展示，合计只计算一次。感谢 @gakaks 提供额度卡截图和多账号需求。[#642](https://github.com/Han-1413141/dsh-cost-meter/issues/642)
- 新增 OpenKodo 订阅额度。在「费用 → 额度」启用 OpenKodo 并填写 API Key，可查看 5 小时、7 天和月度用量及各自的重置时间。感谢 @kongxiangyiren 提供官方接口和脱敏响应。[#645](https://github.com/Han-1413141/dsh-cost-meter/issues/645)
- 修复重载费用插件时，原生网页搜索和抓取处理函数的清理回调留在宿主服务上的问题。感谢 @alpha-beta-eta 从源码定位了未释放的 Cordis effect。[#643](https://github.com/Han-1413141/dsh-cost-meter/issues/643)
- 已用 dsh-codex-subscription 3.2.39 的 npm 发布包验证额度查询、账号切换、强制刷新及授权失效恢复，并更新兼容基线。[#641](https://github.com/Han-1413141/dsh-cost-meter/issues/641)
- 适配 billion-context 0.1.219 拆分后的代理和原生模块。费用记录继续覆盖模型调用、摘要压缩和重试，已用原版 npm 包验证两个插件按不同顺序启动时均能记账。[#647](https://github.com/Han-1413141/dsh-cost-meter/issues/647)
- 新增原生 SuperGrok 额度来源：在「费用 → 额度」添加后通过浏览器 OAuth 登录一个 Grok 账号，显示上游返回的额度窗口、重置时间与套餐档位。授权只保存在 DSH 凭据库的结构化记录中，令牌自动刷新，退出即清除；不注册模型或推理渠道。显式 `supergrok` / `grok` 订阅渠道按 Plan 归类，普通 `xai` API 渠道仍按量计费。启用后不再与 dsh-plugin-subscriptions 来源重复显示 Grok 账号。OAuth 与额度解析行为参考 [V1ki/dsh-plugin-subscriptions](https://github.com/V1ki/dsh-plugin-subscriptions)（MIT）。感谢 @JoeShi 实现并在 DSH Desktop 验证单账号查询。[#644](https://github.com/Han-1413141/dsh-cost-meter/pull/644) · [SuperGrok 说明](docs/supergrok-quota.md)
```

#### 缺口

- 未核新外部额度接口的实际可用性与供应商费用一致性。
  **影响**：不把界面金额或参考值写成外部账单。
  **进一步探讨**：用不含密钥的合成金额和上游账单示例对照。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时会话对账比人工导出更值得使用？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

未验证假设：保留调用归因和缺失提示可减少解释差额的时间。首次核价表和版本、只读样本；持续查渠道、价格变化及本地留存；失败保留原账单并仅在副本验证补录。对比耗时、重复归账与解释遗漏，所有实际指标待测。

#### 证据与依据

**依据 1 · 源码核查**：[lib/billing-stream.js:94-105](https://github.com/Han-1413141/dsh-cost-meter/blob/ccb00ce93a8b3d80ffe874f17fabd0a524a70245/lib/billing-stream.js#L94-L105)

真实归账入口支持独立对照。

<details>
<summary>查看原文（12行）</summary>

```text
        const covered = proxy ? await proxy.finish(usage) : false
        let handled = covered
        if (usage !== null && !covered) {
          try {
            account(usage, options?.model, options?.sessionId, startedAtMs, options?.provider, responseModel || undefined)
            handled = true
          } catch (error) {
            console.warn(`[dsh-cost-meter] 计费失败: ${String(error)}`)
          }
        }
        onSettled?.(handled)
      }
```

</details>

**依据 2 · 源码核查**：[lib/backfill.js:1268-1279](https://github.com/Han-1413141/dsh-cost-meter/blob/ccb00ce93a8b3d80ffe874f17fabd0a524a70245/lib/backfill.js#L1268-L1279)

预览、拒绝冲突和恢复依据。

<details>
<summary>查看原文（12行）</summary>

```text
  const result = { date, model, scanned: seen.size, addedCalls: additions.length, sessions, applied: false }
  if (!apply || !additions.length) return result
  return withLedgerLock(path, () => {
    const current = readLedger(path)
    if (!isDeepStrictEqual(current, before)) throw Error('扫描期间账本已变化，请重新预览')
    const backup = path + '.before-restore-day-' + randomUUID() + '.json'
    copyFileSync(path, backup, constants.COPYFILE_EXCL)
    if (day) current.days[date] = ledger.days[date]
    for (const entry of additions) applyAccount(current, entry)
    if (current.balanceRef?.date === date) current.balanceRef = null
    writeDurableJson(path, current)
    return { ...result, applied: true, backup }
```

</details>

#### 缺口

- 没有每周核对耗时和各渠道真实计费确认。
  **影响**：不足以保证节省成本或用于付款决策。
  **进一步探讨**：用合成账单比较人工与插件的用量明细，保留未知项。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
