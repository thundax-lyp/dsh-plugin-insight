# DSH AgentTeams

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[d80316b](https://github.com/NanmiCoder/dsh-agent-teams/tree/d80316b23d37be49a8521108a20855086a128a3d)

<!-- BEGIN META -->
[![GitHub ★ 3,157](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3%2C157&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/NanmiCoder/dsh-agent-teams) [![npm 30d 57,071](https://img.shields.io/static/v1?label=npm+30d&message=57%2C071&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@nanmicoder/dsh-agent-teams) [![最新发布 2026-11-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@nanmicoder/dsh-agent-teams)
<!-- END META -->

> **功能**：为 DSH 提供任务依赖、团队成员、邮箱、调度、恢复和交付证据，适合先观察分工及任务状态。

> **亮点**：[Q01](#research-q01) 停放与当前尝试绑定，成员临时处理指导仍保留停放，提醒按尝试身份持久去重。

> **主要限制**：[Q02](#research-q02) 邮箱留痕与宿主会话接收会分别变化，旧宿主使用兼容读取。验收必须实际核对提醒、重派和是否仍有活跃工作。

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
  - [Q01 · 成员补看队长指导后任务会自动重派吗？](#detail-section-11)
  - [Q02 · 队长提醒与宿主会话读取如何降级？](#detail-section-12)
  - [Q03 · 只读试用需要什么准备和退出核验？](#detail-section-13)
  - [Q04 · 并行是否节省两条独立核查的时间？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护者想在可丢弃工作区分派两条独立的只读核查，并在成员空闲时判断是否要重派。

单会话串行任务最容易直接核对，两条独立任务的团队方式能显示不同归属，但多一次协调和恢复。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 作用 |
| --- | --- |
| 任务调度 | 按任务和尝试分派、停放及重派。 |
| 队长邮箱 | 记录停放提醒及投递状态。 |

**流程与依赖**

| 依赖 | 用途 | 失败时 |
| --- | --- | --- |
| 匹配的 DSH Agent、会话与工具注册表 | 注册和分派 | 退回原生任务 |
| 可弃 workspace 与只读预设 | 存任务并限制访问 | 终止试用 |

| 步骤 | 动作 | 验收 |
| --- | --- | --- |
| 准备 | 两条有已知证据的核查 | 范围与合格判据清楚 |
| 暂停 | 让成员停放并给一条澄清 | 同一 attempt 没重派 |
| 退出 | 核实际成员与邮箱 | 无活跃工作 |

**效果与成本**

| 阶段 | 资源和人工 | 未知 |
| --- | --- | --- |
| 初用 | 配置只读预设、任务依赖 | 准备时长 |
| 运行 | 模型、提示及证据复核 | 重复成本 |
| 退出 | 核对停止和保存轨迹 | 清理时长 |

| 效果 | 机制 | 未知 |
| --- | --- | --- |
| 独立分工 | 任务身份与依赖 | 吞吐收益 |
| 恢复追溯 | 邮箱和 attempt | 真实送达率 |

> **思考**：[Q02](#research-q02) 邮箱留痕与宿主会话接收会分别变化，旧宿主使用兼容读取。验收必须实际核对提醒、重派和是否仍有活跃工作。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 停放与当前尝试绑定，成员临时处理指导仍保留停放，提醒按尝试身份持久去重。

任务按 attempt 标记；当前尝试留有未完任务时保持停放，队长收到持久邮箱提示。兼容层可分批扫描子会话自有事件。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 邮箱留痕与宿主会话接收会分别变化，旧宿主使用兼容读取。验收必须实际核对提醒、重派和是否仍有活跃工作。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 仅用临时工作区和无写入的预设核查两条相互独立任务，重点验证暂停、指导、提示与明确重派。退回时先确认每个成员都已停止，再结束团队。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码与研究边界已核对。实际宿主运行、收益和目标环境兼容性待验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/index.ts、src/scheduler.ts、src/harness-compat.ts、src/tools.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：静态源码。未测重启、通知恢复和较长会话的表现。
- 下一步：用已知答案对照并核每次提醒和证据归属。

**分析版本**

- **仓库**：[NanmiCoder/dsh-agent-teams](https://github.com/NanmiCoder/dsh-agent-teams)
- **版本号**：0.1.31（[固定提交 d80316b](https://github.com/NanmiCoder/dsh-agent-teams/tree/d80316b23d37be49a8521108a20855086a128a3d)）
- **版本日期**：2026-11-19（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 以两条已知结果的只读任务比较串行和团队方式的耗时、重复执行及证据归属。

用已知答案对照并核每次提醒和证据归属。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 74 | 20319 | 17963 | 1109 | — |
| .md | source | 220 | 30120 | — | — | 469503 |
| .md | example | 44 | 3998 | — | — | 39474 |
| .mjs | test | 46 | 7349 | 6416 | 455 | — |
| .mjs | example | 27 | 2165 | 2032 | 90 | — |
| .ts | example | 2 | 136 | 100 | 26 | — |
| .js | source | 40 | 18764 | 16299 | 2488 | — |
| .ts | source | 32 | 14971 | 11564 | 2627 | — |
| .tsx | source | 7 | 2671 | 2404 | 141 | — |

</details>

**活跃度**

[![Issue 未关闭 48](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=48&color=737b86&logo=github)](https://github.com/NanmiCoder/dsh-agent-teams/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 19](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=19&color=737b86&logo=github)](https://github.com/NanmiCoder/dsh-agent-teams/issues?q=is%3Aissue+created%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z) [![近30天关闭 17](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=17&color=737b86&logo=github)](https://github.com/NanmiCoder/dsh-agent-teams/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：更新查验团队调度暂停、队长通知和不同宿主的会话读取边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 成员补看队长指导后任务会自动重派吗？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适用情形是两项可互不等待的本地核查，需要明确哪个成员对什么负责。调度器以未完成任务的当前 attempt 查停放记录，成员短时在处理指导而随后空闲时并不等于明确重派，旧尝试仍保持。提醒在空闲路径继续做调度检查后才选定。相对在一个会话串行整理，团队增加成员和尝试维度，但简单任务可以免除协调。试用应同时记录任务、尝试、成员的活跃状态，避免把同一次暂停误当成新执行。

#### 证据与依据

**依据 1 · 源码核查**：[src/scheduler.ts:365-405](https://github.com/NanmiCoder/dsh-agent-teams/blob/d80316b23d37be49a8521108a20855086a128a3d/src/scheduler.ts#L365-L405)

同一尝试停放判定及恢复。

<details>
<summary>查看原文（41行）</summary>

```text
          // capability. Harness may dispose its AgentHandle after settlement,
          // so registry absence is not evidence that the owner was lost. Keep
          // the marker sticky across later kicks; only a durable attempt that
          // this process has not observed is eligible for one cold recovery.
          const parkedAttemptId = parkedAttempts.get(currentMember.id)
          const recoverOwned = owned !== undefined
            && (owned.attemptId === undefined || owned.attemptId !== parkedAttemptId)
          const task = recoverOwned ? owned : owned === undefined
            ? nextReadyTask(fresh.tasks, currentMember.name)
            : undefined
          if (task === undefined) {
            if (currentMember.status !== 'idle') {
              currentMember.status = 'idle'
              await writeTeam(stateRoot, fresh)
            }
            return undefined
          }
          const previousAssignee = task.assignee
          const previousStatus = recoverOwned ? task.status as 'claimed' | 'in_progress' : undefined
          const previousAttempt = recoverOwned ? task.attempt : undefined
          const previousAttemptId = recoverOwned ? task.attemptId : undefined
          const previousResult = recoverOwned ? {
            output: task.output, verdict: task.verdict, findings: task.findings,
            changedPaths: task.changedPaths, acceptanceResults: task.acceptanceResults, commandsRun: task.commandsRun,
          } : undefined
          const attemptId = beginTaskAttempt(task, currentMember.name)
          // A verdict must be able to say which revision was on disk when it
          // started, so a review that runs while someone else edits the tree
          // cannot later claim to have judged stable bytes (issue #161).
          if (isVerdictKind(taskKindOf(task))) {
            const scope = verdictScopePatterns(fresh, task)
            if (scope.length > 0) task.verdictStartSnapshot = snapshotWorkspacePaths(workspace, scope)
          }
          // A recovered generation is parked before delivery. This makes each
          // (member, attempt) recovery idempotent even if every status poll
          // sees a disposed handle. Fresh pending work remains unparked so a
          // genuinely lost first delivery can be recovered once.
          if (recoverOwned) parkedAttempts.set(currentMember.id, attemptId)
          else parkedAttempts.delete(currentMember.id)
          currentMember.status = 'working'
          await writeTeam(stateRoot, fresh)
```

</details>

**依据 2 · 源码核查**：[src/scheduler.ts:583-601](https://github.com/NanmiCoder/dsh-agent-teams/blob/d80316b23d37be49a8521108a20855086a128a3d/src/scheduler.ts#L583-L601)

指导期间保留停放，空闲后检查提醒。

<details>
<summary>查看原文（19行）</summary>

```text
      const fresh = await readTeam(stateRoot, located.id)
      const current = fresh?.members.find(candidate => candidate.id === agent.id && candidate.status !== 'removed')
      if (fresh === undefined || current === undefined) return
      const next = status === 'running' ? 'working' : 'idle'
      // Guidance can wake the member without replacing its parked attempt.
      if (next === 'idle') {
        const owned = ownedOpenTask(fresh.tasks, current.name)
        if (owned?.attemptId === undefined) parkedAttempts.delete(agent.id)
        else parkedAttempts.set(agent.id, owned.attemptId)
      }
      if (current.status === next) return
      current.status = next
      await writeTeam(stateRoot, fresh)
    })
    if (status === 'idle') {
      await runtime.kickMember(workspace, located.id, member.name)
      // Wait for the member lane before deciding whether its attempt stayed parked.
      await notifyParkedAttempt(stateRoot, located.id, agent)
    }
```

</details>

#### 缺口

- 未运行真实成员和宿主事件。
  **影响**：不能证实任意换代都没有重复。
  **进一步探讨**：以两条只读任务检查同一 attempt 停放及手动重派。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 队长提醒与宿主会话读取如何降级？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

队长提醒保存到持久邮箱，去重键绑定成员、任务和尝试，实际通知在锁外尝试。若找不到接收方，释放投递占用；邮箱记录不证明队长的会话已收到。宿主兼容读取会区分分段事件和旧会话事件，分段方式跳过继承部分，降低把旧父记录当本次发现的风险。验证可使同一尝试经历两次触发，并另外制造一条新尝试，分别查持久记录、队长接收、成员进入运行与最终产出。

#### 证据与依据

**依据 1 · 源码核查**：[src/scheduler.ts:494-541](https://github.com/NanmiCoder/dsh-agent-teams/blob/d80316b23d37be49a8521108a20855086a128a3d/src/scheduler.ts#L494-L541)

停放提示身份、持久去重与接收方投递。

<details>
<summary>查看原文（48行）</summary>

```text
  const notifyParkedAttempt = async (stateRoot: string, teamId: string, agent: Agent): Promise<void> => {
    const prepared = await withTeamLock(teamLockKey(stateRoot, teamId), async () => {
      const fresh = await readTeam(stateRoot, teamId)
      const current = fresh?.members.find(candidate => candidate.id === agent.id && candidate.status !== 'removed')
      if (fresh === undefined || current === undefined || current.status !== 'idle'
        || fresh.halted === true || fresh.phase === 'staged' || current.stopping === true) return
      const owned = ownedOpenTask(fresh.tasks, current.name)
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
        sourceTaskStatus: owned.status,
        deliveryClaimedAt: Date.now(),
      }
      await appendMailbox(stateRoot, fresh.id, CAPTAIN_KEY, message)
      appendTeamEvent(ctx, captainSessionOf(ctx, fresh.captainSessionId, agent.session), 'agent-teams/message-sent', {
        teamId: fresh.id,
        messageId: message.id,
        from: current.name,
        to: CAPTAIN_KEY,
        content: message.content,
        ts: message.ts,
      })
      return { captainSessionId: fresh.captainSessionId, members: fresh.members, memberName: current.name, message }
    })
    // A steer may synchronously start a turn; all host calls stay outside the lock.
    if (prepared !== undefined) {
      const captain = nearestLiveLead(ctx, prepared)
      const delivered = captain !== undefined && steerCaptainReport(
        captain, prepared.memberName, prepared.message.content,
        mailboxPrompt(teamId, CAPTAIN_KEY, [prepared.message]),
      )
      await withTeamLock(teamLockKey(stateRoot, teamId), () => delivered
        ? markMailboxDelivered(stateRoot, teamId, CAPTAIN_KEY, [prepared.message.id])
        : releaseMailboxDelivery(stateRoot, teamId, CAPTAIN_KEY, [prepared.message.id]))
    }
  }
```

</details>

**依据 2 · 源码核查**：[src/harness-compat.ts:308-346](https://github.com/NanmiCoder/dsh-agent-teams/blob/d80316b23d37be49a8521108a20855086a128a3d/src/harness-compat.ts#L308-L346)

旧会话兼容及范围读取。

<details>
<summary>查看原文（39行）</summary>

```text
function legacyOwnSessionEvents(session: Session): readonly SessionEvent[] {
  const current = session as unknown as { ownEvents?: () => readonly SessionEvent[] }
  if (typeof current.ownEvents === 'function') return current.ownEvents.call(session)
  const legacy = session as unknown as { events?: readonly SessionEvent[]; header: { seedLength?: number } }
  if (!Array.isArray(legacy.events)) return unsupported('missing ownEvents/legacy session log')
  return legacy.events.slice(legacy.header.seedLength ?? 0)
}

/**
 * Search child-owned history in bounded reads on hosts with ranged snapshots.
 * Stop at the first match in the requested direction without copying the full log.
 */
export function findOwnSessionEvent(
  session: Session,
  matches: (event: SessionEvent) => boolean,
  options: { order?: 'oldest' | 'newest'; fromSeq?: number } = {},
): SessionEvent | undefined {
  const { order = 'oldest', fromSeq = 0 } = options
  const start = Math.max(session.inheritedEventCount, fromSeq)
  const end = session.seq
  const search = (events: readonly SessionEvent[]) => {
    if (order === 'oldest') return events.find(matches)
    for (let i = events.length - 1; i >= 0; i--) {
      const event = events[i]!
      if (matches(event)) return event
    }
  }
  if (typeof session.snapshotEvents !== 'function' || !Number.isSafeInteger(start) || !Number.isSafeInteger(end)) {
    return search(legacyOwnSessionEvents(session))
  }
  const batchSize = 256
  let cursor: number = order === 'oldest' ? start : end
  while (order === 'oldest' ? cursor < end : cursor > start) {
    const from = order === 'oldest' ? cursor : Math.max(start, cursor - batchSize)
    const to = order === 'oldest' ? Math.min(end, cursor + batchSize) : cursor
    const event = search(session.snapshotEvents(from as SessionLogOffset, to as SessionLogOffset))
    if (event !== undefined) return event
    cursor = order === 'oldest' ? to : from
  }
```

</details>

#### 缺口

- 未测重启、通知恢复和较长会话的表现。
  **影响**：去重设计不能保证端到端恰好一次投递。
  **进一步探讨**：分别核队长在线和晚回归时的提醒与邮箱。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 只读试用需要什么准备和退出核验？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

首次需要独立且可丢弃的工作区、固定预设与模型，并核宿主权限。启动确认要求非空文本只是工具输入约束，真正能否运行、数据可见及停止行为由宿主能力决定。持续成本包括分工、成员产出核对与队长汇总；故障恢复还要确认在哪次尝试停放及何时真的退出。真实 token、现金和工时未知。仅试无写入任务，若某个成员无法确认停止，则先回宿主查状态而不要结束后立即重派。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:10-21](https://github.com/NanmiCoder/dsh-agent-teams/blob/d80316b23d37be49a8521108a20855086a128a3d/cordis.patch.yml#L10-L21)

启用根包及状态位置。

<details>
<summary>查看原文（12行）</summary>

```text
- insert:
    - id: agent-teams
      # Node-resolvable package name — must stay in sync with package.json
      # `name`. Quoted because `@` is a reserved indicator in YAML and cannot
      # open a plain scalar.
      name: '@nanmicoder/dsh-agent-teams'
      config:
        # Team state lives under `<session workspace>/<stateDir>/<teamId>/`
        # (team.json + inbox/*.jsonl mailboxes).
        stateDir: .agent-teams
        # Provider used to spawn member subagents ('spawn' or 'fork').
        memberProvider: spawn
```

</details>

**依据 2 · 源码核查**：[src/tools.ts:1285-1312](https://github.com/NanmiCoder/dsh-agent-teams/blob/d80316b23d37be49a8521108a20855086a128a3d/src/tools.ts#L1285-L1312)

启动门与确认文本。

<details>
<summary>查看原文（28行）</summary>

```text
    description: 'Approve and start a staged team plan. Call this only in response to an explicit user approval in a new user turn; never call it during the turn that created or edited the plan. The Web Approve & Run button uses the same runtime directly.',
    parameters: {
      confirmation: { type: 'string', required: true, description: 'The user\'s explicit approval statement.' },
    },
    output: {
      schema: {
        type: 'object',
        additionalProperties: false,
        properties: {
          status: { type: 'string', required: true },
          team_id: { type: 'string', required: true },
          members: { type: 'number', required: true },
          tasks: { type: 'number', required: true },
        },
      },
      render: (_args, value) => [{
        type: 'text',
        text: `Team ${value.team_id} approved and running (${value.members} members, ${value.tasks} tasks).`,
      }],
    },
    async execute(args, exec) {
      if (args.confirmation.trim() === '') throw new Error('explicit user approval text is required')
      const captain = requireCaptain(exec)
      const workspace = workspaceOf(captain)
      const team = await requireCaptainTeam(ctx, workspace, config, captain)
      const approved = await approveStagedTeam(captain, team.id, exec.signal)
      return { status: 'running', team_id: approved.teamId, members: approved.members, tasks: approved.tasks }
    },
```

</details>

**依据 3 · 源码核查**：[src/tools.ts:557-578](https://github.com/NanmiCoder/dsh-agent-teams/blob/d80316b23d37be49a8521108a20855086a128a3d/src/tools.ts#L557-L578)

停止团队的工具入口。

<details>
<summary>查看原文（22行）</summary>

```text
export async function haltTeamWork(input: {
  ctx: Context
  stateRoot: string
  teamId: string
  captain: Agent
  signal?: AbortSignal
}): Promise<{ teamName: string; captainSessionId: string; cancelledTasks: number; alreadyHalted: boolean }> {
  const halted = await withTeamLock(teamLockKey(input.stateRoot, input.teamId), async () => {
    const fresh = await requireFreshCaptainTeam(input.ctx, input.stateRoot, input.teamId, input.captain.id)
    if (fresh.halted === true) {
      return {
        teamName: fresh.name,
        captainSessionId: fresh.captainSessionId,
        cancelledTasks: fresh.tasks.filter((task) => task.status === 'cancelled').length,
        alreadyHalted: true,
        members: fresh.members.filter((member) => member.id !== '' && member.status !== 'removed').map((member) => ({ ...member })),
      }
    }
    const now = Date.now()
    let cancelledTasks = 0
    for (const task of fresh.tasks) {
      if (TERMINAL_TASK_STATUSES.includes(task.status)) continue
```

</details>

#### 缺口

- 未验证预设可用范围和宿主的停止时间。
  **影响**：仅建议临时工作区做只读任务。
  **进一步探讨**：禁写预设下对照投递、停放和终态。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 并行是否节省两条独立核查的时间？

**研究主题**：新假设与验证

#### 完整回答

待验证的假设是尝试级停放和提醒能减少不可见的重复处理。用同两条可核查答案、同模型和材料，对照单会话串行与两成员并行，记录首个可引用证据、总等待、队长整理时间、重复执行和错归属。加入一次指导后恢复与一次真正重派作为负对照。若提醒状态与成员实际执行不同步，或总人工核查不降，保留串行。上下文不支持宣称目前已提效。

#### 证据与依据

**依据 1 · 源码核查**：[src/scheduler.ts:494-522](https://github.com/NanmiCoder/dsh-agent-teams/blob/d80316b23d37be49a8521108a20855086a128a3d/src/scheduler.ts#L494-L522)

提醒关联当前成员、任务和尝试，可作归属判据。

<details>
<summary>查看原文（29行）</summary>

```text
  const notifyParkedAttempt = async (stateRoot: string, teamId: string, agent: Agent): Promise<void> => {
    const prepared = await withTeamLock(teamLockKey(stateRoot, teamId), async () => {
      const fresh = await readTeam(stateRoot, teamId)
      const current = fresh?.members.find(candidate => candidate.id === agent.id && candidate.status !== 'removed')
      if (fresh === undefined || current === undefined || current.status !== 'idle'
        || fresh.halted === true || fresh.phase === 'staged' || current.stopping === true) return
      const owned = ownedOpenTask(fresh.tasks, current.name)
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
        sourceTaskStatus: owned.status,
        deliveryClaimedAt: Date.now(),
      }
      await appendMailbox(stateRoot, fresh.id, CAPTAIN_KEY, message)
      appendTeamEvent(ctx, captainSessionOf(ctx, fresh.captainSessionId, agent.session), 'agent-teams/message-sent', {
        teamId: fresh.id,
        messageId: message.id,
```

</details>

#### 缺口

- 缺实际任务轨迹和成本数据。
  **影响**：不能推断同时跑成员即可节时。
  **进一步探讨**：用已知答案对照并核每次提醒和证据归属。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
