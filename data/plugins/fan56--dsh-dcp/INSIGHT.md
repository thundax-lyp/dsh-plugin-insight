# dsh-dcp

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[87ee9e5](https://github.com/fan56/dsh-dcp/tree/87ee9e51e79c211b28d9fc9e098ea782fa58ce40)

<!-- BEGIN META -->
[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/fan56/dsh-dcp) [![npm 30d 6,883](https://img.shields.io/static/v1?label=npm+30d&message=6%2C883&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@aiwayds/dsh-dcp) [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@aiwayds/dsh-dcp)
<!-- END META -->

> **功能**：在 DeepSeek Harness 中用确定性技术摘录替换模型摘要，提供上下文压缩命令和状态。

> **亮点**：同一固定上下文的摘要由本地规则决定，可检查工具调用、错误和待办如何进入简短检查点。[Q01](#research-q01)

> **主要限制**：上下文预算使用估计并多次删减，可能截掉约束。无额外词元指摘要阶段，不能代表全任务节省。[Q03](#research-q03)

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
  - [Q01 · 如何从长对话得到可继续的技术摘录？](#detail-section-11)
  - [Q02 · 自动触发、手动触发和异常恢复由谁负责？](#detail-section-12)
  - [Q03 · 摘要预算是否为硬约束，哪些历史可能被忽略？](#detail-section-13)
  - [Q04 · 安装后怎样确认收益，怎样回到原压缩路径？](#detail-section-14)
  - [Q05 · 怎样判断可追溯的事项保留比速度更重要？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：反复跑有大量结构化工具记录的长工程会话，需要在压缩后继续依据短摘要推进工作。[Q01](#research-q01)

作者比较的是默认模型总结，由宿主做压力触发、历史选区与提交。模型总结能表达散落的语义，固定规则更容易复核具体字段。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 规则摘要 | 本地生成短工程检查点 | 不能保证语义完整或精确 token 上限 |
| 自动与手动触发 | 选择指定时机压缩 | 依赖正确宿主版本与可压缩历史 |
| 统计与通知 | 查压缩范围与发生时间 | 显示不构成任务质量验收 |

**流程与依赖**

#### 启动与依赖

| 条件 | 是否必需 | 用途 | 失效时 |
| --- | --- | --- | --- |
| DSH 和 BasicCompactionEngine | 必需 | 生命周期、范围与提交 | 无法装载或压缩 |
| 命令服务 | 用 /dcp 时必需 | 主动触发及看状态 | 手动入口不可用 |
| 匹配宿主服务接口 | 必需 | 消息、agent idle 事件和版本 | 需回默认后端 |

#### 启动步骤

| 步骤 | 执行者和动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 1 | 独立 profile 启用并核对默认覆盖 | 宿主识别活动引擎 |
| 2 | 维护者运行有完整旧历史的样例 | 检查摘要和后续任务需求 |
| 3 | 不能续跑时恢复默认配置 | 保留原记录并确认新的活动引擎 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 未量化 | 验证宿主与长测试用例 | 存在兼容要求 |
| 持续 | 摘要无需另发模型请求 | 阅读检查点及调容量 | 总 token 未测 |
| 失败恢复 | 未量化 | 补写上下文或恢复默认配置 | 历史兼容待验证 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 确定性摘录 | 本地函数按规则生成 | 任务质量与恢复概率 |
| 跳过模型摘要 | 摘要链不发专用请求 | 整体成本和缓存收益 |
| 阶段可观察 | 统计和通知 | 复杂宿主环境的可用性 |

> **思考**：上下文预算使用估计并多次删减，可能截掉约束。无额外词元指摘要阶段，不能代表全任务节省。[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：同一固定上下文的摘要由本地规则决定，可检查工具调用、错误和待办如何进入简短检查点。[Q01](#research-q01)

保留宿主事务机制，摘要和可选 idle 触发从本地实现。统计与通知独立处理，异常展示不会反写已提交动作。

<a id="detail-section-5"></a>

### 1.4 主要限制

上下文预算使用估计并多次删减，可能截掉约束。无额外词元指摘要阶段，不能代表全任务节省。[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先对带已知报错、文件、约束和待办的长会话测试，核对压缩后的续跑。若遗漏关键语义，则保存原历史，切回默认压缩路径。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认引擎注册、抽取与触发。近期宿主运行兼容、压缩有效性和结果收益未测。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、lib/index.js、lib/summarizer.js、lib/command.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：静态检查插件固定源码。宿主基类内部语义以调用和作者说明为界，未执行插件、厂商模型或对照实验。
- 下一步：固定同一长任务、同宿主和模型，对照完整日志、摘要与后续操作，并记录超短摘要的最终预算。

**分析版本**

- **仓库**：[fan56/dsh-dcp](https://github.com/fan56/dsh-dcp)
- **版本号**：0.15.0（[固定提交 87ee9e5](https://github.com/fan56/dsh-dcp/tree/87ee9e51e79c211b28d9fc9e098ea782fa58ce40)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

给关键摘要项加可追溯索引可能改善续跑，需与默认模型和普通摘录做对照。[Q05](#research-q05)

固定同一长任务、同宿主和模型，对照完整日志、摘要与后续操作，并记录超短摘要的最终预算。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 4 | 572 | — | — | 7405 |
| .js | source | 6 | 1707 | 1073 | 528 | — |
| .mjs | source | 4 | 883 | 633 | 195 | — |
| .js | test | 11 | 2046 | 1730 | 166 | — |
| .mjs | test | 2 | 195 | 131 | 48 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-03），可前往 [GitHub Issues](https://github.com/fan56/dsh-dcp/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：长期在 DSH 跑代码任务时，确定性摘要能否在压缩后保留可继续工作的语义与常用硬信息，替换默认引擎的边界在哪里？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 如何从长对话得到可继续的技术摘录？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

适用于会话有大量有结构的工具活动、需要在压缩后知道当前目标和失败步骤的开发者。继承宿主压缩发动机，但把摘要替换成本地遍历和模板，而非发给另一个模型总结。遍历可遇到原用户文本、勾选待办、工具调用参数和报错第一行等，并将过去的检查点作为携带信息复用。可继续工作的合格产物仍须包括当前分支约束、重要文件和失败原因；如果约束只散落在没有特征的自然语言对话中，规则未必捕捉。作者给出压缩体验案例，该案例不能代替任务成功率与恢复对照。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:9-17](https://github.com/fan56/dsh-dcp/blob/87ee9e51e79c211b28d9fc9e098ea782fa58ce40/cordis.patch.yml#L9-L17)

禁用默认实例并插入 dsh-dcp。

```text
- id: compaction-basic
  name: '@deepseek-ai/dsh-compaction-basic'
  disabled: true
- insert:
    - id: dsh-dcp
      name: '@aiwayds/dsh-dcp'
      config:
        thresholdRatio: 0.7
        language: zh
```

**依据 2 · 源码核查**：[lib/index.js:393-415](https://github.com/fan56/dsh-dcp/blob/87ee9e51e79c211b28d9fc9e098ea782fa58ce40/lib/index.js#L393-L415)

本地摘要调用与宿主自动触发分工。

<details>
<summary>查看原文（23行）</summary>

```text
  async summarize(input, agent, signal) {
    signal?.throwIfAborted()
    try {
      return summarizeDeterministically(input, this.dcp)
    } catch (error) {
      const message = error instanceof Error ? error.message : String(error)
      throw new Error(`dsh-dcp deterministic summarization failed: ${message}`, { cause: error })
    }
  }

  /**
   * Automatic triggers (pressure, overflow): every committed region is
   * recorded through `compactRegion`, and ONE notice row is emitted per
   * trigger event — the parent's retry loop may commit several regions
   * before landing below the threshold, and stacking a near-duplicate row
   * per region is noise, while the stats below count each real compaction.
   */
  async compactIfNeeded(agent, trigger, signal) {
    const label = trigger === 'context-overflow' ? 'overflow' : 'auto'
    const result = await super.compactIfNeeded(agent, trigger, signal)
    if (result !== null) this[kAppendNotice](agent.session, result, label)
    return result
  }
```

</details>

**依据 3 · 源码核查**：[lib/summarizer.js:316-345](https://github.com/fan56/dsh-dcp/blob/87ee9e51e79c211b28d9fc9e098ea782fa58ce40/lib/summarizer.js#L316-L345)

按待办和工具活动抽取。

<details>
<summary>查看原文（30行）</summary>

```text
  const rememberTodoLines = (text) => {
    checkbox.lastIndex = 0
    for (const match of text.matchAll(checkbox)) {
      const item = match[2].trim()
      if (item.length === 0) continue
      if (match[1] === ' ') {
        if (!facts.pendingTodos.some((existing) => existing === item)) facts.pendingTodos.push(item)
      } else {
        const index = facts.pendingTodos.indexOf(item)
        if (index !== -1) facts.pendingTodos.splice(index, 1)
      }
    }
    for (const pattern of markers) {
      pattern.lastIndex = 0
      for (const match of text.matchAll(pattern)) {
        const item = match[1].trim()
        if (item.length > 0 && !facts.pendingTodos.some((existing) => existing === item)) facts.pendingTodos.push(item)
      }
    }
  }

  for (const message of messages) {
    if (message.role === 'assistant') {
      const text = textOf(message)
      if (text.trim().length > 0) {
        facts.lastAssistantText = text
        rememberTodoLines(text)
      }
      for (const block of message.content) {
        if (block.type !== 'tool-call') continue
```

</details>

**依据 4 · 源码核查**：[lib/summarizer.js:379-409](https://github.com/fan56/dsh-dcp/blob/87ee9e51e79c211b28d9fc9e098ea782fa58ce40/lib/summarizer.js#L379-L409)

报错首行、携带检查点与真实用户材料。

<details>
<summary>查看原文（31行）</summary>

```text
    // (required toolCallId, message-level isError): only their error lines
    // feed the checkpoint.
    if (message.role === 'tool') {
      const result = resultFirstLine(message)
      if (result === undefined) continue
      const isError = result.isError || errorRegexes.some((pattern) => pattern.test(result.line))
      if (!isError) continue
      const call = callsById.get(message.toolCallId ?? message.source?.callId)
      const who = call === undefined ? 'tool' : call.name
      facts.errors.push(`${who}: ${result.line}`)
      continue
    }

    // user-role messages: prior checkpoints, real user text, display rows
    const text = textOf(message)
    if (text.trim().length === 0) continue
    if (isCompactCheckpointSource(message.source)) {
      facts.carried = parseCheckpointSections(text)
      continue
    }
    // dsh-dcp's own compaction notices are transcript display rows: the model
    // learns nothing from them the checkpoint below does not already carry.
    // `plugin:dsh-dcp` is the V3→V4 session-log migration's spelling for
    // pre-migration rows (cast: no type declares the legacy namespace).
    const noticeKind = /** @type {string} */ (message.source?.kind)
    if (noticeKind === 'dsh-dcp' || noticeKind === 'plugin:dsh-dcp') continue
    if (isInjectedContext(message)) continue
    const intentText = noticeSummary(message) ?? text
    facts.lastUserText = intentText
    facts.intents.push(intentText)
    rememberTodoLines(intentText)
```

</details>

**依据 5 · 作者声明**：[README.md:20-40](https://github.com/fan56/dsh-dcp/blob/87ee9e51e79c211b28d9fc9e098ea782fa58ce40/README.md#L20-L40)

作者比较及单例效果声明。

<details>
<summary>查看原文（21行）</summary>

```text
### 与官方默认压缩的对比

| | 官方 compaction-basic | dsh-dcp |
|---|---|---|
| 摘要方式 | 每次调 LLM 重写 | 确定性代码抽取 |
| 每次压缩的模型调用 | 1 次 | **0 次** |
| 输出稳定性 | 同对话多次可能不同 | 相同输入永远相同 |
| 摘要内容 | 语义归纳 | 逐字保硬信息（路径/命令/报错/待办/用户原话） |
| 中文 | 依赖模型转写 | 原样保留 + CJK 计价 |
| 触发/保留/溢出/安全 | 官方 | **继承官方，完全相同** |
| 检查点格式 | 官方 | 兼容（可互相合并） |

设计上还吸收了 [opencode-dcp](https://github.com/Opencode-DCP/opencode-dynamic-context-pruning) 的思路（去重、清错、`/dcp` 命令、技术摘要），但按 dsh 的压缩接口重新实现——它服务于 opencode，dsh-dcp 服务于 dsh。

### CJK 适配

内容逐字保留、不做英文转写；token 计价按 CJK 真实密度（中/日/韩/全角约 2 字符/token），不沿用宿主"4 字符/token"对中文的低估——中文会话的摘要预算反映真实成本，不会被饿死，信息更密集。

### 真实 dsh 会话实测

一段约 8 万 token 的历史压成约 700 token（**~100x**），全程零 LLM 调用；缓存命中率几乎不变（压缩后总会有一个"冷请求"，任何后端都一样）。
```

</details>

#### 缺口

- 无同任务续跑结果
  **影响**：节省一次摘要调用可能牺牲任务理解
  **进一步探讨**：固定任务和宿主版本，在触发后检查能否恢复具体操作。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 自动触发、手动触发和异常恢复由谁负责？

**研究主题**：工程质量与复用、依赖、兼容与流程、功能与机制

#### 完整回答

构造先调用宿主 BasicCompactionEngine，再注册 /dcp，以及按助理消息累计的轮次计数。启用自动后在 idle 且达到间隔才调用 compactNow，同会话防重入；busy 或 cancelled 保留累计等待下次边界，其他失败告警并清除累计。手动命令和轮次干预共用宿主压缩 seam，摘要检查中止后同步运行。自动压力路径调用宿主方法，之后附展示通知；通知失败不会改变已提交结果。宿主依赖包含多个 peer 模块，组件没有宿主自身的锁与历史一致性实现，安装需核对具体版本。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:152-185](https://github.com/fan56/dsh-dcp/blob/87ee9e51e79c211b28d9fc9e098ea782fa58ce40/lib/index.js#L152-L185)

继承基类、状态和命令寿命。

<details>
<summary>查看原文（34行）</summary>

```text
  constructor(ctx, config = {}) {
    const { basic, dcp } = splitConfig(config)
    super(ctx, basic)
    // Constructor assignments, not class fields: Node 26's V8 silently drops
    // every symbol-keyed class field after the first one in a derived class
    // (plain string-keyed and base-class fields are unaffected).
    /** Per-session assistant-message counters since the last dsh-dcp compaction. */
    this[kRounds] = new WeakMap()
    /** Sessions whose next `compactNow` is a round-interval trigger, not manual. */
    this[kTriggerLabels] = new WeakMap()
    /** Sessions with a round-triggered compaction still in flight. */
    this[kRoundInFlight] = new WeakSet()
    /** Per-session compaction records for `/dcp` (weak so disposed sessions drop out). */
    this[kSessionStats] = new WeakMap()
    /** Per-session last routed `{provider, model}` for model-switch detection. */
    this[kRoutes] = new WeakMap()
    /** Sessions with a model-switch auto compaction waiting for an idle boundary. */
    this[kSwitchPending] = new WeakSet()
    this.dcp = { ...resolveDcpConfig(dcp) }
    this.dcpStats = { compactions: 0, shadowedTokens: 0, lastAt: null }
    this.pluginPath = fileURLToPath(import.meta.url)
    const engine = this
    // Bundled usage/config guide. Soft-guarded: engines constructed in exotic
    // hosts without the skill registry must still boot; losing the bundled
    // guide is non-fatal. On the real host, `skills` in `static inject`
    // guarantees the service is present (verified by scripts/smoke-boot.mjs).
    try {
      ctx?.skills?.registerProvider?.(() => skillProvider)
    } catch {
      // non-fatal — see comment above
    }
    ctx.effect(function* () {
      yield registerDcpCommand(ctx, engine, VERSION)
    }, 'dsh-dcp /dcp command lifecycle')
```

</details>

**依据 2 · 源码核查**：[lib/index.js:187-224](https://github.com/fan56/dsh-dcp/blob/87ee9e51e79c211b28d9fc9e098ea782fa58ce40/lib/index.js#L187-L224)

助手消息计数与 idle 触发。

<details>
<summary>查看原文（38行）</summary>

```text
    // the model-switch recency gate. Counting also continues while the round
    // trigger is disabled (`roundInterval: 0`), so `/dcp set roundInterval N`
    // can arm it mid-session and the switch gate stays meaningful.
    this[kRegisterAssistantMessageCounter]()
    if (this.config.auto) this[kRegisterRoundTrigger]()
    this[kRegisterModelSwitchWatch]()
  }

  /**
   * Unconditional per-session assistant-message counting: every assembled
   * assistant message is one completed LLM roundtrip, so this WeakMap is the
   * "rounds since the session's last committed compaction" clock shared by
   * the round trigger and the model-switch recency gate.
   */
  [kRegisterAssistantMessageCounter]() {
    const { ctx } = this
    ctx.on('session/event', (session, event) => {
      if (event.type !== 'assistant/message') return
      this[kRounds].set(session, (this[kRounds].get(session) ?? 0) + 1)
    })
  }

  /**
   * Round-interval trigger: once the session's assistant-message clock
   * (kept by `[kRegisterAssistantMessageCounter]`) reaches the configured
   * `roundInterval`, compact at the agent's next idle boundary through the
   * manual-compaction seam (`compactNow`). In-process subagents run through
   * the same session/event and agent/status dispatch, so continuable
   * children are covered exactly like the top-level session — and because
   * one-shot subagents emit many assistant messages inside a single turn,
   * they now trigger too.
   */
  [kRegisterRoundTrigger]() {
    const { ctx } = this
    ctx.on('agent/status', ({ agent, status }) => {
      if (status === 'idle') this[kMaybeRoundCompact](agent)
    })
  }
```

</details>

**依据 3 · 源码核查**：[lib/index.js:234-253](https://github.com/fan56/dsh-dcp/blob/87ee9e51e79c211b28d9fc9e098ea782fa58ce40/lib/index.js#L234-L253)

同会话单次与忙碌失败重试。

<details>
<summary>查看原文（20行）</summary>

```text
  [kMaybeRoundCompact](agent) {
    const interval = this.dcp.roundInterval
    if (!interval) return
    const session = agent?.session
    if (session === undefined || this[kRoundInFlight].has(session)) return
    if ((this[kRounds].get(session) ?? 0) < interval) return
    this[kTriggerLabels].set(session, 'round')
    this[kRoundInFlight].add(session)
    const settle = () => this[kRoundInFlight].delete(session)
    const consume = () => {
      this[kRounds].delete(session)
      settle()
    }
    void this.compactNow(agent, new AbortController().signal).then(consume, (error) => {
      if (error instanceof ManualCompactionError && (error.code === 'busy' || error.code === 'cancelled')) {
        return settle()
      }
      this.ctx.logger.warn(`round-interval compaction failed: ${error instanceof Error ? error.message : String(error)}`)
      consume()
    })
```

</details>

**依据 4 · 源码核查**：[lib/index.js:428-448](https://github.com/fan56/dsh-dcp/blob/87ee9e51e79c211b28d9fc9e098ea782fa58ce40/lib/index.js#L428-L448)

实际 super 方法及统计。

<details>
<summary>查看原文（21行）</summary>

```text
  async compactNow(agent, signal, sourceCommandId) {
    const session = agent.session
    const trigger = this[kTriggerLabels].get(session) ?? 'manual'
    try {
      const result = await super.compactNow(agent, signal, sourceCommandId)
      // `null` means no useful range existed: release the round counter so an
      // early-session interval boundary cannot retry every idle boundary.
      // Manual compactions share the release: a user-driven compact restarts
      // interval counting whether or not it found anything to compact.
      if (result === null) this[kRounds].delete(session)
      else this.recordCompaction(session, result, trigger)
      return result
    } finally {
      this[kTriggerLabels].delete(session)
    }
  }

  /** Stats and round-counter restart for every committed region. */
  async compactRegion(start, end, agent, signal) {
    const result = await super.compactRegion(start, end, agent, signal)
    this[kRecordStats](agent.session, result)
```

</details>

**依据 5 · 源码核查**：[lib/index.js:486-500](https://github.com/fan56/dsh-dcp/blob/87ee9e51e79c211b28d9fc9e098ea782fa58ce40/lib/index.js#L486-L500)

显示通知失败后仅警告。

<details>
<summary>查看原文（15行）</summary>

```text
  [kAppendNotice](session, result, trigger) {
    if (!this.dcp.notice) return
    const summary = boundContextSummary(noticeText(this.dcp.language, result.shadowedSeqs.length, result.shadowedTokenCount, trigger))
    try {
      session.append('user/message', createUserMessage({
        content: [{ type: 'text', text: summary }],
        // Producer-owned kind (dsh 0.1.7 removed the 'plugin' catch-all);
        // declared for checkJs in lib/sources.d.ts.
        source: { kind: 'dsh-dcp', form: 'notice', summary },
      }), { surfaceOp: 'append' })
    } catch (error) {
      // The compaction already committed; a display-row failure must never
      // surface as a compaction failure.
      const message = error instanceof Error ? error.message : String(error)
      this.ctx.logger.warn(`dsh-dcp notice append failed: ${message}`)
```

</details>

**依据 6 · 源码核查**：[package.json:57-73](https://github.com/fan56/dsh-dcp/blob/87ee9e51e79c211b28d9fc9e098ea782fa58ce40/package.json#L57-L73)

宿主相关 peer。

<details>
<summary>查看原文（17行）</summary>

```text
  "dependencies": {},
  "peerDependencies": {
    "@deepseek-ai/cordis": "^4.0.2",
    "@deepseek-ai/dsh-agent": ">=0.2.0-rc.2",
    "@deepseek-ai/dsh-brand": ">=0.2.0-rc.2",
    "@deepseek-ai/dsh-commands": ">=0.2.0-rc.2",
    "@deepseek-ai/dsh-compaction": ">=0.2.0-rc.2",
    "@deepseek-ai/dsh-compaction-basic": ">=0.2.0-rc.2",
    "@deepseek-ai/dsh-compaction-tool-result-pruner": ">=0.2.0-rc.2",
    "@deepseek-ai/dsh-invariants": ">=0.2.0-rc.2",
    "@deepseek-ai/dsh-llm": ">=0.2.0-rc.2",
    "@deepseek-ai/dsh-session": ">=0.2.0-rc.2",
    "@deepseek-ai/dsh-session-projection": ">=0.2.0-rc.2",
    "@deepseek-ai/dsh-skill": ">=0.2.0-rc.2",
    "@deepseek-ai/dsh-token-meter": ">=0.2.0-rc.2",
    "@deepseek-ai/schemastery": "^3.18.2"
  },
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 摘要预算是否为硬约束，哪些历史可能被忽略？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

目标预算是配置上限和区域估计 token 45% 两者取小，估算可考虑 CJK 密度。模板超限后降低分段、条目数与条目长度，最后回退到更短摘要，然后若仍超限就按字符切片。该最后切片最低 40 字且不再计算切片后 token，因此无法保证任何短输入严格达到目标。进入宿主后的最终长度、回滚或重试取决于宿主仍可用的预算；总请求节省也受补发和后续内容影响。抽取只覆盖能匹配形状的内容，逐字保留真实用户原文可能被条目预算截断。

#### 证据与依据

**依据 1 · 源码核查**：[lib/summarizer.js:84-110](https://github.com/fan56/dsh-dcp/blob/87ee9e51e79c211b28d9fc9e098ea782fa58ce40/lib/summarizer.js#L84-L110)

按配置使用 CJK 或 ASCII 估价。

<details>
<summary>查看原文（27行）</summary>

```text
 * Token heuristic, selectable by the `tokenEstimate` config:
 *
 * - `cjk` (default): CJK scripts at ~2 chars/token, ASCII at 4. The host
 *   meter prices every character at 4/token, which matches English but
 *   underestimates CJK by ~2x, so CJK-heavy regions get compacted late and
 *   starved of budget. This mode prices all CJK scripts near reality while
 *   staying identical to the host for pure-ASCII text.
 * - `ascii`: flat 4 chars/token for every character — exactly the host
 *   meter's numbers, for users who want byte-identical behavior.
 *
 * @param {string} text - text to price.
 * @param {'cjk'|'ascii'} [mode] - pricing mode.
 * @returns {number} estimated tokens.
 */
export function estimateTextTokens(text, mode = 'cjk') {
  const source = String(text)
  if (mode === 'ascii') return Math.ceil(source.length / 4)
  const cjk = (source.match(CJK_CHAR) ?? []).length
  return Math.ceil(cjk / 2 + (source.length - cjk) / 4)
}

/**
 * Token estimate for one message: text blocks and tool-call arguments. Tool
 * results are first-class role-`'tool'` messages since dsh 0.1.7 (the old
 * user-role `'tool-result'` block is gone), so their text blocks price through
 * the same `'text'` branch — the same content the host meter prices, minus its
 * per-block overhead.
```

</details>

**依据 2 · 源码核查**：[lib/summarizer.js:553-580](https://github.com/fan56/dsh-dcp/blob/87ee9e51e79c211b28d9fc9e098ea782fa58ce40/lib/summarizer.js#L553-L580)

目标、模板退化和字符截断。

<details>
<summary>查看原文（28行）</summary>

```text
export function summarizeDeterministically(input, dcp, estimateMessageLike = (message) => estimateMessageTokens(message, dcp.tokenEstimate)) {
  const facts = extractFacts(input.messages, dcp.language)
  const regionTokens = input.messages.reduce((total, message) => total + estimateMessageLike(message), 0)
  const targetTokens = Math.min(dcp.maxSummaryTokens, Math.floor(regionTokens * 0.45))
  const estimate = (text) => estimateMessageLike({ role: 'user', content: [{ type: 'text', text }], source: { kind: 'user' } })

  const attempts = [
    () => composeSummary(facts, dcp),
    () => composeSummary(facts, { ...dcp, sectionCap: 3, itemChars: 80, dropEmpty: true }),
    () => composeSummary(facts, { ...dcp, sectionCap: 2, itemChars: 60, dropEmpty: true }),
    () => composeTerse(facts, (key) => i18n[dcp.language][key], dcp.maxItemChars),
  ]

  let text = attempts[0]()
  for (const attempt of attempts.slice(1)) {
    if (estimate(text) <= targetTokens) break
    text = attempt()
  }
  if (estimate(text) > targetTokens) {
    text = text.slice(0, Math.max(40, targetTokens * 3)).trim()
  }

  return {
    summary: [{ type: 'text', text }],
    provider: 'dsh-dcp',
    model: 'deterministic-v1',
  }
}
```

</details>

**依据 3 · 源码核查**：[lib/summarizer.js:392-409](https://github.com/fan56/dsh-dcp/blob/87ee9e51e79c211b28d9fc9e098ea782fa58ce40/lib/summarizer.js#L392-L409)

排除某些显示与注入来源。

<details>
<summary>查看原文（18行）</summary>

```text
    // user-role messages: prior checkpoints, real user text, display rows
    const text = textOf(message)
    if (text.trim().length === 0) continue
    if (isCompactCheckpointSource(message.source)) {
      facts.carried = parseCheckpointSections(text)
      continue
    }
    // dsh-dcp's own compaction notices are transcript display rows: the model
    // learns nothing from them the checkpoint below does not already carry.
    // `plugin:dsh-dcp` is the V3→V4 session-log migration's spelling for
    // pre-migration rows (cast: no type declares the legacy namespace).
    const noticeKind = /** @type {string} */ (message.source?.kind)
    if (noticeKind === 'dsh-dcp' || noticeKind === 'plugin:dsh-dcp') continue
    if (isInjectedContext(message)) continue
    const intentText = noticeSummary(message) ?? text
    facts.lastUserText = intentText
    facts.intents.push(intentText)
    rememberTodoLines(intentText)
```

</details>

#### 缺口

- 未比较准确 token 与宿主预算交接
  **影响**：不能保证达到最大 token 或保持所有语义
  **进一步探讨**：让宿主固定同种 token meter，同时保存压缩摘要与后续请求。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 安装后怎样确认收益，怎样回到原压缩路径？

**研究主题**：效果与总成本、采用判断

#### 完整回答

可以先用独立 profile 的非关键开发demo，并保留同一会话材料和默认后端对照。测试要求每次触发能得到检查点，压缩后知道下一步、状态和约束。首次成本是核对宿主与复现样本；持续成本是调节摘要预算并查看丢失信息。该配置会禁用默认实例，恢复时需检查已撤掉覆盖并回到宿主默认配置，再用旧历史复查是否需要重新说清任务。当前只证明摘要函数没有模型调用，不能把这句话扩展到整项任务的总费用下降。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:9-17](https://github.com/fan56/dsh-dcp/blob/87ee9e51e79c211b28d9fc9e098ea782fa58ce40/cordis.patch.yml#L9-L17)

默认实例受 profile 覆盖。

```text
- id: compaction-basic
  name: '@deepseek-ai/dsh-compaction-basic'
  disabled: true
- insert:
    - id: dsh-dcp
      name: '@aiwayds/dsh-dcp'
      config:
        thresholdRatio: 0.7
        language: zh
```

**依据 2 · 源码核查**：[lib/index.js:393-415](https://github.com/fan56/dsh-dcp/blob/87ee9e51e79c211b28d9fc9e098ea782fa58ce40/lib/index.js#L393-L415)

替代的是摘要步骤。

<details>
<summary>查看原文（23行）</summary>

```text
  async summarize(input, agent, signal) {
    signal?.throwIfAborted()
    try {
      return summarizeDeterministically(input, this.dcp)
    } catch (error) {
      const message = error instanceof Error ? error.message : String(error)
      throw new Error(`dsh-dcp deterministic summarization failed: ${message}`, { cause: error })
    }
  }

  /**
   * Automatic triggers (pressure, overflow): every committed region is
   * recorded through `compactRegion`, and ONE notice row is emitted per
   * trigger event — the parent's retry loop may commit several regions
   * before landing below the threshold, and stacking a near-duplicate row
   * per region is noise, while the stats below count each real compaction.
   */
  async compactIfNeeded(agent, trigger, signal) {
    const label = trigger === 'context-overflow' ? 'overflow' : 'auto'
    const result = await super.compactIfNeeded(agent, trigger, signal)
    if (result !== null) this[kAppendNotice](agent.session, result, label)
    return result
  }
```

</details>

**依据 3 · 源码核查**：[lib/command.js:116-128](https://github.com/fan56/dsh-dcp/blob/87ee9e51e79c211b28d9fc9e098ea782fa58ce40/lib/command.js#L116-L128)

无范围、忙碌等不同结果。

<details>
<summary>查看原文（13行）</summary>

```text
/** `/dcp compact` — manual deterministic compaction through the seam. */
async function compactNow(ctx, invocation, engine) {
  try {
    const result = await ctx.compaction.compactNow(invocation.agent, invocation.signal, invocation.commandId)
    if (result === null) return success('No compactable history yet.')
    return success(
      `Compacted ${result.shadowedSeqs.length} history items (~${result.shadowedTokenCount} tokens) deterministically — no LLM call used.`,
      result.summarySeq,
    )
  } catch (error) {
    if (invocation.signal.aborted) return failure(FAILURE_TEXT.cancelled)
    if (error instanceof ManualCompactionError) return failure(FAILURE_TEXT[error.code] ?? error.message)
    throw error
```

</details>

#### 缺口

- 未验证切换回默认后端对现有摘要的兼容与保留
  **影响**：无法承诺恢复所有历史信号
  **进一步探讨**：在独立 profile 中比较安装、压缩、重启及移除。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎样判断可追溯的事项保留比速度更重要？

**研究主题**：新假设与验证

#### 完整回答

可在抽取摘要生成时增加标明来源位置的短索引，让用户或后续 Agent 检查哪些关键约束被保留。当前代码有结构化事实与预算逐渐删减，却未交付逐条追溯索引。对同一长工程任务比较默认模型摘要、现有抽取与含索引抽取，观察重新发现目标、恢复误操作、下一步可运行的比例及总 token。若索引导致超预算或没有改善续跑正确性，就保持当前模板并按任务选择原后端。

#### 证据与依据

**依据 1 · 源码核查**：[lib/summarizer.js:298-314](https://github.com/fan56/dsh-dcp/blob/87ee9e51e79c211b28d9fc9e098ea782fa58ce40/lib/summarizer.js#L298-L314)

抽取事实已有结构，未记录每条来源引用。

<details>
<summary>查看原文（17行）</summary>

```text
  const facts = /** @type {{messageCount: number, intents: string[], files: Map<string, {reads: number, writes: number}>, commands: string[], errors: string[], pendingTodos: string[], concepts: Set<string>, dupCounts: Map<string, {name: string, parsed: any, count: number}>, toolCallCount: number, lastUserText: string, lastAssistantText: string, carried: Map<string, string[]>}} */ ({
    messageCount: messages.length,
    intents: [],
    files: new Map(),
    commands: [],
    errors: [],
    pendingTodos: [],
    concepts: new Set(),
    dupCounts: new Map(),
    toolCallCount: 0,
    lastUserText: '',
    lastAssistantText: '',
    carried: new Map(),
  })
  const callsById = new Map()
  const errorRegexes = errorPatterns(language)
  const { checkbox, markers } = todoPatterns(language)
```

</details>

**依据 2 · 源码核查**：[lib/summarizer.js:553-577](https://github.com/fan56/dsh-dcp/blob/87ee9e51e79c211b28d9fc9e098ea782fa58ce40/lib/summarizer.js#L553-L577)

预算策略将延长版也需削减。

<details>
<summary>查看原文（25行）</summary>

```text
export function summarizeDeterministically(input, dcp, estimateMessageLike = (message) => estimateMessageTokens(message, dcp.tokenEstimate)) {
  const facts = extractFacts(input.messages, dcp.language)
  const regionTokens = input.messages.reduce((total, message) => total + estimateMessageLike(message), 0)
  const targetTokens = Math.min(dcp.maxSummaryTokens, Math.floor(regionTokens * 0.45))
  const estimate = (text) => estimateMessageLike({ role: 'user', content: [{ type: 'text', text }], source: { kind: 'user' } })

  const attempts = [
    () => composeSummary(facts, dcp),
    () => composeSummary(facts, { ...dcp, sectionCap: 3, itemChars: 80, dropEmpty: true }),
    () => composeSummary(facts, { ...dcp, sectionCap: 2, itemChars: 60, dropEmpty: true }),
    () => composeTerse(facts, (key) => i18n[dcp.language][key], dcp.maxItemChars),
  ]

  let text = attempts[0]()
  for (const attempt of attempts.slice(1)) {
    if (estimate(text) <= targetTokens) break
    text = attempt()
  }
  if (estimate(text) > targetTokens) {
    text = text.slice(0, Math.max(40, targetTokens * 3)).trim()
  }

  return {
    summary: [{ type: 'text', text }],
    provider: 'dsh-dcp',
```

</details>

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
