# DSH Task Board

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[5d92795](https://github.com/zhu1090093659/dsh-web/tree/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-task-board)

<!-- BEGIN META -->
[![GitHub ★ 10,695](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10%2C695&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhu1090093659/dsh-web) [![npm 30d 98,825](https://img.shields.io/static/v1?label=npm+30d&message=98%2C825&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-client-ui-task-board) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-client-ui-task-board)
<!-- END META -->

> **功能**：DSH Web 任务看板，可通过宿主记账、按计划启动真实会话并追踪执行。

> **亮点**：[Q01](#research-q01) 在宿主调度卡片，[Q02](#research-q02) 在提示前绑定并检查执行会话。

> **主要限制**：[Q03](#research-q03) 继承结果与独立运行不同，错过时点也不补跑。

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
  - [Q01 · 看板适合何种任务，关页面后由谁决定是否执行？](#detail-section-11)
  - [Q02 · 旧会话复用为何要检查预设，工作区和权限在哪一步锁定？](#detail-section-12)
  - [Q03 · 父子卡的记录和真实会话结算如何区分？](#detail-section-13)
  - [Q04 · 怎样限定试用，验证新增来源展示是否减少误验收？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在同一工作区重复进行只读核查时，将手工发起和查结果组织到一张卡。

原 Web 可手动提交一个核查会话。插件增加卡片、调度和后续关联。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 定时卡片 | 重复安排只读核查 | 漏过时点需重新决定 |
| 会话执行 | 生成实际会话与权限 | 核真实输出 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Host、工作区和预设 | 必需 | 创建或复用会话 | 明确拒绝 |
| 批准的权限配置 | 执行必需 | 核对运行范围 | 停止发送 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户设置临时只读任务 | 有真实结果判据 |
| 执行 | Host 关联会话和权限 | 检查实际输出 |
| 退出 | 用户取消排期并核查 | 无开放任务 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主与配置未知 | 建卡和对照条件 | 未执行 |
| 持续 | 模型与宿主使用未知 | 核实际结果 | 收益未测 |
| 恢复 | 重跑量未知 | 核漏跑及权限 | 不根据状态盲重试 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 调度 | 宿主拒绝漏跑 | 真实唤醒行为 |
| 任务可追溯 | 会话及继承区分 | 正确率 |

> **思考**：[Q03](#research-q03) 继承结果与独立运行不同，错过时点也不补跑。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 在宿主调度卡片，[Q02](#research-q02) 在提示前绑定并检查执行会话。

将调度、会话绑定、权限检查和继承结论区分，避免状态掩盖执行条件。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 继承结果与独立运行不同，错过时点也不补跑。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先做一张只读单次卡，读回真实会话然后清除排期。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查固定子包及执行入口，未运行宿主、模型、权限或排程。

- 已检查：作者 README、包清单、源码路径 packages/dsh-task-board/cordis.patch.yml、packages/dsh-task-board/src/host-ledger.ts、packages/dsh-task-board/src/host-routes.ts、packages/dsh-task-board/src/host-runner.ts、packages/dsh-task-board/src/index.ts 及固定范围 inventory；组件：packages/dsh-task-board。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：抽查子包宿主、账本、运行器与路由依赖。未审远程桥及运行环境。
- 下一步：以已知只读任务对照权限、源工作区、实际结果及错过时点。未执行。

**分析版本**

- **仓库**：[zhu1090093659/dsh-web](https://github.com/zhu1090093659/dsh-web)
- **版本号**：0.4.22（[固定提交 5d92795](https://github.com/zhu1090093659/dsh-web/tree/5d92795af3ffef7714680bd880df7459112c671b)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 显示继承、实际会话和结算来源以减少误验收，尚未验证。

以已知只读任务对照权限、源工作区、实际结果及错过时点。未执行。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 503 | — | — | 28037 |
| .ts | source | 72 | 20690 | 12266 | 7270 | — |
| .tsx | source | 23 | 7085 | 5431 | 1391 | — |
| .ts | test | 82 | 22950 | 16648 | 3922 | — |
| .tsx | test | 33 | 8597 | 6131 | 1440 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 105](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=105&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+created%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z) [![近30天关闭 107](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=107&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：确认任务卡如何触发真实执行，区分漏跑、权限失败和继承结论。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 看板适合何种任务，关页面后由谁决定是否执行？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

反复做只读仓库核查的 DSH 用户可以先建立任务卡，再从同一会话核对执行。补丁挂载宿主和 Web 声明的子包，宿主设置并启动服务，不把调度交给浏览器。新版把启动并行宽度和日预算读取纳入宿主配置，预算只覆盖代码支持的路径，不能从看到卡片推断按时运行。宿主恢复会略过已过期的单次执行，重复任务调整下一时刻并保留 missed。相较手工发会话，增量是调度状态和固定入口都可回查。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-task-board/cordis.patch.yml:6-12](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-task-board/cordis.patch.yml#L6-L12)

子包挂载。

```text
# The row is a bare plugin by package name: the node half (exports ".") runs
# in the host process (the system-prompt announcement section), and the
# `dsh.client` declaration in package.json makes the browser half
# (exports "./client", served at /plugins/<id>/client.js) load in the web GUI.
- insert:
    - id: ui-task-board
      name: '@linxin666/dsh-client-ui-task-board'
```

**依据 2 · 源码核查**：[packages/dsh-task-board/src/index.ts:540-575](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-task-board/src/index.ts#L540-L575)

宿主读取执行资源与权限控制。

<details>
<summary>查看原文（36行）</summary>

```text
function applyImpl(ctx: Context, config?: Config): void {
  /** Current master switch (the browser half reads the same field from its own form). */
  const enabled = (): boolean => readConfigField(config?.enabled, true)
  /** Current announcement flag. */
  const announceToAgent = (): boolean => readConfigField(config?.announceToAgent, DEFAULT_ANNOUNCE)
  /** Current idle-sleep protection flag. */
  const preventIdleSleep = (): boolean => readConfigField(config?.preventIdleSleep, false)
  /** Current subtask depth limit (read live: the settings card edits it in place). */
  const maxSubtaskDepth = (): number => readConfigField(config?.maxSubtaskDepth, DEFAULT_SUBTASK_DEPTH)
  /** Current roster-poll cadence in seconds (read live: the settings card edits it in place). */
  const sessionPollSeconds = (): number => readConfigField(config?.sessionPollSeconds, DEFAULT_SESSION_POLL_SECONDS)
  /**
   * Current run-launch admission width. Read live on every admission, so the
   * settings card bounds the next launch of a run that is still queueing without
   * remounting the row; the Host clamps a hand-edited value into the schema range.
   */
  const runLaunchWidth = (): number => readConfigField(config?.runLaunchWidth, DEFAULT_RUN_LAUNCH_WIDTH)
  /**
   * Current daily token cap, read at each gate like the width above. The value
   * decides first: 0 — the default — ends the gate before a file is opened, so
   * a board that never set a cap pays nothing for it.
   */
  const spendBudgetTokens = (): number => readConfigField(config?.spendBudgetTokens, DEFAULT_SPEND_BUDGET_TOKENS)
  /**
   * The baseline the permission confirmation gate judges against: the row's own
   * `sessionDefaultPermission` when the deployment pins one, otherwise the Host's
   * default preset. Read per call through the ledger, so a Host Settings change
   * reaches the running board without remounting the row; the fail-safe default
   * still applies when no catalog is available.
   */
  const sessionDefaultPermission = (): TaskPermission =>
    config?.sessionDefaultPermission ?? resolveHostDefaultPermission(ctx) ?? DEFAULT_SESSION_PERMISSION

  // The catalog reader needs the service, and the service needs the reader;
  // the reader only runs after start(), so a late holder is enough.
  let hostForCatalog: TaskBoardHostService | undefined
```

</details>

**依据 3 · 源码核查**：[packages/dsh-task-board/src/index.ts:639-660](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-task-board/src/index.ts#L639-L660)

配置完成后在宿主启动。

<details>
<summary>查看原文（22行）</summary>

```text
  })
  hostForCatalog = host
  // Configuration before start(): a disabled row must not take the first
  // scheduler tick, which would roll schedules the board is not running.
  host.setConfiguration(enabled(), preventIdleSleep(), sessionPollSeconds())
  host.start()

  // External providers. The board publishes its registration service so any
  // provider package can resolve it and admit itself; the board itself knows
  // no provider vocabulary. A capture-only test context implements no service
  // registry and the board still serves its own surfaces.
  //
  // The same service carries the read/write face an in-process consumer drives
  // the board through — the remote bridge's board plugin reads and applies over
  // it instead of opening an HTTP surface of its own, which the board's routes
  // would refuse anyway (their guard admits a browser-shaped request, not a
  // process). Every member is a forward of the Host service method of the same
  // name: no gate, no normalization and no state lives here, so a consumer
  // reaching the board this way is refused by exactly what refuses a browser.
  if (typeof (ctx as { provide?: unknown }).provide === 'function') {
    ctx.provide(TASK_BOARD_SERVICE_NAME, {
      registerExtension: (extension: TaskBoardExtension) => host.registerExtension(extension),
```

</details>

**依据 4 · 源码核查**：[packages/dsh-task-board/src/host-ledger.ts:998-1018](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-task-board/src/host-ledger.ts#L998-L1018)

进程恢复时错过时点处理。

<details>
<summary>查看原文（21行）</summary>

```text
   * target; a one-shot whose instant has passed is stopped as missed, because
   * there is no later occurrence left to run. Rendering the missed occurrence
   * is deliberately not attempted: the ACL of a card that fired hours ago is
   * stale, and the board's own recovery contract is "missed triggers are
   * skipped, never replayed".
   */
  skipMissed(now: number): void {
    let changed = false
    this.document.tasks = this.document.tasks.map(task => {
      const schedule = task.schedule
      if (schedule === undefined || !schedule.enabled || schedule.nextRunAt === undefined || schedule.nextRunAt > now) return task
      changed = true
      if (schedule.mode === 'once') {
        return withSchedule(task, { enabled: false, nextRunAt: undefined, endedAt: now, endedReason: 'missed' }, now)
      }
      const next = nextRunAtMs(schedule.cron ?? '', now, scheduleZone(schedule))
      if (next === undefined) {
        return withSchedule(task, { enabled: false, nextRunAt: undefined, endedAt: now, endedReason: 'no-target' }, now)
      }
      return withSchedule(task, { nextRunAt: next, skippedAt: now, skippedReason: 'missed' }, now)
    })
```

</details>

#### 缺口

- 未运行真实休眠恢复及任务。
  **影响**：不把配置为定时当作 SLA。
  **进一步探讨**：固定单次只读任务，分别验证待运行、成功和过期。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 旧会话复用为何要检查预设，工作区和权限在哪一步锁定？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

运行器选用交接 bundle 中的工作区、预设和权限，优先于旧字段；缺工作区会拒绝，避免落入宿主默认目录。复用路径先让 Host 绑定实际会话，再核查前次会话投影上的预设，随后才发计划提示。预设不同不能静默继续。权限设置通过宿主命令，未确认、报错或服务缺失会中止该发送过程。即使执行记账出现 sessionId，也需区分预设失败和真的排队。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-task-board/src/host-runner.ts:540-565](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-task-board/src/host-runner.ts#L540-L565)

交接、目录存在性及预设。

<details>
<summary>查看原文（26行）</summary>

```text
    // A handover bundle overrides the legacy pin fields: the bundle is the
    // authoritative execution triplet for a continuation card (issue #5). A
    // card that pins nothing is resolved to the deployment's most recently used
    // workspace instead of being left to `session.create`, whose own fallback is
    // the Host process working directory (the desktop app's profile directory) —
    // never the project the user was in when the card was written. A deployment
    // with no workspace to offer gets a refusal below, not that fallback.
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
      // A forced preset is the run's shape, not a stored preference: a
      // deployment that does not serve it (the `liangshen` dispatcher preset is
      // shipped by packages/dsh-liangshen) cannot run this card the way its tree
      // requires, so the run fails closed with the reason readable on the card.
      if (preset === undefined && options.agentPreset !== undefined) {
        throw new Error('agent preset not found: ' + mode + ' (a card with unfinished subtasks runs under the '
          + LIANGSHEN_PRESET_ID + ' preset, which this deployment does not serve)')
```

</details>

**依据 2 · 源码核查**：[packages/dsh-task-board/src/host-runner.ts:587-620](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-task-board/src/host-runner.ts#L587-L620)

会话复用、验证与未找到工作区的拒绝。

<details>
<summary>查看原文（34行）</summary>

```text
        // prompting. The reuse path must not call `session/create` (that would
        // create or re-adopt a session the board only meant to continue), so
        // the recorded preset is read through `session/projections` — the
        // documented read that resolves NO Agent — and compared here. A card
        // whose session was composed from a different preset now fails closed
        // instead of silently running under the wrong composition, matching
        // the fresh branch's `agentPreset` assertion (issue #1708).
        // Report the session before anything is queued into it, so the board
        // can bind the execution first and a completion claim can never arrive
        // at the gate without its binding.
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
```

</details>

**依据 3 · 源码核查**：[packages/dsh-task-board/src/host-runner.ts:729-742](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-task-board/src/host-runner.ts#L729-L742)

权限约定持有实际命令回执。

<details>
<summary>查看原文（14行）</summary>

```text
  private async pinAndPrompt(
    sessionId: ExecutionSessionId,
    task: TaskRecord,
    permission: TaskPermission | undefined,
    context: PromptContext = {},
    catalog?: ModelCatalogView,
  ): Promise<void> {
    if (permission !== undefined) {
      if (this.commands === undefined) throw new Error('permission command dispatcher is unavailable')
      const command = await this.commands.execute(sessionId, '/permission ' + permission, AbortSignal.timeout(30_000))
      if (command === undefined) throw new Error('permission command was not acknowledged')
      if (command.kind !== 'success') throw new Error(command.text ?? 'permission command failed')
    }
    // The effort is bound to the model route the execution runs at. A card that
```

</details>

#### 缺口

- 未实测旧会话冷启动及预设变更。
  **影响**：不能用某一张卡的历史状态推导后续权限有效。
  **进一步探讨**：在两个测试工作区分别核对匹配、配置过期和不允许权限。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 父子卡的记录和真实会话结算如何区分？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用、效果与总成本

#### 完整回答

宿主账本同时处理运行记录及父卡给未独立完成的后代留下的继承 verdict；记录有不同 initiatedBy 语义，不能拿继承结果当作子任务自己的运行。漏跑状态也不能当作失败后自动补跑。可确认的验收证据至少包括实际绑定的 sessionId、这个会话的独立输出与账本中的来源。不然即使卡片进入完成状态也应回实际执行记录。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-task-board/src/host-ledger.ts:101-111](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-task-board/src/host-ledger.ts#L101-L111)

继承结果使用单独的来源前缀。

<details>
<summary>查看原文（11行）</summary>

```text
 * Prefix of the `initiatedBy` an inherited descendant verdict carries. The Host
 * recorded it on the run card's behalf (see `inheritVerdictForDescendants`), not
 * an outside agent that reported its own work.
 */
export const PARENT_RUN_INITIATOR_PREFIX = 'parent-run:'

/** Minimal value copy used by the Host session monitor. */
export interface OpenExecutionReference {
  readonly taskId: string
  readonly executionId: string
  readonly sessionId: string | undefined
```

</details>

**依据 2 · 源码核查**：[packages/dsh-task-board/src/host-ledger.ts:998-1018](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-task-board/src/host-ledger.ts#L998-L1018)

确认调度过期分支。

<details>
<summary>查看原文（21行）</summary>

```text
   * target; a one-shot whose instant has passed is stopped as missed, because
   * there is no later occurrence left to run. Rendering the missed occurrence
   * is deliberately not attempted: the ACL of a card that fired hours ago is
   * stale, and the board's own recovery contract is "missed triggers are
   * skipped, never replayed".
   */
  skipMissed(now: number): void {
    let changed = false
    this.document.tasks = this.document.tasks.map(task => {
      const schedule = task.schedule
      if (schedule === undefined || !schedule.enabled || schedule.nextRunAt === undefined || schedule.nextRunAt > now) return task
      changed = true
      if (schedule.mode === 'once') {
        return withSchedule(task, { enabled: false, nextRunAt: undefined, endedAt: now, endedReason: 'missed' }, now)
      }
      const next = nextRunAtMs(schedule.cron ?? '', now, scheduleZone(schedule))
      if (next === undefined) {
        return withSchedule(task, { enabled: false, nextRunAt: undefined, endedAt: now, endedReason: 'no-target' }, now)
      }
      return withSchedule(task, { nextRunAt: next, skippedAt: now, skippedReason: 'missed' }, now)
    })
```

</details>

**依据 3 · 源码核查**：[packages/dsh-task-board/src/host-ledger.ts:1083-1095](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-task-board/src/host-ledger.ts#L1083-L1095)

出具结果并处理后代结论。

<details>
<summary>查看原文（13行）</summary>

```text
    // A team run is governed by its Lead: the Lead's own outcome closes whatever
    // the Team still holds open, so the tree can never wait on a teammate that
    // will never report one.
    if (task.teamRun === true
      && this.closeTeamMembers(taskId, groupId, execution.ownResult ?? outcome, execution.ownError ?? error, now)) changed = true
    if (this.settleCascade(taskId, groupId, now)) changed = true
    // The run's own card may now be terminal: hand its verdict down to the
    // subtasks it was expected to dispatch.
    if (this.inheritVerdictForDescendants(taskId, executionId, groupId, now)) changed = true
    if (changed) this.commit()
  }

  /**
```

</details>

#### 缺口

- 未验证多层卡同时打开和迟到事件。
  **影响**：无法由统计卡片状态推断独立任务成功率。
  **进一步探讨**：用父卡及两个独立子卡记录最终事件与继承边界。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样限定试用，验证新增来源展示是否减少误验收？

**研究主题**：采用判断、新假设与验证、效果与总成本、依赖、兼容与流程

#### 完整回答

只在独立 profile 建一张只读、单次、无网络需求的卡。用原 Web 手工跑同一任务，对照合格输出、时间、权限和退出。首次要核宿主路由、工作区与预设；持续消耗指标和人工看回执，尚未量化；失败后应取消排程并检查没有开放执行。若通过受管代理操作，须由该部署独立确认访问及身份，不能沿用本地假设。假设是将继承来源、实际 sessionId 与结算材料同时显示，帮助区分拆分后卡片状态。若不能减少误验收，保留手工来源核对。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-task-board/src/host-ledger.ts:101-111](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-task-board/src/host-ledger.ts#L101-L111)

继承状态有来源区别。

<details>
<summary>查看原文（11行）</summary>

```text
 * Prefix of the `initiatedBy` an inherited descendant verdict carries. The Host
 * recorded it on the run card's behalf (see `inheritVerdictForDescendants`), not
 * an outside agent that reported its own work.
 */
export const PARENT_RUN_INITIATOR_PREFIX = 'parent-run:'

/** Minimal value copy used by the Host session monitor. */
export interface OpenExecutionReference {
  readonly taskId: string
  readonly executionId: string
  readonly sessionId: string | undefined
```

</details>

**依据 2 · 源码核查**：[packages/dsh-task-board/src/host-runner.ts:594-602](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-task-board/src/host-runner.ts#L594-L602)

实际会话绑定在发送前。

```text
        // Report the session before anything is queued into it, so the board
        // can bind the execution first and a completion claim can never arrive
        // at the gate without its binding.
        options.onSession?.(reused)
        await this.assertReusedPreset(reused, mode)
        await this.pinAndPrompt(reused, task, permission, options.promptContext, options.catalog)
      } catch (error) {
        throw new SessionLaunchError(reused, error)
      }
```

**依据 3 · 源码核查**：[packages/dsh-task-board/src/host-routes.ts:119-132](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-task-board/src/host-routes.ts#L119-L132)

远端模式存在独立设置门槛。

<details>
<summary>查看原文（14行）</summary>

```text
function resolveAccess(access: TaskBoardRouteAccess): ResolvedRouteAccess {
  const trustedProxyHosts = new Set<string>()
  for (const authority of access.trustedProxyHosts ?? []) {
    const parsed = parseAuthority(authority)
    if (parsed === undefined || parsed.canonical !== authority.toLowerCase()) {
      throw new Error(`task-board: trustedProxyHosts entry ${JSON.stringify(authority)} is not a canonical host[:port] authority`)
    }
    trustedProxyHosts.add(parsed.canonical)
  }
  if (trustedProxyHosts.size > 0 && (access.proxyToken === undefined || access.proxyToken === '')) {
    throw new Error('task-board: authenticated proxy hosts require a non-empty proxy token')
  }
  return {
    trustedProxyHosts,
```

</details>

#### 缺口

- 无同条件任务和真实访问验证。
  **影响**：仅支持隔离试用，不推广至无人值守任务。
  **进一步探讨**：记录一次真实输出与一次继承结果，比较人的复核正确性。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
