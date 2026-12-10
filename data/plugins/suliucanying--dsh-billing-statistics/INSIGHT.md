# DSH 计费统计

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[769bf03](https://github.com/SuLiuCanYing/dsh-billing-statistics/tree/769bf03453a9ee6260d653b9c2642ae43bc984e3)

<!-- BEGIN META -->
[![GitHub ★ 101](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=101&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/SuLiuCanYing/dsh-billing-statistics) [![npm 30d 1,442](https://img.shields.io/static/v1?label=npm+30d&message=1%2C442&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-billing-statistics) [![最新发布 2026-11-10](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-10&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-billing-statistics)
<!-- END META -->

> **功能**：汇总 DSH 模型调用、token 与估算费用，支持价格录入、官方账单手工对齐和 HTML/PDF/CSV 导出。

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 支持的贡献是组合 DSH 流级用量、实际模型和价格来源，提供可按同一日及平台复核的变化线索。

> **主要限制**：[Q01](#research-q01) 和 [Q03](#research-q03) 显示缺失 usage 会归零、多实例合并可少计，而历史费用还会按可用规则重算。对齐时要先限定调用范围和费率口径。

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
  - [Q01 · 哪种调用会被统计，如何从模型流进入账本？](#detail-section-11)
  - [Q02 · 平台目录、人工价格和峰谷如何进入估算？](#detail-section-12)
  - [Q03 · 聚合、保存、保留期和多实例怎样影响准确性？](#detail-section-13)
  - [Q04 · 报表及账单对齐适用于何种任务，代价怎样？](#detail-section-14)
  - [Q05 · 是否能减少零用量被误认免费或覆盖完整？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望按平台和模型排查 DSH 本机使用量与费用波动的人，可利用小时和月汇总定位差距，再回到实际平台账单。

逐站查看账单可以核对各自结算，手工表或者通用日志系统也可整理观察信息。插件的增量在 DSH 内按一次流路径组织多平台的同日汇总。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型流计量 | 统计 DSH 观察到的尝试、失败和 token | usage 缺失时不能保证完整 |
| 费用估算 | 按平台模型的来源、时区和规则计价 | 仅估算，部分费率为参考 |
| 小时与月汇总 | 看短期波动和长期视图 | 明细裁剪，月桶长期保留 |
| 对齐 | 手工对比官方当日金额和用量 | 官方条目未填时不算差额 |
| 报表导出 | 保存供评审和沟通的文件 | PDF 需要依赖与字体 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web、llm 和 webServer | 宿主装载必需 | 订阅流、显示与读账本 | 插件不会观察相应调用 |
| 单一受控本地账本 | 精确核对所需 | 减少同桶多实例少计 | 应按可见范围解释偏差 |
| 可核对费率或本机人工价 | 金额估算所需 | 将 token 和调用折算 | 没价则按未定价理解 |
| 官方账单原始数据 | 实际对齐所需 | 对照日期和平台 | 留空，应比对独立来源 |
| pdfkit 及中文字体 | PDF 所需 | 生成 PDF | 放弃 PDF，选择 HTML |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 设范围 | 用户在独立 profile 定日期和平台 | DSH 观察范围与账单口径已注明 |
| 看计量 | 用户按模型看次数、token 与价格来源 | 核实缺字段和未定价 |
| 对齐 | 用户从官方账单手输可核对数字 | 查逐字段差额，保留空项未知 |
| 导出 | 用户选择详情与格式 | 输出保留范围和费率来源 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | DSH 与本地存储 | 安装和校验流、费率及日期 | 配置时长未测 |
| 持续使用 | 本地账本、可选导出存储和正常模型费用 | 更新人工价、核对账单差额 | 没有实际对账工时 |
| 失败恢复 | 重试写入和备份占用 | 排查计数、锁、损坏备份与费率 | 锁仍可能留下漏计范围 |
| 退出 | 报表及账本仍占磁盘 | 核对本地留存或独立归档 | 停用不会清除账本 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 本机流汇总 | 真实事件计数、按小时和月保存 | 多平台使用回执一致性 |
| 有来源的估算 | 可区分人工、官方表与参考价 | 当前实际费率与所有折扣 |
| 日对账 | 可填官方量及显示差额 | 整体结算精度 |
| 导出报表 | 后端可生成汇总、HTML、CSV 和 PDF | 真实字体布局和报告复用 |

> **思考**：[Q01](#research-q01) 和 [Q03](#research-q03) 显示缺失 usage 会归零、多实例合并可少计，而历史费用还会按可用规则重算。对齐时要先限定调用范围和费率口径。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 支持的贡献是组合 DSH 流级用量、实际模型和价格来源，提供可按同一日及平台复核的变化线索。

[Q01](#research-q01) 的流透传避免修改客户端收到的模型输出，[Q03](#research-q03) 的原子替换和损坏保全保留失败证据，聚合层仍需要独立看覆盖是否完整。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q01](#research-q01) 和 [Q03](#research-q03) 显示缺失 usage 会归零、多实例合并可少计，而历史费用还会按可用规则重算。对齐时要先限定调用范围和费率口径。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 建议在独立 profile 选定单一平台和短日期核验。对不齐时先复核用量块、失败/取消、日期和费率，再查与官方账本的范围差异。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码已核查流捕获、价格、持久化和手工对齐。没有真实平台结算或宿主实测。计量覆盖提示为待验证设计。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、index.js、pricing.js、usage-store.js、client.js、deepseek-official.js、model-catalog.js、export-report.js、export-pdf.js、README.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码核查挂载、记录、费率规则、持久化、报表与对齐。未安装插件、运行任何模型或读取用户账单，未核实当前线上费率和各平台对账结果。
- 下一步：在独立 profile 核对一组事先已知数量和费用口径的流回执，用真实平台账单回看时需另确认日期和计价规则。对导出内容应检查实际文件。

**分析版本**

- **仓库**：[SuLiuCanYing/dsh-billing-statistics](https://github.com/SuLiuCanYing/dsh-billing-statistics)
- **版本号**：1.14.0（[固定提交 769bf03](https://github.com/SuLiuCanYing/dsh-billing-statistics/tree/769bf03453a9ee6260d653b9c2642ae43bc984e3)）
- **版本日期**：2026-11-10（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出让缺失 usage 与未定价的计量覆盖随账本和报表一起出现，用四类回执验证能否减少零额误读。

在独立 profile 核对一组事先已知数量和费用口径的流回执，用真实平台账单回看时需另确认日期和计价规则。对导出内容应检查实际文件。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 6 | 706 | — | — | 12944 |
| .js | source | 10 | 8445 | 7440 | 616 | — |
| .js | test | 11 | 1816 | 1653 | 22 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/SuLiuCanYing/dsh-billing-statistics/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/SuLiuCanYing/dsh-billing-statistics/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/SuLiuCanYing/dsh-billing-statistics/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查 DSH 模型调用的观察口径、估算计算与对账交付边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 哪种调用会被统计，如何从模型流进入账本？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适用于主要在本机 DSH 内运行模型、希望按平台和模型找出某日变化的使用者。平台官网账单仍是结算入口。本插件相对逐站人工查表的增量是将 DSH 观察到的调用尝试、失败状态与整小时分布放到同一处，便于定位可解释的差额。合格交付是能对上指定日期、平台、模型和观察范围的一张表。

包通过补丁加载，宿主监听 llm/stream。它把下游 chunk 原样 yield，记录最后一个 usage，识别显式 finish 的 error 与 aborted、错误块和异常。流结束或迭代被关闭时在 finally 等账本加载后调用 recordCall。因为默认结果为 ok 且看不到终止语义时没有第二道失败判定，不能用成功数证明真实成功响应；若 usage 缺失或只有无效 token 值，账本的 token 归一化为零并以限频日志提示，按次计价仍可能产生费用。直连、其他客户端或加载前的调用不在该观察范围。实际落地是按平台、模型和日期/小时计数与用量，并不保存完整会话正文。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:38-57](https://github.com/SuLiuCanYing/dsh-billing-statistics/blob/769bf03453a9ee6260d653b9c2642ae43bc984e3/package.json#L38-L57)

根与客户端、持久化模块的包清单。

<details>
<summary>查看原文（20行）</summary>

```text
  "exports": {
    ".": "./index.js",
    "./client": "./client.js",
    "./locale/*.json": "./locale/*.json",
    "./icon": "./icon.svg"
  },
  "files": [
    "index.js",
    "schema.js",
    "client.js",
    "pricing.js",
    "deepseek-official.js",
    "model-catalog.js",
    "catalog-snapshot.json",
    "usage-store.js",
    "export-csv.js",
    "export-report.js",
    "export-pdf.js",
    "cordis.patch.yml",
    "locale/*.json",
```

</details>

**依据 2 · 源码核查**：[index.js:995-1006](https://github.com/SuLiuCanYing/dsh-billing-statistics/blob/769bf03453a9ee6260d653b9c2642ae43bc984e3/index.js#L995-L1006)

宿主监听实际模型流，按提供商补查价格。

<details>
<summary>查看原文（12行）</summary>

```text
    const off = ctx.on('llm/stream', (options, next) => {
      // 新平台当天首次出现时补检索一次 models.dev；已有价表则跳过。
      const provider = String(options?.provider ?? '')
      const key = provider + '|' + todayKey(config)
      if (provider && provider !== 'unknown' && !asked.has(key) && !pricedProvider(provider)) {
        asked.add(key)
        void syncPrices({ only: [provider] }).catch((error) => {
          ctx.logger?.warn?.('dsh-billing-statistics: 补检索平台价格失败（' + provider + '）：' + String(error?.message ?? error))
        })
      }
      return captureAttempt(store, options, next)
    })
```

</details>

**依据 3 · 源码核查**：[index.js:202-244](https://github.com/SuLiuCanYing/dsh-billing-statistics/blob/769bf03453a9ee6260d653b9c2642ae43bc984e3/index.js#L202-L244)

流透传、最后 usage、结束状态和计数发生顺序。

<details>
<summary>查看原文（43行）</summary>

```text
function captureAttempt(store, options, next) {
  const provider = String(options?.provider ?? 'unknown')
  const model = String(options?.model ?? 'unknown')
  return {
    async *[Symbol.asyncIterator]() {
      let usage = null
      let outcome = 'ok'
      let sawTerminal = false
      try {
        const source = next()
        for await (const chunk of source) {
          const type = typeof chunk?.type === 'string' ? chunk.type.toLowerCase() : ''
          // usage 可能出现在任意位置（一般是 finish 之前），始终记录。
          const nextUsage = readUsage(chunk)
          if (nextUsage) usage = nextUsage
          if (!sawTerminal && type === 'finish') {
            sawTerminal = true
            const reason = chunk.reason ?? chunk.finishReason
            const kind =
              typeof reason === 'string'
                ? reason.toLowerCase()
                : String(reason?.kind ?? reason?.type ?? '').toLowerCase()
            if (kind === 'error') outcome = 'failed'
            else if (kind === 'aborted') outcome = 'aborted'
          } else if (type === 'error') {
            outcome = 'failed'
          }
          yield chunk
        }
      } catch (error) {
        outcome = 'failed'
        throw error
      } finally {
        try {
          // 历史数据尚未读完时不能记这一笔，否则 load() 会用盘上旧记录把它覆盖掉。
          await store.whenReady?.()
          if (outcome === 'ok' && !hasTokenUsage(usage)) warnMissingUsage(store, provider, model)
          store.recordCall({ provider, model, outcome, usage: usage ?? undefined })
        } catch (error) {
          // 记账绝不能影响模型调用本身。
          store.logger?.warn?.(`dsh-billing-statistics: 记账失败：${String(error?.message ?? error)}`)
        }
      }
```

</details>

**依据 4 · 源码核查**：[pricing.js:361-381](https://github.com/SuLiuCanYing/dsh-billing-statistics/blob/769bf03453a9ee6260d653b9c2642ae43bc984e3/pricing.js#L361-L381)

缺失 usage 及各字段归一化。

<details>
<summary>查看原文（21行）</summary>

```text
/** 把 TokenUsage 归一化为零缺失的对象。 */
export function normalizeUsage(usage) {
  const source = usage && typeof usage === 'object' ? usage : {}
  const pick = (...keys) => {
    for (const key of keys) {
      const value = Number(source[key])
      if (Number.isFinite(value) && value > 0) return value
    }
    return 0
  }
  const inputTokens = pick('inputTokens', 'input_tokens')
  const outputTokens = pick('outputTokens', 'output_tokens')
  const totalTokens = pick('totalTokens', 'total_tokens')
  return {
    inputTokens,
    outputTokens,
    totalTokens: totalTokens > 0 ? totalTokens : inputTokens + outputTokens,
    cacheReadTokens: pick('cacheReadTokens', 'cache_read_tokens', 'cache_read_input_tokens'),
    cacheWriteTokens: pick('cacheWriteTokens', 'cache_write_tokens', 'cache_creation_input_tokens'),
    reasoningTokens: pick('reasoningTokens', 'reasoning_tokens'),
  }
```

</details>

**依据 5 · 源码核查**：[usage-store.js:414-466](https://github.com/SuLiuCanYing/dsh-billing-statistics/blob/769bf03453a9ee6260d653b9c2642ae43bc984e3/usage-store.js#L414-L466)

落账只组装计数、token、金额与时间桶。

<details>
<summary>查看原文（53行）</summary>

```text
  recordCall({ provider, model, outcome = 'ok', usage, at = Date.now() }) {
    if (this.closed) return
    const providerId = String(provider || 'unknown')
    const modelId = String(model || 'unknown')
    const key = `${providerId}/${modelId}`
    let record = this.records.get(key)
    if (!record) {
      record = emptyRecord(providerId, modelId)
      this.records.set(key, record)
    }
    const tokens = normalizeUsage(usage)
    const promptTokens = tokens.inputTokens + tokens.cacheReadTokens + tokens.cacheWriteTokens
    const priced = this.pricer?.priceFor(providerId, modelId, at, promptTokens)
    const rate = normalizeRate(priced?.rate)
    const source = priced?.rule?.source ?? SOURCE_NONE
    const currency = priced?.rule?.currency ?? 'CNY'
    // 按次费：默认只对成功的调用计一次，失败 / 中断按 0 元（可在配置里打开全部计费）。
    const billable = billableCallCount(outcome, this.chargeFailedCalls)
    const cost = roundMoney(
      (tokens.inputTokens * rate.input +
        tokens.outputTokens * rate.output +
        tokens.cacheReadTokens * rate.cacheRead +
        tokens.cacheWriteTokens * rate.cacheWrite) /
        1_000_000 +
        rate.perCall * billable,
    )
    const delta = {
      calls: 1,
      failed: outcome === 'failed' ? 1 : 0,
      aborted: outcome === 'aborted' ? 1 : 0,
      tokens: {
        input: tokens.inputTokens,
        output: tokens.outputTokens,
        cacheRead: tokens.cacheReadTokens,
        cacheWrite: tokens.cacheWriteTokens,
        reasoning: tokens.reasoningTokens,
      },
      cost,
      peakCost: priced?.peak ? cost : 0,
    }

    if (record.calls === 0) record.firstCall = at
    record.lastCall = at
    record.price = { source, currency }
    addInto(record, delta)
    record.cost = roundMoney(record.cost)
    record.peakCost = roundMoney(record.peakCost)

    const day = dayKey(at, this.utcOffsetHours)
    const hour = String(beijingParts(at, this.utcOffsetHours).hour).padStart(2, '0')
    const buckets = (record.hours[day] = record.hours[day] ?? {})
    const bucket = (buckets[hour] = buckets[hour] ?? emptyBucket())
    addInto(bucket, delta)
```

</details>

**依据 6 · 源码核查**：[client.js:3773-3789](https://github.com/SuLiuCanYing/dsh-billing-statistics/blob/769bf03453a9ee6260d653b9c2642ae43bc984e3/client.js#L3773-L3789)

侧栏入口及实际统计面板。

<details>
<summary>查看原文（17行）</summary>

```text
        ctx.slots.inject('sidebar.panellist', () =>
          ctx.slots.register(
            {
              name: 'sidebar.panellist',
              id: SIDEBAR_ID,
              order: 20,
              label: () => navLabel(ctx.locale),
            },
            SidebarIcon,
          ),
        )

        ctx.slots.inject('main', () =>
          ctx.slots.register(
            { name: 'main', key: PANEL_KEY },
            (ownerProps = {}) => h(PanelHost, { locale: ctx.locale, ...ownerProps }),
          ),
```

</details>

#### 缺口

- 未在固定 DSH 版本及真实提供商模型流中复核使用和取消事件。
  **影响**：无法保证调用次数、失败状态和用量字段在每个适配器一致。
  **进一步探讨**：对单一测试模型以可核对请求记录和使用回执验证。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 平台目录、人工价格和峰谷如何进入估算？

**研究主题**：功能与机制、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

费率优先解析插件配置，再使用平台模型表或内置参考。官方 API 识别依据已知 provider ID 或明确 host，普通平台无对应官方标识时不会仅凭模型名称套价。官方费率读取失败使用缓存或内置快照；目录先找同平台，跨平台同模型或规范化名称候选被标为参考。显式导入人工价通常覆盖目录，官方价则需明确 override 才会使用旧的人工规则。规则可携带时区或采用插件偏移，以单次输入规模选阶梯，账本将不同 token 单位按每百万估算，并单独累加按次收费。失败与中断默认只排除按次费，观察到的 token 项仍参与计算。

这里是费率匹配和近似金额公式的实现核对。汇率、缓存时效、平台折扣或合约差异，以及未定价/用量缺失，都会让数字偏离结算。当前源码没给出支持任意平台费率的官方保证，使用前应将每类计价单元和账单的分组统一核对。

#### 证据与依据

**依据 1 · 源码核查**：[pricing.js:558-577](https://github.com/SuLiuCanYing/dsh-billing-statistics/blob/769bf03453a9ee6260d653b9c2642ae43bc984e3/pricing.js#L558-L577)

规则解析顺序和无价状态。

<details>
<summary>查看原文（20行）</summary>

```text
  function resolve(provider, model) {
    return (
      fromCustom(provider, model) ??
      fromProvider(provider, model) ??
      fromEstimate(provider, model) ?? {
        source: SOURCE_NONE,
        currency: 'CNY',
        periods: [],
        tiers: [],
        feedId: '',
      }
    )
  }

  /** 某次调用（时间 + 输入长度）的单价与峰谷标签。 */
  function priceFor(provider, model, at, promptTokens = 0) {
    const rule = resolve(provider, model)
    const picked = rateAt(rule, at, promptTokens, utcOffsetHours)
    return { rule, ...picked }
  }
```

</details>

**依据 2 · 源码核查**：[index.js:733-770](https://github.com/SuLiuCanYing/dsh-billing-statistics/blob/769bf03453a9ee6260d653b9c2642ae43bc984e3/index.js#L733-L770)

官方表、人工显式覆盖与汇率配置接线。

<details>
<summary>查看原文（38行）</summary>

```text
    const base = providers[provider] ?? { models: {}, currency: 'USD' }
    providers[provider] = {
      ...base,
      models: { ...(base.models ?? {}), ...officialModels },
      currency: 'USD',
      source: 'official',
      feedId: '',
      url: OFFICIAL_PRICING_PAGE,
      official: true,
    }
  }
  // 人工导入的价格单独持久化，models.dev 同步不会覆盖；同名模型默认以人工导入为准。
  // DeepSeek 官方 API 例外：旧版遗留的人工价默认收起，只有用户显式保存覆盖才生效。
  for (const [provider, own] of Object.entries(state.manual?.providers ?? {})) {
    if (!own?.models || Object.keys(own.models).length === 0) continue
    const manualProviderIsOfficial = isOfficialPricingProvider(provider, officialProviders)
    if (manualProviderIsOfficial && own.officialOverride !== true) continue
    providers[provider] = {
      ...(providers[provider] ?? {}),
      models: { ...(providers[provider]?.models ?? {}), ...own.models },
      currency: own.currency ?? 'CNY',
      aliases: providers[provider]?.aliases ?? {},
      url: '',
      feedId: 'manual',
      source: providers[provider]?.source ?? 'catalog',
    }
  }
  const pricer = createPricer({
    custom: config?.pricing ?? {},
    providers,
    holidays: Array.isArray(config?.peakHolidays) ? config.peakHolidays : [],
    usdToCny: Number(config?.usdToCny) || 7.1,
    utcOffsetHours: utcOffset(config),
  })
  // 先把「失败是否也收按次费」同步进 store，再 setPricer 触发重算，
  // 这样开关和价格变更只走一次历史重算。
  store.setChargeFailedCalls?.(config?.chargeFailedCalls === true)
  store.setPricer(pricer)
```

</details>

**依据 3 · 源码核查**：[deepseek-official.js:103-114](https://github.com/SuLiuCanYing/dsh-billing-statistics/blob/769bf03453a9ee6260d653b9c2642ae43bc984e3/deepseek-official.js#L103-L114)

官方 provider 的实际识别条件。

<details>
<summary>查看原文（12行）</summary>

```text
export function isDeepSeekOfficialProvider(entry) {
  const provider = String(entry?.provider ?? entry?.id ?? '').trim().toLowerCase()
  if (OFFICIAL_PROVIDER_IDS.includes(provider)) return true
  const rawUrl = [entry?.defaultBaseURL, entry?.baseURL, entry?.baseUrl]
    .find((value) => typeof value === 'string' && value.trim())
  if (typeof rawUrl !== 'string') return false
  try {
    const url = new URL(rawUrl.trim())
    return url.hostname.toLowerCase() === OFFICIAL_HOST
  } catch {
    return false
  }
```

</details>

**依据 4 · 源码核查**：[deepseek-official.js:334-350](https://github.com/SuLiuCanYing/dsh-billing-statistics/blob/769bf03453a9ee6260d653b9c2642ae43bc984e3/deepseek-official.js#L334-L350)

官方价格缓存和失败回退。

<details>
<summary>查看原文（17行）</summary>

```text
export async function getOfficialPricing({ force = false, now = Date.now(), ttlMs = 60 * 60 * 1000 } = {}) {
  if (!force && officialCache?.data && now - officialCache.at < ttlMs) return officialCache.data
  if (officialPending) return officialPending
  officialPending = (async () => {
    try {
      const data = await fetchOfficialPricing()
      officialCache = { at: now, data }
      return data
    } catch (error) {
      const message = String(error?.message ?? error)
      if (officialCache?.data) {
        return { ...officialCache.data, source: 'cache', error: message }
      }
      return { ...builtinOfficialPricing(), error: message }
    } finally {
      officialPending = null
    }
```

</details>

**依据 5 · 源码核查**：[model-catalog.js:165-190](https://github.com/SuLiuCanYing/dsh-billing-statistics/blob/769bf03453a9ee6260d653b9c2642ae43bc984e3/model-catalog.js#L165-L190)

同平台和跨平台参考标记。

<details>
<summary>查看原文（26行）</summary>

```text
export function lookupCatalogModel(catalog, { provider, displayName = '', model }) {
  const models = Array.isArray(catalog?.models) ? catalog.models : []
  const exact = String(model ?? '').trim().toLowerCase()
  const normalized = normalizeModelKey(model)
  if (!exact) return null
  const preferred = providerCandidates(provider, displayName)

  const byExact = (list) => list.find((entry) => entry.id.trim().toLowerCase() === exact)
  const byNormalized = (list) => list.find((entry) => normalizeModelKey(entry.id) === normalized)

  for (const candidate of preferred) {
    const sameProvider = models.filter((entry) => entry.provider === candidate)
    const found = byExact(sameProvider) ?? byNormalized(sameProvider)
    if (found) return { ...found, matchKind: 'provider', reference: false }
  }

  const exactAny = models.filter((entry) => entry.id.trim().toLowerCase() === exact)
  if (exactAny.length > 0) {
    return { ...chooseReference(exactAny, preferred), matchKind: 'reference', reference: true }
  }

  const normalizedAny = models.filter((entry) => normalizeModelKey(entry.id) === normalized)
  if (normalizedAny.length > 0) {
    return { ...chooseReference(normalizedAny, preferred), matchKind: 'reference', reference: true }
  }
  return null
```

</details>

**依据 6 · 源码核查**：[pricing.js:405-438](https://github.com/SuLiuCanYing/dsh-billing-statistics/blob/769bf03453a9ee6260d653b9c2642ae43bc984e3/pricing.js#L405-L438)

规则时区、阶梯、峰时与假日选择。

<details>
<summary>查看原文（34行）</summary>

```text
export function rateAt(rule, at, promptTokens = 0, utcOffsetHours = 8) {
  if (!rule || rule.source === SOURCE_NONE) return { rate: ZERO_RATE, label: '', peak: false }
  // 官方价表可以声明自己的时区（DeepSeek 官方峰时按 UTC 定义）；
  // 其它规则继续跟随插件的 utcOffsetHours。
  const effectiveOffset = normalizeOffsetHours(rule.utcOffsetHours ?? utcOffsetHours)
  const { hour, weekday, dayKey: day } = beijingParts(at, effectiveOffset)
  const holiday = Array.isArray(rule.holidays) && rule.holidays.includes(day)

  // 阶梯价：按输入 token 选档；选完档即视为全天统一价。
  let effective = rule
  const tiers = rule.tiers ?? []
  if (tiers.length > 0) {
    const sorted = [...tiers].sort((a, b) => a.maxPrompt - b.maxPrompt)
    const bucket =
      sorted.find((tier) => !Number.isFinite(tier.maxPrompt) || promptTokens <= tier.maxPrompt) ??
      sorted[sorted.length - 1]
    effective = { ...rule, periods: [], defaultRate: bucket.rate, defaultLabel: bucket.label || '' }
  }

  const weight = (rate) => (rate?.input ?? 0) + (rate?.output ?? 0) + (rate?.cacheRead ?? 0)
  const allWeights = [
    ...(effective.periods ?? []).map((period) => weight(period.rate)),
    ...(effective.defaultRate ? [weight(effective.defaultRate)] : []),
  ]
  const distinct = new Set(allWeights.map((value) => value.toFixed(6)))
  const maxWeight = allWeights.length > 0 ? Math.max(...allWeights) : 0
  // 只有一个价位 = 没有峰谷折扣，按「峰时」记，避免把平价说成谷时。
  const markPeak = (rate) => distinct.size <= 1 || weight(rate) >= maxWeight - 1e-9

  for (const period of effective.periods ?? []) {
    const days = Array.isArray(period.days) ? period.days : null
    if (days && (holiday || !days.includes(weekday))) continue
    if (!(period.ranges ?? []).some(([from, to]) => hour >= from && hour < to)) continue
    return { rate: period.rate, label: period.label || '', peak: markPeak(period.rate) }
```

</details>

**依据 7 · 源码核查**：[usage-store.js:424-439](https://github.com/SuLiuCanYing/dsh-billing-statistics/blob/769bf03453a9ee6260d653b9c2642ae43bc984e3/usage-store.js#L424-L439)

实际计量、调用费用和取整。

<details>
<summary>查看原文（16行）</summary>

```text
    const tokens = normalizeUsage(usage)
    const promptTokens = tokens.inputTokens + tokens.cacheReadTokens + tokens.cacheWriteTokens
    const priced = this.pricer?.priceFor(providerId, modelId, at, promptTokens)
    const rate = normalizeRate(priced?.rate)
    const source = priced?.rule?.source ?? SOURCE_NONE
    const currency = priced?.rule?.currency ?? 'CNY'
    // 按次费：默认只对成功的调用计一次，失败 / 中断按 0 元（可在配置里打开全部计费）。
    const billable = billableCallCount(outcome, this.chargeFailedCalls)
    const cost = roundMoney(
      (tokens.inputTokens * rate.input +
        tokens.outputTokens * rate.output +
        tokens.cacheReadTokens * rate.cacheRead +
        tokens.cacheWriteTokens * rate.cacheWrite) /
        1_000_000 +
        rate.perCall * billable,
    )
```

</details>

#### 缺口

- 本轮未实时读取费率、汇率或官方账单，也没有不同平台的量价对照。
  **影响**：不能把内置金额视为当前真实费率。
  **进一步探讨**：用固定人工费率和有确切用量的测试记录验算，再对齐实际账单。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 聚合、保存、保留期和多实例怎样影响准确性？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

单次调用累加到全局记录、小时、月份。启动时裁剪过期小时桶，月汇总保留。所以能看长期趋势，早期日/小时明细无法由月总量逆推出。价格变化会用当前可用规则按保留的小时桶重算，以小时起点选择峰时；对于跨半点档、费率更改和没有单次原始数据的情况，回算不是重演当时计价。阶梯规则在历史小时重算时跳过，缩短明细保留后只剩月桶的部分不会被重算。

写盘前用短锁，先合并磁盘再以临时文件替换。损坏文件尝试改名保存，备份失败进入只读，写失败仍保留 dirty 供重试。多实例写同一位置用逐字段取大，不能累计同一小时中各进程独立增加的请求，也不保证同一条聚合行各字段来自同一实例的一个观察状态。它偏向避免整段覆盖，不能依赖多开得到完整计费。

#### 证据与依据

**依据 1 · 源码核查**：[usage-store.js:346-373](https://github.com/SuLiuCanYing/dsh-billing-statistics/blob/769bf03453a9ee6260d653b9c2642ae43bc984e3/usage-store.js#L346-L373)

启动裁剪与多实例提示。

<details>
<summary>查看原文（28行）</summary>

```text
      if (error?.code !== 'ENOENT') await this.quarantineBrokenFile(error)
    }
    this.loadedAt = Date.now()
    this.prune()
    // 同一数据目录被两个实例同时打开时，两个进程都各自记账：写盘靠锁互斥，
    // 但计数只能「逐字段取大」合并，所以这里明确告警一次。
    if (!(await this.lockIsStale())) {
      this.logger?.warn?.('llm-usage: 检测到另一个实例正在使用同一数据目录，同时写入的调用可能被少算（建议只开一个窗口）')
    }
  }

  /** 删掉超出保留期的小时桶（月汇总永久保留），再按月汇总重算总计。 */
  prune() {
    const cutoff = dayKeyBefore(this.retainDays - 1, Date.now(), this.utcOffsetHours)
    let removed = 0
    for (const record of this.records.values()) {
      for (const day of Object.keys(record.hours)) {
        if (day < cutoff) {
          delete record.hours[day]
          removed += 1
        }
      }
    }
    if (removed > 0) {
      for (const record of this.records.values()) this.recount(record)
      this.dirty = true
      this.scheduleFlush()
    }
```

</details>

**依据 2 · 源码核查**：[usage-store.js:462-476](https://github.com/SuLiuCanYing/dsh-billing-statistics/blob/769bf03453a9ee6260d653b9c2642ae43bc984e3/usage-store.js#L462-L476)

同一次观测写入小时和月。

<details>
<summary>查看原文（15行）</summary>

```text
    const day = dayKey(at, this.utcOffsetHours)
    const hour = String(beijingParts(at, this.utcOffsetHours).hour).padStart(2, '0')
    const buckets = (record.hours[day] = record.hours[day] ?? {})
    const bucket = (buckets[hour] = buckets[hour] ?? emptyBucket())
    addInto(bucket, delta)
    bucket.cost = roundMoney(bucket.cost)
    bucket.peakCost = roundMoney(bucket.peakCost)

    // 月汇总：与小时桶同一份 delta，长期保留。
    const month = day.slice(0, 7)
    record.months = record.months ?? {}
    const monthly = (record.months[month] = record.months[month] ?? emptyBucket())
    addInto(monthly, delta)
    monthly.cost = roundMoney(monthly.cost)
    monthly.peakCost = roundMoney(monthly.peakCost)
```

</details>

**依据 3 · 源码核查**：[usage-store.js:483-529](https://github.com/SuLiuCanYing/dsh-billing-statistics/blob/769bf03453a9ee6260d653b9c2642ae43bc984e3/usage-store.js#L483-L529)

当前规则按小时回算，跳过阶梯与已裁剪部分。

<details>
<summary>查看原文（47行）</summary>

```text
  /** 价格表变化后，按当前规则重算所有小时桶的花费（阶梯价模型跳过，保留原值）。 */
  reprice(keys = null) {
    if (!this.pricer) return
    let changed = 0
    const trusted = (this.priceTrusted = this.priceTrusted ?? new Set())
    for (const [key, record] of this.records) {
      if (keys && !keys.has(key)) continue
      const rule = this.pricer.resolve(record.provider, record.model)
      // 没价可依的模型保持原值，避免重算时按 0 元把历史花费清掉。
      if (rule.source === SOURCE_NONE) continue
      if (isComplexRule(rule) && (rule.tiers?.length ?? 0) > 0) continue
      let touched = 0
      for (const [day, buckets] of Object.entries(record.hours)) {
        for (const [hour, bucket] of Object.entries(buckets)) {
          if (bucket.tokens.total === 0 && bucket.calls === 0) continue
          const at = Date.parse(`${day}T${hour}:00:00${offsetZone(this.utcOffsetHours)}`)
          if (!Number.isFinite(at)) continue
          const promptTokens = bucket.tokens.input + bucket.tokens.cacheRead + bucket.tokens.cacheWrite
          const picked = rateAt(rule, at, promptTokens, this.utcOffsetHours)
          const rate = normalizeRate(picked.rate)
          // 按次费同样要重算，否则价格同步后纯按次模型的历史花费会被清零。
          const billable = billableCallsOf(bucket, this.chargeFailedCalls)
          const cost = roundMoney(
            (bucket.tokens.input * rate.input +
              bucket.tokens.output * rate.output +
              bucket.tokens.cacheRead * rate.cacheRead +
              bucket.tokens.cacheWrite * rate.cacheWrite) /
              1_000_000 +
              rate.perCall * billable,
          )
          const nextPeak = picked.peak ? cost : 0
          // 月汇总同步调整增量，保证「年 / 全部」和历史小时桶一致；
          // 已被裁剪、只剩月汇总的月份不受影响。
          const monthly = record.months?.[day.slice(0, 7)]
          if (monthly) {
            monthly.cost = roundMoney(monthly.cost + (cost - bucket.cost))
            monthly.peakCost = roundMoney(monthly.peakCost + (nextPeak - (bucket.peakCost ?? 0)))
          }
          bucket.cost = cost
          bucket.peakCost = nextPeak
          touched += 1
        }
      }
      if (touched > 0) {
        this.recount(record)
        record.price = { source: rule.source, currency: rule.currency ?? 'CNY' }
        trusted.add(key)
```

</details>

**依据 4 · 源码核查**：[usage-store.js:101-137](https://github.com/SuLiuCanYing/dsh-billing-statistics/blob/769bf03453a9ee6260d653b9c2642ae43bc984e3/usage-store.js#L101-L137)

逐字段最大值可少计同桶并发。

<details>
<summary>查看原文（37行）</summary>

```text
function mergeBucketsInto(target, incoming, keyPattern) {
  for (const [slot, bucket] of Object.entries(incoming ?? {})) {
    if (!keyPattern.test(slot) || !bucket || typeof bucket !== 'object') continue
    const current = (target[slot] = target[slot] ?? emptyBucket())
    for (const key of ['calls', 'failed', 'aborted', 'cost', 'peakCost']) {
      current[key] = Math.max(current[key] ?? 0, bucket[key] ?? 0)
    }
    current.cost = roundMoney(current.cost)
    current.peakCost = roundMoney(current.peakCost)
    for (const key of ['input', 'output', 'cacheRead', 'cacheWrite', 'reasoning', 'total']) {
      current.tokens[key] = Math.max(current.tokens[key] ?? 0, bucket.tokens?.[key] ?? 0)
    }
    current.tokens.prompt = current.tokens.input + current.tokens.cacheRead + current.tokens.cacheWrite
    current.tokens.total = current.tokens.prompt + current.tokens.output
  }
}

/** 合并另一份记录的小时桶与月桶：逐字段取大（两实例互相覆盖时宁可少算，也不重复计数）。 */
function mergeMaxInto(target, incoming) {
  for (const [day, buckets] of Object.entries(incoming.hours ?? {})) {
    const mine = (target.hours[day] = target.hours[day] ?? {})
    for (const [hour, bucket] of Object.entries(buckets)) {
      const current = (mine[hour] = mine[hour] ?? emptyBucket())
      for (const key of ['calls', 'failed', 'aborted', 'cost', 'peakCost']) {
        current[key] = Math.max(current[key] ?? 0, bucket[key] ?? 0)
      }
      current.cost = roundMoney(current.cost)
      current.peakCost = roundMoney(current.peakCost)
      for (const key of ['input', 'output', 'cacheRead', 'cacheWrite', 'reasoning', 'total']) {
        current.tokens[key] = Math.max(current.tokens[key] ?? 0, bucket.tokens?.[key] ?? 0)
      }
      current.tokens.prompt = current.tokens.input + current.tokens.cacheRead + current.tokens.cacheWrite
      current.tokens.total = current.tokens.prompt + current.tokens.output
    }
  }
  target.months = target.months ?? {}
  mergeBucketsInto(target.months, incoming.months, /^\d{4}-\d{2}$/)
```

</details>

**依据 5 · 源码核查**：[usage-store.js:314-324](https://github.com/SuLiuCanYing/dsh-billing-statistics/blob/769bf03453a9ee6260d653b9c2642ae43bc984e3/usage-store.js#L314-L324)

损坏文件备份失败暂停写入。

<details>
<summary>查看原文（11行）</summary>

```text
  async quarantineBrokenFile(error) {
    const stamp = new Date().toISOString().replace(/[:.]/g, '-')
    const backup = `${this.file}.corrupt-${stamp}`
    try {
      await rename(this.file, backup)
      this.logger?.warn?.(`llm-usage: 历史数据损坏，已备份到 ${backup}，本次按空数据启动：${String(error?.message ?? error)}`)
    } catch (renameError) {
      this.readOnly = true
      this.logger?.error?.(
        `llm-usage: 历史数据损坏且无法备份，已暂停写入以免覆盖原文件；请检查 ${this.file}：${String(renameError?.message ?? renameError)}`,
      )
```

</details>

**依据 6 · 源码核查**：[usage-store.js:553-595](https://github.com/SuLiuCanYing/dsh-billing-statistics/blob/769bf03453a9ee6260d653b9c2642ae43bc984e3/usage-store.js#L553-L595)

锁、写转移与重试。

<details>
<summary>查看原文（43行）</summary>

```text
    this.flushChain = this.flushChain.then(async () => {
      if (!this.dirty) return
      if (this.readOnly) {
        this.dirty = true
        this.lastFlushOk = false
        if (!this.readOnlyWarned) {
          this.readOnlyWarned = true
          this.logger?.warn?.('llm-usage: 数据文件损坏且未能备份，已暂停写盘；修复/移走原文件后重启插件即可恢复')
        }
        return
      }
      this.dirty = false
      let locked = false
      let temporary = ''
      this.lastFlushOk = false
      try {
        locked = await this.acquireLock()
        if (!locked) {
          // 另一个实例正握着锁：这次不写盘，保留脏标记，稍后重试，避免覆盖它刚写入的数据。
          this.dirty = true
          this.scheduleFlush()
          return
        }
        // reset() 必须真的清空：跳过合并，否则盘上旧数据会被并回来。
        if (!this.skipMerge) await this.mergeFromDisk()
        this.skipMerge = false
        // 重算过价格的记录：合并盘上数据后要按合并后的 token 再算一次，
        // 否则盘上的旧价（取大合并）会把刚降下来的花费顶回去。
        if (this.priceTrusted?.size) this.reprice(new Set(this.priceTrusted))
        const payload = {
          version: FILE_VERSION,
          updatedAt: this.updatedAt,
          records: Object.fromEntries(this.records),
        }
        temporary = `${this.file}.tmp-${process.pid}-${Math.random().toString(36).slice(2, 10)}`
        await mkdir(dirname(this.file), { recursive: true })
        await writeFile(temporary, JSON.stringify(payload), 'utf8')
        await rename(temporary, this.file)
        temporary = ''
        this.lastFlushOk = true
        this.priceTrusted?.clear()
      } catch (error) {
        this.dirty = true
```

</details>

#### 缺口

- 未验证同一小时的真实多进程增量、切时区和断电恢复。
  **影响**：不能给出漏记概率或历史一致性保证。
  **进一步探讨**：在可丢弃目录用独立记录回读重开的桶和值。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 报表及账单对齐适用于何种任务，代价怎样？

**研究主题**：效果与总成本、采用判断

#### 完整回答

适合单机用户对同一个平台和同一天排查趋势或核对差距。对齐会从本地 API 读指定日期的聚合；官方数字由用户填入，空项保留无值，显示官方减本地。有任一正差就显示有缺口，即使另一指标出现负差，仍须逐项读差额和官方统计口径。它不拉账户账单，也不提供预算阻断。CSV、HTML 和 PDF 可作为讨论材料，PDF 需要本机中文字体和 pdfkit，失败时选 HTML。

首次投入为安装插件、确认宿主监听及费率和时区；持续成本是账单核对、人工价与数据保留管理。卸载默认不清数据并须留存需审查的账本或报表。作者提到 Windows 11 的宿主验证与源码测试覆盖，未证明本轮 DSH 版本或所有 OS 的行为。仅为查看开销趋势或排查差额时可以试用，财务报销、结算或跨端精确核算仍以实际账单和独立统计为准。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:1154-1168](https://github.com/SuLiuCanYing/dsh-billing-statistics/blob/769bf03453a9ee6260d653b9c2642ae43bc984e3/index.js#L1154-L1168)

对齐路线仅取本地日汇总。

<details>
<summary>查看原文（15行）</summary>

```text
        if (pathname === RECONCILE_PATH) {
          if (request.method !== 'GET') {
            response.writeHead(405, { allow: 'GET' })
            response.end()
            return
          }
          const query = new URL(String(request.url ?? '/'), 'http://localhost').searchParams
          const requested = String(query.get('day') ?? '').trim()
          const day = requested ? parseDay(requested) : todayKey(config)
          if (!day) {
            sendJson(response, 400, { error: 'invalid-day' })
            return
          }
          sendJson(response, 200, { ok: true, ...store.dayTotals(day) })
          return
```

</details>

**依据 2 · 源码核查**：[client.js:2957-2977](https://github.com/SuLiuCanYing/dsh-billing-statistics/blob/769bf03453a9ee6260d653b9c2642ae43bc984e3/client.js#L2957-L2977)

官方数字由前端输入，缺项及状态归纳规则。

<details>
<summary>查看原文（21行）</summary>

```text
      const asNumber = (value) => {
        if (String(value ?? '').trim() === '') return null
        const n = Number(value)
        return Number.isFinite(n) && n >= 0 ? n : null
      }
      const local = data?.providers?.find((entry) => entry.provider === provider) ?? null
      const officialCallsValue = asNumber(officialCalls)
      const officialCostValue = asNumber(officialCost)
      const officialTokensValue = asNumber(officialTokens)
      const deltaCalls = officialCallsValue != null && local ? officialCallsValue - local.calls : null
      const deltaCost = officialCostValue != null && local ? officialCostValue - local.cost : null
      const deltaTokens = officialTokensValue != null && local ? officialTokensValue - local.tokens.total : null
      const hasOfficial = officialCallsValue != null || officialCostValue != null || officialTokensValue != null
      const deltas = [deltaCalls, deltaCost, deltaTokens].filter((value) => value != null)
      const tone = !hasOfficial || !local
        ? ''
        : deltas.some((value) => value > 0.0000001)
          ? 'missing'
          : deltas.some((value) => value < -0.0000001)
            ? 'extra'
            : 'aligned'
```

</details>

**依据 3 · 源码核查**：[client.js:2999-3024](https://github.com/SuLiuCanYing/dsh-billing-statistics/blob/769bf03453a9ee6260d653b9c2642ae43bc984e3/client.js#L2999-L3024)

平台账单差额实际显示，区分本地全部与计费次数。

<details>
<summary>查看原文（26行）</summary>

```text
      const rows = [
        {
          key: 'calls',
          label: t('reconcileCalls'),
          local: local
            ? Number(local.billableCalls) >= 0 && Number(local.billableCalls) !== Number(local.calls)
              ? `${formatInteger(local.calls)}（${t('reconcileBillable', { calls: formatInteger(local.billableCalls) })}）`
              : formatInteger(local.calls)
            : '—',
          official: officialCallsValue != null ? formatInteger(officialCallsValue) : '—',
          delta: signed(deltaCalls, (value) => formatInteger(value)),
        },
        {
          key: 'cost',
          label: t('reconcileCost'),
          local: local ? formatExactCost(local.cost) : '—',
          official: officialCostValue != null ? formatExactCost(officialCostValue) : '—',
          delta: signed(deltaCost, (value) => formatExactCost(value)),
        },
        {
          key: 'tokens',
          label: t('reconcileTokens'),
          local: local ? formatInteger(local.tokens.total) : '—',
          official: officialTokensValue != null ? formatInteger(officialTokensValue) : '—',
          delta: signed(deltaTokens, (value) => formatInteger(value)),
        },
```

</details>

**依据 4 · 源码核查**：[export-report.js:34-43](https://github.com/SuLiuCanYing/dsh-billing-statistics/blob/769bf03453a9ee6260d653b9c2642ae43bc984e3/export-report.js#L34-L43)

HTML 用未定价文字区别零和无价。

<details>
<summary>查看原文（10行）</summary>

```text
function money(value, known) {
  if (!known) return '未定价'
  const n = Number(value)
  if (!Number.isFinite(n)) return '0'
  return n.toFixed(6).replace(/0+$/, '').replace(/\.$/, '') || '0'
}

function sourceLabel(model) {
  const source = model?.price?.source ?? 'none'
  return SOURCE_LABELS[source] ?? '未知'
```

</details>

**依据 5 · 源码核查**：[export-pdf.js:321-332](https://github.com/SuLiuCanYing/dsh-billing-statistics/blob/769bf03453a9ee6260d653b9c2642ae43bc984e3/export-pdf.js#L321-L332)

缺字体或依赖明确报错。

<details>
<summary>查看原文（12行）</summary>

```text
export async function buildPdf(summary, { generatedAt = 0, details = new Map(), detail = true } = {}) {
  const font = findChineseFont()
  if (!font) {
    throw new Error('找不到可用的中文字体；请设置 LLMU_PDF_FONT 指向一个 TrueType 字体文件')
  }

  let PDFDocument
  try {
    const loaded = await import('pdfkit')
    PDFDocument = loaded?.default ?? loaded
  } catch (error) {
    throw new Error(`PDF 依赖不可用：${String(error?.message ?? error)}`)
```

</details>

**依据 6 · 作者声明**：[README.md:21-31](https://github.com/SuLiuCanYing/dsh-billing-statistics/blob/769bf03453a9ee6260d653b9c2642ae43bc984e3/README.md#L21-L31)

作者声明统计、结算、退出和实机范围。

<details>
<summary>查看原文（11行）</summary>

```text
## 说明与边界

`dsh-billing-statistics` 是 DSH 的本地计费账本：把经过 `llm/stream` 的模型调用按平台、模型和小时记下来，用价格表估算花费，并提供报表与官方账单对照。它不接管模型请求，也不替你登录任何平台。

- **统计范围有限**：只记录经过 DSH `llm/stream` 的调用；DSH 未运行、直连 API、其他客户端的请求不在账本里。
- **金额是估算**：按 models.dev、DeepSeek 官方价或你导入的人工价计算；结算以官方账单为准。官方账单对齐需要你手动抄入官方金额，调用次数与 token 可选；插件不抓取账单、不保存账号凭据。
- **不做预算拦截**：没有日/月预算、超额阻断、余额查询或自动充值；它只统计和展示。
- **价格来源会标记**：目录价是参考价，不保证等于平台合同价；匹配不到时用内置参考价或人工价，页面上会标出来。
- **数据只在本机**：写入 `$DSH_HOME/llm-usage-insights/`，没有云同步或多机合并；卸载不会自动删除账本，需要清理时手动删目录。
- **平台范围**：DSH Web UI，`>=0.2.1-rc.5 <0.3.0`，Node.js `>=20`；目前已在 Windows 11 + DSH `0.2.1-rc.5`、`0.2.2-rc.1` 实机验证。
- **PDF 限制**：依赖 `pdfkit`；缺少中文字体时会直接报错，不会静默生成乱码报表。
```

</details>

#### 缺口

- 没有同版实际账单、输出文件或取消链路的复核结果。
  **影响**：试用仅能验证诊断价值，无法证明结算精度。
  **进一步探讨**：比对局部范围内的 DSH 数据与平台真实日期口径，并检查导出内容。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 是否能减少零用量被误认免费或覆盖完整？

**研究主题**：新假设与验证

#### 完整回答

待验证的改动是在本地桶和导出里记录“已观察 usage”“缺失 usage”“费率未知”等来源覆盖条件，把相应数量和费用标记带到单日对齐。当前源码会对成功却没有有效 token 的流写限频日志，也会把没费率的模型列出来，两者信息在不同地方。显式覆盖能帮助操作者先分辨是数据漏记、真正零额，还是没有可用价，再判断差额。

用有明确零 token、缺 usage、有 token 无价和按次收费四类合成回执，与现有 UI/报表比较被误判为免费或完整的比例。如果日志和未定价提示已能使同样用户准确解释差额，或者新增字段让已知与未知混在一起，就不采用这一设计。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:234-243](https://github.com/SuLiuCanYing/dsh-billing-statistics/blob/769bf03453a9ee6260d653b9c2642ae43bc984e3/index.js#L234-L243)

缺 usage 时告警仍继续记录。

<details>
<summary>查看原文（10行）</summary>

```text
      } finally {
        try {
          // 历史数据尚未读完时不能记这一笔，否则 load() 会用盘上旧记录把它覆盖掉。
          await store.whenReady?.()
          if (outcome === 'ok' && !hasTokenUsage(usage)) warnMissingUsage(store, provider, model)
          store.recordCall({ provider, model, outcome, usage: usage ?? undefined })
        } catch (error) {
          // 记账绝不能影响模型调用本身。
          store.logger?.warn?.(`dsh-billing-statistics: 记账失败：${String(error?.message ?? error)}`)
        }
```

</details>

**依据 2 · 源码核查**：[index.js:1041-1061](https://github.com/SuLiuCanYing/dsh-billing-statistics/blob/769bf03453a9ee6260d653b9c2642ae43bc984e3/index.js#L1041-L1061)

报表将未定价做单独清单。

<details>
<summary>查看原文（21行）</summary>

```text
          const summary = store.summary({ days: parseDays(request), year: parseYear(request) })
          const activeModels = store.providerModels()
          // 未定价模型标记出来，页面据此提示「花费只统计已定价的部分」。
          // 用 provider/model 形式，正好可以照抄进配置的 pricing。
          const unpriced = summary.platforms.flatMap((platform) =>
            platform.models
              .filter((model) => model.price.source === SOURCE_NONE)
              .map((model) => `${platform.provider}/${model.model}`),
          )
          const providers = [
            ...new Set([
              ...summary.platforms.map((platform) => platform.provider),
              ...Object.keys(state.manual?.providers ?? {}),
              ...state.providers,
            ]),
          ]
          sendJson(response, 200, {
            ok: true,
            ...summary,
            unpricedModels: unpriced,
            prices: priceReport({
```

</details>

**依据 3 · 源码核查**：[pricing.js:361-381](https://github.com/SuLiuCanYing/dsh-billing-statistics/blob/769bf03453a9ee6260d653b9c2642ae43bc984e3/pricing.js#L361-L381)

无效及缺失的费用输入归一到零。

<details>
<summary>查看原文（21行）</summary>

```text
/** 把 TokenUsage 归一化为零缺失的对象。 */
export function normalizeUsage(usage) {
  const source = usage && typeof usage === 'object' ? usage : {}
  const pick = (...keys) => {
    for (const key of keys) {
      const value = Number(source[key])
      if (Number.isFinite(value) && value > 0) return value
    }
    return 0
  }
  const inputTokens = pick('inputTokens', 'input_tokens')
  const outputTokens = pick('outputTokens', 'output_tokens')
  const totalTokens = pick('totalTokens', 'total_tokens')
  return {
    inputTokens,
    outputTokens,
    totalTokens: totalTokens > 0 ? totalTokens : inputTokens + outputTokens,
    cacheReadTokens: pick('cacheReadTokens', 'cache_read_tokens', 'cache_read_input_tokens'),
    cacheWriteTokens: pick('cacheWriteTokens', 'cache_write_tokens', 'cache_creation_input_tokens'),
    reasoningTokens: pick('reasoningTokens', 'reasoning_tokens'),
  }
```

</details>

#### 缺口

- 没有用户误判零和缺失的观测。
  **影响**：新增覆盖字段的价值尚未验证。
  **进一步探讨**：用同一批合成回执在隔离 profile 进行可用性对照。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
