# DSH Sentinel

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[05c28d8](https://github.com/fuhefei/dsh-sentinel/tree/05c28d8761fa9cfdfa61194ed86b5004fb2f9806)

<!-- BEGIN META -->
[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/fuhefei/dsh-sentinel) [![npm 30d 2,828](https://img.shields.io/static/v1?label=npm+30d&message=2%2C828&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-sentinel) [![最新发布 2026-11-13](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-13&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-sentinel)
<!-- END META -->

> **功能**：在后台保存条件订阅，把观察到的状态变化积攒后投递给 DSH 会话。

> **亮点**：接受真实宿主完成事件并按会话投递一条可识别通知，减少反复检查，见 [Q01](#research-q01)、[Q02](#research-q02)。

> **主要限制**：投递可能重复，后台会话可恢复，部分探针执行不由只读说明隔离，外部通知另有数据路径，见 [Q02](#research-q02)、[Q03](#research-q03)。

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
  - [Q01 · 哪些内部通知可减少手工刷新？](#detail-section-11)
  - [Q02 · 为什么一条通知可能被重投？](#detail-section-12)
  - [Q03 · 什么才算防御边界和外部传输？](#detail-section-13)
  - [Q04 · 何时可减少轮询且仍能撤回？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：一个获授权的内部任务完成后，操作者希望另外一个测试会话能看到过去一轮的结果状态。

从现有任务日志手工刷新，或专人查看状态再发一条消息。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 内部完成通知 | 捕获指定会话的结束状态 | 须确认宿主及工作区权限 | 
 | 投递 | 等待空闲和重投 | 可能重复，不能视为恰好一次 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | DSH agents、默认模型与 tools | 宿主 | 注册和接收事件 | 主链不可用 | 
 | 持久宿主和本地订阅日志 | 投递 | 在重启后读回 | 可能等待常驻进程 | 
 | 独立受控会话 | 验证 | 避免影响已有任务 | 回原日志查看 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 准备 | 准备两个无敏测试会话 | 确认只读评估和外部通知关闭 | 
 | 观察 | 比较宿主结束和接收记录 | 看见状态及归属 | 
 | 结束 | 取消订阅并核对重启 | 旧状态和积压均需查询 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 常驻宿主与模型 | 配置通知和范围 | 宿主适配未知 | 
 | 持续 | 后台状态和会话请求 | 核对重复、误发和数据 | 额外模型使用未量化 | 
 | 退出 | 订阅取消和宿主状态 | 核对排队、日志、已收回执 | 在途和留存需另核 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 完成通知 | 按宿主事件折叠和投递 | 效果、延时 | 
 | 故障恢复 | 保留未交付的记录 | 可能重复 | 
 | 数据防御 | 主会话挂载、外部通知默认未配 | 运行隔离与鉴权 |

> **思考**：投递可能重复，后台会话可恢复，部分探针执行不由只读说明隔离，外部通知另有数据路径，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：接受真实宿主完成事件并按会话投递一条可识别通知，减少反复检查，见 [Q01](#research-q01)、[Q02](#research-q02)。

订阅持久化、实际投递和外部通知不是同一提交。对每个边界单独验收。

<a id="detail-section-5"></a>

### 1.4 主要限制

投递可能重复，后台会话可恢复，部分探针执行不由只读说明隔离，外部通知另有数据路径，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

保持观察，优先衡量内部会话完成通知。[Q04](#research-q04) 实际权限、唤醒或订阅取消不清时继续人工看日志。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码已核查事件、队列和防御边界；未运行任何订阅、探针、外部调用和会话激活。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/index.ts、src/sensors.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只读固定宿主事件、防御和停止；限定内部会话的完成通知。
- 下一步：日后在获授权独立 profile 用模拟完成事件核对一次通知、重启和停用。

**分析版本**

- **仓库**：[fuhefei/dsh-sentinel](https://github.com/fuhefei/dsh-sentinel)
- **版本号**：0.16.0（[固定提交 05c28d8](https://github.com/fuhefei/dsh-sentinel/tree/05c28d8761fa9cfdfa61194ed86b5004fb2f9806)）
- **版本日期**：2026-11-16（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

先对照人工检查与持久事件通知在重复、漏报和停用状态上的差异，见 [Q04](#research-q04)。

日后在获授权独立 profile 用模拟完成事件核对一次通知、重启和停用。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 5 | 539 | — | — | 11892 |
| .js | source | 3 | 5857 | 5067 | 884 | — |
| .tsx | source | 1 | 668 | 562 | 67 | — |
| .ts | source | 12 | 3575 | 2852 | 549 | — |
| .ts | test | 10 | 3863 | 3436 | 133 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/fuhefei/dsh-sentinel/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：内部维护者能否只观察自己的测试会话，并能核对消息重投、外部传输和停用？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 哪些内部通知可减少手工刷新？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

维护者可观察授权的测试会话何时真正结束，然后只核对记录的状态。宿主根代理才注册订阅工具，运行监听 turn/end 并筛选有效状态、目标和冷却，再送到同一持久化工作流。比人工刷新多了原始宿主事件直接触发；真实漏报和延迟未测。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:1013-1041](https://github.com/fuhefei/dsh-sentinel/blob/05c28d8761fa9cfdfa61194ed86b5004fb2f9806/src/index.ts#L1013-L1041)

结束事件条件和持久化调用。

<details>
<summary>查看原文（29行）</summary>

```text
  handleSessionEvent(sessionId: string, event: unknown): void {
    if (this.disposed || !isRecord(event) || event['type'] !== 'turn/end') return
    if (!this.sessionEventsReady) {
      // Boot window: watches may still be loading. Keep the newest events
      // bounded; `start()` replays them once the fold is in memory.
      if (this.pendingSessionEvents.length >= MAX_PENDING_SESSION_EVENTS) this.pendingSessionEvents.shift()
      this.pendingSessionEvents.push({ sessionId, event })
      return
    }
    const data = event['data']
    if (!isRecord(data)) return
    const reason = data['reason']
    if (!isRecord(reason) || typeof reason['kind'] !== 'string' || reason['kind'] === '') {
      this.warn(`ignoring malformed turn/end event for session "${sessionId}"`)
      return
    }
    const reasonKind = reason['kind']
    const turn = typeof data['turn'] === 'number' && Number.isInteger(data['turn']) && data['turn'] >= 0 ? data['turn'] : 0
    const reasonJson = JSON.stringify(reason)
    for (const watch of [...this.watches.values()]) {
      for (const sub of [...watch.folded.active.values()]) {
        if (sub.spec.kind !== 'session' || sub.spec.target !== sessionId) continue
        if (sub.spec.pattern !== undefined && !new RegExp(sub.spec.pattern, 'm').test(reasonKind)) continue
        if (sub.lastFiredAt !== undefined
          && Date.now() - Date.parse(sub.lastFiredAt) < sub.cooldownSeconds * 1000) continue
        // Track the durable commit so a one-shot headless process that exits
        // right after its own turn/end cannot lose the fired row mid-write.
        this.trackRound(this.fireSessionEvent(watch, sub, sessionId, turn, reasonKind, reasonJson))
      }
```

</details>

**依据 2 · 源码核查**：[src/index.ts:1782-1815](https://github.com/fuhefei/dsh-sentinel/blob/05c28d8761fa9cfdfa61194ed86b5004fb2f9806/src/index.ts#L1782-L1815)

根代理注册和事件接线。

<details>
<summary>查看原文（34行）</summary>

```text
    const stopCreated = ctx.on('agent/created', (...args: never[]) => {
      try {
        const created = args[0] as unknown as { agent?: AgentLike } | undefined
        const agent = created?.agent
        if (stopping || agent === undefined || agent === null || attached.has(agent) || !isRootAgent(ctx, agent)) return
        attached.add(agent)
        const watch = runtime.watchOf(agent.id)
        agent.ctx.effect(() => {
          const disposers = registerSentinelTools(runtime, agent.ctx, agent)
          const stopStatus = agent.ctx.on('agent/status', (...statusArgs: never[]) => {
            const { status } = (statusArgs[0] as unknown as { status: string })
            if (status === 'idle') runtime.flushWakeups(watch)
          })
          return () => {
            stopStatus()
            for (const dispose of disposers) dispose()
          }
        }, `${PLUGIN_ID}.channel()`)
      } catch (error) {
        // Serial `agent/created` dispatch aborts the host's session creation
        // when a listener throws — never let host-API drift do that.
        warnOnce(ctx, `agent/created handling failed (${describe(error)}); leaving the created agent unattached`)
      }
    })

    // Root-scope `session/event` feed: the host dispatches every published
    // session's durable events here; session watches only need `turn/end`.
    const stopSessionEvents = ctx.on('session/event', (...args: never[]) => {
      const session = args[0] as unknown as { id?: unknown } | undefined
      if (stopping || typeof session?.id !== 'string') return
      runtime.handleSessionEvent(session.id, args[1])
    })

    runtime.start()
```

</details>

#### 缺口

- 实际工作流通知收益未知
  **影响**：数量和质量都需核对
  **进一步探讨**：比较测试上游的完成和接收时间

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 为什么一条通知可能被重投？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

可投递的主机节点需持有职责租约；随后恢复目的会话并等代理空闲，一次取出队列合为消息提交。提交失败放回队列，提交成功才保存已投递标记。其写入失败时重启可能再送一次，默认支持至少一次意图，不是恰好一次。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:537-553](https://github.com/fuhefei/dsh-sentinel/blob/05c28d8761fa9cfdfa61194ed86b5004fb2f9806/src/index.ts#L537-L553)

启动从旁路日志恢复和重排。

<details>
<summary>查看原文（17行）</summary>

```text
  /** Boot: fold the sidecar log and arm every session that still has active watches. */
  private async loadPersisted(): Promise<void> {
    let grouped: Map<string, FoldableRow[]>
    try {
      grouped = await this.store.load()
    } catch (error: unknown) {
      this.warn(`sidecar log load failed: ${describe(error)}`)
      return
    }
    if (this.disposed) return
    let totalRows = 0
    for (const [sessionId, rows] of grouped) {
      totalRows += rows.length
      const watch = this.watchOf(sessionId)
      watch.rows = rows
      this.refold(watch)
      this.requeueUndelivered(watch)
```

</details>

**依据 2 · 源码核查**：[src/index.ts:1225-1256](https://github.com/fuhefei/dsh-sentinel/blob/05c28d8761fa9cfdfa61194ed86b5004fb2f9806/src/index.ts#L1225-L1256)

恢复、批投递及水位。

<details>
<summary>查看原文（32行）</summary>

```text
  private async deliver(watch: SessionWatch): Promise<void> {
    if (!this.duty || watch.pendingWakeups.length === 0) return
    let agent: AgentLike
    try {
      agent = await this.ensureAgent(watch.sessionId)
    } catch (error: unknown) {
      this.warn(`could not resume session "${watch.sessionId}" for wakeup (will retry): ${describe(error)}`)
      return
    }
    if (agent.status !== 'idle' || watch.pendingWakeups.length === 0) return
    const batch = watch.pendingWakeups.splice(0, watch.pendingWakeups.length)
    // One message is the delivery unit, so its source names the whole batch:
    // Set insertion order preserves first-occurrence (queue) order, and a watch
    // that fired twice into the same batch appears once.
    const watchIds: readonly string[] = [...new Set(batch.map(entry => entry.watchId))]
    try {
      agent.followup(createUserMessage({
        content: [{ type: 'text', text: batch.map(entry => entry.text).join('\n\n---\n\n') }],
        source: { kind: 'sentinel', watchIds },
      }))
    } catch (error: unknown) {
      this.warn(`wakeup delivery failed for session "${watch.sessionId}": ${describe(error)}`)
      watch.pendingWakeups.unshift(...batch)
      return
    }
    // Delivery watermark (at-least-once): if this write fails, the next boot
    // requeues the same batch once — a duplicate beats a lost wakeup.
    try {
      await this.commit(watch, { version: SENTINEL_CHANGE_VERSION, change: 'delivered', at: new Date().toISOString() })
    } catch (error: unknown) {
      this.warn(`delivered watermark write failed for "${watch.sessionId}": ${describe(error)}`)
    }
```

</details>

#### 缺口

- 重启与错误注入未运行
  **影响**：重复可能让下游错误重复处理
  **进一步探讨**：核对无害接收者能区分重复状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么才算防御边界和外部传输？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

主会话挂载与超时限制不能推出所有传感器只读，实际命令探针走进程执行路径。受控评估只研究内部会话事件。外部回调地址未设置时不会发送，启用后可送会话、订阅目标与事件摘要并记录失败。真实鉴权、部署隔离、接收方留存都需独立确认。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:137-146](https://github.com/fuhefei/dsh-sentinel/blob/05c28d8761fa9cfdfa61194ed86b5004fb2f9806/src/index.ts#L137-L146)

固定默认配置无外部通知地址。

<details>
<summary>查看原文（10行）</summary>

```text
export const DEFAULT_CONFIG: Config = {
  locale: 'en',
  heartbeatMs: 5000,
  probeConcurrency: 8,
  maxSubscriptionsPerSession: MAX_SUBSCRIPTIONS_PER_AGENT,
  maxPendingWakeups: 8,
  defaultIntervalSeconds: DEFAULT_INTERVAL_SECONDS,
  defaultCooldownSeconds: DEFAULT_COOLDOWN_SECONDS,
  dutyLeaseTtlMs: 30_000,
}
```

</details>

**依据 2 · 源码核查**：[src/index.ts:1106-1138](https://github.com/fuhefei/dsh-sentinel/blob/05c28d8761fa9cfdfa61194ed86b5004fb2f9806/src/index.ts#L1106-L1138)

可选外部传输和失败。

<details>
<summary>查看原文（33行）</summary>

```text
  private async notifyFire(watch: SessionWatch, sub: Subscription, fact: FireFact): Promise<void> {
    const url = this.config.notifyWebhookUrl
    if (url === undefined || url === '') return
    const controller = new AbortController()
    const timer = setTimeout(() => { controller.abort() }, 5000)
    try {
      const response = await fetch(url, {
        method: 'POST',
        headers: { 'content-type': 'application/json' },
        signal: controller.signal,
        body: JSON.stringify({
          plugin: PLUGIN_ID,
          event: 'fired',
          sessionId: watch.sessionId,
          id: sub.id,
          kind: sub.spec.kind,
          target: sub.spec.target,
          note: sub.note,
          fireNumber: fact.fireNumber,
          maxFires: sub.maxFires,
          summary: formatFireSummary(fact, this.config.locale ?? 'en'),
          trigger: fact.trigger,
          state: fact.state,
          after: fact.after,
          ...(sub.timeoutAt !== undefined ? { timeoutAt: sub.timeoutAt } : {}),
        }),
      })
      if (!response.ok) this.warn(`notify webhook returned HTTP ${String(response.status)}`)
    } catch (error: unknown) {
      this.warn(`notify webhook failed: ${describe(error)}`)
    } finally {
      clearTimeout(timer)
    }
```

</details>

**依据 3 · 源码核查**：[src/sensors.ts:70-82](https://github.com/fuhefei/dsh-sentinel/blob/05c28d8761fa9cfdfa61194ed86b5004fb2f9806/src/sensors.ts#L70-L82)

进程路径带时间和输出上限。

<details>
<summary>查看原文（13行）</summary>

```text
/** Run a read-only command line; snapshot = exit code + combined output tail. */
function probeCommand(target: string): Promise<ProbeResult> {
  return new Promise(resolve => {
    exec(target, { timeout: PROBE_TIMEOUT_MS, maxBuffer: 1024 * 1024 }, (error, stdout, stderr) => {
      const code = error === null ? 0 : (typeof error.code === 'number' ? error.code : 1)
      const text = `${stdout}${stderr === '' ? '' : `\n${stderr}`}`.trim()
      const tail = text.length > SNAPSHOT_TAIL_BYTES ? text.slice(-SNAPSHOT_TAIL_BYTES) : text
      resolve({
        snapshot: `exit=${String(code)}\n${tail}`,
        state: `exit ${String(code)}`,
      })
    })
  })
```

</details>

#### 缺口

- 实际宿主权限和模型路由未知
  **影响**：不适合直接导入真实任务或数据
  **进一步探讨**：只评估授权本地测试事件且检查外发设置

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时可减少轮询且仍能撤回？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

在受控 profile 比较一次普通完成与人工看日志的延迟，验证重复、过期、取消订阅和再次启动。取消针对当前订阅，卸载清理定时器及观察器并等待运行轮次；已交付通知或储存日志不保证随之删除。额外持续资源及模型开销未知，验证前保持观察。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:524-534](https://github.com/fuhefei/dsh-sentinel/blob/05c28d8761fa9cfdfa61194ed86b5004fb2f9806/src/index.ts#L524-L534)

资源与运行轮退出。

<details>
<summary>查看原文（11行）</summary>

```text
  async dispose(): Promise<void> {
    this.disposed = true
    if (this.timer !== undefined) clearInterval(this.timer)
    for (const watch of this.watches.values()) watch.closeSensors()
    await Promise.all(this.pendingRounds)
    await this.activeDrive
    if (this.duty) await unlink(this.dutyLeasePath).catch(() => {})
    this.watches.clear()
    for (const handle of this.handles.splice(0, this.handles.length)) {
      await Promise.resolve().then(() => handle.dispose()).catch(() => {})
    }
```

</details>

**依据 2 · 源码核查**：[src/index.ts:1511-1524](https://github.com/fuhefei/dsh-sentinel/blob/05c28d8761fa9cfdfa61194ed86b5004fb2f9806/src/index.ts#L1511-L1524)

取消当前订阅。

<details>
<summary>查看原文（14行）</summary>

```text
  disposers.push(toolCtx.tools.register(defineTool({
    name: 'sentinel_cancel',
    description: 'Cancel one sentinel watch by id.',
    parameters: {
      id: { type: 'string', required: true, description: 'The watch id (e.g. "watch-3").' },
    },
    output: {
      schema: CANCEL_OUTPUT_SCHEMA,
      render: (_args: unknown, value: { cancelled: boolean; id: string }) =>
        textBlock(translate(locale, value.cancelled ? 'cancelled' : 'notFound', { id: value.id })),
    },
    async execute(args: { id: string }) {
      return { cancelled: await runtime.cancel(agent.id, args.id, 'agent'), id: args.id }
    },
```

</details>

**依据 3 · 源码核查**：[src/index.ts:1815-1823](https://github.com/fuhefei/dsh-sentinel/blob/05c28d8761fa9cfdfa61194ed86b5004fb2f9806/src/index.ts#L1815-L1823)

插件清退。

```text
    runtime.start()

    return async () => {
      stopping = true
      if (typeof stopRoutes === 'function') stopRoutes()
      stopCreated()
      stopSessionEvents()
      await runtime.dispose()
    }
```

#### 缺口

- 真实停用和负担未知
  **影响**：只观察，不扩大范围
  **进一步探讨**：在隔离宿主记录实际退出和通知

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
