# DSH Thinking Levels

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[bd23511](https://github.com/drscrewdriver/dsh-thinking-levels/tree/bd235112f13fbc93f36c857eab98f5464811e6c1)

<!-- BEGIN META -->
[![GitHub ★ 30](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=30&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/drscrewdriver/dsh-thinking-levels) [![npm 30d 55,409](https://img.shields.io/static/v1?label=npm+30d&message=55%2C409&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-thinking-levels) [![最新发布 2026-11-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-thinking-levels)
<!-- END META -->

> **功能**：为 DSH 提供按步骤调整推理档位、手动档位和会话成本诊断。

> **亮点**：[Q01](#research-q01) [Q02](#research-q02) 将模型支持、工具活动和用户意图组合到宿主步骤前调度。

> **主要限制**：[Q02](#research-q02) 计划与真实参数可能不同，[Q03](#research-q03) 估算也不等于结算。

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
  - [Q01 · 需要减少手动切换档位的 DSH 用户从哪里切入？](#detail-section-11)
  - [Q02 · 自动决策如何落到本次请求，什么时候只能影响下一步？](#detail-section-12)
  - [Q03 · 计费投影怎样区分未知价格和实际成本，缺少投影会怎样？](#detail-section-13)
  - [Q04 · 怎样判断相对固定档位是否减少人工负担或资源？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：工程任务包含简单工具步骤和复杂分析，用户希望减少手工切换推理档位。

直接设置固定档位已有稳定选择，自动调度增加按上下文调整的动作。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 推理档调度 | 按当前路由与步骤选择档 | 能力取决于宿主与模型 |
| 成本投影 | 观察部分用量估价 | 需要价格与宿主投影，真实账务独立 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 步骤与模型接口 | 必需 | 使用档位调度 | 保留现有决策 |
| 所选模型支持的推理档 | 需要 | 映射实际请求 | 可能清除或保持默认 |
| 会话投影 | 部分诊断可选 | 显示估价 | 缺失不声称零费用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户固定模型和任务 | 有明确质量基线 |
| 核查 | 对照手工及自动档 | 核实际请求、结果和耗时 |
| 退出 | 结果无法复核时回固定 | 不据估价宣称省费 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主资源未测 | 校验模型能力 | 未执行 |
| 持续 | 推理和会话读取未测 | 核对实际档 | 效果未知 |
| 恢复 | 再次执行成本未知 | 回固定档与核账 | 避免自动估价误读 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 自动调度 | 按宿主能力规划 | 质量与平均耗时 |
| 诊断 | 日志和估计 | 供应商实际结算 |

> **思考**：[Q02](#research-q02) 计划与真实参数可能不同，[Q03](#research-q03) 估算也不等于结算。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) [Q02](#research-q02) 将模型支持、工具活动和用户意图组合到宿主步骤前调度。

把档位计划、当步写入和下步回退独立表达。估价的未知状态应与数值同时读取。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 计划与真实参数可能不同，[Q03](#research-q03) 估算也不等于结算。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先对固定题做观察，不能核对实际档或结果时继续用固定档。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持宿主接线及规划，实际推理质量、费用和宿主行为未实测。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/billing-projection.ts、src/index.ts、src/strict-step-schedule.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包、步骤规划和估价抽读，未展开所有传输后端或凭据。
- 下一步：尚未运行插件。后续以固定任务对照实际请求和可确认的账单。

**分析版本**

- **仓库**：[drscrewdriver/dsh-thinking-levels](https://github.com/drscrewdriver/dsh-thinking-levels)
- **版本号**：4.13.3（[固定提交 bd23511](https://github.com/drscrewdriver/dsh-thinking-levels/tree/bd235112f13fbc93f36c857eab98f5464811e6c1)）
- **版本日期**：2026-11-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 并列报告意图、计划和实际档位，验证能否减少人工纠错。

尚未运行插件。后续以固定任务对照实际请求和可确认的账单。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 2 | 184 | 141 | 29 | — |
| .md | source | 34 | 8852 | — | — | 105170 |
| .js | source | 15 | 12811 | 10467 | 2730 | — |
| .ts | source | 23 | 8085 | 5431 | 2312 | — |
| .tsx | source | 9 | 5809 | 4430 | 1092 | — |
| .mjs | test | 1 | 200 | 148 | 37 | — |
| .ts | test | 25 | 4580 | 3542 | 606 | — |
| .tsx | test | 4 | 1103 | 863 | 144 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/drscrewdriver/dsh-thinking-levels/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断 DSH 用户何时可以自动调整推理档位，并确认真正的请求档、费用和任务结果。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 需要减少手动切换档位的 DSH 用户从哪里切入？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

在同一工程任务交替做简单工具调用和复杂分析时，开发者可让插件按工具活动改变推理档。补丁挂载宿主插件，启动先验证配置档，旧设置接口与较新 live settings 分别适配。宿主步骤前取得当前选项和能力，规划器首次把观测值作为初始基准、意图仍取配置；之后发现选项变化且非本插件写入的基准才认作手动意图。相对每步调整或同一固定档，增量是按会话最新状态提供控制路径，首次观测不能证明原来的数值确是用户手动选择。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-3](https://github.com/drscrewdriver/dsh-thinking-levels/blob/bd235112f13fbc93f36c857eab98f5464811e6c1/cordis.patch.yml#L1-L3)

根插件挂载。

```text
- insert:
    - id: dsh-thinking-levels
      name: dsh-thinking-levels
```

**依据 2 · 源码核查**：[src/index.ts:758-780](https://github.com/drscrewdriver/dsh-thinking-levels/blob/bd235112f13fbc93f36c857eab98f5464811e6c1/src/index.ts#L758-L780)

启动校验、宿主设置与可选服务。

<details>
<summary>查看原文（23行）</summary>

```text
export function apply(ctx: Context, config: ThinkingLevelsConfig = DEFAULT_CONFIG): void {
  // Fail-loud: a stray config value (e.g. `medium` from an old profile) must
  // not ride through into the model request, where dsh throws
  // UNSUPPORTED_REASONING_EFFORT per request.
  assertEffortId(resolveLiveConfig(config).level, 'dsh-thinking-levels config.level')

  // Runtime-adjustable configuration: volatile refs on 0.1.7+, the registered
  // section before that — both re-read per request, so a committed settings
  // change needs no re-registration. The ≤0.1.6 registered section (user edits
  // layered over the entry base) wins when installed.
  let source: () => ThinkingLevelsConfig = () => config
  installLegacySection(ctx, config, { setSource: (next) => { source = next } })

  // Cache-billing projection (0.1.7-alpha+ hosts): soft-coupled runtime inject
  // ONLY — a top-level export inject would make the whole plugin refuse to
  // load where the sessionProjections service is absent (<=0.1.6), killing the
  // takeover on old lines for one optional surface. Where absent, the callback
  // never fires and the ring's billing section stays hidden.
  ;(ctx as unknown as {
    inject?: (deps: string[], cb: (scope: {
      sessionProjections?: { register: (definition: unknown) => void }
    }) => void) => void
  }).inject?.(['sessionProjections'], (scope) => {
```

</details>

**依据 3 · 源码核查**：[src/strict-step-schedule.ts:116-145](https://github.com/drscrewdriver/dsh-thinking-levels/blob/bd235112f13fbc93f36c857eab98f5464811e6c1/src/strict-step-schedule.ts#L116-L145)

初次基准与之后的意图和能力。

<details>
<summary>查看原文（30行）</summary>

```text
export function planStrictStep(input: StrictStepInput): StrictStepPlan {
  const observed = effortOfSelection(input.selectionEffort)
  const memory = input.memory

  let intent: EffortId
  if (memory === undefined) {
    // First observation of this Agent. The value may be an adapter default, a
    // resumed `lastUsed`, or a user pick made before the plugin attached —
    // indistinguishable, so it seeds the baseline and the configured level
    // supplies the intent.
    intent = input.cfgLevel
  } else if (observed !== memory.baseline) {
    // The selection moved without this plugin writing it: a user change.
    intent = isEffortId(observed) ? observed : input.cfgLevel
  } else {
    intent = memory.intent
  }

  const decision = resolveEffortInjection({
    supportsReasoning: input.supportsReasoning,
    requested: intent,
    seedEffort: input.selectionEffort,
    recentCalls: input.samples,
    allowDowngrade: input.allowDowngrade,
    allowUpgrade: input.allowUpgrade,
    extraSimpleTools: input.extraSimpleTools,
    extraSimpleRegex: input.extraSimpleRegex,
    efforts: input.efforts,
    toggleOnly: input.toggleOnly,
  })
```

</details>

#### 缺口

- 没有安装固定包，也未测切换宿主版本后意图持久。
  **影响**：可见档位仍需核对是否和实际请求一致。
  **进一步探讨**：用单一获准模型比较首次运行、手工修改和恢复会话后的设置。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 自动决策如何落到本次请求，什么时候只能影响下一步？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

步骤前从当前路由取得推理能力、档位以及近期会话投影样本，规划是否注入、清空或修改 level。对 strict 路径，更新当前 selection 并读回，无法更新时调用文档 model.select 保存给后续步骤。如果宿主不能提供可用的 agent 或选择对象会退出处理；计划抛错记日志并保留既有步骤决策。因此界面意图、计划与实际输送给供应商的值可能不同，尤其是宿主适配器或模型变化时。需要以受控请求或宿主可信遥测核对实际档。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:1012-1033](https://github.com/drscrewdriver/dsh-thinking-levels/blob/bd235112f13fbc93f36c857eab98f5464811e6c1/src/index.ts#L1012-L1033)

计划读取能力和会话样本。

<details>
<summary>查看原文（22行）</summary>

```text
  const strictPlanFor = async (
    agent: StrictAgentLike,
    provider: string,
    model: string,
    selectionEffort: unknown,
  ): Promise<StrictStepPlan> => {
    const capabilityFor = await capability.resolve(provider, model)
    const state = readAutoSchedule(ctx, agent.session)
    const cfg = current()
    return planStrictStep({
      selectionEffort,
      memory: strictMemory.get(agent as object),
      cfgLevel: pickAgentLevel(cfg.level, cfg.subagentLevel, agentIsSubagent(agent)),
      samples: state?.samples ?? [],
      allowDowngrade: cfg.allowDowngrade,
      allowUpgrade: cfg.allowUpgrade,
      extraSimpleTools: cfg.simpleTools,
      extraSimpleRegex: cfg.simpleToolsRegex,
      supportsReasoning: capabilityFor.supportsReasoning,
      efforts: capabilityFor.efforts,
      toggleOnly: capabilityFor.toggleOnly,
    })
```

</details>

**依据 2 · 源码核查**：[src/strict-step-schedule.ts:134-161](https://github.com/drscrewdriver/dsh-thinking-levels/blob/bd235112f13fbc93f36c857eab98f5464811e6c1/src/strict-step-schedule.ts#L134-L161)

写入、清空及维持原值。

<details>
<summary>查看原文（28行）</summary>

```text
  const decision = resolveEffortInjection({
    supportsReasoning: input.supportsReasoning,
    requested: intent,
    seedEffort: input.selectionEffort,
    recentCalls: input.samples,
    allowDowngrade: input.allowDowngrade,
    allowUpgrade: input.allowUpgrade,
    extraSimpleTools: input.extraSimpleTools,
    extraSimpleRegex: input.extraSimpleRegex,
    efforts: input.efforts,
    toggleOnly: input.toggleOnly,
  })

  let select: StrictSelectionWrite | undefined
  let baseline = observed
  if (!decision.inject) {
    // The model takes no effort: clear whatever the step inherited. `clear` is
    // only needed when the host currently fixes one.
    if (observed !== null) {
      select = { clear: true }
      baseline = null
    }
  } else if (decision.level !== observed && decision.level !== undefined) {
    select = { level: decision.level, clear: false }
    baseline = decision.level
  }

  return { memory: { baseline, intent }, select, intent }
```

</details>

**依据 3 · 源码核查**：[src/index.ts:1070-1087](https://github.com/drscrewdriver/dsh-thinking-levels/blob/bd235112f13fbc93f36c857eab98f5464811e6c1/src/index.ts#L1070-L1087)

本步写入及下步 API 回退。

<details>
<summary>查看原文（18行）</summary>

```text
  const strictApplyStep = (
    agent: StrictAgentLike,
    provider: string,
    model: string,
    selection: { reasoningEffort?: unknown },
    plan: StrictStepPlan,
  ): 'step' | 'next' | 'none' => {
    strictMemory.set(agent as object, plan.memory)
    const write = plan.select
    if (write === undefined) return 'none'
    try {
      if (write.clear) delete selection.reasoningEffort
      else selection.reasoningEffort = write.level
      if (effortOfSelection(selection.reasoningEffort) === (write.clear ? null : write.level)) return 'step'
    } catch {
      // Frozen or otherwise non-writable selection: fall back below.
    }
    return strictSelectNext(agent, provider, model, write) ? 'next' : 'none'
```

</details>

**依据 4 · 源码核查**：[src/index.ts:1122-1156](https://github.com/drscrewdriver/dsh-thinking-levels/blob/bd235112f13fbc93f36c857eab98f5464811e6c1/src/index.ts#L1122-L1156)

宿主钩子和异常退出。

<details>
<summary>查看原文（35行）</summary>

```text
  onEvent('agent/pre-step', async (payload, next) => {
    const decision = await next?.()
    const agent = payload.agent as StrictAgentLike | undefined
    const selection = payload.modelSelection as
      | { provider?: unknown; model?: unknown; reasoningEffort?: unknown }
      | undefined
    if (agent === undefined || selection === undefined) return decision
    if (typeof agent.model?.select !== 'function') return decision
    const provider = selection.provider
    const model = selection.model
    if (typeof provider !== 'string' || typeof model !== 'string') return decision
    // Marked even when disabled: the request hook must keep hands off on this
    // line regardless, or a stale injection throws the turn.
    strictAgents.add(agent)
    if (!current().enabled) return decision
    try {
      const fixed = effortOfSelection(selection.reasoningEffort)
      const plan = await strictPlanFor(agent, provider, model, selection.reasoningEffort)
      const applied = strictApplyStep(agent, provider, model, selection, plan)
      const write = plan.select
      // Mark the write in the log: without it the trace cannot tell a scheduler
      // choice from a user pick (the host never logs plugin-side selections).
      if (write !== undefined && applied !== 'none') {
        markStrictWrite(agent, provider, model, write, applied, plan.intent)
      }
      ctx.logger?.info?.(
        '[thinking-levels] agent/pre-step: model=%s/%s fixed=%s intent=%s => %s=%s',
        provider, model, fixed ?? 'adapter default', plan.intent,
        applied === 'step' ? 'applied' : applied === 'next' ? 'deferred-next-step' : 'unchanged',
        write === undefined ? '-' : write.clear ? 'clear' : String(write.level),
      )
    } catch (error) {
      ctx.logger?.warn?.('[thinking-levels] agent/pre-step schedule skipped: %s', String(error))
    }
    return decision
```

</details>

#### 缺口

- 未验证不同宿主是否传递同一个选项对象和各供应商档位。
  **影响**：策略候选不能代表本次请求输入。
  **进一步探讨**：用批准的录制环境只查看路由、实际档位及本步和下步差异。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 计费投影怎样区分未知价格和实际成本，缺少投影会怎样？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用、效果与总成本

#### 完整回答

投影是可选宿主服务，未提供或注册失败时可以只失去该视图。计费函数按模型、提供方和时间匹配价格，对找不到价格的记录不会标记 priced；数字字段以零形式存在，展示时应检查标志而非解释为零支出。有价格时分别计算命中输入、未命中输入和输出，标明 estimated 和价格源。首次成本来自匹配宿主和模型；运行增量来自决策读取与可能的额外推理，模型时间与账单仍须在实际服务确认。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:771-793](https://github.com/drscrewdriver/dsh-thinking-levels/blob/bd235112f13fbc93f36c857eab98f5464811e6c1/src/index.ts#L771-L793)

可选计费投影，缺失和错误不影响其他接线。

<details>
<summary>查看原文（23行）</summary>

```text
  // Cache-billing projection (0.1.7-alpha+ hosts): soft-coupled runtime inject
  // ONLY — a top-level export inject would make the whole plugin refuse to
  // load where the sessionProjections service is absent (<=0.1.6), killing the
  // takeover on old lines for one optional surface. Where absent, the callback
  // never fires and the ring's billing section stays hidden.
  ;(ctx as unknown as {
    inject?: (deps: string[], cb: (scope: {
      sessionProjections?: { register: (definition: unknown) => void }
    }) => void) => void
  }).inject?.(['sessionProjections'], (scope) => {
    // 注册失败只掉账单面（warn + 隐藏），不得毒化整个插件 fiber（takeover 主面）。
    try {
      const def = buildBillingDefinition(() => ({ defaultPricing: resolveLiveConfig(source()).defaultPricing })) as {
      key: string
      stateVersion: number
      init: () => unknown
      apply: (state: unknown, event: unknown) => unknown
      stateSchema?: unknown
      wire?: { viewSchema?: unknown; view?: unknown }
      schema?: unknown
      view?: unknown
    }
    // 0.1.0-rc.8 是唯一的旧平面契约 registry（snapshot 走 def.schema.parse(def.view(state))，
```

</details>

**依据 2 · 源码核查**：[src/billing-projection.ts:147-169](https://github.com/drscrewdriver/dsh-thinking-levels/blob/bd235112f13fbc93f36c857eab98f5464811e6c1/src/billing-projection.ts#L147-L169)

未知价格状态和计算。

<details>
<summary>查看原文（23行）</summary>

```text
export function billFor(sample: Sample, snapshot: PricingSnapshot): Billed {
  const resolved = resolveRate(sample.model, sample.provider, sample.time, snapshot)
  const { row } = resolved
  if (row === null || !resolved.priced) {
    return {
      hit: 0, miss: 0, output: 0,
      currency: resolved.currency ?? 'CNY',
      tier: resolved.tier, source: resolved.source, priced: false, estimated: false,
      catalogKey: resolved.entry?.key ?? null,
      catalogLabel: resolved.entry?.label ?? null,
      priceRow: null,
    }
  }
  return {
    hit: round9((sample.cacheReadTokens * row.inputCacheHit) / 1e6),
    miss: round9(((sample.inputTokens + sample.cacheWriteTokens) * row.inputMiss) / 1e6),
    output: round9((sample.outputTokens * row.output) / 1e6),
    currency: resolved.currency ?? 'CNY',
    tier: resolved.tier, source: resolved.source, priced: true,
    estimated: resolved.estimated,
    catalogKey: resolved.entry?.key ?? null,
    catalogLabel: resolved.entry?.label ?? null,
    priceRow: { ...row },
```

</details>

#### 缺口

- 未获取真实任务用量及结算。
  **影响**：估算可能不能与服务端账单一致。
  **进一步探讨**：比较已知价格样本、未知价格样本、供应商计量及插件显示。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样判断相对固定档位是否减少人工负担或资源？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

可只在测试会话关注自动档，关闭额外通道，并用同模型和同一已知合格标准进行固定档位与自动切换对照。记录每步实际请求参数、结果质量、总耗时与已结算费用。如果下步回退导致用户以为当前步骤已变，或复杂步骤质量下降，则恢复固定档。待验证设计是显示“用户意图、计划档、实际请求档”三个落点，比较是否减少人工错误纠正。若只能显示计划且无法和实际请求关联，不据此扩大采用。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:1077-1087](https://github.com/drscrewdriver/dsh-thinking-levels/blob/bd235112f13fbc93f36c857eab98f5464811e6c1/src/index.ts#L1077-L1087)

计划和实际写入可能不同。

<details>
<summary>查看原文（11行）</summary>

```text
    strictMemory.set(agent as object, plan.memory)
    const write = plan.select
    if (write === undefined) return 'none'
    try {
      if (write.clear) delete selection.reasoningEffort
      else selection.reasoningEffort = write.level
      if (effortOfSelection(selection.reasoningEffort) === (write.clear ? null : write.level)) return 'step'
    } catch {
      // Frozen or otherwise non-writable selection: fall back below.
    }
    return strictSelectNext(agent, provider, model, write) ? 'next' : 'none'
```

</details>

**依据 2 · 源码核查**：[src/index.ts:1138-1154](https://github.com/drscrewdriver/dsh-thinking-levels/blob/bd235112f13fbc93f36c857eab98f5464811e6c1/src/index.ts#L1138-L1154)

日志已有计划/处理状态，仍需实际请求对照。

<details>
<summary>查看原文（17行）</summary>

```text
      const fixed = effortOfSelection(selection.reasoningEffort)
      const plan = await strictPlanFor(agent, provider, model, selection.reasoningEffort)
      const applied = strictApplyStep(agent, provider, model, selection, plan)
      const write = plan.select
      // Mark the write in the log: without it the trace cannot tell a scheduler
      // choice from a user pick (the host never logs plugin-side selections).
      if (write !== undefined && applied !== 'none') {
        markStrictWrite(agent, provider, model, write, applied, plan.intent)
      }
      ctx.logger?.info?.(
        '[thinking-levels] agent/pre-step: model=%s/%s fixed=%s intent=%s => %s=%s',
        provider, model, fixed ?? 'adapter default', plan.intent,
        applied === 'step' ? 'applied' : applied === 'next' ? 'deferred-next-step' : 'unchanged',
        write === undefined ? '-' : write.clear ? 'clear' : String(write.level),
      )
    } catch (error) {
      ctx.logger?.warn?.('[thinking-levels] agent/pre-step schedule skipped: %s', String(error))
```

</details>

**依据 3 · 源码核查**：[src/billing-projection.ts:147-169](https://github.com/drscrewdriver/dsh-thinking-levels/blob/bd235112f13fbc93f36c857eab98f5464811e6c1/src/billing-projection.ts#L147-L169)

账务比较需要检查 priced 与估计。

<details>
<summary>查看原文（23行）</summary>

```text
export function billFor(sample: Sample, snapshot: PricingSnapshot): Billed {
  const resolved = resolveRate(sample.model, sample.provider, sample.time, snapshot)
  const { row } = resolved
  if (row === null || !resolved.priced) {
    return {
      hit: 0, miss: 0, output: 0,
      currency: resolved.currency ?? 'CNY',
      tier: resolved.tier, source: resolved.source, priced: false, estimated: false,
      catalogKey: resolved.entry?.key ?? null,
      catalogLabel: resolved.entry?.label ?? null,
      priceRow: null,
    }
  }
  return {
    hit: round9((sample.cacheReadTokens * row.inputCacheHit) / 1e6),
    miss: round9(((sample.inputTokens + sample.cacheWriteTokens) * row.inputMiss) / 1e6),
    output: round9((sample.outputTokens * row.output) / 1e6),
    currency: resolved.currency ?? 'CNY',
    tier: resolved.tier, source: resolved.source, priced: true,
    estimated: resolved.estimated,
    catalogKey: resolved.entry?.key ?? null,
    catalogLabel: resolved.entry?.label ?? null,
    priceRow: { ...row },
```

</details>

#### 缺口

- 无同模型同任务质量或经济性对照。
  **影响**：只建议观察，不依据自动档假设省时或省费。
  **进一步探讨**：在固定可重现工程样本上对照成功率、耗时和有账单证据的成本。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
