# DSH Task Board

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[e7174d9](https://github.com/zhu1090093659/dsh-web/tree/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board)

<!-- BEGIN META -->
[![GitHub ★ 10,876](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10%2C876&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhu1090093659/dsh-web) [![npm 30d 67,931](https://img.shields.io/static/v1?label=npm+30d&message=67%2C931&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-client-ui-task-board) [![最新发布 2026-12-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-client-ui-task-board)
<!-- END META -->

> **功能**：把消息转成任务卡，支持宿主保存、会话执行和定时调度。

> **亮点**：从草稿、持久卡片到运行会话都有可检查的交接点，方便定位任务卡在哪一步。[Q01](#research-q01)[Q02](#research-q02)

> **主要限制**：父任务结论可以写成没有独立会话的子记录，历史不可读也可能结算失败。验收时必须检查实际产物。[Q03](#research-q03)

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
  - [Q01 · 点击消息后何时才有持久卡片？](#detail-section-11)
  - [Q02 · 手动和定时执行如何选择会话？](#detail-section-12)
  - [Q03 · 运行状态能否代替交付验收？](#detail-section-13)
  - [Q04 · 如何评估重复交接的净收益？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：开发者可把反复出现的回归检查从消息转成待确认任务。[Q01](#research-q01)

手工清单可直接记录验收件，但需要自行跟踪对话和运行时间。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 消息转卡 | 减少重复录入 | 仍需确认创建 |
| 运行绑定 | 定位任务会话 | 权限与预设需满足 |
| 计划调度 | 到期分派 | 依赖宿主持续运行 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 网页与宿主网关 | 远端任务必需 | 传递动作 | 本地卡不证明持久化 |
| 工作区和预设 | 执行需要 | 绑定目标 | 不符时启动受阻 |
| 可写账本和历史 | 持续跟踪需要 | 保存并结算 | 不可读时结果不明 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 开发者建测试工作区 | 确认费用与权限 |
| 创建 | 从消息打开草稿并确认 | 重开核对 ID |
| 运行 | 仅发起一次测试任务 | 检查绑定会话 |
| 验收 | 独立读取产物 | 不可读先排查再重试 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 宿主存储资源 | 核对工作区与权限 | 工时未测 |
| 持续使用 | 模型调用与调度资源 | 核查任务输出 | 单次费用未知 |
| 失败恢复 | 可能重复调用 | 排查已执行动作 | 重复损失未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 交接 | 保留消息正文 | 实际节时 |
| 结算 | 读取会话结束事件 | 业务是否合格 |

> **思考**：父任务结论可以写成没有独立会话的子记录，历史不可读也可能结算失败。验收时必须检查实际产物。[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：从草稿、持久卡片到运行会话都有可检查的交接点，方便定位任务卡在哪一步。[Q01](#research-q01)[Q02](#research-q02)

账本替换与会话事件读取各有失败语义，迁移时应保留待定和无法判断的区别。

<a id="detail-section-5"></a>

### 1.4 主要限制

父任务结论可以写成没有独立会话的子记录，历史不可读也可能结算失败。验收时必须检查实际产物。[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先手动运行一张测试卡，对照会话和产物后再考虑定时。遇到无法判断的失败，暂停新任务。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查本地运行与结算分支。来源提示效果及真实调度可靠性尚未验证。

- 已检查：作者 README、包清单、源码路径 packages/dsh-task-board/package.json、packages/dsh-task-board/cordis.patch.yml、packages/dsh-task-board/src/index.ts、packages/dsh-task-board/src/client/index.ts、packages/dsh-task-board/src/client/user-message-action.tsx、packages/dsh-task-board/src/core/controller.ts、packages/dsh-task-board/src/host-ledger.ts、packages/dsh-task-board/src/host-service.ts、packages/dsh-task-board/src/host-runner.ts、packages/dsh-task-board/src/core/subtask.ts 及固定范围 inventory；组件：packages/dsh-task-board。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：本地创建、执行、宿主计划与结果读取。未验证外部接管、全部子任务拓扑和长时间运行。
- 下一步：比较人工验收与来源标注样例，记录误判、重跑及费用。

**分析版本**

- **仓库**：[zhu1090093659/dsh-web](https://github.com/zhu1090093659/dsh-web)
- **版本号**：0.4.33（[固定提交 e7174d9](https://github.com/zhu1090093659/dsh-web/tree/e7174d92105a0264ea4c9389a6d870cf7aa93b61)）
- **版本日期**：2026-12-23（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可给结算状态补上结果来源与原件入口，比较误判和重复运行次数。[Q04](#research-q04)

比较人工验收与来源标注样例，记录误判、重跑及费用。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 505 | — | — | 28929 |
| .ts | source | 60 | 13224 | 11605 | 571 | — |
| .tsx | source | 22 | 5582 | 5210 | 104 | — |
| .ts | test | 86 | 22249 | 17599 | 2141 | — |
| .tsx | test | 34 | 8183 | 6377 | 736 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 61](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=61&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+created%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z) [![近30天关闭 61](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=61&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z)



统计日期：2026-12-23。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：从消息转成卡片后，怎样判断任务是否真正执行并交付？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 点击消息后何时才有持久卡片？

**研究主题**：功能与机制、贡献与相对优势、工程质量与复用

#### 完整回答

网页动作取消息文字和可解析的工作区，选第一条非空行作标题并保留完整去空白正文。点击打开草稿。标题被截断时尤其要检查正文与目标目录。连接宿主时确认创建先做本地预检，再发送带 ID 的创建请求，只有远端提交成功才查找返回的卡片。没有传输层时会使用本地创建分支，不能用它证明宿主持久化。

宿主检查重复 ID、启用的计划和任务输入，普通创建进入提交。失去锁时拒写；正常路径先写临时文件并同步，再重命名替换。相比直接把对话复制到备忘录，卡片有可回查身份和明确的提交边界。界面能打开草稿仍不足以证明创建成功，应重开看板核对 ID。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-task-board/package.json:23-40](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board/package.json#L23-L40)

声明双端依赖。

<details>
<summary>查看原文（18行）</summary>

```text
  "dsh": {
    "engines": {
      "dsh": ">=0.3.0-rc.4"
    },
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-connection",
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-ui-renderer",
        "@deepseek-ai/dsh-client-ui-layout",
        "@deepseek-ai/dsh-api-session-controller",
        "@deepseek-ai/dsh-api-workspace-controller",
        "@deepseek-ai/dsh-api-remotes",
        "@deepseek-ai/dsh-client-ui-workspace"
      ],
```

</details>

**依据 2 · 源码核查**：[packages/dsh-task-board/cordis.patch.yml:10-12](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board/cordis.patch.yml#L10-L12)

实际挂载。

```text
- insert:
    - id: ui-task-board
      name: '@linxin666/dsh-client-ui-task-board'
```

**依据 3 · 源码核查**：[packages/dsh-task-board/src/index.ts:421-433](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board/src/index.ts#L421-L433)

宿主注册与释放路由。

<details>
<summary>查看原文（13行）</summary>

```text
      for (const route of routes) disposers.push(ctx.webServer.register(route))
    } catch (error) {
      setToolsEnabled(false)
      for (const dispose of disposers) dispose()
      host.dispose()
      throw error
    }
    return () => {
      setToolsEnabled(false)
      for (const dispose of disposers) dispose()
      host.dispose()
    }
  }, 'task-board: host ledger, scheduler, and routes')
```

</details>

**依据 4 · 源码核查**：[packages/dsh-task-board/src/client/index.ts:302-305](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board/src/client/index.ts#L302-L305)

注册消息动作。

```text
      disposers.push(registerUserMessageTaskAction(ctx, controller, (sessionId) => {
        const cwd = sessions.list.getSnapshot().byId[sessionId as never]?.cwd
        if (cwd === undefined || cwd === '') return undefined
        return workspaces.list.getSnapshot().items.find(item => item.path === cwd)?.workspaceId
```

**依据 5 · 源码核查**：[packages/dsh-task-board/src/client/user-message-action.tsx:94-107](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board/src/client/user-message-action.tsx#L94-L107)

派生标题与正文。

<details>
<summary>查看原文（14行）</summary>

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
```

</details>

**依据 6 · 源码核查**：[packages/dsh-task-board/src/client/user-message-action.tsx:168-169](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board/src/client/user-message-action.tsx#L168-L169)

进入草稿。

```text
          const workspaceId = resolveSessionWorkspaceId(resolveWorkspaceId, sessionId)
          controller.openNewTaskWithDraft(draftFromUserMessage(text, workspaceId))
```

**依据 7 · 源码核查**：[packages/dsh-task-board/src/core/controller.ts:341-348](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board/src/core/controller.ts#L341-L348)

确认时区分本地与远端。

```text
  async createTaskConfirmed(input: NewTaskInput): Promise<TaskRecord | undefined> {
    if (this.deps.transport === undefined) return this.createTask(input)
    const id = this.uuid()
    const preview = applyCreateTask(this.tasks, input, this.now(), id, this.mirrorDepth(), undefined, this.hostState?.cardDefaults).task
    if (preview === undefined) return undefined
    return await this.commitRemote({ kind: 'create', id, input }, id)
      ? this.tasks.find(task => task.id === id)
      : undefined
```

**依据 8 · 源码核查**：[packages/dsh-task-board/src/host-ledger.ts:916-926](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board/src/host-ledger.ts#L916-L926)

创建校验。

<details>
<summary>查看原文（11行）</summary>

```text
      case 'create': {
        if (this.document.tasks.some(task => task.id === action.id)) throw new Error('task id already exists')
        const requested = action.input.schedule
        if (requested?.enabled === true && !this.validScheduleRequest(requested, now)) {
          throw new Error('invalid schedule')
        }
        const input = action.input.freeze === undefined || initiator === undefined || initiator === ''
          ? action.input
          : { ...action.input, freeze: { ...action.input.freeze, frozenBy: initiator } }
        const result = applyCreateTask(this.document.tasks, input, now, action.id, this.maxSubtaskDepth, timeZone(), this.cardDefaults())
        if (result.task === undefined) throw new Error(result.error ?? 'invalid task')
```

</details>

**依据 9 · 源码核查**：[packages/dsh-task-board/src/host-ledger.ts:1098-1100](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board/src/host-ledger.ts#L1098-L1100)

返回状态前提交。

```text
    // The run path already committed its execution or intercepted running state, so applying again would double-bump the revision.
    if (runs === undefined || !startCommitted) this.commit()
    return { state: this.state(), ...(runs === undefined ? {} : { runs }) }
```

**依据 10 · 源码核查**：[packages/dsh-task-board/src/host-ledger.ts:1496-1512](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board/src/host-ledger.ts#L1496-L1512)

锁检查与文件替换。

<details>
<summary>查看原文（17行）</summary>

```text
  private commit(bumpRevision = true): void {
    if (this.lockLost) {
      throw new Error(`refusing to write ${this.file}: ledger lock was lost to another owner`)
    }
    const prevRevision = this.document.revision
    if (bumpRevision) this.document.revision += 1
    mkdirSync(dirname(this.file), { recursive: true })
    const tmp = `${this.file}.tmp-${process.pid}-${crypto.randomUUID().slice(0, 8)}`
    let fd: number | undefined
    try {
      fd = openSync(tmp, 'w', 0o600)
      writeFileSync(fd, JSON.stringify(this.document, null, 2), { encoding: 'utf8' })
      fsyncSync(fd)
      closeSync(fd)
      fd = undefined
      try { chmodSync(tmp, 0o600) } catch { /* Windows ACLs own access */ }
      renameSync(tmp, this.file)
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 手动和定时执行如何选择会话？

**研究主题**：功能与机制、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

手动运行要经过支出检查和绑定确认检查，包含继承权限的情形。调度路径从非归档且已到时间的计划打开运行，交给调度分派。计划被发现和执行真正开始是两个阶段，排队期间宿主退出还可能取消未获得位置的任务。

启动时宿主将执行与会话关联。复用既有会话要核对预设，新建时缺少解析后的工作区会在创建前拒绝。两者都要应用指定权限，没有命令分派器或没有确认时抛错。最终提示以排队方式发送。因此有会话号也可能只到命名或权限阶段。遇到失败应先检查已有会话及操作痕迹，避免直接重跑。另需单独核对仍有未完成后代的父任务。宿主在此时解析分派预设，去掉首尾空白后若为空则使用默认值。只查看卡片所选预设可能误判实际执行者。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-task-board/src/host-service.ts:431-434](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board/src/host-service.ts#L431-L434)

手动运行前置检查和分派。

```text
    const before = this.statusMap()
    if (action.kind === 'run' || action.kind === 'rerun' || action.kind === 'rework') this.assertSpendCap()
    const result = this.ledger.applyRequest(requestId, this.withInheritedWorkspace(action, initiator), initiator, trigger)
    if (result.runs !== undefined) this.dispatchRuns(result.runs)
```

**依据 2 · 源码核查**：[packages/dsh-task-board/src/host-ledger.ts:1077-1091](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board/src/host-ledger.ts#L1077-L1091)

确认检查先于启动。

<details>
<summary>查看原文（15行）</summary>

```text
        const rework = action.kind === 'rework' ? this.reworkInput(task, action.instructions) : undefined
        // The confirmation gate judges the resolved binding, including permission inherited from an ancestor.
        const refusal = this.bindingRefusal(task)
        if (refusal !== undefined) throw new Error(bindingRefusalMessage(refusal, this.sessionDefaultPermission, 'run'))
        const started = this.startRun(
          task,
          now,
          initiator,
          action.kind !== 'run',
          undefined,
          rework,
          action.kind === 'run' ? trigger ?? 'manual' : action.kind === 'rerun' ? 'rerun' : 'manual',
        )
        runs = started.runs
        startCommitted = started.committed
```

</details>

**依据 3 · 源码核查**：[packages/dsh-task-board/src/host-ledger.ts:534-545](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board/src/host-ledger.ts#L534-L545)

挑选到期项。

<details>
<summary>查看原文（12行）</summary>

```text
  dueSchedules(now: number): DueScheduleReference[] {
    const due: DueScheduleReference[] = []
    for (const task of this.document.tasks) {
      if (task.archivedAt !== undefined) continue
      const schedule = task.schedule
      if (schedule === undefined || !schedule.enabled || schedule.nextRunAt === undefined || schedule.nextRunAt > now) continue
      due.push({
        taskId: task.id,
        mode: schedule.mode,
        ...(schedule.cron === undefined ? {} : { cron: schedule.cron }),
        timeZone: scheduleZone(schedule),
        nextRunAt: schedule.nextRunAt,
```

</details>

**依据 4 · 源码核查**：[packages/dsh-task-board/src/host-service.ts:814-826](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board/src/host-service.ts#L814-L826)

宿主打开定时运行。

<details>
<summary>查看原文（13行）</summary>

```text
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
```

</details>

**依据 5 · 源码核查**：[packages/dsh-task-board/src/host-service.ts:493-500](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board/src/host-service.ts#L493-L500)

退出时处理排队任务。

```text
    // Launches still waiting for a slot can never start now: settle them so
    // their cards leave the running column here, instead of waiting for the
    // next Host start's interrupted-start recovery. Launches already in flight
    // are left to finish — their session may already exist.
    const abandoned = this.launches.drain()
    if (abandoned.length > 0) {
      safeConsoleError(`[dsh-task-board] ${abandoned.length} run member(s) were still waiting for a launch slot when the Host stopped; each is settled as cancelled`)
    }
```

**依据 6 · 源码核查**：[packages/dsh-task-board/src/host-service.ts:554-570](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board/src/host-service.ts#L554-L570)

绑定执行和会话。

<details>
<summary>查看原文（17行）</summary>

```text
      const { catalog } = await (freezeCatalog ?? (() => this.readRunCatalog()))()
      const sessionId = await this.runner.launch(opened.task, {
        ...(reuseSessionId === undefined ? {} : { reuseSessionId }),
        ...(forcedPreset === undefined ? {} : { agentPreset: forcedPreset }),
        ...(promptContext === undefined ? {} : { promptContext }),
        catalog,
        onSession: (id) => {
          attached = id
          this.ledger.attachSession(opened.task.id, opened.execution.id, id)
        },
      })
      if (attached === undefined) this.ledger.attachSession(opened.task.id, opened.execution.id, sessionId)
    } catch (error) {
      const launchedSession = error instanceof SessionLaunchError ? error.sessionId : undefined
      if (launchedSession !== undefined) {
        this.ledger.attachSession(opened.task.id, opened.execution.id, launchedSession)
      }
```

</details>

**依据 7 · 源码核查**：[packages/dsh-task-board/src/host-runner.ts:322-348](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board/src/host-runner.ts#L322-L348)

预设复核与工作区限制。

<details>
<summary>查看原文（27行）</summary>

```text
        options.onSession?.(reused)
        await this.assertReusedPreset(reused, mode)
        await this.pinAndPrompt(reused, task, permission, options.promptContext, options.catalog)
      } catch (error) {
        throw new SessionLaunchError(reused, error)
      }
      return reused
    }
    // Nothing names a workspace and the deployment has none to resolve to, so
    // there is no place this run may legitimately start: `session.create` would
    // quietly land it in the Host process working directory (the desktop app's
    // profile directory). Refuse before the session exists, with the reason the
    // board settles the card with and the browser renders in the user's
    // language, so the fix (pick a workspace on the card) is what the user reads.
    if (workspaceId === undefined) throw new Error(MISSING_WORKSPACE_REASON)
    const created = await this.invoke('session', 'create', {
      workspaceId,
      ...(mode === undefined ? {} : { agentPreset: mode }),
    }) as { sessionId: ExecutionSessionId }
    const sessionId = created.sessionId
    options.onSession?.(sessionId)
    try {
      await this.invoke('session', 'rename', { sessionId, title: task.title })
      await this.pinAndPrompt(sessionId, task, permission, options.promptContext, options.catalog)
    } catch (error) {
      throw new SessionLaunchError(sessionId, error)
    }
```

</details>

**依据 8 · 源码核查**：[packages/dsh-task-board/src/host-runner.ts:415-420](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board/src/host-runner.ts#L415-L420)

权限命令需要成功回应。

```text
    if (permission !== undefined) {
      if (this.commands === undefined) throw new Error('permission command dispatcher is unavailable')
      const command = await this.commands.execute(sessionId, '/permission ' + permission, AbortSignal.timeout(30_000))
      if (command === undefined) throw new Error('permission command was not acknowledged')
      if (command.kind !== 'success') throw new Error(command.text ?? 'permission command failed')
    }
```

**依据 9 · 源码核查**：[packages/dsh-task-board/src/host-runner.ts:468-474](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board/src/host-runner.ts#L468-L474)

提示入队。

```text
    await this.invoke('session', 'prompt', {
      sessionId,
      requestId: 'task-board-' + crypto.randomUUID(),
      mode: 'queue' as const,
      content: [
        { type: 'text' as const, text: promptText(task, promptContext) },
        ...resolved.images,
```

**依据 10 · 源码核查**：[packages/dsh-task-board/src/host-service.ts:516-535](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board/src/host-service.ts#L516-L535)

检查后代并决定强制预设

<details>
<summary>查看原文（20行）</summary>

```text
      // forced under the dispatcher preset and told which cards to pick up. The
      // force is applied here, per execution; the card's stored `mode` is
      // never rewritten by it.
      const forcedPreset = this.ledger.hasOutstandingDescendants(opened.task.id) ? resolveParentDispatchPreset(this.parentDispatchPreset()) : undefined
      const descendants = forcedPreset === undefined ? [] : this.ledger.outstandingDescendants(opened.task.id)
      const rework = opened.execution.rework
      // A forced preset is not the card's own composition, so continuing a
      // session composed from another preset would be refused anyway: mint a
      // fresh one and run the tree the way this execution requires. A rework
      // has no such freedom — its whole point is the conversation the reviewer
      // read — so it fails instead of quietly opening a new one.
      let reuseSessionId: string | undefined
      if (rework === undefined) {
        reuseSessionId = forcedPreset === undefined ? await this.reuseSessionFor(opened.task) : undefined
      } else {
        if (forcedPreset !== undefined) throw new Error(REWORK_SESSION_REASON)
        reuseSessionId = await this.reworkSessionFor(opened.task)
      }
      // A cron-triggered run additionally states its own firing instant and
      // rule zone, so a scheduled job can resolve "today" without guessing.
```

</details>

**依据 11 · 源码核查**：[packages/dsh-task-board/src/core/subtask.ts:163-168](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board/src/core/subtask.ts#L163-L168)

空预设回退

```text
export const DEFAULT_PARENT_DISPATCH_PRESET = LIANGSHEN_PRESET_ID

export function resolveParentDispatchPreset(preset: string | undefined): string {
  const trimmed = preset?.trim() ?? ''
  return trimmed === '' ? DEFAULT_PARENT_DISPATCH_PRESET : trimmed
}
```

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 运行状态能否代替交付验收？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

本地检查器筛选开始时间后最早的结束事件，根据结束原因判定结果并可携带摘要。没有结束事件时保持待定。会话跟踪或分页失败会产生不可读标记，宿主连续多次收到该标记后会结算失败，并写明无法判断实际结果。这和任务代码运行失败含义不同，直接重试有重复副作用的风险。

另有父任务结论生成的记录，可以带外部标记却没有自己的会话号。统计独立完成工作时必须区分继承结论、外部结果和独立会话。即使会话正常结束，也需检查业务原件，例如测试输出与目标修订是否一致。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-task-board/src/host-runner.ts:566-570](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board/src/host-runner.ts#L566-L570)

跟踪失败。

```text
      opening = { cursor: follow.cursor, records: follow.records, hasMore: follow.hasMore }
    } catch (error) {
      console.warn('[dsh-task-board] session/follow failed during execution inspection; keeping the outcome pending', error)
      return { outcome: 'pending', unreadable: true, reason: 'session/follow failed: ' + failureText(error) }
    }
```

**依据 2 · 源码核查**：[packages/dsh-task-board/src/host-runner.ts:597-600](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board/src/host-runner.ts#L597-L600)

分页失败。

```text
      } catch (error) {
        console.warn('[dsh-task-board] session/page failed during execution inspection; keeping the outcome pending', error)
        return { outcome: 'pending', unreadable: true, reason: 'session/page failed: ' + failureText(error) }
      }
```

**依据 3 · 源码核查**：[packages/dsh-task-board/src/host-runner.ts:617-632](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board/src/host-runner.ts#L617-L632)

结束事件筛选与结果。

<details>
<summary>查看原文（16行）</summary>

```text
    const turnEnd = events
      .filter(entry => entry.event.type === 'turn/end' && (startedAt <= 0 || entry.event.time >= startedAt))
      .sort((a, b) => a.event.seq - b.event.seq)[0]
    if (turnEnd === undefined) {
      if (newestSeq !== undefined) this.scanMemos.set(sessionId, newestSeq)
      return { outcome: 'pending' }
    }
    this.scanMemos.delete(sessionId)
    const closing = executionSummaryOf(events.map(entry => entry.event), startedAt)
    const carried = closing === undefined ? {} : { summary: closing }
    const reason = nonCompletedTurnEnd(turnEnd.event.data)
    if (reason === undefined) return { outcome: 'succeeded' as const, ...carried }
    // Preserve the historical error wording; every other non-completed reason is reported as failure.
    return reason === 'error'
      ? { outcome: 'failed', error: 'agent turn ended with an error', ...carried }
      : { outcome: 'failed', error: 'agent turn ended without completing: ' + reason, ...carried }
```

</details>

**依据 4 · 源码核查**：[packages/dsh-task-board/src/host-service.ts:717-728](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board/src/host-service.ts#L717-L728)

待定分支与结算。

<details>
<summary>查看原文（12行）</summary>

```text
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
```

</details>

**依据 5 · 源码核查**：[packages/dsh-task-board/src/host-service.ts:760-771](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board/src/host-service.ts#L760-L771)

连续不可读转失败。

<details>
<summary>查看原文（12行）</summary>

```text
    if (polls === 1) {
      safeConsoleError('[dsh-task-board] execution session ' + (execution.sessionId ?? 'unknown')
        + ' history is unreadable; it stays pending for up to ' + UNREADABLE_SETTLE_POLLS + ' polls: ' + detail)
    }
    if (polls < UNREADABLE_SETTLE_POLLS) return
    this.unreadablePolls.delete(execution.executionId)
    this.settleAndNotify(
      execution.taskId,
      execution.executionId,
      'failed',
      'execution session history is unreadable (' + UNREADABLE_SETTLE_POLLS + ' consecutive polls); the outcome cannot be determined: ' + detail,
    )
```

</details>

**依据 6 · 源码核查**：[packages/dsh-task-board/src/host-ledger.ts:838-848](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board/src/host-ledger.ts#L838-L848)

父运行派生记录。

<details>
<summary>查看原文（11行）</summary>

```text
      const inherited: ExecutionRecord = {
        id: crypto.randomUUID(),
        sessionId: undefined,
        startedAt: now,
        endedAt: now,
        result: verdict,
        error: note,
        initiatedBy: PARENT_RUN_INITIATOR_PREFIX + root.id,
        external: true,
        runGroupId: groupId,
      }
```

</details>

**依据 7 · 源码核查**：[packages/dsh-task-board/src/host-ledger.ts:983-989](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board/src/host-ledger.ts#L983-L989)

外部结果另有处理。

```text
      case 'record-external-outcome': {
        const task = this.document.tasks.find(item => item.id === action.taskId)
        if (task === undefined) throw new Error('task not found')
        if (task.archivedAt !== undefined) throw new Error('archived task is read-only')
        if (hasOpenExecution(task)) throw new Error('running task cannot receive an external outcome')
        if (action.executionId !== undefined && task.executions.some(entry => entry.id === action.executionId)) {
          throw new Error('execution id already recorded')
```

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何评估重复交接的净收益？

**研究主题**：场景与需求、效果与总成本、采用判断、新假设与验证

#### 完整回答

适合从讨论里反复整理回归任务的开发者。原来要复制上下文、另记执行时间和查找结果，转卡可减少重复录入，仍要人工确认目标工作区、模型费用和验收命令。只做一次的小修改通常直接在对话里完成更合适。先以隔离工作区的小型只读任务试跑，核实会话、输出和支出，再决定是否启用计划。退出时停用计划并核查已经排队和启动的运行。

可试验给每张已结算卡标明结果来源、会话和产物链接。将继承成功、历史不可读、正常结束但缺产物混入样例，与只看状态的方式对比。按独立产物验收通过的任务记录误判数、重复调用费和人工核对时间。若误判不降或核验更慢，就保留手工验收单。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-task-board/src/host-ledger.ts:838-848](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board/src/host-ledger.ts#L838-L848)

无独立会话的结果样例。

<details>
<summary>查看原文（11行）</summary>

```text
      const inherited: ExecutionRecord = {
        id: crypto.randomUUID(),
        sessionId: undefined,
        startedAt: now,
        endedAt: now,
        result: verdict,
        error: note,
        initiatedBy: PARENT_RUN_INITIATOR_PREFIX + root.id,
        external: true,
        runGroupId: groupId,
      }
```

</details>

**依据 2 · 源码核查**：[packages/dsh-task-board/src/host-service.ts:760-771](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board/src/host-service.ts#L760-L771)

无法判断也会落到失败。

<details>
<summary>查看原文（12行）</summary>

```text
    if (polls === 1) {
      safeConsoleError('[dsh-task-board] execution session ' + (execution.sessionId ?? 'unknown')
        + ' history is unreadable; it stays pending for up to ' + UNREADABLE_SETTLE_POLLS + ' polls: ' + detail)
    }
    if (polls < UNREADABLE_SETTLE_POLLS) return
    this.unreadablePolls.delete(execution.executionId)
    this.settleAndNotify(
      execution.taskId,
      execution.executionId,
      'failed',
      'execution session history is unreadable (' + UNREADABLE_SETTLE_POLLS + ' consecutive polls); the outcome cannot be determined: ' + detail,
    )
```

</details>

**依据 3 · 源码核查**：[packages/dsh-task-board/src/host-runner.ts:468-474](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-task-board/src/host-runner.ts#L468-L474)

运行包含实际模型提示。

```text
    await this.invoke('session', 'prompt', {
      sessionId,
      requestId: 'task-board-' + crypto.randomUUID(),
      mode: 'queue' as const,
      content: [
        { type: 'text' as const, text: promptText(task, promptContext) },
        ...resolved.images,
```

#### 缺口

- 缺少同工作区与模型下的交接记录。
  **影响**：无法确认每次合格任务的节时与费用。
  **进一步探讨**：对照手工交接和卡片流程，计入失败重跑。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
