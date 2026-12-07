# DSH Agent Conductor

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[013d6e3](https://github.com/MJorgin/dsh-agent-conductor/tree/013d6e3036fe1206efbdf067798813c889b97e6a)

<!-- BEGIN META -->
[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MJorgin/dsh-agent-conductor) [![npm 30d 1,922](https://img.shields.io/static/v1?label=npm+30d&message=1%2C922&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agent-conductor) [![最新发布 2026-11-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agent-conductor)
<!-- END META -->

> **功能**：在 DSH 房间分派成员任务，回收独立结果与失败原因，供人汇总。

> **亮点**：[Q01](#research-q01) 集中看到成员任务、回执及失败重试范围。

> **主要限制**：[Q02](#research-q02) 成员标识和终态独立于审稿作品品质。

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
  - [Q01 · 组内文本任务怎样分派？](#detail-section-11)
  - [Q02 · 失败、重试和最终稿有什么独立状态？](#detail-section-12)
  - [Q03 · 界面和运行记录分别依赖什么？](#detail-section-13)
  - [Q04 · 怎样判断比手工送审更值得用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要多角色审查公开文稿的 DSH 使用者。

手工维护多个会话并汇总稿件意见。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 房间分工 | 并行文稿审阅 | 用户验收实际意见 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| DSH 房间与授权成员 | 必要 | 文本审阅 | 手工会话 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 分派 | 给两名成员不同公开段落 | 按人回读 |
| 验收 | 人工核查引用 | 错误则人工转交 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 试验 | 现有宿主和模型 | 准备与复核 | 实际耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 聚合意见 | 保存成员回执 | 质量和时间 |

> **思考**：[Q02](#research-q02) 成员标识和终态独立于审稿作品品质。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 集中看到成员任务、回执及失败重试范围。

[Q02](#research-q02) 任务和已返回回复可以独立回查。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 成员标识和终态独立于审稿作品品质。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先做两成员公开文稿实验。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持文本派工及持久状态，未执行。

- 已检查：作者 README、包清单、源码路径 README.md、conductor-native.js、conductor-store.js、cordis.patch.yml、index.js、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根 013d6e3 的房间操作、原生组内文本派工与状态留存。不运行插件、工具、外部自动化或攻击工作流。
- 下一步：核对成员、最终稿以及每次可审阅的回执。

**分析版本**

- **仓库**：[MJorgin/dsh-agent-conductor](https://github.com/MJorgin/dsh-agent-conductor)
- **版本号**：0.7.1（[固定提交 013d6e3](https://github.com/MJorgin/dsh-agent-conductor/tree/013d6e3036fe1206efbdf067798813c889b97e6a)）
- **版本日期**：2026-12-04（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 验证把原文版本关联到意见能否减少误追查。

核对成员、最终稿以及每次可审阅的回执。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 9 | 5322 | 4854 | 260 | — |
| .md | source | 6 | 489 | — | — | 7536 |
| .mjs | test | 9 | 2266 | 2063 | 33 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/MJorgin/dsh-agent-conductor/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：用同一个 DSH 房间让不同成员审查公开文稿时，怎样确认派工对象、成员失败和最后复核结论？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 组内文本任务怎样分派？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

插件在适合的会话注册委派工具并带入发起 Agent 身份。分工核对实际成员，限制重复并存储待办再并行处理。相比人工分别打开会话，成员结果可回到同一讨论。包含待办记录并不意味着产物已经验收。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:861-880](https://github.com/MJorgin/dsh-agent-conductor/blob/013d6e3036fe1206efbdf067798813c889b97e6a/index.js#L861-L880)

带宿主身份的组内工具及可见条件。

<details>
<summary>查看原文（20行）</summary>

```text
  if (ctx.on && ctx.effect) ctx.tools.register({
    name: 'conductor_delegate',
    description: '主管在当前群指派一批明确的子任务。成员并行完成，工具返回每人的结果或失败原因。随后向用户汇总。',
    parameters: {
      type: 'object',
      required: ['assignments'],
      properties: {
        assignments: {
          type: 'array', minItems: 1, maxItems: 7,
          items: { type: 'object', required: ['memberId', 'goal'], properties: {
            memberId: { type: 'string', description: '本群可委派成员的 ID' },
            goal: { type: 'string', description: '该成员要完成的一项具体任务' },
          } },
        },
      },
    },
    output: { schema: { type: 'string' }, render: (_args, value) => [{ type: 'text', text: value }] },
    timeoutMs: 8 * 60_000,
    execute: (args, exec) => native.delegate(exec.agent?.id, args.assignments, exec.signal),
  }, { when: ({ agent }) => native.canDelegate(agent.id) })
```

</details>

**依据 2 · 源码核查**：[conductor-native.js:493-518](https://github.com/MJorgin/dsh-agent-conductor/blob/013d6e3036fe1206efbdf067798813c889b97e6a/conductor-native.js#L493-L518)

验证并保存批次，复用运行中的同任务。

<details>
<summary>查看原文（26行）</summary>

```text
        throw Error('请为每位其他群成员指定一项具体任务，成员 ID 不能重复')
      }
      seen.add(member.id)
      return { member, goal }
    })
    coordination.calls = (coordination.calls || 0) + 1
    if (coordination.calls > 4) throw Error('本次群消息的派工已结束，请根据收到的结果汇总')
    const history = target.tasks ??= []
    const fresh = planned.filter(({ member, goal }) => !history.some(task => task.memberId === member.id && task.goal === goal))
    if (history.length + fresh.length > 7) throw Error('本次群消息最多派出 7 项分工')
    const jobs = planned.map(({ member, goal }) => {
      const previous = history.find(task => task.memberId === member.id && task.goal === goal)
      if (previous) return previous
      const task = { id: randomUUID(), memberId: member.id, name: member.name, goal, status: 'queued' }
      history.push(task)
      return task
    })
    save()
    const combined = AbortSignal.any([signal, toolSignal].filter(Boolean))
    const running = coordination.running ??= new Map()
    await Promise.all(jobs.map(task => {
      if (task.status === 'done' || task.status === 'failed') return
      if (running.has(task.id)) return running.get(task.id)
      const work = (async () => {
        task.status = 'running'
        save()
```

</details>

#### 缺口

- 未执行真实多成员。
  **影响**：不能确认宿主权限边界与吞吐。
  **进一步探讨**：用两个纯文本角色比对任务回执。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 失败、重试和最终稿有什么独立状态？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

派工实现为成员记录保存成功或失败和原因；房间支持只找仍在本群的失败成员，已有回复可重新展示，不必重新执行。摘录长度有边界，主管应独立核查原文与最终稿，不以发布一条结果代替验收。

#### 证据与依据

**依据 1 · 源码核查**：[conductor-native.js:519-529](https://github.com/MJorgin/dsh-agent-conductor/blob/013d6e3036fe1206efbdf067798813c889b97e6a/conductor-native.js#L519-L529)

写入成员结果或失败。

<details>
<summary>查看原文（11行）</summary>

```text
        publish('[conductor-bot:' + task.memberId + ']: #\n\n**分工 · ' + task.name + '**\n\n' + task.goal)
        try {
          task.reply = (await ask(room, task, message.content, references, combined, previous, null, task.goal)).slice(0, 12000)
          task.status = 'done'
        } catch (error) {
          task.status = 'failed'
          task.error = clean(error.message, 300) || '执行中断'
        }
        save()
        publish('[conductor-bot:' + task.memberId + ']: #\n\n**' + task.name + '**\n\n' +
          (task.status === 'done' ? task.reply : '未完成：' + task.error))
```

</details>

**依据 2 · 源码核查**：[conductor-native.js:557-581](https://github.com/MJorgin/dsh-agent-conductor/blob/013d6e3036fe1206efbdf067798813c889b97e6a/conductor-native.js#L557-L581)

筛选失败成员且已有回复复用。

<details>
<summary>查看原文（25行）</summary>

```text
    const earlier = room.rounds.slice(0, room.rounds.indexOf(round))
    const previous = earlier.slice(-12)
      .flatMap(r => ['用户：' + r.text, ...r.targets.filter(t => t.reply).map(t => t.name + '：' + t.reply)]).join('\n').slice(-12000)
    const targets = onlyFailed ? round.targets.filter(target => target.error && room.members.some(m => m.id === target.id)) : round.targets
    if (!targets.length) throw Error('这条消息没有可重试的成员')
    await Promise.all(targets.map(async target => {
      const speaker = '[conductor-bot:' + target.id + ']: #\n\n**' + target.name.replace(/[\\*`_<>{}\[\]]/g, '\\$&') + '**\n\n'
      if (target.reply) {
        publish(speaker + target.reply)
        return
      }
      try {
        const member = room.members.find(m => m.id === target.id)
        if (!member) throw Error('Bot 已移出本群')
        const cursor = earlier.findIndex(r => r.key === member.lastSeen)
        const delta = cursor < 0 ? previous : earlier.slice(cursor).flatMap((r, i) => [
          ...(i ? ['用户：' + r.text] : []), ...r.targets.filter(t => t.id !== target.id && t.reply).map(t => t.name + '：' + t.reply),
        ]).join('\n').slice(-12000)
        const coordination = round.coordinatorId === target.id && room.members.length > 1
          ? { room, target, message, references, signal, previous: delta, publish } : null
        target.reply = (await ask(room, target, message.content, references, signal, delta, coordination)).slice(0, 20000)
        member.lastSeen = key
        delete target.error
      } catch (e) { target.error = String(e.message || e); if (e.settled) { delete target.requestId; delete target.contextId } }
      save()
```

</details>

#### 缺口

- 未跑超时或重新进入房间。
  **影响**：无法确认中断恢复和重复角色结果。
  **进一步探讨**：用模拟审稿成员复验同任务回读。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 界面和运行记录分别依赖什么？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

工具挂载与 Web 数据路由分别设置，缺 Web 服务时界面不一定可见。独立运行历史从活动队列移除，时间、退出和错误另存；原生分工也有自己的状态。维护者应明确成员入组、材料授权与实际模型费用，保存完整文稿作为对照。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:882-888](https://github.com/MJorgin/dsh-agent-conductor/blob/013d6e3036fe1206efbdf067798813c889b97e6a/index.js#L882-L888)

面板能力依赖额外 Web 宿主服务。

```text
  // Panel data route is optional: a CLI-only profile has no web server, and the
  // bundle must still load so conductor_dispatch keeps working there.
  if (typeof ctx.inject === 'function') {
    ctx.inject(['webServer'], (webCtx) => {
      webCtx.effect(() => {
        const handler = createConductorHandler({
          store,
```

**依据 2 · 源码核查**：[conductor-store.js:239-261](https://github.com/MJorgin/dsh-agent-conductor/blob/013d6e3036fe1206efbdf067798813c889b97e6a/conductor-store.js#L239-L261)

运行历史记录和终态。

<details>
<summary>查看原文（23行）</summary>

```text
  function finish(runId, status, extra = {}) {
    if (!FINAL_STATUSES.has(status)) throw new Error(`unknown run status: ${status}`)
    const run = active.get(runId)
    if (!run) return null
    active.delete(runId)
    run.cancel = null
    run.status = status
    run.endedAt = Math.max(run.startedAt, now())
    if (typeof extra.exitCode === 'number') run.exitCode = extra.exitCode
    run.error = extra.error === undefined ? null : preview(String(extra.error), ERROR_PREVIEW_CHARS)
    history.unshift(run)
    trimHistory()
    persistHistory()
    pushEvent({
      type: status,
      runId: run.id,
      agentId: run.agentId,
      agentName: run.agentName,
      taskPreview: run.taskPreview,
      at: run.endedAt,
      durationMs: Math.max(0, run.endedAt - run.startedAt),
      exitCode: run.exitCode,
    })
```

</details>

#### 缺口

- 未运行两条宿主路径。
  **影响**：无法量化并行速度与双重开销。
  **进一步探讨**：先确认宿主已经可提供所需房间。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样判断比手工送审更值得用？

**研究主题**：采用判断、新假设与验证

#### 完整回答

让两名受控成员检查不同公开段落，由人复核原文。对比直接开两个会话，同时记录失败成员、重试和最终建议能否找到原句。若失败隐含未授权数据或结果不可追溯，弃用组派发。可测试每条建议标注成员和原文版本是否减少复核时间。

#### 证据与依据

**依据 1 · 源码核查**：[conductor-native.js:519-529](https://github.com/MJorgin/dsh-agent-conductor/blob/013d6e3036fe1206efbdf067798813c889b97e6a/conductor-native.js#L519-L529)

结果可追到成员。

<details>
<summary>查看原文（11行）</summary>

```text
        publish('[conductor-bot:' + task.memberId + ']: #\n\n**分工 · ' + task.name + '**\n\n' + task.goal)
        try {
          task.reply = (await ask(room, task, message.content, references, combined, previous, null, task.goal)).slice(0, 12000)
          task.status = 'done'
        } catch (error) {
          task.status = 'failed'
          task.error = clean(error.message, 300) || '执行中断'
        }
        save()
        publish('[conductor-bot:' + task.memberId + ']: #\n\n**' + task.name + '**\n\n' +
          (task.status === 'done' ? task.reply : '未完成：' + task.error))
```

</details>

**依据 2 · 源码核查**：[conductor-native.js:560-581](https://github.com/MJorgin/dsh-agent-conductor/blob/013d6e3036fe1206efbdf067798813c889b97e6a/conductor-native.js#L560-L581)

重试选择和已有结果分开。

<details>
<summary>查看原文（22行）</summary>

```text
    const targets = onlyFailed ? round.targets.filter(target => target.error && room.members.some(m => m.id === target.id)) : round.targets
    if (!targets.length) throw Error('这条消息没有可重试的成员')
    await Promise.all(targets.map(async target => {
      const speaker = '[conductor-bot:' + target.id + ']: #\n\n**' + target.name.replace(/[\\*`_<>{}\[\]]/g, '\\$&') + '**\n\n'
      if (target.reply) {
        publish(speaker + target.reply)
        return
      }
      try {
        const member = room.members.find(m => m.id === target.id)
        if (!member) throw Error('Bot 已移出本群')
        const cursor = earlier.findIndex(r => r.key === member.lastSeen)
        const delta = cursor < 0 ? previous : earlier.slice(cursor).flatMap((r, i) => [
          ...(i ? ['用户：' + r.text] : []), ...r.targets.filter(t => t.id !== target.id && t.reply).map(t => t.name + '：' + t.reply),
        ]).join('\n').slice(-12000)
        const coordination = round.coordinatorId === target.id && room.members.length > 1
          ? { room, target, message, references, signal, previous: delta, publish } : null
        target.reply = (await ask(room, target, message.content, references, signal, delta, coordination)).slice(0, 20000)
        member.lastSeen = key
        delete target.error
      } catch (e) { target.error = String(e.message || e); if (e.settled) { delete target.requestId; delete target.contextId } }
      save()
```

</details>

#### 缺口

- 没有审稿质量或节时测量。
  **影响**：仅建议限量验证。
  **进一步探讨**：比较人工验收结果和经过时间。

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)
