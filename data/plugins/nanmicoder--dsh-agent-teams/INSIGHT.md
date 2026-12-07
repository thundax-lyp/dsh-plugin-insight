# AgentTeams

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[354129c](https://github.com/NanmiCoder/dsh-agent-teams/tree/354129c229e5b0a1690112512e2526a739953d93)

<!-- BEGIN META -->
[![GitHub ★ 3,231](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3%2C231&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/NanmiCoder/dsh-agent-teams) [![npm 30d 58,218](https://img.shields.io/static/v1?label=npm+30d&message=58%2C218&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@nanmicoder/dsh-agent-teams) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@nanmicoder/dsh-agent-teams)
<!-- END META -->

> **功能**：为 DeepSeek Harness 提供团队成员、任务依赖、消息、改派和 Web 团队监视。

> **亮点**：任务停放保持 attempt 归属，有界改派进度只投发给新目标。[Q01](#research-q01) 同时检查独立评审和实际 fallback 模型信息，便于在验收前核对执行来源。[Q03](#research-q03)

> **主要限制**：持久邮箱和宿主接收都要独立验证，成员的停放与停止不能只凭 Web 显示判断。[Q01](#research-q01) [Q02](#research-q02)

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
  - [Q01 · 指导唤醒与改派如何区分？](#detail-section-11)
  - [Q02 · 新版宿主及全局查看如何限制访问？](#detail-section-12)
  - [Q03 · 独立评审和路由状态各能证明什么？](#detail-section-13)
  - [Q04 · 并行需要哪些准备和退出核验？](#detail-section-14)
  - [Q05 · 怎样判断并行有用且没有重复执行？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护者想把两条互不等待的源码核查分给不同成员，又能核对后续工作属于哪一次尝试。[Q01](#research-q01)

单会话串行更容易掌握材料及范围。线程能独立工作时，队长可用任务及尝试归属把不同产出收回。[Q01](#research-q01) [Q05](#research-q05)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 团队分派 | 按成员分配任务和依赖 | 宿主必须提供成员执行能力 |
| 停放和改派 | 区分原尝试、提醒及新接任者 | 邮箱和实际运行需分别核对 |
| 团队观察 | 浏览当前和归档团队 | 请求必须通过宿主访问检查 |
| 独立评审 | 核对不同执行方的结果 | 所有权检查不能证明证据充分 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 工具、成员与模型服务 | 需要 | 执行团队和队长流程 | 功能无法挂载 |
| 可写工作区状态 | 需要 | 保存尝试和邮箱 | 不能可靠核对进度 |
| Web 宿主认证 | 控制台需要 | 限制跨工作区查看 | 请求拒绝或认证不可用 |
| 固定预设与任务范围 | 采用前需要 | 区分成员能力和责任 | 难以归因或验收 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备隔离工作区 | 队长固定宿主、预设和任务 | 两项均无并发写入需求 |
| 分派 | 队长明确成员与验收条件 | 任务和 attempt 可回读 |
| 审核状态 | 队长比对实际执行及证据 | 指导唤醒不当重派 |
| 退出 | 在原宿主检查成员 | 旧成员不再运行，保留证据 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 宿主与预设开销未知 | 配置隔离及成员能力 | 作者验证的宿主有限 |
| 持续使用 | 多成员模型用量未知 | 拆题、去重、核对范围 | 并发未必减少总审核 |
| 失败恢复 | 重派与重做耗费未知 | 查 attempt、核停止和新输出 | 邮箱与实际接收分开 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 任务归属 | attempt 与成员绑定 | 真实完整的任务效果 |
| 交接 | 截断后保留指定目标的上下文 | 交接是否减少重复 |
| 团队可见性 | 活动及归档轮询分开 | 实际跨工作区读取范围 |

> **思考**：持久邮箱和宿主接收都要独立验证，成员的停放与停止不能只凭 Web 显示判断。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：任务停放保持 attempt 归属，有界改派进度只投发给新目标。[Q01](#research-q01) 同时检查独立评审和实际 fallback 模型信息，便于在验收前核对执行来源。[Q03](#research-q03)

交接进度与新接任者绑定，发工前再查独立评审条件。Web 鉴权在服务不可用时拒绝，活动和归档状态分开更新。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

持久邮箱和宿主接收都要独立验证，成员的停放与停止不能只凭 Web 显示判断。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

在可弃工作区只分派独立的只读任务，逐项核对成员、attempt、邮箱与实际产物。停止不明确或独立审核无证据时回宿主查实际执行，必要时恢复串行。[Q01](#research-q01) [Q03](#research-q03) [Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持任务归属、改派、访问与审核检查。真实宿主运行与两条核查的时间节省尚待验证。

- 已检查：作者 README、包清单、源码路径 README.md、src/scheduler.ts、src/tools.ts、src/web-routes.ts、src/client/team-console-state.ts、src/harness-compat.ts、release-notes/v0.1.32.md、src/quality-gates.ts、src/members.ts、package.json、cordis.patch.yml、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码核查团队挂载、改派、认证、控制台和评审接线。未执行同版宿主、模型或任务。
- 下一步：同任务对照串行与并行并测试指导、改派和退出；回读实际会话及每份证据归属。

**分析版本**

- **仓库**：[NanmiCoder/dsh-agent-teams](https://github.com/NanmiCoder/dsh-agent-teams)
- **版本号**：0.1.32（[固定提交 354129c](https://github.com/NanmiCoder/dsh-agent-teams/tree/354129c229e5b0a1690112512e2526a739953d93)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

待验证尝试级停放及带归属的交接能减少并行中的不可见重复。按 [Q05](#research-q05) 比较误派、总等待和队长复核量，无改善时保留串行。

同任务对照串行与并行并测试指导、改派和退出；回读实际会话及每份证据归属。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 76 | 20986 | 18535 | 1170 | — |
| .md | source | 221 | 30155 | — | — | 470959 |
| .md | example | 44 | 3998 | — | — | 39474 |
| .mjs | test | 51 | 8687 | 7600 | 506 | — |
| .mjs | example | 27 | 2192 | 2059 | 91 | — |
| .ts | example | 2 | 136 | 100 | 26 | — |
| .js | source | 43 | 20754 | 18046 | 2736 | — |
| .ts | source | 33 | 16038 | 12363 | 2829 | — |
| .tsx | source | 9 | 3129 | 2806 | 165 | — |

</details>

**活跃度**

[![Issue 未关闭 48](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=48&color=737b86&logo=github)](https://github.com/NanmiCoder/dsh-agent-teams/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在可弃工作区，队长能否准确把两条核查交给成员，并在停放、改派和验收后指出谁真正做了哪一次工作？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 指导唤醒与改派如何区分？

**研究主题**：功能与机制、场景与需求、贡献与相对优势

#### 完整回答

适用于同一团队同时查两个互不依赖的子问题，队长需要后续核验任务尝试与材料归属。成员临时处理指导后变回空闲时，调度给当前未完任务的 attempt 停放；队长提醒按成员、任务和尝试绑定到持久邮箱，宿主通知在锁外尝试，邮箱不能证明对方当前已收到。显式换人时，活动前任的已有进度被截成有界文本，与新接任者和 attempt 一起写入任务记录；原执行进入停止过程，调度生成票据时只有目标成员才可消费该段。与普通消息转发相比，交接与实际改派关系绑定，不能用来证明新旧执行之间没有交错。合格结果是区分旧尝试的状态、原执行是否停妥与新票据的真实进入运行。

#### 证据与依据

**依据 1 · 源码核查**：[src/scheduler.ts:508-536](https://github.com/NanmiCoder/dsh-agent-teams/blob/354129c229e5b0a1690112512e2526a739953d93/src/scheduler.ts#L508-L536)

持久邮箱去重，发出与宿主接收分离

<details>
<summary>查看原文（29行）</summary>

```text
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
```

</details>

**依据 2 · 源码核查**：[src/scheduler.ts:591-606](https://github.com/NanmiCoder/dsh-agent-teams/blob/354129c229e5b0a1690112512e2526a739953d93/src/scheduler.ts#L591-L606)

指导后空闲仍保留旧尝试停放

<details>
<summary>查看原文（16行）</summary>

```text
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

**依据 3 · 源码核查**：[src/tools.ts:1725-1743](https://github.com/NanmiCoder/dsh-agent-teams/blob/354129c229e5b0a1690112512e2526a739953d93/src/tools.ts#L1725-L1743)

显式改派时有界进度及旧成员停办标记

<details>
<summary>查看原文（19行）</summary>

```text
        const previousAssignee = task.assignee ?? ''
        const previousMember = (task.status !== 'claimed' && task.status !== 'in_progress')
          || task.assignee === undefined || task.assignee === CAPTAIN_KEY
          ? undefined
          : fresh.members.find(member => member.name === task.assignee && member.status !== 'removed')
        const progress = previousMember !== undefined && previousMember.name !== target && target !== CAPTAIN_KEY
          ? task.output?.trim() : undefined
        invalidateTaskAttempt(task, target, true)
        if (progress && previousMember !== undefined) {
          const text = progress.length <= HANDOFF_PROGRESS_LIMIT ? progress
            : progress.slice(0, HANDOFF_PROGRESS_LIMIT - 1).replace(/[\uD800-\uDBFF]$/u, '') + '…'
          task.handoffProgress = { from: previousMember.name, attempt: task.attempt ?? 0, to: target, text }
        }
        if (previousMember !== undefined) {
          previousMember.stopping = true
          task.handoffFromMemberId = previousMember.id
          await discardMailboxMessages(stateRoot, fresh.id, previousMember.name, (await readUnreadMailbox(stateRoot, fresh.id, previousMember.name)).map(message => message.id))
        }
        await writeTeam(stateRoot, fresh)
```

</details>

**依据 4 · 源码核查**：[src/scheduler.ts:404-422](https://github.com/NanmiCoder/dsh-agent-teams/blob/354129c229e5b0a1690112512e2526a739953d93/src/scheduler.ts#L404-L422)

交接信息只出现在目标接任者票据中

<details>
<summary>查看原文（19行）</summary>

```text
          // sees a disposed handle. Fresh pending work remains unparked so a
          // genuinely lost first delivery can be recovered once.
          if (recoverOwned) parkedAttempts.set(currentMember.id, attemptId)
          else parkedAttempts.delete(currentMember.id)
          currentMember.status = 'working'
          await writeTeam(stateRoot, fresh)
          const profileSeedId = taskProfileSeedId(task)
          const protocol = teamProfileProtocol(fresh)
          return {
            taskId: task.id,
            memberName: currentMember.name,
            memberId: currentMember.id,
            attempt: task.attempt ?? 1,
            attemptId,
            previousAssignee,
            ...task.handoffProgress?.to === currentMember.name ? { handoffProgress: task.handoffProgress } : {},
            recoveredOwned: recoverOwned,
            ...previousResult === undefined ? {} : { previousResult },
            ...previousStatus === undefined ? {} : { previousStatus },
```

</details>

#### 缺口

- 未复现真实宿主中重派、旧执行迟到和重启交错。
  **影响**：不能承诺绝无同一工作重复。
  **进一步探讨**：对照仅发指导和显式重派，分别核验邮箱、attempt、前后成员及实际产物。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 新版宿主及全局查看如何限制访问？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

Host Web 入口通过统一认证封装注册。新版优先采用宿主已认证的 peer，拒绝被撤销或明确的非 owner；旧端按连接服务获取请求判定。缺少可用连接服务或调用失败时返回认证不可用，避免在启动窗口直接把视图开放。全局团队 Console 为跨工作区的只读观察面，浏览器用独立 live 与 archive 数据请求，归档失败或视图替换会单独触发重取。以前宿主历史读取分段与旧版兼容路径仍应区分，作者说明新宿主可从 identity-only 描述恢复，这属于需验收的兼容声明。可查看与可控制是两件事，不能用 Console 可见推断某成员已收到邮箱或恢复。

#### 证据与依据

**依据 1 · 源码核查**：[src/web-routes.ts:110-140](https://github.com/NanmiCoder/dsh-agent-teams/blob/354129c229e5b0a1690112512e2526a739953d93/src/web-routes.ts#L110-L140)

新旧认证入口及缺失时关闭访问

<details>
<summary>查看原文（31行）</summary>

```text
function rejectAdmittedPeer(peer: WebAdmittedPeer): 401 | 403 | undefined {
  if (peer.signal?.aborted === true) return 401
  if (peer.principal?.kind !== undefined && peer.principal.kind !== 'owner') return 403
  return undefined
}

function resolveRequestRejection(
  gate: BrowserRequestGate | undefined,
  req: IncomingMessage,
  peer: WebAdmittedPeer | undefined,
): 401 | 403 | 503 | undefined {
  // Harness 0.2.3+ authenticates auth:'required' routes in WebServer (via Connection's
  // own fiber) and passes the admitted Peer as the third handler argument (#366).
  if (peer !== undefined) return rejectAdmittedPeer(peer)
  // Missing/disposing Connection is an assembly failure, never an
  // invitation to expose workspace state or accept plan mutations.
  if (gate === undefined) return 503
  if (typeof gate.requestRejection === 'function') return gate.requestRejection(req)
  if (typeof gate.admit === 'function') {
    try {
      const admission = gate.admit(req)
      if ('rejection' in admission) return admission.rejection
      return rejectAdmittedPeer(admission.peer)
    } catch {
      // Calling Connection.admit() from a plugin fiber without injecting
      // connection.authentication throws a Cordis guard error; fail closed.
      return 503
    }
  }
  return 503
}
```

</details>

**依据 2 · 源码核查**：[src/web-routes.ts:147-166](https://github.com/NanmiCoder/dsh-agent-teams/blob/354129c229e5b0a1690112512e2526a739953d93/src/web-routes.ts#L147-L166)

实际注册执行请求验证

<details>
<summary>查看原文（20行）</summary>

```text
export function authenticatedWebRoutes(
  server: WebRouteHost,
  connection: () => BrowserRequestGate | undefined,
): WebRouteHost {
  return {
    register(route) {
      return server.register({
        ...route,
        auth: route.auth ?? 'required',
        async handler(req, res, peer) {
          const rejection = resolveRequestRejection(connection(), req, peer)
          if (rejection !== undefined) {
            res.writeHead(rejection, {
              'content-type': 'application/json; charset=utf-8',
              'cache-control': 'no-store',
            })
            res.end(JSON.stringify({ error: rejection === 503 ? 'authentication unavailable'
              : rejection === 401 ? 'unauthorized' : 'forbidden' }))
            return
          }
```

</details>

**依据 3 · 源码核查**：[src/client/team-console-state.ts:423-450](https://github.com/NanmiCoder/dsh-agent-teams/blob/354129c229e5b0a1690112512e2526a739953d93/src/client/team-console-state.ts#L423-L450)

区分活动与归档请求和重取

<details>
<summary>查看原文（28行）</summary>

```text
  const tick = async (forceArchive = false): Promise<void> => {
    if (inFlight || cancelled) return
    inFlight = true
    const current = ++generation
    const request = new AbortController()
    controller = request
    const liveTag = stillPublished('live', publishedLive) ? publishedLive?.tag : undefined
    const archiveReplaced = publishedArchive !== undefined && !stillPublished('archived', publishedArchive)
    const archiveTag = archiveReplaced ? undefined : publishedArchive?.tag
    const archiveDueNow = forceArchive
      || lastArchiveSyncAt === null
      || archiveReplaced
      || archiveHadError
      || now() - lastArchiveSyncAt >= archivePollMs
    try {
      const livePromise = fetchRows(CONSOLE_LIVE_URL, liveTag, request.signal)
      let liveResult: PromiseSettledResult<FetchOutcome>
      let archiveResult: PromiseSettledResult<FetchOutcome> | undefined

      if (archiveDueNow) {
        ;[liveResult, archiveResult] = await Promise.allSettled([
          livePromise,
          fetchRows(CONSOLE_ARCHIVE_URL, archiveTag, request.signal),
        ])
      } else {
        ;[liveResult] = await Promise.allSettled([livePromise])
      }
      if (cancelled || current !== generation) return
```

</details>

**依据 4 · 源码核查**：[src/harness-compat.ts:424-448](https://github.com/NanmiCoder/dsh-agent-teams/blob/354129c229e5b0a1690112512e2526a739953d93/src/harness-compat.ts#L424-L448)

按宿主能力读取成员自身历史

<details>
<summary>查看原文（25行）</summary>

```text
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
```

</details>

**依据 5 · 作者声明**：[release-notes/v0.1.32.md:3-7](https://github.com/NanmiCoder/dsh-agent-teams/blob/354129c229e5b0a1690112512e2526a739953d93/release-notes/v0.1.32.md#L3-L7)

作者说明宿主代际、冷恢复和 Console 范围

```text
Harness `0.2.2-rc.5` remains the recommended host, and Harness `0.2.3-alpha.3` is now verified as a preview host across the full Ubuntu and Windows compatibility matrix as well as end-to-end live DeepSeek runs.

- Support Harness `0.2.3-alpha.3` web route authentication (`WebServer` peer admission + fail-closed startup), identity-only `subagent/descriptor` cold resume, and relaxed optional peer ranges (including React 19). [#366](https://github.com/NanmiCoder/dsh-agent-teams/issues/366), [#370](https://github.com/NanmiCoder/dsh-agent-teams/pull/370)
- Add a cross-workspace global read-only **Team Console** in the sidebar with workspace filtering, decoupled archive polling, accurate archive error reporting, and exact return-to-console navigation. [#363](https://github.com/NanmiCoder/dsh-agent-teams/issues/363), [#368](https://github.com/NanmiCoder/dsh-agent-teams/pull/368), [#373](https://github.com/NanmiCoder/dsh-agent-teams/pull/373), [#374](https://github.com/NanmiCoder/dsh-agent-teams/pull/374)
- Preserve bounded (2,048-char) worker `handoffProgress` across active member-to-member reassignments, surviving drain retries and delivering only to the intended successor. [#365](https://github.com/NanmiCoder/dsh-agent-teams/issues/365), [#369](https://github.com/NanmiCoder/dsh-agent-teams/pull/369), [#372](https://github.com/NanmiCoder/dsh-agent-teams/pull/372)
```

#### 缺口

- 没有在当前宿主上验证 Console 实际可见范围与每类拒绝。
  **影响**：不能泛化为任意部署的工作区隔离。
  **进一步探讨**：在隔离 Host 确认 owner、已撤销请求、认证未就绪和不同工作区的结果。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 独立评审和路由状态各能证明什么？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

实现与复核归属在计划和调度处分别被检查：复核对象与复核者身份进入函数，目标任务与复核者相同会被拒绝。调度还会检查任务类别和依赖，再决定是否可发出。区别于在最后才发现同一人自审，这约束同时覆盖创建与发工路径；独立身份仍不能证明复核质量或真实证据。模型路由汇报应读活动路径，fallback 生效后该工具摘要不会附上失效主路由的推理力度。接续者需要从实际活动输出、证据和事件回读核实运行和审核，不能只看任务卡颜色或模型名。

#### 证据与依据

**依据 1 · 源码核查**：[src/quality-gates.ts:227-236](https://github.com/NanmiCoder/dsh-agent-teams/blob/354129c229e5b0a1690112512e2526a739953d93/src/quality-gates.ts#L227-L236)

对比实际任务属主与复核人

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

**依据 2 · 源码核查**：[src/scheduler.ts:204-215](https://github.com/NanmiCoder/dsh-agent-teams/blob/354129c229e5b0a1690112512e2526a739953d93/src/scheduler.ts#L204-L215)

发工前再检查独立评审

<details>
<summary>查看原文（12行）</summary>

```text
function ownedOpenTask(tasks: readonly TeamTask[], memberName: string): TeamTask | undefined {
  return tasks.find(task => task.assignee === memberName
    && (task.status === 'claimed' || task.status === 'in_progress'))
}

function nextReadyTask(tasks: readonly TeamTask[], memberName: string): TeamTask | undefined {
  const ready = tasks.filter(task => task.status === 'pending'
    && task.reassigning !== true
    && unsatisfiedDependencies([...tasks], task.dependencies).length === 0
    && (task.kind !== 'review' || reviewAssigneeError(tasks, task.reviewedTaskId, memberName) === undefined))
  return ready.find(task => task.assignee === memberName)
    ?? ready.find(task => task.assignee === undefined)
```

</details>

**依据 3 · 源码核查**：[src/tools.ts:1694-1707](https://github.com/NanmiCoder/dsh-agent-teams/blob/354129c229e5b0a1690112512e2526a739953d93/src/tools.ts#L1694-L1707)

改派入口也在写入前校验归属

<details>
<summary>查看原文（14行）</summary>

```text
      if (target === '') throw new Error('reassignment assignee must not be empty')

      const revoked = await withTeamLock(teamLockKey(stateRoot, team.id), async () => {
        const fresh = await requireFreshCaptainTeam(ctx, stateRoot, team.id, captain.id)
        const task = requireTask(fresh, args.task_id)
        if (task.status === 'completed') throw new Error(`completed task ${task.id} is immutable and cannot be reassigned`)
        if (task.kind === 'review') {
          const independenceError = reviewAssigneeError(fresh.tasks, task.reviewedTaskId, target)
          if (independenceError !== undefined) throw new Error(independenceError)
        }
        if (task.reassigning === true) {
          const previousMember = fresh.members.find(member => member.id === task.handoffFromMemberId && member.stopping === true)
          if (task.assignee !== target || previousMember === undefined) throw new Error(`task ${task.id} is already being reassigned`)
          return { previousAssignee: previousMember.name, previousMember: { ...previousMember }, handoffId: task.handoffId }
```

</details>

**依据 4 · 源码核查**：[src/members.ts:479-492](https://github.com/NanmiCoder/dsh-agent-teams/blob/354129c229e5b0a1690112512e2526a739953d93/src/members.ts#L479-L492)

活动 fallback 状态不沿用主路线力度

<details>
<summary>查看原文（14行）</summary>

```text
function selectionFromMember(member: TeamMember | undefined): MemberLlmSelection | undefined {
  if (member?.provider === undefined || member.model === undefined) return undefined
  const provider = (member.activeProvider ?? member.provider).trim()
  const model = (member.activeModel ?? member.model).trim()
  if (provider === '' || model === '') return undefined
  // Effort ids belong to the original model. After a fallback, its own
  // provider default remains authoritative, including after cold recovery.
  const reasoningEffort = member.fallbackActive === true ? undefined : member.reasoningEffort?.trim()
  return {
    provider,
    model,
    ...reasoningEffort === undefined || reasoningEffort === '' ? {} : { reasoningEffort },
    ...member.fallback === undefined || member.fallbackActive === true ? {} : { fallback: member.fallback },
  }
```

</details>

#### 缺口

- 独立角色是否能发现实际错误未实证。
  **影响**：避免同一属主自审仍无法推断验收通过。
  **进一步探讨**：让非实现成员用同一验收依据独立核对代码或表格，并记录实际反例。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 并行需要哪些准备和退出核验？

**研究主题**：效果与总成本、采用判断

#### 完整回答

需要可弃工作区、支持成员执行和持久状态的 DSH profile、明确模型和工具约束。包声明支持区间之外，作者发布说明仍推荐 0.2.2-rc.5，对 0.2.3-alpha.3 记录预览验收；本轮没有复跑。启动后插件注册队长和成员工具，状态目录在工作区，首次需配置预设、模型与权限；持续成本来自成员核查、队长去重和整理，故障需要从宿主核对未完成 attempt 与残余进程。建议先观察，限制在读源码或证据对照一类的小任务；不能确认旧成员已停止时不追加派工。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:59-84](https://github.com/NanmiCoder/dsh-agent-teams/blob/354129c229e5b0a1690112512e2526a739953d93/package.json#L59-L84)

包声明的运行时范围与 Web 宿主

<details>
<summary>查看原文（26行）</summary>

```text
  "engines": {
    "node": "^22.19.0 || >=24",
    "dsh": ">=0.1.2-alpha.2"
  },
  "publishConfig": {
    "access": "public",
    "tag": "latest",
    "registry": "https://registry.npmjs.org/"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-client-ui-layout",
        "@deepseek-ai/dsh-client-ui-sidebar-right",
        "@deepseek-ai/dsh-client-ui-model-selection",
        "@deepseek-ai/dsh-api-session-controller",
        "@deepseek-ai/dsh-client-ui-session",
        "@deepseek-ai/dsh-client-ui-chat"
      ],
      "platform": "web"
    }
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:10-21](https://github.com/NanmiCoder/dsh-agent-teams/blob/354129c229e5b0a1690112512e2526a739953d93/cordis.patch.yml#L10-L21)

工作区状态目录与成员提供器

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

**依据 3 · 源码核查**：[src/index.ts:201-228](https://github.com/NanmiCoder/dsh-agent-teams/blob/354129c229e5b0a1690112512e2526a739953d93/src/index.ts#L201-L228)

真实宿主工具和提示注册

<details>
<summary>查看原文（28行）</summary>

```text
export function apply(ctx: Context, config: Config): void {
  const resolved: ToolsConfig = {
    stateDir: config.stateDir ?? '.agent-teams',
    memberProvider: config.memberProvider ?? 'spawn',
    memberModel: config.memberModel,
    memberLlmProvider: config.memberLlmProvider,
    executionPrompt: config.executionPrompt,
    fallback: config.fallback,
    memberMaxDepth: config.memberMaxDepth ?? 0,
    maxMembers: config.maxMembers ?? 8,
    profiles: config.profiles ?? {},
    // Owner configuration is validated once, at mount: an empty or malformed
    // policy must never reach a member creation path.
    toolPolicies: parseToolPolicies(config.toolPolicies),
  }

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
```

</details>

**依据 4 · 作者声明**：[release-notes/v0.1.32.md:3-9](https://github.com/NanmiCoder/dsh-agent-teams/blob/354129c229e5b0a1690112512e2526a739953d93/release-notes/v0.1.32.md#L3-L9)

作者支持及验证范围

```text
Harness `0.2.2-rc.5` remains the recommended host, and Harness `0.2.3-alpha.3` is now verified as a preview host across the full Ubuntu and Windows compatibility matrix as well as end-to-end live DeepSeek runs.

- Support Harness `0.2.3-alpha.3` web route authentication (`WebServer` peer admission + fail-closed startup), identity-only `subagent/descriptor` cold resume, and relaxed optional peer ranges (including React 19). [#366](https://github.com/NanmiCoder/dsh-agent-teams/issues/366), [#370](https://github.com/NanmiCoder/dsh-agent-teams/pull/370)
- Add a cross-workspace global read-only **Team Console** in the sidebar with workspace filtering, decoupled archive polling, accurate archive error reporting, and exact return-to-console navigation. [#363](https://github.com/NanmiCoder/dsh-agent-teams/issues/363), [#368](https://github.com/NanmiCoder/dsh-agent-teams/pull/368), [#373](https://github.com/NanmiCoder/dsh-agent-teams/pull/373), [#374](https://github.com/NanmiCoder/dsh-agent-teams/pull/374)
- Preserve bounded (2,048-char) worker `handoffProgress` across active member-to-member reassignments, surviving drain retries and delivering only to the intended successor. [#365](https://github.com/NanmiCoder/dsh-agent-teams/issues/365), [#369](https://github.com/NanmiCoder/dsh-agent-teams/pull/369), [#372](https://github.com/NanmiCoder/dsh-agent-teams/pull/372)
- Report active fallback model routes consistently across `agent_teams_status`, `agent_teams_create`, `agent_teams_edit_plan`, and snapshots while clearing stale primary reasoning effort; clarify delegation depth budgets and scope Host `SubagentDepthError` explanations strictly to active team member lineages. [#319](https://github.com/NanmiCoder/dsh-agent-teams/pull/319), [#351](https://github.com/NanmiCoder/dsh-agent-teams/pull/351), [#372](https://github.com/NanmiCoder/dsh-agent-teams/pull/372), [#374](https://github.com/NanmiCoder/dsh-agent-teams/pull/374)
- Harden quality gates and lifecycle handling: preserve terminal `failed`/`cancelled` tasks when removing members, restrict `review` targets to `implementation`/`repair`, enforce independent review ownership across creation, scheduling, plan edits, approval, claims, and updates, improve scope collision diagnostics, persist `round`, handle late `agent/error` notes, and verify all 11 event types. [#213](https://github.com/NanmiCoder/dsh-agent-teams/pull/213), [#214](https://github.com/NanmiCoder/dsh-agent-teams/pull/214), [#215](https://github.com/NanmiCoder/dsh-agent-teams/pull/215), [#177](https://github.com/NanmiCoder/dsh-agent-teams/pull/177), [#140](https://github.com/NanmiCoder/dsh-agent-teams/pull/140), [#371](https://github.com/NanmiCoder/dsh-agent-teams/pull/371), [#374](https://github.com/NanmiCoder/dsh-agent-teams/pull/374)
```

#### 缺口

- 未记录真实并行任务、停机信号和各成员的 token／人工费用。
  **影响**：不能从发布门禁推算净节省。
  **进一步探讨**：在同一预设做好工作区和队长审阅记录，关停后核对会话与未决任务。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎样判断并行有用且没有重复执行？

**研究主题**：新假设与验证、采用判断

#### 完整回答

对同样两条可单独验收的核查，比较一个会话串行与队长加两成员并行。记录首条能引用证据的时间、两条都合格的时间、队长复核量、重复执行和错归属。预注册的反例是一条指导唤醒仍必须留在旧 attempt，以及一条跨成员改派必须出现新的目标交接。待验证假设是作用域可回读且保留停放能减少重复工作；若成员实际运行仍难辨、审核不独立或队长整理抵消并行收益，就采用原串行流程。Web Console 的归档刷新和宿主真实输出都要带入确认。

#### 证据与依据

**依据 1 · 源码核查**：[src/scheduler.ts:508-533](https://github.com/NanmiCoder/dsh-agent-teams/blob/354129c229e5b0a1690112512e2526a739953d93/src/scheduler.ts#L508-L533)

提醒按尝试的验证依据

<details>
<summary>查看原文（26行）</summary>

```text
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
```

</details>

**依据 2 · 源码核查**：[src/tools.ts:1725-1743](https://github.com/NanmiCoder/dsh-agent-teams/blob/354129c229e5b0a1690112512e2526a739953d93/src/tools.ts#L1725-L1743)

真正改派与旧成员停止标记

<details>
<summary>查看原文（19行）</summary>

```text
        const previousAssignee = task.assignee ?? ''
        const previousMember = (task.status !== 'claimed' && task.status !== 'in_progress')
          || task.assignee === undefined || task.assignee === CAPTAIN_KEY
          ? undefined
          : fresh.members.find(member => member.name === task.assignee && member.status !== 'removed')
        const progress = previousMember !== undefined && previousMember.name !== target && target !== CAPTAIN_KEY
          ? task.output?.trim() : undefined
        invalidateTaskAttempt(task, target, true)
        if (progress && previousMember !== undefined) {
          const text = progress.length <= HANDOFF_PROGRESS_LIMIT ? progress
            : progress.slice(0, HANDOFF_PROGRESS_LIMIT - 1).replace(/[\uD800-\uDBFF]$/u, '') + '…'
          task.handoffProgress = { from: previousMember.name, attempt: task.attempt ?? 0, to: target, text }
        }
        if (previousMember !== undefined) {
          previousMember.stopping = true
          task.handoffFromMemberId = previousMember.id
          await discardMailboxMessages(stateRoot, fresh.id, previousMember.name, (await readUnreadMailbox(stateRoot, fresh.id, previousMember.name)).map(message => message.id))
        }
        await writeTeam(stateRoot, fresh)
```

</details>

**依据 3 · 源码核查**：[src/client/team-console-state.ts:423-450](https://github.com/NanmiCoder/dsh-agent-teams/blob/354129c229e5b0a1690112512e2526a739953d93/src/client/team-console-state.ts#L423-L450)

控制台数据可分开回读

<details>
<summary>查看原文（28行）</summary>

```text
  const tick = async (forceArchive = false): Promise<void> => {
    if (inFlight || cancelled) return
    inFlight = true
    const current = ++generation
    const request = new AbortController()
    controller = request
    const liveTag = stillPublished('live', publishedLive) ? publishedLive?.tag : undefined
    const archiveReplaced = publishedArchive !== undefined && !stillPublished('archived', publishedArchive)
    const archiveTag = archiveReplaced ? undefined : publishedArchive?.tag
    const archiveDueNow = forceArchive
      || lastArchiveSyncAt === null
      || archiveReplaced
      || archiveHadError
      || now() - lastArchiveSyncAt >= archivePollMs
    try {
      const livePromise = fetchRows(CONSOLE_LIVE_URL, liveTag, request.signal)
      let liveResult: PromiseSettledResult<FetchOutcome>
      let archiveResult: PromiseSettledResult<FetchOutcome> | undefined

      if (archiveDueNow) {
        ;[liveResult, archiveResult] = await Promise.allSettled([
          livePromise,
          fetchRows(CONSOLE_ARCHIVE_URL, archiveTag, request.signal),
        ])
      } else {
        ;[liveResult] = await Promise.allSettled([livePromise])
      }
      if (cancelled || current !== generation) return
```

</details>

#### 缺口

- 尚无人按同一任务验证上述指标。
  **影响**：只支持隔离观察，不能据此推荐在互相写同文件的任务并行。
  **进一步探讨**：以相同模型、输入和质量判据跑两组可弃任务，并记录调度顺序和退出结果。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
