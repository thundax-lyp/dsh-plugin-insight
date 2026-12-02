# DSH LLM Fallbacks

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[2462a0d](https://github.com/omdsh-dev/dsh-llm-fallbacks/tree/2462a0dbe3ed323c22f782d6f375e10ed37a0a24)

<!-- BEGIN META -->
[![GitHub ★ 29](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=29&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/dsh-llm-fallbacks) [![npm 30d 11,102](https://img.shields.io/static/v1?label=npm+30d&message=11%2C102&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-llm-fallbacks) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-llm-fallbacks)
<!-- END META -->

> **功能**：为 DeepSeek Harness 增加命名模型备用链，按失败码、时段与冷却策略选择备用模型。

> **亮点**：以命名虚拟路由表达可复用的备用策略，将是否已输出和可替代目标当成状态，见 [Q01](#research-q01)、[Q02](#research-q02)。

> **主要限制**：已有输出不能在当前调用内拼接另一个模型；备用调用还改变数据及账单的目的地边界，见 [Q02](#research-q02)、[Q03](#research-q03)。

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
  - [Q01 · 哪些任务能用备用模型链，何时模型选择不触发它？](#detail-section-11)
  - [Q02 · 什么时候可以另试模型，已开始流式输出时会怎样？](#detail-section-12)
  - [Q03 · 多模型与角色配置会把数据、延迟和冷却带到哪里？](#detail-section-13)
  - [Q04 · 在哪种任务试用能识别收益与副作用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：反复依赖外接模型执行只读任务，已为至少两个兼容模型明确输入权限。

宿主原有重试保留同一显式模型路径，用户可手动切其他模型并重新提交。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 命名链路 | 让选中会话采用备用候选 | 仅对显式虚拟路由 | 
 | 失败切换 | 在可换的阶段选择下一项 | 受输出、错误及次数限制 | 
 | 角色链 | 为符合条件的角色指派路由 | 显式路由优先 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | DSH llm runtime | 是 | 实际注册与运行模型适配器 | 虚拟路由不可用 | 
 | 兼容授权模型 | 是 | 主/备实际调用 | 链可见但可能失败 | 
 | 配置及宿主重试 | 按路径 | 定义切换与后续重入 | 结果与预期路径不同 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 配置 | 核查目标供应方及命名链 | 只含批准对象 | 
 | 选链 | 使用虚拟模型提交只读任务 | 可追溯到真实候选 | 
 | 核查 | 读输出与错误并查看账单 | 未知后审查或切显式模型 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 两个可用模型与宿主 | 配链与权限 | 费率和时间未知 | 
 | 持续 | 同一任务可能调用多模型 | 核对延迟及数据范围 | 成功率和单位费用未知 | 
 | 失败 | 可能已消费调用 | 识别已输出及重新提交边界 | 未测实际恢复成本 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 失败回退 | 固定源码有候选选择及终止 | 真实可用性 | 
 | 输出承诺 | 提交后不继续本次切换 | 下游任务恢复 | 
 | 冷却 | 会话状态受配置控制 | 长期分摊和资源 |

> **思考**：已有输出不能在当前调用内拼接另一个模型；备用调用还改变数据及账单的目的地边界，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：以命名虚拟路由表达可复用的备用策略，将是否已输出和可替代目标当成状态，见 [Q01](#research-q01)、[Q02](#research-q02)。

把动作提交、候选淘汰与半开恢复分别表达，便于比对终止及重入。没有同版本实际运行记录。

<a id="detail-section-5"></a>

### 1.4 主要限制

已有输出不能在当前调用内拼接另一个模型；备用调用还改变数据及账单的目的地边界，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

只在可重放的非敏感只读任务试一条已批准的链。意外路由、部分流输出失真或账单不能追溯时切回显式模型，见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持命名路由、条件切换与冷却。未验证真实供应方与宿主联动。

- 已检查：作者 README、包清单、源码路径 README.zh-CN.md、bundle/cordis.patch.yml、src/chain-walk.ts、src/index.ts、src/recovery.ts、src/subagents-seam.ts、src/virtual-adapter.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查宿主 adapter、切换及角色转接，未接通真实模型和宿主。
- 下一步：同一固定题比较正常、输出前失败及输出后失败的实际候选、结果和账单。

**分析版本**

- **仓库**：[omdsh-dev/dsh-llm-fallbacks](https://github.com/omdsh-dev/dsh-llm-fallbacks)
- **版本号**：0.8.11（[固定提交 2462a0d](https://github.com/omdsh-dev/dsh-llm-fallbacks/tree/2462a0dbe3ed323c22f782d6f375e10ed37a0a24)）
- **版本日期**：2026-11-26（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

给同一用户场景绑定数据级别与候选准入，比较成功完成、额外等待及误发送，见 [Q04](#research-q04)。

同一固定题比较正常、输出前失败及输出后失败的实际候选、结果和账单。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 174 | 7076 | — | — | 102042 |
| .ts | source | 41 | 16696 | 8192 | 7714 | — |
| .mjs | source | 1 | 68 | 48 | 17 | — |
| .tsx | source | 3 | 2641 | 1985 | 592 | — |
| .ts | test | 48 | 22910 | 15145 | 5505 | — |
| .tsx | test | 3 | 2343 | 1704 | 441 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/omdsh-dev/dsh-llm-fallbacks/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：一个指定的虚拟模型怎么回退，哪些失败、输出与数据边界需要人工验收？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 哪些任务能用备用模型链，何时模型选择不触发它？

**研究主题**：场景与需求、贡献与相对优势、功能与机制、依赖、兼容与流程

#### 完整回答

反复从一个应用调多个模型的 DSH 管理者希望某个供应方限流时仍能尝试备用。插件把配置链注册成模型列表中的虚拟行，依赖宿主 llm runtime，只在采用命名链时接管；真实供应方路径仍可由宿主原有 retry 管理。链配置只要非空就出现列表项，实际运行再到指定时区解析有效条目，拒绝空链、无效链或不能委派的头。列表出现不说明模型可用。相比用户换模型再提交，增量是可预先限定候选的组合。

#### 证据与依据

**依据 1 · 源码核查**：[src/virtual-adapter.ts:371-406](https://github.com/omdsh-dev/dsh-llm-fallbacks/blob/2462a0dbe3ed323c22f782d6f375e10ed37a0a24/src/virtual-adapter.ts#L371-L406)

配置和 llm 注入决定行是否注册。

<details>
<summary>查看原文（36行）</summary>

```text
  const reconcile = () => {
    const config = readConfig()
    // The rows are visible whenever a chain is configured
    // (`isFallbackActive` = `chains.length > 0`); a chain's conformance is NOT
    // part of registration — a chain with empty or non-conforming entries
    // still earns its row, and the delegate refuses it via `effectiveHeadOf`.
    const shouldRegister = isFallbackActive(config)
    if (shouldRegister && !registered) {
      if (llm === undefined) return
      try {
        disposeAdapter = llm.registerAdapter([FALLBACKS_PROVIDER], adapter)
        registered = true
        logger.info('llm-fallbacks: virtual adapter registered — FallbacksChain/<chain id> rows are selectable in the model picker')
      } catch (error) {
        // Multi-fiber dedupe (P2, mirroring the service/gateway/typert
        // children): a later fiber applying over a shared context root hits
        // the runtime's loud duplicate-key failure — the FIRST fiber owns
        // the route while later fibers degrade gracefully. Key on the stable
        // `DUPLICATE_ADAPTER` code, not `instanceof` — the peer module
        // identity can differ across plugin/host boundaries.
        if (!(error instanceof Error) || !('code' in error) || error.code !== 'DUPLICATE_ADAPTER') throw error
        logger.debug('llm-fallbacks: virtual adapter already registered — no route on this fiber (multi-fiber dedupe)')
      }
    } else if (!shouldRegister && registered) {
      disposeAdapter?.()
      disposeAdapter = undefined
      registered = false
      logger.info('llm-fallbacks: virtual adapter unregistered — FallbacksChain rows hidden from the model picker')
    }
  }

  ctx.inject(['llm'], (llmCtx) => {
    llm = llmCtx.llm
    reconcile()
    return () => {
      // Fiber unload / `llm` service removal: withdraw the route.
```

</details>

**依据 2 · 源码核查**：[src/chain-walk.ts:635-681](https://github.com/omdsh-dev/dsh-llm-fallbacks/blob/2462a0dbe3ed323c22f782d6f375e10ed37a0a24/src/chain-walk.ts#L635-L681)

实际请求检查命名链、时段、合规头及宿主可用。

<details>
<summary>查看原文（47行）</summary>

```text
function resolveWalk(deps: ChainWalkDeps, options: GenerateOptions): WalkStart {
  const config = deps.readConfig()
  // The walk's ONE clock read: the chain tail and the slot-rotation log read
  // this instant, so a request landing on a slot boundary cannot anchor to
  // two different slots.
  const now = new Date()
  const owner = options.sessionId
  const chain = config.chains.find((entry) => entry.id === options.model)
  if (chain === undefined) {
    throw guardError(
      `llm-fallbacks: unknown virtual chain "${String(options.model)}" — re-select a chain in the model picker`,
      UNKNOWN_CHAIN_CODE,
    )
  }
  const entries = resolveEffectiveChain(chain, now, config.tz ?? 'Asia/Shanghai')
  if (entries.length === 0) {
    throw guardError(
      'llm-fallbacks: the effective chain is empty — the virtual FallbacksChain route has no head to delegate to',
      EMPTY_EFFECTIVE_CHAIN_CODE,
    )
  }
  // Conformance gate (PR #62 semantics, per chain): a non-conforming entries
  // tail earns no delegate even though the picker row is visible. Same gate
  // for every walk — there is no origin split any more.
  if (!isAllDayConforming(chain.entries)) {
    throw guardError(
      'llm-fallbacks: the chain is not conforming (exactly one official model required) — refusing to delegate',
      UNDISPATCHABLE_HEAD_CODE,
    )
  }
  const head = firstDispatchableExactHead(entries)
  if (head === undefined) {
    throw guardError(
      'llm-fallbacks: the effective chain head cannot be dispatched (wildcard, malformed, or self-route) — refusing to delegate',
      UNDISPATCHABLE_HEAD_CODE,
    )
  }
  const llm = deps.getLlm()
  if (llm === undefined) {
    // The route is registered on a live `llm` service; absence means the fiber
    // is tearing down. Defensive — never silently drop the call.
    throw guardError(
      'llm-fallbacks: the llm runtime is unavailable — cannot delegate the FallbacksChain call',
      LLM_UNAVAILABLE_CODE,
    )
  }
  return { config, now, chain, entries, head, llm, owner }
```

</details>

**依据 3 · 作者声明**：[README.zh-CN.md:15-27](https://github.com/omdsh-dev/dsh-llm-fallbacks/blob/2462a0dbe3ed323c22f782d6f375e10ed37a0a24/README.zh-CN.md#L15-L27)

作者限定只有选中的虚拟路由参与。

<details>
<summary>查看原文（13行）</summary>

```text
dsh（DeepSeek Harness）的自动模型降级插件：插件注册 N 条**命名虚拟链**，每条在模型选择器中都是一行 **`FallbacksChain / <链 id>`**——选择某条链的会话沿该链行走，llm 请求在列出的失败码上持续失败（权限错误、配额超限、限流 429 等）时，请求会在下一个可用 provider/model 上重试，任务不会因模型问题中断。选择**真实** provider/model 的会话**没有插件降级**，只由 `llm-retry` 处理。在 Fallbacks 设置卡中创建链，然后选择它的 `FallbacksChain / <id>` 行即可。

两个 dsh 前端均可用：**web** profile（设置 → 插件配置 → Fallbacks 卡片）与 **dsh-tui** 终端 profile（`/fallbacks` 会话诊断、`/fallbacks config` 回读、`/settings` 的 fallbacks 分区用于编辑）。

## 三项核心能力

### 自动模型降级

会话模型选择走 `FallbacksChain / <链 id>` 时——root agent 选中该行，或子代理的角色以「指定降级链」指向该链——沿该链行走：请求在**输出任何内容之前**命中触发码，就在同一个请求内改到下一个可用 provider/model，step 继续运行。选择真实 provider/model 的会话不获得任何插件降级。无需手动切换模型；在配置链之前（`chains` 为空是唯一初始状态）插件不做任何事。

- **谁能拿到链**：只有模型选择走 `FallbacksChain / <链 id>` 的会话。包括选中该行的 root agent，以及角色「指定降级链」指向该链、分发时被盖章到该行的 subagent（本地 backend、请求上没有显式路由）。真实 provider/model 选择——无论 root 还是 subagent——完全交给 llm-retry。
- **触发**：`triggerCodes`（默认 `AUTH` / `QUOTA` / `RATE_LIMIT`）——**任何** dsh 失败码都可用，包括 `CONTEXT_WINDOW_EXCEEDED`（会降级到上下文窗口更大的候选）。可重试失败（5xx、`TRANSPORT`、`TIMEOUT` 等）先交给 llm-retry；它的每次重试都会重新进入 walk，并从刚进入冷却的链头之后开始。
- **已输出即提交**：第一个**输出** chunk 即提交该尝试——block start 算输出，`usage` 元数据块不算——提交之后的失败**不会**在该请求内切换，已产出的输出无法撤回。失败上抛给 loop；恢复路径是 llm-retry 重入（新的一次 walk）或终止失败。
```

</details>

#### 缺口

- 多模型权限和宿主轮流重试未实际运行
  **影响**：不能确认虚拟分发可在所有版本工作
  **进一步探讨**：只用测试模型链验证列表、无效条目与实际目标

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 什么时候可以另试模型，已开始流式输出时会怎样？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

配置挑选失败码，另有代码内固定候选错误归类。第一个真实输出（含块开始）会锁定当前尝试，纯 usage 可在提交前暂存；未提交且匹配的失败会入账并寻找备选，达到切换上限或无备选时原样返回终止。输出后错误只在当前调用上交付并记账，不将另一供应方拼到已开始的输出。后续是否重新进入链由宿主 retry 决定。请求修复尝试与切换次序也不同，代码为单候选记录已修控制项，避免某个修复无界重跑。

#### 证据与依据

**依据 1 · 源码核查**：[src/chain-walk.ts:884-913](https://github.com/omdsh-dev/dsh-llm-fallbacks/blob/2462a0dbe3ed323c22f782d6f375e10ed37a0a24/src/chain-walk.ts#L884-L913)

首次输出确定提交点，usage 不提交，单候选修复有记录。

<details>
<summary>查看原文（30行）</summary>

```text
    // Everything else — including a block START — is output and commits: a
    // switch after an opened block would pour the next candidate's deltas into
    // this attempt's partial block, which assembly then drops (QC2 option b).
    // The flag LATCHES: once committed, a later `usage` must not un-commit it.
    let committed = false
    let swallowed: { chunk: StreamChunk; code: string } | undefined
    // §3.2 plus the entry's pinned effort: the pin REPLACES the caller's
    // selection for this hop (before adaptation, so a route that does not list
    // it loses the control entirely instead of silently falling back to the
    // caller's).
    const pinned = target.effort
    let attemptOptions = await adaptForTarget(
      pinned === undefined ? options : { ...options, reasoningEffort: ReasoningEffortId(pinned) },
      target,
      modelInfoOf,
      deps.log.debug,
    )
    // T2 reactive repair: controls already repaired ONCE on this candidate. A
    // repair is a request fix, not a chain switch — it books nothing and spends
    // no switch — so its only state is this per-candidate set, which makes a
    // second identical rejection a forwarded failure instead of a loop.
    const repaired = new Set<RepairableControl>()
    for (;;) {
      committed = false
      swallowed = undefined
      let repair: RepairableControl | undefined
      // Pre-output `usage` is buffered, not yielded: a repair re-streams this
      // attempt, and the rejected request's usage must not reach the consumer
      // (pinned: one usage chunk per logical attempt). Any other chunk flushes
      // the buffer first, preserving arrival order.
```

</details>

**依据 2 · 源码核查**：[src/chain-walk.ts:925-979](https://github.com/omdsh-dev/dsh-llm-fallbacks/blob/2462a0dbe3ed323c22f782d6f375e10ed37a0a24/src/chain-walk.ts#L925-L979)

错误归类、终端记录和已有输出时的终态边界。

<details>
<summary>查看原文（55行）</summary>

```text
          }
          // An operator-listed code keeps its identity and booking; only an
          // unlisted OAuth-shaped `INVALID_REQUEST` is judged as `AUTH`, so
          // `triggerCodes: ['INVALID_REQUEST']` still switches and a removed
          // `AUTH` still declines.
          const original = failure.code
          const code = config.triggerCodes.includes(original) || ROUTE_DEAD_CODES.has(original)
            ? original
            : original === 'INVALID_REQUEST'
              && OAUTH_SUBJECT.test(failure.message)
              && !OAUTH_TRANSIENT.test(failure.message)
              ? 'AUTH'
              : original
          if (
            config.triggerCodes.includes(code)
            || ROUTE_DEAD_CODES.has(code)
            || SHAPE_REJECTED_CODES.has(code)
          ) {
            swallowed = { chunk, code }
            break
          }
        }
        if (chunk.type === 'finish') {
          // Both attempt-boundary transactions run BEFORE the terminal chunk is
          // delivered: a consumer that stops on `finish` closes this generator at
          // that yield, so anything written after it would never run.
          if (failure === undefined) {
            // A normal finish is attempt-level success (the route-keyed half-open
            // closure, §3.3); an aborted finish is neither success nor a trigger.
            if (chunk.reason.kind !== 'aborted' && state !== undefined) {
              deps.states.observeSuccess(state, key)
            }
          } else {
            // Every forwarded failure is booked at the attempt boundary: a
            // post-output failure is never replayed inside this walk, and a
            // non-trigger failure ends it, so the cooldown is the only memory
            // that lets an llm-retry re-entry resume past this head. The
            // request-scoped exclusion applies only to an UNLISTED code — a
            // listed code reaches here too when it fails after output, and it
            // keeps the pre-existing trigger booking.
            bookFailure(target, failure.code, forwardedRequestScoped(failure.code))
          }
          for (const pending of pendingUsage) yield pending
          pendingUsage.length = 0
          yield chunk
          return
        }
        if (chunk.type === 'usage' && !committed) {
          pendingUsage.push(chunk)
          continue
        }
        for (const pending of pendingUsage) yield pending
        pendingUsage.length = 0
        yield chunk
        if (chunk.type !== 'usage') committed = true
```

</details>

**依据 3 · 源码核查**：[src/chain-walk.ts:999-1024](https://github.com/omdsh-dev/dsh-llm-fallbacks/blob/2462a0dbe3ed323c22f782d6f375e10ed37a0a24/src/chain-walk.ts#L999-L1024)

候选和切换上限实际控制后续。

<details>
<summary>查看原文（26行）</summary>

```text
    // A stream that ends with no terminal chunk yields no finish of its own —
    // the adapter never produced one, so the walk has nothing to add.
    if (swallowed === undefined) return

    bookFailure(target, swallowed.code, SWALLOWED_REQUEST_SCOPED_CODES)
    // §3.1 step 4: no surviving candidate, or the switch cap reached — the
    // last attempt's terminal failure is re-emitted verbatim.
    const next = switches < config.maxSwitchesPerStep ? await advanceFrom(target, swallowed.code) : undefined
    if (next === undefined || next.target === undefined) {
      yield swallowed.chunk
      return
    }
    switches += 1
    deps.log.info(
      'llm-fallbacks: agent "%s" fallback switch (降级切换) %s/%s -> %s/%s (chain=%s, reason=%s, candidates=%o)',
      owner ?? '',
      target.provider,
      target.model,
      next.target.provider,
      next.target.model,
      chain.id,
      'trigger-code',
      next.candidates,
    )
    target = next.target
  }
```

</details>

#### 缺口

- 真实计费、工具输出和取消情况下的上游行为未知
  **影响**：不保证每个失败都换模型、也不保证部分任务可自动重做
  **进一步探讨**：用固定测试提供方模拟输出前后失败和额度用尽

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 多模型与角色配置会把数据、延迟和冷却带到哪里？

**研究主题**：依赖、兼容与流程、效果与总成本、工程质量与复用、缺陷与关键质疑

#### 完整回答

错误按调用记入已失败集合；非请求专属的会在会话 owner 上冷却路由。半开模式根据连续错误延长恢复，空 owner 时不会写会话冷却。状态进程内，重启可改变候选。在角色分派扩展中，已声明角色、链和本地后端满足条件，且没有显式路由时才补虚拟链，显式模型保留。备用模型将接到委派的数据，管理员要在所有模型供应方上核对可发送范围与同一数据收费，不能把备用视作隐式同供应方。

#### 证据与依据

**依据 1 · 源码核查**：[src/chain-walk.ts:731-766](https://github.com/omdsh-dev/dsh-llm-fallbacks/blob/2462a0dbe3ed323c22f782d6f375e10ed37a0a24/src/chain-walk.ts#L731-L766)

重试、冷却以及 owner 守卫。

<details>
<summary>查看原文（36行）</summary>

```text
    return state !== undefined && deps.states.isSuppressed(state, key, Date.now(), config.recovery ?? 'timer')
  }

  /**
   * Book a swallowed failure on `failed` (§3.3). A ROUTE-scoped failure cools
   * the route — the only cross-call memory, so an llm-retry re-entry resumes
   * past it. Under half-open this single write is also rule 5b: the escalated
   * duration comes from the consecutive-failure counter, so a failed probe
   * with no surviving target is re-suppressed exactly like one with a target.
   */
  const coolRoute = (failed: EffectiveHead): void => {
    if (owner === undefined) return
    const state = deps.states.get(owner)
    const key = selectorKey(failed.provider, failed.model)
    const until = config.revertPolicy === 'never'
      ? Number.POSITIVE_INFINITY
      : (config.recovery ?? 'timer') === 'half-open'
        ? Date.now() + escalatedCooldownMs(config.cooldownMs, state.recovery.recordFailure(key))
        : Date.now() + config.cooldownMs
    deps.states.suppress(state, key, until)
  }

  /**
   * Book one failed attempt at the attempt boundary (§3.3): the per-call
   * failed key, plus the route-scoped cooldown unless `requestScoped` names the
   * code. Booking is INDEPENDENT of the swallow/switch decision — a failure
   * after output is forwarded and ends this walk, yet the next walk must still
   * see that head as dead.
   *
   * @param requestScoped - the codes request-scoped on THIS path: the swallowed
   *   trigger path keeps {@link SWALLOWED_REQUEST_SCOPED_CODES}, a forwarded
   *   failure takes {@link forwardedRequestScoped}.
   */
  const bookFailure = (failed: EffectiveHead, code: string, requestScoped: ReadonlySet<string>): void => {
    failedKeys.add(selectorKey(failed.provider, failed.model))
    if (!requestScoped.has(code)) coolRoute(failed)
```

</details>

**依据 2 · 源码核查**：[src/recovery.ts:1-18](https://github.com/omdsh-dev/dsh-llm-fallbacks/blob/2462a0dbe3ed323c22f782d6f375e10ed37a0a24/src/recovery.ts#L1-L18)

恢复状态与进程生命周期相关。

<details>
<summary>查看原文（18行）</summary>

```text
/**
 * Half-open recovery state machine (plan fallbacks-half-open-recovery Task 2).
 *
 * `RecoveryStore` tracks per-route consecutive-failure counters and half-open
 * episode flags, keyed `${provider}/${model}` via `selectorKey`. It is held
 * per-agent on `AgentFallbackState` and is session-scoped in-memory (same
 * lifetime as the cooldown store; a restart resets every route to a flat
 * first cooldown).
 *
 * The store is pure logic — zero imports, the cooldown.ts purity precedent —
 * so it is unit-testable without a host (recovery.spec.ts imports this module
 * directly).
 *
 * State machine (plan P2):
 * 1. `recordFailure` — a suppression write: increments the consecutive-failure
 *    counter and clears any half-open episode (rule 1).
 * 2. `escalatedCooldownMs` — bounded geometric escalation of the suppression
 *    duration (rule 2).
```

</details>

**依据 3 · 源码核查**：[src/subagents-seam.ts:697-739](https://github.com/omdsh-dev/dsh-llm-fallbacks/blob/2462a0dbe3ed323c22f782d6f375e10ed37a0a24/src/subagents-seam.ts#L697-L739)

角色链与显式覆盖规则。

<details>
<summary>查看原文（43行）</summary>

```text
   * `true` when the spawn spec already carries an explicit `agentOptions`
   * route (either field set): the AUTHORIZED route — `injectRoleChain` never
   * stamps over it.
   */
  const hasExplicitAgentOptions = (spec: SubagentActivationSpecView | undefined): boolean => {
    const agentOptions = spec?.agentOptions
    return typeof agentOptions?.provider === 'string' || typeof agentOptions?.model === 'string'
  }

  /**
   * `injectRoleChain` (named virtual chains §3): the slim dispatch mapping for
   * ONE local dispatch. FOUR conditions only:
   *
   * 1. a declared role resolved (the caller's outer gate — checked by the
   *    wrapper);
   * 2. the role's `chain` is non-empty AND names a DECLARED `chains[].id`
   *    (an undeclared pointer behaves as NOT SPECIFIED — the validator warns
   *    at startup and the child inherits the delegating agent's route);
   * 3. the spec carries no explicit `agentOptions` (explicit wins);
   * 4. the backend is LOCAL (the enclosing branch).
   *
   * No host-policy consultation, no conformance check: a declared-but-
   * non-conforming chain is still stamped and the walk's own tail gate
   * refuses it. Contained: any throwing config read degrades to `undefined`
   * (the caller's spec is forwarded untouched) with one debug line.
   */
  const injectRoleChain = (
    spec: SubagentActivationSpecView,
    role: string,
  ): SubagentActivationSpecView | undefined => {
    try {
      if (options.source === undefined) return undefined
      if (hasExplicitAgentOptions(spec)) return undefined
      const config = options.source()
      if (!isFallbackActive(config)) return undefined
      const declared = config.roles.list.find((entry) => entry.id === role)
      const chainId = declared?.chain
      if (chainId === undefined || chainId === '') return undefined
      if (!config.chains.some((chain) => chain.id === chainId)) {
        debug(`llm-fallbacks: subagent seam — role "${role}" names undeclared chain "${chainId}"; the child inherits the delegating agent's route`)
        return undefined
      }
      return {
```

</details>

#### 缺口

- 不同模型兼容性、请求计费和实际数据保留未知
  **影响**：备用目标增加成本与治理范围
  **进一步探讨**：仅同权限测试模型确认谁收到何种上下文与恢复顺序

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 在哪种任务试用能识别收益与副作用？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

适合已有两个合规供应方，经常处理可重放的只读请求的人。用固定测试题和已批准路由，比较只启用宿主 retry 与使用命名链，记录首输出前失效、开始输出后失败、最终答案和累计调用。若部分答案被错误续接、未经核实的供应方得到文本或者账单无法解释，应切回显式模型。可试验增加批准的数据分级与链限制，比较任务完成和额外确认时间；若两者不能同时改善，保留手工切换。

#### 证据与依据

**依据 1 · 源码核查**：[src/chain-walk.ts:947-979](https://github.com/omdsh-dev/dsh-llm-fallbacks/blob/2462a0dbe3ed323c22f782d6f375e10ed37a0a24/src/chain-walk.ts#L947-L979)

输出后不在当前调用串接第二供应方。

<details>
<summary>查看原文（33行）</summary>

```text
        if (chunk.type === 'finish') {
          // Both attempt-boundary transactions run BEFORE the terminal chunk is
          // delivered: a consumer that stops on `finish` closes this generator at
          // that yield, so anything written after it would never run.
          if (failure === undefined) {
            // A normal finish is attempt-level success (the route-keyed half-open
            // closure, §3.3); an aborted finish is neither success nor a trigger.
            if (chunk.reason.kind !== 'aborted' && state !== undefined) {
              deps.states.observeSuccess(state, key)
            }
          } else {
            // Every forwarded failure is booked at the attempt boundary: a
            // post-output failure is never replayed inside this walk, and a
            // non-trigger failure ends it, so the cooldown is the only memory
            // that lets an llm-retry re-entry resume past this head. The
            // request-scoped exclusion applies only to an UNLISTED code — a
            // listed code reaches here too when it fails after output, and it
            // keeps the pre-existing trigger booking.
            bookFailure(target, failure.code, forwardedRequestScoped(failure.code))
          }
          for (const pending of pendingUsage) yield pending
          pendingUsage.length = 0
          yield chunk
          return
        }
        if (chunk.type === 'usage' && !committed) {
          pendingUsage.push(chunk)
          continue
        }
        for (const pending of pendingUsage) yield pending
        pendingUsage.length = 0
        yield chunk
        if (chunk.type !== 'usage') committed = true
```

</details>

**依据 2 · 源码核查**：[src/chain-walk.ts:999-1024](https://github.com/omdsh-dev/dsh-llm-fallbacks/blob/2462a0dbe3ed323c22f782d6f375e10ed37a0a24/src/chain-walk.ts#L999-L1024)

最后错误与切换实际日志。

<details>
<summary>查看原文（26行）</summary>

```text
    // A stream that ends with no terminal chunk yields no finish of its own —
    // the adapter never produced one, so the walk has nothing to add.
    if (swallowed === undefined) return

    bookFailure(target, swallowed.code, SWALLOWED_REQUEST_SCOPED_CODES)
    // §3.1 step 4: no surviving candidate, or the switch cap reached — the
    // last attempt's terminal failure is re-emitted verbatim.
    const next = switches < config.maxSwitchesPerStep ? await advanceFrom(target, swallowed.code) : undefined
    if (next === undefined || next.target === undefined) {
      yield swallowed.chunk
      return
    }
    switches += 1
    deps.log.info(
      'llm-fallbacks: agent "%s" fallback switch (降级切换) %s/%s -> %s/%s (chain=%s, reason=%s, candidates=%o)',
      owner ?? '',
      target.provider,
      target.model,
      next.target.provider,
      next.target.model,
      chain.id,
      'trigger-code',
      next.candidates,
    )
    target = next.target
  }
```

</details>

**依据 3 · 源码核查**：[src/virtual-adapter.ts:394-411](https://github.com/omdsh-dev/dsh-llm-fallbacks/blob/2462a0dbe3ed323c22f782d6f375e10ed37a0a24/src/virtual-adapter.ts#L394-L411)

链取消或服务卸载可撤回 adapter。

<details>
<summary>查看原文（18行）</summary>

```text
    } else if (!shouldRegister && registered) {
      disposeAdapter?.()
      disposeAdapter = undefined
      registered = false
      logger.info('llm-fallbacks: virtual adapter unregistered — FallbacksChain rows hidden from the model picker')
    }
  }

  ctx.inject(['llm'], (llmCtx) => {
    llm = llmCtx.llm
    reconcile()
    return () => {
      // Fiber unload / `llm` service removal: withdraw the route.
      disposeAdapter?.()
      disposeAdapter = undefined
      registered = false
      llm = undefined
    }
```

</details>

#### 缺口

- 同任务节时、错误率和模型账单未知
  **影响**：采用结论只支持受限试用
  **进一步探讨**：用只读且可重放的测试题记录环境、请求次数和结果

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)
