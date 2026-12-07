# DSH Task Board

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[3b482bb](https://github.com/zhu1090093659/dsh-web/tree/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-task-board)

<!-- BEGIN META -->
[![GitHub ★ 10,748](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10%2C748&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhu1090093659/dsh-web) [![npm 30d 84,246](https://img.shields.io/static/v1?label=npm+30d&message=84%2C246&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-client-ui-task-board) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-client-ui-task-board)
<!-- END META -->

> **功能**：在 DSH Web 管理任务卡、宿主排程和会话执行，并查看状态与结算记录。

> **亮点**：[Q01](#research-q01) 将对话消息带入可确认的卡片草稿，也支持 Host 计划执行。[Q03](#research-q03) 的回读让卡片结果可追到独立会话。

> **主要限制**：[Q01](#research-q01) 的草稿、已创建卡片和实际会话是三个阶段。[Q02](#research-q02) 的工作区与权限需在运行前核实，[Q03](#research-q03) 的卡片完成还应回查输出。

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
  - [Q01 · 关掉看板页面后，谁决定调度能否打开真正的 DSH 会话？](#detail-section-11)
  - [Q02 · 工作区、预设和复用会话如何共同约束一次运行？](#detail-section-12)
  - [Q03 · 执行账本与会话历史怎样决定结算，何时应视为还在等待？](#detail-section-13)
  - [Q04 · 什么对照能验证看板减少漏执行与误验收？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适合从 DSH 对话整理后续任务、或需要重复安排会话任务并回看执行证据的用户。

手工安排提醒与开启 DSH 会话也能完成同样任务，需自行关联计划、会话和回执。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 宿主调度 | 到期启动单次或周期执行 | 宿主停止期间有错过语义 |
| 会话启动 | 对应工作区与预设运行 | 复用需对照已记录预设 |
| 状态回查 | 区分卡片、外部接管和独立会话 | 以实际会话结果复核 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 兼容 DSH Host 与 Web 面板 | 必需 | 持久状态、调度与操作 | 页面或执行不可用 |
| 已授权的工作区和预设 | 运行所需 | 确定权限与会话范围 | 可能拒绝启动 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 建卡 | 用户限定只读工作区和单次时刻 | 输入与权限可核对 |
| 核查 | 打开实际执行会话及来源 | 状态与预期输出一致 |
| 收尾 | 检查未运行计划及开放执行 | 不确定时回退手工 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次使用 | 兼容宿主与测试目录 | 配置模型、工作区和预设 | 未测工时 |
| 持续及恢复 | 模型调用、常驻宿主与账本 | 核对漏跑与输出 | 故障恢复成本未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 计划执行 | Host 计时、准入及预算 | 实际按时执行率 |
| 结算回查 | 会话与卡片来源可核对 | 实际误验收率 |

> **思考**：[Q01](#research-q01) 的草稿、已创建卡片和实际会话是三个阶段。[Q02](#research-q02) 的工作区与权限需在运行前核实，[Q03](#research-q03) 的卡片完成还应回查输出。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将对话消息带入可确认的卡片草稿，也支持 Host 计划执行。[Q03](#research-q03) 的回读让卡片结果可追到独立会话。

[Q03](#research-q03) 保留无法读取时的运行状态，而非提前落成；完整历史边界支持减少重复读取。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q01](#research-q01) 的草稿、已创建卡片和实际会话是三个阶段。[Q02](#research-q02) 的工作区与权限需在运行前核实，[Q03](#research-q03) 的卡片完成还应回查输出。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先用无害消息试一次转草稿与取消，再创建单次只读卡。核对目标、确认和实际会话后才扩大使用。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持调度、预设检查与账本回读。实际计划及时度、失败恢复及效率未运行验证。

- 已检查：作者 README、包清单、源码路径 packages/dsh-task-board/README.md、packages/dsh-task-board/cordis.patch.yml、packages/dsh-task-board/package.json、packages/dsh-task-board/src/client/board/NewTaskModal.tsx、packages/dsh-task-board/src/client/board/TaskBoard.tsx、packages/dsh-task-board/src/client/index.ts、packages/dsh-task-board/src/client/user-message-action.tsx、packages/dsh-task-board/src/core/controller.ts、packages/dsh-task-board/src/core/freeze-snapshot.ts、packages/dsh-task-board/src/host-ledger.ts、packages/dsh-task-board/src/host-runner.ts、packages/dsh-task-board/src/host-service.ts、packages/dsh-task-board/tsdown.config.ts 及固定范围 inventory；组件：packages/dsh-task-board。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定任务看板子包的入口、调度、预设、结算与界面，未验证现场宿主或执行任务。
- 下一步：同一测试请求比较手工会话和单次卡片，核查权限、实际结果和取消后的计划状态。

**分析版本**

- **仓库**：[zhu1090093659/dsh-web](https://github.com/zhu1090093659/dsh-web)
- **版本号**：0.4.23（[固定提交 3b482bb](https://github.com/zhu1090093659/dsh-web/tree/3b482bb4e36eb031fe10c9eb42c538298ee6cb18)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提出并列显示独立会话、继承或外部接管证据，验证误验收是否减少。

同一测试请求比较手工会话和单次卡片，核查权限、实际结果和取消后的计划状态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 503 | — | — | 28037 |
| .ts | source | 72 | 14227 | 12321 | 739 | — |
| .tsx | source | 25 | 6295 | 5833 | 153 | — |
| .ts | test | 83 | 21594 | 17073 | 2072 | — |
| .tsx | test | 34 | 8042 | 6289 | 710 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 85](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=85&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 86](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=86&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：如何区分看板卡片、调度尝试、实际会话和独立验收？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 关掉看板页面后，谁决定调度能否打开真正的 DSH 会话？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

适合需要把重复的只读仓库任务明确安排、执行并回查的 DSH 用户。相对手工提醒再开聊天，插件让宿主定时器、账本和会话结果共享一条记录。浏览器只提供操作界面。Host 启动恢复会安排未来时刻，避免把离线期间错过的运行当成自动补做。到期先由账本检查预算、已有执行和统一 launch gate。外部提供方接管时，卡片进入运行状态但不生成常规会话执行，必须由提供方回报结果。看到卡片或计划时间不能判断任务已启动。

新增用户消息入口可将现场需求转成任务草稿。只有提取到消息文字才显示动作，点击后以首行预填标题、以文本预填提示，并尝试匹配会话 cwd 的工作区。控制器保存内存草稿，会话看板消费时清空并弹出新建表单。此刻没有创建卡片，也没有开始执行。用户须确认表单后才提交给宿主。成功创建和选择立即运行走两步，若创建成功而启动失败，界面回到该卡片而不自动重建。若工作区无法自动匹配，可查看和调整表单所用目标。新增项目可先选目录并填入路径，再由独立按钮确认建立工作区，目录选择本身只填表。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-task-board/src/host-service.ts:225-235](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-task-board/src/host-service.ts#L225-L235)

由宿主计时与恢复调度，重启不盲补已过期运行。

<details>
<summary>查看原文（11行）</summary>

```text
  start(): void {
    if (this.disposed || this.pollTimer !== undefined) return
    this.syncPowerReasons()
    this.pollTimer = this.timers.interval(() => { this.schedulePoll() }, sessionPollMs(this.sessionPollSeconds))
    this.schedulePoll()
    // Boot is a recovery point: an occurrence armed while the Host was down is
    // not replayed, and each schedule rolls to its next future target. A
    // schedule the Board should have served while running is then armed
    // normally by the timer below.
    this.recoverSchedule()
  }
```

</details>

**依据 2 · 源码核查**：[packages/dsh-task-board/src/host-service.ts:773-791](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-task-board/src/host-service.ts#L773-L791)

到期运行受账本预算控制。

<details>
<summary>查看原文（19行）</summary>

```text
    if (now - target > RECOVERY_TOLERANCE_MS) {
      this.recoverSchedule()
      return
    }
    const before = this.statusMap()
    for (const schedule of this.ledger.dueSchedules(now)) {
      // The ledger owns budget enforcement and one-shot termination for every due fire.
      this.dispatchRuns(
        this.ledger.openScheduled(schedule.taskId, now),
        {
          triggeredAt: now,
          timeZone: schedule.timeZone,
          mode: schedule.mode,
          ...(schedule.cron === undefined ? {} : { cron: schedule.cron }),
        },
      )
    }
    this.emitStatusChanges(before)
    this.armSchedule()
```

</details>

**依据 3 · 源码核查**：[packages/dsh-task-board/src/host-ledger.ts:1122-1147](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-task-board/src/host-ledger.ts#L1122-L1147)

拒绝、外部接管和真正打开执行使用不同分支。

<details>
<summary>查看原文（26行）</summary>

```text
    const before = this.document.tasks
    const [participant] = cascadeTargets(before, root.id)
    if (participant === undefined || participant.archivedAt !== undefined) return { runs: [], committed: false }
    if (hasOpenExecution(participant)) return { runs: [], committed: false }
    // Consult the gate before touching the document so an external hand-off needs no rollback.
    const decision: TaskBoardLaunchDecision | undefined = this.launchGate?.(participant, { trigger })
    if (decision?.kind === 'refuse') {
      // Scheduled occurrences skip a provider refusal; other triggers receive the provider error.
      if (progress !== undefined) return { runs: [], committed: false }
      throw new Error(`${decision.code}: ${decision.reason}`)
    }
    if (decision?.kind === 'external') {
      // External launches create no execution record; the provider closes the card with record-external-outcome.
      let handed: readonly TaskRecord[] = before.map(task => task.id === participant.id
        ? withStatus(participant, 'running', now)
        : task)
      if (progress !== undefined) handed = applyScheduleProgress(handed, root.id, progress, now)
      this.document.tasks = [...handed]
      this.commit()
      return { runs: [], committed: true }
    }
    const groupId = crypto.randomUUID()
    const base = rerun ? withStatus(participant, 'todo', now) : participant
    const opened = startExecution(base, now, crypto.randomUUID(), initiator, groupId, rework)
    let tasks: readonly TaskRecord[] = before.map(task => task.id === participant.id ? opened.task : task)
    if (progress !== undefined) tasks = applyScheduleProgress(tasks, root.id, progress, now)
```

</details>

**依据 4 · 源码核查**：[packages/dsh-task-board/src/client/user-message-action.tsx:94-108](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-task-board/src/client/user-message-action.tsx#L94-L108)

由用户消息预填标题、提示和可选工作区。

<details>
<summary>查看原文（15行）</summary>

```text
export function draftFromUserMessage(text: string, workspaceId?: string): ComposeTaskDraft {
  const normalized = text.trim()
  const firstLine = normalized
    .split(/\r?\n/)
    .map(line => line.trim())
    .find(line => line.length > 0) ?? ''
  const title = firstLine.length > DRAFT_TITLE_MAX_CHARS
    ? `${firstLine.slice(0, DRAFT_TITLE_MAX_CHARS - 1)}…`
    : firstLine
  return {
    title,
    prompt: normalized,
    ...(workspaceId !== undefined && workspaceId !== '' ? { workspaceId } : {}),
  }
}
```

</details>

**依据 5 · 源码核查**：[packages/dsh-task-board/src/client/user-message-action.tsx:144-170](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-task-board/src/client/user-message-action.tsx#L144-L170)

条件性消息按钮只触发草稿，不提交执行。

<details>
<summary>查看原文（27行）</summary>

```text
  resolveWorkspaceId?: WorkspaceIdResolver,
): () => void {
  const slots = (ctx as unknown as { slots?: SlotsFace }).slots
  if (typeof slots?.inject !== 'function' || typeof slots?.register !== 'function') {
    return () => {}
  }

  function UserMessageTaskAction({ messageId, sessionId, useChat }: UserMessageTaskActionProps): ReactNode {
    const selector = useCallback(
      (snapshot: ChatSnapshotLike) => extractUserMessageText(snapshot, messageId),
      [messageId],
    )
    const text = typeof useChat === 'function' ? useChat(selector) : ''
    if (text === '') return null
    const label = t('chat.turnIntoTask')
    return createElement(
      'button',
      {
        type: 'button',
        className: css.chatUserAction,
        'aria-label': label,
        title: label,
        'data-dsh-taskboard-action': 'turn-into-task',
        onClick: () => {
          const workspaceId = resolveSessionWorkspaceId(resolveWorkspaceId, sessionId)
          controller.openNewTaskWithDraft(draftFromUserMessage(text, workspaceId))
        },
```

</details>

**依据 6 · 源码核查**：[packages/dsh-task-board/src/client/index.ts:299-306](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-task-board/src/client/index.ts#L299-L306)

会话 cwd 查找已有工作区。

```text
    try {
      disposers.push(registerTaskBoardPanel(ctx, controller))
      disposers.push(registerTaskBoardSessionActivity(ctx, controller))
      disposers.push(registerUserMessageTaskAction(ctx, controller, (sessionId) => {
        const cwd = sessions.list.getSnapshot().byId[sessionId as never]?.cwd
        if (cwd === undefined || cwd === '') return undefined
        return workspaces.list.getSnapshot().items.find(item => item.path === cwd)?.workspaceId
      }))
```

**依据 7 · 源码核查**：[packages/dsh-task-board/src/core/controller.ts:267-279](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-task-board/src/core/controller.ts#L267-L279)

草稿存在控制器内存，被读取消费后清除。

<details>
<summary>查看原文（13行）</summary>

```text
  openNewTaskWithDraft(draft: ComposeTaskDraft): void {
    this.pendingComposeDraft = draft
    if (!this.boardOpen) {
      this.openBoard()
      return
    }
    this.notify()
  }

  consumeComposeDraft(): ComposeTaskDraft | undefined {
    const draft = this.pendingComposeDraft
    this.pendingComposeDraft = undefined
    return draft
```

</details>

**依据 8 · 源码核查**：[packages/dsh-task-board/src/client/board/TaskBoard.tsx:125-131](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-task-board/src/client/board/TaskBoard.tsx#L125-L131)

读取草稿预填并打开新卡表单。

```text
  useEffect(() => {
    const draft = controller.consumeComposeDraft?.()
    if (draft === undefined) return
    setNewTaskDraft(draft)
    setNewTaskDraftSeq(seq => seq + 1)
    setShowNew(true)
  }, [controller, snapshot])
```

**依据 9 · 源码核查**：[packages/dsh-task-board/src/client/board/TaskBoard.tsx:166-182](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-task-board/src/client/board/TaskBoard.tsx#L166-L182)

新项目路径由用户确认，成功获得 workspaceId 后才更新项目选择。

<details>
<summary>查看原文（17行）</summary>

```text
  const projects = snapshot.executionOptions.workspaces
  const canCreateProject = snapshot.canCreateWorkspace === true
  const submitNewProject = async (): Promise<void> => {
    const path = newProjectPath.trim()
    if (path === '') return
    setNewProjectPending(true)
    setNewProjectError(undefined)
    try {
      const created = await controller.createWorkspace(path)
      setProjectId(created.workspaceId)
      setShowNewProject(false)
      setNewProjectPath('')
    } catch (error) {
      setNewProjectError(error instanceof Error ? error.message : String(error))
    } finally {
      setNewProjectPending(false)
    }
```

</details>

**依据 10 · 源码核查**：[packages/dsh-task-board/src/client/board/TaskBoard.tsx:422-431](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-task-board/src/client/board/TaskBoard.tsx#L422-L431)

目录选择只是填表和关闭浏览。

<details>
<summary>查看原文（10行）</summary>

```text
          {browseProjectOpen && renderDirectoryDialog !== undefined && renderDirectoryDialog({
            open: true,
            busy: newProjectPending,
            onOpen: (picked) => {
              setNewProjectPath(picked)
              setNewProjectError(undefined)
              setBrowseProjectOpen(false)
            },
            onClose: () => { setBrowseProjectOpen(false) },
          })}
```

</details>

**依据 11 · 源码核查**：[packages/dsh-task-board/src/client/board/NewTaskModal.tsx:46-65](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-task-board/src/client/board/NewTaskModal.tsx#L46-L65)

将内容、工作区与既有默认值合并为可编辑表单。

<details>
<summary>查看原文（20行）</summary>

```text
export function NewTaskModal({ controller, onClose, initialTask, initialDraft, defaultWorkspaceId, onDuplicateSuccess, parentTask, phase }: NewTaskModalProps) {
  const isDuplicate = initialTask !== undefined
  const [title, setTitle] = useState(initialTask?.title ?? initialDraft?.title ?? '')
  const [description, setDescription] = useState(initialTask?.description ?? initialDraft?.description ?? '')
  const [prompt, setPrompt] = useState(initialTask?.prompt ?? initialDraft?.prompt ?? '')
  const [seed] = useState(() => {
    const source: CardTargetSource | undefined = parentTask !== undefined
      ? { kind: 'parent', task: parentTask }
      : initialTask !== undefined ? { kind: 'duplicate', task: initialTask } : undefined
    return resolveCardTargets(controller.getSnapshot().host?.cardDefaults, source)
  })
  // A subtask starts from its parent's execution contract (issue: subtask
  // inheritance); each picker below still overrides it for this card. The
  // permission stays UNSET unless a default supplies one: leaving it empty is
  // what makes the Host inherit the parent's binding together with its human
  // confirmation, while picking a value pins this card's own binding and
  // re-arms the gate. A parent's permission never travels here at all.
  const [workspaceId, setWorkspaceId] = useState(initialTask?.workspaceId ?? parentTask?.workspaceId ?? initialDraft?.workspaceId ?? defaultWorkspaceId ?? '')
  const [mode, setMode] = useState(seed.mode)
  const [permission, setPermission] = useState(seed.permission)
```

</details>

**依据 12 · 源码核查**：[packages/dsh-task-board/src/client/board/NewTaskModal.tsx:295-313](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-task-board/src/client/board/NewTaskModal.tsx#L295-L313)

创建失败保留表单，成功后的立即运行属于独立操作。

<details>
<summary>查看原文（19行）</summary>

```text
        : undefined,
    })
    if (task === undefined) {
      setPending(false)
      setError(controller.getSnapshot().transportError ?? t('new.required'))
      return
    }
    if (isDuplicate && archiveOriginal && initialTask !== undefined) {
      if (onDuplicateSuccess !== undefined) {
        await onDuplicateSuccess(initialTask.id)
      } else {
        await controller.archiveTask(initialTask.id)
      }
    }
    if (runAfterCreate) {
      const started = await controller.runTask(task.id)
      if (!started) controller.openTask(task.id)
    }
    onClose()
```

</details>

#### 缺口

- 未验证真实宿主重启和外部接管异常。
  **影响**：无法保证现场到点及时。
  **进一步探讨**：在隔离 profile 对照一次单次任务、手工会话和宿主重启结果。
- 未在真实浏览器和宿主执行消息入口与新项目操作。
  **影响**：不能证明正在输入的内容、切换项目及失败时的现场均符合所见状态。
  **进一步探讨**：在无害本地项目核对消息转草稿、取消、确认及创建后不运行的结果。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 工作区、预设和复用会话如何共同约束一次运行？

**研究主题**：功能与机制、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

执行从卡片及交接快照确定工作区、预设和权限。工作区找不到、预设不可用或复用会话的记录不匹配时需拒绝，不能继续把同一上下文解释为预期任务。含尚未完成的子卡时，此次父卡运行可能选派发预设，但不回写卡片持久配置。与原上下文不匹配时新建运行和针对原会话的返工必须区分，后者不能静默换到新的会话。真实权限依赖宿主执行接线，应回查实际会话的工作区和权限记录。

当前独立包把 DSH 声明基线由上版的 0.2.3-alpha.3 提升到 0.2.3-alpha.4，Cordis 开发依赖为 4.2.0-alpha.3 系列。会话、工作区控制器与宿主依赖需核查对应版本；没有消息槽位时的原看板入口可保留，实际宿主兼容性需要验证。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-task-board/src/host-runner.ts:274-313](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-task-board/src/host-runner.ts#L274-L313)

交接优先、预设可用性和复用前判断。

<details>
<summary>查看原文（40行）</summary>

```text
  async launch(task: TaskRecord, options: {
    reuseSessionId?: string
    promptContext?: PromptContext
    /** Forced preset overrides card and handover pins for this run only and must exist before session creation. */
    agentPreset?: string
    onSession?: (sessionId: string) => void
    /** Catalog is read once; absent capability evidence means no effort is sent. */
    catalog?: ModelCatalogView
  } = {}): Promise<string> {
    const workspaceId = task.handover?.workspaceId ?? task.workspaceId ?? this.recentWorkspaceId()
    const mode = options.agentPreset ?? task.handover?.mode ?? task.mode
    const permission = task.handover?.permission ?? task.permission

    if (workspaceId !== undefined && this.workspaceRegistry !== undefined) {
      if (!this.workspaceRegistry.list().some(item => item.id === workspaceId)) {
        throw new Error('workspace not found: ' + workspaceId)
      }
    }
    if (mode !== undefined) {
      const presets = await this.invoke('agentPresets', 'list', {}) as { presets?: readonly { id: string; broken?: string }[] }
      const preset = presets.presets?.find(item => item.id === mode)
      if (preset === undefined && options.agentPreset !== undefined) {
        throw new Error('agent preset not found: ' + mode + ' (a card with unfinished subtasks runs under the '
          + LIANGSHEN_PRESET_ID + ' preset, which this deployment does not serve)')
      }
      if (preset === undefined) throw new Error('agent preset not found: ' + mode)
      if (preset.broken !== undefined) throw new Error('agent preset is unavailable: ' + preset.broken)
      if (options.agentPreset !== undefined && this.faces.legacyAgentTeams?.() === true) {
        throw new Error(LEGACY_AGENT_TEAMS_REASON)
      }
    }
    const reused = options.reuseSessionId as ExecutionSessionId | undefined
    if (reused !== undefined) {
      try {
        // Assert the pinned preset against the one the session records before
// prompting. The reuse path must not call `session/create` (that would
// create or re-adopt a session the board only meant to continue), so
// the recorded preset is read through `session/projections` — the
// documented read that resolves NO Agent — and compared here. A card
// whose session was composed from a different preset now fails closed
```

</details>

**依据 2 · 源码核查**：[packages/dsh-task-board/src/host-service.ts:475-492](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-task-board/src/host-service.ts#L475-L492)

含未完子卡时只强制当次预设，复用和返工失败分别处理。

<details>
<summary>查看原文（18行）</summary>

```text
  private async launch(opened: OpenedRun, schedule?: ScheduledRunContext, freezeCatalog?: RunCatalogFreezer): Promise<void> {
    let attached: string | undefined
    try {
      // One run opens ONE session: the card's own. Its unfinished subtasks are
      // dispatched from inside that session, so a card that carries them is
      // forced under the dispatcher preset and told which cards to pick up. The
      // force is applied here, per execution; the card's stored `mode` is
      // never rewritten by it.
      const forcedPreset = this.ledger.hasOutstandingDescendants(opened.task.id) ? LIANGSHEN_PRESET_ID : undefined
      const descendants = forcedPreset === undefined ? [] : this.ledger.outstandingDescendants(opened.task.id)
      const rework = opened.execution.rework
      // A forced preset is not the card's own composition, so continuing a
      // session composed from another preset would be refused anyway: mint a
      // fresh one and run the tree the way this execution requires. A rework
      // has no such freedom — its whole point is the conversation the reviewer
      // read — so it fails instead of quietly opening a new one.
      let reuseSessionId: string | undefined
      if (rework === undefined) {
```

</details>

**依据 3 · 源码核查**：[packages/dsh-task-board/src/core/freeze-snapshot.ts:16-35](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-task-board/src/core/freeze-snapshot.ts#L16-L35)

冻结信息绑定实际可用模型与配置，记录随执行使用。

<details>
<summary>查看原文（20行）</summary>

```text
  | { ok: false; error: { code: string; message: string } }

const BEGIN = '<<<FREEZE'
const END = '>>>FREEZE'

const SECTION_KEYS: ReadonlyMap<string, SectionKey> = new Map([
  ['目标:', 'goal'],
  ['进度:', 'progress'],
  ['下一步:', 'next'],
])

type SectionKey = 'goal' | 'progress' | 'next'

const SECTION_ORDER: readonly SectionKey[] = ['goal', 'progress', 'next']

const SECTION_NAMES: Record<SectionKey, string> = {
  goal: '目标',
  progress: '进度',
  next: '下一步',
}
```

</details>

**依据 4 · 源码核查**：[packages/dsh-task-board/package.json:52-71](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-task-board/package.json#L52-L71)

运行 peer 与相关开发依赖升至 alpha.4，Cordis 升到 alpha.3。

<details>
<summary>查看原文（20行）</summary>

```text
  "peerDependencies": {
    "@deepseek-ai/dsh": ">=0.2.3-alpha.4",
    "react": "^19.3.1"
  },
  "dependencies": {
    "@deepseek-ai/schemastery": "~3.20.0-alpha.3",
    "marked": "^18.0.14"
  },
  "devDependencies": {
    "@deepseek-ai/cordis": "~4.2.0-alpha.3",
    "@deepseek-ai/dsh-agent": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-agent-preset-registry": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-attachment": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-api-gateway": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-api-remotes": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-api-session-controller": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-api-workspace-controller": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-client-connection": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-client-locale": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-client-store": "^0.2.3-alpha.4",
```

</details>

#### 缺口

- 缺宿主运行时的真实权限和工作区回执。
  **影响**：表单值不能替代实际执行环境。
  **进一步探讨**：用限定只读的任务对照卡片、执行快照和实际会话。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 执行账本与会话历史怎样决定结算，何时应视为还在等待？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

卡片状态可能由外部接管、其实际会话或父子关系影响，父卡结算产生的继承信息不能当成子会话独立输出。运行器先读会话流的开头快照，读不到时保留 pending；已完整扫过且没有完成记录的旧序号可跳过重复扫描。Host 仅在读出明确结束时更新账本，瞬时检查失败不会把未读懂的会话改成失败。结果验收要核对绑定 sessionId、原会话输出与完成来源，不能只凭列顺序。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-task-board/src/host-ledger.ts:1133-1147](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-task-board/src/host-ledger.ts#L1133-L1147)

外部接管和真正的执行记录不同。

<details>
<summary>查看原文（15行）</summary>

```text
    if (decision?.kind === 'external') {
      // External launches create no execution record; the provider closes the card with record-external-outcome.
      let handed: readonly TaskRecord[] = before.map(task => task.id === participant.id
        ? withStatus(participant, 'running', now)
        : task)
      if (progress !== undefined) handed = applyScheduleProgress(handed, root.id, progress, now)
      this.document.tasks = [...handed]
      this.commit()
      return { runs: [], committed: true }
    }
    const groupId = crypto.randomUUID()
    const base = rerun ? withStatus(participant, 'todo', now) : participant
    const opened = startExecution(base, now, crypto.randomUUID(), initiator, groupId, rework)
    let tasks: readonly TaskRecord[] = before.map(task => task.id === participant.id ? opened.task : task)
    if (progress !== undefined) tasks = applyScheduleProgress(tasks, root.id, progress, now)
```

</details>

**依据 2 · 源码核查**：[packages/dsh-task-board/src/host-runner.ts:556-584](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-task-board/src/host-runner.ts#L556-L584)

只复用已充分扫描的历史区间，读取失败待定。

<details>
<summary>查看原文（29行）</summary>

```text
      const iterator = stream[Symbol.asyncIterator]()
      const next = await iterator.next()
      if (typeof iterator.return === 'function') await iterator.return()
      const follow = next.done === true ? undefined : next.value as { type?: string; cursor?: number; records?: readonly SessionHistoryRecord[]; hasMore?: boolean }
      if (follow === undefined || follow.type !== 'snapshot' || typeof follow.cursor !== 'number' || follow.records === undefined || typeof follow.hasMore !== 'boolean') {
        return { outcome: 'pending', unreadable: true, reason: 'session/follow returned no opening frame' }
      }
      opening = { cursor: follow.cursor, records: follow.records, hasMore: follow.hasMore }
    } catch (error) {
      console.warn('[dsh-task-board] session/follow failed during execution inspection; keeping the outcome pending', error)
      return { outcome: 'pending', unreadable: true, reason: 'session/follow failed: ' + failureText(error) }
    }
    const openingEvents = opening.records.map(record => ({ event: recordEvent(record) }))
    const newestSeq = openingEvents.reduce<number | undefined>((newest, entry) => newest === undefined ? entry.event.seq : Math.max(newest, entry.event.seq), undefined)
    const scannedThrough = this.scanMemos.get(sessionId)
    if (newestSeq !== undefined && scannedThrough === newestSeq) return { outcome: 'pending' }
    // The memo is not only "nothing changed": it is the seq up to which a
    // COMPLETE walk already proved this execution has no completed turn. A
    // session log is append-only, so records at or below it can never acquire
    // one — this pass only has to examine what arrived after it. Without that,
    // a working teammate (whose roster entry never stops reporting `running`,
    // so every poll re-inspects it) re-read its whole history since the run
    // started once per poll: a 1200-record history cost 12 page RPCs and 1223
    // materialized records per session per poll, against 0 and 21 here.
    const oldestOpeningSeq = openingEvents.reduce<number | undefined>((oldest, entry) => oldest === undefined ? entry.event.seq : Math.min(oldest, entry.event.seq), undefined)
    const coveredThrough = scannedThrough !== undefined && oldestOpeningSeq !== undefined && oldestOpeningSeq <= scannedThrough
    const events: Array<{ event: { type: string; seq: number; time: number; data: unknown } }> = [...openingEvents]
    let beforeSeq: number | undefined
    let reachedExecutionBoundary = !opening.hasMore || coveredThrough
```

</details>

**依据 3 · 源码核查**：[packages/dsh-task-board/src/host-service.ts:673-698](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-task-board/src/host-service.ts#L673-L698)

Host 回读会话后结算，未知不提前落成。

<details>
<summary>查看原文（26行）</summary>

```text
  private async reconcileExecutions(
    sessions: readonly SessionSummary[],
    executions: readonly OpenExecutionReference[],
  ): Promise<void> {
    for (const execution of executions) {
      if (execution.sessionId === undefined) continue
      try {
        // Durable historical teammates may expose their completed turn while the roster still reports running.
        const result = await this.runner.inspect(execution.sessionId, execution.startedAt, sessions, {
          whileRunning: execution.teamMember,
        })
        if (result.outcome === 'pending') {
          if (result.unreadable === true) this.noteUnreadableInspection(execution, result.reason)
          else this.unreadablePolls.delete(execution.executionId)
          continue
        }
        this.unreadablePolls.delete(execution.executionId)
        this.settleAndNotify(execution.taskId, execution.executionId, result.outcome, 'error' in result ? result.error : undefined, result.summary)
      } catch {
        // A transient inspection failure never settles a running execution.
      }
    }
    const open = new Set(executions.map(execution => execution.executionId))
    for (const executionId of [...this.unreadablePolls.keys()]) {
      if (!open.has(executionId)) this.unreadablePolls.delete(executionId)
    }
```

</details>

#### 缺口

- 没有长历史与父子继承组合的运行回执。
  **影响**：吞吐和验收误判仍未知。
  **进一步探讨**：在独立 profile 比对父卡、子卡实际会话及结算来源。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么对照能验证看板减少漏执行与误验收？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

可以在隔离 profile 先建一张单次、只读、无需网络的仓库核查卡片。用原生手工开启相同会话对照，检查相同输入、权限、可用输出、漏跑和退出前开放执行。首轮要准备工作区与预设，之后付出模型、调度宿主资源和人工验收，实际耗时未知。若预设与实际会话无法匹配或无法取消计划，保留记录并回到手工。

待验证设计是按卡片同时显示会话来源、是否继承和是否已有独立结果。用同一父子卡与外部状态各一组对照，通过真实会话输出作为评分材料。若更丰富的回执无法减少把外部或继承结果当独立运行的错误，或者拖慢常规验收，就不采用该设计。

在此试用上追加一步消息转任务。先确认取消草稿后没有新卡，保存后出现卡片但不自动安排或运行，再用显式操作核对实际会话。项目路径仅靠浏览填充，测试时必须确认落在指定项目。用旧办法手动复制消息作对照，分别记录输入、确认和失败退路所耗时间。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-task-board/src/host-ledger.ts:1127-1147](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-task-board/src/host-ledger.ts#L1127-L1147)

提供可区分的触发、接管和执行状态。

<details>
<summary>查看原文（21行）</summary>

```text
    const decision: TaskBoardLaunchDecision | undefined = this.launchGate?.(participant, { trigger })
    if (decision?.kind === 'refuse') {
      // Scheduled occurrences skip a provider refusal; other triggers receive the provider error.
      if (progress !== undefined) return { runs: [], committed: false }
      throw new Error(`${decision.code}: ${decision.reason}`)
    }
    if (decision?.kind === 'external') {
      // External launches create no execution record; the provider closes the card with record-external-outcome.
      let handed: readonly TaskRecord[] = before.map(task => task.id === participant.id
        ? withStatus(participant, 'running', now)
        : task)
      if (progress !== undefined) handed = applyScheduleProgress(handed, root.id, progress, now)
      this.document.tasks = [...handed]
      this.commit()
      return { runs: [], committed: true }
    }
    const groupId = crypto.randomUUID()
    const base = rerun ? withStatus(participant, 'todo', now) : participant
    const opened = startExecution(base, now, crypto.randomUUID(), initiator, groupId, rework)
    let tasks: readonly TaskRecord[] = before.map(task => task.id === participant.id ? opened.task : task)
    if (progress !== undefined) tasks = applyScheduleProgress(tasks, root.id, progress, now)
```

</details>

**依据 2 · 源码核查**：[packages/dsh-task-board/src/host-service.ts:673-698](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-task-board/src/host-service.ts#L673-L698)

会话读取与结算结果可供界面解释。

<details>
<summary>查看原文（26行）</summary>

```text
  private async reconcileExecutions(
    sessions: readonly SessionSummary[],
    executions: readonly OpenExecutionReference[],
  ): Promise<void> {
    for (const execution of executions) {
      if (execution.sessionId === undefined) continue
      try {
        // Durable historical teammates may expose their completed turn while the roster still reports running.
        const result = await this.runner.inspect(execution.sessionId, execution.startedAt, sessions, {
          whileRunning: execution.teamMember,
        })
        if (result.outcome === 'pending') {
          if (result.unreadable === true) this.noteUnreadableInspection(execution, result.reason)
          else this.unreadablePolls.delete(execution.executionId)
          continue
        }
        this.unreadablePolls.delete(execution.executionId)
        this.settleAndNotify(execution.taskId, execution.executionId, result.outcome, 'error' in result ? result.error : undefined, result.summary)
      } catch {
        // A transient inspection failure never settles a running execution.
      }
    }
    const open = new Set(executions.map(execution => execution.executionId))
    for (const executionId of [...this.unreadablePolls.keys()]) {
      if (!open.has(executionId)) this.unreadablePolls.delete(executionId)
    }
```

</details>

**依据 3 · 源码核查**：[packages/dsh-task-board/src/core/controller.ts:341-349](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-task-board/src/core/controller.ts#L341-L349)

只有确认提交才请求创建卡片，并依据宿主回执取结果。

```text
  async createTaskConfirmed(input: NewTaskInput): Promise<TaskRecord | undefined> {
    if (this.deps.transport === undefined) return this.createTask(input)
    const id = this.uuid()
    const preview = applyCreateTask(this.tasks, input, this.now(), id, this.mirrorDepth(), undefined, this.hostState?.cardDefaults).task
    if (preview === undefined) return undefined
    return await this.commitRemote({ kind: 'create', id, input }, id)
      ? this.tasks.find(task => task.id === id)
      : undefined
  }
```

**依据 4 · 源码核查**：[packages/dsh-task-board/src/client/board/NewTaskModal.tsx:295-313](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-task-board/src/client/board/NewTaskModal.tsx#L295-L313)

创建失败与已创建但未启动是两种回退。

<details>
<summary>查看原文（19行）</summary>

```text
        : undefined,
    })
    if (task === undefined) {
      setPending(false)
      setError(controller.getSnapshot().transportError ?? t('new.required'))
      return
    }
    if (isDuplicate && archiveOriginal && initialTask !== undefined) {
      if (onDuplicateSuccess !== undefined) {
        await onDuplicateSuccess(initialTask.id)
      } else {
        await controller.archiveTask(initialTask.id)
      }
    }
    if (runAfterCreate) {
      const started = await controller.runTask(task.id)
      if (!started) controller.openTask(task.id)
    }
    onClose()
```

</details>

#### 缺口

- 没有同场景真实效率和误验收率。
  **影响**：只适合控制范围的试用。
  **进一步探讨**：记录测试卡片、会话证据和手工结果，再比验收耗时与误判。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
