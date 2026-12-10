# TeamLead

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[90119a8](https://github.com/LittleChenLiya/teamlead/tree/90119a8536679a2737867051f78ea389b831de54)

<!-- BEGIN META -->
[![GitHub ★ 70](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=70&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/LittleChenLiya/teamlead) [![npm 30d 1,516](https://img.shields.io/static/v1?label=npm+30d&message=1%2C516&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xiangyixie/teamlead) [![最新发布 2026-12-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xiangyixie/teamlead)
<!-- END META -->

> **功能**：在 DSH 把目标拆成有依赖的子任务，记录运行、核验声明产物并支持按运行恢复。

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 支持的贡献是以运行记录和任务图连接计划、子会话及声明产物。

> **主要限制**：[Q02](#research-q02) 的声明验收和 [Q03](#research-q03) 的宿主权限依赖决定真实工作区能审查与保护的边界。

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
  - [Q01 · DSH 使用者如何把多项任务交由 TeamLead 并回查？](#detail-section-11)
  - [Q02 · 调度、产物验收与断点恢复各自依赖什么？](#detail-section-12)
  - [Q03 · 任务执行和权限防护依赖哪些宿主能力？](#detail-section-13)
  - [Q04 · 什么样的小样可以衡量 TeamLead 比父会话手工编排更有价值？](#detail-section-14)
  - [Q05 · 续跑时检查实际产物版本是否可减少误验收？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要给多个子代理分派有依赖的代码工作，保留任务结果和运行上下文供人工审核。

父会话手工拆任务、起子代理、收集结果并依据各会话决定是否重试。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

#### 可用能力

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 任务图 | 分派、等待和核对进度 | 需要子代理与可用模型 |
| 产物检查 | 检查声明文件及写入位置 | 内容质量仍需审核 |
| 续跑 | 同一上下文恢复执行 | 受占用、权限和预算约束 |

**流程与依赖**

#### 启动与依赖

| 条件 | 用途 | 缺失时 |
| --- | --- | --- |
| 匹配的 DSH 和 Node | 注册工具及面板 | 兼容性不能确认 |
| 宿主 subagents 及有效模型 | 规划及 Worker | 启动失败 |
| 实际工具守卫和文件系统约束 | 限定工作区权限 | 插件拦截覆盖不足 |

#### 启动步骤

| 步骤 | 动作 | 验收 |
| --- | --- | --- |
| 定义 | 选三项只读检查，写出依赖和交付 | 目标与可核对产物明确 |
| 运行 | 用原生工具启动后看面板 | 各子会话与状态可追溯 |
| 收尾 | 核查产物、费用及一轮续跑 | 结果和未完成项均有证据 |

**效果与成本**

#### 成本

| 阶段 | 资源 | 人工与未知 |
| --- | --- | --- |
| 首次 | 宿主、模型及权限配置 | 设置和验收时间待测 |
| 持续 | 规划与执行的模型消耗 | 人工读报告和抽查产物 |
| 退出 | 保留可独立核对的产物 | 回到父会话手工处理 |

#### 效果

| 结果 | 源码依据 | 未知 |
| --- | --- | --- |
| 多任务调度 | 任务图和共享冲突约束 | 真实吞吐及成本 |
| 交付检查 | 声明路径及错误原因 | 实际语义正确性 |
| 续跑 | 运行锁、所有权和审核 | 跨进程恢复一致性 |

> **思考**：[Q02](#research-q02) 的声明验收和 [Q03](#research-q03) 的宿主权限依赖决定真实工作区能审查与保护的边界。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 支持的贡献是以运行记录和任务图连接计划、子会话及声明产物。

[Q02](#research-q02) 将图依赖、输出路径及恢复锁落在不同层，[Q03](#research-q03) 把权限动作交给宿主工具钩子。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的声明验收和 [Q03](#research-q03) 的宿主权限依赖决定真实工作区能审查与保护的边界。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 建议以小型只读任务试用，先核对权限门控及费用，再按原本的规则验收子任务结果。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已定位原生入口、图调度、产物规则与带所有权的恢复。未运行 DSH、子代理或其他宿主。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、lib/index.js、lib/client.js、lib/orchestrator.js、package.json、lib/guard.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定版本 DSH 原生路径静态核查。未执行代码、子代理、消息或外部工具，未验证其他宿主及定时实跑。
- 下一步：在独立 profile 确认子代理与守卫，再用三项只读检查核对等待、产出、失败与续跑。

**分析版本**

- **仓库**：[LittleChenLiya/teamlead](https://github.com/LittleChenLiya/teamlead)
- **版本号**：0.28.1（[固定提交 90119a8](https://github.com/LittleChenLiya/teamlead/tree/90119a8536679a2737867051f78ea389b831de54)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出续跑时比较已验收交付物版本，并用三组更改情况验证误验收率。

在独立 profile 确认子代理与守卫，再用三项只读检查核对等待、产出、失败与续跑。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 36 | 11104 | — | — | 159061 |
| .js | source | 91 | 75699 | 63705 | 8344 | — |
| .mjs | source | 14 | 2951 | 2559 | 201 | — |
| .mjs | test | 97 | 46677 | 42151 | 965 | — |
| .mjs | example | 3 | 98 | 70 | 23 | — |

</details>

**活跃度**

[![Issue 未关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/LittleChenLiya/teamlead/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=6&color=737b86&logo=github)](https://github.com/LittleChenLiya/teamlead/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z) [![近30天关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/LittleChenLiya/teamlead/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查 DSH 原生 TeamLead 如何计划、执行、复核和续跑多代理任务。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · DSH 使用者如何把多项任务交由 TeamLead 并回查？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适合交付项可分成数项、可声明依赖和结果的代码工作。手工方式靠父会话自己拆解和等待子代理，并逐个查结果。TeamLead 的 profile 补丁插入根插件和无工具规划器；原生启动工具要求父 Agent 和宿主 subagents，带父会话 ID、运行模式、并发及期限限制进入编排器，再允许按运行 ID 等待或回查。客户端在主面板和侧栏注册入口，并可通过它查看子会话。实际贡献是将分工、执行及回查状态连接到持久运行，而父会话仍是目标与权限上下文。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:14-32](https://github.com/LittleChenLiya/teamlead/blob/90119a8536679a2737867051f78ea389b831de54/cordis.patch.yml#L14-L32)

挂载根插件与规划器。

<details>
<summary>查看原文（19行）</summary>

```text
- insert:
    - id: superagent
      name: '@xiangyixie/teamlead'
    - id: preset-planner
      name: '@deepseek-ai/dsh-agent-preset'
      config:
        id: planner
        name: 插件内部：规划器（请勿选择）
        description: >-
          dsh-superagent 生成计划专用，没有工具权限；手动选中后对话里没有任何工具，请保持使用「标准模式」。
        order: 9999
        plugins:
          - id: persona
            name: '@deepseek-ai/dsh-persona'
            config:
              prefix: >-
                You are a planning assistant. You receive a goal and answer with
                one JSON plan object. You have no tools, so answer from the
                prompt alone.
```

</details>

**依据 2 · 源码核查**：[lib/index.js:3192-3234](https://github.com/LittleChenLiya/teamlead/blob/90119a8536679a2737867051f78ea389b831de54/lib/index.js#L3192-L3234)

宿主启动与运行 ID 状态。

<details>
<summary>查看原文（43行）</summary>

```text
    async execute(args = {}, exec) {
      const check = requireAgent(exec)
      if (check.error) return check.error
      try {
        await ready
        if (stateError) return describeError(stateError)
        if (!hasSubagents()) {
          return describeError(
            'subagent service is unavailable; dsh-superagent needs the host subagents service to create planner, '
            + 'worker, and aggregator agents. Enable it in this profile (the base bundle provides it) and restart.',
          )
        }
        // The tool surface is snake_case; the orchestrator and the goal module
        // use camelCase, so the conversion happens once, in goalModeFromToolArgs.
        const goalMode = goalModeFromToolArgs(args)
        const ontologyContext = await repositoryContext(check.agent.session?.cwd ?? workbenchRoot, args.goal)
        const run = await orchestrator.start({
          goal: ontologyContext ? `${args.goal}\n\n${ontologyContext}` : args.goal,
          parentSessionId: check.agent.id,
          parent: check.agent,
          clientTimeZone: exec.clientTimeZone,
          allowDuplicate: args.allow_duplicate === true,
          origin: args.scheduled === true
            ? { kind: 'scheduled', scheduleId: String(args.schedule_id ?? 'host').slice(0, 200) }
            : null,
          reserveSlot: args.reserve_slot === true,
          mode: args.mode,
          requires: args.requires,
          goalMode,
          queue: args.queue === true,
          approvePolicy: args.approve_policy === true,
          overrides: {
            maxSubtasks: args.max_subtasks,
            maxParallel: args.max_parallel,
            deadlineMinutes: args.deadline_minutes,
          },
        })
        const waitSeconds = Number(args.wait_seconds) || 0
        if (waitSeconds > 0) {
          const finished = await orchestrator.status(run.id, waitSeconds)
          await recordSpend([finished])
          // `status` reads the stored run, which never has the transient join
          // marker; carry it over so the caller can still see it joined.
```

</details>

**依据 3 · 源码核查**：[lib/client.js:8608-8623](https://github.com/LittleChenLiya/teamlead/blob/90119a8536679a2737867051f78ea389b831de54/lib/client.js#L8608-L8623)

面板注册及子会话打开。

<details>
<summary>查看原文（16行）</summary>

```text
          }
          if (onOpenSession) onOpenSession(childId)
        }
        ctx.slots.inject('main', () => ctx.slots.register(
          { name: 'main', key: PANEL_ID },
          () => h(Panel, { ctx, onOpenChild }),
        ))
        ctx.slots.inject('sidebar.panellist', () => ctx.slots.register(
          {
            name: 'sidebar.panellist',
            id: PANEL_ID,
            order: 5,
            label: PANEL_LABEL,
          },
          EntryIcon,
        ))
```

</details>

#### 缺口

- 未从 DSH 界面启动和打开子会话。
  **影响**：入口是否可见及宿主会话匹配还要目标版本验证。
  **进一步探讨**：在临时 profile 做只读三项任务，检查启动、任务和会话回链。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 调度、产物验收与断点恢复各自依赖什么？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

图调度只在依赖任务完成后启动下游；设计对共享工作区内声明输出等同或嵌套的任务做冲突约束，把无声明输出的写任务视为潜在冲突。特快文字任务有独立优先级。产物验收从各任务工作目录定位声明的交付路径，缺失、写到错误工作区和读不到的结果有不同状态；没有声明时该检查直接返回。恢复要有父 Agent，核对运行所有者和活跃执行，再取运行锁并重新读取；继续前还看计划是否已有活跃运行及权限门控。静态检查不足以证明任意失败都能恢复到语义等价结果。

#### 证据与依据

**依据 1 · 源码核查**：[lib/orchestrator.js:5088-5144](https://github.com/LittleChenLiya/teamlead/blob/90119a8536679a2737867051f78ea389b831de54/lib/orchestrator.js#L5088-L5144)

依赖与声明输出的并发条件。

<details>
<summary>查看原文（57行）</summary>

```text
  async function runGraph(run, parent, rt, { model = null } = {}) {
    const signal = rt.controller.signal
    const byKey = new Map(run.subtasks.map(subtask => [subtask.key, subtask]))
    // Two workers that declare the same output file would overwrite each other
    // in a shared checkout, so only one of them is ever in flight. Parallelism
    // is only worth what the plan keeps disjoint: a higher cap must not turn a
    // planner mistake into a lost file.
    // Two workers whose declared outputs are equal or nested would overwrite
    // each other in a shared checkout. A worker with no declared output is
    // unknown, so it is treated as colliding with every other writer.
    const declaredWrites = subtask => (subtask.deliverables ?? [])
      .map(entry => scopeKey(entry?.path))
      .filter(Boolean)
    let revived = false
    for (const subtask of run.subtasks) {
      if (subtask.status === 'skipped' && subtask.skipKind === 'upstream') {
        subtask.status = 'pending'
        subtask.skipKind = null
        subtask.skippedReason = null
        subtask.waitingOn = []
        revived = true
      }
    }
    if (revived) await save(run)

    const inFlight = new Map()
    // A quick subtask returns text, so it cannot collide on a file. Quick tasks
    // start ahead of the writers and ignore the parallel cap: the point of the
    // marker is that the first usable answer exists before the slow work ends.
    const ordered = [...run.subtasks]
      .sort((left, right) => Number(Boolean(right.quick)) - Number(Boolean(left.quick)))
    while (!signal.aborted) {
      let dirty = cascadeSkips(run, byKey)
      for (const subtask of ordered) {
        if (signal.aborted) break
        if (subtask.status !== 'pending' && subtask.status !== 'waiting') continue
        if (inFlight.has(subtask.key)) continue
        const outstanding = (subtask.dependsOn ?? [])
          .map(key => byKey.get(key))
          .filter(dependency => dependency && dependency.status !== 'completed')
        if (outstanding.length > 0) {
          const waitingOn = outstanding.map(dependency => dependency.key)
          if (subtask.status !== 'waiting' || subtask.waitingOn.join() !== waitingOn.join()) {
            subtask.waitingOn = waitingOn
            if (subtask.status !== 'waiting') subtask.status = 'waiting'
            dirty = true
          }
          continue
        }
        if (subtask.status === 'waiting') {
          subtask.status = 'pending'
          subtask.waitingOn = []
          dirty = true
        }
        const own = declaredWrites(subtask)
        // Private worktrees cannot race on the filesystem. An explicit
        // `workspaceIsolation: false` keeps the legacy exact-file rule; the
```

</details>

**依据 2 · 源码核查**：[lib/orchestrator.js:2323-2365](https://github.com/LittleChenLiya/teamlead/blob/90119a8536679a2737867051f78ea389b831de54/lib/orchestrator.js#L2323-L2365)

声明产物检查与误投位置。

<details>
<summary>查看原文（43行）</summary>

```text
  async function verifyDeliverables(run, subtask) {
    const declared = subtask.deliverables ?? []
    if (declared.length === 0) return null
    const root = path.resolve(deliverableRoot(run, subtask))
    const items = []
    for (const entry of declared) {
      const resolved = path.resolve(root, entry.path)
      // A plan cannot widen its own reach by naming ../../ or an absolute path.
      if (!insideDirectory(root, resolved)) {
        items.push({
          ...entry,
          status: 'failed',
          reason: `declared deliverable is outside the working directory: ${entry.path}`,
        })
        continue
      }
      const probed = await statDeliverable(resolved)
      const stats = probed.stats
      if (!stats) {
        const error = probed.error
        const missing = error?.code === 'ENOENT' || error?.code === 'ENOTDIR'
        if (!missing) {
          items.push({
            ...entry,
            status: 'unverified',
            reason: `could not read ${entry.path}: ${error?.message ?? error}`,
          })
          continue
        }
        // Not found where this worker was supposed to write. Before calling it
        // missing, check whether the file landed in the shared checkout: that is
        // a misplaced write, not an empty result.
        const misplaced = await misplacedDeliverable(run, subtask, entry)
        items.push({
          ...entry,
          status: 'failed',
          code: misplaced ? 'misplaced' : 'missing',
          reason: misplaced
            ? `declared deliverable "${entry.path}" exists only in the shared checkout (${misplaced}), not in `
              + `this worker's isolated checkout (${root})`
            : `declared deliverable "${entry.path}" is missing`,
        })
        continue
```

</details>

**依据 3 · 源码核查**：[lib/orchestrator.js:6645-6689](https://github.com/LittleChenLiya/teamlead/blob/90119a8536679a2737867051f78ea389b831de54/lib/orchestrator.js#L6645-L6689)

所有权和锁内重读，以及定时运行互斥。

<details>
<summary>查看原文（45行）</summary>

```text
  async function resumeLocked(runId, parent, clientTimeZone, { reopen = false, approvePolicy = false, only = null } = {}) {
    const id = String(runId ?? '').trim()
    if (!parent || typeof parent !== 'object') throw new Error('superagent requires a live parent agent')
    {
      if (runtime.has(id)) {
        throw new Error(`run ${id} is still active in this process; wait for it with superagent_status or cancel it`)
      }
      let run = await loadRun(id)
      assertResumeOwner(run, parent)
      // A completed run is normally finished for good. The exception is an
      // answer that was recorded but never applied because the reopen failed
      // (quota, lock): then resume is the recovery path and must actually run
      // the aggregation again, not return the old report.
      let reopenCompleted = reopen || hasUnappliedAnswer(run)
      if (run.status === 'completed' && !reopenCompleted) return run
      if (ACTIVE_STATUSES.has(run.status)) {
        const verdict = await ownership(run)
        if (verdict.live) {
          throw new Error(
            `run ${id} is still owned by a live process (${verdict.basis}); resuming it here would run the same `
            + 'subtasks twice and double the spend. Cancel it with superagent_cancel first, or wait for it to finish.',
          )
        }
      }

      await takeRunLock(id)
      let scheduled = false
      try {
        // Re-read under the lock: another process may have started the run
        // between the check above and the claim.
        run = await loadRun(id)
        assertResumeOwner(run, parent)
        reopenCompleted = reopen || hasUnappliedAnswer(run)
        if (run.status === 'completed' && !reopenCompleted) return run
        // Resuming puts this run back to work, so it obeys the same one-active-
        // run-per-plan rule the timer does, under the same start gate. A plan
        // that already has a live run must be waited for or cancelled, not run
        // beside: two active runs are what made every later window skip.
        const peer = await activePeerForScheduled(run.id, run.origin)
        if (peer) {
          throw new Error(
            `run ${id} belongs to schedule ${run.origin.scheduleId}, which already has an active run `
            + `(${peer.id}); wait for it or cancel it before resuming this run`,
          )
        }
```

</details>

**依据 4 · 源码核查**：[lib/orchestrator.js:6690-6718](https://github.com/LittleChenLiya/teamlead/blob/90119a8536679a2737867051f78ea389b831de54/lib/orchestrator.js#L6690-L6718)

恢复仍经过策略决定。

<details>
<summary>查看原文（29行）</summary>

```text
        // A resume spends the remaining budget again, so a per-run deny applies
        // to it as well; otherwise a policy added mid-run could be bypassed by
        // resuming the run instead of starting a new one.
        if (audit && typeof audit.gate === 'function') {
          const verdict = await audit.gate({
            runId: run.id,
            kind: 'run.resume',
            action: 'superagent_resume',
            actor: `session:${parent.id}`,
            target: oneLine(run.goal, 200),
          })
          const trail = verdict.eventId ? ` (audit event ${verdict.eventId})` : ''
          if (verdict.decision === 'deny') {
            throw new Error(`refused by the permission policy: ${verdict.reason}${trail}`)
          }
          if (verdict.decision === 'confirm') {
            if (!approvePolicy) {
              throw new Error(
                `the permission policy holds this resume for confirmation: ${verdict.reason}${trail}; `
                + 'call superagent_resume again with approve_policy: true to release it',
              )
            }
            await audit.approve(verdict.eventId, {
              actor: `session:${parent.id}`,
              note: 'approve_policy on superagent_resume',
              runId: run.id,
              kind: 'run.resume',
            })
          }
```

</details>

#### 缺口

- 未中断实跑、验证进程重启或模拟共享写冲突。
  **影响**：无法确定目标 DSH 环境及不同工作区下的恢复和隔离表现。
  **进一步探讨**：阻断一次只读任务再恢复，核对运行 ID 与已有交付。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 任务执行和权限防护依赖哪些宿主能力？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

清单要求 Node >=22.15 及 DSH 0.2.2-rc.1 至 0.3.0 之前的范围。工具可挂上而子代理服务缺失，启动时会报明细。子代理继承宿主环境以及文件系统权限，插件通过宿主 tools.guard 或 tools/pre-execute 处理命令与路径限制。两个钩子都没有时，代码会记录说明，子调用不受该层拦截。因此这些策略的实际效果依赖宿主接口、子代理标记及工具是否走管线，不能把任务图当权限隔离。预算有按模型请求与账本统计的控制路径，实际占用要核对完整回执。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:159-171](https://github.com/LittleChenLiya/teamlead/blob/90119a8536679a2737867051f78ea389b831de54/package.json#L159-L171)

Node、DSH 和已有测试入口。

<details>
<summary>查看原文（13行）</summary>

```text
  "engines": {
    "node": ">=22.15.0",
    "dsh": ">=0.2.2-rc.1 <0.3.0-0"
  },
  "scripts": {
    "test": "node --test --test-concurrency=2 \"test/*.test.mjs\"",
    "check": "npm test && npm run check-pack",
    "check-pack": "node scripts/check-pack.mjs",
    "eval:first-run": "node scripts/eval-first-run.mjs",
    "acceptance:real-prompt": "node scripts/acceptance-real-prompt.mjs",
    "acceptance:host-mcp": "node scripts/acceptance-host-mcp.mjs",
    "benchmark:parity": "node scripts/benchmark-parity.mjs",
    "test:host-integration": "node --test --test-concurrency=2 test/wizard.test.mjs test/doctor.test.mjs test/host-integrations.test.mjs test/console-integrations.test.mjs test/plan-preview.test.mjs test/automation-rules.test.mjs test/plugin.test.mjs"
```

</details>

**依据 2 · 源码核查**：[lib/index.js:3195-3202](https://github.com/LittleChenLiya/teamlead/blob/90119a8536679a2737867051f78ea389b831de54/lib/index.js#L3195-L3202)

缺子代理服务时拒绝启动。

```text
      try {
        await ready
        if (stateError) return describeError(stateError)
        if (!hasSubagents()) {
          return describeError(
            'subagent service is unavailable; dsh-superagent needs the host subagents service to create planner, '
            + 'worker, and aggregator agents. Enable it in this profile (the base bundle provides it) and restart.',
          )
```

**依据 3 · 源码核查**：[lib/guard.js:1-17](https://github.com/LittleChenLiya/teamlead/blob/90119a8536679a2737867051f78ea389b831de54/lib/guard.js#L1-L17)

政策主要在宿主工具管线。

<details>
<summary>查看原文（17行）</summary>

```text
/**
 * The worker safety guard: a path and command policy enforced on the host's
 * tool-call pipeline for superagent children only.
 *
 * The host runs every tool call through `tools/pre-execute` and its monotonic
 * `ctx.tools.guard()` layer. A child agent inherits the session's filesystem and
 * credentials, so this module is the one place that decides whether a worker may
 * touch a path or run a command. It is deliberately a separate file with no
 * host imports: `lib/index.js` registers the hook and `lib/orchestrator.js`
 * only records the outcome on the run.
 *
 * Design notes that are not obvious from the code:
 * - Deny rules win over allow roots. Allowing a broader workspace never opens
 *   `~/.ssh`, `.git/config`, or a system directory for writing.
 * - A path is checked twice: lexically (so a target that does not exist yet is
 *   still caught) and through `realpath` on its deepest existing ancestor (so a
 *   symlink inside the workspace cannot smuggle a write outside it).
```

</details>

**依据 4 · 源码核查**：[lib/index.js:1681-1712](https://github.com/LittleChenLiya/teamlead/blob/90119a8536679a2737867051f78ea389b831de54/lib/index.js#L1681-L1712)

实际注册及失配时的日志。

<details>
<summary>查看原文（32行）</summary>

```text
        auditor.record({
          kind: 'blocked',
          action: exec?.name ?? 'tool',
          target: verdict.detail ?? null,
          actor: verdict.label ?? null,
          decision: 'deny',
          result: 'blocked',
          rule: verdict.rule ?? null,
          source: 'guard',
          meta: { reason: verdict.reason ?? null },
        }).catch(error => log(`audit: cannot record guard block: ${error?.message ?? error}`))
      }
      return verdict.reasonText
    }
    let hooked = false
    if (typeof ctx.tools.guard === 'function') {
      const release = ctx.tools.guard(enforce)
      hooked = true
      guardHooked = true
      if (typeof release === 'function' && typeof ctx.effect === 'function') {
        ctx.effect(() => () => release())
      }
    } else if (typeof ctx.on === 'function') {
      ctx.on('tools/pre-execute', async (exec, next) => {
        const reason = enforce(exec)
        return reason ? { kind: 'deny', reason } : next()
      })
      hooked = true
      guardHooked = true
    }
    if (!hooked) {
      log('guard is enabled but this host exposes neither tools.guard nor tools/pre-execute; child calls are not gated')
```

</details>

**依据 5 · 源码核查**：[lib/orchestrator.js:4139-4152](https://github.com/LittleChenLiya/teamlead/blob/90119a8536679a2737867051f78ea389b831de54/lib/orchestrator.js#L4139-L4152)

预算停止中止运行。

<details>
<summary>查看原文（14行）</summary>

```text
    const blocked = budgetStop(run)
    if (blocked) {
      if (!rt.abortCause) rt.abortCause = 'budget'
      // A budget stop is a notice, not a failure: the work that finished still
      // counts, so it is recorded beside the run instead of in `error`.
      run.budgetStop = {
        detail: blocked,
        at: new Date(now()).toISOString(),
        calls: spentCalls(run),
        tokens: spentTokens(run),
      }
      if (!rt.controller.signal.aborted) rt.controller.abort(new Error(blocked))
      throw new Error(`budget exceeded: ${blocked}; raise maxModelCallsPerRun or maxTokensPerRun if this was intended`)
    }
```

</details>

#### 缺口

- 未验证实际钩子覆盖、子代理身份和价格回执。
  **影响**：不应据此承诺隔离不可信项目或完全精确的支出。
  **进一步探讨**：核对受信任的宿主配置、测试拒绝与预算路径。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么样的小样可以衡量 TeamLead 比父会话手工编排更有价值？

**研究主题**：效果与总成本、采用判断

#### 完整回答

选三个可核对的只读分析任务，其中一项依赖前两项的结果。定义固定交付路径、人工验收规则和预算，观察任务身份、等待关系、交付完整性及执行限制。控制面工作台有父子会话链接，恢复需要原运行上下文与审核，不能只看合并后的摘要。算上规划、各执行 Worker、聚合和验收的人力或模型资源。如果三项分析不共享上下文、成果也容易短答完成，直接由父会话逐项汇总是合理退路。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:3208-3234](https://github.com/LittleChenLiya/teamlead/blob/90119a8536679a2737867051f78ea389b831de54/lib/index.js#L3208-L3234)

任务限额、父会话与等待。

<details>
<summary>查看原文（27行）</summary>

```text
        const run = await orchestrator.start({
          goal: ontologyContext ? `${args.goal}\n\n${ontologyContext}` : args.goal,
          parentSessionId: check.agent.id,
          parent: check.agent,
          clientTimeZone: exec.clientTimeZone,
          allowDuplicate: args.allow_duplicate === true,
          origin: args.scheduled === true
            ? { kind: 'scheduled', scheduleId: String(args.schedule_id ?? 'host').slice(0, 200) }
            : null,
          reserveSlot: args.reserve_slot === true,
          mode: args.mode,
          requires: args.requires,
          goalMode,
          queue: args.queue === true,
          approvePolicy: args.approve_policy === true,
          overrides: {
            maxSubtasks: args.max_subtasks,
            maxParallel: args.max_parallel,
            deadlineMinutes: args.deadline_minutes,
          },
        })
        const waitSeconds = Number(args.wait_seconds) || 0
        if (waitSeconds > 0) {
          const finished = await orchestrator.status(run.id, waitSeconds)
          await recordSpend([finished])
          // `status` reads the stored run, which never has the transient join
          // marker; carry it over so the caller can still see it joined.
```

</details>

**依据 2 · 源码核查**：[lib/client.js:8608-8623](https://github.com/LittleChenLiya/teamlead/blob/90119a8536679a2737867051f78ea389b831de54/lib/client.js#L8608-L8623)

面板和子会话导航。

<details>
<summary>查看原文（16行）</summary>

```text
          }
          if (onOpenSession) onOpenSession(childId)
        }
        ctx.slots.inject('main', () => ctx.slots.register(
          { name: 'main', key: PANEL_ID },
          () => h(Panel, { ctx, onOpenChild }),
        ))
        ctx.slots.inject('sidebar.panellist', () => ctx.slots.register(
          {
            name: 'sidebar.panellist',
            id: PANEL_ID,
            order: 5,
            label: PANEL_LABEL,
          },
          EntryIcon,
        ))
```

</details>

**依据 3 · 源码核查**：[lib/orchestrator.js:2323-2359](https://github.com/LittleChenLiya/teamlead/blob/90119a8536679a2737867051f78ea389b831de54/lib/orchestrator.js#L2323-L2359)

可观察的产物判定。

<details>
<summary>查看原文（37行）</summary>

```text
  async function verifyDeliverables(run, subtask) {
    const declared = subtask.deliverables ?? []
    if (declared.length === 0) return null
    const root = path.resolve(deliverableRoot(run, subtask))
    const items = []
    for (const entry of declared) {
      const resolved = path.resolve(root, entry.path)
      // A plan cannot widen its own reach by naming ../../ or an absolute path.
      if (!insideDirectory(root, resolved)) {
        items.push({
          ...entry,
          status: 'failed',
          reason: `declared deliverable is outside the working directory: ${entry.path}`,
        })
        continue
      }
      const probed = await statDeliverable(resolved)
      const stats = probed.stats
      if (!stats) {
        const error = probed.error
        const missing = error?.code === 'ENOENT' || error?.code === 'ENOTDIR'
        if (!missing) {
          items.push({
            ...entry,
            status: 'unverified',
            reason: `could not read ${entry.path}: ${error?.message ?? error}`,
          })
          continue
        }
        // Not found where this worker was supposed to write. Before calling it
        // missing, check whether the file landed in the shared checkout: that is
        // a misplaced write, not an empty result.
        const misplaced = await misplacedDeliverable(run, subtask, entry)
        items.push({
          ...entry,
          status: 'failed',
          code: misplaced ? 'misplaced' : 'missing',
```

</details>

**依据 4 · 源码核查**：[lib/orchestrator.js:6690-6718](https://github.com/LittleChenLiya/teamlead/blob/90119a8536679a2737867051f78ea389b831de54/lib/orchestrator.js#L6690-L6718)

持续处理需要保留权限上下文。

<details>
<summary>查看原文（29行）</summary>

```text
        // A resume spends the remaining budget again, so a per-run deny applies
        // to it as well; otherwise a policy added mid-run could be bypassed by
        // resuming the run instead of starting a new one.
        if (audit && typeof audit.gate === 'function') {
          const verdict = await audit.gate({
            runId: run.id,
            kind: 'run.resume',
            action: 'superagent_resume',
            actor: `session:${parent.id}`,
            target: oneLine(run.goal, 200),
          })
          const trail = verdict.eventId ? ` (audit event ${verdict.eventId})` : ''
          if (verdict.decision === 'deny') {
            throw new Error(`refused by the permission policy: ${verdict.reason}${trail}`)
          }
          if (verdict.decision === 'confirm') {
            if (!approvePolicy) {
              throw new Error(
                `the permission policy holds this resume for confirmation: ${verdict.reason}${trail}; `
                + 'call superagent_resume again with approve_policy: true to release it',
              )
            }
            await audit.approve(verdict.eventId, {
              actor: `session:${parent.id}`,
              note: 'approve_policy on superagent_resume',
              runId: run.id,
              kind: 'run.resume',
            })
          }
```

</details>

#### 缺口

- 未计量真实模型消耗、等待时间和人工复改。
  **影响**：小任务常被规划成本抵消，无法推断整体收益。
  **进一步探讨**：使用同一目标和验收表比较手工分派与插件，记录触发、完成、费用和返工。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 续跑时检查实际产物版本是否可减少误验收？

**研究主题**：新假设与验证

#### 完整回答

恢复时读取持久化运行并检查所有权，交付检验从声明路径定位结果。可验证假设是在通过验收时为关键产物保留版本摘要，续跑时若结果已被另一作业改动只重新验收受影响步骤，可以降低使用过期结论的次数。对照三组情况，产物原样保留、内容更改但路径相同、内容挪到其他目录。比较现有恢复与新增版本检查是否正确保持或重做相关结果以及工时开销。若现有流程已经稳定捕获这些变化，或额外版本检查不能减少误验收，假设不成立。

#### 证据与依据

**依据 1 · 源码核查**：[lib/orchestrator.js:2323-2365](https://github.com/LittleChenLiya/teamlead/blob/90119a8536679a2737867051f78ea389b831de54/lib/orchestrator.js#L2323-L2365)

当前可见的交付定位及错误。

<details>
<summary>查看原文（43行）</summary>

```text
  async function verifyDeliverables(run, subtask) {
    const declared = subtask.deliverables ?? []
    if (declared.length === 0) return null
    const root = path.resolve(deliverableRoot(run, subtask))
    const items = []
    for (const entry of declared) {
      const resolved = path.resolve(root, entry.path)
      // A plan cannot widen its own reach by naming ../../ or an absolute path.
      if (!insideDirectory(root, resolved)) {
        items.push({
          ...entry,
          status: 'failed',
          reason: `declared deliverable is outside the working directory: ${entry.path}`,
        })
        continue
      }
      const probed = await statDeliverable(resolved)
      const stats = probed.stats
      if (!stats) {
        const error = probed.error
        const missing = error?.code === 'ENOENT' || error?.code === 'ENOTDIR'
        if (!missing) {
          items.push({
            ...entry,
            status: 'unverified',
            reason: `could not read ${entry.path}: ${error?.message ?? error}`,
          })
          continue
        }
        // Not found where this worker was supposed to write. Before calling it
        // missing, check whether the file landed in the shared checkout: that is
        // a misplaced write, not an empty result.
        const misplaced = await misplacedDeliverable(run, subtask, entry)
        items.push({
          ...entry,
          status: 'failed',
          code: misplaced ? 'misplaced' : 'missing',
          reason: misplaced
            ? `declared deliverable "${entry.path}" exists only in the shared checkout (${misplaced}), not in `
              + `this worker's isolated checkout (${root})`
            : `declared deliverable "${entry.path}" is missing`,
        })
        continue
```

</details>

**依据 2 · 源码核查**：[lib/orchestrator.js:6645-6678](https://github.com/LittleChenLiya/teamlead/blob/90119a8536679a2737867051f78ea389b831de54/lib/orchestrator.js#L6645-L6678)

所有者和同一运行 ID 的恢复。

<details>
<summary>查看原文（34行）</summary>

```text
  async function resumeLocked(runId, parent, clientTimeZone, { reopen = false, approvePolicy = false, only = null } = {}) {
    const id = String(runId ?? '').trim()
    if (!parent || typeof parent !== 'object') throw new Error('superagent requires a live parent agent')
    {
      if (runtime.has(id)) {
        throw new Error(`run ${id} is still active in this process; wait for it with superagent_status or cancel it`)
      }
      let run = await loadRun(id)
      assertResumeOwner(run, parent)
      // A completed run is normally finished for good. The exception is an
      // answer that was recorded but never applied because the reopen failed
      // (quota, lock): then resume is the recovery path and must actually run
      // the aggregation again, not return the old report.
      let reopenCompleted = reopen || hasUnappliedAnswer(run)
      if (run.status === 'completed' && !reopenCompleted) return run
      if (ACTIVE_STATUSES.has(run.status)) {
        const verdict = await ownership(run)
        if (verdict.live) {
          throw new Error(
            `run ${id} is still owned by a live process (${verdict.basis}); resuming it here would run the same `
            + 'subtasks twice and double the spend. Cancel it with superagent_cancel first, or wait for it to finish.',
          )
        }
      }

      await takeRunLock(id)
      let scheduled = false
      try {
        // Re-read under the lock: another process may have started the run
        // between the check above and the claim.
        run = await loadRun(id)
        assertResumeOwner(run, parent)
        reopenCompleted = reopen || hasUnappliedAnswer(run)
        if (run.status === 'completed' && !reopenCompleted) return run
```

</details>

**依据 3 · 源码核查**：[lib/orchestrator.js:5088-5136](https://github.com/LittleChenLiya/teamlead/blob/90119a8536679a2737867051f78ea389b831de54/lib/orchestrator.js#L5088-L5136)

依赖根据已完成状态放行。

<details>
<summary>查看原文（49行）</summary>

```text
  async function runGraph(run, parent, rt, { model = null } = {}) {
    const signal = rt.controller.signal
    const byKey = new Map(run.subtasks.map(subtask => [subtask.key, subtask]))
    // Two workers that declare the same output file would overwrite each other
    // in a shared checkout, so only one of them is ever in flight. Parallelism
    // is only worth what the plan keeps disjoint: a higher cap must not turn a
    // planner mistake into a lost file.
    // Two workers whose declared outputs are equal or nested would overwrite
    // each other in a shared checkout. A worker with no declared output is
    // unknown, so it is treated as colliding with every other writer.
    const declaredWrites = subtask => (subtask.deliverables ?? [])
      .map(entry => scopeKey(entry?.path))
      .filter(Boolean)
    let revived = false
    for (const subtask of run.subtasks) {
      if (subtask.status === 'skipped' && subtask.skipKind === 'upstream') {
        subtask.status = 'pending'
        subtask.skipKind = null
        subtask.skippedReason = null
        subtask.waitingOn = []
        revived = true
      }
    }
    if (revived) await save(run)

    const inFlight = new Map()
    // A quick subtask returns text, so it cannot collide on a file. Quick tasks
    // start ahead of the writers and ignore the parallel cap: the point of the
    // marker is that the first usable answer exists before the slow work ends.
    const ordered = [...run.subtasks]
      .sort((left, right) => Number(Boolean(right.quick)) - Number(Boolean(left.quick)))
    while (!signal.aborted) {
      let dirty = cascadeSkips(run, byKey)
      for (const subtask of ordered) {
        if (signal.aborted) break
        if (subtask.status !== 'pending' && subtask.status !== 'waiting') continue
        if (inFlight.has(subtask.key)) continue
        const outstanding = (subtask.dependsOn ?? [])
          .map(key => byKey.get(key))
          .filter(dependency => dependency && dependency.status !== 'completed')
        if (outstanding.length > 0) {
          const waitingOn = outstanding.map(dependency => dependency.key)
          if (subtask.status !== 'waiting' || subtask.waitingOn.join() !== waitingOn.join()) {
            subtask.waitingOn = waitingOn
            if (subtask.status !== 'waiting') subtask.status = 'waiting'
            dirty = true
          }
          continue
        }
```

</details>

#### 缺口

- 尚未验证各类运行对已完成产物的复核覆盖。
  **影响**：版本检查是否提升可靠性及开销未知。
  **进一步探讨**：在受控只读任务上以预先制备的产物文件进行三类对照。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
