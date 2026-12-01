# OSS Prompt Optimizer

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[a9b83da](https://github.com/seven282/oss-prompt-optimizer/tree/a9b83da5a77c7f3c1f0c78254db7ff911f4f29ec)

<!-- BEGIN META -->
[![GitHub ★ 30](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=30&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/seven282/oss-prompt-optimizer) [![npm 30d 3,563](https://img.shields.io/static/v1?label=npm+30d&message=3%2C563&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/oss-prompt-optimizer) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/oss-prompt-optimizer)
<!-- END META -->

> **功能**：在 DeepSeek Harness 内调用宿主模型，将原始指令改写为更明确的任务提示，并提供命令和可选自动改写。

> **亮点**：[Q01](#research-q01) 在会话中同时支持显式调用和可选改写。[Q02](#research-q02) 共用结构校验，失败能保留原文。

> **主要限制**：[Q02](#research-q02) 格式通过不代表结果合格。[Q03](#research-q03) 上下文及附加模型调用涉及数据与成本。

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
  - [Q01 · 团队整理重复说明或写作任务时，输入如何经优化服务转变为可比较版本？](#detail-section-11)
  - [Q02 · 格式通过、多候选选择与真正任务质量有何差别？](#detail-section-12)
  - [Q03 · 使用宿主模型和自适应记录时，最少要核对哪些成本及数据流？](#detail-section-13)
  - [Q04 · 以原任务约束和成本作为验收，能否验证改写真正有价值？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：处理重复写作或开发说明，需要固定交付结构又想保留原始约束的 DSH 用户。

人工检查与可重用提示模板不需要额外模型调用。插件把部分规范化纳入会话，仍要验证是否保留原需求。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 用途 | 条件或边界 |
| --- | --- | --- |
| 显式改写 | 生成候选提示 | 依模型路由，并复核原意 |
| 自动监听 | 可选处理匹配消息 | 失败保留原文，作用域需核 |
| 结果校验 | 检查输出形式 | 任务质量另验 |

**流程与依赖**

| 依赖或条件 | 是否必需 | 用途 | 失败时 |
| --- | --- | --- | --- |
| DSH LLM 和消息组装 | 是 | 生成改写 | 继续原输入或人工写 |
| 合适模型路由 | 是 | 执行额外模型调用 | 保持原流程 |
| Web、工具、命令服务 | 按入口 | 触发与查看 | 未装载的入口不可用 |

| 步骤 | 用户动作 | 成功判据 |
| --- | --- | --- |
| 准备 | 选公开任务并核路由 | 不附带未知上下文 |
| 试用 | 显式改写并人工比对 | 保持约束及交付 |
| 结束 | 不合格就退回原文 | 不启用全量模式 |

| 阶段 | 现金与资源成本 | 人工投入 | 已知与未知 |
| --- | --- | --- | --- |
| 首次 | 额外模型调用 | 固定任务和配置 | 金额未测 |
| 持续 | 候选和裁判调用、状态 | 审改写及数据 | 节时未知 |
| 退出 | 状态与账单约束 | 回原消息和模板 | 供应商留存待核 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 正常改写 | 各入口共享模型和形式门槛 | 真实交付准确率 |
| 可退方式 | 自动失败保留原文 | 兼容环境的表现 |

> **思考**：[Q02](#research-q02) 格式通过不代表结果合格。[Q03](#research-q03) 上下文及附加模型调用涉及数据与成本。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 在会话中同时支持显式调用和可选改写。[Q02](#research-q02) 共用结构校验，失败能保留原文。

按宿主服务可用性独立注册，统一格式检验并给模型流设置期限。持久化和上下文有额外边界。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 格式通过不代表结果合格。[Q03](#research-q03) 上下文及附加模型调用涉及数据与成本。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 用公开文本显式试一次，检查路由、上下文和结果。[Q02](#research-q02) 文本约束有差异就回原流程。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定代码支持模型改写、格式检验及失败回退。实际任务收益、保存结果和供应商侧数据处理未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/index.ts、src/optimizer.ts、src/hook.ts、src/validate.ts、src/config.ts、src/persistence.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核对正常提示改写与既有宿主挂载、失败、成本和数据。未执行目标代码、模型请求或对照。
- 下一步：固定同一合法非敏感任务，分别提交原文、模板及改写，以独立验收记录质量和附加调用。

**分析版本**

- **仓库**：[seven282/oss-prompt-optimizer](https://github.com/seven282/oss-prompt-optimizer)
- **版本号**：1.13.4（[固定提交 a9b83da](https://github.com/seven282/oss-prompt-optimizer/tree/a9b83da5a77c7f3c1f0c78254db7ff911f4f29ec)）
- **版本日期**：2026-11-24（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 用独立结果和附加成本验证改写，在相同任务下与原文、模板对照。

固定同一合法非敏感任务，分别提交原文、模板及改写，以独立验收记录质量和附加调用。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 12 | 3588 | — | — | 43735 |
| .js | source | 41 | 11154 | 7858 | 3148 | — |
| .mjs | source | 9 | 3507 | 2568 | 649 | — |
| .ts | source | 40 | 12035 | 7631 | 3680 | — |
| .ts | test | 41 | 14078 | 11501 | 1160 | — |

</details>

**活跃度**

[![Issue 未关闭 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=5&color=737b86&logo=github)](https://github.com/seven282/oss-prompt-optimizer/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/seven282/oss-prompt-optimizer/issues?q=is%3Aissue+created%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z)

暂未获取：近30天关闭。

统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断 DSH 用户能否审查并采用提示改写，区分格式通过、实际任务质量、模型成本与会话隐私。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 团队整理重复说明或写作任务时，输入如何经优化服务转变为可比较版本？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

开发者或写作者如果经常给 DSH 同类简短任务，希望稳定说明目标和交付结构，可以选择命令或模型工具。服务按可用宿主依赖注册工具、提示指引和命令，并可选挂前置钩子。自动模式平常由显式前缀触发，另有可配置的全量模式；钩子只尝试首个符合消息，成功时替换该用户消息，失败保留原文。启用上下文时会取当前输入以前的片段。与手工维护提示模板相比，它省去部分改写步骤，但用户须保留原意和逐项比较。合格结果是改写仍保留约束且相同任务可核查完成。

#### 证据与依据

**依据 1 · 源码核查**：[src/optimizer.ts:369-381](https://github.com/seven282/oss-prompt-optimizer/blob/a9b83da5a77c7f3c1f0c78254db7ff911f4f29ec/src/optimizer.ts#L369-L381)

宿主工具、提示、命令和自动监听分别注册。

<details>
<summary>查看原文（13行）</summary>

```text
    followVolatileUpdates(ctx, this.config, this.rawConfig)
    // 1.8.2：每个功能各自门禁。任一服务缺失 → 只有那个功能消失。
    const capabilities = this.capabilities
    scopedInject(ctx, ['tools'], (scoped) => {
      registerPromptOptimizeTool(scoped, this.config, this, capabilities)
    })
    scopedInject(ctx, ['systemPrompt'], (scoped) => {
      registerPromptOptimizeGuidance(scoped)
    })
    registerAutoOptimizeHook(ctx, this.config, this, capabilities)
    scopedInject(ctx, ['commands'], (scoped) => {
      registerOptimizeCommand(scoped, this)
    })
```

</details>

**依据 2 · 源码核查**：[src/hook.ts:89-119](https://github.com/seven282/oss-prompt-optimizer/blob/a9b83da5a77c7f3c1f0c78254db7ff911f4f29ec/src/hook.ts#L89-L119)

选择触发消息并按需带上下文。

<details>
<summary>查看原文（31行）</summary>

```text
  const prefix = config.autoOptimizePrefix
  ctx.on('agent/pre-step', async (payload, next) => {
    let attempted = false
    let replaced = false
    const nextMessages: UserMessage[] = []
    for (let index = 0; index < payload.messages.length; index++) {
      const message = payload.messages[index]
      const text = messageText(message)
      // All-mode (config `autoOptimizeAll` or the runtime `/auto-optimize`
      // switch) optimizes every non-empty text message; otherwise only
      // trigger-prefixed messages are eligible.
      const allMode = service.isAutoOptimizeAll()
      const matches = allMode ? text.trim().length > 0 : isTriggered(text, prefix)
      if (!attempted && matches) {
        attempted = true
        const instruction = (allMode ? text : text.slice(prefix.length)).trim()
        // Context-aware mode: the messages before this one are the
        // conversation context; the instruction itself is excluded.
        const context = config.contextAware
          ? gatherConversationContext(payload.messages.slice(0, index), {
              maxMessages: config.contextMaxMessages,
              maxTokens: config.contextMaxTokens,
            })
          : ''
        try {
          const result = await service.optimize(instruction, {
            signal: payload.signal,
            ...(context.length > 0 ? { context } : {}),
          })
          if (result.optimized) {
            nextMessages.push(optimizedMessage(result.prompt, config.hookIncludeOriginal, instruction, capabilities))
```

</details>

**依据 3 · 源码核查**：[src/hook.ts:118-131](https://github.com/seven282/oss-prompt-optimizer/blob/a9b83da5a77c7f3c1f0c78254db7ff911f4f29ec/src/hook.ts#L118-L131)

仅成功输出才替换，失败继续原文。

<details>
<summary>查看原文（14行）</summary>

```text
          if (result.optimized) {
            nextMessages.push(optimizedMessage(result.prompt, config.hookIncludeOriginal, instruction, capabilities))
            replaced = true
            continue
          }
        } catch {
          // Optimization failed (model error, timeout, cancellation): keep the
          // original message and let the step proceed unoptimized.
        }
      }
      nextMessages.push(message)
    }
    if (!replaced) return next()
    return { kind: 'enter', messages: nextMessages }
```

</details>

#### 缺口

- 未验证自动路径能否在真实宿主稳定保留全部输入意图。
  **影响**：适合先以显式命令观察。
  **进一步探讨**：固定一组非敏感业务请求，人工比较原文和改写。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 格式通过、多候选选择与真正任务质量有何差别？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

结构校验共享纯文本、分节和角色／任务／目标的形式要求，能判缺节或空内容，不能判需求漂移或结果正确。模型流以超时信号调用并接收分块，对部分流异常后无法给成功输出。多候选路径增加生成和裁判成本，而且裁判同样是模型输出。比较原文、模板和改写，应按最终任务合格率计量，不能以优化器自身得分代替。遇到超时或错误可保留原输入，若人工发现改写偏离则应停止自动模式。

#### 证据与依据

**依据 1 · 源码核查**：[src/validate.ts:324-347](https://github.com/seven282/oss-prompt-optimizer/blob/a9b83da5a77c7f3c1f0c78254db7ff911f4f29ec/src/validate.ts#L324-L347)

共享形式契约供主流程和评价使用。

<details>
<summary>查看原文（24行）</summary>

```text
 * Output validation shared by the main pipeline, the refinement round and the
 * evaluation harness (1.11.0): `plain` forbids section headings
 * (`hasPlainOutput`), `sections` requires all four headings optionally with a
 * per-section content floor, `role-task-goal` requires the three labels.
 *
 * It lives here rather than in `optimizer.ts` because the evaluation harness
 * must score against EXACTLY the contract the pipeline enforces — two copies
 * would let "what we accept" and "what we measure" drift apart, which is the
 * one failure an eval harness cannot afford. Keeping one implementation also
 * guarantees both the first attempt and the refinement round apply the same
 * rules (the refinement round used to skip the plain-style heading check).
 */
export function validateOutput(
  text: string,
  outputStyle: 'sections' | 'plain' | 'role-task-goal',
  minSectionChars: number,
): boolean {
  return outputStyle === 'plain'
    ? hasPlainOutput(text, minSectionChars)
    : outputStyle === 'role-task-goal'
      ? hasValidRoleTaskGoal(text, minSectionChars)
      : minSectionChars > 0
        ? hasValidSections(text, minSectionChars)
        : hasAllSections(text)
```

</details>

**依据 2 · 源码核查**：[src/optimizer.ts:2387-2418](https://github.com/seven282/oss-prompt-optimizer/blob/a9b83da5a77c7f3c1f0c78254db7ff911f4f29ec/src/optimizer.ts#L2387-L2418)

设置超时及流式模型调用。

<details>
<summary>查看原文（32行）</summary>

```text
    const budget = deadline(signal, this.config.timeoutMs, PROMPT_OPTIMIZER_TIMEOUT_CODE)
    // Provider-reported usage of THIS call (1.10.0). Captured from the `usage`
    // chunk rather than read off the assembler afterwards, because the
    // assembler is block-scoped to the `try` — and because a stream that dies
    // mid-flight never reaches the read-after-success path.
    let callUsage: TokenUsage | undefined
    try {
      const options = deepFreeze({
        provider: route.provider,
        model: route.model,
        ...(route.reasoningEffort !== undefined ? { reasoningEffort: route.reasoningEffort } : {}),
        messages,
        system,
        temperature,
        maxTokens,
        signal: budget.signal,
      })
      const assembler = new BlockAssembler()
      // 流式早期终止（latency P1-1）：仅首调（无续传）启用，且**默认关闭**
      // （earlyStop: false，输出完整优先——1.4.5 起）。显式开启时：输出通过
      // 结构校验（每段实质字符 ≥ 加固门槛）并进入"收尾期"（连续若干 chunk
      // 增量低于阈值 = 模型在凑字/收尾），且当前停在句子边界、总长足够，
      // 才提前停流——长尾不再消耗时长。
      // 加固（1.4.5）：minSectionChars 默认 10 太低，骨架刚出现即"达标"会把
      // 正在填充的正文误判为收尾（中文逐字流增量小），导致半句截断。
      const earlyStop = continueFrom === undefined && this.config.earlyStop
      let streamed = ''
      let tailChunks = 0
      let tailLen = -1
      const { chunks: earlyStopTailChunks, growth: earlyStopTailGrowth } = this.getEarlyStopThresholds()
      for await (const chunk of this.ctx.llm.stream(options)) {
        budget.signal.throwIfAborted()
```

</details>

**依据 3 · 源码核查**：[src/optimizer.ts:1802-1811](https://github.com/seven282/oss-prompt-optimizer/blob/a9b83da5a77c7f3c1f0c78254db7ff911f4f29ec/src/optimizer.ts#L1802-L1811)

每个候选及裁判带来额外调用，默认单候选。

<details>
<summary>查看原文（10行）</summary>

```text
  /**
   * Best-of-N selection (1.12.0 P1-A): generate `selectCandidates` candidate
   * prompts for ONE instruction and adopt the best.
   *
   * Cost model, stated because it is the whole trade: N candidates cost up to
   * N times the generation calls (the configured `maxCalls` budget applies
   * WITHIN a candidate, so the worst case is N× that), plus one judge call per
   * gate-passing candidate. It is off by default (`selectCandidates: 1`) and
   * the default N is deliberately 3 — enough for the draw to differ, small
   * enough that a failure is affordable.
```

</details>

**依据 4 · 源码核查**：[src/hook.ts:123-131](https://github.com/seven282/oss-prompt-optimizer/blob/a9b83da5a77c7f3c1f0c78254db7ff911f4f29ec/src/hook.ts#L123-L131)

失败后原消息继续。

```text
        } catch {
          // Optimization failed (model error, timeout, cancellation): keep the
          // original message and let the step proceed unoptimized.
        }
      }
      nextMessages.push(message)
    }
    if (!replaced) return next()
    return { kind: 'enter', messages: nextMessages }
```

#### 缺口

- 没有同模型同任务的实际对照。
  **影响**：不能宣称优化提高成功率或节省时间。
  **进一步探讨**：用事先定义的合格输出和人工核对步骤比较三种路径。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 使用宿主模型和自适应记录时，最少要核对哪些成本及数据流？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

必需宿主 LLM、消息构建和流组装，部分入口还需要宿主工具、命令或 Web 界面。路由取成对配置模型或宿主默认模型。若它调用外部服务，启用上下文会把允许范围内聊天文本加入另一次模型调用，需要检查发送条件。默认允许保存状态，episode 裁剪删除原 input 字段但其余派生状态和事件应另核，不能称零保留。一次小样显式使用并关闭上下文和多候选，可减少附加传输和调用，再检查实际令牌、等待和停止条件；费用、时长和保存体积均未实测。

#### 证据与依据

**依据 1 · 源码核查**：[src/optimizer.ts:384-409](https://github.com/seven282/oss-prompt-optimizer/blob/a9b83da5a77c7f3c1f0c78254db7ff911f4f29ec/src/optimizer.ts#L384-L409)

宿主消息与流能力缺失返回错误。

<details>
<summary>查看原文（26行）</summary>

```text
  /**
   * Whether the host can assemble a streamed model response. When false,
   * `/optimize` reports `UNSUPPORTED_ENV` instead of fabricating a result.
   */
  canAssembleStream(): boolean {
    return this.capabilities.BlockAssembler !== null && this.capabilities.createUserMessage !== null
  }

  /** Capability probe result, exposed for status rendering and tests. */
  hostCapabilities(): Capabilities {
    return this.capabilities
  }

  /**
   * Error raised when the host lacks the exports this operation needs. The
   * message names the missing capability so the failure is actionable without
   * reading the source.
   */
  private unsupportedEnv(what: string): OptimizeError {
    const missing: string[] = []
    if (this.capabilities.createUserMessage === null) missing.push('@deepseek-ai/dsh-llm#createUserMessage')
    if (this.capabilities.BlockAssembler === null) missing.push('@deepseek-ai/dsh-llm#BlockAssembler')
    return new OptimizeError(
      OptimizeErrorCode.UNSUPPORTED_ENV,
      `prompt-optimizer: ${what} is unavailable — host does not expose ${missing.join(', ')}`,
    )
```

</details>

**依据 2 · 源码核查**：[src/optimizer.ts:2493-2513](https://github.com/seven282/oss-prompt-optimizer/blob/a9b83da5a77c7f3c1f0c78254db7ff911f4f29ec/src/optimizer.ts#L2493-L2513)

路由来自成对配置或默认模型服务。

<details>
<summary>查看原文（21行）</summary>

```text
    const { provider, model } = this.config
    if (provider !== undefined && model !== undefined) {
      if (provider.length === 0 || model.length === 0) {
        throw new OptimizeError(OptimizeErrorCode.NO_MODEL_ROUTE, 'prompt-optimizer: provider and model must be non-empty strings')
      }
      return { provider, model }
    }
    if (provider !== undefined || model !== undefined) {
      throw new OptimizeError(OptimizeErrorCode.NO_MODEL_ROUTE, 'prompt-optimizer: provider and model must be configured together')
    }
    const selection = this.ctx.get('agentDefaultModel')?.currentSelection()
    if (selection === undefined) {
      throw new OptimizeError(
        OptimizeErrorCode.NO_MODEL_ROUTE,
        'prompt-optimizer: no model route; configure provider and model, or mount the agentDefaultModel service',
      )
    }
    return {
      provider: selection.provider,
      model: selection.model,
      reasoningEffort: selection.reasoningEffort,
```

</details>

**依据 3 · 源码核查**：[src/config.ts:489-513](https://github.com/seven282/oss-prompt-optimizer/blob/a9b83da5a77c7f3c1f0c78254db7ff911f4f29ec/src/config.ts#L489-L513)

自动、上下文、缓存和输出边界的默认设置。

<details>
<summary>查看原文（25行）</summary>

```text
  autoOptimize: z.boolean().default(true).volatile(),
  autoOptimizePrefix: z.string().default('/optimize '),
  extraInstructions: z.string(),
  examples: z.array(z.object({
    input: z.string().required(),
    output: z.string().required(),
  })),
  minSectionChars: z.number().step(1).min(0).max(10000).default(10),
  maxTokenRetryFactor: z.number().min(1).max(3).default(1.5),
  maxTokensCap: z.number().step(1).min(1).max(128000).default(8000),
  maxTotalTokens: z.number().step(1).min(0).default(20000),
  retryTemperatureStep: z.number().min(0).max(2).default(0.3),
  skipIfAlreadyOptimized: z.boolean().default(true),
  selfRefine: z.boolean().default(false),
  autoOptimizeAll: z.boolean().default(false),
  hookIncludeOriginal: z.boolean().default(false),
  cacheEnabled: z.boolean().default(true).volatile(),
  cacheMaxEntries: z.number().step(1).min(0).max(10000).default(200),
  cacheTtlMs: z.number().step(1).min(0).max(MAX_TIMER_DELAY_MS).default(600000),
  cacheFuzzyMatch: z.boolean().default(true),
  cacheFuzzyThreshold: z.number().min(0).max(1).default(0.6),
  senseNeeds: z.boolean().default(false),
  contextAware: z.boolean().default(true).volatile(),
  contextMaxMessages: z.number().step(1).min(0).max(100).default(10),
  contextMaxTokens: z.number().step(1).min(0).max(200000).default(800),
```

</details>

**依据 4 · 源码核查**：[src/config.ts:533-540](https://github.com/seven282/oss-prompt-optimizer/blob/a9b83da5a77c7f3c1f0c78254db7ff911f4f29ec/src/config.ts#L533-L540)

持久化默认启用。

```text
  earlyStopTailChunks: z.number().step(1).min(1).max(100).default(16),
  earlyStopTailGrowth: z.number().step(1).min(1).max(200).default(24),
  autoAdapt: z.boolean().default(true).volatile(),
  minAdaptEpisodes: z.number().step(1).min(5).max(100).default(10),
  persistState: z.boolean().default(true),
  stateFile: z.string().required(false),
  evalThreshold: z.number().min(0).max(1).default(0.6),
  evalRegressionTolerance: z.number().min(0).max(1).default(0.02),
```

**依据 5 · 源码核查**：[src/persistence.ts:98-108](https://github.com/seven282/oss-prompt-optimizer/blob/a9b83da5a77c7f3c1f0c78254db7ff911f4f29ec/src/persistence.ts#L98-L108)

裁剪输入文本后仍保留剩余记录和事件。

<details>
<summary>查看原文（11行）</summary>

```text
/** Crop episodes: strip the instruction text (privacy), keep the newest N. */
export function cropEpisodes(episodes: readonly Episode[], max = PERSIST_MAX_EPISODES): CroppedEpisode[] {
  return episodes.slice(-max).map((ep) => {
    const { input: _input, ...rest } = ep
    return rest
  })
}

/** Crop recent events to the newest N. */
export function cropEvents(events: readonly StatusEvent[], max = PERSIST_MAX_EVENTS): StatusEvent[] {
  return events.slice(-max)
```

</details>

#### 缺口

- 未独立检查模型供应商保留策略、每次调用成本和完整状态内容。
  **影响**：不能将其投入敏感上下文。
  **进一步探讨**：先以公开文本隔离试用并逐项核对实际模型路由、状态、耗时和账单。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 以原任务约束和成本作为验收，能否验证改写真正有价值？

**研究主题**：新假设与验证、贡献与相对优势

#### 完整回答

可以把原约束和最终任务结果配对以开展验证。用同一模型、固定请求和独立验收，比较直接请求、手写模板及显式改写。记录完整性、实际改动、失败率和附加调用。格式已通过而任务未改善是负对照。若质量稳定但额外成本不相称，就缩小到用户明确选择的场景，不自动替换全部文本。

#### 证据与依据

**依据 1 · 源码核查**：[src/validate.ts:336-348](https://github.com/seven282/oss-prompt-optimizer/blob/a9b83da5a77c7f3c1f0c78254db7ff911f4f29ec/src/validate.ts#L336-L348)

现有结构标准可用为对照。

<details>
<summary>查看原文（13行）</summary>

```text
export function validateOutput(
  text: string,
  outputStyle: 'sections' | 'plain' | 'role-task-goal',
  minSectionChars: number,
): boolean {
  return outputStyle === 'plain'
    ? hasPlainOutput(text, minSectionChars)
    : outputStyle === 'role-task-goal'
      ? hasValidRoleTaskGoal(text, minSectionChars)
      : minSectionChars > 0
        ? hasValidSections(text, minSectionChars)
        : hasAllSections(text)
}
```

</details>

**依据 2 · 源码核查**：[src/optimizer.ts:1802-1811](https://github.com/seven282/oss-prompt-optimizer/blob/a9b83da5a77c7f3c1f0c78254db7ff911f4f29ec/src/optimizer.ts#L1802-L1811)

多候选存在单独成本量。

<details>
<summary>查看原文（10行）</summary>

```text
  /**
   * Best-of-N selection (1.12.0 P1-A): generate `selectCandidates` candidate
   * prompts for ONE instruction and adopt the best.
   *
   * Cost model, stated because it is the whole trade: N candidates cost up to
   * N times the generation calls (the configured `maxCalls` budget applies
   * WITHIN a candidate, so the worst case is N× that), plus one judge call per
   * gate-passing candidate. It is off by default (`selectCandidates: 1`) and
   * the default N is deliberately 3 — enough for the draw to differ, small
   * enough that a failure is affordable.
```

</details>

**依据 3 · 源码核查**：[src/hook.ts:89-104](https://github.com/seven282/oss-prompt-optimizer/blob/a9b83da5a77c7f3c1f0c78254db7ff911f4f29ec/src/hook.ts#L89-L104)

显式和全量模式实际入口不同。

<details>
<summary>查看原文（16行）</summary>

```text
  const prefix = config.autoOptimizePrefix
  ctx.on('agent/pre-step', async (payload, next) => {
    let attempted = false
    let replaced = false
    const nextMessages: UserMessage[] = []
    for (let index = 0; index < payload.messages.length; index++) {
      const message = payload.messages[index]
      const text = messageText(message)
      // All-mode (config `autoOptimizeAll` or the runtime `/auto-optimize`
      // switch) optimizes every non-empty text message; otherwise only
      // trigger-prefixed messages are eligible.
      const allMode = service.isAutoOptimizeAll()
      const matches = allMode ? text.trim().length > 0 : isTriggered(text, prefix)
      if (!attempted && matches) {
        attempted = true
        const instruction = (allMode ? text : text.slice(prefix.length)).trim()
```

</details>

#### 缺口

- 没有结果级优化装置或验证数据。
  **影响**：不能确定值得长期使用的人群。
  **进一步探讨**：固定非敏感同类任务，独立评分并记录额外成本。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
