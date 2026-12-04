# dsh-background-agents

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[e7325d5](https://github.com/PerryLink/dsh-background-agents/tree/e7325d5b2a96de079e8eb4e15006fb5d50234831)

<!-- BEGIN META -->
[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PerryLink/dsh-background-agents) [![npm 30d 2,240](https://img.shields.io/static/v1?label=npm+30d&message=2%2C240&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-background-agents) [![最新发布 2026-11-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-background-agents)
<!-- END META -->

> **功能**：为 DeepSeek Harness 提供可续接的后台子会话、进度观察、转向和停止，以及带任务交接的团队房间。

> **亮点**：[Q01](#research-q01) 和 [Q03](#research-q03) 显示，代码将旧宿主的延续型子任务接进统一的消息、进度和房间操作面，房间交接提供人工审批入口。

> **主要限制**：[Q03](#research-q03) 显示，房间离线恢复缺少在线定向投递的接收检查，不能依赖该行为隔离内容；项目同时已停止兼容维护。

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
  - [Q01 · 相对一次性任务，后台子会话增加何种工作能力？](#detail-section-11)
  - [Q02 · 启动、汇报与中断会在什么状态下失效？](#detail-section-12)
  - [Q03 · 房间怎样持久交接，在线和补发有何边界？](#detail-section-13)
  - [Q04 · 停止维护后是否值得采用，替代机制如何改进？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要核对旧版 DSH 并行子任务和房间交接的维护者，可用此项目了解历史接口和恢复方式。[Q01](#research-q01)

小任务可采用原生委派并在会话中手工记录结果。项目作者已指向较新宿主自带的可续接子 Agent。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 后台子会话 | 连续委派并补充要求 | 需要 compatible Provider 与真实父会话 |
| 进度及停止 | 查看当前回合并提交停止请求 | 请求状态不能证明操作终止 |
| 任务房间 | 保存成员、交接和时间线 | 存储及批准依赖明确，定向补发边界不足 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 及 continuable Provider | 是 | 启动可续接的子会话 | 缺少能力入口则无法启动 |
| 宿主 storageDomain | 房间所需 | 保存成员、消息和任务板 | 房间不可用，后台工具可独立存在 |
| 审批与 Web 投影 | 分别为交接和展示所需 | 确认任务转交及界面状态 | 缺批准不转交；缺投影时核对原会话 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 梳理 | 维护者核对固定旧宿主与任务和消息需求 | 明确哪些动作有依赖及收件证据 |
| 核对 | 在隔离环境使用合成材料检查宿主能力 | 区分启动请求、开始运行、完成和中断 |
| 转换 | 遴选受支持宿主路径并保留人工接手 | 确认任务归属与已完成产物可核对 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 兼容 Host 与存储资源 | 查旧版适配及替代路径 | 本轮未运行 |
| 持续 | 子任务模型和各会话存储 | 复核收件、实际停止和任务完成 | 未核费用和人工时间 |
| 恢复 | 恢复或重跑残余任务 | 查房间、分配和事实记录 | 未确认历史数据迁移 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 可续接委派 | 宿主启动、消息和停止请求的接线 | 跨版本真实任务顺利率 |
| 任务房间 | 成员检查、审批和分阶段存储 | 恢复阶段的完整保护与严格一次性 |
| 进度和投影 | 根据子会话事件聚合并有限制地提示 | 不同宿主对旧历史恢复的支持 |

> **思考**：[Q03](#research-q03) 显示，房间离线恢复缺少在线定向投递的接收检查，不能依赖该行为隔离内容；项目同时已停止兼容维护。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 和 [Q03](#research-q03) 显示，代码将旧宿主的延续型子任务接进统一的消息、进度和房间操作面，房间交接提供人工审批入口。

房间写入、在线分发、补发与游标推进分别可追，适合用来研究交接状态，但在线与恢复需复用同一成员授权边界。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 显示，房间离线恢复缺少在线定向投递的接收检查，不能依赖该行为隔离内容；项目同时已停止兼容维护。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 新部署采用受支持的宿主路径。已有旧 Profile 先核对任务归属和产物，避免在房间传递需要定向保密的信息。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持子会话工作流及可选房间接线。作者声明兼容维护停止，房间定向与回执边界需分别看待。

- 已检查：作者 README、包清单、源码路径 package.json、README.md、cordis.patch.yml、src/tools.ts、src/subagent-compat.ts、src/lifecycle.ts、src/facts.ts、src/index.ts、src/room/hub.ts、src/room/tools.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定项目源码与作者声明。未运行目标插件、外部进程或宿主，也未做漏洞复现。
- 下一步：用本地合成记录做防御性的授权状态检查和迁移等价评估，逐项核对接收、终态和产物。

**分析版本**

- **仓库**：[PerryLink/dsh-background-agents](https://github.com/PerryLink/dsh-background-agents)
- **版本号**：0.10.4（[固定提交 e7325d5](https://github.com/PerryLink/dsh-background-agents/tree/e7325d5b2a96de079e8eb4e15006fb5d50234831)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提出将任务分配、实际收件与结果分别保存成回执，并对在线与恢复应用同一授权边界；需要独立验证价值。

用本地合成记录做防御性的授权状态检查和迁移等价评估，逐项核对接收、终态和产物。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 13 | 2317 | — | — | 41298 |
| .js | source | 2 | 13754 | 12652 | 1241 | — |
| .mjs | source | 9 | 1510 | 1323 | 151 | — |
| .ts | source | 26 | 7132 | 5056 | 1716 | — |
| .tsx | source | 2 | 768 | 651 | 82 | — |
| .tsx | test | 1 | 246 | 206 | 9 | — |
| .ts | test | 17 | 3059 | 2520 | 268 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-04），可前往 [GitHub Issues](https://github.com/PerryLink/dsh-background-agents/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：多会话中分配可续接的办公任务时，插件的后台回执、房间协作和恢复能分别证明什么，维护停止后还有哪些合理用途？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 相对一次性任务，后台子会话增加何种工作能力？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

较早 DSH Host 中，维护者可以让一个后台子会话先整理同一组公开材料，并在主会话继续处理当前事务，再向该子会话增加一个复核条件。完成应能按子会话标识关联同一个任务、后续补充和最终已确认的结果，主界面的进度条和“停止请求”提示不独立算完成。一次性委派或手工新开会话也能办任务，但用户要手工接续上下文、催进度和记录父子关系。
 
插件通过宿主连续型子 Agent 接口创建子会话，要求实际父 Agent 和支持 continuable 的 Provider；在父会话串行启动临界区重算限额，再登记子会话和初始消息号。后续向子会话发消息会调用宿主相应的队列能力，并重新登记冷会话到跟踪集合。贡献是在旧宿主上把这组动作和投影窗口集中起来，后台运行仍由宿主执行。作者固定 README 表示新宿主有原生替代，并停止跟踪后续改动。本轮没有独立比较宿主替代版的一一功能等价。

#### 证据与依据

**依据 1 · 源码核查**：[src/tools.ts:356-383](https://github.com/PerryLink/dsh-background-agents/blob/e7325d5b2a96de079e8eb4e15006fb5d50234831/src/tools.ts#L356-L383)

要求父 Agent 和 Provider，并对同父启动串行检查限额。

<details>
<summary>查看原文（28行）</summary>

```text
    async execute(args, exec) {
      const parent = exec.agent
      if (!parent) {
        // Non-agent callers provide no parent for delegation ownership.
        throw new Error('background_agent requires a calling agent (exec.agent was undefined)')
      }
      const provider = ctx.subagents.getProvider(config.provider)
      if (provider === undefined) {
        throw new Error(`no subagent provider registered for "${config.provider}" — load a continuable-capable provider`)
      }
      if (provider.prepareContinuable === undefined) {
        throw new Error(`subagent provider "${config.provider}" does not support continuable children`)
      }
      // Enter the per-parent critical section: wait for the previous start's
      // count+start to finish, then hold the gate until this one completes
      // (success or failure), so the next caller counts this attempt.
      const previous = startGates.get(parent.id) ?? Promise.resolve()
      let releaseGate: () => void = () => {}
      const gate = new Promise<void>(resolve => { releaseGate = resolve })
      startGates.set(parent.id, gate)
      try {
        await previous
        const count = await countBackgroundAgents(ctx, parent, lifecycle, exec.signal)
        if (count >= config.maxBackgroundAgents) {
          throw new Error(
            `background agent limit reached: maxBackgroundAgents=${config.maxBackgroundAgents} non-archived agents; `
            + 'bg_stop one or wait for one to settle before starting more',
          )
```

</details>

**依据 2 · 源码核查**：[src/tools.ts:411-426](https://github.com/PerryLink/dsh-background-agents/blob/e7325d5b2a96de079e8eb4e15006fb5d50234831/src/tools.ts#L411-L426)

拿到宿主返回的可继续子会话和消息标识后登记。

<details>
<summary>查看原文（16行）</summary>

```text
        const started = await startContinuableChild(ctx.subagents, {
          provider: config.provider,
          label,
          prompt: [{ type: 'text', text: task }] as ContentBlock[],
          parent,
          ...(toolFilter !== undefined ? { toolFilter } : {}),
          ...(persona !== undefined ? { persona } : {}),
          ...(maxDepth !== undefined ? { maxDepth } : {}),
          ...(agentOptions !== undefined ? { agentOptions } : {}),
          signal: exec.signal,
        })
        lifecycle.register(started.childId, parent.id, label, Date.now())
        // The structured fact rides the parent log next to the replay meta;
        // the projection folds it (the legacy meta fold then skips the row).
        facts.append(parent.session, FACT_EVENT, { kind: 'registered', agentId: started.childId, label })
        return { agentId: started.childId, messageId: started.messageId }
```

</details>

**依据 3 · 源码核查**：[src/tools.ts:477-495](https://github.com/PerryLink/dsh-background-agents/blob/e7325d5b2a96de079e8eb4e15006fb5d50234831/src/tools.ts#L477-L495)

后续消息由宿主队列交付，随后重新登记。

<details>
<summary>查看原文（19行）</summary>

```text
    async execute(args, exec) {
      const parent = exec.agent
      if (!parent) {
        // Parent authority requires an exact live calling agent.
        throw new Error('bg_message requires a calling agent (exec.agent was undefined)')
      }
      const message = args.message.trim()
      if (message === '') {
        throw new Error('bg_message requires a non-empty message')
      }
      const childId = SessionId(args.agent_id)
      const messageId = await deliverQueuedPrompt(ctx.subagents, parent, childId, [{ type: 'text', text: message }] as ContentBlock[], {
        kind: 'agent-message', form: 'relay', senderSessionId: parent.id,
      } satisfies MessageSource, exec.signal)
      // A cold child resumed through bg_message re-enters the live tracking
      // set; the durable label stays with the projection.
      lifecycle.register(childId, parent.id, '', Date.now())
      facts.append(parent.session, FACT_EVENT, { kind: 'message', agentId: childId, messageId })
      return { messageId }
```

</details>

**依据 4 · 作者声明**：[README.md:9-13](https://github.com/PerryLink/dsh-background-agents/blob/e7325d5b2a96de079e8eb4e15006fb5d50234831/README.md#L9-L13)

作者声明项目退休并指向新宿主替代。

```text
> 🪦 **RETIRED — compatibility updates stopped as of 2026-11-18.** This capability is now **implemented by the official harness itself**: DeepSeek Harness ships **native continuable subagents** — `dsh-v0.2.2-rc.4`（2026-11-18）；`subagent` with `backgroundMode: continuable`, plus `send_message` / `interrupt_agent` / `list_agents` / `job_*` — mounted inside `dsh-base`, so no plugin is needed. The team-room half was extracted to [`dsh-team-rooms`](https://github.com/PerryLink/dsh-team-rooms), itself retired for the same reason (native Agent Teams). 👉 **Use the native continuable subagents instead.** This repository stays public for reference, but it will not track further host changes.

**Interactive long-session background agents plus persistent multi-agent team rooms for DeepSeek Harness — start a durable child agent that keeps working while you keep talking.**

*Steer live conversations and coordinate a team across sessions; everything survives restarts through the harness's own storage.*
```

#### 缺口

- 无同一合格工作样例的实测与迁移矩阵
  **影响**：无法证明新宿主的所有旧房间能力等价或省时
  **进一步探讨**：对现存部署只读导出所需动作，逐条核对受支持的目标版本

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 启动、汇报与中断会在什么状态下失效？

**研究主题**：功能与机制、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

兼容层先尝试宿主新版 activation，其回执至少需要初始消息标识，否则当前插件不能把结果表示成可寻址启动。旧版 continuable 路径可携带单子会话工具过滤和 persona；新版在宿主预设中管理这些能力，源码会记录告警并继续启动。不能把插件形参看成新版强制权限约束，业务上依赖工具收窄时需独立验证宿主预设。父任务上限保护当前启动排队，不能保证跨进程的一次性开始。
 
子回合结束时观察者可限速提取最近输出，若父会话在线，quiet 方式注入下一轮上下文，wakeup 可请求父会话跟进；文本是回合提示，不代表子任务业务验收。不同版本限制扩展事实事件时，记录可能走回退通道或因宿主兼容门控跳过，不能按 README 的总称保证所有指标都能重启重建。主动停止调用宿主的谱系授权，并仅返回 interrupt-requested。工具状态给用户可停的操作入口，仍需看子会话是否结束和外部动作是否已经产生。

#### 证据与依据

**依据 1 · 源码核查**：[src/subagent-compat.ts:131-174](https://github.com/PerryLink/dsh-background-agents/blob/e7325d5b2a96de079e8eb4e15006fb5d50234831/src/subagent-compat.ts#L131-L174)

新版和旧版启动差异，以及缺消息 ID 的失败。

<details>
<summary>查看原文（44行）</summary>

```text
export async function startContinuableChild(
  subagents: unknown,
  input: ContinuableStartInput,
): Promise<ContinuableStartResult> {
  const runtime = subagents as SeamRuntime
  // The 0.2.2 seam owns child composition through presets and no longer reads
  // persona/toolFilter; the legacy continuable seam below still does. Only send
  // each field to the line that can honor it, so a newer host never sees a
  // promise the plugin cannot keep.
  const task: ActivationTask = {
    prompt: input.prompt,
    parent: input.parent,
    ...input.maxDepth !== undefined ? { maxDepth: input.maxDepth } : {},
    ...input.agentOptions !== undefined ? { agentOptions: input.agentOptions } : {},
  }
  const legacyTask: ActivationTask = {
    ...task,
    ...input.toolFilter !== undefined ? { toolFilter: input.toolFilter } : {},
    ...input.persona !== undefined ? { persona: input.persona } : {},
  }
  if (typeof runtime.startActivation === 'function') {
    const activation = await runtime.startActivation({
      provider: input.provider,
      label: input.label,
      request: task,
      ...task,
      signal: input.signal,
      delivery: 'parent',
    })
    if (activation.messageId === undefined) {
      throw new Error('the subagent runtime accepted the child without an initial message id; the start is not addressable')
    }
    return { childId: activation.childId, messageId: activation.messageId }
  }
  if (typeof runtime.startContinuable === 'function') {
    const started = await runtime.startContinuable({
      provider: input.provider,
      label: input.label,
      request: legacyTask,
      signal: input.signal,
    })
    return { childId: started.childId, messageId: started.messageId }
  }
  throw new Error('subagents exposes neither startActivation nor startContinuable; load a 0.1.x-0.2.2 subagent runtime')
```

</details>

**依据 2 · 源码核查**：[src/tools.ts:389-404](https://github.com/PerryLink/dsh-background-agents/blob/e7325d5b2a96de079e8eb4e15006fb5d50234831/src/tools.ts#L389-L404)

声明参数在新版本语义无法表示时只告警。

<details>
<summary>查看原文（16行）</summary>

```text
        const label = labelOf(args, config)
        const toolFilter = validateToolFilter(args.tool_filter, config)
        const maxDepth = validateMaxDepth(args.max_depth, config)
        const persona = args.persona === undefined || args.persona.trim() === ''
          ? undefined
          : args.persona.trim()
        // The 0.2.2 seam moved per-child composition to presets and no longer
        // carries persona/tool_filter. Keep validating both (the arguments stay
        // accepted) and tell the operator they cannot be honored here instead
        // of presenting an unscoped child as scoped.
        if ((toolFilter !== undefined || persona !== undefined) && !supportsPerChildComposition(ctx.subagents)) {
          ctx.logger('background-agents').warn(
            'tool_filter/persona are not representable on this host line\'s subagent seam '
            + '(0.2.2 moved child composition to presets); starting the child without them',
          )
        }
```

</details>

**依据 3 · 源码核查**：[src/lifecycle.ts:220-254](https://github.com/PerryLink/dsh-background-agents/blob/e7325d5b2a96de079e8eb4e15006fb5d50234831/src/lifecycle.ts#L220-L254)

进度提示受限速、父会话和报告方式约束。

<details>
<summary>查看原文（35行）</summary>

```text
export function reportProgress(
  agents: LiveAgents,
  sessions: LiveSessions,
  config: LifecycleConfig,
  lifecycle: BackgroundAgentLifecycle,
  child: TrackedChild,
  now: number,
  facts: FactAppender,
): boolean {
  if (!config.autoReport || child.archived) return false
  if (child.lastReportAt >= 0 && now - child.lastReportAt < config.reportThrottleMs) return false
  const parent = agents.get(child.parentSessionId)
  if (parent === undefined) return false
  const text = childLastText(sessions, child.childId)
  const line = text === ''
    ? `${child.label} completed a turn (no assistant output)`
    : `${child.label} completed a turn: ${boundLine(text, config.reportSummaryMaxChars)}`
  const message = createUserMessage({
    content: [{ type: 'text', text: noticeLine(child.childId, 'progress', line) }],
    source: {
      kind: SOURCE_KIND,
      form: 'notice',
      summary: boundContextSummary(`${child.label} progress`),
    },
  })
  if (config.reportDelivery === 'wakeup') {
    parent.followup(message)
  } else {
    parent.inject(message)
  }
  // The structured progress fact rides the parent log next to the model-
  // visible notice; the projection folds it instead of parsing the text back.
  facts.append(parent.session, FACT_EVENT, { kind: 'progress', agentId: child.childId, text: line })
  lifecycle.noteReport(child.childId, now)
  return true
```

</details>

**依据 4 · 源码核查**：[src/facts.ts:60-99](https://github.com/PerryLink/dsh-background-agents/blob/e7325d5b2a96de079e8eb4e15006fb5d50234831/src/facts.ts#L60-L99)

事实日志兼容门控、备用通道及异常处理。

<details>
<summary>查看原文（40行）</summary>

```text
  append(session: Session, type: FactEventType, data: unknown): void {
    if (!this.factEventsAllowed()) { this.fallback?.(type, data); return }
    if (!this.mayAppend()) return
    try {
      const result = (session.append as unknown as (t: string, d: unknown, o?: { ignorable?: true }) => unknown)(type, data, { ignorable: true })
      this.probe(result)
    } catch (error) {
      this.warn(`fact append failed: ${String(error)}`)
    }
  }

  /** Whether the host's event vocabulary still accepts the log-only fact events; the pre-check runs once. */
  private factEventsAllowed(): boolean {
    if (this.policy === 'unknown') {
      const version = peerSessionVersion()
      if (version !== null) this.policy = factEventPolicyForVersion(version)
    }
    if (this.policy !== 'forbidden') return true
    if (!this.warnedForbidden) {
      this.warnedForbidden = true
      this.warn(
        'this host fails closed on the session event vocabulary (0.1.2-alpha.1+), so log-only fact events cannot be written to the session log — fact records are routed to the logger/panel channel instead',
      )
    }
    return false
  }

  /** Whether the host stamps the marker (or the dangerous opt-in is set); the pre-check runs once. */
  private mayAppend(): boolean {
    if (this.allowUnmarked) return true
    if (this.support === 'unsupported') return false
    if (this.support === 'unknown') {
      const version = peerSessionVersion()
      if (version !== null && isUnmarkedHostVersion(version)) {
        this.support = 'unsupported'
        this.warnOnce()
        return false
      }
    }
    return true // unknown with no resolvable version: append once and probe the envelope
```

</details>

**依据 5 · 源码核查**：[src/tools.ts:822-843](https://github.com/PerryLink/dsh-background-agents/blob/e7325d5b2a96de079e8eb4e15006fb5d50234831/src/tools.ts#L822-L843)

宿主执行谱系检查，中断只返回请求状态。

<details>
<summary>查看原文（22行）</summary>

```text
    async execute(args, exec) {
      const parent = exec.agent
      if (!parent) {
        // Ancestor authority requires an exact live calling agent.
        throw new Error('bg_stop requires a calling agent (exec.agent was undefined)')
      }
      const childId = SessionId(args.agent_id)
      let known = true
      try {
        const entries = await listDirectChildren(ctx, parent.id, exec.signal)
        known = entries.some(entry => entry.mode === 'continuable' && entry.id === childId)
      } catch (error) {
        // The listing is discovery, not authority: the interrupt itself is the
        // authoritative operation, so a catalog outage must not disable stop.
        if (!(error instanceof SubagentError)) throw error
      }
      if (!known) return { outcome: 'not-found' as const, agentId: childId }
      // The service authorizes the exact live caller against the target's
      // recorded lineage; the tool adds no authority of its own.
      ctx.subagents.interrupt(childId, { kind: 'ancestor', agent: parent })
      facts.append(parent.session, FACT_EVENT, { kind: 'stop', agentId: childId })
      return { outcome: 'interrupt-requested' as const, agentId: childId }
```

</details>

#### 缺口

- 未在固定宿主执行启动、报告和停止对照
  **影响**：不能确认限制、回退和已停止在真实用户界面总是一致
  **进一步探讨**：用无工具的合成任务分别观察宿主终态与投影，核对所有权限限制由宿主执行

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 房间怎样持久交接，在线和补发有何边界？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

房间层依赖宿主 storageDomain。已有 roomHub 时后挂载的插件让出房间服务，后台子会话可继续加载。房间投递先确认发件人、目标成员和文本上限，依序保存消息、时间线和房间序号，然后对在线成员做投递并更新游标。Agent 交接使用审批服务在任务变更前检查，Hub 还核对成员身份与目标。房间看板的“已转交”是它自己的任务状态，不能替代被转交者实际开始或提交结果的确认。
 
关键限制出在离线恢复与在线投递的不同条件。在线转发给模型前检查定向接收对象，但恢复旧消息时的代码只排除发件人，缺少同等的目标成员判断。因此固定源码无法把房间“定向”当成可依赖的保密边界。共享时间线本就会写事实事件，且消息持久化、实际投递与游标更新分阶段执行，没有足够证据声称正好一次。外部 stdio 适配只在明确启用并有房间时装载；该选项引入额外的进程与信任边界，不纳入采用判断。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:340-365](https://github.com/PerryLink/dsh-background-agents/blob/e7325d5b2a96de079e8eb4e15006fb5d50234831/src/index.ts#L340-L365)

房间服务依赖存储，存在另一实现时让出。

<details>
<summary>查看原文（26行）</summary>

```text
  if (ctx.get('roomHub') !== undefined) {
    ctx.logger('background-agents').info('team rooms disabled: the roomHub service is already provided (another team-rooms implementation is mounted); background agents keep working')
    if (config.inbound?.enabled) {
      ctx.logger('background-agents').warn('cross-ecosystem inbound disabled: enabled but the roomHub service is owned by another team-rooms implementation')
    }
  }
  ctx.inject(['storageDomain'], (roomCtx) => {
    if (roomCtx.get('roomHub') !== undefined) return
    let hub: RoomHub
    try {
      hub = new RoomHub(roomCtx, roomPolicy, roomCtx.agents, roomCtx.sessions, facts)
    } catch (error) {
      // Defence in depth: the pre-checks above are topology-independent, and
      // Cordis awaits each notified fiber in turn, so the first provider is
      // observed by the second. If a future host ever registers two providers
      // within one tick, `Service` throws `service "roomHub" has been registered
      // at <fiber>` — stand down rather than failing this plugin's activation and
      // taking the background-agent core down with it.
      roomCtx.logger('background-agents').info('team rooms disabled: the roomHub service is already provided (%s); background agents keep working', String(error))
      return
    }
    void hub.open().catch((error: unknown) => {
      roomCtx.logger('background-agents').error(`team room store failed to open: ${String(error)}`)
    })
    registerRoomTools(roomCtx, hub)
    roomCtx.effect(() => registerRoomCommand(roomCtx, hub) ?? (() => {}), 'dsh-background-agents: /room command')
```

</details>

**依据 2 · 源码核查**：[src/room/hub.ts:390-434](https://github.com/PerryLink/dsh-background-agents/blob/e7325d5b2a96de079e8eb4e15006fb5d50234831/src/room/hub.ts#L390-L434)

消息、时间线、序号及投递分阶段处理。

<details>
<summary>查看原文（45行）</summary>

```text
    return this.onRoomChain(input.roomId, async () => {
      const text = input.text.trim()
      if (text === '') throw new RoomError('empty-message', 'room message must not be empty')
      if (text.length > this.config.maxMessageChars) {
        throw new RoomError('message-too-long', `room message exceeds maxMessageChars=${this.config.maxMessageChars}`)
      }
      const posted = await this.enqueue(async () => {
        const rooms = this.requireRooms()
        const record = this.requireRoom(input.roomId)
        if (this.memberOf(record, input.senderSessionId) === undefined) {
          throw new RoomError('not-member', `session ${input.senderSessionId} is not a member of room ${input.roomId}`)
        }
        if (input.toSessionId !== undefined && this.memberOf(record, input.toSessionId) === undefined) {
          throw new RoomError('unknown-target', `session ${input.toSessionId} is not a member of room ${input.roomId}`)
        }
        const message: BusMessage = {
          roomId: input.roomId,
          seq: record.busNext,
          senderSessionId: input.senderSessionId,
          ...(input.toSessionId === undefined ? {} : { toSessionId: input.toSessionId }),
          text,
          createdAt: now,
        }
        await this.requireBus().put(appendKey(input.roomId, message.seq), message)
        const event = this.timelineEvent(
          input.roomId,
          record.timelineNext,
          input.toSessionId === undefined ? 'message-posted' : 'message-directed',
          now,
          { seq: message.seq, senderSessionId: input.senderSessionId, text, ...(input.toSessionId === undefined ? {} : { toSessionId: input.toSessionId }) },
        )
        await this.requireTimeline().put(appendKey(input.roomId, event.seq), event)
        const next: RoomRecord = {
          ...record,
          busNext: record.busNext + 1,
          timelineNext: record.timelineNext + 1,
        }
        await rooms.put(roomKey(input.roomId), next)
        await this.pruneRoom(input.roomId, next)
        return { record: next, message, event }
      })
      // Facts + model-visible delivery, serialized per member.
      await this.deliverPosted(posted.record, posted.message, posted.event)
      // Cursor advance only after the member's delivery/fact landed.
      await this.advanceCursors(posted.record, posted.message, posted.event)
```

</details>

**依据 3 · 源码核查**：[src/room/tools.ts:533-550](https://github.com/PerryLink/dsh-background-agents/blob/e7325d5b2a96de079e8eb4e15006fb5d50234831/src/room/tools.ts#L533-L550)

已授权交接才更改任务归属。

<details>
<summary>查看原文（18行）</summary>

```text
    async execute(args, exec) {
      const agent = exec.agent
      if (!agent) throw new Error('room_transfer_task requires a calling agent (exec.agent was undefined)')
      const approval = approvalOf(ctx)
      await requireApproval(approval, {
        agent,
        toolName: 'room_transfer_task',
        ...(exec.callId === undefined ? {} : { callId: exec.callId }),
        reason: `hand task ${String(args.task_id)} in room ${String(args.room_id)} to member ${String(args.to)}`,
        signal: exec.signal,
      })
      const task = await hub.assignTask({
        roomId: String(args.room_id),
        bySessionId: agent.id,
        taskId: String(args.task_id),
        toSessionId: SessionId(String(args.to)),
      })
      return { taskId: task.taskId, assigneeSessionId: task.assigneeSessionId!, approved: true }
```

</details>

**依据 4 · 源码核查**：[src/room/hub.ts:763-778](https://github.com/PerryLink/dsh-background-agents/blob/e7325d5b2a96de079e8eb4e15006fb5d50234831/src/room/hub.ts#L763-L778)

在线模型投递遵守目标成员选择。

<details>
<summary>查看原文（16行）</summary>

```text
    for (const member of room.members) {
      const memberId = SessionId(member.sessionId)
      const isRecipient = message.toSessionId === undefined
        ? member.sessionId !== message.senderSessionId
        : member.sessionId === message.toSessionId
      await this.onMemberChain(memberId, async () => {
        if (this.sessions.get(memberId) !== undefined) {
          this.appendFactTo(memberId, fact)
        }
        if (isRecipient) {
          const agent = this.agents.get(memberId)
          if (agent !== undefined) agent.followup(this.roomUserMessage(room, message))
        }
      })
    }
  }
```

</details>

**依据 5 · 源码核查**：[src/room/hub.ts:551-559](https://github.com/PerryLink/dsh-background-agents/blob/e7325d5b2a96de079e8eb4e15006fb5d50234831/src/room/hub.ts#L551-L559)

恢复路径的过滤条件只排除发件人。

```text
        // Model-visible bus backlog: injected as durable user messages that
        // the member's next step claims (no wake: the user is opening the
        // session; the backlog enters the next request context). Messages the
        // member sent themselves are skipped (their log already records them).
        const backlog = (await this.busMessages(record.roomId, member.lastDeliveredSeq))
          .filter(message => message.senderSessionId !== sessionId)
        if (agent !== undefined) {
          for (const message of backlog) agent.inject(this.roomUserMessage(record, message))
        }
```

**依据 6 · 源码核查**：[src/index.ts:396-410](https://github.com/PerryLink/dsh-background-agents/blob/e7325d5b2a96de079e8eb4e15006fb5d50234831/src/index.ts#L396-L410)

外部进程适配为有显式配置的可选功能。

<details>
<summary>查看原文（15行）</summary>

```text
    // Cross-ecosystem inbound (P2): spawn the external runtime and map its
    // notifications onto the room's bus/board. Gated by inbound.enabled and
    // mounted only where the room hub exists; start/stop ride the disposer.
    if (config.inbound?.enabled) {
      const command = config.inbound.command?.trim()
      if (command === undefined || command === '') {
        roomCtx.logger('background-agents').warn('inbound.enabled is true but inbound.command is empty; the stdio bridge stays dormant')
      } else {
        const coordinator = new InboundCoordinator()
        const logger = roomCtx.logger('background-agents')
        roomCtx.effect(() => coordinator.registerInboundAdapter(
          new StdioJsonRpcInbound(command, logger),
          inboundRoomSink(hub, logger),
        ), 'dsh-background-agents: stdio JSON-RPC inbound bridge')
      }
```

</details>

#### 缺口

- 未执行房间权限与并发故障验收
  **影响**：确认源码缺少接收检查，实际环境的影响范围仍未测
  **进一步探讨**：复核在线与恢复阶段采用同一授权策略，并将定向内容作为保护范围专门审查

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 停止维护后是否值得采用，替代机制如何改进？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

新部署没有足够理由引入该包。包作者在固定 README 标出 2026-11-18 停止维护，指出较新 DSH 已提供原生延续型子 Agent，房间功能也有替代方向。已有部署可按需要保存公开的状态及成员交付记录，核对宿主端的恢复、权限和正式支持，证据不足时维持人工交接。房间定向边界未完全实现，含敏感资料的组织应停止把该行为作为隔离手段。首次成本包括旧宿主兼容准备；持续成本包括并发模型请求和结果确认；恢复包括任务归属、消息状态与关闭确认。实际 API 和人工成本未知，原生替代也未经本轮运行测量。
 
在类似项目中可尝试将任务分配、实际收件、接手与产物完成分别保留明确回执。受保护成员的交付策略需在初次发送和恢复时同源执行，状态输出显示是否缺收件确认。改进若不能提升可核对的交接完成率，或让并行任务的人工核对显著增加，则简单台账加宿主任务已足够。验证应只用本地合成内容和固定宿主，分开观察收件、安全范围和最终结果。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:9-13](https://github.com/PerryLink/dsh-background-agents/blob/e7325d5b2a96de079e8eb4e15006fb5d50234831/README.md#L9-L13)

作者宣布停止兼容跟进及原生替代方向。

```text
> 🪦 **RETIRED — compatibility updates stopped as of 2026-11-18.** This capability is now **implemented by the official harness itself**: DeepSeek Harness ships **native continuable subagents** — `dsh-v0.2.2-rc.4`（2026-11-18）；`subagent` with `backgroundMode: continuable`, plus `send_message` / `interrupt_agent` / `list_agents` / `job_*` — mounted inside `dsh-base`, so no plugin is needed. The team-room half was extracted to [`dsh-team-rooms`](https://github.com/PerryLink/dsh-team-rooms), itself retired for the same reason (native Agent Teams). 👉 **Use the native continuable subagents instead.** This repository stays public for reference, but it will not track further host changes.

**Interactive long-session background agents plus persistent multi-agent team rooms for DeepSeek Harness — start a durable child agent that keeps working while you keep talking.**

*Steer live conversations and coordinate a team across sessions; everything survives restarts through the harness's own storage.*
```

**依据 2 · 源码核查**：[src/room/hub.ts:429-434](https://github.com/PerryLink/dsh-background-agents/blob/e7325d5b2a96de079e8eb4e15006fb5d50234831/src/room/hub.ts#L429-L434)

存储、投递和游标本来分阶段处理，可分别纳入确认。

```text
        return { record: next, message, event }
      })
      // Facts + model-visible delivery, serialized per member.
      await this.deliverPosted(posted.record, posted.message, posted.event)
      // Cursor advance only after the member's delivery/fact landed.
      await this.advanceCursors(posted.record, posted.message, posted.event)
```

**依据 3 · 源码核查**：[src/tools.ts:838-844](https://github.com/PerryLink/dsh-background-agents/blob/e7325d5b2a96de079e8eb4e15006fb5d50234831/src/tools.ts#L838-L844)

现有中断工具只确认请求发出。

```text
      if (!known) return { outcome: 'not-found' as const, agentId: childId }
      // The service authorizes the exact live caller against the target's
      // recorded lineage; the tool adds no authority of its own.
      ctx.subagents.interrupt(childId, { kind: 'ancestor', agent: parent })
      facts.append(parent.session, FACT_EVENT, { kind: 'stop', agentId: childId })
      return { outcome: 'interrupt-requested' as const, agentId: childId }
    },
```

#### 缺口

- 没有宿主替代的同任务迁移结果
  **影响**：无法给出历史团队房间数据的通用迁移保证
  **进一步探讨**：先制作公开样例映射，核对受支持宿主的任务、消息和权限对等后再切换

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
