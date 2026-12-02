# DSH Baton Host

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[4fe6018](https://github.com/JialaoLiu/dsh-baton/tree/4fe60184819fdf8f66232e4a2bfa1dfd827d916e/host)

<!-- BEGIN META -->
[![GitHub ★ 276](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=276&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/JialaoLiu/dsh-baton) [![npm 30d 11,500](https://img.shields.io/static/v1?label=npm+30d&message=11%2C500&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-baton-host) [![最新发布 2026-11-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-baton-host)
<!-- END META -->

> **功能**：接收授权外端向 DSH 的任务交接，返回受理、等待和仍在运行的信息。

> **亮点**：[Q01](#research-q01) run 回执与来源标签支持人工追踪。

> **主要限制**：[Q02](#research-q02) 受理、完成字段和实际交付有什么不同？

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
  - [Q01 · 明确提交给 DSH 之后，何时能把任务算作已受理？](#detail-section-11)
  - [Q02 · 新版等待和取消怎样显示后台仍运行？](#detail-section-12)
  - [Q03 · 怎样验证交接、标签与退出的价值？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 跨客户端交接可验收的开发任务。

手工复制任务与在宿主核状态。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 交接 | 记录受理与等待 | 需宿主授权 |
| 标签 | 辅助识别来源 | 不代表身份认证 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Host、会话与活动服务 | 是 | 接单与跟踪 | 回原会话 |
| 授权外端 | 是 | 真实交接 | 手工复制 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 交接 | 从已授权外端交同一任务 | 核受理与变更 |
| 退出 | 恢复原会话和端配置 | 检查后台仍忙记录 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 模型与宿主过程 | 查回执和验收 | 费用未知 |
| 退出 | 可能存在后台任务 | 逐端清理 | 真实时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 执行跟踪 | 有运行状态 | 交付正确率 |
| 失败确认 | 可区分错误与仍忙 | 实际恢复 |

> **思考**：[Q02](#research-q02) 受理、完成字段和实际交付有什么不同？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) run 回执与来源标签支持人工追踪。

分开受理、后台任务、标签和项目验收。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 受理、完成字段和实际交付有什么不同？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 单项可测试任务先观察。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，多端交付和退出未验。

- 已检查：作者 README、包清单、源码路径 host/lib/client.js、host/lib/index.js、host/package.json 及固定范围 inventory；组件：host。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅固定 Host 子包与证明其装配的直接路径。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[JialaoLiu/dsh-baton](https://github.com/JialaoLiu/dsh-baton)
- **版本号**：0.6.19（[固定提交 4fe6018](https://github.com/JialaoLiu/dsh-baton/tree/4fe60184819fdf8f66232e4a2bfa1dfd827d916e)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 未知和后台仍忙的明确呈现可减少误判。

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 4 | 44 | — | — | 952 |
| .js | source | 3 | 2807 | 2196 | 505 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/JialaoLiu/dsh-baton/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/JialaoLiu/dsh-baton/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/JialaoLiu/dsh-baton/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：以正式旧 eeedd0e3855bcf2798bdc72180f87d8761c21f35 Q01–Q05 对照固定 4fe60184819fdf8f66232e4a2bfa1dfd827d916e，核对交接提交、等待、退出与标签。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 明确提交给 DSH 之后，何时能把任务算作已受理？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

外端请求在宿主选择会话和发送模式；显式 Team 需要相关宿主服务。控制器成功回返才标已受理，超过短等待返回受理未确认，原提交仍可能结束。设置页可维护新会话默认模型，设置无法使用可走宿主默认并保留提示。受理未确认不能作为自动重试或验收信号。

#### 证据与依据

**依据 1 · 源码核查**：[host/lib/index.js:1719-1736](https://github.com/JialaoLiu/dsh-baton/blob/4fe60184819fdf8f66232e4a2bfa1dfd827d916e/host/lib/index.js#L1719-L1736)

请求选择及 Team 条件

<details>
<summary>查看原文（18行）</summary>

```text
  async function send({ message, session_id, cwd, workspace_id, conversation_folder, mode: asked, sender, model, reasoning_effort, team }) {
    if (!message || !message.trim()) throw new Error('message is required')
    if (asked != null && asked !== 'followup' && asked !== 'steer') throw new Error('mode must be followup or steer')
    if (team != null && typeof team !== 'boolean') throw new Error('team must be true or false')
    // Checked before a new session is made, so a Harness without them is left as it was.
    if (team != null && typeof teamsService?.setEnabled !== 'function') throw new Error(`Nothing was sent: ${TEAMS_UNSUPPORTED}`)
    // Without a mode, a message to a busy session does what Harness's own busy-send setting says.
    const fromHarness = asked == null ? harnessBusyMode() : null
    const mode = asked ?? fromHarness ?? 'followup'
    const modeSource = asked != null ? 'explicit' : fromHarness ? 'harness' : 'default'
    if (sender != null && !SENDER_RE.test(sender)) throw new Error('sender must be 1-32 characters of a-z, 0-9 or -')
    let sessionId = session_id
    let workspace = null
    let workFolder = null
    // Harness never runs a prompt sent to an archived session: the run would stay queued forever.
    if (sessionId && isArchived(sessionId)) {
      throw new Error(`Session ${sessionId} is archived. Unarchive it in Harness, or start a new session with cwd or workspace_id.`)
    }
```

</details>

**依据 2 · 源码核查**：[host/lib/index.js:1854-1875](https://github.com/JialaoLiu/dsh-baton/blob/4fe60184819fdf8f66232e4a2bfa1dfd827d916e/host/lib/index.js#L1854-L1875)

受理及暂未确认状态

<details>
<summary>查看原文（22行）</summary>

```text
    const admitted = controller.prompt({ sessionId, requestId: run.requestId, content: [{ type: 'text', text: goalCmd ? `${message}\n\n${GOAL_NOTE}` : message }], mode }, signal())
      .then(async () => {
        run.admitted = true // in Harness's queue (or conversation) now
        if (goalCmd) await setGoal(run, goalCmd, message)
        if (drift) rememberDefault(drift.now)
        return true
      }, (error) => {
        settle(run, 'failed', { error: String(error?.message ?? error) })
        return true
      })
    let timer
    const answered = await Promise.race([admitted, new Promise((r) => { timer = setTimeout(() => r(false), admitWaitMs()) })])
    clearTimeout(timer)
    if (!answered) pushEvent(run, { type: 'admission_pending' })
    return {
      ...(answered ? {} : { admission_pending: true }),
      ...publicRun(run),
      mode,
      mode_source: modeSource,
      model: chosen.model,
      model_source: modelSource,
      ...(pagePart.length ? { handover_default: pagePart } : {}),
```

</details>

**依据 3 · 源码核查**：[host/lib/index.js:1420-1446](https://github.com/JialaoLiu/dsh-baton/blob/4fe60184819fdf8f66232e4a2bfa1dfd827d916e/host/lib/index.js#L1420-L1446)

新交接默认设置与读错状态

<details>
<summary>查看原文（27行）</summary>

```text
  // --- hand-over defaults (Plugins page) ------------------------------------------
  // The model and reasoning effort a new hand-over session starts on when the send names
  // none, chosen on the plugin's page. Unset, a new session follows Harness's default model,
  // and that default moves whenever a model is picked in Harness's model menu. Kept in
  // settings.json in the dsh-baton home, with the last Harness default a hand-over followed,
  // so a change of that default is said in the reply instead of passing unnoticed.
  // A setting never fails a send: one that cannot be used is skipped and said in model_note.
  const SETTINGS_FILE = path.join(batonHome(), 'settings.json')
  const pause = (ms) => { try { Atomics.wait(new Int32Array(new SharedArrayBuffer(4)), 0, 0, ms) } catch { /* no wait */ } }
  // { data } or { data: {}, error, corrupt? }. A missing file is no settings; a file another
  // process holds (Windows antivirus or indexer) is read again once; one that is not JSON
  // is reported, never taken for "nothing set".
  function loadSettings() {
    let text
    for (let attempt = 0; ; attempt++) {
      try { text = fs.readFileSync(SETTINGS_FILE, 'utf8'); break } catch (error) {
        if (error?.code === 'ENOENT') return { data: {} }
        if (attempt >= 1) return { data: {}, error: error?.code ?? String(error?.message ?? error) }
        pause(50)
      }
    }
    try {
      const s = JSON.parse(text.replace(/^﻿/, ''))
      if (s && typeof s === 'object' && !Array.isArray(s)) return { data: s }
    } catch { /* below */ }
    return { data: {}, error: 'not valid JSON', corrupt: true }
  }
```

</details>

#### 缺口

- 无真实 Team 或会话执行验收
  **影响**：不能证明任务已完成
  **进一步探讨**：对照同一授权测试任务的受理与实际变更

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 新版等待和取消怎样显示后台仍运行？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

读取活动失败多次仍会用 completed 带错误关闭等待，这是状态未知，不能据完成字段判结果。新版可在只剩部分后台工作且超过门槛时完成交接回复并附遗留列表，并针对后来回合保留原回复的合适内容。取消仍有仍忙回执，需确认其作用范围。旧稿的历史完整性和项目测试继续是独立验收。 取消属于会话级操作，会停止会话活动、结算其他同会话接收者，并对宿主可能清掉的排队请求执行对账；它不提供只撤回某一个已受理 run 的保证。

#### 证据与依据

**依据 1 · 源码核查**：[host/lib/index.js:585-621](https://github.com/JialaoLiu/dsh-baton/blob/4fe60184819fdf8f66232e4a2bfa1dfd827d916e/host/lib/index.js#L585-L621)

后台等待及失败分支

<details>
<summary>查看原文（37行）</summary>

```text
    const receivers = receiversFor(sessionId)
    if (!receivers.length) return
    let items
    try {
      items = await sessionActivity(sessionId)
      if (!Array.isArray(items)) throw new Error('session activity is not a list')
      activityErrors.delete(sessionId)
    } catch (error) {
      // Unknown is not idle: keep waiting and retry; give up only after repeated failures.
      const count = (activityErrors.get(sessionId) ?? 0) + 1
      activityErrors.set(sessionId, count)
      const message = `could not read session activity: ${error?.message ?? error}`
      if (count >= ACTIVITY_MAX_ERRORS) {
        activityErrors.delete(sessionId)
        for (const run of receivers) settle(run, 'completed', { error: `${message} (gave up after ${count} tries; sub-agents may still be running)` })
      } else {
        for (const run of receivers) run.error = message
        scheduleQuietCheck(sessionId, 3000)
      }
      return
    }
    const summary = (list) => list.map((g) => ({ kind: g.kind, count: g.items?.length ?? 0, labels: (g.items ?? []).map((i) => i.label ?? i.id) }))
    // Closed runs: the running turn belongs to a newer run, so only their
    // background work (sub-agents, jobs, reminders) keeps them open.
    const background = items.filter((g) => g.kind !== 'turn')
    // Only jobs or reminders left, past the limit since the run's own turn ended: done anyway.
    const outlasted = (run) => {
      if (!background.length || items.some((g) => g.kind === 'turn' || g.kind === 'subagent')) { delete run.jobsSince; return false }
      run.jobsSince ??= Date.now()
      return Date.now() - run.jobsSince >= jobWaitMs()
    }
    for (const run of receivers.filter((r) => r.outputClosed)) {
      noteWaited(run, background)
      if (background.length === 0) finishQuiet(run)
      else if (outlasted(run)) finishQuiet(run, { leftRunning: summary(background) })
      else { run.waitingOn = summary(background); persist(run) }
    }
```

</details>

**依据 2 · 源码核查**：[host/lib/index.js:640-662](https://github.com/JialaoLiu/dsh-baton/blob/4fe60184819fdf8f66232e4a2bfa1dfd827d916e/host/lib/index.js#L640-L662)

结束回复与遗留背景活动

<details>
<summary>查看原文（23行）</summary>

```text
    for (const run of open) noteWaited(run, items)
    const late = open.filter((r) => r.turnEnd && outlasted(r))
    for (const run of late) finishQuiet(run, { leftRunning: summary(background) })
    for (const run of open.filter((r) => !late.includes(r))) run.waitingOn = items.length ? summary(items) : run.waitingOn
    if (receiversFor(sessionId).length) scheduleQuietCheck(sessionId, 3000)
  }

  // The kinds of background work a run has waited for, to tell what its later turns are about.
  function noteWaited(run, list) {
    const kinds = list.map((g) => g.kind).filter((k) => k !== 'turn' && !(run.waitedKinds ?? []).includes(k))
    if (kinds.length) run.waitedKinds = [...(run.waitedKinds ?? []), ...kinds]
  }
  // A run that waited for sub-agents ends with their summary turn as its reply. One that waited
  // only for jobs or reminders keeps its own turn's reply, with what the later turns said after it:
  // a turn woken by a job is about that job, and replacing the reply with it lost a whole
  // review (Antigravity, 2026-11-22).
  function finishQuiet(run, extra = {}) {
    const reply = run.turnText
    const later = run.finalText
    const kinds = run.waitedKinds ?? []
    const keep = reply && later && later !== reply && kinds.length && !kinds.includes('subagent')
    settle(run, 'completed', { waitingOn: null, error: null, ...(keep ? { finalText: `${reply}\n\n${later}` } : {}), ...extra })
  }
```

</details>

**依据 3 · 源码核查**：[host/lib/index.js:1961-1985](https://github.com/JialaoLiu/dsh-baton/blob/4fe60184819fdf8f66232e4a2bfa1dfd827d916e/host/lib/index.js#L1961-L1985)

显式取消与仍忙回执

<details>
<summary>查看原文（25行）</summary>

```text
    // carries on and starts them again. Re-issue it until the session is quiet.
    let attempts = 0
    let still
    while (attempts < CANCEL_ATTEMPTS) {
      attempts++
      await registry.stopSessionActivity(sessionId)
      for (const r of receiversFor(sessionId)) settle(r, 'cancelled')
      const deadline = Date.now() + CANCEL_SETTLE_MS
      do {
        await new Promise((r) => setTimeout(r, 1000))
        still = await activity({ session_id: sessionId })
      } while (still.busy && Date.now() < deadline)
      if (!still.busy) break
    }
    // Stopping a session also empties Harness's queue: the runs waiting there are over.
    const removed = await reconcileQueue(sessionId).catch((error) => { logError('queue check', error); return [] })
    // The named run never reached the conversation (still queued, or sent to a session
    // that will not run it): settle it too, so nothing waits on it forever.
    if (run && isActive(run) && !run.sawPrompt) settle(run, 'cancelled')
    return {
      session_id: sessionId,
      ...(run ? { run: publicRun(run, 0) } : {}),
      attempts,
      still_busy: still.busy,
      activity: still.activity,
```

</details>

**依据 4 · 源码核查**：[host/lib/index.js:1964-1987](https://github.com/JialaoLiu/dsh-baton/blob/4fe60184819fdf8f66232e4a2bfa1dfd827d916e/host/lib/index.js#L1964-L1987)

整个会话的取消、排队复核和仍忙

<details>
<summary>查看原文（24行）</summary>

```text
    while (attempts < CANCEL_ATTEMPTS) {
      attempts++
      await registry.stopSessionActivity(sessionId)
      for (const r of receiversFor(sessionId)) settle(r, 'cancelled')
      const deadline = Date.now() + CANCEL_SETTLE_MS
      do {
        await new Promise((r) => setTimeout(r, 1000))
        still = await activity({ session_id: sessionId })
      } while (still.busy && Date.now() < deadline)
      if (!still.busy) break
    }
    // Stopping a session also empties Harness's queue: the runs waiting there are over.
    const removed = await reconcileQueue(sessionId).catch((error) => { logError('queue check', error); return [] })
    // The named run never reached the conversation (still queued, or sent to a session
    // that will not run it): settle it too, so nothing waits on it forever.
    if (run && isActive(run) && !run.sawPrompt) settle(run, 'cancelled')
    return {
      session_id: sessionId,
      ...(run ? { run: publicRun(run, 0) } : {}),
      attempts,
      still_busy: still.busy,
      activity: still.activity,
      queued_runs: activeRunsFor(sessionId).filter((r) => !r.sawPrompt).map((r) => r.id),
      ...(removed.length ? { removed_from_queue: removed } : {}),
```

</details>

#### 缺口

- 未验中断、后台任务与实际输出
  **影响**：会话关闭和交付的时间可能不同
  **进一步探讨**：分别观察后台等待、取消和项目验收

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样验证交接、标签与退出的价值？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

有明确授权且需要经常跨客户端交接的开发者可观察一个带固定测试的任务。相比手工复制，插件记录 run，支持等待并在会话显示发送者标签；标签是来源线索，缺少认证证明。若状态未知、后台仍忙、正文渲染异常或变更不符合任务，停用自动接力，回宿主和原外端检查，并独立清理已登记配置。

#### 证据与依据

**依据 1 · 源码核查**：[host/lib/client.js:506-520](https://github.com/JialaoLiu/dsh-baton/blob/4fe60184819fdf8f66232e4a2bfa1dfd827d916e/host/lib/client.js#L506-L520)

发送者标签和设置面

<details>
<summary>查看原文（15行）</summary>

```text
      ctx.effect(() => ctx.locale.register(NS, { zh, en }), 'dsh-baton: dictionaries')
      const t = ctx.locale.bind(NS)
      ctx.slots.inject(SLOT, function* () {
        const seated = ctx.slots.entries(SLOT).some(seatsBefore)
        // locale 'chat': the shipped renderer reads its strings through the `t` it is handed.
        for (const key of KEYS) {
          if (key === 'user' && seated) continue
          yield ctx.slots.register({ name: SLOT, key, priority: PRIORITY, locale: 'chat' }, wrapperFor(ctx, key, t))
        }
      })
      // Runs only in a Harness that declares the seat; older ones never declare it.
      ctx.slots.inject(BEFORE, () => ctx.slots.register({ name: BEFORE, select: ({ source }) => senderFrom(source) }, beforeLabel(t)))
      ctx.slots.inject('plugins.bundle.activation', () => ctx.slots.register({ name: 'plugins.bundle.activation', key: PACKAGE, locale: NS }, wrapActivation(t)))
      ctx.slots.inject('plugins.bundle.config', () => ctx.slots.register({ name: 'plugins.bundle.config', key: PACKAGE, locale: NS }, wrapDetails(t)))
    }
```

</details>

**依据 2 · 源码核查**：[host/lib/index.js:2177-2195](https://github.com/JialaoLiu/dsh-baton/blob/4fe60184819fdf8f66232e4a2bfa1dfd827d916e/host/lib/index.js#L2177-L2195)

宿主状态与交接设置路由

<details>
<summary>查看原文（19行）</summary>

```text
    ctx.inject(['webServer'], (web) => {
      web.effect(() => web.webServer.register({
        kind: 'exact',
        path: '/dsh-baton/status',
        handler: (request, response) => {
          const { state, ok, error, version, runtime, clients = [] } = registration
          response.writeHead(200, { 'content-type': 'application/json', 'cache-control': 'no-store' })
          response.end(JSON.stringify({ version: VERSION, registration: { state, ok, error, version, runtime, clients: clients.map(({ id, label, state, error, file }) => ({ id, label, state, ...(error === 'bad-json' ? { error, file } : {}) })) } }))
        },
      }), 'dsh-baton-host status route')
      web.effect(() => web.webServer.register({
        kind: 'exact',
        path: '/dsh-baton/handover',
        // The promise goes back to the web server, and nothing in the last resort can throw.
        handler: (request, response) => serveHandover(request, response).catch((error) => {
          logError('hand-over route', error)
          try { replyJson(response, 500, { error: String(error?.message ?? error) }) } catch { try { response.destroy() } catch { /* gone */ } }
        }),
      }), 'dsh-baton-host hand-over route')
```

</details>

**依据 3 · 源码核查**：[host/lib/index.js:1854-1875](https://github.com/JialaoLiu/dsh-baton/blob/4fe60184819fdf8f66232e4a2bfa1dfd827d916e/host/lib/index.js#L1854-L1875)

受理及暂未确认状态

<details>
<summary>查看原文（22行）</summary>

```text
    const admitted = controller.prompt({ sessionId, requestId: run.requestId, content: [{ type: 'text', text: goalCmd ? `${message}\n\n${GOAL_NOTE}` : message }], mode }, signal())
      .then(async () => {
        run.admitted = true // in Harness's queue (or conversation) now
        if (goalCmd) await setGoal(run, goalCmd, message)
        if (drift) rememberDefault(drift.now)
        return true
      }, (error) => {
        settle(run, 'failed', { error: String(error?.message ?? error) })
        return true
      })
    let timer
    const answered = await Promise.race([admitted, new Promise((r) => { timer = setTimeout(() => r(false), admitWaitMs()) })])
    clearTimeout(timer)
    if (!answered) pushEvent(run, { type: 'admission_pending' })
    return {
      ...(answered ? {} : { admission_pending: true }),
      ...publicRun(run),
      mode,
      mode_source: modeSource,
      model: chosen.model,
      model_source: modelSource,
      ...(pagePart.length ? { handover_default: pagePart } : {}),
```

</details>

**依据 4 · 源码核查**：[host/lib/index.js:585-621](https://github.com/JialaoLiu/dsh-baton/blob/4fe60184819fdf8f66232e4a2bfa1dfd827d916e/host/lib/index.js#L585-L621)

后台等待及失败分支

<details>
<summary>查看原文（37行）</summary>

```text
    const receivers = receiversFor(sessionId)
    if (!receivers.length) return
    let items
    try {
      items = await sessionActivity(sessionId)
      if (!Array.isArray(items)) throw new Error('session activity is not a list')
      activityErrors.delete(sessionId)
    } catch (error) {
      // Unknown is not idle: keep waiting and retry; give up only after repeated failures.
      const count = (activityErrors.get(sessionId) ?? 0) + 1
      activityErrors.set(sessionId, count)
      const message = `could not read session activity: ${error?.message ?? error}`
      if (count >= ACTIVITY_MAX_ERRORS) {
        activityErrors.delete(sessionId)
        for (const run of receivers) settle(run, 'completed', { error: `${message} (gave up after ${count} tries; sub-agents may still be running)` })
      } else {
        for (const run of receivers) run.error = message
        scheduleQuietCheck(sessionId, 3000)
      }
      return
    }
    const summary = (list) => list.map((g) => ({ kind: g.kind, count: g.items?.length ?? 0, labels: (g.items ?? []).map((i) => i.label ?? i.id) }))
    // Closed runs: the running turn belongs to a newer run, so only their
    // background work (sub-agents, jobs, reminders) keeps them open.
    const background = items.filter((g) => g.kind !== 'turn')
    // Only jobs or reminders left, past the limit since the run's own turn ended: done anyway.
    const outlasted = (run) => {
      if (!background.length || items.some((g) => g.kind === 'turn' || g.kind === 'subagent')) { delete run.jobsSince; return false }
      run.jobsSince ??= Date.now()
      return Date.now() - run.jobsSince >= jobWaitMs()
    }
    for (const run of receivers.filter((r) => r.outputClosed)) {
      noteWaited(run, background)
      if (background.length === 0) finishQuiet(run)
      else if (outlasted(run)) finishQuiet(run, { leftRunning: summary(background) })
      else { run.waitingOn = summary(background); persist(run) }
    }
```

</details>

**依据 5 · 源码核查**：[host/lib/index.js:1961-1985](https://github.com/JialaoLiu/dsh-baton/blob/4fe60184819fdf8f66232e4a2bfa1dfd827d916e/host/lib/index.js#L1961-L1985)

显式取消与仍忙回执

<details>
<summary>查看原文（25行）</summary>

```text
    // carries on and starts them again. Re-issue it until the session is quiet.
    let attempts = 0
    let still
    while (attempts < CANCEL_ATTEMPTS) {
      attempts++
      await registry.stopSessionActivity(sessionId)
      for (const r of receiversFor(sessionId)) settle(r, 'cancelled')
      const deadline = Date.now() + CANCEL_SETTLE_MS
      do {
        await new Promise((r) => setTimeout(r, 1000))
        still = await activity({ session_id: sessionId })
      } while (still.busy && Date.now() < deadline)
      if (!still.busy) break
    }
    // Stopping a session also empties Harness's queue: the runs waiting there are over.
    const removed = await reconcileQueue(sessionId).catch((error) => { logError('queue check', error); return [] })
    // The named run never reached the conversation (still queued, or sent to a session
    // that will not run it): settle it too, so nothing waits on it forever.
    if (run && isActive(run) && !run.sawPrompt) settle(run, 'cancelled')
    return {
      session_id: sessionId,
      ...(run ? { run: publicRun(run, 0) } : {}),
      attempts,
      still_busy: still.busy,
      activity: still.activity,
```

</details>

#### 缺口

- 缺真实工作区隔离、状态和跨客户端耗时
  **影响**：不能推断协议可靠交付
  **进一步探讨**：在单一测试项目比较错误确认及退出

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
