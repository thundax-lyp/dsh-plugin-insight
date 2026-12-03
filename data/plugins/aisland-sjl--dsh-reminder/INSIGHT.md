# DSH Reminder

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[bd1b64f](https://github.com/Aisland-SJL/dsh-reminder/tree/bd1b64f7056297d07ae49baecb90f1584c11f415)

<!-- BEGIN META -->
[![GitHub ★ 19](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=19&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Aisland-SJL/dsh-reminder) [![npm 30d 605](https://img.shields.io/static/v1?label=npm+30d&message=605&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-reminder) [![最新发布 2026-10-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-reminder)
<!-- END META -->

> **功能**：在 DSH 回合结束或等待审批时通过浏览器发送桌面通知，点击提醒可返回会话。

> **亮点**：[Q01](#research-q01) 将同一标签可获取的宿主状态映到跨窗口提醒与会话定位。

> **主要限制**：[Q02](#research-q02) 的备用完成信号不能判定业务成功，审批提示按短时通知关闭而且当次被拒不补放。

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
  - [Q01 · 哪类状态发出通知，点击会怎样？](#detail-section-11)
  - [Q02 · 重复、漏报及 README 持久提示说法如何核对？](#detail-section-12)
  - [Q03 · 通知依赖哪些服务，用户设置和退出需要什么？](#detail-section-13)
  - [Q04 · 何时可以采用，怎样检验审批重新提醒的价值？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：执行较长 DSH 任务时临时切去别的窗口，操作者想收到许可和结束提醒。

手工定期返回 DSH 或沿用原生状态入口随时可用，插件增加桌面注意信号。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 审批提醒 | 提醒操作者回宿主处理许可 | 当前通知按短时关闭 |
| 完成提示 | 及时回到工作现场 | 后台停止规则并非成功判据 |
| 会话定位 | 点击通知回指定会话 | 由浏览器及宿主窗口控制 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH Web | 必需 | 提供会话投影、设置和远端 | 客户端不能正常挂载 |
| 浏览器通知授权 | 必需 | 弹出跨窗口提醒 | 当次可能不显示 |
| 手势解锁音频 | 声音需要 | 允许 Web Audio | 提示音可能不可用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 允许并测试 | 用户在设置授权测试 | 看到系统通知 |
| 等待事件 | 宿主与浏览器监听状态 | 检查完成或审批提醒 |
| 返回核验 | 用户点击后核对真实状态 | 打开会话并亲自处理许可 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 现有 Web 客户端资源 | 配置通知权限和试样 | 用时未知 |
| 持续 | 监听和一次提示音 | 处理通知以及原任务 | 无独立成本测量 |
| 失败恢复 | 浏览器或宿主恢复 | 检查权限、关重复标签 | 遗漏可能要手查 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 完成或审批提醒 | 状态与 Notification 接线 | 系统通知到达率 |
| 返回会话 | 点击调用宿主 open | 各系统焦点恢复 |
| 减少守候 | 窗口外收到注意信号 | 节时与误报率 |

> **思考**：[Q02](#research-q02) 的备用完成信号不能判定业务成功，审批提示按短时通知关闭而且当次被拒不补放。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将同一标签可获取的宿主状态映到跨窗口提醒与会话定位。

[Q02](#research-q02) 用不同状态接入当前与后台，并给出去重键；不同层级提醒仍需统一的验证。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的备用完成信号不能判定业务成功，审批提示按短时通知关闭而且当次被拒不补放。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先在单标签走一次测试，审批仍在原宿主处理。若错过短提示就停用该手段作为主要待办提醒。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持从宿主状态到浏览器通知的链路。准确性与多标签表现没有运行记录。

- 已检查：作者 README、包清单、源码路径 README.zh.md、build.mjs、cordis.patch.yml、package.json、src/client/controller.ts、src/client/index.ts、src/client/notify.ts、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅固定源码与打包映射，未安装目标插件或测试浏览器与操作系统通知。
- 下一步：对一条成功、一条取消、一项审批分别观察系统通知、宿主状态与点击后定位。

**分析版本**

- **仓库**：[Aisland-SJL/dsh-reminder](https://github.com/Aisland-SJL/dsh-reminder)
- **版本号**：0.1.0（[固定提交 bd1b64f](https://github.com/Aisland-SJL/dsh-reminder/tree/bd1b64f7056297d07ae49baecb90f1584c11f415)）
- **版本日期**：2026-08-16（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 建议比较现有短提示与可见的未处理审批收据，减少漏报仍待验证。

对一条成功、一条取消、一项审批分别观察系统通知、宿主状态与点击后定位。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 1 | 96 | 69 | 16 | — |
| .md | source | 4 | 347 | — | — | 3664 |
| .ts | source | 13 | 1221 | 911 | 232 | — |
| .tsx | source | 1 | 173 | 149 | 16 | — |
| .cjs | test | 3 | 598 | 506 | 45 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Aisland-SJL/dsh-reminder/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/Aisland-SJL/dsh-reminder/issues?q=is%3Aissue+created%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Aisland-SJL/dsh-reminder/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z)



统计日期：2026-12-03。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：当 DSH 用户切到其他应用应对并行任务时，何种宿主状态会产生跨窗口通知，是否足以替代守着会话？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 哪类状态发出通知，点击会怎样？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适合在 DSH 会话运行时切去编辑器或浏览器其他窗口的用户。当前会话以会话快照新增 turnEnd 为信号，函数还要求当前没有 agent 错误；切换时 loading 历史回放只更新基线。后台兼看列表 completed 标记的上升沿及非当前会话从运行到空闲，后者用于缺少 completed 变化的场景。审批走 pendingInteraction，再尝试读取具体审批 ID；一时拿不到详情则按会话用通用提示。浏览器通过 Notification 构造桌面提示，点击时聚焦窗口并请求宿主打开相应会话。比不断检查会话列表多了一条系统级提醒链，不自动回答许可。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/controller.ts:78-117](https://github.com/Aisland-SJL/dsh-reminder/blob/bd1b64f7056297d07ae49baecb90f1584c11f415/src/client/controller.ts#L78-L117)

后台边缘与当前无错误完成的判据。

<details>
<summary>查看原文（40行）</summary>

```text
export function diffRunningIdle(
  prev: ReadonlyMap<string, boolean> | undefined,
  next: ReadonlyMap<string, SessionRow>,
  current: string | undefined,
): RunningIdleDiff {
  if (prev === undefined) return { additions: [] }
  const additions: RunningIdleDiff['additions'] = []
  for (const [id, row] of next) {
    if (id === current) continue
    const wasRunning = prev.get(id) === true
    const nowRunning = row.running === true
    if (wasRunning && !nowRunning) {
      additions.push({ sessionId: id, displayTitle: row.displayTitle })
    }
  }
  return { additions }
}

/** Staged-conversation edge diff: every fresh turn end without an agent error. */
export interface StagedDiff {
  completedTurn?: { turn: number; startTime?: number; endTime?: number }
}

export function diffStagedConversation(
  prev: StagedConversationView | undefined,
  next: StagedConversationView,
): StagedDiff {
  if (prev === undefined) return {}
  if (next.lastAgentError !== null) return {}
  const prevLast = prev.turnEnds.length > 0 ? prev.turnEnds[prev.turnEnds.length - 1] : -1
  const nextLast = next.turnEnds.length > 0 ? next.turnEnds[next.turnEnds.length - 1] : -1
  if (nextLast <= prevLast) return {}
  const timing = next.turnTimings.get(nextLast)
  return {
    completedTurn: {
      turn: nextLast,
      startTime: timing?.startTime,
      endTime: timing?.endTime,
    },
  }
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:294-322](https://github.com/Aisland-SJL/dsh-reminder/blob/bd1b64f7056297d07ae49baecb90f1584c11f415/src/client/index.ts#L294-L322)

当前会话历史回放和回合完成入口。

<details>
<summary>查看原文（29行）</summary>

```text
    detachStaged()
    if (sessionId === undefined) return
    const binding = sessions.binding(asSessionId(sessionId))
    const session = binding?.session
    if (session === undefined) return
    stagedSessionId = sessionId
    // 切回会话时窗口异步重建：openState='loading' 期间到达的历史回合只进基线，
    // 不弹通知（否则会把离开期间的旧回合当成新完成补弹）。
    let baselinePending = true
    prevStaged = stagedView(sessionId)
    if (prevStaged !== undefined && prevStaged.openState !== 'loading') baselinePending = false
    stagedDispose = session.subscribe(() => {
      const view = stagedView(sessionId)
      if (view === undefined) return
      if (baselinePending) {
        prevStaged = view
        if (view.openState !== 'loading') baselinePending = false
        return
      }
      const diff = diffStagedConversation(prevStaged, view)
      prevStaged = view
      const hit = diff.completedTurn
      if (hit === undefined) return
      const turn = hit.turn
      const startTime = hit.startTime
      const endTime = hit.endTime
      const row = sessions.list.getSnapshot().byId[asSessionId(sessionId)]
      const durationMs = endTime !== undefined && startTime !== undefined ? Math.max(0, endTime - startTime) : undefined
      notifyCompletion(sessionId, row?.displayTitle ?? sessionId, turn, durationMs)
```

</details>

**依据 3 · 源码核查**：[src/client/index.ts:327-352](https://github.com/Aisland-SJL/dsh-reminder/blob/bd1b64f7056297d07ae49baecb90f1584c11f415/src/client/index.ts#L327-L352)

跨会话状态及审批待办桥接。

<details>
<summary>查看原文（26行）</summary>

```text
  const applyList = (): void => {
    const snap = sessions.list.getSnapshot()
    const rows = listRows()
    const current = snap.current === undefined ? undefined : String(snap.current)

    // 后台会话完成：平台 completed 标记 + running→idle 兜底双通道。
    // 同一去重键（sessionId#flag），任一通道先到即弹，另一通道自动跳过。
    const flagDiff = diffCompletedFlags(prevCompletedFlags, rows)
    prevCompletedFlags = new Map([...rows].map(([id, row]) => [id, row.completed === true]))
    const idleDiff = diffRunningIdle(prevRunningFlags, rows, current)
    prevRunningFlags = new Map([...rows].map(([id, row]) => [id, row.running === true]))
    for (const hit of [...flagDiff.additions, ...idleDiff.additions]) {
      notifyCompletion(hit.sessionId, hit.displayTitle, undefined, undefined)
    }

    // Approvals: notify each NEW approval id (edge-based, remembered forever).
    for (const [id, row] of rows) {
      if (row.pendingInteraction !== 'approval') continue
      let waits = approvalWaitsOf(id)
      if (waits.length === 0) waits = [{ approvalId: FALLBACK_APPROVAL_ID, toolName: '', reason: undefined }]
      notifyApprovals(id, row.displayTitle, waits)
    }

    if (current !== stagedSessionId) attachStaged(current)
  }
  ctx.effect(() => sessions.list.subscribe(applyList), 'dsh-reminder: session list')
```

</details>

**依据 4 · 源码核查**：[src/client/notify.ts:141-165](https://github.com/Aisland-SJL/dsh-reminder/blob/bd1b64f7056297d07ae49baecb90f1584c11f415/src/client/notify.ts#L141-L165)

通知构建和打开宿主会话。

<details>
<summary>查看原文（25行）</summary>

```text
  let notification: Notification
  try {
    notification = new Notification(title, notificationOptions)
  } catch (error) {
    const debug = (window as unknown as { __dshReminderDebug?: { events: string[] } }).__dshReminderDebug
    const message = error instanceof Error ? (error.name + ': ' + error.message) : String(error)
    if (debug !== undefined && debug !== null) debug.events.push(Date.now() + ' notification construct FAILED: ' + message)
    console.error('[dsh-reminder] notification construct failed:', error)
    return false
  }
  console.info('[dsh-reminder] notification created:', title, '| tag=' + options.tag)
  if (options.sound !== false) playChime()
  const timer = setTimeout(() => {
    notification.close()
  }, options.durationMs)
  notification.onclick = () => {
    clearTimeout(timer)
    notification.close()
    window.focus()
    options.onOpen(options.sessionId)
  }
  notification.onclose = () => {
    clearTimeout(timer)
  }
  return true
```

</details>

#### 缺口

- 宿主状态与实际任务成功的对应尚无测试
  **影响**：后台兜底可能只说明运行停止
  **进一步探讨**：用完成、暂停、失败的三种测试任务观察到达与内容

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 重复、漏报及 README 持久提示说法如何核对？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

当前会话按会话 ID + 回合去重，列表按会话 ID + 时间窗口去重，审批按会话和审批 ID 去重。这里没有统一成一份跨标签、跨通道的收据；同一会话从两种路径产生的键形式不同，不能据此承诺全局恰好一次。实现先写去重内存，再调用 popupNotify；当当次未授权或构造失败时仍记过，因此暂时没有提示不代表不会有待办，之后授权未显示自动补放。列表兜底检测运行转空闲，不检验该任务成功，当前分支才依据 agentError 过滤。重连会刷新设置及重挂当前快照，去重内存跨重连行为和多窗口表现尚无运行材料。

README 英文包描述说审批卡持续，但实际 notifyApprovals 传入同一弹窗时限，popupNotify 使用定时关闭并没有审批保持至处理的分支。审批未处理时应回到宿主许可面，在确认通知到达率之前继续保留自己原有提醒。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:224-276](https://github.com/Aisland-SJL/dsh-reminder/blob/bd1b64f7056297d07ae49baecb90f1584c11f415/src/client/index.ts#L224-L276)

三种去重键、当次失败记录和审批时限。

<details>
<summary>查看原文（53行）</summary>

```text
  // ---- popup emitters ------------------------------------------------------
  const notifiedCompletions = new Set<string>()
  const lastFlagFire = new Map<string, number>()
  const seenApprovals = new Set<string>()

  const notifyCompletion = (sessionId: string, displayTitle: string, turn: number | undefined, durationMs: number | undefined): void => {
    if (!currentSettings.completionEnabled) {
      record('completion skipped: completionEnabled=false')
      return
    }
    let key: string
    if (turn !== undefined) {
      // 当前会话：按 (会话, 回合) 永久去重
      key = sessionId + '#turn' + String(turn)
      if (notifiedCompletions.has(key)) return
      notifiedCompletions.add(key)
    } else {
      // 后台会话兜底：时间窗去重（双通道同刻触发只弹一次；新周期可再弹）
      const now = Date.now()
      const last = lastFlagFire.get(sessionId) ?? 0
      if (now - last < FLAG_DEDUPE_WINDOW_MS) return
      lastFlagFire.set(sessionId, now)
      key = sessionId + '#flag:' + String(now)
    }
    const body = durationMs === undefined ? displayTitle : displayTitle + ' · ' + formatDuration(durationMs)
    const shown = popupNotify('任务完成', {
      tag: key,
      body,
      sessionId,
      durationMs: popupDurationMs(currentSettings.completionDuration),
      icon: ICON_COMPLETION,
      onOpen: (id) => { sessions.open(asSessionId(id)) },
    })
    record('completion popup ' + (shown ? 'SHOWN: ' : 'BLOCKED (permission=' + notifyState() + '): ') + key)
  }

  const notifyApprovals = (sessionId: string, displayTitle: string, waits: PendingApprovalView[]): void => {
    if (!currentSettings.approvalEnabled) return
    for (const wait of waits) {
      const key = sessionId + ':' + wait.approvalId
      if (seenApprovals.has(key)) continue
      seenApprovals.add(key)
      const body = wait.toolName !== '' ? wait.toolName : displayTitle
      const shown = popupNotify('等待你的许可', {
        tag: key,
        body,
        sessionId,
        durationMs: popupDurationMs(currentSettings.completionDuration),
        icon: ICON_APPROVAL,
        onOpen: (id) => { sessions.open(asSessionId(id)) },
      })
      record('approval popup ' + (shown ? 'SHOWN: ' : 'BLOCKED (permission=' + notifyState() + '): ') + key + ' body=' + body)
    }
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:332-360](https://github.com/Aisland-SJL/dsh-reminder/blob/bd1b64f7056297d07ae49baecb90f1584c11f415/src/client/index.ts#L332-L360)

后台完成兜底、审批占位和重连接线。

<details>
<summary>查看原文（29行）</summary>

```text
    // 后台会话完成：平台 completed 标记 + running→idle 兜底双通道。
    // 同一去重键（sessionId#flag），任一通道先到即弹，另一通道自动跳过。
    const flagDiff = diffCompletedFlags(prevCompletedFlags, rows)
    prevCompletedFlags = new Map([...rows].map(([id, row]) => [id, row.completed === true]))
    const idleDiff = diffRunningIdle(prevRunningFlags, rows, current)
    prevRunningFlags = new Map([...rows].map(([id, row]) => [id, row.running === true]))
    for (const hit of [...flagDiff.additions, ...idleDiff.additions]) {
      notifyCompletion(hit.sessionId, hit.displayTitle, undefined, undefined)
    }

    // Approvals: notify each NEW approval id (edge-based, remembered forever).
    for (const [id, row] of rows) {
      if (row.pendingInteraction !== 'approval') continue
      let waits = approvalWaitsOf(id)
      if (waits.length === 0) waits = [{ approvalId: FALLBACK_APPROVAL_ID, toolName: '', reason: undefined }]
      notifyApprovals(id, row.displayTitle, waits)
    }

    if (current !== stagedSessionId) attachStaged(current)
  }
  ctx.effect(() => sessions.list.subscribe(applyList), 'dsh-reminder: session list')
  applyList()

  // Reconnect: bindings die with the generation; re-attach after the next list pull.
  ctx.on('connection/reset', () => {
    detachStaged()
    void loadSettings()
    const current = sessions.list.getSnapshot().current
    attachStaged(current === undefined ? undefined : String(current))
```

</details>

**依据 3 · 源码核查**：[src/client/notify.ts:126-165](https://github.com/Aisland-SJL/dsh-reminder/blob/bd1b64f7056297d07ae49baecb90f1584c11f415/src/client/notify.ts#L126-L165)

权限与构造失败且正常关闭遵循计时。

<details>
<summary>查看原文（40行）</summary>

```text
export function popupNotify(title: string, options: PopupNotifyOptions): boolean {
  if (typeof Notification === 'undefined') return false
  if (Notification.permission !== 'granted') {
    requestNotifyPermission()
    return false
  }
  // 注意：Chrome 页面上下文创建的 Notification 不允许带 actions
  // （只有 ServiceWorker 持久通知才支持），带 actions 会直接抛异常。
  // 关闭/忽略由自动消散（3-5s）承担，点击本体即回 DSH。
  const notificationOptions = {
    body: options.body,
    tag: options.tag,
    silent: true,
    ...(options.icon !== undefined ? { icon: options.icon } : {}),
  } as NotificationOptions
  let notification: Notification
  try {
    notification = new Notification(title, notificationOptions)
  } catch (error) {
    const debug = (window as unknown as { __dshReminderDebug?: { events: string[] } }).__dshReminderDebug
    const message = error instanceof Error ? (error.name + ': ' + error.message) : String(error)
    if (debug !== undefined && debug !== null) debug.events.push(Date.now() + ' notification construct FAILED: ' + message)
    console.error('[dsh-reminder] notification construct failed:', error)
    return false
  }
  console.info('[dsh-reminder] notification created:', title, '| tag=' + options.tag)
  if (options.sound !== false) playChime()
  const timer = setTimeout(() => {
    notification.close()
  }, options.durationMs)
  notification.onclick = () => {
    clearTimeout(timer)
    notification.close()
    window.focus()
    options.onOpen(options.sessionId)
  }
  notification.onclose = () => {
    clearTimeout(timer)
  }
  return true
```

</details>

**依据 4 · 作者声明**：[package.json:3-7](https://github.com/Aisland-SJL/dsh-reminder/blob/bd1b64f7056297d07ae49baecb90f1584c11f415/package.json#L3-L7)

包描述对审批持续性的表述。

```text
  "description": "Bottom-right reminder cards for the DeepSeek Harness web GUI: an amber persistent card when an approval waits for you, a green self-dismissing card when a task completes",
  "version": "0.1.0",
  "license": "MIT",
  "type": "module",
  "main": "lib/index.js",
```

#### 缺口

- 浏览器两标签、失焦和授权变化行为无真实观察
  **影响**：重复及漏报概率未知
  **进一步探讨**：固定一个非敏感测试会话从拒绝权限切到授权，再比较一个和两个标签的表现

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 通知依赖哪些服务，用户设置和退出需要什么？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

补丁装配宿主 main，host 要求 settings 与 typert，登记持久设置和对应 Remote。客户端要求会话、连接、远端、插槽和 locale，挂载远端后读设置。浏览器是否能创建通知取决于 Notification API 和该站点获授权；提示音需要首次手势解锁音频。通知时限被压在 3 至 5 秒；没有证据支持固定显示于某个角落，因为实际展示由浏览器和系统决定。不通知时应逐项核对权限、系统专注模式和宿主连接。用户可以关闭某类别通知，并通过关闭页面或禁用插件停止插件端事件监听；进一步撤销站点通知权限由浏览器管理。人力是首次测试与误报排查，额外模型调用和付费功能在已查入口未见，但用户原本运行的任务仍会使用原有资费。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:23-44](https://github.com/Aisland-SJL/dsh-reminder/blob/bd1b64f7056297d07ae49baecb90f1584c11f415/src/index.ts#L23-L44)

宿主设置和远端声明。

<details>
<summary>查看原文（22行）</summary>

```text
/** Services required before load: the settings provider and the Typert registry. */
export const inject = ['settings', 'typert']

/**
 * Mount the reminder settings namespace and its Remote wire face.
 * @param ctx - host cordis context.
 */
export function apply(ctx: Context): void {
  const settings = registerReminderSettings(ctx)
  const readSettings = () => settings.get()
  const writeSettings = async (update: ReminderSettingsUpdate) => {
    await settings.update({ [update.field]: update.value })
    return settings.get()
  }
  new ReminderRuntime(ctx, readSettings, writeSettings)
  // Strict endpoint registration: the gateway resolves reminder/<method>
  // from this manifest, independent of decorator marker state.
  ctx.effect(() => {
    const dispose = ctx.typert.register(TYPERT_MANIFEST)
    return () => { void dispose() }
  }, 'dsh-reminder: typert manifest')
}
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:132-159](https://github.com/Aisland-SJL/dsh-reminder/blob/bd1b64f7056297d07ae49baecb90f1584c11f415/src/client/index.ts#L132-L159)

真实 Remote 与首次音频/权限手势。

<details>
<summary>查看原文（28行）</summary>

```text
  ctx.effect(async () => {
    const dispose = await ctx.remote.$mount(REMINDER_REMOTE)
    reminderRemote = (ctx.reflect as unknown as { get(name: string): unknown }).get('remote.reminder') as ReminderNamespaceFace | undefined
    if (reminderRemote === undefined) {
      throw new Error('dsh-reminder: the reminder Remote namespace did not mount')
    }
    await loadSettings()
    return () => {
      settingsGeneration += 1
      reminderRemote = undefined
      void dispose()
    }
  }, 'dsh-reminder: remote')

  // Chrome 的自动播放策略：音频上下文必须在用户手势中创建/恢复。
  // 首次点击/按键即解锁音频；权限仍为 default 时顺带申请一次。
  {
    const gesture = (): void => {
      unlockAudio()
      if (typeof Notification !== 'undefined' && Notification.permission === 'default') {
        requestNotifyPermission()
        record('permission requested from user gesture; result=' + notifyState())
      }
      window.removeEventListener('pointerdown', gesture)
      window.removeEventListener('keydown', gesture)
    }
    window.addEventListener('pointerdown', gesture)
    window.addEventListener('keydown', gesture)
```

</details>

**依据 3 · 源码核查**：[src/client/index.ts:363-374](https://github.com/Aisland-SJL/dsh-reminder/blob/bd1b64f7056297d07ae49baecb90f1584c11f415/src/client/index.ts#L363-L374)

客户端设置界面装入。

<details>
<summary>查看原文（12行）</summary>

```text
  // ---- settings section -----------------------------------------------------
  ctx.slots.inject('settings.section', () => ctx.slots.register({
    name: 'settings.section',
    id: 'reminder',
    order: 60,
    label: () => '提醒',
    locale: NS,
    inject: (): ReminderSectionInjected => ({
      hooks: { settings: settingsStore },
      // The section hands each field its correctly-typed value; the cast
      // narrows to the wire's discriminated union.
      update: async (field, value) => {
```

</details>

**依据 4 · 源码核查**：[src/client/notify.ts:126-171](https://github.com/Aisland-SJL/dsh-reminder/blob/bd1b64f7056297d07ae49baecb90f1584c11f415/src/client/notify.ts#L126-L171)

授权失败与时间范围。

<details>
<summary>查看原文（46行）</summary>

```text
export function popupNotify(title: string, options: PopupNotifyOptions): boolean {
  if (typeof Notification === 'undefined') return false
  if (Notification.permission !== 'granted') {
    requestNotifyPermission()
    return false
  }
  // 注意：Chrome 页面上下文创建的 Notification 不允许带 actions
  // （只有 ServiceWorker 持久通知才支持），带 actions 会直接抛异常。
  // 关闭/忽略由自动消散（3-5s）承担，点击本体即回 DSH。
  const notificationOptions = {
    body: options.body,
    tag: options.tag,
    silent: true,
    ...(options.icon !== undefined ? { icon: options.icon } : {}),
  } as NotificationOptions
  let notification: Notification
  try {
    notification = new Notification(title, notificationOptions)
  } catch (error) {
    const debug = (window as unknown as { __dshReminderDebug?: { events: string[] } }).__dshReminderDebug
    const message = error instanceof Error ? (error.name + ': ' + error.message) : String(error)
    if (debug !== undefined && debug !== null) debug.events.push(Date.now() + ' notification construct FAILED: ' + message)
    console.error('[dsh-reminder] notification construct failed:', error)
    return false
  }
  console.info('[dsh-reminder] notification created:', title, '| tag=' + options.tag)
  if (options.sound !== false) playChime()
  const timer = setTimeout(() => {
    notification.close()
  }, options.durationMs)
  notification.onclick = () => {
    clearTimeout(timer)
    notification.close()
    window.focus()
    options.onOpen(options.sessionId)
  }
  notification.onclose = () => {
    clearTimeout(timer)
  }
  return true
}

/** Clamp the stored completion-duration seconds into the popup's 3-5s window. */
export function popupDurationMs(seconds: number): number {
  if (!Number.isFinite(seconds)) return 4000
  return Math.min(5, Math.max(3, Math.round(seconds))) * 1000
```

</details>

**依据 5 · 作者声明**：[README.zh.md:77-81](https://github.com/Aisland-SJL/dsh-reminder/blob/bd1b64f7056297d07ae49baecb90f1584c11f415/README.zh.md#L77-L81)

作者说明浏览器动作和音频限制。

```text
## ⚠️ 已知约束

- Chrome 页面通知**不支持按钮**（actions 仅 ServiceWorker 持久通知可用）——关闭方式：自动消失 / 悬停系统 ✕
- 通知权限必须**用户手势**申请（浏览器安全规定）——设置页按钮一键完成
- 提示音需首次点击解锁（Web Audio 自动播放策略）
```

#### 缺口

- 操作系统通知权限和显示策略依宿主组合，未独立验证
  **影响**：影响不同设备的适配与退出
  **进一步探讨**：在自己的浏览器确认设置、焦点和禁用后是否仍出现通知

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时可以采用，怎样检验审批重新提醒的价值？

**研究主题**：采用判断、新假设与验证

#### 完整回答

在只用一个 DSH Web 标签且允许站点系统通知的个人环境，可用手动测试检查通道，再让一个无敏感输出的测试会话产生等待许可和正常完成各一次；返回宿主核对任务状态，测试可靠前保留原有关注方式。若关闭权限、环境抑制通知或审批提醒会在看到前自动消失，停止依赖跨窗口通知。面向经常离开页面的用户，可以实验给未完成审批提供可在下一次查看时恢复的提示状态，避免一次 transient 通知被错过就无人响应。对照现有短提示，使用同一组长等待审批记录错过次数与重复次数；若用户能及时回宿主或新提示带来更多干扰，则不需要追加此机制。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:260-276](https://github.com/Aisland-SJL/dsh-reminder/blob/bd1b64f7056297d07ae49baecb90f1584c11f415/src/client/index.ts#L260-L276)

一次审批被标记已见并走普通计时通知。

<details>
<summary>查看原文（17行）</summary>

```text
  const notifyApprovals = (sessionId: string, displayTitle: string, waits: PendingApprovalView[]): void => {
    if (!currentSettings.approvalEnabled) return
    for (const wait of waits) {
      const key = sessionId + ':' + wait.approvalId
      if (seenApprovals.has(key)) continue
      seenApprovals.add(key)
      const body = wait.toolName !== '' ? wait.toolName : displayTitle
      const shown = popupNotify('等待你的许可', {
        tag: key,
        body,
        sessionId,
        durationMs: popupDurationMs(currentSettings.completionDuration),
        icon: ICON_APPROVAL,
        onOpen: (id) => { sessions.open(asSessionId(id)) },
      })
      record('approval popup ' + (shown ? 'SHOWN: ' : 'BLOCKED (permission=' + notifyState() + '): ') + key + ' body=' + body)
    }
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:342-361](https://github.com/Aisland-SJL/dsh-reminder/blob/bd1b64f7056297d07ae49baecb90f1584c11f415/src/client/index.ts#L342-L361)

重连恢复订阅而未实现待办持久补发。

<details>
<summary>查看原文（20行）</summary>

```text
    // Approvals: notify each NEW approval id (edge-based, remembered forever).
    for (const [id, row] of rows) {
      if (row.pendingInteraction !== 'approval') continue
      let waits = approvalWaitsOf(id)
      if (waits.length === 0) waits = [{ approvalId: FALLBACK_APPROVAL_ID, toolName: '', reason: undefined }]
      notifyApprovals(id, row.displayTitle, waits)
    }

    if (current !== stagedSessionId) attachStaged(current)
  }
  ctx.effect(() => sessions.list.subscribe(applyList), 'dsh-reminder: session list')
  applyList()

  // Reconnect: bindings die with the generation; re-attach after the next list pull.
  ctx.on('connection/reset', () => {
    detachStaged()
    void loadSettings()
    const current = sessions.list.getSnapshot().current
    attachStaged(current === undefined ? undefined : String(current))
  })
```

</details>

**依据 3 · 源码核查**：[src/client/notify.ts:151-165](https://github.com/Aisland-SJL/dsh-reminder/blob/bd1b64f7056297d07ae49baecb90f1584c11f415/src/client/notify.ts#L151-L165)

点击及关闭只处理当前弹窗。

<details>
<summary>查看原文（15行）</summary>

```text
  console.info('[dsh-reminder] notification created:', title, '| tag=' + options.tag)
  if (options.sound !== false) playChime()
  const timer = setTimeout(() => {
    notification.close()
  }, options.durationMs)
  notification.onclick = () => {
    clearTimeout(timer)
    notification.close()
    window.focus()
    options.onOpen(options.sessionId)
  }
  notification.onclose = () => {
    clearTimeout(timer)
  }
  return true
```

</details>

#### 缺口

- 是否减少等待和打断取决于真实用户习惯
  **影响**：不能量化总节时
  **进一步探讨**：对等候时长、漏报和误触做小样对照

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
