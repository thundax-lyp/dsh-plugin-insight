# DSH Observe

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[51cdec9](https://github.com/PerryLink/dsh-observe/tree/51cdec9172b4a8d4a0148240997ad209926a733c)

<!-- BEGIN META -->
[![GitHub ★ 19](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=19&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PerryLink/dsh-observe) [![npm 30d 3,654](https://img.shields.io/static/v1?label=npm+30d&message=3%2C654&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-observe) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-observe)
<!-- END META -->

> **功能**：将 DSH 会话的回合、工具、模型调用和用量导出到 OpenTelemetry 或 Langfuse，并提供脱敏和离线缓冲。

> **亮点**：[Q01](#research-q01) 将宿主事件投影映射到现成观测端点。[Q03](#research-q03) 用后台批处理把导出故障与会话落盘解耦。

> **主要限制**：[Q02](#research-q02) 启用默认正文会包含模型上下文，脱敏存在范围；[Q03](#research-q03) 停采新记录不清空旧批次。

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
  - [Q01 · 一次 DSH 会话如何变成后端 trace 和指标？](#detail-section-11)
  - [Q02 · 启用后哪些正文会外发，脱敏是否足够？](#detail-section-12)
  - [Q03 · 发生网断、积压或停用时，记录会保留、重发还是丢弃？](#detail-section-13)
  - [Q04 · 怎样用最小样本判断是否够用，如何验证停用语义？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要在观测平台对 DSH 回合耗时、模型用量和工具错误进行关联定位的开发者。

原生日志能查单次失败，跨回合和服务归聚需要额外解析或现有可观测出口。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 跨度导出 | 在观测端点关联任务步骤 | 需要启用并允许字段范围 |
| 累计指标 | 查看用量或估算费用 | 价格来自配置而非真实账单 |
| 重试缓冲 | 应对短期后端网络问题 | 有容量和淘汰边界 |
| 停用开关 | 停止接收新的跨度 | 旧队列可能仍送出 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 会话及存储域 | 启用时需要 | 投影、缓冲和活跃会话 | 持久域打开失败会丢弃缓冲 |
| 一个兼容观测端点 | 启用时需要 | 接收产品信号 | 无远端输出供查 |
| 授权配置与字段范围 | 敏感环境尤其需要 | 控制数据外发 | 核不清就保持默认禁用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 限定数据 | 操作者在测试 profile 只开需要的族 | 端点对象、数据级别可确定 |
| 执行小样 | 宿主运行已授权测试 | 回读各层跨度和关键字段 |
| 退出 | 检查队列、缓冲和远端历史 | 确认没有预期外发送 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 网络、后端和存储配额 | 建立权限与测试配置 | 真实用量未知 |
| 持续 | 数据摄取与保留 | 观察导出失败、清理正文 | 后端成本未知 |
| 失败恢复 | 本地缓冲、重传与清理 | 比对缺失、重复及暂停 | 不可承诺完整收据 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 关联记录 | 回合、工具和模型投影 | 后端端到端关联质量 |
| 用量估算 | 计数及配置价格 | 实际账单 |
| 网络异常 | 排队、退避、缓冲及上限 | 真实丢失率与延迟 |

> **思考**：[Q02](#research-q02) 启用默认正文会包含模型上下文，脱敏存在范围；[Q03](#research-q03) 停采新记录不清空旧批次。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将宿主事件投影映射到现成观测端点。[Q03](#research-q03) 用后台批处理把导出故障与会话落盘解耦。

[Q03](#research-q03) 按后端隔离队列；生命周期要分别考虑新采集、旧批、已落地数据。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 启用默认正文会包含模型上下文，脱敏存在范围；[Q03](#research-q03) 停采新记录不清空旧批次。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 只在有授权和受控接收端的测试先看 PII 空样本。发现数据范围或停用行为不明确时回到本机日志。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持 DSH 事件投影与软约束导出。数据防泄漏、完整性与后台可用性需真实验收。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、package.json、src/collector.ts、src/index.ts、src/pipeline.ts、src/pricing.ts、src/sanitize.ts、src/sinks.ts、src/spool.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：查看入口、事件投影、脱敏、队列及停用，未运行收集器或推送目标后端。
- 下一步：用内部测试端点回读一段固定非敏感会话，比较故障、缓冲和停用前后实际网络请求。

**分析版本**

- **仓库**：[PerryLink/dsh-observe](https://github.com/PerryLink/dsh-observe)
- **版本号**：0.2.31（[固定提交 51cdec9](https://github.com/PerryLink/dsh-observe/tree/51cdec9172b4a8d4a0148240997ad209926a733c)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 设想提供独立停止采集、停止出流及队列回执，测试能否改善状态判断。

用内部测试端点回读一段固定非敏感会话，比较故障、缓冲和停用前后实际网络请求。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 14 | 2798 | — | — | 33289 |
| .mjs | source | 10 | 576 | 390 | 137 | — |
| .ts | source | 19 | 3350 | 2225 | 905 | — |
| .ts | test | 20 | 2845 | 2303 | 315 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/PerryLink/dsh-observe/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/PerryLink/dsh-observe/issues?q=is%3Aissue+created%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/PerryLink/dsh-observe/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z)



统计日期：2026-12-03。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 运维者能否在自选观测端点重建一次调用的耗时、失败和用量，并控制数据出流和停用后的剩余记录？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 一次 DSH 会话如何变成后端 trace 和指标？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

有 OpenTelemetry 或 Langfuse 环境的 DSH 运维者可以按回合、步骤、工具和模型组织观察，以便定位一段任务为何慢或失败。包插入宿主而默认为禁用，启用时装配配置选择的后端、打开宿主存储域，监听 session/event 和 session/flush 等真实事件。session/flush 只触发后台管线，并不等待外网结果。导出器从会话投影创建跨度记录，OTLP 还单独聚合指标并定期发出；Langfuse 使用其摄取接口。相对从终端串行读日志，导出后可在既有后端按会话和步骤查询，但观测记录是宿主已捕获事件的投影，无法覆盖宿主未登记部分。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:49-62](https://github.com/PerryLink/dsh-observe/blob/51cdec9172b4a8d4a0148240997ad209926a733c/src/index.ts#L49-L62)

默认关闭与配置后的后端实例。

<details>
<summary>查看原文（14行）</summary>

```text
export async function apply(ctx: Context, config: Config = {}): Promise<void> {
  const resolved = resolveConfig(config)
  const logger = ctx.logger('observe')
  if (!resolved.enabled) {
    logger.info('disabled: enabled is false — no session data is captured or exported')
    return
  }

  // The runtime kill switch, flippable through the optional Typert remote.
  let enabled = true
  const isEnabled = () => enabled

  const otlpSink = resolved.otlp === undefined ? undefined : new OtlpSink(resolved.otlp, logger)

```

</details>

**依据 2 · 源码核查**：[src/index.ts:171-207](https://github.com/PerryLink/dsh-observe/blob/51cdec9172b4a8d4a0148240997ad209926a733c/src/index.ts#L171-L207)

实际订阅、后台 flush 与关闭。

<details>
<summary>查看原文（37行）</summary>

```text
  ctx.effect(() => {
    const timers: ReturnType<typeof setInterval>[] = [
      setInterval(() => {
        for (const pipeline of pipelines) void pipeline.tick()
      }, resolved.batch.flushIntervalMs),
      setInterval(() => {
        for (const pipeline of pipelines) void pipeline.drainSpool()
      }, resolved.batch.bufferRetryIntervalMs),
      ...(otlpSink === undefined
        ? []
        : [setInterval(() => { void otlpSink.flushMetrics() }, resolved.batch.flushIntervalMs)]),
    ]

    // Consumer — consumes the harness session/event stream (and the optional
    // tokenMeter) and feeds the export pipeline.
    const offEvent = ctx.on('session/event', (session: Session, event: SessionEvent) => {
      try {
        collector.handleEvent(session, event)
      } catch (error) {
        logger.warn(`session "${session.id}": event handling failed: ${error instanceof Error ? error.message : String(error)}`)
      }
    })

    // Best-effort kick: the session-flush durability checkpoint must not wait
    // on a remote observability backend, so exports run in the background.
    const offFlush = ctx.on('session/flush', () => {
      for (const pipeline of pipelines) pipeline.kick()
    })

    const offDisposed = ctx.on('session/disposed', (session: Session) => {
      try {
        collector.handleSessionDisposed(session)
      } catch (error) {
        logger.warn(`session "${session.id}": disposal handling failed: ${error instanceof Error ? error.message : String(error)}`)
      }
      for (const pipeline of pipelines) pipeline.kick()
    })
```

</details>

**依据 3 · 源码核查**：[src/sinks.ts:201-216](https://github.com/PerryLink/dsh-observe/blob/51cdec9172b4a8d4a0148240997ad209926a733c/src/sinks.ts#L201-L216)

OTLP 支持累计指标且独立于跨度重试。

<details>
<summary>查看原文（16行）</summary>

```text
 * POSTed to `{endpoint}/v1/metrics` by a periodic flush. Cumulative
 * counters make a lost metric flush self-healing — the next flush carries
 * the totals — which is why metrics intentionally bypass the retry/spool
 * pipeline that protects spans.
 */
export class OtlpSink implements SpanSink {
  readonly name = 'otlp' as const

  private readonly counters = new Map<string, { startUnixNano: number; value: number }>()
  private readonly gauges = new Map<string, number>()
  private metricsDirty = false

  /**
   * @param config - the resolved OTLP backend config.
   * @param logger - the plugin logger.
   */
```

</details>

**依据 4 · 源码核查**：[src/sinks.ts:359-394](https://github.com/PerryLink/dsh-observe/blob/51cdec9172b4a8d4a0148240997ad209926a733c/src/sinks.ts#L359-L394)

Langfuse 批发送入口与失败反馈。

<details>
<summary>查看原文（36行）</summary>

```text
export class LangfuseSink implements SpanSink {
  readonly name = 'langfuse' as const

  private readonly seenTraces = new Set<string>()

  /**
   * @param config - the resolved Langfuse backend config.
   * @param logger - the plugin logger.
   */
  constructor(
    private readonly config: ResolvedLangfuse,
    private readonly logger: ObserveLogger,
  ) {}

  async exportSpans(records: readonly ExportRecord[]): Promise<void> {
    const spans = records.flatMap(record => record.kind === 'span' ? [record.span] : [])
    if (spans.length === 0) return
    const events: LangfuseEvent[] = []
    const ensured: string[] = []
    // One batch may carry several spans of the same trace: remember the
    // in-batch creations too, so a single trace-create event rides each POST.
    const ensuredInBatch = new Set<string>()
    for (const span of spans) {
      const traceId = langfuseTraceId(span.sessionId, span.turn)
      if (!this.seenTraces.has(traceId) && !ensuredInBatch.has(traceId)) {
        ensuredInBatch.add(traceId)
        ensured.push(traceId)
        events.push(this.traceEvent(traceId, span))
      }
      events.push(this.observationEvent(traceId, span))
    }
    try {
      await this.post({ batch: events })
      for (const traceId of ensured) this.seenTraces.add(traceId)
    } catch (error) {
      this.logger.warn(`langfuse: export failed: ${error instanceof Error ? error.message : String(error)}`)
```

</details>

#### 缺口

- 各后端的 trace 关联和索引效果未真实拉通
  **影响**：不能判断图形可读性或后端可用率
  **进一步探讨**：在测试端点发送一段非敏感会话后回读跨度数量和父子关系

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 启用后哪些正文会外发，脱敏是否足够？

**研究主题**：功能与机制、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

启用默认配置后，prompt、可见回答及 reasoning 被默认采集；关闭 completion 同时阻止两类相关正文，reasoning 开关只能缩窄。Prompt 包含已记录的系统提示与模型视图里的消息历史，早期宿主缺投影方法时只用可读头部。配置能按键和正则处理文本、限制字符量；工具输入输出和文本材料仍可能含有不匹配模式的业务内容，截断也没有把所有内容隐藏。已有权限的端点和存储需要由使用者管理，采集最小字段比单靠黑名单可靠。成本指标从用户定价规则和用量相乘，缺价格无法当作零消耗或账单证据。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:41-82](https://github.com/PerryLink/dsh-observe/blob/51cdec9172b4a8d4a0148240997ad209926a733c/cordis.patch.yml#L41-L82)

默认采集族、正文、元数据、定价和脱敏。

<details>
<summary>查看原文（42行）</summary>

```text
        # Span families to capture.
        capture:
          turns: true
          steps: true
          tools: true
          llm: true
        # LLM prompt/completion capture policy. `false` records only sizes
        # and counts, never bodies. `completion: false` drops the answer AND
        # the reasoning body; `reasoning` only narrows it further. Reasoning
        # is exported separately (gen_ai.completion.reasoning), never merged
        # into gen_ai.completion, and may quote user input verbatim — evaluate
        # the compliance impact before exporting it.
        llm:
          prompt: true
          completion: true
          reasoning: true
        # Metadata capture switches. `cwd` is a local path — off by default.
        metadata:
          sessionId: true
          cwd: false
          agentPreset: true
          model: true
        # Metric families to export.
        metrics:
          tokens: true
          cost: true
          contextTokens: true
        # Pricing table for the cost metric (USD per token, first match
        # wins). Empty by default: no prices are hardcoded in the plugin.
        pricing: []
        # Pre-send sanitization policy. Key-name redaction always includes
        # key/token/secret/password/authorization/credential/apiKey;
        # redactPatterns are additional regular expressions.
        sanitize:
          enabled: true
          redactKeys: []
          redactPatterns: []
          truncatePromptChars: 4000
          truncateCompletionChars: 4000
          truncateToolInputChars: 2000
          truncateToolOutputChars: 2000
          truncateAttributeChars: 512
```

</details>

**依据 2 · 源码核查**：[src/collector.ts:366-409](https://github.com/PerryLink/dsh-observe/blob/51cdec9172b4a8d4a0148240997ad209926a733c/src/collector.ts#L366-L409)

回答和 reasoning 的条件以及发出的 LLM 字段。

<details>
<summary>查看原文（44行）</summary>

```text
      // `gen_ai.completion` carries the visible answer only. Reasoning is a
      // separate body: merged CoT is indistinguishable from the final answer to
      // a downstream backend (which would price/display it as completion), so
      // it travels as `gen_ai.completion.reasoning` under its own switch. Both
      // bodies are gated by `llm.completion`; `llm.reasoning` can only narrow
      // that, never widen it.
      const output = this.config.llm.completion
        ? sanitizeText(
          projectTextContent(event.data.message.content),
          this.config.sanitize.truncateCompletionChars,
          this.config.sanitize,
        )
        : undefined
      const reasoning = this.config.llm.completion && this.config.llm.reasoning
        ? sanitizeText(
          projectReasoningContent(event.data.message.content),
          this.config.sanitize.truncateCompletionChars,
          this.config.sanitize,
        )
        : undefined
      this.onSpan({
        kind: 'llm',
        sessionId: session.id,
        turn: step.turn,
        step: step.step,
        startUnixNano: start,
        endUnixNano: end,
        attributes: this.baseAttributes(session, step.turn, step.step),
        status: 'ok',
        llm: {
          ...(this.config.metadata.model && model !== undefined ? { model } : {}),
          ...(this.config.metadata.model && provider !== undefined ? { provider } : {}),
          ...(usage === undefined ? {} : { usage }),
          ...(step.finishReason === undefined ? {} : { finishReason: step.finishReason }),
          ...(step.firstChunkUnixNano === undefined
            ? {}
            : { ttftMs: Math.max(0, Math.round((step.firstChunkUnixNano - start) / NANO)) }),
          ...(step.prompt === undefined ? {} : { input: step.prompt }),
          ...(output === undefined ? {} : { output }),
          // Empty reasoning adds no information and would only widen the
          // payload, so it is omitted instead of exported as "".
          ...(reasoning === undefined || reasoning === '' ? {} : { reasoning }),
          ...(cost === undefined ? {} : { costUsd: cost }),
        },
```

</details>

**依据 3 · 源码核查**：[src/collector.ts:649-670](https://github.com/PerryLink/dsh-observe/blob/51cdec9172b4a8d4a0148240997ad209926a733c/src/collector.ts#L649-L670)

系统提示和模型历史是否成为 prompt 样本。

<details>
<summary>查看原文（22行）</summary>

```text
  /**
   * The sanitized prompt snapshot: the current session surface, whose node 0
   * is the rendered system prompt (`system/message`, host 0.1.5), plus the
   * legacy logged `header.system` when a 0.1.2-rc.1 runtime still stamps it.
   */
  private capturePrompt(session: Session, header: EpochHeader | undefined): string {
    const parts: string[] = []
    const legacySystem = (header as unknown as { system?: string } | undefined)?.system
    if (legacySystem !== undefined) parts.push(legacySystem)
    // The projected model-visible history, not the raw log: `snapshotEvents()`
    // is deprecated on the 0.1.6 line (new calls are prohibited), and the
    // collector only ever needed the messages those surface nodes derive —
    // node 0 is the rendered system prompt. Hosts old enough to lack
    // `deriveMessages` contribute the logged header only, which is what their
    // pre-0.1.5 logs carried anyway.
    const derived = typeof session.deriveMessages === 'function'
      ? session.deriveMessages()
      : undefined
    if (derived !== undefined) {
      for (const message of derived) parts.push(projectMessage(message))
    }
    return sanitizeText(parts.join('\n'), this.config.sanitize.truncatePromptChars, this.config.sanitize)
```

</details>

**依据 4 · 源码核查**：[src/sanitize.ts:108-130](https://github.com/PerryLink/dsh-observe/blob/51cdec9172b4a8d4a0148240997ad209926a733c/src/sanitize.ts#L108-L130)

文本与 JSON 字符串处理，包括解析失败的降级。

<details>
<summary>查看原文（23行）</summary>

```text
export function sanitizeText(text: string, budget: number, policy: ResolvedSanitize): string {
  return truncate(redactText(text, policy), budget)
}

/**
 * Sanitize a value that is either JSON text (parsed for structural key
 * redaction, then re-serialized) or free-form text: a valid JSON parse gets
 * the structural walk, anything else is pattern-scanned as text. Both paths
 * end inside the character budget.
 * @param value - the raw value (typically a tool arguments string).
 * @param budget - character budget.
 * @param policy - the resolved sanitization policy.
 * @returns the sanitized value: re-serialized JSON when the input parsed,
 *   plain text otherwise.
 */
export function sanitizeJsonText(value: string, budget: number, policy: ResolvedSanitize): string {
  try {
    const parsed: unknown = JSON.parse(value)
    const cleaned = sanitizeJson(parsed, policy)
    return truncate(JSON.stringify(cleaned), budget)
  } catch {
    // Not JSON: fall through to plain-text redaction.
    return sanitizeText(value, budget, policy)
```

</details>

**依据 5 · 源码核查**：[src/pricing.ts:40-54](https://github.com/PerryLink/dsh-observe/blob/51cdec9172b4a8d4a0148240997ad209926a733c/src/pricing.ts#L40-L54)

配置单价与实际 token 的估算关系。

<details>
<summary>查看原文（15行）</summary>

```text
/**
 * Compute the USD cost of one call under a matched rule. Cache-read and
 * cache-write traffic falls back to the input price when the rule does not
 * price them separately.
 * @param rule - the matched pricing rule.
 * @param usage - the normalized token counts.
 * @returns the cost in USD.
 */
export function costUsd(rule: PricingRule, usage: TokenCounts): number {
  const cacheRead = usage.cacheRead * (rule.cacheReadPerToken ?? rule.inputPerToken)
  const cacheWrite = usage.cacheWrite * (rule.cacheWritePerToken ?? rule.inputPerToken)
  return usage.input * rule.inputPerToken
    + usage.output * rule.outputPerToken
    + cacheRead
    + cacheWrite
```

</details>

#### 缺口

- 脱敏规则未用真实业务内容验证覆盖
  **影响**：不适合默认导出敏感项目的原文
  **进一步探讨**：先对照非敏感有占位符的样本核配置和后端实际收到字段

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 发生网断、积压或停用时，记录会保留、重发还是丢弃？

**研究主题**：工程质量与复用、效果与总成本、缺陷与关键质疑

#### 完整回答

内存队列装满时把溢出交给宿主存储域，网络失败的跨度由待重试批次退避，多次失败转缓冲，缓冲超容量优先淘汰旧数据。成功排空删除本地批，失败保留；后端若部分接收后结果不可知，重试和缓冲重新送可能产生重复，当前不能把这条链作为完整审计。打开存储域失败会用 dropping spool 降级，不会让宿主会话等待。OTLP 指标走独立累计 flush，不拥有同样的持久投递语义。

远端停用只切换运行时标志，屏蔽新记录，被停用之前已排队的跨度和本地缓冲并没有在 flushOnce 或 drainSpool 的入口被该标志过滤；卸载时也会尝试最终 flush。因此断开导出与删除既有数据属于不同操作目标，配置变更后应分别检查已运行出流、缓冲保留和远端历史。部署成本包括端点权限、额外存储、网络流量与失败积压排查，未取得量化。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:88-107](https://github.com/PerryLink/dsh-observe/blob/51cdec9172b4a8d4a0148240997ad209926a733c/src/index.ts#L88-L107)

持久域打开与丢弃模式的降级边界。

<details>
<summary>查看原文（20行）</summary>

```text
  // The durable offline buffer. Opening the domain can fail — storageDomain is
  // single-open per name, so a hot reload that races the previous instance's
  // close fails the second open — and failing the whole mount over a
  // best-effort buffer would take the exporter down with it. A failed open
  // degrades to a dropping spool with one warning; a disposal that lands while
  // the open is in flight closes the freshly opened handle immediately, or the
  // single-open reservation leaks into the next mount (A02).
  let domain: Domain<ObserveDomainSpec> | undefined
  let spool: SpoolSurface = new DroppingSpool()
  try {
    const opened = await ctx.storageDomain.open(observeDomainSpec)
    if (ctx.fiber.uid === null) {
      await opened.close()
      return
    }
    domain = opened
    spool = openSpool(
      opened,
      resolved.batch.maxBufferRecords,
      count => recordMetric({
```

</details>

**依据 2 · 源码核查**：[src/index.ts:223-239](https://github.com/PerryLink/dsh-observe/blob/51cdec9172b4a8d4a0148240997ad209926a733c/src/index.ts#L223-L239)

停用只切换标志，重启时主动 kick。

<details>
<summary>查看原文（17行）</summary>

```text
    await ctx.plugin(observeRemotePlugin({
      getStatus: (): ObserveStatus => ({
        enabled,
        backends: {
          otlp: resolved.otlp !== undefined,
          langfuse: resolved.langfuse !== undefined,
        },
        queueDepth: { otlp: depthOf('otlp'), langfuse: depthOf('langfuse') },
        spool: spool.counts(),
      }),
      setEnabled: (value: boolean) => {
        enabled = value
        logger.info(value ? 'exporting re-enabled' : 'exporting disabled (kill switch): new records are dropped until re-enabled')
        if (value) {
          for (const pipeline of pipelines) pipeline.kick()
        }
      },
```

</details>

**依据 3 · 源码核查**：[src/pipeline.ts:62-79](https://github.com/PerryLink/dsh-observe/blob/51cdec9172b4a8d4a0148240997ad209926a733c/src/pipeline.ts#L62-L79)

新记录停用后被丢弃，队列满转存。

<details>
<summary>查看原文（18行）</summary>

```text
  push(record: ExportRecord): void {
    if (this.disposed) return
    if (!this.options.isEnabled()) {
      this.options.onMetric({
        name: 'observe.dropped',
        kind: 'counter',
        unit: 'records',
        value: 1,
        attributes: { reason: 'disabled', backend: this.options.name },
      })
      return
    }
    if (this.queue.length < this.options.batch.maxQueueRecords) {
      this.queue.push(record)
      if (this.queue.length >= this.options.batch.maxRecords) this.kick()
      return
    }
    void this.options.spool.push(this.options.name, [record]).catch((error: unknown) => {
```

</details>

**依据 4 · 源码核查**：[src/pipeline.ts:96-118](https://github.com/PerryLink/dsh-observe/blob/51cdec9172b4a8d4a0148240997ad209926a733c/src/pipeline.ts#L96-L118)

发送走待重试或队列，全程未按 enabled 清空。

<details>
<summary>查看原文（23行）</summary>

```text
  private async flushOnce(): Promise<void> {
    if (this.inFlight || this.disposed) return
    const batch = this.pending ?? this.queue.splice(0, this.options.batch.maxRecords)
    if (batch.length === 0) return
    this.inFlight = true
    try {
      await this.options.sink.exportSpans(batch)
      this.consecutiveFailures = 0
      this.pending = undefined
    } catch (error) {
      this.consecutiveFailures += 1
      this.pending = batch
      if (this.consecutiveFailures >= this.options.retry.maxAttempts) {
        this.pending = undefined
        this.consecutiveFailures = 0
        await this.options.spool.push(this.options.name, batch)
        this.options.onMetric({
          name: 'observe.spooled',
          kind: 'counter',
          unit: 'records',
          value: batch.length,
          attributes: { backend: this.options.name },
        })
```

</details>

**依据 5 · 源码核查**：[src/pipeline.ts:151-177](https://github.com/PerryLink/dsh-observe/blob/51cdec9172b4a8d4a0148240997ad209926a733c/src/pipeline.ts#L151-L177)

旧缓冲可能继续发送并按成功删除。

<details>
<summary>查看原文（27行）</summary>

```text
  async drainSpool(): Promise<void> {
    if (this.inFlight || this.disposed) return
    const { batches, records } = this.options.spool.peek(this.options.name, this.options.batch.maxRecords)
    if (records.length === 0) return
    this.inFlight = true
    try {
      await this.options.sink.exportSpans(records)
      await this.options.spool.remove(batches)
      this.consecutiveFailures = 0
      this.options.onMetric({
        name: 'observe.spool_flushed',
        kind: 'counter',
        unit: 'records',
        value: records.length,
        attributes: { backend: this.options.name },
      })
    } catch (error) {
      this.options.onMetric({
        name: 'observe.export_failures',
        kind: 'counter',
        unit: 'requests',
        value: 1,
        attributes: { backend: this.options.name, kind: 'buffer' },
      })
      this.options.logger.warn(`${this.options.name}: buffer drain failed: ${error instanceof Error ? error.message : String(error)}`)
    } finally {
      this.inFlight = false
```

</details>

**依据 6 · 源码核查**：[src/pipeline.ts:185-202](https://github.com/PerryLink/dsh-observe/blob/51cdec9172b4a8d4a0148240997ad209926a733c/src/pipeline.ts#L185-L202)

卸载会尝试收尾发送及失败存储。

<details>
<summary>查看原文（18行）</summary>

```text
  async dispose(): Promise<void> {
    this.disposed = true
    if (this.retryTimer !== undefined) {
      clearTimeout(this.retryTimer)
      this.retryTimer = undefined
    }
    const batch = [...(this.pending ?? []), ...this.queue]
    this.queue = []
    this.pending = undefined
    if (batch.length === 0) return
    try {
      await this.options.sink.exportSpans(batch)
    } catch {
      try {
        await this.options.spool.push(this.options.name, batch)
      } catch (error) {
        this.options.logger.warn(`${this.options.name}: final buffer spill failed: ${error instanceof Error ? error.message : String(error)}`)
      }
```

</details>

**依据 7 · 源码核查**：[src/spool.ts:117-133](https://github.com/PerryLink/dsh-observe/blob/51cdec9172b4a8d4a0148240997ad209926a733c/src/spool.ts#L117-L133)

缓冲限额及淘汰。

<details>
<summary>查看原文（17行）</summary>

```text
    let dropped = 0
    if (kept.length > this.maxBufferRecords) {
      dropped += kept.length - this.maxBufferRecords
      kept = kept.slice(kept.length - this.maxBufferRecords)
    }
    while (this.bufferedRecords + kept.length > this.maxBufferRecords) {
      const oldest = this.ordered()[0]
      if (oldest === undefined) break
      await this.table.delete(oldest[0])
      this.bufferedRecords -= oldest[1].records.length
      dropped += oldest[1].records.length
    }
    const key = batchKey(backend, this.nextSeq)
    this.nextSeq += 1
    await this.table.put(key, { createdAt: Date.now(), records: kept })
    this.bufferedRecords += kept.length
    if (dropped > 0) this.onDropped(dropped)
```

</details>

#### 缺口

- 真实网络故障的丢弃、重试与数据重复量未知
  **影响**：无法作为强完整性审计
  **进一步探讨**：在隔离接收端模拟可恢复中断并核首尾唯一 ID、队列和实际落地数量

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样用最小样本判断是否够用，如何验证停用语义？

**研究主题**：采用判断、新假设与验证

#### 完整回答

适合已经维护 DSH 和可控观测接收端的开发者，从不敏感测试会话开始，先关模型正文和不需要的跨度族，复查工具输入输出仍需单独考虑。如果只需要默认会话错误提示，查看原生日志更省部署。对照一个工具错误和一个正常回合，检查缺失跨度、计时与程序实际结果。如果无法限定数据、排空行为超出自己的预期或缓冲持续错误，就恢复原有诊断和配置。一个可验证的假设是把“停采新记录”和“阻断既有外发”作为明确的两个操作，并给出可核队列收据；用同一批断网恢复时的跨度做对照，看操作者是否能正确预判停止后的网络发送。若当前界面在实测中已经足以控制，或额外动作让管理更加困难，则不应改变。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:223-239](https://github.com/PerryLink/dsh-observe/blob/51cdec9172b4a8d4a0148240997ad209926a733c/src/index.ts#L223-L239)

状态面提供队列、存储及停用开关。

<details>
<summary>查看原文（17行）</summary>

```text
    await ctx.plugin(observeRemotePlugin({
      getStatus: (): ObserveStatus => ({
        enabled,
        backends: {
          otlp: resolved.otlp !== undefined,
          langfuse: resolved.langfuse !== undefined,
        },
        queueDepth: { otlp: depthOf('otlp'), langfuse: depthOf('langfuse') },
        spool: spool.counts(),
      }),
      setEnabled: (value: boolean) => {
        enabled = value
        logger.info(value ? 'exporting re-enabled' : 'exporting disabled (kill switch): new records are dropped until re-enabled')
        if (value) {
          for (const pipeline of pipelines) pipeline.kick()
        }
      },
```

</details>

**依据 2 · 源码核查**：[src/pipeline.ts:151-177](https://github.com/PerryLink/dsh-observe/blob/51cdec9172b4a8d4a0148240997ad209926a733c/src/pipeline.ts#L151-L177)

现有出流没有停用时对旧批清空注意点。

<details>
<summary>查看原文（27行）</summary>

```text
  async drainSpool(): Promise<void> {
    if (this.inFlight || this.disposed) return
    const { batches, records } = this.options.spool.peek(this.options.name, this.options.batch.maxRecords)
    if (records.length === 0) return
    this.inFlight = true
    try {
      await this.options.sink.exportSpans(records)
      await this.options.spool.remove(batches)
      this.consecutiveFailures = 0
      this.options.onMetric({
        name: 'observe.spool_flushed',
        kind: 'counter',
        unit: 'records',
        value: records.length,
        attributes: { backend: this.options.name },
      })
    } catch (error) {
      this.options.onMetric({
        name: 'observe.export_failures',
        kind: 'counter',
        unit: 'requests',
        value: 1,
        attributes: { backend: this.options.name, kind: 'buffer' },
      })
      this.options.logger.warn(`${this.options.name}: buffer drain failed: ${error instanceof Error ? error.message : String(error)}`)
    } finally {
      this.inFlight = false
```

</details>

**依据 3 · 源码核查**：[cordis.patch.yml:41-82](https://github.com/PerryLink/dsh-observe/blob/51cdec9172b4a8d4a0148240997ad209926a733c/cordis.patch.yml#L41-L82)

初始配置可控制部分正文和类别，不能等同所有敏感数据隐藏。

<details>
<summary>查看原文（42行）</summary>

```text
        # Span families to capture.
        capture:
          turns: true
          steps: true
          tools: true
          llm: true
        # LLM prompt/completion capture policy. `false` records only sizes
        # and counts, never bodies. `completion: false` drops the answer AND
        # the reasoning body; `reasoning` only narrows it further. Reasoning
        # is exported separately (gen_ai.completion.reasoning), never merged
        # into gen_ai.completion, and may quote user input verbatim — evaluate
        # the compliance impact before exporting it.
        llm:
          prompt: true
          completion: true
          reasoning: true
        # Metadata capture switches. `cwd` is a local path — off by default.
        metadata:
          sessionId: true
          cwd: false
          agentPreset: true
          model: true
        # Metric families to export.
        metrics:
          tokens: true
          cost: true
          contextTokens: true
        # Pricing table for the cost metric (USD per token, first match
        # wins). Empty by default: no prices are hardcoded in the plugin.
        pricing: []
        # Pre-send sanitization policy. Key-name redaction always includes
        # key/token/secret/password/authorization/credential/apiKey;
        # redactPatterns are additional regular expressions.
        sanitize:
          enabled: true
          redactKeys: []
          redactPatterns: []
          truncatePromptChars: 4000
          truncateCompletionChars: 4000
          truncateToolInputChars: 2000
          truncateToolOutputChars: 2000
          truncateAttributeChars: 512
```

</details>

#### 缺口

- 同版本后台诊断和数据停止未验收
  **影响**：影响生产环境采用风险
  **进一步探讨**：对一条故障和一条成功调用，同时记录出口数据、停用时外发与回滚情况

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
