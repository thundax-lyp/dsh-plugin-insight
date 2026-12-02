# DSH NTR

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[9a1b433](https://github.com/GDWhisper/dsh-ntr/tree/9a1b433bb200b4688099d3b5c4450cefae026ffd)

<!-- BEGIN META -->
[![GitHub ★ 160](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=160&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/GDWhisper/dsh-ntr) [![npm 30d 10,583](https://img.shields.io/static/v1?label=npm+30d&message=10%2C583&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ntr) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ntr)
<!-- END META -->

> **功能**：把已批准的外部 ACP 代理接到 DSH 的对话与权限界面。

> **亮点**：复用宿主消息日志让外部代理结果可从同一会话观察，见 [Q01](#research-q01)。

> **主要限制**：主界面的回合结束不能作为外部进程停止证明。权限等待可按配置自动选择，见 [Q02](#research-q02)、[Q03](#research-q03)。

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
  - [Q01 · 何时值得把外部代理结果接到宿主？](#detail-section-11)
  - [Q02 · 权限等待的实际保护在哪？](#detail-section-12)
  - [Q03 · 取消和无进展时是否保证外部工作结束？](#detail-section-13)
  - [Q04 · 如何评估省不省人工？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：开发者在 DSH 查看已有 ACP 代理对无敏文本的只读审阅。

直接在原客户端操作并手工汇总回复。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | ACP 接线 | 处理外部代理 | 依宿主与选定执行环境 | 
 | 审批 | 支持等待和超时 | 运行时确认 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | DSH、LLM 适配接口、兼容 ACP 代理 | 启动 | 将结果融入会话 | 原客户端继续 | 
 | 受控工作区、手工权限 | 评估 | 限制副作用 | 保持观察 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 准备 | 锁定已批准外部代理 | 记录同任务原路径 | 
 | 观察 | 看回合、提示和权限 | 确认消息实际归属 | 
 | 停止 | 核对界面及外部状态 | 不以 idle 为保证 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 宿主与外部进程 | 确认依赖和可见性 | 耗时未知 | 
 | 持续 | 代理与模型资源 | 审核授权和超时 | 费用未知 | 
 | 退出 | 外部客户端 | 核对进程及已落盘结果 | 需独立恢复 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 统一视图 | 适配及会话记录 | 真实可见与时延 | 
 | 回合清理 | 超时完成本地段 | 实际外部停止 |

> **思考**：主界面的回合结束不能作为外部进程停止证明。权限等待可按配置自动选择，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：复用宿主消息日志让外部代理结果可从同一会话观察，见 [Q01](#research-q01)。

分开选择、执行、回合归属与退出证明。

<a id="detail-section-5"></a>

### 1.4 主要限制

主界面的回合结束不能作为外部进程停止证明。权限等待可按配置自动选择，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

先观察已批准外部代理及人工授权。[Q04](#research-q04) 不能确认 UID、权限或子进程时从原客户端核对。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认外部模型适配与回合处理，实际代理和兼容未执行。

- 已检查：作者 README、包清单、源码路径 package.json、src/bridge/agent-bridge.ts、src/bridge/expired-ask.ts、src/bridge/manager.ts、src/bridge/turn-watchdog-service.ts、src/impl/permission.ts、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定宿主与 ACP 生命周期，限制到普通审阅和防御控制。
- 下一步：仅在授权无敏样例衡量完整性与停止。

**分析版本**

- **仓库**：[GDWhisper/dsh-ntr](https://github.com/GDWhisper/dsh-ntr)
- **版本号**：0.5.6（[固定提交 9a1b433](https://github.com/GDWhisper/dsh-ntr/tree/9a1b433bb200b4688099d3b5c4450cefae026ffd)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

比较统一视图与原客户端对审批和停止的可见性，见 [Q04](#research-q04)。

仅在授权无敏样例衡量完整性与停止。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 49 | 10700 | — | — | 274477 |
| .mjs | source | 4 | 1528 | 832 | 596 | — |
| .ts | source | 137 | 44685 | 26334 | 16083 | — |
| .tsx | source | 37 | 14860 | 10248 | 4041 | — |
| .ts | test | 149 | 52857 | 41596 | 7584 | — |
| .tsx | test | 16 | 4658 | 3880 | 347 | — |
| .mjs | test | 4 | 2432 | 1573 | 790 | — |

</details>

**活跃度**

[![Issue 未关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/GDWhisper/dsh-ntr/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 18](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=18&color=737b86&logo=github)](https://github.com/GDWhisper/dsh-ntr/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 14](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=14&color=737b86&logo=github)](https://github.com/GDWhisper/dsh-ntr/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：怎样统一查看外部代理，同时确认权限和实际停止状态？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 何时值得把外部代理结果接到宿主？

**研究主题**：场景与需求、贡献与相对优势、依赖、兼容与流程

#### 完整回答

与在原客户端复制文本相比，DSH 可以统一显示得到的段。主入口建立 BridgeManager，再在 LLM 服务就绪时登记 ACP 适配器。默认不把模型目录都暴露出来，显式开启的型号才发布。应在允许的代理与工作区内核对。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:74-88](https://github.com/GDWhisper/dsh-ntr/blob/9a1b433bb200b4688099d3b5c4450cefae026ffd/package.json#L74-L88)

宿主补丁及客户端。

<details>
<summary>查看原文（15行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": [
        "./cordis.patch.yml",
        "./presets/acp/acp.patch.yml"
      ]
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-connection",
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-client-ui-layout",
        "@deepseek-ai/dsh-client-ui-primitives",
        "@deepseek-ai/dsh-client-ui-settings",
```

</details>

**依据 2 · 源码核查**：[src/index.ts:96-116](https://github.com/GDWhisper/dsh-ntr/blob/9a1b433bb200b4688099d3b5c4450cefae026ffd/src/index.ts#L96-L116)

BridgeManager 创建。

<details>
<summary>查看原文（21行）</summary>

```text
export function apply(ctx: Context, config?: unknown): void {
  const resolved = validateConfig(config)
  const hub = new EventHub()
  const manager = new BridgeManager(
    resolved.agents,
    hub,
    resolved.transcriptMaxEntries ?? 600,
    undefined,
    undefined,
    resolved.probeModelsOnBoot ?? true,
    {
      startupTimeoutMs: resolved.startupTimeoutMs,
      permissionTimeoutMs: resolved.permissionTimeoutMs,
      ...(resolved.elicitationTimeoutMs === undefined ? {} : { elicitationTimeoutMs: resolved.elicitationTimeoutMs }),
      permissionTimeoutMode: resolved.permissionTimeoutMode,
      cancelFallbackMs: resolved.cancelFallbackMs,
      staleCancelRetryDelayMs: resolved.staleCancelRetryDelayMs,
      staleCancelMaxRetries: resolved.staleCancelMaxRetries,
      turnStallMs: resolved.turnStallMs,
      turnStallToolMs: resolved.turnStallToolMs,
      turnStallTickMs: resolved.turnStallTickMs,
```

</details>

**依据 3 · 源码核查**：[src/index.ts:672-709](https://github.com/GDWhisper/dsh-ntr/blob/9a1b433bb200b4688099d3b5c4450cefae026ffd/src/index.ts#L672-L709)

真实适配、发布与卸载。

<details>
<summary>查看原文（38行）</summary>

```text
  const registerLlm = (llmHandle: LlmService): void => {
    ctx.effect(
      () => {
        // The route exists so the host's driver can reach this adapter at all:
        // `adapter.stream()` is the ONLY path by which anything lands in DSH's
        // session log, and the log is what the native chat plane renders from
        // (see docs/acp-convergence.md §1.2-1.3). By default `listModels('acp')`
        // advertises nothing; agents that explicitly opt into `nativeVisible`
        // publish their `exposedModels`-filtered variants (advisory only).
        const handle = llmHandle.registerAdapter(['acp'], adapter)
        const emit = (ctx as unknown as { emit?: unknown }).emit
        const unsubscribe = typeof emit === 'function'
          ? hub.subscribe(event => {
            if (
              event.type === 'agent/exposure'
              || event.type === 'catalog/updated'
              || (event.type === 'agent/status' && event.state === 'stopped')
            ) {
              ;(emit as (this: Context, name: string, provider: string) => void).call(ctx, 'llm/models-updated', 'acp')
            }
          })
          : undefined
        return () => {
          unsubscribe?.()
          if (typeof handle === 'function') handle()
        }
      },
      'dsh-ntr: acp llm adapter',
    )
  }

  const llmService = (typeof ctx.get === 'function' ? ctx.get('llm') : (ctx as unknown as { llm?: LlmService }).llm) as LlmService | undefined
  if (llmService && typeof llmService.registerAdapter === 'function') {
    registerLlm(llmService)
  } else if (typeof ctx.inject === 'function') {
    ctx.inject(['llm'], (innerCtx: Context) => {
      const innerLlm = (typeof innerCtx.get === 'function' ? innerCtx.get('llm') : (innerCtx as unknown as { llm?: LlmService }).llm) as LlmService | undefined
      if (innerLlm && typeof innerLlm.registerAdapter === 'function') {
```

</details>

#### 缺口

- 外部实现兼容未验
  **影响**：不能当通用替代
  **进一步探讨**：与已批准代理原客户端对照

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 权限等待的实际保护在哪？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

超时处理使用发出请求时的策略快照。自动模式可根据代理选项代选；选择策略受会话政策影响，不能泛称所有情况下统一优先长期批准。没有可用选项或自动模式未启用时，该分支应取消。保持人工确认并按实际 profile 核对外部代理自己的权限。

#### 证据与依据

**依据 1 · 源码核查**：[src/bridge/expired-ask.ts:31-53](https://github.com/GDWhisper/dsh-ntr/blob/9a1b433bb200b4688099d3b5c4450cefae026ffd/src/bridge/expired-ask.ts#L31-L53)

策略快照及赋值。

<details>
<summary>查看原文（23行）</summary>

```text
 *
 * The policy values (`timeoutMode` / `questionTimeoutMode`) arrive as the
 * snapshot the ask was CREATED with: a hot settings write must never change
 * what a card already promises.
 */
export function announceExpiredAsk(
  host: ExpiredAskHost,
  session: LiveSession,
  mode: PermissionTimeoutMode,
  toolCall: unknown,
  options: readonly PermissionOption[],
  timeoutMs: number,
  askKind: PermissionAskKind,
  questionTimeoutMode: QuestionTimeoutMode,
): PermissionOutcome {
  const views = options.map(option => ({ optionId: option.optionId, name: option.name, kind: option.kind }))
  const question = askKind === 'question'
  const picked = question
    ? (questionTimeoutMode === 'first' ? pickQuestionDefault(views) : undefined)
    : (mode === 'auto' ? pickAutoOption(views, session.permissionPolicy?.preferOnce === true) : undefined)
  const outcome: PermissionOutcome = picked === undefined
    ? { outcome: 'cancelled' }
    : { outcome: 'selected', optionId: picked.optionId }
```

</details>

**依据 2 · 源码核查**：[src/impl/permission.ts:49-57](https://github.com/GDWhisper/dsh-ntr/blob/9a1b433bb200b4688099d3b5c4450cefae026ffd/src/impl/permission.ts#L49-L57)

是否偏向单次由会话条件决定。

```text
export function pickAutoOption(options: readonly PermissionOptionView[], preferOnce = false): PermissionOptionView | undefined {
  const usable = (option: PermissionOptionView): PermissionOptionView | undefined =>
    option.optionId === '' ? undefined : option
  for (const kind of (preferOnce ? DELEGATE_AUTO_KIND_PRIORITY : AUTO_OPTION_KIND_PRIORITY)) {
    const hit = options.find(option => option.kind === kind)
    const picked = hit === undefined ? undefined : usable(hit)
    if (picked !== undefined) return picked
  }
  return options.length === 0 ? undefined : usable(options[0] as PermissionOptionView)
```

#### 缺口

- 宿主授权与外部执行未验证
  **影响**：不宜依赖自动授权
  **进一步探讨**：在无敏受控场景复核真实等待和拒绝

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 取消和无进展时是否保证外部工作结束？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

取消通知尽力发送，未确认会完成主会话内的权限和超时清理。新增拆出 watchdog 跳过等待人答或宿主段，只有满足运行静默判据才结束 DSH 段；保护代际避免杀错状态，外部进程可能保留，原提示也可能晚归。必须看外部进程和实际动作。

#### 证据与依据

**依据 1 · 源码核查**：[src/bridge/agent-bridge.ts:1303-1344](https://github.com/GDWhisper/dsh-ntr/blob/9a1b433bb200b4688099d3b5c4450cefae026ffd/src/bridge/agent-bridge.ts#L1303-L1344)

取消职责与代际兜底。

<details>
<summary>查看原文（42行）</summary>

```text
  async cancel(session: LiveSession): Promise<void> {
    if (this.conn === undefined) return
    this.touch()
    // Name the generation this cancel belongs to, so `runPrompt` can tell a
    // real cancel apart from a stale one and the fallback timer can tell its
    // own turn apart from a later one.
    session.cancelRequestedAtTurn = session.turnSeq
    await this.conn.agent.notify(methods.agent.session.cancel, { sessionId: session.acpSessionId }).catch(() => { /* best effort */ })
    // The ACP spec's counterpart to the notification we just sent: a client that
    // cancels MUST answer every pending `session/request_permission` with
    // `cancelled`. Leaving them open would hold the agent's tool call blocked on
    // an answer that can no longer arrive — the turn is over, the human's
    // decision is "stop". OmniTerm does the same from `AcpClient::cancel`
    // (`PermissionManager::cancel_all`).
    this.settlePermissions(session)
    this.armCancelFallback(session)
  }

  /**
   * An agent that ignores the `session/cancel` notification must not wedge the
   * session in `running` forever (every later prompt would fail with
   * `turn_in_flight`), nor leave the adapter turn's settle gate hanging (every
   * later prompt would fail with `unsettled`). Force-finalize the turn after
   * the grace period; the real `session/prompt` response may still arrive
   * later and is folded in by the manager as usual.
   *
   * The timer is generation-guarded: it belongs to the turn `cancel` was
   * called for. If that turn already ended and a LATER turn is on air (the
   * agent settled late, the user moved on), firing would murder the innocent
   * successor — so a moved-on {@link LiveSession.turnSeq} disarms it.
   */
  private armCancelFallback(session: LiveSession): void {
    if (this.cancelFallbackMs <= 0) return
    const turnGen = session.turnSeq
    const timer = setTimeout(() => {
      this.finalizeTurn(
        session,
        turnGen,
        `agent "${this.def.id}" did not respond to the cancel request within ${String(Math.round(this.cancelFallbackMs / 1000))}s; the turn was force-finalized`,
      )
    }, this.cancelFallbackMs)
    timer.unref?.()
```

</details>

**依据 2 · 源码核查**：[src/bridge/turn-watchdog-service.ts:121-162](https://github.com/GDWhisper/dsh-ntr/blob/9a1b433bb200b4688099d3b5c4450cefae026ffd/src/bridge/turn-watchdog-service.ts#L121-L162)

实际循环、排除和本地强制收尾。

<details>
<summary>查看原文（42行）</summary>

```text
  private reapStalledTurns(): void {
    const now = Date.now()
    let anyRunning = false
    for (const bridge of this.host.bridges()) {
      for (const session of bridge.sessionList) {
        if (session.running) anyRunning = true
        if (!session.running || lifecycleOf(session) !== 'live') continue
        // A question is on the table: the agent is waiting on a human, not
        // stuck, and that wait is the permission deadline's / elicitation's business.
        if (bridge.permissions.hasPendingFor(session.sessionId) || bridge.elicitations.hasPendingFor(session.sessionId)) continue
        // The controller this turn is streaming through. A chat turn is indexed
        // by chat id (its continuation steps look it up that way) AND attached
        // to the session; an EPHEMERAL turn has no chat id and therefore only
        // the attachment — treating it as an `/acp` turn would finalize the
        // session state without closing the driver's segment queue.
        const indexed = session.dshSessionId === undefined ? undefined : this.turnStreams.get(session.dshSessionId)
        // An index hit only speaks for THIS session: a concurrent first turn
        // can have mapped another LiveSession under the same chat id.
        const attached = session.turnController
          ?? (indexed !== undefined && indexed.session === session ? indexed : undefined)
        // A controller from an EARLIER turn is stale the moment any newer turn
        // (e.g. an `/acp` prompt on the same chat) advances `turnSeq`: its
        // segment is already closed, `onAir` would read false, and the
        // watchdog would skip this turn forever. Treat it as absent.
        const live = attached !== undefined && !attached.stale ? attached : undefined
        // An `/acp`-RPC turn has no driver stream, so "on air" reads as true.
        const onAir = live === undefined ? true : live.hasOpenSegment
        if (!onAir) continue
        const tuning = this.host.currentTuning()
        const toolWindow = tuning.turnStallToolMs > 0 ? tuning.turnStallToolMs : tuning.turnStallMs
        const threshold = session.activeToolCalls.size > 0 ? toolWindow : tuning.turnStallMs
        if (now - session.lastAgentActivityAt < threshold) continue
        void bridge.cancel(session)
        session.orphanPromptTurnSeq = session.turnSeq
        const turnGen = session.turnSeq
        const message = `acp: agent "${session.agentId}" sent no activity for ${String(Math.round(threshold / 1000))}s; the stalled turn was force-finalized`
        // A provisional first turn that showed nothing is about to be rolled
        // back by `settle` (lock released, session closed), so the notice must
        // not promise a resume that will not happen.
        const willRollback = live !== undefined && live.session.provisionalLock === true && !live.sawVisibleBlock
        if (live !== undefined) live.settle({ kind: 'error', message, code: 'INACTIVITY_TIMEOUT' })
        else bridge.finalizeTurn(session, turnGen, message)
```

</details>

**依据 3 · 源码核查**：[src/bridge/manager.ts:260-277](https://github.com/GDWhisper/dsh-ntr/blob/9a1b433bb200b4688099d3b5c4450cefae026ffd/src/bridge/manager.ts#L260-L277)

watchdog 真实接线。

<details>
<summary>查看原文（18行）</summary>

```text
    // The turn watchdog / turn-stream index cluster (see `TurnWatchdogService`)
    // owns the controller index and the stall scan timer. Every capability
    // arrives as a closure, so the service never imports this module; the
    // index Map stays reachable through the manager's `turnStreams` getter
    // for test introspection.
    this.watchdog = new TurnWatchdogService({
      hub: this.hub,
      bridges: () => this.bridges.values(),
      currentTuning: () => this.tuning,
      persistAgents: () => this.persistence.persistAgents(),
    })
    // The bridge registry / lifecycle cluster (see `BridgeRegistryService`)
    // owns the process table, the stop gate and the status aggregate. Every
    // capability arrives as a closure or an already-built sibling service, so
    // it never imports this module; the maps it owns stay reachable through
    // the manager's `bridges` / `bridgeScopes` getters for test introspection.
    this.bridgeRegistry = new BridgeRegistryService({
      hub: this.hub,
```

</details>

#### 缺口

- 晚回与外部停止未经验证
  **影响**：回合结束不能作安全证明
  **进一步探讨**：比较真实受控的停止结果

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何评估省不省人工？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

用非敏文本比较原客户端和宿主统一消息在可用性、待审批提示、拒绝和结束后的实际状态。记录首次安装、双边维护及失败恢复开销。依赖或退出不清继续原客户端。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:96-116](https://github.com/GDWhisper/dsh-ntr/blob/9a1b433bb200b4688099d3b5c4450cefae026ffd/src/index.ts#L96-L116)

接入参数。

<details>
<summary>查看原文（21行）</summary>

```text
export function apply(ctx: Context, config?: unknown): void {
  const resolved = validateConfig(config)
  const hub = new EventHub()
  const manager = new BridgeManager(
    resolved.agents,
    hub,
    resolved.transcriptMaxEntries ?? 600,
    undefined,
    undefined,
    resolved.probeModelsOnBoot ?? true,
    {
      startupTimeoutMs: resolved.startupTimeoutMs,
      permissionTimeoutMs: resolved.permissionTimeoutMs,
      ...(resolved.elicitationTimeoutMs === undefined ? {} : { elicitationTimeoutMs: resolved.elicitationTimeoutMs }),
      permissionTimeoutMode: resolved.permissionTimeoutMode,
      cancelFallbackMs: resolved.cancelFallbackMs,
      staleCancelRetryDelayMs: resolved.staleCancelRetryDelayMs,
      staleCancelMaxRetries: resolved.staleCancelMaxRetries,
      turnStallMs: resolved.turnStallMs,
      turnStallToolMs: resolved.turnStallToolMs,
      turnStallTickMs: resolved.turnStallTickMs,
```

</details>

**依据 2 · 源码核查**：[src/index.ts:672-699](https://github.com/GDWhisper/dsh-ntr/blob/9a1b433bb200b4688099d3b5c4450cefae026ffd/src/index.ts#L672-L699)

适配释放。

<details>
<summary>查看原文（28行）</summary>

```text
  const registerLlm = (llmHandle: LlmService): void => {
    ctx.effect(
      () => {
        // The route exists so the host's driver can reach this adapter at all:
        // `adapter.stream()` is the ONLY path by which anything lands in DSH's
        // session log, and the log is what the native chat plane renders from
        // (see docs/acp-convergence.md §1.2-1.3). By default `listModels('acp')`
        // advertises nothing; agents that explicitly opt into `nativeVisible`
        // publish their `exposedModels`-filtered variants (advisory only).
        const handle = llmHandle.registerAdapter(['acp'], adapter)
        const emit = (ctx as unknown as { emit?: unknown }).emit
        const unsubscribe = typeof emit === 'function'
          ? hub.subscribe(event => {
            if (
              event.type === 'agent/exposure'
              || event.type === 'catalog/updated'
              || (event.type === 'agent/status' && event.state === 'stopped')
            ) {
              ;(emit as (this: Context, name: string, provider: string) => void).call(ctx, 'llm/models-updated', 'acp')
            }
          })
          : undefined
        return () => {
          unsubscribe?.()
          if (typeof handle === 'function') handle()
        }
      },
      'dsh-ntr: acp llm adapter',
```

</details>

**依据 3 · 源码核查**：[src/bridge/agent-bridge.ts:1303-1344](https://github.com/GDWhisper/dsh-ntr/blob/9a1b433bb200b4688099d3b5c4450cefae026ffd/src/bridge/agent-bridge.ts#L1303-L1344)

测试观察点。

<details>
<summary>查看原文（42行）</summary>

```text
  async cancel(session: LiveSession): Promise<void> {
    if (this.conn === undefined) return
    this.touch()
    // Name the generation this cancel belongs to, so `runPrompt` can tell a
    // real cancel apart from a stale one and the fallback timer can tell its
    // own turn apart from a later one.
    session.cancelRequestedAtTurn = session.turnSeq
    await this.conn.agent.notify(methods.agent.session.cancel, { sessionId: session.acpSessionId }).catch(() => { /* best effort */ })
    // The ACP spec's counterpart to the notification we just sent: a client that
    // cancels MUST answer every pending `session/request_permission` with
    // `cancelled`. Leaving them open would hold the agent's tool call blocked on
    // an answer that can no longer arrive — the turn is over, the human's
    // decision is "stop". OmniTerm does the same from `AcpClient::cancel`
    // (`PermissionManager::cancel_all`).
    this.settlePermissions(session)
    this.armCancelFallback(session)
  }

  /**
   * An agent that ignores the `session/cancel` notification must not wedge the
   * session in `running` forever (every later prompt would fail with
   * `turn_in_flight`), nor leave the adapter turn's settle gate hanging (every
   * later prompt would fail with `unsettled`). Force-finalize the turn after
   * the grace period; the real `session/prompt` response may still arrive
   * later and is folded in by the manager as usual.
   *
   * The timer is generation-guarded: it belongs to the turn `cancel` was
   * called for. If that turn already ended and a LATER turn is on air (the
   * agent settled late, the user moved on), firing would murder the innocent
   * successor — so a moved-on {@link LiveSession.turnSeq} disarms it.
   */
  private armCancelFallback(session: LiveSession): void {
    if (this.cancelFallbackMs <= 0) return
    const turnGen = session.turnSeq
    const timer = setTimeout(() => {
      this.finalizeTurn(
        session,
        turnGen,
        `agent "${this.def.id}" did not respond to the cancel request within ${String(Math.round(this.cancelFallbackMs / 1000))}s; the turn was force-finalized`,
      )
    }, this.cancelFallbackMs)
    timer.unref?.()
```

</details>

#### 缺口

- 实际维护成本未知
  **影响**：保持观察
  **进一步探讨**：对照首个普通任务、取消及还原

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
