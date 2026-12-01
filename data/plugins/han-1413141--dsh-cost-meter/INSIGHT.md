# dsh-cost-meter

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[136dd18](https://github.com/Han-1413141/dsh-cost-meter/tree/136dd1851b49c4f41c0904dee1ebd3fe72c69801)

<!-- BEGIN META -->
[![GitHub ★ 775](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=775&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Han-1413141/dsh-cost-meter) [![npm 30d 169,850](https://img.shields.io/static/v1?label=npm+30d&message=169%2C850&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-cost-meter) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-cost-meter)
<!-- END META -->

> **功能**：在 DeepSeek Harness 查看会话与每日模型费用、历史用量和峰谷计价，并可查询订阅额度或供应商余额。

> **亮点**：[Q01](#research-q01) 保留任务到用量、渠道和发起时刻的线索。[Q02](#research-q02) 按渠道分开 API 与订阅参考。[Q03](#research-q03) 给并发账本调整保留可复核的会话归属。

> **主要限制**：[Q01](#research-q01) 未观察到的用量及等量候选会限制归因。[Q02](#research-q02) 本地价表和外部额度都不能替代供应商结算。[Q05](#research-q05) 首次加载与历史回填处于不同阶段。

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
  - [Q01 · 在 DSH 内切换多个模型后，用户能否按会话定位一次用量和金额差异？](#detail-section-11)
  - [Q02 · 为什么本地价表计算、Plan 等价金额和供应商扣款必须分别解释？](#detail-section-12)
  - [Q03 · 账本跨进程合并和旧账修复如何处理日合计有增量但丢会话明细？](#detail-section-13)
  - [Q04 · 核对本地费用时，多账号额度和外部查询要付出什么额外成本？](#detail-section-14)
  - [Q05 · Web 或 Desktop 恢复长会话时，哪些费用可立即看到，如何验收和退出？](#detail-section-15)
  - [Q06 · 代理观测可逆到哪里，怎样让去重结果更具可解释性？](#detail-section-16)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：日常切换供应商或模型，并希望将一次 DSH 任务与本地估算、官方账单差额关联的开发者。

官方用量或账单能确定结算，但不一定按 DSH 所选会话解释。本地日志手工补价可复核，需要每次找会话、渠道和价表。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 会话用量采集 | 把用量跟任务关联 | 依赖宿主流确实传出用量 |
| 分轨估算 | 区分 API 与订阅参考消耗 | 依赖模型及渠道和价表，须对照供应商结算 |
| 账本回填与修复 | 跨重启保留可追溯费用 | 历史材料完整性和写入状态须核实 |
| 额度查询 | 看账号或工作区级余量 | 可选并依赖外部账号和接口 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- |
| 声明范围内 DSH profile、Web 或 Desktop | 界面必需 | 装载宿主服务及客户端 | 用官方工具观察 |
| usage、模型渠道、适用价格 | 本地估算需要 | 按会话与请求估价 | 核对未捕获与未定价，不能宣告免费 |
| 历史会话及可核实日志 | 回填或修复按需 | 查旧账和会话关系 | 只观察当前可见账目 |
| 供应商账号、凭据与服务 | 可选查询需要 | 独立读取额度与余额 | 保留本地功能并改查官方页面 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 开发者固定价表币种与模型渠道 | 先只用本地费用 |
| 试用 | 少量同类调用并保留账单对照 | 会话和日明细可解释 |
| 回读 | 重新打开并检查延后回填 | 不因首屏已有数字就判断历史齐全 |
| 退出 | 停用入口并保留可核实账本 | 授权和外部代理如已使用另核退出 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- |
| 首次 | 测试调用、读取历史和备份，金额未知 | 核对价表、模型、渠道 | 先减少可选接入 |
| 持续 | 本地账本、用量与可选网络，量级未知 | 定期核对异常和价表 | 额度重试按来源 |
| 恢复 | 备份及重读会话 | 区分缺量、跨日与结算差异 | 跨宿主写入恢复耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 本地归因 | 会话和渠道的用量、费率 | 实际收费全覆盖 |
| 历史和账本 | 运行时回填、并发合并、收据与离线核对 | 真实冷启收益和全部故障恢复 |
| 额度 | 可选账号与有过期边界的查询 | 实际端点和权限成效 |

> **思考**：[Q01](#research-q01) 未观察到的用量及等量候选会限制归因。[Q02](#research-q02) 本地价表和外部额度都不能替代供应商结算。[Q05](#research-q05) 首次加载与历史回填处于不同阶段。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 保留任务到用量、渠道和发起时刻的线索。[Q02](#research-q02) 按渠道分开 API 与订阅参考。[Q03](#research-q03) 给并发账本调整保留可复核的会话归属。

前置计费入口与后台历史恢复分离；三方合并在日期调整中保存并发新增调用的归属。可选外部观测的宿主清理与既有进程生命周期不同。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q01](#research-q01) 未观察到的用量及等量候选会限制归因。[Q02](#research-q02) 本地价表和外部额度都不能替代供应商结算。[Q05](#research-q05) 首次加载与历史回填处于不同阶段。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 先固定价表和渠道，用少量任务核对本地与支付端。[Q03](#research-q03) 任何旧账修复先看预览并备份；额外授权与代理在需求已确认后另行核对。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持用量捕获、定价分类、账本修复和 GUI 回填调度。所有实际账单、相同任务成本对照及假设均待验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、scripts/build.mjs、lib/billing-stream.js、lib/index.js、lib/usage-dedup.js、lib/pricing.js、lib/plan-billing.js、lib/store.js、lib/ledger-persistence.js、lib/backfill.js、lib/query-accounts.js、lib/opendesign.js、package.json、src/bootstrap.js、lib/gui-startup.js、lib/billion-context-auto.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：静态核查根包、主流、价格、账本、GUI、代表额度和代理释放。没有执行宿主、供应商接口、账本修复或全量适配测试。
- 下一步：以同一模型和价表运行小样本，对照成功、取消、转发及后台调用的独立观测。另在临时账本比较并发修订、补账、重启前后明细、日合计和模型合计。

**分析版本**

- **仓库**：[Han-1413141/dsh-cost-meter](https://github.com/Han-1413141/dsh-cost-meter)
- **版本号**：1.9.100（[固定提交 136dd18](https://github.com/Han-1413141/dsh-cost-meter/tree/136dd1851b49c4f41c0904dee1ebd3fe72c69801)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q06](#research-q06) 将稳定调用 ID、包装父关系与未观测状态明确记入账本，可试验是否降低重复归并及对账时间。需验证旧宿主降级。

以同一模型和价表运行小样本，对照成功、取消、转发及后台调用的独立观测。另在临时账本比较并发修订、补账、重启前后明细、日合计和模型合计。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 388 | 18018 | — | — | 423073 |
| .js | source | 207 | 57590 | 49576 | 7275 | — |
| .mjs | source | 14 | 1131 | 940 | 182 | — |
| .mjs | test | 287 | 48756 | 44894 | 2794 | — |
| .mjs | example | 6 | 263 | 230 | 28 | — |
| .md | example | 1 | 21 | — | — | 175 |
| .js | example | 1 | 3 | 3 | 0 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-01），可前往 [GitHub Issues](https://github.com/Han-1413141/dsh-cost-meter/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断多模型 DSH 开发者能否用本地用量数据定位会话预算和账单差异，核清实时覆盖、钱账、历史、额度与退出边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 在 DSH 内切换多个模型后，用户能否按会话定位一次用量和金额差异？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

日常用多个模型的人可以将会话费用放在回复和会话旁，再与供应商汇总核对。插件从宿主流保留 usage，用请求发起时间和渠道送入本地账本，并将事件交给调用者。流在取消时尝试向下游传递 return，取消前未返回的 usage 不会自动形成完整用量。嵌套调用在消费上下文中会透传；部分早发起的包装调用另外以会话、模型和用量桶做窗口归并。这个窗口用于识别转发对，不是全局账单唯一标识，等量多请求仍可能不可区分。没有会话身份的调用能进汇总，却无法归到同一会话明细。相比单看支付端按资源汇总，增量是同一任务的本地成因线索；合格结果要能说明所见行、价表和缺口，不把未捕获用量当免费。

#### 证据与依据

**依据 1 · 源码核查**：[lib/billing-stream.js:41-74](https://github.com/Han-1413141/dsh-cost-meter/blob/136dd1851b49c4f41c0904dee1ebd3fe72c69801/lib/billing-stream.js#L41-L74)

按发起时刻和流上下文采集 usage，保持透传。

<details>
<summary>查看原文（34行）</summary>

```text
export function createLlmStreamBilling({ account, now = Date.now, bridge, activity }) {
  return (options, next) => {
    const downstream = next()
    // 嵌套内层(包装路由在上层计费流的消费上下文中再发起的 llm/stream):
    // 外层已记账,透传下游流,不再包裹。
    if (llmStreamDepth.getStore() !== undefined) return downstream
    // 峰谷档位按「请求发起」时刻判定:一次流式调用可能跨峰谷边界整点,
    // 按完成时刻归档会把数分钟前发起的请求算进另一个峰位(官方口径为
    // 请求侧计时;实测跨点分歧可达分毛级)。瀑布分发即请求发起时刻。
    const startedAtMs = now()
    const proxy = bridge?.createScope(options, startedAtMs)
    return (async function* costMeterStream() {
      let usage = null
      let responseModel = ''
      const release = activity?.enter(options?.sessionId)
      let iterator
      let completed = false
      try {
        iterator = downstream[Symbol.asyncIterator]()
        for (;;) {
          // 在深度标记内拉取下游:下游适配器(modlens 等)体内再发起的
          // ctx.llm.stream() 同步瀑布分发继承 depth=1,其监听器判定为嵌套。
          const result = await llmStreamDepth.run(1, () => proxy ? proxy.run(() => iterator.next()) : iterator.next())
          if (result.done) break
          const chunk = result.value
          if (chunk !== null && chunk !== undefined && chunk.type === 'usage' && chunk.usage != null) {
            usage = chunk.usage
            proxy?.observe(usage)
          } else if (chunk !== null && chunk !== undefined && chunk.type === 'finish') {
            const candidate = responseModelOfReplayState(chunk.replayState)
            if (candidate) responseModel = candidate
          }
          yield chunk
        }
```

</details>

**依据 2 · 源码核查**：[lib/billing-stream.js:81-98](https://github.com/Han-1413141/dsh-cost-meter/blob/136dd1851b49c4f41c0904dee1ebd3fe72c69801/lib/billing-stream.js#L81-L98)

尝试取消，若已捕获且无需桥接才调用计费。

<details>
<summary>查看原文（18行）</summary>

```text
      } finally {
        // 手写 for(;;) 不具备 for-await 的自动关闭语义:消费方提前中断(break/
        // return/throw)时必须显式向下游传播 return(),否则上游 HTTP 流会继续
        // 跑完(供应商照常计满 token,usage 块却无人读取),socket 悬挂泄漏。
        if (!completed) {
          try {
            await iterator?.return?.()
          } catch {}
        }
        release?.()
        const covered = proxy ? await proxy.finish(usage) : false
        if (usage !== null && !covered) {
          try {
            account(usage, options?.model, options?.sessionId, startedAtMs, options?.provider, responseModel || undefined)
          } catch (error) {
            console.warn(`[dsh-cost-meter] 计费失败: ${String(error)}`)
          }
        }
```

</details>

**依据 3 · 源码核查**：[lib/index.js:4634-4657](https://github.com/Han-1413141/dsh-cost-meter/blob/136dd1851b49c4f41c0904dee1ebd3fe72c69801/lib/index.js#L4634-L4657)

会话空缺进入汇总，五个用量桶送入去重后入账。

<details>
<summary>查看原文（24行）</summary>

```text
  const usageDeduper = createUsageDeduper()
  // 记忆插件等可创建隔离的 llm 服务；账本是全局观察者，须跨服务作用域接收用量。
  // 子会话仍按自己的 sessionId 入账；无 sessionId 的后台调用只进入日/月总计。
  const billionContext = installBillionContextBilling(ctx, ledger)
  const billStream = createLlmStreamBilling({
    activity: contextActivity(ctx),
    bridge: billionContext,
    account: (usage, model, sessionId, atMs, provider, responseModel) => {
      const buckets = {
        input: usage.inputTokens ?? 0,
        output: usage.outputTokens ?? 0,
        cacheRead: usage.cacheReadTokens ?? 0,
        cacheWrite: usage.cacheWriteTokens ?? 0,
        reasoning: usage.reasoningTokens ?? 0,
      }
      // 非字符串 provider(个别路由 header 配置异常,日志渲染为 [object Object])
      // 在去重器内归一为空串,由账本按缺省渠道处理,避免脏键。
      const dedupProvider = typeof provider === 'string' && isWrapperProviderId(provider)
        ? (wrapperUpstreamProvider(provider) ?? provider) : provider
      if (responseModel) model = resolveAccountBilling(ledger, dedupProvider, model, responseModel, buckets, atMs, sessionId).modelId
      const effective = usageDeduper.admit(sessionId, model, provider, buckets, atMs)
      if (effective === null) return
      ledger.account(buckets, model, sessionId, atMs, effective, undefined, undefined, responseModel)
    },
```

</details>

**依据 4 · 源码核查**：[lib/usage-dedup.js:92-125](https://github.com/Han-1413141/dsh-cost-meter/blob/136dd1851b49c4f41c0904dee1ebd3fe72c69801/lib/usage-dedup.js#L92-L125)

比较包装与非包装的对应指纹及窗口。

<details>
<summary>查看原文（34行）</summary>

```text
    admit(sessionId, model, provider, buckets, atMs) {
      const prov = typeof provider === 'string' ? provider : ''
      const wrapped = isWrapperProviderId(prov)
      const effective = wrapped ? (wrapperUpstreamProvider(prov) ?? prov) : prov
      const key = typeof sessionId === 'string' && sessionId.length > 0 ? sessionId : ''
      const t = Number.isFinite(atMs) && atMs > 0 ? atMs : now()
      const clock = now()
      const fp = usageFingerprint(model, buckets, effective)
      let entry = sessions.get(key)
      if (entry === undefined) {
        entry = { plain: new Map(), remapped: new Map() }
        sessions.set(key, entry)
      }
      sweep(entry.plain, clock)
      sweep(entry.remapped, clock)
      const book = wrapped ? entry.remapped : entry.plain
      // 包装样本与普通样本、改挂样本都互斥;普通样本只与改挂样本互斥。
      const matches = source => source.get(fp)?.some(row => Math.abs(t - row.at) <= windowMs) === true
      if (wrapped ? (matches(entry.plain) || matches(entry.remapped)) : matches(entry.remapped)) {
        return null
      }
      book.set(fp, [...(book.get(fp) ?? []), { at: t, seen: clock }].slice(-maxEntries))
      sessions.delete(key); sessions.set(key, entry)
      pruneIfNeeded(clock)
      while (sessions.size > 4096) sessions.delete(sessions.keys().next().value)
      while ([...book.values()].reduce((sum, rows) => sum + rows.length, 0) > maxEntries) {
        // 容量护栏:淘汰最旧条目(窗口语义只关心最近的转发对)。
        let oldestFp = null
        let oldestAt = Infinity
        for (const [candidateFp, observations] of book) {
          const at = observations[0].seen
          if (at < oldestAt) { oldestAt = at; oldestFp = candidateFp }
        }
        if (oldestFp !== null) {
```

</details>

#### 缺口

- 供应商实际收费但宿主未观察到的比例未知。
  **影响**：作为结算依据会低估或混同部分调用。
  **进一步探讨**：对同渠道成功、提前取消与包装调用按独立请求记录核对。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 为什么本地价表计算、Plan 等价金额和供应商扣款必须分别解释？

**研究主题**：功能与机制、缺陷与关键质疑、贡献与相对优势

#### 完整回答

成本依赖模型与渠道匹配、请求发起时刻、币种和已捕获的输入、输出、推理及缓存桶。长上下文按每次输入及缓存量判断，不能用日总量恢复各调用档位。人民币价表还可折算入账，汇率不可用时的回退只维持数值可计算，不能保证结算准确。Plan 分类先看模型与渠道的手动覆盖，明确识别的 Trae 订阅路由可在没有成功额度快照时归为计划；专用的官方网络请求费有独立路径。对账时将 API 现金轨、订阅估算和供应商真实结算分别记录，这样价表不匹配或无实际收费证据不会被静默解释为账单相等。

#### 证据与依据

**依据 1 · 源码核查**：[lib/pricing.js:1473-1491](https://github.com/Han-1413141/dsh-cost-meter/blob/136dd1851b49c4f41c0904dee1ebd3fe72c69801/lib/pricing.js#L1473-L1491)

按各用量桶和单次调用阈值计价。

<details>
<summary>查看原文（19行）</summary>

```text
export function costOf(tokens, entry, atMs, peak) {
  let tier = tierFor(entry, atMs, peak)
  const amount = value => { const n = Number(value); return Number.isFinite(n) && n > 0 ? n : 0 }
  const input = amount(tokens?.input)
  const output = amount(tokens?.output)
  const cacheRead = amount(tokens?.cacheRead)
  const cacheWrite = amount(tokens?.cacheWrite)
  const reasoning = amount(tokens?.reasoning)
  // 宿主的 input/cacheRead/cacheWrite 是互斥桶；输入长度包含缓存，输出不参与阈值。
  // 此处必须传单次调用，日/会话聚合无法还原每次请求的上下文档位。
  if (tier.longContext && input + cacheRead + cacheWrite > tier.longContext.aboveInputTokens) tier = tier.longContext
  const reasoningPrice = typeof tier.reasoning === 'number' ? tier.reasoning : 0
  const cost = (input * tier.cacheMiss
    + output * tier.output
    + cacheRead * tier.cacheHit
    + cacheWrite * (tier.cacheWrite ?? tier.cacheHit)
    + reasoning * reasoningPrice) / 1_000_000
  // 终值防护:档位字段缺失/非法导致的 NaN/Infinity 与负值一律按 0 入账。
  return Number.isFinite(cost) && cost > 0 ? cost : 0
```

</details>

**依据 2 · 源码核查**：[lib/pricing.js:1505-1509](https://github.com/Han-1413141/dsh-cost-meter/blob/136dd1851b49c4f41c0904dee1ebd3fe72c69801/lib/pricing.js#L1505-L1509)

人民币入账折算具有无法用汇率时的数值回退。

```text
export function usdFromCost(cost, currency, exchangeRate) {
  const value = Math.max(0, Number(cost) || 0)
  if (currency !== 'CNY') return value
  const rate = Number(exchangeRate)
  return value / (Number.isFinite(rate) && rate > 0 ? rate : 1)
```

**依据 3 · 源码核查**：[lib/plan-billing.js:183-211](https://github.com/Han-1413141/dsh-cost-meter/blob/136dd1851b49c4f41c0904dee1ebd3fe72c69801/lib/plan-billing.js#L183-L211)

模型及渠道覆盖、Trae 订阅识别和 API 兜底顺序。

<details>
<summary>查看原文（29行）</summary>

```text
export function billingClassOf(provider, modelId, planBilling, enabledPlans, prices) {
  // Official web request fees always draw from the API wallet, independently of model plans.
  if (isWebRequestModel(provider, modelId)) return 'api'
  let planId = planProviderIdOf(provider, planBilling, modelId)
  if (planId === null && isRoutedThirdPartyCall(provider, modelId, prices)) planId = 'go'
  const models = planBilling?.models
  if (models !== null && typeof models === 'object') {
    const direct = models[`${provider}:${modelId}`]
    if (direct === 'plan' || direct === 'api') return direct
    if (planId !== null) {
      const canonical = models[`${planId}:${modelId}`]
      if (canonical === 'plan' || canonical === 'api') return canonical
    }
  }
  const providers = planBilling?.providers
  for (const id of [provider, planId]) {
    if (id == null) continue
    const configured = providers?.[id]
    if (configured === 'plan' || configured === 'api') return configured
  }
  if (planId === null) return 'api'
  const route = routedPlanProvider(provider, modelId)
  const subscriptionProvider = route?.id === planId ? route.provider : provider
  // Explicit subscription routes do not depend on an earlier quota-query snapshot.
  if (planId === 'go' && /^(?:llm-)?(?:dsh-opencode-go|opencode-go(?:-plus)?)$/i.test(String(subscriptionProvider).trim())) return 'plan'
  if (planId === 'trae' && /^(?:llm-)?(?:trae(?:-cn|-global|-enterprise)?|dsh-connect-trae)$/i.test(String(subscriptionProvider).trim())) return 'plan'
  if (planId === 'kimi' && /^(?:llm-)?kimi-coding(?:-plan)?$/i.test(String(subscriptionProvider).trim())) return 'plan'
  if (planId === 'minimax' && /^(?:llm-)?minimax-(?:m-?plan|token-plan)$/i.test(String(subscriptionProvider).trim())) return 'plan'
  return enabledPlans instanceof Set && enabledPlans.has(planId) ? 'plan' : 'api'
```

</details>

#### 缺口

- 地区促销、合同价、折算和订阅实际扣减未逐家核验。
  **影响**：估算用于比较与排查，不能代替最终费用收据。
  **进一步探讨**：固定模型、路径及价表，在相同时间窗分别比对三类数据。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 账本跨进程合并和旧账修复如何处理日合计有增量但丢会话明细？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

后台写入生成事务 ID，工作线程即使写后没有回报，宿主可回读同一个文件中的收据判断提交，锁竞争也有单独处理路径。日期修订与另一宿主新增调用并发时，合并先按基线处理日合计及模型增量，再对一个分支删会话、另一分支继续增加的情况保留该会话及其新增模型明细，随后用最终会话增量重新校正总量。设计意在防止新调用在汇总有值而所有者消失。已存在的错账另走离线修复入口；预览要和原始会话记录及备份核对，不能把仅有汇总差异当作可安全扣除的依据。与普通追加文件比，事务回执和三方归属对持久追查有增量，仍需要故障注入验证。

#### 证据与依据

**依据 1 · 源码核查**：[lib/store.js:2791-2815](https://github.com/Han-1413141/dsh-cost-meter/blob/136dd1851b49c4f41c0904dee1ebd3fe72c69801/lib/store.js#L2791-L2815)

后台事务丢回报后读回执，锁忙会另行调度。

<details>
<summary>查看原文（25行）</summary>

```text
  flushAsync() {
    if (this.backgroundWrite) return this.backgroundWrite.promise
    if (this.closed || !this.pendingWrite) return Promise.resolve()
    if (this.backgroundWriteDisabled) { this.flush(); return Promise.resolve() }
    advancePricingHistory(this.pricingHistory, this.config)
    const local = this.snapshot(), accounts = this.pendingAccounts, accountCount = accounts.length
    const repairs = this.pendingPlanHourRepairs, repairCount = repairs.length, generation = this.writeGeneration
    const transactionId = randomUUID()
    try {
      this.backgroundWrite = this.startWrite({ path: this.path, base: this.writeBase, local, transactionId, now: Date.now(),
        pending: accounts.slice(), repairs: repairs.slice(), revision: this.diskRevision, backupHistory: this.legacyPricingHistory }, result => {
        this.backgroundWrite = null
        if (result.error) {
          // A worker may commit successfully and exit before its acknowledgement.
          // The receipt is part of the same atomic file, so replay cannot double-charge.
          let committed
          try { committed = this.readDiskSnapshot() } catch {}
          if (cleanWriteReceipts(committed?.writeReceipts).includes(transactionId)) result = { merged: committed, revision: diskRevisionOf(this.path) }
          else {
            // Another host holding the lock is temporary contention, not a broken worker.
            if (result.error.code === 'EBUSY') { if (!this.closed) this.scheduleWrite() }
            else this.fallbackWrite(result.error)
            return
          }
        }
```

</details>

**依据 2 · 源码核查**：[lib/ledger-persistence.js:289-310](https://github.com/Han-1413141/dsh-cost-meter/blob/136dd1851b49c4f41c0904dee1ebd3fe72c69801/lib/ledger-persistence.js#L289-L310)

基线、当前与存盘记录三方合并，单独维护日与模型合计。

<details>
<summary>查看原文（22行）</summary>

```text
function mergeDays(base, local, disk) {
  const out = {}
  for (const date of new Set([...Object.keys(local), ...Object.keys(disk)])) {
    if (!safe(date)) continue
    const b = base[date], l = local[date], d = disk[date]
    // A local row untouched since the baseline may still carry frozen FX amounts
    // backfilled in memory only; adopt the disk row but merge that backfill in.
    if (equalWithoutFrozen(b, l)) { if (d !== undefined) out[date] = mergeFrozenRow(clone(d), b, l); continue }
    if (!l || !d) { if (l) out[date] = clone(l); continue }
    if (equal(l, d)) { out[date] = clone(d); continue }
    const merged = merge(b, l, d, true)
    const bs = sessionMap(b), ls = sessionMap(l), ds = sessionMap(d)
    const sessions = merge(bs, ls, ds, true)
    // Rebase aggregate deltas instead of rebuilding totals from the retained
    // sessions. Identical numbers can describe different imported sessions.
    const totals = (base, local, disk) => Object.fromEntries(fields.map(key => [key,
      (disk?.[key] ?? 0) + (local?.[key] ?? 0) - (base?.[key] ?? 0)]))
    Object.assign(merged, totals(b, l, d))
    merged.byProviderModel = {}
    for (const key of new Set([...Object.keys(b?.byProviderModel ?? {}), ...Object.keys(l.byProviderModel ?? {}), ...Object.keys(d.byProviderModel ?? {})])) {
      if (safe(key)) merged.byProviderModel[key] = totals(b?.byProviderModel?.[key], l.byProviderModel?.[key], d.byProviderModel?.[key])
    }
```

</details>

**依据 3 · 源码核查**：[lib/ledger-persistence.js:311-342](https://github.com/Han-1413141/dsh-cost-meter/blob/136dd1851b49c4f41c0904dee1ebd3fe72c69801/lib/ledger-persistence.js#L311-L342)

删除分支与新增分支同时变化时保留新增会话并重新校准合计。

<details>
<summary>查看原文（32行）</summary>

```text
    // A date repair may remove a session while another host adds calls to
    // it. Keep those new calls on the original date, with their model rows.
    // Otherwise the day keeps the numeric delta but loses its session owner.
    for (const id of new Set([...Object.keys(bs), ...Object.keys(ls)])) {
      const before = bs[id], left = ls[id], right = ds[id]
      if (equal(before, left) || equal(before, right)) continue
      if (before && Boolean(left) !== Boolean(right)) {
        const surviving = left ?? right
        const added = rowDelta(surviving, before)
        if (added.calls > 0) {
          const models = {}
          for (const [key, bucket] of Object.entries(surviving.byProviderModel ?? {})) {
            const delta = rowDelta(bucket, before.byProviderModel?.[key])
            if (delta.calls > 0) models[key] = delta
          }
          sessions[id] = { ...surviving, ...added, byProviderModel: models }
        } else delete sessions[id]
      }
      // Replace both branches' session deltas with the single merged delta.
      // Aggregate-only usage outside those sessions remains in the totals.
      const retained = sessions[id]
      const reconcile = (target, baseRow, localRow, diskRow, mergedRow) => {
        for (const field of fields) target[field] += (mergedRow?.[field] ?? 0) + (baseRow?.[field] ?? 0)
          - (localRow?.[field] ?? 0) - (diskRow?.[field] ?? 0)
      }
      reconcile(merged, before, left, right, retained)
      const keys = new Set([before, left, right].flatMap(row => Object.keys(row?.byProviderModel ?? {})))
      for (const key of keys) {
        if (safe(key) && merged.byProviderModel[key]) reconcile(merged.byProviderModel[key],
          before?.byProviderModel?.[key], left?.byProviderModel?.[key], right?.byProviderModel?.[key], retained?.byProviderModel?.[key])
      }
    }
```

</details>

**依据 4 · 源码核查**：[lib/backfill.js:1152-1177](https://github.com/Han-1413141/dsh-cost-meter/blob/136dd1851b49c4f41c0904dee1ebd3fe72c69801/lib/backfill.js#L1152-L1177)

离线修复针对指定日期和模型，需有可比较会话材料。

<details>
<summary>查看原文（26行）</summary>

```text
export async function repairDailyModelRemainder(path, sessionsRoot, { date, model, apply = false }) {
  if (!/^\d{4}-\d{2}-\d{2}$/.test(date) || !Number.isFinite(Date.parse(date))
    || new Date(date).toISOString().slice(0, 10) !== date) throw Error('请指定有效的 --date YYYY-MM-DD')
  if (typeof model !== 'string' || !/^.+:.+$/.test(model)) throw Error('请指定 --model provider:model')
  const before = readLedger(path)
  const day = before?.days?.[date], bucket = day?.byProviderModel?.[model]
  if (!bucket || !Array.isArray(day.sessions)) throw Error('指定日期或模型没有账本记录')
  const ledger = new Ledger(sanitizeConfig(before.config), structuredClone(before.days), path, before.migrations, before)
  const logged = new Map(), dates = new Set([date])
  const logs = listSessionLogFiles(sessionsRoot, null, false, true)
  for (const file of logs) {
    const records = await readSessionRecordsAsync(file, { strict: true })
    const replay = replaySessionRecords(records, ledger.config, dates)
    if (!replay.sessionId) throw Error('会话日志缺少会话 ID')
    const usage = replay.days[date]?.[model]
    if (!usage?.calls) continue
    if (logged.has(replay.sessionId)) throw Error('多个日志包含同一会话的用量')
    logged.set(replay.sessionId, usage)
  }
  const sessionBuckets = []
  for (const row of day.sessions) {
    const saved = row.byProviderModel?.[model]
    if (!saved?.calls) continue
    if (!logged.has(row.id) || !equalRecorded(saved, logged.get(row.id), usageFields)) throw Error('会话用量与日志不一致，账本未修改')
    logged.delete(row.id)
    sessionBuckets.push(saved)
```

</details>

**依据 5 · 源码核查**：[lib/backfill.js:1180-1209](https://github.com/Han-1413141/dsh-cost-meter/blob/136dd1851b49c4f41c0904dee1ebd3fe72c69801/lib/backfill.js#L1180-L1209)

生成修复结果，实际更改需显式应用并锁内备份和复核。

<details>
<summary>查看原文（30行）</summary>

```text
  const retained = {}, removed = {}
  for (const field of recordedFields) {
    if (FX_FIELDS.includes(field) && !(field in bucket) && !sessionBuckets.some(row => field in row)) continue
    const value = row => field === 'apiCost' ? row.apiCost ?? row.cost : row[field] ?? (usageFields.includes(field) ? 0 : NaN)
    const checked = row => {
      const n = value(row)
      if (!Number.isFinite(n) || n < 0) throw Error('账本字段不完整：' + field)
      return n
    }
    retained[field] = sessionBuckets.reduce((sum, row) => sum + checked(row), 0)
    if (retained[field] > checked(bucket) && !equalRecorded(retained, bucket, [field])) throw Error('会话合计超过日账模型用量')
    removed[field] = Math.max(0, checked(bucket) - retained[field])
    const remaining = checked(day) - removed[field]
    const assigned = day.sessions.reduce((sum, row) => sum + checked(row), 0)
    if (remaining < assigned && !equalRecorded({ [field]: remaining }, { [field]: assigned }, [field])) throw Error('日合计不足以扣除该模型差额')
  }
  const result = { date, model, beforeCalls: bucket.calls, afterCalls: retained.calls, removed, applied: false }
  if (!apply || !removed.calls) return result
  return withLedgerLock(path, () => {
    const current = readLedger(path)
    if (!isDeepStrictEqual(current?.days?.[date], day) || !isDeepStrictEqual(current.historyReset, before.historyReset)) {
      throw Error('核对日志期间账本已变化，请重新运行')
    }
    const backup = path + '.before-issue-620-' + randomUUID() + '.json'
    copyFileSync(path, backup, constants.COPYFILE_EXCL)
    Object.assign(current.days[date].byProviderModel[model], retained)
    subtractRecorded(current.days[date], removed)
    if (current.balanceRef?.date === date) current.balanceRef = null
    writeDurableJson(path, current)
    return { ...result, applied: true, backup }
```

</details>

#### 缺口

- 未实际执行双宿主的同日写入、跨日期修订与中断。
  **影响**：无法衡量恢复算法在所有布局和旧账本形态中的正确率。
  **进一步探讨**：在临时账本中运行可控的并发更改并逐项核对重启后日、会话和模型。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 核对本地费用时，多账号额度和外部查询要付出什么额外成本？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、效果与总成本

#### 完整回答

额度和余额依赖可选来源，与 DSH 已捕获用量不同。命名账号选择绑定具体凭据引用，失效监听可撤销对应槽的查询缓存，以免展示换号前的状态。OpenDesign 提供工作区级查询，限制等待和响应体，仍依赖服务可达及正确的凭据和权限。多账号能帮助人区分组织与个人资源，但本地配置只能声明来源及账户，不能证明该供应商余额变化与具体请求一一对应。只对本地会话估算时应省去多余授权，额度显示异常优先从供应商页面校验。授权、定期核对、错误重试和退出时回收账号的时间没有实测。

#### 证据与依据

**依据 1 · 源码核查**：[lib/query-accounts.js:34-44](https://github.com/Han-1413141/dsh-cost-meter/blob/136dd1851b49c4f41c0904dee1ebd3fe72c69801/lib/query-accounts.js#L34-L44)

从账号选择和具体凭据字段导出匹配引用。

<details>
<summary>查看原文（11行）</summary>

```text
export const queryAccountSource = target => target.replace(/\.(ak|sk)$/, '')
export const selectedQueryAccount = (config, source) => config?.queryAccounts?.[source]?.selected ?? 'default'
export function queryAccountTarget(config, target, defaultRef) {
  if (typeof target !== 'string') return null
  const [base, explicit, extra] = target.split('@'), source = queryAccountSource(base)
  const legacy = defaultRef(base)
  if (!legacy || extra !== undefined || (explicit !== undefined && !QUERY_ACCOUNT_SOURCES.includes(source))) return null
  const id = explicit ?? selectedQueryAccount(config, source)
  if (id !== 'default' && (!validId(id) || !config?.queryAccounts?.[source]?.accounts?.some(row => row.id === id))) return null
  return { base, source, id, ref: id === 'default' ? legacy : 'DSH_COST_METER_ACCOUNT_' + base.replace(/[^a-z0-9]/gi, '_').toUpperCase() + '_' + id.replaceAll('-', '_').toUpperCase() }
}
```

</details>

**依据 2 · 源码核查**：[lib/index.js:1984-2003](https://github.com/Han-1413141/dsh-cost-meter/blob/136dd1851b49c4f41c0904dee1ebd3fe72c69801/lib/index.js#L1984-L2003)

按账号槽与引用变化取消缓存请求。

<details>
<summary>查看原文（20行）</summary>

```text
  // 只观察公开生命周期事件,不读取 grant 或 getPlatformSession 中的 token。
  ctx.on('credentials/reference-updated', ref => {
    const goAccount = queryAccountTarget(ledger.config, 'goQuota', secretRefOf)
    if (ref === goAccount?.ref || goAccount?.id === 'default' && goRoutes(ctx).refs.includes(ref)) resetQueryCache('goQuota')
    if (String(ref).startsWith('DSH_COST_METER_ACCOUNT_BALANCE_') || ref === 'DEEPSEEK_BALANCE_API_KEY') balanceAccounts.reset()
    const selected = queryAccountTarget(ledger.config, 'balance', secretRefOf)
    if (ref === selected?.ref || usesModelBalanceRoute() && ref === balanceRoute.apiKeyEnv) invalidateAccountBalance()
    for (const [slot, cache] of extraPlanCaches) {
      const [id, accountId] = slot.split('@'), source = id === 'go' ? 'goQuota' : 'codingPlans.' + id
      const bases = id === 'volcengine' ? [source + '.ak', source + '.sk'] : [source]
      if (bases.some(base => queryAccountTarget(ledger.config, base + '@' + accountId, secretRefOf)?.ref === ref)
        || accountId === 'default' && (CODING_PLAN_PROVIDERS[id]?.credentialEnvs?.includes(ref) || id === 'go' && ref === secretRefOf('goQuota'))) {
        cache.controller.abort(); extraPlanCaches.delete(slot); queryEpoch++
      }
    }
    const zai = queryAccountTarget(ledger.config, 'codingPlans.zai', secretRefOf)
    if (ref === zai?.ref || zai?.id === 'default' && CODING_PLAN_PROVIDERS.zai.credentialEnvs.includes(ref)) {
      resetQueryCache('codingPlans.zai')
    }
  })
```

</details>

**依据 3 · 源码核查**：[lib/opendesign.js:114-151](https://github.com/Han-1413141/dsh-cost-meter/blob/136dd1851b49c4f41c0904dee1ebd3fe72c69801/lib/opendesign.js#L114-L151)

带独立取消控制器，限制请求及回读体。

<details>
<summary>查看原文（38行）</summary>

```text
export async function queryOpenDesignQuota(key, locale, t, { workspaceId, signal, fetchImpl } = {}) {
  const zh = locale === 'zh', auth = normalizeOpenDesignCredential(key)
  let workspace = normalizeOpenDesignWorkspace(workspaceId)
  if (!auth) throw queryError(zh
    ? 'OpenDesign：请填写网页请求的完整 Cookie 或 Control Key，不能使用推理 API Key。'
    : 'OpenDesign: paste the complete browser request Cookie or a Control Key, not an inference API key.', true, OPEN_DESIGN_QUOTA_FAILURES.invalidRequest)
  if (workspace === null || !workspace && !auth.cookie) throw queryError(zh ? 'OpenDesign：请先填写工作区 ID。' : 'OpenDesign: configure a workspace ID first.', true, OPEN_DESIGN_QUOTA_FAILURES.invalidRequest)
  const controller = new AbortController(), combined = signal ? AbortSignal.any([signal, controller.signal]) : controller.signal
  combined.throwIfAborted()
  const timer = setTimeout(() => controller.abort(queryError(zh ? 'OpenDesign：额度查询超时，请重试。' : 'OpenDesign: quota request timed out. Try again.', false, OPEN_DESIGN_QUOTA_FAILURES.network)), 15000)
  timer.unref?.()
  let onAbort
  const cancelled = new Promise((_, reject) => {
    onAbort = () => reject(combined.reason)
    combined.addEventListener('abort', onAbort, { once: true })
  })
  let prefix = OPENDESIGN_API + '/workspaces'
  // The preflight and wallet routes accept a Control Key without a browser cookie.
  // Read both sides independently and only fail
  // when both fail; a single 401 must never discard the other side's valid answer.
  const read = async (path, side) => {
    const url = prefix + path
    let response
    try {
      response = await Promise.race([cancelled, fetchWithRetry(url, { method: 'GET', redirect: 'error', signal: combined,
        headers: { accept: 'application/json', ...auth, ...(workspace ? { 'x-vela-workspace-id': workspace } : {}) } }, { attempts: 2, fetchImpl })])
    } catch (error) {
      if (combined.aborted) throw error // caller cancellation / 15 s deadline must not degrade to a partial card
      return { ok: false, side, kind: OPEN_DESIGN_QUOTA_FAILURES.network, url }
    }
    if (!response.ok) {
      try { Promise.resolve(response.body?.cancel?.()).catch(() => {}) } catch {}
      const unauthorized = response.status === 401 || response.status === 403
      return { ok: false, side, kind: unauthorized ? OPEN_DESIGN_QUOTA_FAILURES.unauthorized : OPEN_DESIGN_QUOTA_FAILURES.http, status: response.status, url }
    }
    try { return { ok: true, side, value: await readJsonBounded(response, 256 * 1024, { signal: combined }), url } }
    catch (error) {
      if (combined.aborted) throw error
```

</details>

#### 缺口

- 多账号授权与实际提供者的限额透明度未独立检查。
  **影响**：进度读数只能当该来源的查询结果。
  **进一步探讨**：在用户认可的账号上核对工作区、刷新时间和实际来源，保留备用官方视图。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · Web 或 Desktop 恢复长会话时，哪些费用可立即看到，如何验收和退出？

**研究主题**：场景与需求、效果与总成本、采用判断

#### 完整回答

启动入口按宿主类型选择路径。Web 或 Desktop 先挂实时计费监听并提供一个轻量服务，第一个调用或客户端请求可以拉起核心。直到首次 getLocalState 标记历史可见，才安排延迟后台回填；若已完成初次历史导入但正在打开的会话本地缺失，则以当前会话为单位合并同类请求并加载。这个顺序减少不相关历史抢占首屏的机会，但界面初见与全量历史完整是两个不同状态，性能和时延未实测。窄范围试用应固定渠道和价表，从小量已知调用检查即时价格、重启回读与官方账单，避免一开始配置所有外部来源。缺量或双进程对不上时先停用金额决策，保留账本备份和供应商记录。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:11-44](https://github.com/Han-1413141/dsh-cost-meter/blob/136dd1851b49c4f41c0904dee1ebd3fe72c69801/package.json#L11-L44)

宿主、Web、Typert 导出与兼容声明。

<details>
<summary>查看原文（34行）</summary>

```text
  "exports": {
    ".": {
      "default": "./lib/bootstrap.js"
    },
    "./client": {
      "default": "./lib/client.js"
    },
    "./typert": {
      "import": "./lib/typert.host.js",
      "require": "./lib/typert.host.js",
      "default": "./lib/typert-registration.js"
    },
    "./package.json": "./package.json",
    "./locale/*.json": "./locale/*.json"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web"
    },
    "compatibility": {
      "dsh": ">=0.2.0-rc.1 <0.3.0-0",
      "dshReleases": {
        "0.2.0-rc.1": "compatible",
        "0.2.0-rc.2": "compatible",
        "0.2.1-alpha.5": "compatible",
        "0.2.1-rc.1": "compatible",
        "0.2.1-rc.2": "compatible",
        "0.2.2-alpha.3": "compatible",
        "0.2.2-rc.5": "compatible",
        "0.2.3-alpha.2": "compatible",
        "0.2.3-alpha.3": "compatible"
```

</details>

**依据 2 · 源码核查**：[src/bootstrap.js:23-30](https://github.com/Han-1413141/dsh-cost-meter/blob/136dd1851b49c4f41c0904dee1ebd3fe72c69801/src/bootstrap.js#L23-L30)

分派 Web 与 Desktop 准备入口。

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

**依据 3 · 源码核查**：[lib/gui-startup.js:18-41](https://github.com/Han-1413141/dsh-cost-meter/blob/136dd1851b49c4f41c0904dee1ebd3fe72c69801/lib/gui-startup.js#L18-L41)

实时监听可触发核心，首次状态请求开启回填调度。

<details>
<summary>查看原文（24行）</summary>

```text
  function start() {
    if (disposed) throw new Error('Cost Meter has been unloaded')
    if (!runtime) {
      runtime = loadCore().applyCore(ctx, startup)
      attachNative(runtime.nativeSearch)
      releaseProxy?.()
    }
    return runtime
  }
  const service = Object.fromEntries(manifest.invocations.map(({ method }) => [method, (...args) => {
    // The client requests its first local snapshot after DSH has opened the selected history.
    if (method === 'getLocalState' && !historyVisible) {
      historyVisible = true
      afterOpen?.()
      afterOpen = undefined
    }
    return start().service[method](...args)
  }]))
  Object.defineProperty(service, 'registerPriceCalculator', { value: spec => start().service.registerPriceCalculator(spec) })
  Object.defineProperty(service, 'typertRemote', { value: { service, serviceKey: 'costMeter', namespace: 'costMeter' } })
  ctx.effect(() => () => { disposed = true; afterOpen = undefined; releaseProxy?.() }, 'cost-meter: GUI host')
  ctx.on('llm/stream', (options, next) => start().billStream(options, next), { global: true })
  attachNative = watchNativeSearch(ctx, () => start().nativeSearch)
  registerCostMeterTypert(ctx, manifest)
```

</details>

**依据 4 · 源码核查**：[lib/index.js:1813-1825](https://github.com/Han-1413141/dsh-cost-meter/blob/136dd1851b49c4f41c0904dee1ebd3fe72c69801/lib/index.js#L1813-L1825)

打开的单个会话缺失时按条件加载并共享并发请求。

<details>
<summary>查看原文（13行）</summary>

```text
  const emptySessions = new Map()
  async function readOpenedSessionCost(sessionId) {
    ledger.refresh()
    const existing = await readSessionCost(ledger, ctx, sessionId)
    if (existing.found || !sessionSource || (startup && !startup.historyVisible) || ledger.historyReset || !(ledger.config.legacyAutoImportedAt > 0)) return existing
    if ((emptySessions.get(sessionId) ?? 0) > Date.now()) return existing
    // A conversation recorded while the plugin was absent can be newer than the first
    // history import. Read just this opened session, sharing concurrent requests.
    let pending = sessionImports.get(sessionId)
    if (!pending) {
      pending = importLegacyHistory(ledger, join(resolveDshHome(), 'sessions'), sessionSource, { onlySessionIds: new Set([sessionId]) })
        .then(result => {
          if (!result.sessions && !result.unread) {
```

</details>

**依据 5 · 源码核查**：[lib/index.js:4595-4617](https://github.com/Han-1413141/dsh-cost-meter/blob/136dd1851b49c4f41c0904dee1ebd3fe72c69801/lib/index.js#L4595-L4617)

回填延时、退出取消和等待。

<details>
<summary>查看原文（23行）</summary>

```text
  let backfillTimer
  const scheduleBackfill = () => {
    backfillTimer = setTimeout(() => {
      backfillTask = backfillTask.then(runBackfill).catch(error => {
        if (!sessionLifetime.signal.aborted) console.warn(`[dsh-cost-meter] 启动期回填失败: ${String(error?.message ?? error)}`)
      })
      return backfillTask
    }, 30_000)
    backfillTimer.unref?.()
  }
  if (startup) startup.afterHistory(scheduleBackfill)
  else scheduleBackfill()
  // 已开始的扫描也要取消并等待结束，否则文件读取会阻止 Desktop Host 退出。
  cancelBackfill = async () => {
    active = false
    clearTimeout(credentialTimer)
    clearTimeout(backfillTimer)
    sessionLifetime.abort()
    openRouterPrices.dispose()
    openDesignPrices.dispose()
    await backfillTask
  }
  ctx.effect(() => () => clearTimeout(backfillTimer), 'cost-meter: backfill timer')
```

</details>

#### 缺口

- 未取得同版本宿主长会话冷启动和退出轨迹。
  **影响**：仅能确认调度意图与边界，无法给出首屏节省。
  **进一步探讨**：用同一备份长会话比较插件启停与首段调用、明细回读。

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 代理观测可逆到哪里，怎样让去重结果更具可解释性？

**研究主题**：工程质量与复用、新假设与验证

#### 完整回答

可选代理观察器使用共享状态并按引用释放。最后一个观察者退出时取消订阅，只有全局原型仍为本次包装时才恢复原始启动函数。这个清理范围覆盖宿主中登记的观察器，不足以保证已经运行的外部代理进程或其历史数据自动退出。普通流的用量指纹和会话窗口会提供可操作的去重，但仍可能混淆请求或缺少 usage。因此可考虑由宿主把稳定调用 ID 与父调用关系带入账本并保留缺量、无价状态。用独立等量请求、同请求包装和取消前后样本对照，只有能降低错误归并且能说明旧宿主降级来源时才有价值。

#### 证据与依据

**依据 1 · 源码核查**：[src/bootstrap.js:6-29](https://github.com/Han-1413141/dsh-cost-meter/blob/136dd1851b49c4f41c0904dee1ebd3fe72c69801/src/bootstrap.js#L6-L29)

加载期代理观察和宿主启动切换边界。

<details>
<summary>查看原文（24行）</summary>

```text
const releaseLoading = installBillionAuto()
const require = createRequire(import.meta.url)
export const name = 'cost-meter'
const [settings, { TYPERT }] = await Promise.all([
  import(new URL('./commandcode-settings-namespace.js', import.meta.url).href),
  import(new URL('./typert-registration.js', import.meta.url).href),
])
export const Config = settings.Config ?? await settings.prepareCommandCodeConfig()
const entry = require.resolve('./index.js')
const core = new URL('./index.js', import.meta.url)
core.search = new URL(import.meta.url).search
// Hot reloads use the loader's revision. Older Node versions use an ESM import.
const loaded = !process.features.require_module || require.cache[entry] ? await import(core.href) : undefined
const loadCore = () => loaded ?? require(entry)
const loadingTimer = setTimeout(releaseLoading, 0)
loadingTimer.unref?.()

export function apply(ctx) {
  clearTimeout(loadingTimer)
  try {
    const profile = ctx.get?.('profileContext')?.name
    if (profile === 'web' || profile === 'desktop') return applyGui(ctx, loadCore, TYPERT)
    return loadCore().apply(ctx)
  } finally { releaseLoading() }
```

</details>

**依据 2 · 源码核查**：[lib/billion-context-auto.js:61-75](https://github.com/Han-1413141/dsh-cost-meter/blob/136dd1851b49c4f41c0904dee1ebd3fe72c69801/lib/billion-context-auto.js#L61-L75)

共享观察器按引用和回调记录释放。

<details>
<summary>查看原文（15行）</summary>

```text
export function installBillionAuto(onProxyLaunch) {
  let released = false
  const cleanup = state => {
    if (onProxyLaunch) (state.onProxyLaunch ??= new Set()).add(onProxyLaunch)
    return () => {
      if (released) return
      released = true
      state.onProxyLaunch?.delete(onProxyLaunch)
      release(state)
    }
  }
  let state = globalThis[key]
  if (state) {
    state.references++
    if (state.issue) globalThis[bridgeKey]?.adapterStatus?.(state.issue.version, state.issue.reason)
```

</details>

**依据 3 · 源码核查**：[lib/billion-context-auto.js:157-162](https://github.com/Han-1413141/dsh-cost-meter/blob/136dd1851b49c4f41c0904dee1ebd3fe72c69801/lib/billion-context-auto.js#L157-L162)

最后释放取消订阅，按包装身份决定原型是否恢复。

```text
function release(state) {
  if (--state.references > 0 || globalThis[key] !== state) return
  for (const dispose of state.subscriptions) dispose()
  if (state.prototype.spawn === state.wrapped) state.prototype.spawn = state.original
  delete globalThis[key]
}
```

**依据 4 · 源码核查**：[lib/usage-dedup.js:92-125](https://github.com/Han-1413141/dsh-cost-meter/blob/136dd1851b49c4f41c0904dee1ebd3fe72c69801/lib/usage-dedup.js#L92-L125)

当前使用指纹窗口判断候选转发。

<details>
<summary>查看原文（34行）</summary>

```text
    admit(sessionId, model, provider, buckets, atMs) {
      const prov = typeof provider === 'string' ? provider : ''
      const wrapped = isWrapperProviderId(prov)
      const effective = wrapped ? (wrapperUpstreamProvider(prov) ?? prov) : prov
      const key = typeof sessionId === 'string' && sessionId.length > 0 ? sessionId : ''
      const t = Number.isFinite(atMs) && atMs > 0 ? atMs : now()
      const clock = now()
      const fp = usageFingerprint(model, buckets, effective)
      let entry = sessions.get(key)
      if (entry === undefined) {
        entry = { plain: new Map(), remapped: new Map() }
        sessions.set(key, entry)
      }
      sweep(entry.plain, clock)
      sweep(entry.remapped, clock)
      const book = wrapped ? entry.remapped : entry.plain
      // 包装样本与普通样本、改挂样本都互斥;普通样本只与改挂样本互斥。
      const matches = source => source.get(fp)?.some(row => Math.abs(t - row.at) <= windowMs) === true
      if (wrapped ? (matches(entry.plain) || matches(entry.remapped)) : matches(entry.remapped)) {
        return null
      }
      book.set(fp, [...(book.get(fp) ?? []), { at: t, seen: clock }].slice(-maxEntries))
      sessions.delete(key); sessions.set(key, entry)
      pruneIfNeeded(clock)
      while (sessions.size > 4096) sessions.delete(sessions.keys().next().value)
      while ([...book.values()].reduce((sum, rows) => sum + rows.length, 0) > maxEntries) {
        // 容量护栏:淘汰最旧条目(窗口语义只关心最近的转发对)。
        let oldestFp = null
        let oldestAt = Infinity
        for (const [candidateFp, observations] of book) {
          const at = observations[0].seen
          if (at < oldestAt) { oldestAt = at; oldestFp = candidateFp }
        }
        if (oldestFp !== null) {
```

</details>

#### 缺口

- 稳定调用标识与旧宿主可行性未实证。
  **影响**：无法宣称可替换现有去重或覆盖所有代理。
  **进一步探讨**：以固定样本对照二者误重、漏重、未捕获分类和排查时长。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
