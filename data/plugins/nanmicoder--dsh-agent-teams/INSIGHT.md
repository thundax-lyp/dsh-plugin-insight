# AgentTeams

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[1a75e07](https://github.com/NanmiCoder/dsh-agent-teams/tree/1a75e07e5e287632e53bfe7c2427933b441ed323)

<!-- BEGIN META -->
[![GitHub ★ 3,366](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3%2C366&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/NanmiCoder/dsh-agent-teams) [![npm 30d 62,788](https://img.shields.io/static/v1?label=npm+30d&message=62%2C788&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@nanmicoder/dsh-agent-teams) [![最新发布 2026-12-14](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-14&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@nanmicoder/dsh-agent-teams)
<!-- END META -->

> **功能**：在 DSH 里拆分实现和评审工作，给成员分派任务并记录交接、签收与恢复状态。

> **亮点**：失败恢复保留原任务尝试，评审还会检查负责人与被评对象，便于查清责任。[Q02](#research-q02) [Q03](#research-q03)

> **主要限制**：团队界面出现时提供方可能还未验证，已读也不能证明成员完成工作。[Q01](#research-q01) [Q02](#research-q02)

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
  - [Q01 · 团队面板能打开，成员就一定能接单吗？](#detail-section-11)
  - [Q02 · 交接中断时，为何不能立即再派一人？](#detail-section-12)
  - [Q03 · 如何判定评审独立，失败后又是谁在处理？](#detail-section-13)
  - [Q04 · 何时并行值得额外模型调用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：队长需要把独立模块分给多个成员，再安排其他成员复核。

串行会话少了协调开销，多人交接则需自己记录任务归属。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型工具 | 组织团队 | 需要成员提供方 |
| 用户命令 | 发起协作 | 可关闭 |
| 界面 | 查看进展 | 须比对真实结果 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 和成员提供方 | 必需 | 创建子会话 | 只能看到入口 |
| 可写团队状态目录 | 交接需要 | 保存任务与邮箱 | 无法可靠恢复 |
| 命令服务 | 可选 | 斜杠命令 | 可用自然语言 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 拆分 | 队长列清交付物 | 确认任务相互独立 |
| 启动 | 核查子会话 | 缺回报时查提供方 |
| 交接 | 核对责任人和尝试 | 暂停项先查原成果 |
| 评审 | 另派成员复核 | 队长验收证据 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 准备 | 宿主适配成本未知 | 核对接口 | 耗时未测 |
| 并行 | 多成员调用费未知 | 协调和审阅 | 视并发量而定 |
| 失败 | 备用模型支出未知 | 检查历史后再派 | 恢复耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 交接 | 可还原旧尝试 | 是否完全避免重复 |
| 评审 | 能检查同一负责人 | 意见是否可靠 |

> **思考**：团队界面出现时提供方可能还未验证，已读也不能证明成员完成工作。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：失败恢复保留原任务尝试，评审还会检查负责人与被评对象，便于查清责任。[Q02](#research-q02) [Q03](#research-q03)

新版激活接口按能力适配，备用模型仅在满足条件时切换，部署应记录实际模型。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

团队界面出现时提供方可能还未验证，已读也不能证明成员完成工作。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

先选可独立核验的两个小任务，核对成员与回报。协调成本高于等待收益时恢复串行。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查启动、调度、邮箱与独立评审条件，未运行多成员会话。

- 已检查：作者 README、包清单、源码路径 README.md、src/index.ts、src/harness-compat.ts、src/scheduler.ts、src/mailbox.ts、src/quality-gates.ts、src/members.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：限成员启动、失败恢复和任务归属，未验证全部宿主矩阵。
- 下一步：比对成员会话、任务尝试、邮箱和最终差异，独立复查评审意见。

**分析版本**

- **仓库**：[NanmiCoder/dsh-agent-teams](https://github.com/NanmiCoder/dsh-agent-teams)
- **版本号**：0.1.34（[固定提交 1a75e07](https://github.com/NanmiCoder/dsh-agent-teams/tree/1a75e07e5e287632e53bfe7c2427933b441ed323)）
- **版本日期**：2026-12-14（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

把尝试编号、签收和成果并列，检验能否减少重复派工及复核时间。[Q04](#research-q04)

比对成员会话、任务尝试、邮箱和最终差异，独立复查评审意见。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 78 | 21324 | 18828 | 1186 | — |
| .md | source | 223 | 29836 | — | — | 466127 |
| .md | example | 44 | 3998 | — | — | 39474 |
| .mjs | test | 53 | 10600 | 9326 | 571 | — |
| .mjs | example | 28 | 2675 | 2471 | 123 | — |
| .ts | example | 2 | 136 | 100 | 26 | — |
| .js | source | 50 | 27578 | 24508 | 3110 | — |
| .ts | source | 36 | 19958 | 15779 | 3135 | — |
| .tsx | source | 13 | 5124 | 4689 | 194 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-17），可前往 [GitHub Issues](https://github.com/NanmiCoder/dsh-agent-teams/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：并行实现和独立评审时，队长如何判断成员已启动、工作已交接且结论可信？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 团队面板能打开，成员就一定能接单吗？

**研究主题**：场景与需求、依赖、兼容与流程、功能与机制

#### 完整回答

对可拆成实现和复核的任务，队长先通过自然语言或可选命令组织成员。插件先登记工具，等首次创建成员才验证提供方。兼容层优先读可持续运行标志，旧接口则查准备方法，支持托管激活时按宿主能力调整请求。作者把查看团队入口指向会话标题或回复卡片，面板可见后仍应核对真实子会话和首次回报。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:29-29](https://github.com/NanmiCoder/dsh-agent-teams/blob/1a75e07e5e287632e53bfe7c2427933b441ed323/README.md#L29-L29)

作者推荐宿主版本

```text
Requires DeepSeek Harness `>= 0.1.2-alpha.2` (recommended: **`0.2.2-rc.5`**). See the [tested host matrix](https://github.com/NanmiCoder/dsh-agent-teams/blob/main/compatibility.json) and [latest release notes](https://github.com/NanmiCoder/dsh-agent-teams/releases/latest).
```

**依据 2 · 作者声明**：[README.md:69-69](https://github.com/NanmiCoder/dsh-agent-teams/blob/1a75e07e5e287632e53bfe7c2427933b441ed323/README.md#L69-L69)

作者说明入口

```text
3. **Track live** — click **View team** in the chat header or reply card to open **Team collaboration** on the right. Select **Team console** at the top of the panel to browse other workspaces and archived teams. Closing the tab keeps the team running.
```

**依据 3 · 源码核查**：[src/index.ts:219-248](https://github.com/NanmiCoder/dsh-agent-teams/blob/1a75e07e5e287632e53bfe7c2427933b441ed323/src/index.ts#L219-L248)

能力核验时机及可选命令

<details>
<summary>查看原文（30行）</summary>

```text
  // Provider registration is a sibling plugin's effect (`subagent-spawn` /
  // `subagent-fork` rows), which can land after this mount under the Loader's
  // concurrent activation — so capability validation happens at the first
  // member spawn (`spawnMember`), the earliest point the provider list is
  // settled, rather than here.

  const agentTeamsRuntime = registerAgentTeamsTools(ctx, resolved)
  installTeamCapabilities(ctx, {
    stateDir: resolved.stateDir,
    isPendingMember: agentTeamsRuntime.isPendingMember,
    order: config.promptSectionOrder,
    // Keep the bounded profile directory available without extra tool calls.
    // installTeamCapabilities snapshots this once; no business state rewrites it.
    captainPrompt: () => usageSectionText(TEAM_TOOL_NAMES.join(', '), formatProfilesForPrompt(config.profiles)),
  })

  // Deterministic activation surfaces: the closed-namespace `/agent-teams`
  // host command (surfaces in the Web GUI slash menu via the Harness
  // ui-commands client) and the plain-text gesture boundary for surfaces
  // without command adjudication (headless CLI). Both default on; a profile
  // can disable them to keep the natural-language trigger exclusive.
  //
  // `commands` is registered lazily (not a required inject): it ships in the
  // base bundle of every standard profile, but a minimal composition that
  // omits the command registry keeps the plugin fully functional — the fiber
  // never pends on it and simply never gains the slash command.
  if (config.slashCommand ?? true) {
    ctx.inject(['commands'], (commandCtx) => {
      registerAgentTeamsCommand(commandCtx, () => config.profiles ?? {})
    })
```

</details>

**依据 4 · 源码核查**：[src/harness-compat.ts:148-168](https://github.com/NanmiCoder/dsh-agent-teams/blob/1a75e07e5e287632e53bfe7c2427933b441ed323/src/harness-compat.ts#L148-L168)

新旧能力判断与激活请求

<details>
<summary>查看原文（21行）</summary>

```text
/** Harness 0.3 moved child preparation into the manager. Older providers supply the hook. */
export function supportsContinuableMembers(provider: object): boolean {
  if ('continuable' in provider) return provider.continuable === true
  return 'prepareContinuable' in provider && typeof provider.prepareContinuable === 'function'
}

export function usesManagedActivations(runtime: Context['subagents']): boolean {
  return typeof (runtime as unknown as CreationBoundary).startActivation === 'function'
}

export async function startMember(runtime: Context['subagents'], spec: MemberStartSpec): Promise<{ childId: SessionId }> {
  const host = runtime as unknown as CreationBoundary
  if (typeof host.startActivation === 'function') {
    const { persona: _persona, toolFilter: _filter, ...request } = spec.request
    const activation = await Reflect.apply(host.startActivation, runtime, [treeBoundary(runtime) === undefined
      ? { ...spec, request, delivery: 'parent' }
      : { provider: spec.provider, label: spec.label, ...request, signal: spec.signal, delivery: 'parent' }]) as { childId: SessionId; result: Promise<unknown> }
    // Preserve native settlement as the missing-report/error fallback on both
    // fresh and resumed activations. mailbox.ts deduplicates successful reports.
    void activation.result.catch(() => undefined)
    return activation
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 交接中断时，为何不能立即再派一人？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

恢复已有工作的投递失败时，调度器恢复原状态、责任人、尝试编号和结果，并保留暂停标记。另一分支则退回待办。邮箱在进入步骤时重新核对接收人和消息有效性，丢弃失效消息后才确认。队长分支还可能共享已读记录。应先核对当前责任人、尝试和实际成果，签收本身无法说明工作完成。

#### 证据与依据

**依据 1 · 源码核查**：[src/scheduler.ts:485-506](https://github.com/NanmiCoder/dsh-agent-teams/blob/1a75e07e5e287632e53bfe7c2427933b441ed323/src/scheduler.ts#L485-L506)

恢复与普通投递的不同回滚

<details>
<summary>查看原文（22行）</summary>

```text
          if (ticket.recoveredOwned && ticket.previousStatus !== undefined && ticket.previousAttemptId !== undefined) {
            // Recovery delivery failed. Restore the durable generation instead
            // of returning it to pending, then keep it parked so later status
            // kicks cannot spend an unbounded sequence of fresh attempts.
            task.status = ticket.previousStatus
            task.assignee = ticket.previousAssignee
            task.attempt = ticket.previousAttempt
            task.attemptId = ticket.previousAttemptId
            Object.assign(task, ticket.previousResult)
            parkedAttempts.set(ticket.memberId, ticket.previousAttemptId)
          } else {
            task.status = 'pending'
            task.assignee = ticket.previousAssignee
            task.attemptId = undefined
            parkedAttempts.delete(ticket.memberId)
          }
          task.handoffId = undefined
          task.reassigning = false
          task.updatedAt = Date.now()
          const currentMember = fresh.members.find(candidate => candidate.name === ticket.memberName)
          if (currentMember !== undefined && currentMember.status !== 'removed') currentMember.status = 'idle'
          await writeTeam(stateRoot, fresh)
```

</details>

**依据 2 · 源码核查**：[src/mailbox.ts:130-145](https://github.com/NanmiCoder/dsh-agent-teams/blob/1a75e07e5e287632e53bfe7c2427933b441ed323/src/mailbox.ts#L130-L145)

队长收件、过滤与确认

<details>
<summary>查看原文（16行）</summary>

```text
          const team = await readTeam(root, receipt.teamId)
          if (team === undefined) return
          // Captain mail is admitted for any lead session of the team: after a
          // fork the human reads it in the fork while members still address the
          // recorded captain. Acknowledging marks it read for both.
          const isCaptainRecipient = receipt.recipient === CAPTAIN_KEY
            && await sessionLeadsTeamAsync(ctx, team, payload.agent.id)
          const recipientId = receipt.recipient === CAPTAIN_KEY ? team.captainSessionId
            : team.members.find(member => member.name === receipt.recipient && member.status !== 'removed' && member.stopping !== true)?.id
          if (!isCaptainRecipient && recipientId !== payload.agent.id) return
          const selected = (await readMailbox(root, team.id, receipt.recipient)).filter(message => batch.ids.has(message.id))
          const current = selected.filter(message => message.readAt === undefined && isCurrentMail(team, message))
          await discardMailboxMessages(root, team.id, receipt.recipient, selected.filter(message => !isCurrentMail(team, message)).map(message => message.id))
          await acknowledgeMailbox(root, team.id, receipt.recipient, current.map(message => message.id))
          batch.current = new Map(current.map(message => [message.id, message]))
        })
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何判定评审独立，失败后又是谁在处理？

**研究主题**：工程质量与复用、缺陷与关键质疑、功能与机制

#### 完整回答

创建评审时必须指向已有实现或修复任务，指定同一负责人会报错。独立性检查针对分工，不能证明两个结论真正独立。成员选择备用模型还需有配置、符合失败类型且未切换过。队长应留意实际使用的模型、费用和意见依据，再决定是否采纳。

#### 证据与依据

**依据 1 · 源码核查**：[src/quality-gates.ts:227-235](https://github.com/NanmiCoder/dsh-agent-teams/blob/1a75e07e5e287632e53bfe7c2427933b441ed323/src/quality-gates.ts#L227-L235)

同负责人判断

```text
export function reviewAssigneeError(
  tasks: readonly TeamTask[],
  reviewedTaskId: string | undefined,
  assignee: string | undefined,
): string | undefined {
  if (!nonemptyString(reviewedTaskId) || !nonemptyString(assignee)) return undefined
  const reviewed = tasks.find((item) => item.id === reviewedTaskId)
  if (reviewed?.assignee !== assignee) return undefined
  return `review assignee "${assignee}" owns reviewed task "${reviewedTaskId}"; assign an independent reviewer`
```

**依据 2 · 源码核查**：[src/quality-gates.ts:432-446](https://github.com/NanmiCoder/dsh-agent-teams/blob/1a75e07e5e287632e53bfe7c2427933b441ed323/src/quality-gates.ts#L432-L446)

评审对象限制

<details>
<summary>查看原文（15行）</summary>

```text
  if (kind === 'review') {
    if (!nonemptyString(input.reviewedTaskId)) {
      return { ok: false, error: 'review tasks require reviewedTaskId' }
    }
    const reviewed = team.tasks.find((item) => item.id === input.reviewedTaskId)
    if (reviewed === undefined) {
      return { ok: false, error: `reviewed task "${input.reviewedTaskId}" does not exist` }
    }
    const reviewedKind = taskKindOf(reviewed)
    if (reviewedKind !== 'implementation' && reviewedKind !== 'repair') {
      return { ok: false, error: `reviewed task "${input.reviewedTaskId}" must be implementation or repair, got ${reviewedKind}` }
    }
    const independenceError = reviewAssigneeError(team.tasks, input.reviewedTaskId, input.assignee)
    if (independenceError !== undefined) return { ok: false, error: independenceError }
  }
```

</details>

**依据 3 · 源码核查**：[src/members.ts:213-220](https://github.com/NanmiCoder/dsh-agent-teams/blob/1a75e07e5e287632e53bfe7c2427933b441ed323/src/members.ts#L213-L220)

切换前置条件

```text
  fallback: { provider: string; model: string } | undefined,
  failureCode: string,
  alreadySwitched: boolean,
): { retry: boolean; switched: boolean; selection: { provider: string; model: string } } {
  if (alreadySwitched || fallback === undefined || !isFallbackFailureCode(failureCode)) {
    return { retry: false, switched: alreadySwitched, selection: current }
  }
  return { retry: true, switched: true, selection: fallback }
```

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时并行值得额外模型调用？

**研究主题**：效果与总成本、采用判断、贡献与相对优势、新假设与验证

#### 完整回答

工作可独立拆分且需要交叉检查时，持久记录比口头交接更容易还原责任。短任务则可能被成员启动、等待和队长整合拖慢。可在交接卡上并列显示尝试编号、签收和成果，对照串行组统计重复实现次数、总调用支出和队长复核时间。若节省的等待抵不过重复劳动，改回串行。

#### 证据与依据

**依据 1 · 源码核查**：[src/scheduler.ts:519-533](https://github.com/NanmiCoder/dsh-agent-teams/blob/1a75e07e5e287632e53bfe7c2427933b441ed323/src/scheduler.ts#L519-L533)

通知携带尝试归属

<details>
<summary>查看原文（15行）</summary>

```text
      if (owned?.attemptId === undefined || owned.attemptId !== parkedAttempts.get(agent.id)
        || owned.reassigning === true) return
      // Mail history, not the process-local park marker, dedupes notices
      // across acknowledgement, re-parking and scheduler replacement.
      const id = `parked-attempt:${JSON.stringify([current.id, owned.id, owned.attemptId])}`
      const inbox = await readMailbox(stateRoot, fresh.id, CAPTAIN_KEY)
      if (inbox.some(item => item.id === id)) return
      const content = `Member "${current.name}" is idle with open task ${owned.id}`
        + ` (attempt ${owned.attempt ?? 1}, attempt_id ${owned.attemptId}).`
        + ' Scheduling is parked; use agent_teams_reassign_task to resume.'
      const message: TeamMessage = {
        ...createMessage(current.name, CAPTAIN_KEY, content),
        id,
        sourceTaskId: owned.id,
        sourceAttemptId: owned.attemptId,
```

</details>

**依据 2 · 源码核查**：[src/mailbox.ts:139-145](https://github.com/NanmiCoder/dsh-agent-teams/blob/1a75e07e5e287632e53bfe7c2427933b441ed323/src/mailbox.ts#L139-L145)

接收与签收

```text
          if (!isCaptainRecipient && recipientId !== payload.agent.id) return
          const selected = (await readMailbox(root, team.id, receipt.recipient)).filter(message => batch.ids.has(message.id))
          const current = selected.filter(message => message.readAt === undefined && isCurrentMail(team, message))
          await discardMailboxMessages(root, team.id, receipt.recipient, selected.filter(message => !isCurrentMail(team, message)).map(message => message.id))
          await acknowledgeMailbox(root, team.id, receipt.recipient, current.map(message => message.id))
          batch.current = new Map(current.map(message => [message.id, message]))
        })
```

**依据 3 · 源码核查**：[src/harness-compat.ts:158-168](https://github.com/NanmiCoder/dsh-agent-teams/blob/1a75e07e5e287632e53bfe7c2427933b441ed323/src/harness-compat.ts#L158-L168)

成员运行资源

<details>
<summary>查看原文（11行）</summary>

```text
export async function startMember(runtime: Context['subagents'], spec: MemberStartSpec): Promise<{ childId: SessionId }> {
  const host = runtime as unknown as CreationBoundary
  if (typeof host.startActivation === 'function') {
    const { persona: _persona, toolFilter: _filter, ...request } = spec.request
    const activation = await Reflect.apply(host.startActivation, runtime, [treeBoundary(runtime) === undefined
      ? { ...spec, request, delivery: 'parent' }
      : { provider: spec.provider, label: spec.label, ...request, signal: spec.signal, delivery: 'parent' }]) as { childId: SessionId; result: Promise<unknown> }
    // Preserve native settlement as the missing-report/error fallback on both
    // fresh and resumed activations. mailbox.ts deduplicates successful reports.
    void activation.result.catch(() => undefined)
    return activation
```

</details>

#### 缺口

- 没有实测团队耗时与模型用量
  **影响**：无法保证并行提速
  **进一步探讨**：对等规模任务记录总等待、成本和返工

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
