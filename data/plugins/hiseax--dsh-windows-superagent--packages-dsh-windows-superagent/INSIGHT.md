# DSH Windows SuperAgent

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[984773f](https://github.com/HiSeax/dsh-windows-superagent/tree/984773f1a7a031bb2fc733feba298b7661d3b63b/packages/dsh-windows-superagent)

<!-- BEGIN META -->
[![GitHub ★ 142](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=142&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/HiSeax/dsh-windows-superagent)
<!-- END META -->

> **功能**：把单个仓库的 GitHub 或可选聊天请求评估为工单，并在独立 DSH 会话中处理。

> **亮点**：[Q01](#research-q01) 将多个来源类型变为同一工单模型，[Q03](#research-q03) 为调度、会话和回复保留独立状态。

> **主要限制**：[Q02](#research-q02) 的评估许可和宿主实际权限不同，完整宿主访问限制了可采用的部署范围。[Q04](#research-q04) 的外部投递也须由第三方回查。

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
  - [Q01 · 渠道事件何时成为可评估请求？](#detail-section-11)
  - [Q02 · 评估结果何时转为工单并启动执行？](#detail-section-12)
  - [Q03 · 崩溃和重试时什么能恢复？](#detail-section-13)
  - [Q04 · 回复、面板及外部服务由谁承担结果？](#detail-section-14)
  - [Q05 · 怎样判断适用，如何证伪团队节省？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护单个仓库且经常处理明确低复杂度请求的团队，想把事件、工单、进度和回复放在可查路径里。

由维护者在原有 Issue、PR 或聊天中核对权限，手动建工单并跟进结果。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 监听和评估 | 将受管来源事件纳入单仓流程 | 需要匹配来源身份及范围 |
| 工单与会话调度 | 独立分派并记录进度 | 需受控宿主环境，工单策略不替代运行权限 |
| 回执跟踪 | 记录待发、失败、已送或不可达 | 外部系统去重和权限须独立核对 |
| 本机管理面板 | 查看工单与执行情况 | 需可信的管理端及认证边界 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 兼容 DSH、Node 及状态目录 | Host 所需 | 装载会话与执行环境 | 运行时待配置或失败 |
| 已验证来源身份和范围 | 使用渠道所需 | 判断请求是否可以处理 | 保持离线观察 |
| 模型及受控权限环境 | 执行和评估所需 | 准确分拣、受管执行 | 退回人工分派 |
| 受管回复渠道 | 对外回执所需 | 发送并核对消息 | 停用渠道，保留待核状态 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 建观察条件 | 管理者使用不含真实凭据的测试资料 | 检查身份、渠道和权限 |
| 对照请求 | 人工与系统判断同一合成事件 | 记录分类、工单与待发布效果 |
| 模拟中断 | 检查数据库、会话和效果恢复 | 无不明动作或权限失控 |
| 退出 | 暂停并回到人工分派 | 核对后台、会话、存留状态 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次使用 | 隔离宿主及测试状态目录 | 角色和权限核对，准备合成事件 | 费用和工时未知 |
| 持续使用 | 模型、轮询、会话持久工作区 | 观察误判和跟踪外部回执 | 单次任务遭遇的成本未知 |
| 失败恢复 | 保留任务目录、回执及数据库 | 核对重放和取消，重回人工处理 | 最长恢复付出未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 评估与工单 | 按来源和范围区分候选，评估核对规则 | 误判、真实覆盖及人工时间 |
| 恢复 | 持久效果、重新判断与会话交接去重 | 跨服务动作可否只执行一次 |
| 回复 | 待发和最终回执有明确状态 | 外部平台效果及重复频次 |

> **思考**：[Q02](#research-q02) 的评估许可和宿主实际权限不同，完整宿主访问限制了可采用的部署范围。[Q04](#research-q04) 的外部投递也须由第三方回查。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将多个来源类型变为同一工单模型，[Q03](#research-q03) 为调度、会话和回复保留独立状态。

将事件、票据、效果和宿主会话分配独立的持久状态；处理错误有可查看的门槛、进度及恢复条件。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的评估许可和宿主实际权限不同，完整宿主访问限制了可采用的部署范围。[Q04](#research-q04) 的外部投递也须由第三方回查。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 先在无生产权限的环境观察合成请求，不把后台 Session 作为安全边界。出现误启动、作用域不明或无法回查时退出并恢复人工协作。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持流程、身份和状态机制。未验证真实宿主、账号、外部投递、运行安全或节省。

- 已检查：作者 README、包清单、源码路径 packages/dsh-windows-superagent/README.md、packages/dsh-windows-superagent/cordis.patch.yml、packages/dsh-windows-superagent/package.json、packages/dsh-windows-superagent/src/app/board-server.ts、packages/dsh-windows-superagent/src/app/delivery.ts、packages/dsh-windows-superagent/src/app/effects.ts、packages/dsh-windows-superagent/src/app/outbox.ts、packages/dsh-windows-superagent/src/app/runtime.ts、packages/dsh-windows-superagent/src/app/sessions.ts、packages/dsh-windows-superagent/src/app/store.ts、packages/dsh-windows-superagent/src/app/tool-policy.ts、packages/dsh-windows-superagent/src/client/index.tsx、packages/dsh-windows-superagent/src/core/engine.ts、packages/dsh-windows-superagent/src/core/intake.ts、packages/dsh-windows-superagent/src/executor/dsh.ts、packages/dsh-windows-superagent/src/index.ts、packages/dsh-windows-superagent/src/policy.ts、packages/dsh-windows-superagent/src/sources/github.ts 及固定范围 inventory；组件：packages/dsh-windows-superagent。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定私有子包、单仓流程、身份、工单、宿主运行与输出控制。目标代码和外部服务未执行。
- 下一步：在无外部渠道的测试环境比较人工分派、观察、拒绝和恢复，核对各阶段错误与供应方成本。

**分析版本**

- **仓库**：[HiSeax/dsh-windows-superagent](https://github.com/HiSeax/dsh-windows-superagent)
- **版本号**：0.3.0（[固定提交 984773f](https://github.com/HiSeax/dsh-windows-superagent/tree/984773f1a7a031bb2fc733feba298b7661d3b63b)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出一项待验证假设。限定低复杂度需求和明确身份，再持久跟踪工单，可能减少人工反复查询与重复通知。

在无外部渠道的测试环境比较人工分派、观察、拒绝和恢复，核对各阶段错误与供应方成本。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 41 | 4547 | — | — | 63919 |
| .mjs | source | 2 | 558 | 435 | 101 | — |
| .ts | source | 120 | 17813 | 14049 | 3373 | — |
| .tsx | source | 21 | 3321 | 3090 | 138 | — |
| .ts | test | 70 | 15920 | 14516 | 961 | — |
| .tsx | test | 13 | 2160 | 1927 | 110 | — |
| .ts | example | 5 | 968 | 878 | 80 | — |
| .tsx | example | 1 | 79 | 72 | 3 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/HiSeax/dsh-windows-superagent/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/HiSeax/dsh-windows-superagent/issues?q=is%3Aissue+created%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/HiSeax/dsh-windows-superagent/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z)



统计日期：2026-12-09。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：一个单仓维护请求怎样从渠道到工单、宿主会话和回执，哪些边界决定是否适合团队采用？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 渠道事件何时成为可评估请求？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

对同一仓库常处理重复文案、小范围样式或既定维护事项的人，现有办法是手工追踪评论、确认提出者再建立任务。这个子包把已配置的来源送进统一的 Trigger 和 Ticket 体系。默认挂载的 GitHub 源需要完成设置并有可验的 GitHub 部署才开始轮询，额外聊天渠道默认关闭。接收处理先要求线程并按事件 ID 去重，再判断来源范围，未监听事件保留过滤结果。已订阅工单可按线程接到跟进输入，主会话及没有归属的事件另进入评估。权限列表按来源中的账号身份处理，各渠道同显示名不会变成同一主体。列名且明确点名的请求走显式分类，其余按观察设置进入推断候选或忽略。源码支持把来源、事件和工单关联起来，不证明实际轮询会覆盖所有第三方事件，也不证明模型正确理解所有维护请求。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-windows-superagent/cordis.patch.yml:4-20](https://github.com/HiSeax/dsh-windows-superagent/blob/984773f1a7a031bb2fc733feba298b7661d3b63b/packages/dsh-windows-superagent/cordis.patch.yml#L4-L20)

主模块和默认或可选来源的实际挂载。

<details>
<summary>查看原文（17行）</summary>

```text
- insert:
    - id: dsh-windows-superagent
      name: dsh-windows-superagent
    - id: dsh-windows-superagent-github
      name: dsh-windows-superagent/github-watch
    # Optional Feishu Source; requires configuring a bot CLI after enabling.
    - id: dsh-windows-superagent-feishu
      name: dsh-windows-superagent/feishu-watch
      disabled: true
    # Optional local-Session Source; a separate ordinary DSH Session is its channel. Enable it and set that Session's id.
    - id: dsh-windows-superagent-local
      name: dsh-windows-superagent/local-watch
      disabled: true
    # Optional Weixin Source (iLink Bot, a personal WeChat account); enable it and scan its QR code once.
    - id: dsh-windows-superagent-weixin
      name: dsh-windows-superagent/weixin-watch
      disabled: true
```

</details>

**依据 2 · 源码核查**：[packages/dsh-windows-superagent/src/sources/github.ts:110-146](https://github.com/HiSeax/dsh-windows-superagent/blob/984773f1a7a031bb2fc733feba298b7661d3b63b/packages/dsh-windows-superagent/src/sources/github.ts#L110-L146)

来源注册、已配置校验和轮询生命周期。

<details>
<summary>查看原文（37行）</summary>

```text
export const name = 'dsh-windows-superagent-github'
export const inject = ['orchestrator']
export function apply(ctx: Context): void {
  ctx.effect(() => ctx.orchestrator.sources.register(githubKind), 'github: source kind')
  ctx.effect(() => {
    const source = sourceContext(ctx.orchestrator, githubKind)
    const controller = new AbortController()
    // Unhandled rejections terminate the DSH process, so a failure escaping the polling loop is reported as source health instead.
    const running = watch(source, controller.signal)
      .catch((error: unknown) => { source.report('github', { state: 'error', detail: String(error) }) })
    return async () => { controller.abort(); await running }
  })
}
/** Returns an error health once `failures` consecutive polls fail, or undefined so a single network interruption stays quiet. */
export function pollFailure(failures: number, threshold: number, error: unknown): Health | undefined {
  return failures >= threshold ? health('error', 'pollFailures', { count: String(failures), error: String(error) }) : undefined
}
async function watch(ctx: SourceContext, signal: AbortSignal): Promise<void> {
  let interval = 60
  let failures = 0
  await ctx.ready
  // Setup restarts dsh-windows-superagent once it resolves the accounts; until then nothing is polled.
  if (!ctx.configured()) { ctx.report('github', health('paused', 'setupPending')); return }
  // GitHub is optional: without a verified GitHub deployment this Source reports paused and never polls.
  if (!ctx.deployment.github) { ctx.report('github', { state: 'paused', detail: 'GitHub is not configured' }); return }
  while (!signal.aborted) {
    const config = ctx.config<GithubConfig>(SOURCE)
    try {
      if (config) interval = await pollRound(ctx, signal)
      else ctx.report('github', health('paused', 'sourceOff'))
      failures = 0
    } catch (error) {
      failures += 1
      const failed = pollFailure(failures, config?.failuresBeforeError ?? 1, error)
      if (!signal.aborted && failed) ctx.report('github', failed)
    }
    await pause(Math.max(interval, ctx.config<GithubConfig>(SOURCE)?.pollSeconds ?? 60) * 1000, signal)
```

</details>

**依据 3 · 源码核查**：[packages/dsh-windows-superagent/src/core/intake.ts:19-68](https://github.com/HiSeax/dsh-windows-superagent/blob/984773f1a7a031bb2fc733feba298b7661d3b63b/packages/dsh-windows-superagent/src/core/intake.ts#L19-L68)

事件去重、范围过滤及付送到线程与工单。

<details>
<summary>查看原文（50行）</summary>

```text
  receive(received: Trigger): ReceiveResult {
    // Normalize source timestamps (such as GitHub whole seconds) to canonical ISO form.
    const trigger = { ...received, at: isoTime(received.at) }
    if (!trigger.threads.length) throw new Error('A trigger must belong to at least one thread')
    if (this.repo.triggers.get(trigger.id)) return 'duplicate'
    const at = this.now()
    const filter = this.options.scope.scope(trigger)
    if (!filter.listened) {
      this.repo.triggers.save(trigger); this.repo.triggers.saveDisposition(trigger.id, { filtered: { code: filter.reason }, fanout: [], at })
      return 'filtered'
    }
    this.repo.triggers.save(trigger)
    const keys = trigger.threads.map(threadKey)
    // Track reached tickets and whether they were reached only via context threads (a ticket's own thread makes `context` false).
    const reached = new Map<string, { ticket: Ticket; context: boolean }>()
    for (const ref of trigger.threads) {
      const thread = this.thread(ref)
      if (!thread.lastAt || trigger.at > thread.lastAt) thread.lastAt = trigger.at
      thread.correlated = [...new Set([...thread.correlated, ...keys.filter(other => other !== thread.key)])]
      // A conversation Thread is the main Session's, so no ticket decides its messages: a Subscription an earlier version
      // left there is dropped, and the message reaches Eval like one no ticket decides.
      if (ref.conversation) {
        this.repo.threads.save(thread)
        this.tickets.dropConversation(thread.key)
        continue
      }
      for (const ticketId of thread.subscriptions) {
        const ticket = this.repo.tickets.get(ticketId)
        // Only a person's message on a non-context thread resumes an ended ticket; bots and CI do not (the Executor re-reads
        // threads when it resumes), and a human-stopped ticket receives nothing because its Mandate was withdrawn.
        const followed = !!thread.context?.includes(ticketId)
        const resumes = trigger.human && ticket?.ended?.by !== 'human' && !followed
        if (!ticket || (!liveTicket(ticket) && !resumes)) continue
        reached.set(ticketId, { ticket, context: followed && (reached.get(ticketId)?.context ?? true) })
      }
      this.repo.threads.save(thread)
    }
    for (const [ticketId, { ticket, context: followed }] of reached) {
      this.tickets.addInput(ticket, { id: key('input', ticketId, 'trigger', trigger.id), kind: 'trigger', triggerId: trigger.id, at,
        ...trigger.human ? { human: true } : {}, ...followed ? { context: true } : {} })
    }
    const fanout = [...reached.keys()], context = fanout.filter(id => reached.get(id)!.context)
    const disposition = { fanout, ...context.length ? { context } : {}, at }
    this.repo.triggers.saveDisposition(trigger.id, disposition)
    // A person's message that no ticket decides, such as one that reached only tickets a person stopped or that follow the
    // Thread for context, and every bot's, goes to Eval.
    if (!this.owners(trigger).length) this.queueForEval(trigger)
    for (const ticketId of fanout) this.tickets.wake(ticketId)
    this.emit('trigger.received', { triggerId: trigger.id, threads: trigger.threads.map(threadKey) })
    return 'stored'
```

</details>

**依据 4 · 源码核查**：[packages/dsh-windows-superagent/src/policy.ts:117-126](https://github.com/HiSeax/dsh-windows-superagent/blob/984773f1a7a031bb2fc733feba298b7661d3b63b/packages/dsh-windows-superagent/src/policy.ts#L117-L126)

每个来源只认本来源配置的身份。

<details>
<summary>查看原文（10行）</summary>

```text
export function policyVersion(settings: Settings): string {
  return key(POLICY_REVISION, JSON.stringify({ rules: settings.policy.rules, mode: settings.eval.mode, sources: settings.policy.sources }))
}
export function allowedSender(settings: Settings, actor: ActorRef): z.infer<typeof AllowedSchema> | undefined {
  return settings.policy.sources[actor.source]?.allowed.find(entry => sameName(entry.id, actor.id))
}
/** Look up `actor` in the Source's `bots` policy list (validated by the Source's kind), whose messages are admitted as inferred candidates at most. */
export function listedBot(settings: Settings, actor: ActorRef): z.infer<typeof AllowedSchema> | undefined {
  const bots = z.array(AllowedSchema).catch([]).parse(settings.policy.sources[actor.source]?.bots ?? [])
  return bots.find(entry => sameName(entry.id, actor.id))
```

</details>

**依据 5 · 源码核查**：[packages/dsh-windows-superagent/src/policy.ts:192-213](https://github.com/HiSeax/dsh-windows-superagent/blob/984773f1a7a031bb2fc733feba298b7661d3b63b/packages/dsh-windows-superagent/src/policy.ts#L192-L213)

显式请求、策略和跟进分流。

<details>
<summary>查看原文（22行）</summary>

```text
    gate(trigger: Trigger, thread, tickets) {
      if (!trigger.human) return machineGate(trigger)
      const allowed = allowedSender(settings, trigger.actor)
      const scope = listened(sources, trigger.source, trigger.meta)
      const row = scope.listened ? scope.row : undefined
      const recorded = { source: trigger.source, scope: trigger.meta, ...row === undefined ? {} : { row }, ...allowed ? { sender: senderName(allowed) } : {} }
      if (allowed && trigger.addressed) return { admissible: true, strength: 'explicit', basis: { ...recorded, via: 'addressed', addressed: trigger.addressed } }
      const cell = admissionCell(!!allowed, !!trigger.addressed)!
      // Unaddressed messages only use the admission table when the Source observes all messages in that scope.
      const receivable = !!trigger.addressed || (scope.listened && scope.observed)
      const admission = receivable ? admissionOf(settings, trigger.source, row, cell) : 'ignore'
      const basis = { ...recorded, via: 'admission' as const, cell, ...trigger.addressed ? { addressed: trigger.addressed } : {} }
      // Check explicit admission cells before thread follow-ups so a thread's tickets never weaken an explicit request to a follow-up.
      if (admission === 'explicit') return { admissible: true, strength: 'explicit', basis }
      // Direct-message threads belong to one sender (no follow-up for others), and inferred follow-ups require an accept mode other than off (when off, the table decides).
      if (!(trigger.addressed === 'direct' && !allowed) && (allowed || mode !== 'off') && participating(thread, tickets)) {
        return { admissible: true, strength: allowed ? 'explicit' : 'inferred', basis: { ...recorded, via: 'followup' } }
      }
      if (admission === 'inferred' && mode !== 'off') return { admissible: true, strength: 'inferred', basis: { ...basis, observation: { mode } } }
      return { admissible: false, reason: !allowed ? 'not_a_member' : receivable && admission === 'ignore' ? 'admission_ignored' : 'no_mention' }
    },
    admitsInferred: rules => mode === 'auto' && rules.length > 0 && rules.every(id => settings.policy.rules.some(rule => rule.enabled && rule.id === id)),
```

</details>

#### 缺口

- 未在真实渠道观察轮询完整性和账号映射
  **影响**：无法确认重送、漏报或跨渠道边界的实际影响
  **进一步探讨**：用离线事件夹具对照同一事件重试、未授权身份及受管线程

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 评估结果何时转为工单并启动执行？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

主 Session 的评估结果必须逐一覆盖启用规则。要通过还需有明确执行意图、已确定方向、命中规则并有文字证据，仍待设计判断时忽略。默认 observe 模式把推断类候选即使认为符合条件也记成原本会接受的提议，只在 auto 模式才接受推断类。这个分类不等于硬性的系统权限。引擎对决定使用事务，当前启动效果每次核对工单及最新 assignment 是否有效，再为该工单复用或建独立工作目录和 DSH Session。源码对管理和收编的 Session 配置完整宿主访问权限，即便角色限制了可见工具，工作目录和身份本身不能构成文件、网络或凭据隔离。已通过的评估不能证明执行期间的命令都在原请求范围。还需区分当前状态、运行权限和外部账号授权。团队使用生产仓库前，应先在无真实凭据和资料的隔离宿主观察；不适合依赖默认设置提供最小权限的部署。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-windows-superagent/src/policy.ts:18-59](https://github.com/HiSeax/dsh-windows-superagent/blob/984773f1a7a031bb2fc733feba298b7661d3b63b/packages/dsh-windows-superagent/src/policy.ts#L18-L59)

既定执行方向、观察与启用规则门槛。

<details>
<summary>查看原文（42行）</summary>

```text
export const AdmissionDirectionSchema = z.object({
  implementation_requested: z.boolean(),
  target_basis: z.enum(['specified', 'existing-standard', 'undetermined']),
  requires_design_decision: z.boolean(),
  evidence: z.string().trim().min(1).max(700),
}).strict()
export type AdmissionDirection = z.infer<typeof AdmissionDirectionSchema>
/** Check whether an assessment established implementation intent and a settled target without open design decisions. */
export function directionAllowed(value: unknown): value is AdmissionDirection {
  const result = AdmissionDirectionSchema.safeParse(value)
  return result.success && result.data.implementation_requested && result.data.target_basis !== 'undetermined' && !result.data.requires_design_decision
}
export interface Assessment {
  decision: 'accept' | 'ignore' | 'unavailable'; rule_assessments: RuleAssessment[]; direction: unknown
  title: string; scope: string; reason: string; intent_evidence?: string | null; acknowledgement?: string | null; worktree_name?: string
}
/**
 * Validate an assessment against enabled rules and convert it into an engine `AssessmentOutcome`.
 * Acceptance requires a settled direction, at least one matched enabled rule, and `intent_evidence`, and accepts an
 * inferred candidate only in `auto` mode (otherwise recording it as `would_accept`).
 * @throws when `rule_assessments` does not cover every enabled rule exactly once, or an accept omits `intent_evidence`.
 */
export function assessmentOutcome(assessment: Assessment, settings: Pick<Settings, 'policy' | 'eval'>, strength: Strength): AssessmentOutcome {
  const enabled = settings.policy.rules.filter(rule => rule.enabled)
  const judged = assessment.rule_assessments
  const ids = new Set(judged.map(item => item.rule_id))
  if (judged.length !== enabled.length || ids.size !== judged.length || enabled.some(rule => !ids.has(rule.id))) {
    throw new Error('Exactly one assessment for every enabled rule is required; disabled, unknown or missing rule IDs are not allowed')
  }
  const matches = judged.filter(item => item.matched).map(({ rule_id, reason }) => ({ rule_id, reason }))
  const evidence = assessment.intent_evidence ? { intent_evidence: assessment.intent_evidence } : {}
  const audit = { matches, rule_assessments: judged, direction: assessment.direction, ...evidence }
  if (assessment.decision !== 'accept') return { kind: assessment.decision, reason: assessment.reason, audit }
  if (!directionAllowed(assessment.direction)) return { kind: 'ignore', audit, reason: { code: 'directionUnsettled' } }
  if (!matches.length) return { kind: 'ignore', audit, reason: { code: 'noRuleMatched' } }
  if (!assessment.intent_evidence) throw new Error('Acceptance requires intent_evidence')
  const { title, scope, worktree_name: name } = assessment
  if (strength === 'inferred' && settings.eval.mode !== 'auto') {
    const proposal = { title, scope, worktree_name: name }
    return { kind: 'ignore', audit: { ...audit, would_accept: true, proposal }, reason: { code: 'observed', values: { text: assessment.reason } } }
  }
  return { kind: 'accept', title, scope, reason: assessment.reason, ...(assessment.acknowledgement ? { acknowledgement: assessment.acknowledgement } : {}),
```

</details>

**依据 2 · 源码核查**：[packages/dsh-windows-superagent/src/policy.ts:83-87](https://github.com/HiSeax/dsh-windows-superagent/blob/984773f1a7a031bb2fc733feba298b7661d3b63b/packages/dsh-windows-superagent/src/policy.ts#L83-L87)

推断评估默认模式。

```text
export const EvalConfigSchema = z.object({
  mode: z.enum(['off', 'observe', 'auto']).default('observe'),
  timeoutSeconds: z.number().int().min(LIMITS.evalTimeoutSeconds.min).max(LIMITS.evalTimeoutSeconds.max).default(120),
  model: RoleModelSchema.nullable().default(null),
}).strict()
```

**依据 3 · 源码核查**：[packages/dsh-windows-superagent/src/core/engine.ts:89-100](https://github.com/HiSeax/dsh-windows-superagent/blob/984773f1a7a031bb2fc733feba298b7661d3b63b/packages/dsh-windows-superagent/src/core/engine.ts#L89-L100)

已有工单和当前策略版本审查的事务位置。

<details>
<summary>查看原文（12行）</summary>

```text
  /** The candidate of the Eval that holds a Trigger, as its assessor sees it; undefined while no Eval holds it. */
  candidate(triggerId: string): Candidate | undefined { return this.evals.candidate(triggerId) }
  /**
   * Decide a Trigger: the Eval that holds it, or a direct Eval of it alone when none does, such as a person's explicit
   * request the main Session routes. A proactive candidate is accepted only in `auto` mode with enabled rules its assessment
   * matched, and a Trigger that already started a ticket returns that ticket's Decision. An invalid stop is recorded as
   * `ignore`; one judged under an older Policy as `unavailable`.
   * @throws UserError when the Trigger is unknown or not admissible, `outcome.evalId` names an Eval that has finished, a
   * ticket's worker still decides the Trigger and the outcome is not a stop, or an inferred candidate is accepted outside `auto`
   * mode or without enabled matching rules.
   */
  decide(triggerId: string, outcome: Outcome): Decision { return this.repo.atomic(() => this.evals.decide(triggerId, outcome)) }
```

</details>

**依据 4 · 源码核查**：[packages/dsh-windows-superagent/src/executor/dsh.ts:440-461](https://github.com/HiSeax/dsh-windows-superagent/blob/984773f1a7a031bb2fc733feba298b7661d3b63b/packages/dsh-windows-superagent/src/executor/dsh.ts#L440-L461)

启动时的会话、状态和工作区归属。

<details>
<summary>查看原文（22行）</summary>

```text
  private async launch(ticket: Ticket, assignment: Assignment): Promise<void> {
    const current = () => {
      if (this.host.closing()) throw new Error('dsh-windows-superagent is stopping')
      if (this.host.paused()) throw new Later('Processing is paused')
      const stored = this.host.store.tickets.get(ticket.id)
      return !!stored && liveTicket(stored) && latestAssignment(stored)?.id === assignment.id
    }
    const source = sourceTrigger(this.host, ticket)
    const workspace = ticket.execution?.directory ?? ''
    if (!current()) return
    // Prepare the workspace directory once; an existing directory counts as already prepared, including worktrees created before `prepare` commands existed.
    if (!await stat(workspace).then(() => true, () => false)) {
      await this.prepareDirectory(ticket)
      if (!current()) return
    }
    if (!current()) return
    const sessionId = workerSessionId(ticket.id)
    const agent = await this.host.sessions.ensure(sessionId, workspace, ticket.title, 'worker')
    if (!current()) return
    // The background work of the Assignment this one replaces stops first, so its end does not clear this one's message.
    await this.stopped(ticket.id)
    if (!current()) return
```

</details>

**依据 5 · 源码核查**：[packages/dsh-windows-superagent/src/app/sessions.ts:308-334](https://github.com/HiSeax/dsh-windows-superagent/blob/984773f1a7a031bb2fc733feba298b7661d3b63b/packages/dsh-windows-superagent/src/app/sessions.ts#L308-L334)

管理及收编时的宿主范围。

<details>
<summary>查看原文（27行）</summary>

```text
  /** Resolves or creates session `id` in workspace `cwd`, initializes its role model, decorates it with prompts/skills/tools, sets `danger-full-access` permissions, and renames it to `title`. */
  async ensure(id: string, cwd: string, title: string, role: 'orchestrator' | 'worker' | 'teammate'): Promise<Agent> {
    const ctx = this.ctx
    let result = await ctx.sessionController.resolveAgent(id as SessionId)
    if ('error' in result && result.error.code === 'session/not-found') {
      const workspace = await ctx.workspaceRegistry.create(cwd)
      // A Session keeps the preset it was created with, one of the bundle's own (cordis.patch.yml).
      await ctx.sessionController.create({ sessionId: id as SessionId, workspaceId: workspace.id,
        agentPreset: role === 'orchestrator' ? ROUTER_PRESET : WORKER_PRESET })
      result = await ctx.sessionController.resolveAgent(id as SessionId)
    }
    if ('error' in result) throw result.error
    const settings = this.host.store.settings()
    await initializeRoleModel(ctx, result.agent, role === 'orchestrator' ? settings.eval.model : settings.executor.model)
    await this.decorate(result.agent)
    ctx.permissionPresets.set(result.agent.session, 'danger-full-access')
    await ctx.sessionController.rename({ sessionId: id as SessionId, title })
    return result.agent
  }
  /** Adopts an existing Session as a teammate: decorates it with its brief and report tool, grants full access and renames it, creating nothing. */
  async adopt(id: string, title: string): Promise<Agent> {
    if (id === this.host.masterId || ticketOfSession(id) !== undefined) throw new UserError('teammateNotAdoptable', { sessionId: id })
    const result = await this.ctx.sessionController.resolveAgent(id as SessionId)
    if ('error' in result) throw result.error
    await this.decorate(result.agent)
    this.ctx.permissionPresets.set(result.agent.session, 'danger-full-access')
    await this.ctx.sessionController.rename({ sessionId: id as SessionId, title })
```

</details>

**依据 6 · 源码核查**：[packages/dsh-windows-superagent/src/app/tool-policy.ts:17-39](https://github.com/HiSeax/dsh-windows-superagent/blob/984773f1a7a031bb2fc733feba298b7661d3b63b/packages/dsh-windows-superagent/src/app/tool-policy.ts#L17-L39)

工具层允许集合与独立能力边界。

<details>
<summary>查看原文（23行）</summary>

```text
/** Tools registered in a Session's own scope that no role mask may remove. */
export const MANDATORY_TOOLS: readonly string[] = ['orchestrator_team_report']
/** Durable writes must only be enabled by an explicit user choice, never by a default. */
export const MEMORY_WRITE_TOOLS: readonly string[] = ['mnemon_runtime_memory', 'mnemon_document_create', 'mnemon_document_manage',
  'mnemon_remember', 'mnemon_link', 'mnemon_forget', 'mnemon_memory_body_create', 'mnemon_memory_body_update',
  'mnemon_memory_body_merge', 'mnemon_view_action']
/** The profile entry whose volatile Config fields carry the role allow lists. */
export const PLUGIN_ENTRY = 'dsh-windows-superagent'

export type ToolRole = 'orchestrator' | 'worker'
export type ToolSource = 'global' | 'preset' | 'session'
export interface ToolCatalogEntry { name: string; description?: string; source: ToolSource; write: boolean; defaultFor: ToolRole[] }
export interface ToolCatalogView { tools: ToolCatalogEntry[]; mandatory: readonly string[]; defaults: Record<ToolRole, readonly string[]> }
export interface ToolPolicyView { orchestrator: string[]; worker: string[]; defaults: Record<ToolRole, readonly string[]>;
  mandatory: readonly string[]; wakeOnTeammateReport: boolean; revision: number }

/** Resolve configured names for a role: known names keep their order, unknown names never reach `tools.restrict`. */
export function resolveToolAllow(configured: readonly string[], available: ReadonlySet<string>, fallback: readonly string[]): string[] {
  const seen = new Set<string>()
  const allowed = configured.filter(name => available.has(name) && !seen.has(name) && !!seen.add(name))
  if (configured.length > 0 && allowed.length === 0) return fallback.filter(name => available.has(name) && !seen.has(name) && !!seen.add(name))
  return allowed
}
```

</details>

#### 缺口

- 未经真实授权与沙箱验证
  **影响**：不能保证事件到命令之间形成完整最小权限链
  **进一步探讨**：在隔离且无真实凭据的情境仅观察处理结果并独立检查进程权限

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 崩溃和重试时什么能恢复？

**研究主题**：工程质量与复用、功能与机制、缺陷与关键质疑

#### 完整回答

状态数据库用保存点处理领域写入，效果独立排队并由行序号和代数确认同一个执行，处理失败按上限退避，导致中断的未完成效果启动时仍可重试。启动时如果工单结束、分派被替代或暂停，会停止进入新步骤。准备工作目录出错会留下失败而避免自动重试，因为下一次可能把存在但未正确准备的路径当成已准备。已有目录并不能证明首次准备过程成功，重试前要审阅状态。Session 消息另按请求 ID 查已持久化事件和待处理队列，送入后刷新持久记录；请求 ID 去重针对该交接，不能证明 Git、文件写或其他远端动作全都只执行一次。运行中断后，引擎依据此前报告及已送入的输入决定重启该工单或保留等待状态。停用时尝试停相关工作、排空效果以及保存 Session，并在关闭数据库后释放状态锁。长期依赖服务的实际清理仍要现场验收。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-windows-superagent/src/app/store.ts:140-152](https://github.com/HiSeax/dsh-windows-superagent/blob/984773f1a7a031bb2fc733feba298b7661d3b63b/packages/dsh-windows-superagent/src/app/store.ts#L140-L152)

保存点与提交后内存跟进。

<details>
<summary>查看原文（13行）</summary>

```text
  atomic<T>(operation: () => T): T {
    const level = this.depth++
    const name = `orchestrator_atomic_${level}`
    this.committed[level] = []
    this.db.exec(`SAVEPOINT ${name}`)
    let value: T
    try { value = operation(); this.db.exec(`RELEASE ${name}`) }
    catch (error) { this.db.exec(`ROLLBACK TO ${name}`); this.db.exec(`RELEASE ${name}`); throw error }
    finally { this.depth-- }
    const actions = this.committed.splice(level)[0]!
    if (level) this.committed[level - 1]!.push(...actions)
    else for (const action of actions) { try { action() } catch (error) { this.report(error) } }
    return value
```

</details>

**依据 2 · 源码核查**：[packages/dsh-windows-superagent/src/app/effects.ts:130-145](https://github.com/HiSeax/dsh-windows-superagent/blob/984773f1a7a031bb2fc733feba298b7661d3b63b/packages/dsh-windows-superagent/src/app/effects.ts#L130-L145)

效果成功删除、退避及重启保留。

<details>
<summary>查看原文（16行）</summary>

```text
  private async attempt(kind: EffectKind, handler: Handler<never>, row: Row): Promise<void> {
    let failure: { error: unknown } | undefined
    try { await handler.run(JSON.parse(row.value) as never, row.key) } catch (error) { failure = { error } }
    // Match seq and generation so a row replaced or re-queued while running is not overwritten.
    const own = 'kind = ? AND key = ? AND seq = ? AND generation = ?', ownRow = [kind, row.key, row.seq, row.generation] as const
    if (!failure) this.store.db.prepare(`DELETE FROM effect WHERE ${own}`).run(...ownRow)
    // Leave running rows untouched on shutdown so they retry on the next start.
    else if (this.stopped) return
    else if (failure.error instanceof Later) {
      this.store.db.prepare(`UPDATE effect SET due = ? WHERE ${own}`).run(this.now() + handler.retry[0], ...ownRow)
    } else {
      const delay = Math.min(handler.retry[1], handler.retry[0] * 2 ** Math.min(row.attempts, 16))
      this.store.db.prepare(`UPDATE effect SET attempts = attempts + 1, error = ?, due = ? WHERE ${own}`)
        .run(String(failure.error).slice(0, 1000), this.now() + delay, ...ownRow)
    }
    if (!this.stopped) this.report(kind)
```

</details>

**依据 3 · 源码核查**：[packages/dsh-windows-superagent/src/executor/dsh.ts:285-301](https://github.com/HiSeax/dsh-windows-superagent/blob/984773f1a7a031bb2fc733feba298b7661d3b63b/packages/dsh-windows-superagent/src/executor/dsh.ts#L285-L301)

无效分派及准备失败处理。

<details>
<summary>查看原文（17行）</summary>

```text
  /** Launches a queued assignment unless its ticket ended or a newer assignment replaced it meanwhile. */
  private async launchQueued({ ticketId, assignmentId }: { ticketId: string; assignmentId: string }): Promise<void> {
    const ticket = this.host.store.tickets.get(ticketId)
    const assignment = ticket && latestAssignment(ticket)
    if (!ticket || !liveTicket(ticket) || assignment?.id !== assignmentId || assignment.state !== 'pending') return
    this.slots.reserve(ticketId, 'launch')
    try { await this.launch(ticket, assignment); this.transient.delete(`launch:${assignmentId}`) }
    catch (error) {
      // Shutdown or pause re-queues the launch for resume, and transient network/provider errors retry with backoff.
      // A failed prepare command is not retried automatically because an existing directory counts as prepared, so retrying
      // would treat whatever a failed prepare command left behind in the directory as a prepared workspace; instead the
      // ticket is marked failed and waits until new human input or an explicit retry arrives.
      if (this.host.closing() || error instanceof Later) throw error
      if (!(error instanceof PrepareFailed) && this.retries(`launch:${assignmentId}`, error)) throw error
      this.launchFailed(ticketId, assignmentId, error)
    } finally { this.slots.free(ticketId) }
  }
```

</details>

**依据 4 · 源码核查**：[packages/dsh-windows-superagent/src/app/delivery.ts:61-85](https://github.com/HiSeax/dsh-windows-superagent/blob/984773f1a7a031bb2fc733feba298b7661d3b63b/packages/dsh-windows-superagent/src/app/delivery.ts#L61-L85)

会话层重送边界。

<details>
<summary>查看原文（25行）</summary>

```text
  async holds(agent: Agent, requestId: string): Promise<boolean> {
    const id = messageId(requestId)
    return (await this.history(agent)).ids.has(id) || [...agent.inbox.nextTurn, ...agent.inbox.nextStep].some(message => deliveryId(message) === id)
  }
  /** Delivers once to the selected inbox, or injects into history without waking the agent, and flushes Session persistence before acknowledging the producer. */
  async send(agent: Agent, requestId: string, text: string, mode: 'queue' | 'steer' | { inject: string }, signal: AbortSignal, authorize?: () => void,
    accepted?: () => void): Promise<void> {
    signal.throwIfAborted()
    const seen = await this.history(agent)
    signal.throwIfAborted()
    if (this.ctx.agents.get(agent.id) !== agent) throw new Error('Delivery target was disposed')
    authorize?.()
    const id = messageId(requestId)
    const pending = [...agent.inbox.nextTurn, ...agent.inbox.nextStep].some(message => deliveryId(message) === id)
    if (!seen.ids.has(id) && !pending) {
      const source = typeof mode === 'object' ? { kind: 'dsh-windows-superagent' as const, form: 'notice' as const, summary: mode.inject }
        : { kind: 'dsh-windows-superagent' as const, form: 'relay' as const }
      const message = freezeMessage({ id, role: 'user' as const, content: [{ type: 'text' as const, text }], source })
      if (typeof mode === 'object') { agent.inject(message); seen.ids.add(id) }
      else if (mode === 'steer') agent.steer(message)
      else agent.followup(message)
    }
    accepted?.()
    await this.ctx.sessionPersistence.flush()
  }
```

</details>

**依据 5 · 源码核查**：[packages/dsh-windows-superagent/src/core/engine.ts:257-265](https://github.com/HiSeax/dsh-windows-superagent/blob/984773f1a7a031bb2fc733feba298b7661d3b63b/packages/dsh-windows-superagent/src/core/engine.ts#L257-L265)

中断分派的恢复入口。

```text
  report(ticketId: string, report: WorkerReport): Ticket { return this.repo.atomic(() => this.assignments.report(ticketId, report)) }
  /**
   * Handles an assignment that was running when the host stopped: restarts it with a recovery note unless its latest report is
   * `waiting`, `ready`, `blocked`, or `failed` and no Input reached its worker after that report, in which case it keeps its
   * Session and state and gets the Inputs that wait for it.
   */
  assignmentInterrupted(ticketId: string, assignmentId: string): void {
    this.repo.atomic(() => { this.assignments.interrupted(ticketId, assignmentId) })
  }
```

**依据 6 · 源码核查**：[packages/dsh-windows-superagent/src/app/runtime.ts:455-476](https://github.com/HiSeax/dsh-windows-superagent/blob/984773f1a7a031bb2fc733feba298b7661d3b63b/packages/dsh-windows-superagent/src/app/runtime.ts#L455-L476)

停止和数据库资源边界。

<details>
<summary>查看原文（22行）</summary>

```text
  stop(): Promise<void> { return this.stopping ??= this.shutdown() }
  private async shutdown(): Promise<void> {
    this.closingFlag = true; const passes = this.passes.stop(); this.stopped.abort()
    try {
      this.assessor.stop()
      const ids = [this.masterId, ...this.store.tickets.list().map(ticket => workerSessionId(ticket.id))]
      const agents = ids.map(id => this.ctx.agents.get(id as SessionId)).filter((agent): agent is Agent => agent !== undefined)
      for (const agent of agents) agent.cancel({ kind: 'user' }, { keepInbox: true })
      await Promise.allSettled([passes, this.effects.drain(), ...agents.map(agent => agent.whenIdle())])
      // The workers' jobs and subagents stop too: their ends would start worker turns without the tool limits released below.
      await this.executor.shutdown()
      this.executor.dispose()
      this.jobsRing?.dispose(); this.idleRestart?.dispose(); this.sessionSweep?.dispose()
      this.sessions.dispose()
      for (const dispose of this.disposers.reverse()) dispose()
      await this.ctx.sessionPersistence.flush()
    } finally {
      // Close the database before releasing the directory lock so another process cannot open the database mid-write; a compromised lock may already be released.
      this.setup.restore()
      try { this.store.close() } finally {
        const unreleased = (error: unknown) => { this.ctx.logger.warn('dsh-windows-superagent could not release its state directory lock: %s',
          String(error)) }
```

</details>

#### 缺口

- 未测宿主中断时的跨服务持久性
  **影响**：不能承诺业务动作恰好一次或所有任务均停止
  **进一步探讨**：验证无外部副作用的模拟任务在中断前后如何显示和回收

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 回复、面板及外部服务由谁承担结果？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

回执与回复效果在同一数据库事务产生，已有相同消息 ID 时不重复排队。实际投递时会再查来源是否仍启用、较早消息是否还占队列和目标渠道允许状态，没有主动送出的回复可以撤回。发送完成后才持久化结果，因此如果渠道收到而本进程在完成标记之前退出，是否会重复取决于外部来源的去重行为，不能把本地消息 ID 当成跨平台凭据。主要操作还可通过 DSH Web 侧栏进入面板，单独的本机看板服务可展示快照及执行工单动作。相关接口声明本机绑定和认证门槛，认证成功只说明有权访问该入口，不能决定各仓库动作的最终授权。外部 GitHub、聊天和模型账户的版本、权限、可用性与费用应按实际部署核查。未运行外部渠道或发送任何消息。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-windows-superagent/src/app/outbox.ts:24-50](https://github.com/HiSeax/dsh-windows-superagent/blob/984773f1a7a031bb2fc733feba298b7661d3b63b/packages/dsh-windows-superagent/src/app/outbox.ts#L24-L50)

回复效果、来源授权复核和外部发送后的回执确认。

<details>
<summary>查看原文（27行）</summary>

```text
    host.effects.handle('reply', (_payload, id) => this.deliver(id), { limit: () => host.paused() ? 0 : 1, retry: [5000, 300_000] })
  }
  /** Record a message receipt and enqueue its delivery effect atomically; duplicate message IDs are ignored. */
  send(message: OutboundMessage): void {
    // Validate IM reply length here; acknowledgements are already validated when decided.
    if (message.kind === 'reply' && message.channel.source === 'feishu') checkedImText(message.text)
    const { store, effects } = this.host
    store.atomic(() => { if (store.receipts.add(message)) effects.enqueue('reply', message.id, {}) })
  }
  status(id: string): ReplyStatus | undefined { return this.host.store.receipts.get(id)?.status }
  withdraw(id: string): void {
    const { store, effects } = this.host
    store.atomic(() => { if (store.receipts.withdraw(id)) effects.cancel('reply', id) })
  }
  sent(): Promise<void> { return this.host.effects.idle('reply') }
  private async deliver(id: string): Promise<void> {
    const { store, sources, commands } = this.host
    const receipt = store.receipts.get(id)
    if (receipt?.status !== 'pending') return
    if (!sources.instance(receipt.channel.source)?.enabled) throw new Later('The Source is off or not installed')
    // Hold later messages for the same ticket and conversation behind an earlier pending message until it exceeds the failure threshold.
    if (store.receipts.behind(id, FAILURES_BEFORE_ERROR)) throw new Later('An earlier message of this ticket to this conversation waits')
    if (!sources.channelAllowed(receipt.channel)) { store.receipts.settle(receipt, 'channelIgnored'); return }
    // A permanently unreachable target (such as a recalled message or deleted Issue) settles as `channelGone` so its receipt prevents retries.
    const result = await sources.send(receipt, commands)
    if (result === 'waiting') throw new Later('The Source is not installed')
    store.receipts.settle(receipt, result === 'gone' ? 'channelGone' : 'sent')
```

</details>

**依据 2 · 源码核查**：[packages/dsh-windows-superagent/src/index.ts:95-106](https://github.com/HiSeax/dsh-windows-superagent/blob/984773f1a7a031bb2fc733feba298b7661d3b63b/packages/dsh-windows-superagent/src/index.ts#L95-L106)

本机看板与工单操作绑定，错误单独记录。

<details>
<summary>查看原文（12行）</summary>

```text
  try {
    const board = await startBoardServer({
      port: BOARD_PORT,
      token: boardToken(machine.stateDir),
      snapshot,
      action: boardActions(runtime.store, runtime.engine),
      team: runtime.team,
    })
    ctx.effect(() => async () => { await board.close() })
    ctx.logger.info('dsh-windows-superagent board listening on 127.0.0.1:%d', BOARD_PORT)
  } catch (error) {
    ctx.logger.error('dsh-windows-superagent board did not start: %s', String(error))
```

</details>

**依据 3 · 源码核查**：[packages/dsh-windows-superagent/src/app/board-server.ts:98-117](https://github.com/HiSeax/dsh-windows-superagent/blob/984773f1a7a031bb2fc733feba298b7661d3b63b/packages/dsh-windows-superagent/src/app/board-server.ts#L98-L117)

快照与操作本机认证门槛。

<details>
<summary>查看原文（20行）</summary>

```text
  const authorized = (request: IncomingMessage): boolean => request.headers.authorization === `Bearer ${token}`

  const handle = async (request: IncomingMessage, response: ServerResponse): Promise<void> => {
    const path = new URL(request.url ?? '/', 'http://127.0.0.1').pathname
    if (request.method === 'GET' && path === '/board.json') {
      if (!authorized(request)) return sendJson(response, 401, { ok: false, message: 'unauthorized' })
      try {
        sendJson(response, 200, await snapshot())
      } catch {
        sendJson(response, 500, { ok: false, message: 'snapshot failed' })
      }
      return
    }
    if (request.method === 'POST' && path === '/board/action') {
      if (!authorized(request)) return sendJson(response, 401, { ok: false, message: 'unauthorized' })
      let body: unknown
      try {
        body = await readJson(request)
      } catch {
        sendJson(response, 400, { ok: false, message: 'request body must be a JSON object' })
```

</details>

**依据 4 · 源码核查**：[packages/dsh-windows-superagent/src/app/board-server.ts:169-175](https://github.com/HiSeax/dsh-windows-superagent/blob/984773f1a7a031bb2fc733feba298b7661d3b63b/packages/dsh-windows-superagent/src/app/board-server.ts#L169-L175)

服务监听在回环。

```text
  await new Promise<void>((resolve, reject) => {
    server.once('error', reject)
    server.listen(port, '127.0.0.1', () => {
      server.off('error', reject)
      resolve()
    })
  })
```

**依据 5 · 源码核查**：[packages/dsh-windows-superagent/src/client/index.tsx:50-62](https://github.com/HiSeax/dsh-windows-superagent/blob/984773f1a7a031bb2fc733feba298b7661d3b63b/packages/dsh-windows-superagent/src/client/index.tsx#L50-L62)

侧栏及管理面板。

<details>
<summary>查看原文（13行）</summary>

```text
export const inject = ['slots', 'locale', 'sessions', 'uiWorkspace']
/** Registers the panel, sidebar icon, and Plugin Manager config view; `configForms` is optional (without it, machine settings are read-only). */
export function apply(ctx: ClientContext): void {
  ctx.effect(() => ctx.locale.register(NS, { zh, en }), 'dsh-windows-superagent: dictionaries')
  const t = ctx.locale.bind(NS)
  ctx.slots.inject('main', () => ctx.slots.inject('sidebar.panellist', () => {
    const main = ctx.slots.register({ name: 'main', key: PANEL_ID, locale: NS },
      () => <Mounted ctx={ctx} t={t} />)
    const icon = ctx.slots.register({ name: 'sidebar.panellist', id: PANEL_ID, order: 10, label: () => t('panel'), locale: NS }, HammerIcon)
    return () => { icon(); main() }
  }))
  ctx.slots.inject('plugins.row.config', () => ctx.slots.register({ name: 'plugins.row.config', key: `${ENTRY}#${ENTRY}`, locale: NS },
    (props: PluginConfigViewProps & { t: T }) => <PluginConfig t={props.t} view={props.view} form={props.form} />))
```

</details>

#### 缺口

- 未验证任何第三方渠道的实际投递和撤回
  **影响**：无法保证无重复或能撤回已送消息
  **进一步探讨**：先以无外部网络的本地记录分别观测待发送、已标记、拒绝及暂停

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎样判断适用，如何证伪团队节省？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

已有 DSH 且单仓小型维护请求积压的团队，可先用脱离真实生产仓和凭据的环境观察离线评估。和人工把事件转工单比较，用同一组拼写修正、目标不明确及无授权的合成事项，记录正确分类、错误启动、重复提醒、人均复核和回收时间。再断开会话或暂停，用可观察的工单、预期回复和保留任务标识检查状态是否一致。若有意图不明确仍启动、作用域外工具生效、出站未经确认、无法核查回收或外部重复通知，应停止并以人工分派作为退路。假设是身份与工单阶段可追溯能减少人工跟进，但过度复核和错误启动也可抵消收益。首次有主机、服务版本和权限环境配置，持续有模型、轮询及维护成本，失败时需要对账、回收和手工整理，尚无正式耗时或账单依据。作者称该项目是研究原型，因此当前采用判断为观察。

#### 证据与依据

**依据 1 · 作者声明**：[packages/dsh-windows-superagent/README.md:3-9](https://github.com/HiSeax/dsh-windows-superagent/blob/984773f1a7a031bb2fc733feba298b7661d3b63b/packages/dsh-windows-superagent/README.md#L3-L9)

作者对原型范围和单仓定位的说明。

```text
> **Research prototype for reference only, not an official DeepSeek product.** This code grew out of our team's day-to-day development work, with much of the engineering done by coding agents. Treat it as research code, not production-ready software. It may still contain bugs, and its coding style and engineering practices may be inconsistent. Review and adapt it before using it in your own environment.
>
> We have adapted it for publication, so it is not identical to our internal version or the implementation described in *Exploring Super-agent Design: Towards a More Autonomous Agent System*. Some designs discussed in the article are directions for future development and are not implemented in this prototype.

dsh-windows-superagent is a proactive coding agent for one GitHub repository, packaged as a bundle for [DeepSeek Harness](https://www.deepseek.com/en/harness/). It listens to GitHub and, optionally, Feishu, a local DSH Session, or a personal WeChat account through its iLink bot. When someone allowed asks the agent for work, it opens a work item, works on it in its own agent session and directory, and answers in the original conversation, for example with a pull request. A web panel shows what needs a person.

It is also a way of working with an agent: **take as little human attention as possible, and give as much value as possible.** An agent that can act for a whole team can also waste a whole team's attention, so it acts only when asked or when a rule the team wrote allows it, and speaks only when someone must act or can use a result. [docs/000-philosophy.md](docs/000-philosophy.md) explains the principle and what it asks of the operator.
```

**依据 2 · 源码核查**：[packages/dsh-windows-superagent/src/policy.ts:40-58](https://github.com/HiSeax/dsh-windows-superagent/blob/984773f1a7a031bb2fc733feba298b7661d3b63b/packages/dsh-windows-superagent/src/policy.ts#L40-L58)

评估先观察的成功判据。

<details>
<summary>查看原文（19行）</summary>

```text
export function assessmentOutcome(assessment: Assessment, settings: Pick<Settings, 'policy' | 'eval'>, strength: Strength): AssessmentOutcome {
  const enabled = settings.policy.rules.filter(rule => rule.enabled)
  const judged = assessment.rule_assessments
  const ids = new Set(judged.map(item => item.rule_id))
  if (judged.length !== enabled.length || ids.size !== judged.length || enabled.some(rule => !ids.has(rule.id))) {
    throw new Error('Exactly one assessment for every enabled rule is required; disabled, unknown or missing rule IDs are not allowed')
  }
  const matches = judged.filter(item => item.matched).map(({ rule_id, reason }) => ({ rule_id, reason }))
  const evidence = assessment.intent_evidence ? { intent_evidence: assessment.intent_evidence } : {}
  const audit = { matches, rule_assessments: judged, direction: assessment.direction, ...evidence }
  if (assessment.decision !== 'accept') return { kind: assessment.decision, reason: assessment.reason, audit }
  if (!directionAllowed(assessment.direction)) return { kind: 'ignore', audit, reason: { code: 'directionUnsettled' } }
  if (!matches.length) return { kind: 'ignore', audit, reason: { code: 'noRuleMatched' } }
  if (!assessment.intent_evidence) throw new Error('Acceptance requires intent_evidence')
  const { title, scope, worktree_name: name } = assessment
  if (strength === 'inferred' && settings.eval.mode !== 'auto') {
    const proposal = { title, scope, worktree_name: name }
    return { kind: 'ignore', audit: { ...audit, would_accept: true, proposal }, reason: { code: 'observed', values: { text: assessment.reason } } }
  }
```

</details>

**依据 3 · 源码核查**：[packages/dsh-windows-superagent/src/app/runtime.ts:455-470](https://github.com/HiSeax/dsh-windows-superagent/blob/984773f1a7a031bb2fc733feba298b7661d3b63b/packages/dsh-windows-superagent/src/app/runtime.ts#L455-L470)

停用的可核查操作。

<details>
<summary>查看原文（16行）</summary>

```text
  stop(): Promise<void> { return this.stopping ??= this.shutdown() }
  private async shutdown(): Promise<void> {
    this.closingFlag = true; const passes = this.passes.stop(); this.stopped.abort()
    try {
      this.assessor.stop()
      const ids = [this.masterId, ...this.store.tickets.list().map(ticket => workerSessionId(ticket.id))]
      const agents = ids.map(id => this.ctx.agents.get(id as SessionId)).filter((agent): agent is Agent => agent !== undefined)
      for (const agent of agents) agent.cancel({ kind: 'user' }, { keepInbox: true })
      await Promise.allSettled([passes, this.effects.drain(), ...agents.map(agent => agent.whenIdle())])
      // The workers' jobs and subagents stop too: their ends would start worker turns without the tool limits released below.
      await this.executor.shutdown()
      this.executor.dispose()
      this.jobsRing?.dispose(); this.idleRestart?.dispose(); this.sessionSweep?.dispose()
      this.sessions.dispose()
      for (const dispose of this.disposers.reverse()) dispose()
      await this.ctx.sessionPersistence.flush()
```

</details>

**依据 4 · 源码核查**：[packages/dsh-windows-superagent/src/app/outbox.ts:39-50](https://github.com/HiSeax/dsh-windows-superagent/blob/984773f1a7a031bb2fc733feba298b7661d3b63b/packages/dsh-windows-superagent/src/app/outbox.ts#L39-L50)

输出状态的观察点。

<details>
<summary>查看原文（12行）</summary>

```text
  private async deliver(id: string): Promise<void> {
    const { store, sources, commands } = this.host
    const receipt = store.receipts.get(id)
    if (receipt?.status !== 'pending') return
    if (!sources.instance(receipt.channel.source)?.enabled) throw new Later('The Source is off or not installed')
    // Hold later messages for the same ticket and conversation behind an earlier pending message until it exceeds the failure threshold.
    if (store.receipts.behind(id, FAILURES_BEFORE_ERROR)) throw new Later('An earlier message of this ticket to this conversation waits')
    if (!sources.channelAllowed(receipt.channel)) { store.receipts.settle(receipt, 'channelIgnored'); return }
    // A permanently unreachable target (such as a recalled message or deleted Issue) settles as `channelGone` so its receipt prevents retries.
    const result = await sources.send(receipt, commands)
    if (result === 'waiting') throw new Later('The Source is not installed')
    store.receipts.settle(receipt, result === 'gone' ? 'channelGone' : 'sent')
```

</details>

#### 缺口

- 没有同任务外部团队对照及真实费用
  **影响**：不能判断是否减少管理工作
  **进一步探讨**：用同一合成事件集比较人工分派与观察结果、误判、恢复和复核成本

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
