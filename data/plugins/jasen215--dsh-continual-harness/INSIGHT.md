# DSH Continual Harness

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[0432de6](https://github.com/jasen215/dsh-continual-harness/tree/0432de6bb0d66f420f1b40f3889833d14d385f9e)

<!-- BEGIN META -->
[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/jasen215/dsh-continual-harness) [![npm 30d 1,768](https://img.shields.io/static/v1?label=npm+30d&message=1%2C768&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-continual-harness) [![最新发布 2026-10-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-continual-harness)
<!-- END META -->

> **功能**：将 DSH 会话轨迹整理为可回滚的提示、记忆和技能条目，按相关性投影到模型上下文，并提供配对评估。

> **亮点**：[Q01](#research-q01) 将规则状态投影和去重接入宿主，[Q02](#research-q02) 以版本、范围和历史记录组织由会话提出的改写。

> **主要限制**：[Q02](#research-q02) 提交不能代表实际文件生效，[Q03](#research-q03) 的模型评估也不能替代真实工具执行与人工验收。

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
  - [Q01 · 怎样把积累的经验给到下一次模型请求，变更什么时候可见？](#detail-section-11)
  - [Q02 · 自动通过、全局批准和真正的文件生效是否同一件事？](#detail-section-12)
  - [Q03 · 固定 A/B 到底执行什么，并如何计算开销？](#detail-section-13)
  - [Q04 · 如何判断是否适合把一个项目经验交给自动流程？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：反复维护同一项目时，使用者希望将稳定经验与生效范围记录下来，避免每次重述。

版本化项目指令和人工编写技能也能减少重复说明，任务迁移依维护者显式编辑。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 经验投影 | 让相关规则出现在后续请求 | 按条件刷新旧块 |
| 改进协调 | 按 scope 验证、提交和回滚 | 实际技能文件要单独核 |
| 配对评估 | 复核单增量对模型文本的影响 | 不是工具运行验收，决策字段不自动回滚 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容宿主和工具注册 | 必需 | 载入和安排改进 | 不能假定加载 |
| 有效模型服务 | 自动/评估需要 | 审核、规划和评估 | 错误或不确定回执 |
| 可写隔离经验库 | 可提交时必需 | 保存状态和历史 | 提交失败或生成技能失败 |
| commands capability | 可选 | 提供斜杠入口 | 工具入口仍可用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 固定基准 | 操作者选择隔离样本 | 知道启用范围及回退记录 |
| 形成改进 | 工具生成提案并按范围提交 | 读回有效状态和落地技能 |
| 复核效果 | 用户对照实际任务及入口 | 出错则判断应重新物化、回滚或停用 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主与模型访问 | 设置隔离工程和种子 | 未验证初始工时 |
| 持续 | 审核、计划和配对模型用量 | 审阅条目与输出 | 无法从源码给具体资费 |
| 恢复 | 保留状态记录和生成文件 | 逐版本复核，补物化或回滚 | 并发恢复未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 经验复用 | 有条件的步前投影与替换 | 实际任务准确和稳定性 |
| 受控改写 | 范围、基线和记录 | 跨进程安全及技能物化可用 |
| A/B | 单增量固定配对及决策留存 | 客观任务中是否显著改善 |

> **思考**：[Q02](#research-q02) 提交不能代表实际文件生效，[Q03](#research-q03) 的模型评估也不能替代真实工具执行与人工验收。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将规则状态投影和去重接入宿主，[Q02](#research-q02) 以版本、范围和历史记录组织由会话提出的改写。

[Q02](#research-q02) 把提交和技能物化状态分开。[Q03](#research-q03) 从固定快照生成 A/B，并保存失败而不把评分当实际执行。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 提交不能代表实际文件生效，[Q03](#research-q03) 的模型评估也不能替代真实工具执行与人工验收。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先将单条经验放在隔离会话，回读状态、生成文件以及实际结果。结果不足以审核时沿用显式项目指令。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认宿主改进、注入和模型评估接口；真实任务效果、并发及物化恢复仍待验。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、package.json、src/benchmark-actions.ts、src/coordinator.ts、src/driver.ts、src/evaluate.ts、src/index.ts、src/projection.ts、src/store.ts、tsconfig.build.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码装配、投影、自动审核、写入及评估接口。未运行 DSH 或任何模型任务，也未验证实际外部发布。
- 下一步：同宿主隔离小样比较手工笔记、本地改进和失败恢复，另外以实际工具任务复核模型报告。

**分析版本**

- **仓库**：[jasen215/dsh-continual-harness](https://github.com/jasen215/dsh-continual-harness)
- **版本号**：0.3.3（[固定提交 0432de6](https://github.com/jasen215/dsh-continual-harness/tree/0432de6bb0d66f420f1b40f3889833d14d385f9e)）
- **版本日期**：2026-10-14（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 设想绑定状态、实际物化和回滚收据，检验能否加快失败诊断。

同宿主隔离小样比较手工笔记、本地改进和失败恢复，另外以实际工具任务复核模型报告。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 493 | — | — | 6065 |
| .mjs | source | 2 | 441 | 319 | 91 | — |
| .mts | source | 1 | 335 | 242 | 64 | — |
| .ts | source | 40 | 8861 | 6010 | 2302 | — |
| .ts | test | 39 | 12178 | 10455 | 680 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-03），可前往 [GitHub Issues](https://github.com/jasen215/dsh-continual-harness/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：重复处理同一代码项目时，DSH 经验库如何从会话中积累并进入新的模型请求，哪些自动改写与效果评价可以被独立确认？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 怎样把积累的经验给到下一次模型请求，变更什么时候可见？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适合反复维护同一项目、希望减少重复解释的 DSH 使用者。根包注册经验存储、协调器和日常调优入口，并在 agent/pre-step 对下一步投影当前状态。首次有内容时发布，首步若无已整理的消息则延迟。后续只有 refinements 印记有变化、内容消失需撤下，或渲染摘要变化且出现新匹配条目时才发布。已承载过的经验块按定位找到旧序号时使用宿主表面替换，并记录取代后的序号，避免单个会话不断积累相同提示。不同内容仅有摘要变化、没有相关键及修订差异时不直接重发，不能把 README 的摘要变化简写当成触发条件全表。

相比手工维护项目提示和技能，插件把会话、可审核经验结构与步前注入串起来，同时失去一部分人工对生效时点的直觉。真实修改有独立存储和活态通知，不能从 README 的旧事件列推断会话持久日志保存了额外自定义事件。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:245-270](https://github.com/jasen215/dsh-continual-harness/blob/0432de6bb0d66f420f1b40f3889833d14d385f9e/src/index.ts#L245-L270)

宿主装配、旧事件兼容及存储。

<details>
<summary>查看原文（26行）</summary>

```text
export function apply(ctx: Context, config: Config): void {
  // Legacy compatibility: older plugin builds wrote the `harness/refinement`
  // session event without an `ignorable` envelope marker; register the type
  // so those historical logs stay readable (removable once they age out).
  registerSessionEventType(HARNESS_REFINEMENT_EVENT)

  // DSH accounts sessions to Workspaces by canonical cwd, and a Workspace is the
  // user's own project unit — a better tag than anything a walk-up can infer. The
  // service is optional: a deployment without Workspaces simply leaves project
  // tagging to the repository walk-up.
  const workspaces = ctx.get('workspaceRegistry') as WorkspaceRegistryLike | undefined

  const store = new HarnessStore(ctx, {
    ...(config.harnessRoot === undefined ? {} : { harnessRoot: config.harnessRoot }),
    ...(config.skillsDir === undefined ? {} : { skillsDir: config.skillsDir }),
    maxEntryGrowth: config.maxEntryGrowth,
    protectedKinds: config.protectedKinds,
    skillBundleLimits: {
      maxSkillFiles: config.maxSkillFiles,
      maxSkillFileBytes: config.maxSkillFileBytes,
      maxSkillBundleBytes: config.maxSkillBundleBytes,
    },
    maxInjectedEntriesPerKind: config.maxInjectedEntriesPerKind,
    injectionAnchor: config.injectionAnchor,
    ...(workspaces === undefined ? {} : { workspacePathFor: (sessionId: string) => workspacePathFor(workspaces, sessionId) }),
  })
```

</details>

**依据 2 · 源码核查**：[src/index.ts:325-370](https://github.com/jasen215/dsh-continual-harness/blob/0432de6bb0d66f420f1b40f3889833d14d385f9e/src/index.ts#L325-L370)

工具命令、投影及驱动注册。

<details>
<summary>查看原文（46行）</summary>

```text
  registerHarnessTool(ctx, coordinator, {
    defaultGlobal: config.defaultGlobal,
  })
  // The /refine command adapter is an optional host capability: it registers
  // only when the Cordis context provides a `commands` service, and the
  // registration disposes with the plugin context. A missing capability logs
  // exactly one warning and never prevents the rest of the plugin from loading.
  // The adapter's default reporter delivers the settled outcome as a
  // plugin-source session message plus a harness log line.
  const commands = ctx.get('commands') as CommandsCapability | undefined
  if (commands) {
    // `commands.register()` returns the effect disposer itself, so handing it
    // straight back unregisters the command when the plugin context disposes.
    ctx.effect(() => registerRefineCommand(commands, coordinator, { defaultGlobal: config.defaultGlobal }))
  } else {
    ctx.logger('harness').warn('commands capability not available; the /refine command is not registered')
  }
  if (config.wrapupEnabled) {
    registerHarnessWrapup(ctx, store)
  }
  const benchmark = config.benchmark ?? DEFAULT_BENCHMARK_CONFIG
  if (benchmark.enabled) {
    registerBenchmarkTool(ctx, store, {
      defaultRuns: benchmark.defaultRuns,
      maxRuns: benchmark.maxRuns,
      passThreshold: benchmark.passThreshold,
      regressionTolerance: benchmark.regressionTolerance,
      maxFailedCells: benchmark.maxFailedCells,
    })
  }
  // Observation is registered before the projection and the driver, so the
  // facts either of them reads (the block sequence, cache-read evidence) are
  // already being tracked wherever the plugin runs.
  registerSessionProjectionObserver(ctx, store)
  registerHarnessProjection(ctx, store)
  const autoRefine = config.autoRefine ?? { enabled: true, turnInterval: DEFAULT_TURN_INTERVAL, cooldownMs: DEFAULT_COOLDOWN_MS, compact: true }
  registerHarnessDriver(ctx, coordinator, store, {
    enabled: autoRefine.enabled,
    turnInterval: autoRefine.turnInterval,
    cooldownMs: autoRefine.cooldownMs,
    compact: autoRefine.compact,
    plannerMaxTokens: config.plannerMaxTokens,
    maxTrajectoryChars: config.maxTrajectoryChars,
    trajectorySignalRatio: config.trajectorySignalRatio ?? DEFAULT_TRAJECTORY_SIGNAL_RATIO,
    auditReviews: config.auditReviews,
  })
```

</details>

**依据 3 · 源码核查**：[src/projection.ts:81-110](https://github.com/jasen215/dsh-continual-harness/blob/0432de6bb0d66f420f1b40f3889833d14d385f9e/src/projection.ts#L81-L110)

发布条件、摘要和相关键检查。

<details>
<summary>查看原文（30行）</summary>

```text
export function registerHarnessProjection(ctx: Context, store: HarnessStore): void {
  const injectedBlocks = new WeakMap<Agent, InjectedBlock>()

  ctx.on('agent/pre-step', async (
    { agent, step, signal },
    next,
  ): Promise<PreStepDecision> => {
    const decision = await next()
    if (decision.kind === 'reject') return decision
    const rendered = store.render(agent)
    const hasContent = Object.values(rendered.state.entries).some(records => Object.keys(records).length > 0)
      || rendered.state.refinements.length > 0
    const { overview, injectedKeys, matchedKeys } = rendered
    const digest = digestOf(overview)
    const previous = injectedBlocks.get(agent)
    const refinements = refinementStamp(rendered.state.refinements)
    const shouldPublish = previous === undefined
      ? hasContent
      : refinements !== previous.refinements
        || (!hasContent && previous.hadContent)
        || (digest !== previous.digest && matchedKeys.some(key => !previous.keys.includes(key)))
    if (!shouldPublish) return decision
    if (signal.aborted) return decision
    const desired = harnessMessage(overview, digest)
    const record: InjectedBlock = {
      digest,
      keys: injectedKeys,
      refinements,
      hadContent: hasContent,
    }
```

</details>

**依据 4 · 源码核查**：[src/projection.ts:112-137](https://github.com/jasen215/dsh-continual-harness/blob/0432de6bb0d66f420f1b40f3889833d14d385f9e/src/projection.ts#L112-L137)

替换旧消息与首步延迟。

<details>
<summary>查看原文（26行）</summary>

```text
    // A committed block already exists: shadow it in place with the fresh
    // snapshot. The replacement is appended to the session log immediately,
    // so it is part of this step's derived transcript without re-entering the
    // decision messages (no double block).
    const existingSeq = harnessStateSeqToReplace(agent.session, store)
    if (existingSeq !== undefined) {
      const replaced = agent.session.append('user/message', desired, {
        surfaceOp: { op: 'replace', startSeq: existingSeq, endSeq: existingSeq },
        sourceEventSeqs: [existingSeq],
      })
      // The replacement copy is the node a later update must shadow, so record
      // it from the append itself rather than waiting for the event to come back
      // through the observer.
      store.recordSessionProjection(agent.session, { harnessStateSeq: replaced.seq })
      store.recordInjections(agent, injectedKeys)
      injectedBlocks.set(agent, record)
      return decision
    }

    // First injection: skip a vacuous first step, then land the block at the
    // tail of the step's messages — after the claimed batch and the assembled
    // system-prompt context — so it reads as the most recent system-level
    // reminder before the model call. Nothing has been shown yet, so the block
    // is deliberately not recorded as injected: the next step must publish it.
    if (step === 1 && decision.messages.length === 0) return decision
    store.recordInjections(agent, injectedKeys)
```

</details>

**依据 5 · 源码核查**：[src/store.ts:303-320](https://github.com/jasen215/dsh-continual-harness/blob/0432de6bb0d66f420f1b40f3889833d14d385f9e/src/store.ts#L303-L320)

持久结果与活态事件分别处理。

<details>
<summary>查看原文（18行）</summary>

```text
    if (global) {
      saveHarnessState(getGlobalHarnessStateDir(this.home), state)
      appendGlobalRefinement(this.home, result)
    } else {
      saveHarnessState(getLocalHarnessStateDir(this.home, String(agent.session.id)), state)
      appendLocalRefinement(this.home, String(agent.session.id), result)
    }
    // No informational session event is appended for the commit: an
    // out-of-repo append would make the whole log refuse a cold read (see
    // `registerSessionEventType` in domain.ts for the vocabulary constraint
    // and why the legacy type stays registered). Durable facts already ride
    // known vocabulary (`tool/result` for tool commits, `command/done` for
    // `/refine`) plus the on-disk store. The scoped `harness/refined` emit
    // below still fires, so live observers and the invariant companion are
    // unaffected.
    const materialization = this.materializeSkills(agent, result)
    agentEvents(this.ctx, agent).emit('harness/refined', { result })
    return Object.assign(result, { materialization })
```

</details>

**依据 6 · 作者声明**：[README.md:82-92](https://github.com/jasen215/dsh-continual-harness/blob/0432de6bb0d66f420f1b40f3889833d14d385f9e/README.md#L82-L92)

作者明确旧会话事件停用。

<details>
<summary>查看原文（11行）</summary>

```text
### Experience Solidification Protocol (ESP)

The Experience Solidification Protocol (ESP) is the **protocol surface** of this capability set, decoupled from this package's implementation:

| Protocol element | Carrier | Description |
| --- | --- | --- |
| Experience state schema | `harness_state.json` (`schemaVersion: 1`) | Four kinds of entries — `prompt / memory / skill / subagent` — each with `id / kind / version / content / updatedAt` |
| Experience history | `refinements.jsonl` (append-only) | One `RefinementResult` record per apply/rollback; rollback by id |
| Refinement event | session event `harness/refinement` (retired) | Written on apply/rollback by builds up to 0.3.0; this build never appends it and keeps only its payload type declared for legacy compatibility |
| Refinement notification | agent event `harness/refined` | Payload `{agent, result}`; subscribable by invariant and other plugins |
| Experience injection | message source `plugin` (`form: instructions`, `digest` in the content marker) | Pre-injected into the model context; deduplicated by digest change. The retired `harness-state` kind is still recognized so old logs replace their block instead of duplicating it |
```

</details>

#### 缺口

- 重启真实宿主后投影时序与旧块替换未执行
  **影响**：影响原生会话重复注入及提醒生效
  **进一步探讨**：在隔离会话固定一条经验做首次、修改和重启对照

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 自动通过、全局批准和真正的文件生效是否同一件事？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

自动驱动在合适时点读会话轨迹、历史和合并状态发给模型审核。审核批准代表模型建议有可沉淀内容，协调器仍须规划和校验；自动请求明确是 local，模型同意没有直接给全局写权限。工具或显式命令共享协调器，但配置开启的全局确认仅针对全局工具规划调用；自动与命令同走协调器不等于共享这条审批规则。工具的拒绝、取消和非法 proposal 都有显式退出，提交前按 scope 加进程内互斥，存储再按捕获的 baseline 检查变更；跨进程互斥未证实。

实际经验状态及历史先持久化，之后才做技能文件物化和活态通知。物化异常以 retryable 结果报告，已经提交状态没有回滚；方向上旧会话的 harness/refinement 只注册兼容，当前新变更用既有历史载体，并发出 atom 的 harness/refined 活态结果。使用者验收技能时要分别看提交状态、具体技能文件和宿主发现，不能凭提交 ID 判断已经可调用。

#### 证据与依据

**依据 1 · 源码核查**：[src/driver.ts:203-255](https://github.com/jasen215/dsh-continual-harness/blob/0432de6bb0d66f420f1b40f3889833d14d385f9e/src/driver.ts#L203-L255)

自动审核材料、日志以及仅 local 的调用。

<details>
<summary>查看原文（53行）</summary>

```text
  /** One review → coordinator-delegated gate pass, auditing its own verdict once. */
  async function runGate(agent: Agent, reason: AutoRefineReason, turnsSinceLastReview: number): Promise<void> {
    const complete = completeViaAgent(ctx, agent, options.plannerMaxTokens)
    // Persist one verdict line per gate pass; an audit write failure never
    // breaks the gate loop (and auditing can be switched off entirely).
    const record = (
      outcome: ReviewRecord['outcome'],
      extra: Pick<ReviewRecord, 'rationale' | 'refinementId' | 'rejectedEdits'> = {},
    ): void => {
      if (!options.auditReviews) return
      try {
        appendReview(store.home, {
          timestamp: new Date().toISOString(),
          sessionId: String(agent.session.id),
          trigger: reason,
          turnsSinceLastReview,
          outcome,
          ...extra,
        })
      } catch {
        // audit write failure never breaks the loop
      }
    }
    try {
      // The review gate reads the current (local) store context for its
      // verdict only. Planner context capture, approval, and the commit all
      // belong to the coordinator, which reads its own baseline inside
      // execute; the driver never plans or calls the store directly.
      const localState = store.localState(agent)
      const stateOverview = overviewForPrompt(mergeHarnessStates(store.globalState(), localState))
      const historyText = historyForPrompt(store.history(agent))
      const trajectoryText = store.trajectory(agent, options.maxTrajectoryChars, options.trajectorySignalRatio)
      const review = await reviewAutoRefine({
        stateOverview,
        historyText,
        trajectoryText,
        reason,
      }, complete)
      if (!review.approved) {
        record('declined', { rationale: review.rationale })
        return
      }
      const request: AutomaticPlanRequest = {
        mode: 'plan',
        source: 'automatic',
        scope: 'local',
        agent,
        automaticContext: { reason, reviewRationale: review.rationale },
        instructions: autoRefineInstructions(reason, review),
      }
      const execution = await coordinator.execute(request)
      const verdict = auditForExecution(execution, review.rationale)
      record(verdict.outcome, verdict.extra)
```

</details>

**依据 2 · 源码核查**：[src/index.ts:308-324](https://github.com/jasen215/dsh-continual-harness/blob/0432de6bb0d66f420f1b40f3889833d14d385f9e/src/index.ts#L308-L324)

全局批准开关绑定工具计划。

<details>
<summary>查看原文（17行）</summary>

```text
    // The conservative approval gate rides the tool plan path only: the user
    // sees the planner's own summary before any global write commits. The
    // thrown message keeps the historical "global write not approved" wording
    // so the tool's not-committed summary stays recognizable.
    ...(config.requireGlobalApproval
      ? {
        requireGlobalApproval: async (agent, signal, summary) => {
          try {
            await requireGlobalApproval(ctx, agent, signal, `Target: global store; planner plan: ${summary}`)
          } catch (error) {
            throw new Error(`global write not approved: ${error instanceof Error ? error.message : String(error)}`)
          }
        },
        requireGlobalApprovalForTool: true,
      }
      : {}),
  })
```

</details>

**依据 3 · 源码核查**：[src/coordinator.ts:402-448](https://github.com/jasen215/dsh-continual-harness/blob/0432de6bb0d66f420f1b40f3889833d14d385f9e/src/coordinator.ts#L402-L448)

非法、取消、授权失败和 scope 锁内提交。

<details>
<summary>查看原文（47行）</summary>

```text
      if (!isProposal(proposal)) return errorResult('planning', 'invalid-proposal', 'malformed refinement proposal')
      const invalidEdit = proposal.edits.find(edit => {
        if (typeof edit !== 'object' || edit === null) return true
        try {
          return validateEdit(edit as RefinementEdit) !== undefined
        } catch {
          return true
        }
      })
      if (invalidEdit !== undefined) return errorResult('planning', 'invalid-proposal', 'malformed refinement edit')
      if (request.signal?.aborted) return errorResult('planning', 'aborted', 'refinement request aborted')
      if (proposal.edits.length === 0) return emptyResult()

      const requiresApproval = request.scope === 'global' && request.source === 'tool' && options.requireGlobalApprovalForTool === true
      let approval: RefineExecutionResult['approval'] = 'not-required'
      if (requiresApproval) {
        if (!options.requireGlobalApproval) return errorResult('approval', 'approval-unavailable', 'global approval service unavailable')
        if (request.signal?.aborted) return errorResult('approval', 'aborted', 'refinement request aborted')
        try {
          await options.requireGlobalApproval(request.agent, request.signal, proposal.summary)
          approval = 'approved'
        } catch (error) {
          return errorResult('approval', 'approval-rejected', error instanceof Error ? error.message : String(error), 'rejected')
        }
        if (request.signal?.aborted) return errorResult('approval', 'aborted', 'refinement request aborted', approval)
      }
      if (request.signal?.aborted) return errorResult('commit', 'aborted', 'refinement request aborted', approval)

      const key = request.scope === 'global' ? 'global' : `local:${String(request.agent.session.id)}`
      return mutex.run(key, async () => {
        if (request.signal?.aborted) return errorResult('commit', 'aborted', 'refinement request aborted', approval)
        // The Store re-reads the target state inside applyRefinement for
        // commit-time conflict detection (spec §5.1/§6.3); the coordinator
        // captured its planner baseline once and does not re-read here.
        let result: RefinementResult & { materialization: MaterializationResult }
        try {
          result = await options.store.applyRefinement(request.agent, proposal as RefinementProposal, {
            global: request.scope === 'global',
            baseline,
            automatic: request.source === 'automatic',
          })
        } catch (error) {
          return errorResult('commit', 'commit-failed', error instanceof Error ? error.message : String(error), approval)
        }
        const committed = executionFromCommit(result, approval)
        return attachDiagnostics(options, request, committed)
      })
```

</details>

**依据 4 · 源码核查**：[src/store.ts:282-320](https://github.com/jasen215/dsh-continual-harness/blob/0432de6bb0d66f420f1b40f3889833d14d385f9e/src/store.ts#L282-L320)

基线、全局只读、持久提交及活态通知。

<details>
<summary>查看原文（39行）</summary>

```text
  ): RefinementResult & { materialization: MaterializationResult } {
    const global = options.global === true
    const target = global ? this.globalState() : this.localState(agent)
    const baseline = options.baseline ?? target
    const { result, state } = applyRefinementProposal(target, plan, {
      id: plan.id,
      scope: global ? 'global' : 'local',
      baselineState: baseline,
      ...(this.maxEntryGrowth === undefined ? {} : { maxEntryGrowth: this.maxEntryGrowth }),
      ...(this.protectedKinds === undefined ? {} : { protectedKinds: this.protectedKinds }),
      skillBundleLimits: this.skillBundleLimits,
      editGate: edit => edit.action === 'create' && edit.kind === 'skill' ? this.createConflictError(edit.id) : undefined,
      // local commits see the global store read-only through the rule layer
      ...(global ? {} : { globalEntries: this.globalState().entries }),
      ...(options.automatic === undefined ? {} : { automatic: options.automatic }),
      ...(options.rollbackOf === undefined ? {} : { rollbackOf: options.rollbackOf }),
      sourceSession: String(agent.session.id),
      // Rollback replays historical edits and must not re-stamp them with
      // today's project; a live commit records where it was learned.
      ...(options.rollbackOf === undefined ? this.stampFor(agent) : {}),
    })
    if (global) {
      saveHarnessState(getGlobalHarnessStateDir(this.home), state)
      appendGlobalRefinement(this.home, result)
    } else {
      saveHarnessState(getLocalHarnessStateDir(this.home, String(agent.session.id)), state)
      appendLocalRefinement(this.home, String(agent.session.id), result)
    }
    // No informational session event is appended for the commit: an
    // out-of-repo append would make the whole log refuse a cold read (see
    // `registerSessionEventType` in domain.ts for the vocabulary constraint
    // and why the legacy type stays registered). Durable facts already ride
    // known vocabulary (`tool/result` for tool commits, `command/done` for
    // `/refine`) plus the on-disk store. The scoped `harness/refined` emit
    // below still fires, so live observers and the invariant companion are
    // unaffected.
    const materialization = this.materializeSkills(agent, result)
    agentEvents(this.ctx, agent).emit('harness/refined', { result })
    return Object.assign(result, { materialization })
```

</details>

**依据 5 · 源码核查**：[src/store.ts:352-379](https://github.com/jasen215/dsh-continual-harness/blob/0432de6bb0d66f420f1b40f3889833d14d385f9e/src/store.ts#L352-L379)

技能文件物化失败不推翻已保存提交。

<details>
<summary>查看原文（28行）</summary>

```text
  /**
   * Materialize the SKILL.md bundles for skill ids touched by a committed
   * refinement, from the effective merged view, so dsh's filesystem skill
   * provider picks the generated skills up live. Write faults are collected
   * into the returned MaterializationResult; the already-persisted commit is
   * never failed (spec §7.5/§7.7).
   */
  private materializeSkills(agent: Agent, result: RefinementResult): MaterializationResult {
    const touched = touchedSkillIds(result.appliedEdits)
    if (touched.length === 0) {
      return { status: 'completed', written: [], unchanged: [], skipped: [], removed: [], errors: [] }
    }
    const effective = this.state(agent).entries.skill
    const activeSkills: typeof effective = {}
    for (const id of touched) {
      const entry = effective[id]
      if (entry !== undefined && entry.metadata?.lifecycleState !== 'archived') activeSkills[id] = entry
    }
    try {
      return reconcileSkillFiles(this.skillsDir, activeSkills, touched)
    } catch (error) {
      return {
        status: 'failed',
        written: [],
        unchanged: [],
        skipped: [],
        removed: [],
        errors: [{ code: 'materialize-failed', retryable: true, message: String(error) }],
```

</details>

**依据 6 · 作者声明**：[README.md:244-251](https://github.com/jasen215/dsh-continual-harness/blob/0432de6bb0d66f420f1b40f3889833d14d385f9e/README.md#L244-L251)

作者说明多进程不序列化及模型验证边界。

```text
## Known Limitations and Deferred Work

- No end-to-end tests with a real LLM: `completeViaAgent` depends on the loaded `llm` capability and provider/model configuration; tests cover the planning/review paths with a stub `Complete`. Real e2e requires `DEEPSEEK_API_KEY`.
- `compaction/end` is not part of the plugin's type union; the driver triggers it via string comparison after type narrowing, and the gate is silently skipped when the compaction capability is not loaded.
- Projection dedup is an in-process `WeakMap<Agent, digest>`: the first step after a session restart re-injects (stateless and idempotent, but one extra injection).
- Concurrent writes are last-writer-wins: multiple processes refining the same directory concurrently may overwrite each other; baseline conflict detection during planning can only catch read-after-write races, not serialize them.
- A failed automatic refinement degrades silently (only logged) and never interrupts the session.
- A content-shrink guard (rejecting updates that shrink an entry too far in one commit) is a planned follow-up and is not yet implemented; today only `maxEntryGrowth` caps how much an update may grow an entry.
```

#### 缺口

- 多进程冲突、局部回滚和已写状态但技能文件失败的真实恢复
  **影响**：影响在多个 DSH 实例内共享经验库
  **进一步探讨**：在隔离目录对一条本地技能制造普通写失败，检查读回及人工回滚防止覆盖

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 固定 A/B 到底执行什么，并如何计算开销？

**研究主题**：依赖、兼容与流程、效果与总成本、缺陷与关键质疑

#### 完整回答

明确 benchmark action 需要冻结案例、参考快照、单一 refinement 和有效模型；先派生候选快照并验证它是参考加这一条增量。每案例每重复次数运行参考与候选一对单元，实际用同一 provider/model 的完成接口生成执行者 JSON，然后把解析出的模型产物交给同一模型作评估。因而这里的执行证据是模型生成的文本，不能当成真实宿主 Agent 调用工具或做任务的验收。超时会取消该步，空执行回复允许重试一次；失败和不确定保留到判断并一起持久化。结果中的 auto_rollback 是决策字段，此入口保存后返回，没有实际调用回滚方法。相比比较两个完全变更过的环境，固定一条 delta 排除部分变量，但仍受模型随机性、同模型评判偏差与冻结任务范围影响。

宿主 LLM 是审阅、规划和 A/B 的运行依赖，案例每次一对，单边至少执行者和评估者各一轮，配对数翻倍会扩大开销，遇空回复可追加调用。设置重复数或自动节奏需要关注模型 Token、时间与缓存，源码无法给出实际费用或通过率。

#### 证据与依据

**依据 1 · 源码核查**：[src/benchmark-actions.ts:175-205](https://github.com/jasen215/dsh-continual-harness/blob/0432de6bb0d66f420f1b40f3889833d14d385f9e/src/benchmark-actions.ts#L175-L205)

验证冻结案例、参考和有效候选 delta。

<details>
<summary>查看原文（31行）</summary>

```text
  const agent = exec.agent
  if (!agent) throw benchmarkError('run:no-agent', 'harness_benchmark run requires a live agent')
  const referenceId = stringArg(args.reference_snapshot_id)
  if (referenceId === undefined) {
    throw benchmarkError('run:missing-argument', 'run requires reference_snapshot_id')
  }
  const refinementId = stringArg(args.refinement_id)
  if (refinementId === undefined) {
    throw benchmarkError('run:missing-argument', 'run requires refinement_id')
  }
  const runs = resolveRuns(args.runs, options)

  const frozenCases = loadBenchmark(store.home).filter(benchmarkCase => benchmarkCase.state === 'frozen')
  if (frozenCases.length === 0) {
    throw benchmarkError('run:no-frozen-cases', 'run requires at least one frozen benchmark case')
  }
  const reference = loadReferenceSnapshot(store.home, referenceId)
  if (reference === undefined) {
    throw benchmarkError('run:no-reference', `reference snapshot not found: ${referenceId}`)
  }
  const refinement = store.history(agent).find(result => result.id === refinementId)
  if (refinement === undefined) {
    throw benchmarkError('run:refinement-not-found', `no refinement with id ${refinementId} in the store history`)
  }

  const runId = `run-${Date.now().toString(36)}-${Math.random().toString(36).slice(2, 8)}`
  const candidate = deriveCandidateSnapshot(reference, refinement, `candidate-${runId}`)
  const delta = validateCandidateDelta(reference, candidate, refinementId)
  if (!delta.ok) {
    throw benchmarkError('run:candidate-delta', `candidate is not reference plus the single refinement ${refinementId}: ${delta.reason}`)
  }
```

</details>

**依据 2 · 源码核查**：[src/benchmark-actions.ts:207-240](https://github.com/jasen215/dsh-continual-harness/blob/0432de6bb0d66f420f1b40f3889833d14d385f9e/src/benchmark-actions.ts#L207-L240)

采用同一个模型跑参考/候选配对。

<details>
<summary>查看原文（34行）</summary>

```text
  const provider = resolveModelOption(args.provider, agent.options.provider)
  const model = resolveModelOption(args.model, agent.options.model)
  if (provider === undefined || model === undefined) {
    throw benchmarkError('run:model-options', 'run requires a provider and model: pass provider/model or configure the agent')
  }

  if (exec.signal?.aborted) {
    throw benchmarkError('run:aborted', 'run aborted; no cells were evaluated and no decision was recorded')
  }
  const evaluations: CellEvaluation[] = []
  const cellOptions = exec.signal === undefined ? {} : { signal: exec.signal }
  for (const benchmarkCase of frozenCases) {
    for (let iteration = 1; iteration <= runs; iteration += 1) {
      if (exec.signal?.aborted) break
      const [refCell, candCell] = await Promise.all([
        runCellEvaluation(ctx, {
          runId,
          side: 'reference',
          iteration,
          benchmarkCase,
          snapshot: reference,
          provider,
          model,
        }, cellOptions),
        runCellEvaluation(ctx, {
          runId,
          side: 'candidate',
          iteration,
          benchmarkCase,
          snapshot: candidate,
          provider,
          model,
        }, cellOptions),
      ])
```

</details>

**依据 3 · 源码核查**：[src/benchmark-actions.ts:248-279](https://github.com/jasen215/dsh-continual-harness/blob/0432de6bb0d66f420f1b40f3889833d14d385f9e/src/benchmark-actions.ts#L248-L279)

存储决策并报告回滚字段，没有调用回滚。

<details>
<summary>查看原文（32行）</summary>

```text
  const cells: Array<CellScore & { evidence: ExecutorEvidence | null }> = evaluations.map(cellFromEvaluation)
  const decision = decideBenchmark({
    runId,
    refinementId,
    cells,
    options: {
      passThreshold: options.passThreshold,
      regressionTolerance: options.regressionTolerance,
      maxFailedCells: options.maxFailedCells,
    },
  })
  appendBenchmarkRun(store.home, { runId, cells, decision, createdAt: decision.createdAt })

  return {
    action: 'run',
    ok: true,
    run_id: runId,
    refinement_id: refinementId,
    status: decision.status,
    inconclusive_reason: decision.inconclusiveReason ?? null,
    noise_floor: decision.noiseFloor,
    paired_delta: decision.pairedDelta,
    pairs: decision.pairs,
    reference_overall: decision.referenceOverall,
    candidate_overall: decision.candidateOverall,
    regression_cases: decision.regressionCases,
    failed_cells: decision.failedCells,
    feedback: decision.feedback,
    auto_rollback: decision.autoRollback,
    runs,
    cells: cells.length,
  }
```

</details>

**依据 4 · 源码核查**：[src/evaluate.ts:306-352](https://github.com/jasen215/dsh-continual-harness/blob/0432de6bb0d66f420f1b40f3889833d14d385f9e/src/evaluate.ts#L306-L352)

执行与评估模型一致，超时与空回复处理。

<details>
<summary>查看原文（47行）</summary>

```text
export async function runCellEvaluation(
  ctx: Context,
  input: CellEvaluationInput,
  options: CellEvaluationOptions = {},
): Promise<CellEvaluation> {
  const complete = options.complete ?? completeViaModel(ctx, input.provider, input.model, DEFAULT_EVALUATION_MAX_TOKENS)
  const timeoutMs = options.timeoutMs ?? DEFAULT_EVALUATION_TIMEOUT_MS
  const startedAt = Date.now()
  const recordedAt = new Date().toISOString()
  const base = {
    runId: input.runId,
    side: input.side,
    caseId: input.benchmarkCase.id,
    iteration: input.iteration,
    snapshotId: input.snapshot.snapshotId,
    stateHash: input.snapshot.stateHash,
    caseHash: hashBenchmarkCase(input.benchmarkCase),
    executorProvider: input.provider,
    executorModel: input.model,
    reviewerProvider: input.provider,
    reviewerModel: input.model,
    recordedAt,
  }

  // A phase timeout must cancel the underlying completion call, not just stop
  // waiting on it — otherwise an orphaned `llm.stream` keeps running. The
  // internal controller forwards the caller's signal and is aborted on timeout.
  const controller = new AbortController()
  const callerSignal = options.signal
  const unbridge = callerSignal === undefined ? undefined : bridgeAbortSignal(callerSignal, controller)
  const callSignal = controller.signal

  try {
    let executorText: string
    try {
      const runExecutor = () => raceWithTimeout(
        complete(EXECUTOR_SYSTEM_PROMPT, buildExecutorPrompt(input.benchmarkCase, input.snapshot), callSignal),
        timeoutMs,
        callerSignal,
        () => controller.abort(),
      )
      executorText = await runExecutor()
      // A provider can finish successfully yet yield nothing. Retry that once:
      // an empty reply is a lost observation, not evidence about the candidate,
      // and a lost pair is exactly the power the sign test cannot spare. Only
      // emptiness is retried — a malformed reply is a real parser verdict.
      if (executorText.trim() === '') executorText = await runExecutor()
```

</details>

**依据 5 · 源码核查**：[src/evaluate.ts:357-378](https://github.com/jasen215/dsh-continual-harness/blob/0432de6bb0d66f420f1b40f3889833d14d385f9e/src/evaluate.ts#L357-L378)

解析模型证据再传评估者。

<details>
<summary>查看原文（22行）</summary>

```text
    let evidence: ExecutorEvidence
    try {
      evidence = parseExecutorEvidence(executorText)
    } catch (error) {
      // EvidenceOverflowError carries its own structured reason; every other
      // parser throw is malformed executor output. The detail below is what
      // makes the failure diagnosable after the run.
      return error instanceof EvidenceOverflowError
        ? failedCell(base, null, 'evidence-overflow', startedAt)
        : failedCell(base, null, 'malformed-executor-json', startedAt, describeMalformedReply(executorText, error))
    }

    let reviewerText: string
    try {
      reviewerText = await raceWithTimeout(
        complete(REVIEWER_SYSTEM_PROMPT, buildReviewerPrompt(input.benchmarkCase, evidence), callSignal),
        timeoutMs,
        callerSignal,
        () => controller.abort(),
      )
    } catch (error) {
      return failedCell(base, evidence, failureReasonFor(error, callerSignal), startedAt)
```

</details>

#### 缺口

- 真实价格、同模型偏差和评分可复现性未测
  **影响**：影响把 benchmark 用作推广条件
  **进一步探讨**：合规范围内对照客观测试和人工独立复核，并记录模型用量

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何判断是否适合把一个项目经验交给自动流程？

**研究主题**：采用判断、新假设与验证

#### 完整回答

已能写清楚稳定复用规则的开发者，可先在单进程、独立的会话经验目录观察一次手动 local 提案，对照旧项目笔记。实际核对差异、生成文件与下次模型输入，分清模型的审核意见和用户授权。出现文件未写、基线漂移或模型评估不能复现时停用自动改写，保留工件与历史，按对象独立决定是否回滚，避免直接接受全局改变。自动节奏默认启用，做小样时应独立确认相关配置。若本来只需要让所有成员遵循固定规则，显式版本化共享规则仍是较容易审查的办法。

未来设想可把自动计划、持久提交与物化的三类状态用绑定版本的验收记录链接，在得不到预期技能文件时提示复核或显式回滚。对同一典型写入失败在现状及附加记录下做人工对照，比较恢复步骤、可定位的缺项和无故回滚。如果普通提交输出已经足以判断并修复，则无需新状态。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:325-370](https://github.com/jasen215/dsh-continual-harness/blob/0432de6bb0d66f420f1b40f3889833d14d385f9e/src/index.ts#L325-L370)

默认自动驱动及手动入口并存。

<details>
<summary>查看原文（46行）</summary>

```text
  registerHarnessTool(ctx, coordinator, {
    defaultGlobal: config.defaultGlobal,
  })
  // The /refine command adapter is an optional host capability: it registers
  // only when the Cordis context provides a `commands` service, and the
  // registration disposes with the plugin context. A missing capability logs
  // exactly one warning and never prevents the rest of the plugin from loading.
  // The adapter's default reporter delivers the settled outcome as a
  // plugin-source session message plus a harness log line.
  const commands = ctx.get('commands') as CommandsCapability | undefined
  if (commands) {
    // `commands.register()` returns the effect disposer itself, so handing it
    // straight back unregisters the command when the plugin context disposes.
    ctx.effect(() => registerRefineCommand(commands, coordinator, { defaultGlobal: config.defaultGlobal }))
  } else {
    ctx.logger('harness').warn('commands capability not available; the /refine command is not registered')
  }
  if (config.wrapupEnabled) {
    registerHarnessWrapup(ctx, store)
  }
  const benchmark = config.benchmark ?? DEFAULT_BENCHMARK_CONFIG
  if (benchmark.enabled) {
    registerBenchmarkTool(ctx, store, {
      defaultRuns: benchmark.defaultRuns,
      maxRuns: benchmark.maxRuns,
      passThreshold: benchmark.passThreshold,
      regressionTolerance: benchmark.regressionTolerance,
      maxFailedCells: benchmark.maxFailedCells,
    })
  }
  // Observation is registered before the projection and the driver, so the
  // facts either of them reads (the block sequence, cache-read evidence) are
  // already being tracked wherever the plugin runs.
  registerSessionProjectionObserver(ctx, store)
  registerHarnessProjection(ctx, store)
  const autoRefine = config.autoRefine ?? { enabled: true, turnInterval: DEFAULT_TURN_INTERVAL, cooldownMs: DEFAULT_COOLDOWN_MS, compact: true }
  registerHarnessDriver(ctx, coordinator, store, {
    enabled: autoRefine.enabled,
    turnInterval: autoRefine.turnInterval,
    cooldownMs: autoRefine.cooldownMs,
    compact: autoRefine.compact,
    plannerMaxTokens: config.plannerMaxTokens,
    maxTrajectoryChars: config.maxTrajectoryChars,
    trajectorySignalRatio: config.trajectorySignalRatio ?? DEFAULT_TRAJECTORY_SIGNAL_RATIO,
    auditReviews: config.auditReviews,
  })
```

</details>

**依据 2 · 源码核查**：[src/store.ts:352-379](https://github.com/jasen215/dsh-continual-harness/blob/0432de6bb0d66f420f1b40f3889833d14d385f9e/src/store.ts#L352-L379)

有可核的物化失败边界。

<details>
<summary>查看原文（28行）</summary>

```text
  /**
   * Materialize the SKILL.md bundles for skill ids touched by a committed
   * refinement, from the effective merged view, so dsh's filesystem skill
   * provider picks the generated skills up live. Write faults are collected
   * into the returned MaterializationResult; the already-persisted commit is
   * never failed (spec §7.5/§7.7).
   */
  private materializeSkills(agent: Agent, result: RefinementResult): MaterializationResult {
    const touched = touchedSkillIds(result.appliedEdits)
    if (touched.length === 0) {
      return { status: 'completed', written: [], unchanged: [], skipped: [], removed: [], errors: [] }
    }
    const effective = this.state(agent).entries.skill
    const activeSkills: typeof effective = {}
    for (const id of touched) {
      const entry = effective[id]
      if (entry !== undefined && entry.metadata?.lifecycleState !== 'archived') activeSkills[id] = entry
    }
    try {
      return reconcileSkillFiles(this.skillsDir, activeSkills, touched)
    } catch (error) {
      return {
        status: 'failed',
        written: [],
        unchanged: [],
        skipped: [],
        removed: [],
        errors: [{ code: 'materialize-failed', retryable: true, message: String(error) }],
```

</details>

**依据 3 · 源码核查**：[src/coordinator.ts:251-277](https://github.com/jasen215/dsh-continual-harness/blob/0432de6bb0d66f420f1b40f3889833d14d385f9e/src/coordinator.ts#L251-L277)

实际回滚入口与状态检查。

<details>
<summary>查看原文（27行）</summary>

```text
        return { ...errorResult('validation', 'invalid-request', validationError) }
      }
      if (request.signal?.aborted) return errorResult('validation', 'aborted', 'refinement request aborted')

      if (request.mode === 'rollback') {
        const history = options.store.history(request.agent)
        const resolved = rollbackErrorFor(history, request.rollbackId, request.scope)
        if ('error' in resolved) return errorResult('validation', resolved.error.code, resolved.error.message)
        const key = request.scope === 'global' ? 'global' : `local:${String(request.agent.session.id)}`
        return mutex.run(key, async () => {
          if (request.signal?.aborted) return errorResult('commit', 'aborted', 'refinement request aborted')
          const commitHistory = options.store.history(request.agent)
          const commitResolved = rollbackErrorFor(commitHistory, request.rollbackId, request.scope)
          if ('error' in commitResolved) return errorResult('commit', commitResolved.error.code, commitResolved.error.message)
          const commitTarget = commitResolved.target
          const commitState = request.scope === 'global' ? options.store.globalState() : options.store.localState(request.agent)
          const proposal = rollbackProposal(commitTarget)
          try {
            const result = await options.store.applyRefinement(request.agent, proposal, {
              global: request.scope === 'global',
              rollbackOf: commitTarget.id,
              baseline: commitState,
            })
            return attachDiagnostics(options, request, executionFromCommit(result, 'not-required'))
          } catch (error) {
            return errorResult('commit', 'commit-failed', error instanceof Error ? error.message : String(error))
          }
```

</details>

**依据 4 · 源码核查**：[src/benchmark-actions.ts:261-279](https://github.com/jasen215/dsh-continual-harness/blob/0432de6bb0d66f420f1b40f3889833d14d385f9e/src/benchmark-actions.ts#L261-L279)

A/B 决策中的 rollback 字段不是执行证明。

<details>
<summary>查看原文（19行）</summary>

```text
  return {
    action: 'run',
    ok: true,
    run_id: runId,
    refinement_id: refinementId,
    status: decision.status,
    inconclusive_reason: decision.inconclusiveReason ?? null,
    noise_floor: decision.noiseFloor,
    paired_delta: decision.pairedDelta,
    pairs: decision.pairs,
    reference_overall: decision.referenceOverall,
    candidate_overall: decision.candidateOverall,
    regression_cases: decision.regressionCases,
    failed_cells: decision.failedCells,
    feedback: decision.feedback,
    auto_rollback: decision.autoRollback,
    runs,
    cells: cells.length,
  }
```

</details>

#### 缺口

- 经验治理较常规项目指导的净收益未知
  **影响**：只支持验证性观察
  **进一步探讨**：对同一项目规则分别使用定稿笔记和本地 refinement 做相同任务

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
