# DSH Agent Teams

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[770f87b](https://github.com/NanmiCoder/dsh-agent-teams/tree/770f87b6063efdc03b418e78a296046fbc6eaa63)

<!-- BEGIN META -->
[![GitHub ★ 3,441](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3%2C441&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/NanmiCoder/dsh-agent-teams) [![npm 30d 71,495](https://img.shields.io/static/v1?label=npm+30d&message=71%2C495&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@nanmicoder/dsh-agent-teams) [![最新发布 2026-12-14](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-14&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@nanmicoder/dsh-agent-teams)
<!-- END META -->

> **功能**：在一个 DSH 会话中组织多个成员，分配任务并协调评审。

> **亮点**：[Q02](#research-q02) 恢复投递失败时保留原尝试并暂停，让队长查明责任再决定是否重派。

> **主要限制**：[Q03](#research-q03) 不同成员名可以阻止直接自评，怎样确认评审确实发现了问题？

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
  - [Q01 · 有面板就能派给成员吗？](#detail-section-11)
  - [Q02 · 失败后如何避免重复派发？](#detail-section-12)
  - [Q03 · 独立复核是否足以放行？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：队长希望并行处理独立模块，交叉检查后再整合。

在多个会话人工转发任务，靠聊天记录判断进度。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

|能力|主要用途|使用条件与边界|
|---|---|---|
|团队工具|分派成员任务|提供方须支持持续会话|
|会话控件|查看团队状态|已读不等于交付|

#### 启动与依赖

|依赖或条件|是否必需|用途|缺失或不满足时|
|---|---|---|---|
|宿主工具、模型、智能体和提示服务|是|加载团队功能|无法注册|
|可持续对话的提供方|创建成员需要|维持成员会话|创建报错|

#### 启动步骤

|步骤|执行者与动作|成功判据或失败处理|
|---|---|---|
|准备|团队核对提供方和许可文件|确认采用条件|
|加载|队长创建测试成员|检查能力报错|
|执行|给两个模块分配任务|核对编号|
|验收|交叉检查产物|没有产物不放行|

#### 成本

|阶段|现金与资源成本|人工与时间投入|已知条件与未知项|
|---|---|---|---|
|首次使用|模型配置费用未知|核对提供方|时间未测|
|持续使用|多成员账单未知|比对产物|受任务耦合影响|
|失败恢复|重派可能追加调用|查看暂停尝试|返工量未知|

#### 效果

|效果项|当前证据支持|尚不能确定|
|---|---|---|
|派工恢复|还原原编号|真实中断恢复率|
|评审分配|排除同名负责人|缺陷检出率|

> **思考**：[Q03](#research-q03) 不同成员名可以阻止直接自评，怎样确认评审确实发现了问题？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q02](#research-q02) 恢复投递失败时保留原尝试并暂停，让队长查明责任再决定是否重派。

恢复分支先检查尝试编号，能防迟到事件覆盖新任务。暂停仍需要队长介入。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 不同成员名可以阻止直接自评，怎样确认评审确实发现了问题？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 用可独立核验的模块做对照，队长按产物验收，协调耗时过长就切回串行。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

恢复与分派规则有源码依据，节时和评审效果待测。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、lib/index.js、src/client/index.tsx、src/members.ts、src/scheduler.ts、src/mailbox.ts、src/quality-gates.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查成员准入、派发恢复和评审归属，不代表真实多模型并行验证。
- 下一步：比较串行和并行评审发现已知缺陷的比例及单次交付账单。

**分析版本**

- **仓库**：[NanmiCoder/dsh-agent-teams](https://github.com/NanmiCoder/dsh-agent-teams)
- **版本号**：0.1.34（[固定提交 770f87b](https://github.com/NanmiCoder/dsh-agent-teams/tree/770f87b6063efdc03b418e78a296046fbc6eaa63)）
- **版本日期**：2026-12-22（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 可把尝试编号、签收与产物并列展示，检查是否减少漏检和重复派工。

比较串行和并行评审发现已知缺陷的比例及单次交付账单。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 78 | 21324 | 18828 | 1186 | — |
| .md | source | 223 | 29840 | — | — | 466281 |
| .md | example | 44 | 3998 | — | — | 39474 |
| .mjs | test | 53 | 10600 | 9326 | 571 | — |
| .mjs | example | 28 | 2675 | 2471 | 123 | — |
| .ts | example | 2 | 136 | 100 | 26 | — |
| .js | source | 50 | 27578 | 24508 | 3110 | — |
| .ts | source | 36 | 19958 | 15779 | 3135 | — |
| .tsx | source | 13 | 5124 | 4689 | 194 | — |

</details>

**活跃度**

[![Issue 未关闭 61](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=61&color=737b86&logo=github)](https://github.com/NanmiCoder/dsh-agent-teams/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 16](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=16&color=737b86&logo=github)](https://github.com/NanmiCoder/dsh-agent-teams/issues?q=is%3Aissue+created%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z)

暂未获取：近30天关闭。

统计日期：2026-12-23。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：团队队长如何分辨派工成功、消息已读和独立复核完成？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 有面板就能派给成员吗？

**研究主题**：场景与需求、依赖、兼容与流程、功能与机制

#### 完整回答

队长希望把两个独立模块交给不同成员。客户端可以先挂上会话控件，宿主也已注册团队工具，但首次创建成员还要找到提供方并检查能否持续对话。旧式运行时还需角色与工具过滤能力；失败时应先核对提供方配置。分发包将许可说明指向 LICENSE，并包含 LICENSE-MIT，团队引入前还应核对适用文本。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:7-16](https://github.com/NanmiCoder/dsh-agent-teams/blob/770f87b6063efdc03b418e78a296046fbc6eaa63/package.json#L7-L16)

两端入口。

<details>
<summary>查看原文（10行）</summary>

```text
  "main": "lib/index.js",
  "types": "lib/types/index.d.ts",
  "exports": {
    ".": {
      "types": "./lib/types/index.d.ts",
      "default": "./lib/index.js"
    },
    "./client": {
      "types": "./lib/types/client/index.d.ts",
      "default": "./lib/client.js"
```

</details>

**依据 2 · 源码核查**：[package.json:75-79](https://github.com/NanmiCoder/dsh-agent-teams/blob/770f87b6063efdc03b418e78a296046fbc6eaa63/package.json#L75-L79)

补丁声明。

```text
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
```

**依据 3 · 源码核查**：[cordis.patch.yml:11-15](https://github.com/NanmiCoder/dsh-agent-teams/blob/770f87b6063efdc03b418e78a296046fbc6eaa63/cordis.patch.yml#L11-L15)

装入团队插件。

```text
    - id: agent-teams
      # Node-resolvable package name — must stay in sync with package.json
      # `name`. Quoted because `@` is a reserved indicator in YAML and cannot
      # open a plain scalar.
      name: '@nanmicoder/dsh-agent-teams'
```

**依据 4 · 源码核查**：[package.json:30-41](https://github.com/NanmiCoder/dsh-agent-teams/blob/770f87b6063efdc03b418e78a296046fbc6eaa63/package.json#L30-L41)

许可文件与标记。

<details>
<summary>查看原文（12行）</summary>

```text
    "release-notes",
    "LICENSE",
    "LICENSE-MIT",
    "README.md",
    "README_ZH.md",
    "compatibility.json",
    "scripts/doctor.mjs",
    "scripts/compatibility.mjs",
    "pnpm-workspace.yaml",
    "scripts/legacy-session-source-repair.mjs"
  ],
  "license": "SEE LICENSE IN LICENSE",
```

</details>

**依据 5 · 源码核查**：[lib/index.js:44-44](https://github.com/NanmiCoder/dsh-agent-teams/blob/770f87b6063efdc03b418e78a296046fbc6eaa63/lib/index.js#L44-L44)

必需服务。

```text
export const inject = ['tools', 'llm', 'subagents', 'systemPrompt', 'agents'];
```

**依据 6 · 源码核查**：[lib/index.js:134-145](https://github.com/NanmiCoder/dsh-agent-teams/blob/770f87b6063efdc03b418e78a296046fbc6eaa63/lib/index.js#L134-L145)

注册与验证时机。

<details>
<summary>查看原文（12行）</summary>

```text
        toolPolicies: parseToolPolicies(config.toolPolicies),
    };
    // Provider registration is a sibling plugin's effect (`subagent-spawn` /
    // `subagent-fork` rows), which can land after this mount under the Loader's
    // concurrent activation — so capability validation happens at the first
    // member spawn (`spawnMember`), the earliest point the provider list is
    // settled, rather than here.
    const agentTeamsRuntime = registerAgentTeamsTools(ctx, resolved);
    installTeamCapabilities(ctx, {
        stateDir: resolved.stateDir,
        isPendingMember: agentTeamsRuntime.isPendingMember,
        order: config.promptSectionOrder,
```

</details>

**依据 7 · 源码核查**：[src/client/index.tsx:159-166](https://github.com/NanmiCoder/dsh-agent-teams/blob/770f87b6063efdc03b418e78a296046fbc6eaa63/src/client/index.tsx#L159-L166)

会话界面。

```text
    native.slots.inject('conversation.session.header.actions', () => native.slots.register({
      name: 'conversation.session.header.actions', id: 'agent-teams-entry', order: 50,
      locale: AGENT_TEAMS_LOCALE_NAMESPACE,
    }, TeamChatEntry))
    native.slots.inject('conversation.chat.turnTail', () => native.slots.register({
      name: 'conversation.chat.turnTail', id: 'agent-teams-summary', order: 50,
      locale: AGENT_TEAMS_LOCALE_NAMESPACE,
      inject: () => ({ openMember }),
```

**依据 8 · 源码核查**：[src/members.ts:1190-1206](https://github.com/NanmiCoder/dsh-agent-teams/blob/770f87b6063efdc03b418e78a296046fbc6eaa63/src/members.ts#L1190-L1206)

成员提供方检查。

<details>
<summary>查看原文（17行）</summary>

```text
  if (provider === undefined) {
    const listed = availableSubagentProviders(ctx.subagents)
    throw new Error(
      `agent-teams: no subagent provider "${config.provider}" is registered`
      + `${listed.length > 0 ? ` (available: ${listed.join(', ')})` : ''} — `
      + 'check that the subagent provider row (e.g. subagent-spawn) is mounted in the composition',
    )
  }
  if (!supportsContinuableMembers(provider)) {
    throw new Error(`agent-teams: provider "${config.provider}" does not support continuable members`)
  }
  const legacyCapabilities = provider.capabilities as unknown as { persona?: boolean; toolFilter?: boolean }
  if (!usesManagedActivations(ctx.subagents) && !legacyCapabilities.persona) {
    throw new Error(`agent-teams: provider "${config.provider}" cannot apply a member persona`)
  }
  if (!usesManagedActivations(ctx.subagents) && !legacyCapabilities.toolFilter) {
    throw new Error(`agent-teams: provider "${config.provider}" cannot restrict captain-only tools for members`)
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 失败后如何避免重复派发？

**研究主题**：工程质量与复用、贡献与相对优势

#### 完整回答

相比按聊天记录重新分派，调度器会加锁并核对任务的尝试标识，避免迟到的失败覆盖较新的尝试。恢复既有任务时如果投递失败，会还原原负责人、结果和编号并暂停；普通失败则回到待处理。暂停避免无穷重派，但要由队长识别并介入。邮箱确认只覆盖匹配当前收件人与代际的消息，不代表对应文件已提交。

#### 证据与依据

**依据 1 · 源码核查**：[src/scheduler.ts:480-502](https://github.com/NanmiCoder/dsh-agent-teams/blob/770f87b6063efdc03b418e78a296046fbc6eaa63/src/scheduler.ts#L480-L502)

恢复失败与普通失败。

<details>
<summary>查看原文（23行）</summary>

```text
        await withTeamLock(teamLockKey(stateRoot, team.id), async () => {
          const fresh = await readTeam(stateRoot, team!.id)
          if (fresh === undefined) return
          const task = fresh.tasks.find(candidate => candidate.id === ticket.taskId)
          if (task?.attemptId !== ticket.attemptId) return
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
```

</details>

**依据 2 · 源码核查**：[src/scheduler.ts:523-530](https://github.com/NanmiCoder/dsh-agent-teams/blob/770f87b6063efdc03b418e78a296046fbc6eaa63/src/scheduler.ts#L523-L530)

通知队长重派。

```text
      const id = `parked-attempt:${JSON.stringify([current.id, owned.id, owned.attemptId])}`
      const inbox = await readMailbox(stateRoot, fresh.id, CAPTAIN_KEY)
      if (inbox.some(item => item.id === id)) return
      const content = `Member "${current.name}" is idle with open task ${owned.id}`
        + ` (attempt ${owned.attempt ?? 1}, attempt_id ${owned.attemptId}).`
        + ' Scheduling is parked; use agent_teams_reassign_task to resume.'
      const message: TeamMessage = {
        ...createMessage(current.name, CAPTAIN_KEY, content),
```

**依据 3 · 源码核查**：[src/mailbox.ts:135-144](https://github.com/NanmiCoder/dsh-agent-teams/blob/770f87b6063efdc03b418e78a296046fbc6eaa63/src/mailbox.ts#L135-L144)

按当前代际标已读。

<details>
<summary>查看原文（10行）</summary>

```text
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
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 独立复核是否足以放行？

**研究主题**：缺陷与关键质疑、采用判断、效果与总成本、新假设与验证

#### 完整回答

不能仅靠换人放行。创建评审任务时检查被评任务类型和负责人，调度候选也排除同名负责人。这能减少自己评自己的情况，但不能判断两名成员是否重复相同盲点。可在队长核验单并列尝试号、签收和产物位置，用含已知缺陷的两个样例模块与串行评审对照，比较漏检、重复派发和模型花费；协调更慢且漏检不降时恢复串行。

#### 证据与依据

**依据 1 · 源码核查**：[src/quality-gates.ts:227-236](https://github.com/NanmiCoder/dsh-agent-teams/blob/770f87b6063efdc03b418e78a296046fbc6eaa63/src/quality-gates.ts#L227-L236)

按成员名检查归属。

<details>
<summary>查看原文（10行）</summary>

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
}
```

</details>

**依据 2 · 源码核查**：[src/quality-gates.ts:440-446](https://github.com/NanmiCoder/dsh-agent-teams/blob/770f87b6063efdc03b418e78a296046fbc6eaa63/src/quality-gates.ts#L440-L446)

创建评审时拒绝冲突。

```text
    const reviewedKind = taskKindOf(reviewed)
    if (reviewedKind !== 'implementation' && reviewedKind !== 'repair') {
      return { ok: false, error: `reviewed task "${input.reviewedTaskId}" must be implementation or repair, got ${reviewedKind}` }
    }
    const independenceError = reviewAssigneeError(team.tasks, input.reviewedTaskId, input.assignee)
    if (independenceError !== undefined) return { ok: false, error: independenceError }
  }
```

**依据 3 · 源码核查**：[src/scheduler.ts:214-220](https://github.com/NanmiCoder/dsh-agent-teams/blob/770f87b6063efdc03b418e78a296046fbc6eaa63/src/scheduler.ts#L214-L220)

任务选择也过滤。

```text
function nextReadyTask(tasks: readonly TeamTask[], memberName: string): TeamTask | undefined {
  const ready = tasks.filter(task => task.status === 'pending'
    && task.reassigning !== true
    && unsatisfiedDependencies([...tasks], task.dependencies).length === 0
    && (task.kind !== 'review' || reviewAssigneeError(tasks, task.reviewedTaskId, memberName) === undefined))
  return ready.find(task => task.assignee === memberName)
    ?? ready.find(task => task.assignee === undefined)
```

#### 缺口

- 缺少同样任务的串行基准与评审命中率。
  **影响**：不能断言并行省时。
  **进一步探讨**：记录从派工到核对产物的时间和总调用账单。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
