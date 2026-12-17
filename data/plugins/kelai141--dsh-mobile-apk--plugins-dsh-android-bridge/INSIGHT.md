# DSH Android Bridge

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[bee1261](https://github.com/kelai141/dsh-mobile-apk/tree/bee1261d1f8b1f7c548dae913e4d39a917c60e5e/plugins/dsh-android-bridge)

<!-- BEGIN META -->
[![GitHub ★ 1,218](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C218&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/kelai141/dsh-mobile-apk)
<!-- END META -->

> **功能**：为配套 Android 应用提供共享浏览器传输和会话通知。

> **亮点**：会话结束时把结果和是否应提醒分别传递，避免把主动停止一概当成完成提醒。[Q01](#research-q01)

> **主要限制**：报告排进写入队列后还要经过文件追加、原生读取和权限判断，任一步都可能没有可见提醒。[Q02](#research-q02)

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
  - [Q01 · 通知比通用完成标记多提供什么？](#detail-section-11)
  - [Q02 · 落盘后能否保证提醒？](#detail-section-12)
  - [Q03 · 哪些人适合验证？](#detail-section-13)
  - [Q04 · 如何检验传递缺口？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：手机用户切离 DSH 后需要分辨任务完成与主动停止。[Q01](#research-q01)

直接查看会话历史更适合没有配套壳的用户。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 结果投影 | 区分任务状态 | 依赖上游原因 |
| 通知传递 | 输出报告 | 需要配套应用 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 配套 APK 与会话服务 | 必需 | 事件传递 | 独立网页缺消费端 |
| 目录写入和通知授权 | 展示所需 | 传递报告 | 可能无提醒 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 维护者确认壳内配置 | 检查包已挂载 |
| 生成 | 使用合成会话 | 对照结束类型 |
| 核对 | 检查通知与会话 | 缺失时回读历史 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 壳构建资源 | 匹配版本 | 耗时未知 |
| 持续使用 | 文件写入 | 查看结果 | 写入量未知 |
| 失败恢复 | 本地记录 | 检查权限和留存 | 耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 报告 | 保存结果类别 | 到达率 |
| 静默 | 有单条策略 | 系统显示行为 |

> **思考**：报告排进写入队列后还要经过文件追加、原生读取和权限判断，任一步都可能没有可见提醒。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：会话结束时把结果和是否应提醒分别传递，避免把主动停止一概当成完成提醒。[Q01](#research-q01)

批处理减少逐条写入机会，但最后一次失败缺少持续重试保证。

<a id="detail-section-5"></a>

### 1.4 主要限制

报告排进写入队列后还要经过文件追加、原生读取和权限判断，任一步都可能没有可见提醒。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

仅观察配套壳，关键任务回查会话记录，不单独安装。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

通知链有源码支持，实际送达未测。

- 已检查：作者 README、包清单、源码路径 scripts/profile-web.cordis.patch.yml、plugins/dsh-android-bridge/src/index.ts、plugins/dsh-android-bridge/src/shared-notifications.ts、plugins/dsh-android-bridge/src/notify-projection.ts、plugins/dsh-android-bridge/src/client/index.ts、app/src/main/java/com/dsharnessmobile/shell/NotifyStore.kt、app/src/main/java/com/dsharnessmobile/shell/NotifyCenter.kt、plugins/dsh-android-bridge/package.json 及固定范围 inventory；组件：plugins/dsh-android-bridge。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅核对通知分支，不评估设备操作。
- 下一步：区分合成任务写入、读取和权限决策三阶段。

**分析版本**

- **仓库**：[kelai141/dsh-mobile-apk](https://github.com/kelai141/dsh-mobile-apk)
- **版本号**：0.3.0（[固定提交 bee1261](https://github.com/kelai141/dsh-mobile-apk/tree/bee1261d1f8b1f7c548dae913e4d39a917c60e5e)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可试验按轮次关联写入与投递决策，检验能否区分漏报和静默。[Q04](#research-q04)

区分合成任务写入、读取和权限决策三阶段。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 1 | 45 | 30 | 12 | — |
| .ts | source | 8 | 2081 | 1587 | 357 | — |
| .mjs | test | 6 | 1755 | 1535 | 103 | — |

</details>

**活跃度**

[![Issue 未关闭 12](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=12&color=737b86&logo=github)](https://github.com/kelai141/dsh-mobile-apk/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 74](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=74&color=737b86&logo=github)](https://github.com/kelai141/dsh-mobile-apk/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 65](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=65&color=737b86&logo=github)](https://github.com/kelai141/dsh-mobile-apk/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查 Android 壳中一轮结束怎样转成用户可辨的结果。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 通知比通用完成标记多提供什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

在手机上切到其他应用的 DSH 用户需要知道上一轮是完成、被阻塞还是主动停止。Web 配置显式加载私有子包，由宿主注册会话监听，并把结束原因、标题、摘要和会话标识组成报告。只有 completed 算作成功，未知值仍会请求提醒；中止和中断不请求弹出。比单一任务完成标记多保留了可核对的结果类别。原生展示由 APK 完成，浏览器入口没有另建设置界面。合格结果是回到同一会话能核对原因，不能用弹窗数量统计完成数。

#### 证据与依据

**依据 1 · 源码核查**：[scripts/profile-web.cordis.patch.yml:77-78](https://github.com/kelai141/dsh-mobile-apk/blob/bee1261d1f8b1f7c548dae913e4d39a917c60e5e/scripts/profile-web.cordis.patch.yml#L77-L78)

明确挂载。

```text
    - id: android-bridge
      name: '@dsh-android/dsh-android-bridge'
```

**依据 2 · 源码核查**：[plugins/dsh-android-bridge/src/index.ts:107-110](https://github.com/kelai141/dsh-mobile-apk/blob/bee1261d1f8b1f7c548dae913e4d39a917c60e5e/plugins/dsh-android-bridge/src/index.ts#L107-L110)

安装监听。

```text
  const notifications = installSharedNotifications(ctx, {
    logger: ctx.logger?.('dsh-android-bridge'),
  })
  ctx.effect?.(() => () => notifications.dispose())
```

**依据 3 · 源码核查**：[plugins/dsh-android-bridge/src/shared-notifications.ts:293-300](https://github.com/kelai141/dsh-mobile-apk/blob/bee1261d1f8b1f7c548dae913e4d39a917c60e5e/plugins/dsh-android-bridge/src/shared-notifications.ts#L293-L300)

订阅事件。

```text
  // The upstream event map is declared in a peer package whose published types
  // do not list `session/event`; the old bridge used the same runtime event name.
  const onEvent = (ctx as unknown as {
    on(name: string, handler: (session: unknown, event: unknown) => void): () => void
  }).on
  onEvent.call(ctx, 'session/event', (session: unknown, event: unknown) => {
    if (event === null || typeof event !== 'object') return
    const ev = event as { type?: string; data?: Record<string, unknown> }
```

**依据 4 · 源码核查**：[plugins/dsh-android-bridge/src/shared-notifications.ts:325-336](https://github.com/kelai141/dsh-mobile-apk/blob/bee1261d1f8b1f7c548dae913e4d39a917c60e5e/plugins/dsh-android-bridge/src/shared-notifications.ts#L325-L336)

报告内容。

<details>
<summary>查看原文（12行）</summary>

```text
        case 'turn/end': {
          const kind = turnEndKind(ev.data?.reason)
          if (kind === 'unknown') options.logger?.warn?.('turn/end reason.kind 未知（上游新增 kind？）：' + JSON.stringify(ev.data?.reason ?? null))
          const report = notifyState.endTurn({ sessionId, turn: ev.data?.turn, reason: ev.data?.reason, now })
          if (shouldPopupReport(report.outcome)) appendTaskMarker(report.sessionId, report.title, report.summary || '任务完成')
          appendNotify({
            kind: 'report', outcome: report.outcome, outcomeLabel: reportOutcomeLabel(report.outcome),
            sessionId: report.sessionId, title: report.title, summary: report.summary, body: report.body,
            durationMs: report.durationMs, durationLabel: formatDuration(report.durationMs),
            toolCount: report.toolCount, turn: report.turn, presentedFiles: report.presentedFiles,
            popup: shouldPopupReport(report.outcome),
          })
```

</details>

**依据 5 · 源码核查**：[plugins/dsh-android-bridge/src/notify-projection.ts:37-52](https://github.com/kelai141/dsh-mobile-apk/blob/bee1261d1f8b1f7c548dae913e4d39a917c60e5e/plugins/dsh-android-bridge/src/notify-projection.ts#L37-L52)

未知和值判定。

<details>
<summary>查看原文（16行）</summary>

```text
export function turnEndKind(reason: unknown): TurnEndKindOrUnknown {
  if (reason === null || typeof reason !== 'object') return 'unknown'
  const kind = (reason as { kind?: unknown }).kind
  return typeof kind === 'string' && (TURN_END_KINDS as readonly string[]).includes(kind)
    ? (kind as TurnEndKind)
    : 'unknown'
}

/**
 * D13 修复点：只有 `reason.kind === 'completed'` 才算成功。
 * 现状误读 `reason.outcome === 'success'`（该字段根本不存在）→ `.live.ndjson` 的
 * `turn_end.ok` 恒 false。
 */
export function turnEndOk(reason: unknown): boolean {
  return turnEndKind(reason) === 'completed'
}
```

</details>

**依据 6 · 源码核查**：[plugins/dsh-android-bridge/src/notify-projection.ts:92-107](https://github.com/kelai141/dsh-mobile-apk/blob/bee1261d1f8b1f7c548dae913e4d39a917c60e5e/plugins/dsh-android-bridge/src/notify-projection.ts#L92-L107)

弹出决策。

<details>
<summary>查看原文（16行）</summary>

```text
export function shouldPopupReport(kind: TurnEndKindOrUnknown): boolean {
  switch (kind) {
    case 'completed':
    case 'error':
    case 'blocked':
    case 'max-tokens':
      return true
    case 'aborted':
    case 'interrupted':
      // 同组理由：都不是「用户要的结果」，且都不需要用户当场处理（详见上方文档注释）。
      return false
    default:
      // 未知 kind 也必须可见（否则上游新增 kind 时用户永远收不到「任务结束了」），
      // 由调用方同时记日志。
      return true
  }
```

</details>

**依据 7 · 源码核查**：[plugins/dsh-android-bridge/src/client/index.ts:14-19](https://github.com/kelai141/dsh-mobile-apk/blob/bee1261d1f8b1f7c548dae913e4d39a917c60e5e/plugins/dsh-android-bridge/src/client/index.ts#L14-L19)

客户端空入口。

```text
 * Client plugin body: browser half is intentionally empty after the ADB panel removal.
 * @param _ctx - client root context (unused).
 */
export function apply(_ctx: ClientContext): void {
  // Intentionally empty: the phone-control surface lives in dsh-client-ui-responsive.
}
```

#### 缺口

- 宿主新增的结束类型如何展示未实测。
  **影响**：未知状态需人工复核。
  **进一步探讨**：对照完成、中止和未知原因的真实会话历史。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 落盘后能否保证提醒？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

报告先积累为文本，达到大小条件或定时后才写。追加抛错会在出队前返回，后续新事件可能重新排程；定时器回调先清空句柄，若没有新事件，不能指望定时器自己持续重试。处置只尽力冲刷。Android 读取通知文件中的 popup 字段并交给通知中心，报告可降为静默，系统权限还可阻止展示。批写可减少频繁文件调用，移植时需保留接收端确认，否则无法区分未写、静默与被拒。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh-android-bridge/src/shared-notifications.ts:200-209](https://github.com/kelai141/dsh-mobile-apk/blob/bee1261d1f8b1f7c548dae913e4d39a917c60e5e/plugins/dsh-android-bridge/src/shared-notifications.ts#L200-L209)

通知文件。

<details>
<summary>查看原文（10行）</summary>

```text
  const home = homeDir(env)
  const taskDoneFile = home + '/.task-done.ndjson'
  const notifyFile = home + '/.notify.ndjson'
  const liveFile = home + '/.live.ndjson'
  const taskMarkerBatch = createFileAppendix(taskDoneFile)
  let notifyBytes = 0
  try { notifyBytes = statSync(notifyFile).size } catch { notifyBytes = 0 }
  const notifyBatch = createFileAppendix(notifyFile, {
    append: (target, text) => { appendFileSync(target, text); notifyBytes += Buffer.byteLength(text) },
  })
```

</details>

**依据 2 · 源码核查**：[plugins/dsh-android-bridge/src/shared-notifications.ts:59-69](https://github.com/kelai141/dsh-mobile-apk/blob/bee1261d1f8b1f7c548dae913e4d39a917c60e5e/plugins/dsh-android-bridge/src/shared-notifications.ts#L59-L69)

失败时不出队。

<details>
<summary>查看原文（11行）</summary>

```text
  const flush = (): void => {
    if (queue.length === 0) { stopTimer(); return }
    const text = queue.join('')
    try { append(file, text) } catch { return }
    let dropped = 0
    let removedBytes = 0
    while (dropped < queue.length && removedBytes < text.length) {
      removedBytes += queue[dropped].length
      dropped += 1
    }
    queue = queue.slice(dropped)
```

</details>

**依据 3 · 源码核查**：[plugins/dsh-android-bridge/src/shared-notifications.ts:73-88](https://github.com/kelai141/dsh-mobile-apk/blob/bee1261d1f8b1f7c548dae913e4d39a917c60e5e/plugins/dsh-android-bridge/src/shared-notifications.ts#L73-L88)

定时与大小门槛。

<details>
<summary>查看原文（16行）</summary>

```text
  const ensureTimer = (): void => {
    if (timer !== null || disposed) return
    timer = setTimer(() => { timer = null; flush() }, windowMs)
  }
  return {
    push(line) {
      if (disposed) return
      const text = line.endsWith('\n') ? line : line + '\n'
      queue.push(text)
      bytes += text.length
      if (bytes >= maxBytes) { stopTimer(); flush(); return }
      ensureTimer()
    },
    flush,
    pending: () => timer !== null,
    dispose() { disposed = true; stopTimer() },
```

</details>

**依据 4 · 源码核查**：[plugins/dsh-android-bridge/src/shared-notifications.ts:346-349](https://github.com/kelai141/dsh-mobile-apk/blob/bee1261d1f8b1f7c548dae913e4d39a917c60e5e/plugins/dsh-android-bridge/src/shared-notifications.ts#L346-L349)

尽力收尾。

```text
  const cleanup = (): void => {
    for (const batch of [taskMarkerBatch, notifyBatch, liveBatch]) {
      try { batch.flush() } catch { /* best effort */ }
      try { batch.dispose() } catch { /* best effort */ }
```

**依据 5 · 源码核查**：[app/src/main/java/com/dsharnessmobile/shell/NotifyStore.kt:36-38](https://github.com/kelai141/dsh-mobile-apk/blob/bee1261d1f8b1f7c548dae913e4d39a917c60e5e/app/src/main/java/com/dsharnessmobile/shell/NotifyStore.kt#L36-L38)

读取文件名。

```text
  const val FILE_NAME = ".notify.ndjson"
  const val LEGACY_FILE = ".task-done.ndjson"
  const val ROTATED_NAME = ".notify.ndjson.1"
```

**依据 6 · 源码核查**：[app/src/main/java/com/dsharnessmobile/shell/NotifyStore.kt:377-380](https://github.com/kelai141/dsh-mobile-apk/blob/bee1261d1f8b1f7c548dae913e4d39a917c60e5e/app/src/main/java/com/dsharnessmobile/shell/NotifyStore.kt#L377-L380)

读取弹出字段。

```text
      turn = j.optInt("turn", 0),
      presentedFiles = presented,
      popup = j.optBoolean("popup", true),
      toolName = j.optString("toolName", ""),
```

**依据 7 · 源码核查**：[app/src/main/java/com/dsharnessmobile/shell/NotifyStore.kt:585-588](https://github.com/kelai141/dsh-mobile-apk/blob/bee1261d1f8b1f7c548dae913e4d39a917c60e5e/app/src/main/java/com/dsharnessmobile/shell/NotifyStore.kt#L585-L588)

分发入口。

```text
    // 补投走 notifyEvent(foreground=false)，不经过本函数，故不存在递归。
    if (!foreground && NotifySuppressQueue.pendingCount() > 0) NotifySuppressQueue.flush(context)
    val result = NotifyCenter.notifyEvent(context, entry, foreground = foreground)
    // J-2：这条「投递结果」是本缺陷唯一的终态记账，详档 §6.2/§6.3 的分流表按它判 POSTED /
```

**依据 8 · 源码核查**：[app/src/main/java/com/dsharnessmobile/shell/NotifyCenter.kt:835-840](https://github.com/kelai141/dsh-mobile-apk/blob/bee1261d1f8b1f7c548dae913e4d39a917c60e5e/app/src/main/java/com/dsharnessmobile/shell/NotifyCenter.kt#L835-L840)

静默分支。

```text
  fun formDecision(face: Face, entryPopup: Boolean): FormDecision = when {
    entryPopup -> FormDecision(false, face.popup, "popup-honored")
    !face.popup -> FormDecision(false, false, "already-silent")
    face == Face.QUESTION || face == Face.APPROVAL -> FormDecision(false, true, "interactive-popup-kept")
    else -> FormDecision(true, false, "degraded-to-silent")
  }
```

**依据 9 · 源码核查**：[app/src/main/java/com/dsharnessmobile/shell/NotifyCenter.kt:902-908](https://github.com/kelai141/dsh-mobile-apk/blob/bee1261d1f8b1f7c548dae913e4d39a917c60e5e/app/src/main/java/com/dsharnessmobile/shell/NotifyCenter.kt#L902-L908)

权限分支。

```text
    }
    if (!hasPermission(app)) {
      NotifyProbe.log(app, "dsh-notify", "notify skipped (POST_NOTIFICATIONS not granted): " + face.category)
      listener?.onPermissionDenied()
      // A waiting question or approval must outlive the permission state. Persist it before the
      // source cursor moves; report/silent events remain ordinary permission denials.
      if (face.interactive) {
```

**依据 10 · 源码核查**：[app/src/main/java/com/dsharnessmobile/shell/NotifyCenter.kt:930-930](https://github.com/kelai141/dsh-mobile-apk/blob/bee1261d1f8b1f7c548dae913e4d39a917c60e5e/app/src/main/java/com/dsharnessmobile/shell/NotifyCenter.kt#L930-L930)

应用决策。

```text
    val form = formDecision(face, entry.popup)
```

#### 缺口

- 写入失败后最后一条报告能否恢复未知。
  **影响**：不适合唯一任务告警。
  **进一步探讨**：在隔离壳用合成消息检查写入失败、后续事件和退出后的报告数。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 哪些人适合验证？

**研究主题**：依赖、兼容与流程、采用判断、效果与总成本

#### 完整回答

当前只建议配套 APK 的维护者观察。包标为私有，已有 DSH Web 并不意味着有 Android 消费者。需协调壳内配置、可写目录、通知权限和运行时会话接口。报告含正文与文件信息，实时记录还可能包含回复片段。验证应使用无敏感测试会话，结束后核对通知权限和本地记录，不能把关闭弹窗当作清除。按一轮正确识别的任务分别统计存储写入、构建资源、人工回查与重测时间。没有配套壳时直接查看会话更可行。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh-android-bridge/package.json:24-28](https://github.com/kelai141/dsh-mobile-apk/blob/bee1261d1f8b1f7c548dae913e4d39a917c60e5e/plugins/dsh-android-bridge/package.json#L24-L28)

私有子包。

```text
  "files": [
    "lib"
  ],
  "license": "MIT",
  "private": true,
```

**依据 2 · 源码核查**：[plugins/dsh-android-bridge/src/index.ts:14-15](https://github.com/kelai141/dsh-mobile-apk/blob/bee1261d1f8b1f7c548dae913e4d39a917c60e5e/plugins/dsh-android-bridge/src/index.ts#L14-L15)

依赖服务。

```text
export const name = 'dsh-android-bridge'
export const inject = ['sandboxPolicy', 'sessions'] as const
```

**依据 3 · 源码核查**：[plugins/dsh-android-bridge/src/shared-notifications.ts:280-287](https://github.com/kelai141/dsh-mobile-apk/blob/bee1261d1f8b1f7c548dae913e4d39a917c60e5e/plugins/dsh-android-bridge/src/shared-notifications.ts#L280-L287)

实时摘要与结束结果。

```text
      const text = visibleText(content)
      appendLive(JSON.stringify({ t, s: sessionId, k: 'text', sum: text.slice(0, 160) || '（空回复）' }))
      return
    }
    if (kind === 'turn/end') {
      const reason = (ev.data as { reason?: unknown })?.reason
      appendLive(JSON.stringify({ t, s: sessionId, k: 'turn_end', ok: turnEndOk(reason), kind: turnEndKind(reason) }))
      return
```

**依据 4 · 源码核查**：[plugins/dsh-android-bridge/src/shared-notifications.ts:330-336](https://github.com/kelai141/dsh-mobile-apk/blob/bee1261d1f8b1f7c548dae913e4d39a917c60e5e/plugins/dsh-android-bridge/src/shared-notifications.ts#L330-L336)

报告字段。

```text
          appendNotify({
            kind: 'report', outcome: report.outcome, outcomeLabel: reportOutcomeLabel(report.outcome),
            sessionId: report.sessionId, title: report.title, summary: report.summary, body: report.body,
            durationMs: report.durationMs, durationLabel: formatDuration(report.durationMs),
            toolCount: report.toolCount, turn: report.turn, presentedFiles: report.presentedFiles,
            popup: shouldPopupReport(report.outcome),
          })
```

#### 缺口

- 未验证实际安装包及退出后留存。
  **影响**：不支持建议独立安装。
  **进一步探讨**：由维护者在匹配测试壳检查权限、记录轮转与关闭后的保留范围。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何检验传递缺口？

**研究主题**：新假设与验证

#### 完整回答

可按会话和轮次分别记录写入、读取与展示决策，只保留状态而不复制正文。相比只看通知栏，这可能帮助解释主动静默和写入失败。若原生诊断已覆盖这些阶段，新增记录可能重复。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh-android-bridge/src/shared-notifications.ts:330-336](https://github.com/kelai141/dsh-mobile-apk/blob/bee1261d1f8b1f7c548dae913e4d39a917c60e5e/plugins/dsh-android-bridge/src/shared-notifications.ts#L330-L336)

报告提供轮次。

```text
          appendNotify({
            kind: 'report', outcome: report.outcome, outcomeLabel: reportOutcomeLabel(report.outcome),
            sessionId: report.sessionId, title: report.title, summary: report.summary, body: report.body,
            durationMs: report.durationMs, durationLabel: formatDuration(report.durationMs),
            toolCount: report.toolCount, turn: report.turn, presentedFiles: report.presentedFiles,
            popup: shouldPopupReport(report.outcome),
          })
```

**依据 2 · 源码核查**：[app/src/main/java/com/dsharnessmobile/shell/NotifyCenter.kt:835-840](https://github.com/kelai141/dsh-mobile-apk/blob/bee1261d1f8b1f7c548dae913e4d39a917c60e5e/app/src/main/java/com/dsharnessmobile/shell/NotifyCenter.kt#L835-L840)

展示策略有不同原因。

```text
  fun formDecision(face: Face, entryPopup: Boolean): FormDecision = when {
    entryPopup -> FormDecision(false, face.popup, "popup-honored")
    !face.popup -> FormDecision(false, false, "already-silent")
    face == Face.QUESTION || face == Face.APPROVAL -> FormDecision(false, true, "interactive-popup-kept")
    else -> FormDecision(true, false, "degraded-to-silent")
  }
```

#### 缺口

- 跨端轮次匹配可靠性未知。
  **影响**：不能作为已有投递凭据。
  **进一步探讨**：交错两会话并切换权限，对比误判和额外写入，错配增加或未改善即停止。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
