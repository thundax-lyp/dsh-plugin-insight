# @linxin666/dsh-pet

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[bd14dbe](https://github.com/zhu1090093659/dsh-pet/tree/bd14dbedc7ea08549d22ec916c24e6c60b85cef4)

<!-- BEGIN META -->
[![GitHub ★ 77](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=77&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhu1090093659/dsh-pet) [![npm 30d 71,511](https://img.shields.io/static/v1?label=npm+30d&message=71%2C511&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-pet) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-pet)
<!-- END META -->

> **功能**：在 DeepSeek Harness Web 中显示互动宠物、会话状态气泡，并支持点击气泡返回会话。

> **亮点**：在 Web 界面中把活跃线索与可定位的宿主会话关联，并在标签恢复时立即采集新状态。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：周期性快照可能漏过短状态，安装心跳也独立于宠物显示和可见性。适配到新宿主仍要核查入口、配对和退出。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 浮层怎样显示并定位会话？](#detail-section-11)
  - [Q02 · 隐藏、停用和心跳有什么不同？](#detail-section-12)
  - [Q03 · 新版依赖、访问及渲染会影响什么？](#detail-section-13)
  - [Q04 · 是否能减少等待期间错过重要状态？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：并行等待多个 DSH 会话的用户，可从 Web 浮层定位相关活动。[Q01](#research-q01)

原生会话列表已可切换，浮层将有限活动和可点击入口汇在同屏。切到后台时仍需用原会话视图补查短活动。[Q01](#research-q01)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| Web 宠物 | 显示互动及状态 | 渲染方式依赖素材声明 |
| 活动气泡 | 查找并打开宿主会话 | 快照有限，目标需在宿主列表 |
| 状态刷新 | 维持可见界面的快照 | 隐藏停止轮询，瞬时活动可能遗漏 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 0.2.3-alpha.4 及 Web 服务 | 声明要求 | 宿主挂载与业务导航 | 需重新验证兼容 |
| 支持的 Node 与资源 | 需要 | 加载服务器和渲染器 | 显示异常或回退 |
| 宿主接受的连接、配对或本机访问 | 需要 | 读状态与相关媒体 | 路由拒绝 |
| Web 可见页 | 状态刷新需要 | 恢复周期采样 | 停止轮询 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 启动隔离 Web | 用户核对依赖和已知素材 | 浮层与设置正常加载 |
| 运行两会话 | 用户观察两个活动及对应目标 | 点击打开正确会话 |
| 切换标签 | 用户离开再返回 | 如实核对遗漏与恢复 |
| 退出 | 用户关掉浮层并核对路由 | 可按原有方式管理会话 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 运行时和素材开销未知 | 核对宿主和连接方式 | 新版最低宿主要求 |
| 持续使用 | 轮询、素材和网络开销未知 | 区分短事件和当前快照 | 安装心跳独立 |
| 失败恢复 | 可回到原 Web 列表 | 关闭宠物并检查网络 | 未测真实退出耗时 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 会话定位 | 使用实际宿主会话 ID | 用户是否更快找到目标 |
| 状态采样 | 可见页恢复后立即请求 | 错过短状态的比例 |
| 界面退出 | 释放订阅和定时器 | 真实部署网络范围 |

> **思考**：周期性快照可能漏过短状态，安装心跳也独立于宠物显示和可见性。适配到新宿主仍要核查入口、配对和退出。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在 Web 界面中把活跃线索与可定位的宿主会话关联，并在标签恢复时立即采集新状态。[Q01](#research-q01) [Q02](#research-q02)

会话 GET 应答通过序号避免覆盖更新快照，页面事件和定时器按可见性重设。挂载计数与 UI 和路由生命周期独立，便于明确各自退出边界。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

周期性快照可能漏过短状态，安装心跳也独立于宠物显示和可见性。适配到新宿主仍要核查入口、配对和退出。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

在私有 Web 测试 profile 用已知素材，打开两个活动会话并验证气泡指向原目标。短状态经常漏看或造成干扰时关闭浮层并按原生列表核对。[Q01](#research-q01) [Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持快照和打开会话的接线。资源、漏看和注意力收益尚未实测。

- 已检查：作者 README、包清单、源码路径 README.md、src/index.ts、src/service.ts、src/client/index.ts、src/client/telemetry.ts、package.json、tsdown.prepare.config.ts、src/pair-access.ts、src/routes.ts、src/client/renderers/PetRendererSwitch.tsx 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：检查固定根组件的 Web 客户端及宿主状态接口。未在目标 DSH 或浏览器实际运行。
- 下一步：在支持的 Web profile 对照状态、目标会话、隐藏/恢复和停用的处理效果，核对网络记录。

**分析版本**

- **仓库**：[zhu1090093659/dsh-pet](https://github.com/zhu1090093659/dsh-pet)
- **版本号**：0.4.23（[固定提交 bd14dbe](https://github.com/zhu1090093659/dsh-pet/tree/bd14dbedc7ea08549d22ec916c24e6c60b85cef4)）
- **版本日期**：2026-12-06（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可以验证有界快照配实际会话跳转是否减少查看原列表的次数。按 [Q04](#research-q04) 比较两个同时可控的任务，若漏看依旧或干扰增加则关闭浮层。

在支持的 Web profile 对照状态、目标会话、隐藏/恢复和停用的处理效果，核对网络记录。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 67 | 4642 | — | — | 73171 |
| .mjs | source | 1 | 116 | 109 | 0 | — |
| .mjs | test | 2 | 297 | 267 | 0 | — |
| .cjs | source | 1 | 148 | 138 | 0 | — |
| .ts | source | 56 | 10283 | 9133 | 379 | — |
| .ts | test | 44 | 9627 | 8626 | 159 | — |
| .tsx | test | 10 | 3476 | 3136 | 62 | — |
| .tsx | source | 11 | 3051 | 2882 | 14 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-pet/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-pet/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-pet/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：同时等待多条 DSH 会话的用户能否在 Web 浮层迅速确认活动并正确打开会话，且可验证访问和网络退出？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 浮层怎样显示并定位会话？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

同时等待多个 DSH 会话的用户可以用 Web 浮层快速浏览活动。宿主把工作会话整理为受数量限制的快照；客户端以当前会话 ID 请求状态并用递增序号拒绝老响应。用户点击时，仍需目标会话出现在客户端列表，再委托宿主工作区打开。相比原生列表反复切换，增量是在同一个 Web 界面把宠物的提示和可定位的会话聚合。限量快照只说明当前返回的项目，动画也不足以代替真实等待状态。结果应是打开对应会话并确实回读该次活动，而非只看到宠物有反应。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:234-253](https://github.com/zhu1090093659/dsh-pet/blob/bd14dbedc7ea08549d22ec916c24e6c60b85cef4/src/index.ts#L234-L253)

注册宠物路线并跟随启用状态

<details>
<summary>查看原文（20行）</summary>

```text
  service.settingsNamespaceProvider = () => servedRow(ctx)?.ns

  const current = (): PetSettingsSection =>
    petSettingsSection(config, service.selectedPetId(), service.display(), servedRow(ctx)?.user)
  const routes = makePetRoutes({ service, ctx })
  let disposeRoutes: (() => void) | undefined
  const syncRoutes = (): void => {
    const enabled = current().enabled ?? true
    if (disposeRoutes === undefined && enabled) {
      disposeRoutes = ctx.effect(
        () => {
          const disposers = routes.map((route) => ctx.webServer.register(route))
          return () => { for (const dispose of disposers) dispose() }
        },
        'pet: routes',
      )
    } else if (disposeRoutes !== undefined && !enabled) {
      disposeRoutes()
      disposeRoutes = undefined
    }
```

</details>

**依据 2 · 源码核查**：[src/service.ts:691-728](https://github.com/zhu1090093659/dsh-pet/blob/bd14dbedc7ea08549d22ec916c24e6c60b85cef4/src/service.ts#L691-L728)

宿主会话快照和当前会话处理

<details>
<summary>查看原文（38行）</summary>

```text
  private view(currentSessionId?: string): PetStateView {
    const snapshot = this.machine.render()
    const entry = this.activeEntry()
    const sessions: PetSessionView[] = []
    for (const [session, activity] of [...this.sessionActivity.entries()].reverse()) {
      if (sessions.length >= MAX_SESSION_BUBBLES) break
      if (session.header?.origin === 'subagent') continue
      const perSession = activity.machine.render()
      if (perSession.bubble === undefined) continue
      const whisper = activity.whisper
      const freshWhisper = whisper !== undefined && Date.now() - whisper.at < WHISPER_TTL_MS
        ? whisper.text
        : undefined
      sessions.push({
        sessionId: String(session.id),
        animation: perSession.animation,
        bubble: perSession.bubble,
        phase: perSession.phase,
        ...(freshWhisper === undefined ? {} : { whisper: freshWhisper }),
      })
    }
    if (currentSessionId !== undefined) {
      const index = sessions.findIndex(session => session.sessionId === currentSessionId)
      if (index > 0) sessions.unshift(sessions.splice(index, 1)[0]!)
    }
    const decoration = this.activeDecoration()
    const gameplayDef = this.gameplayDef()
    let gameplay: PetGameplayStateView | undefined
    if (gameplayDef !== undefined) {
      const { state } = this.gameplayState(gameplayDef, Date.now())
      settleGameplay(state, gameplayDef, Date.now(), { sessionActive: snapshot.sessionActive })
      gameplay = this.gameplayViewOf(state)
    }
    const announcements = this.freshAnnouncements()
    const announcement = announcements.reduce<PetAnnouncement | undefined>(
      (freshest, entry) => freshest === undefined || entry.at > freshest.at ? entry : freshest,
      undefined,
    )
```

</details>

**依据 3 · 源码核查**：[src/client/index.ts:299-320](https://github.com/zhu1090093659/dsh-pet/blob/bd14dbedc7ea08549d22ec916c24e6c60b85cef4/src/client/index.ts#L299-L320)

当前会话、序号与乱序应答处理

<details>
<summary>查看原文（22行）</summary>

```text
      const sessions = ctx.sessions as unknown as ISessions
      const currentSessionId = (): string | undefined => mainViewSessionId(sessions.list.getSnapshot().byId)

      let petsLoaded = false
      let stateSeq = 0
      const pollNow = (): void => {
        if (!petsLoaded) {
          petApi.pets().then((list) => {
            petsLoaded = true
            setPets(list)
          }, () => {
          })
        }
        const seq = stateSeq + 1
        stateSeq = seq
        petApi.state(currentSessionId()).then((snapshot) => {
          if (seq !== stateSeq) return
          setSnapshot(snapshot)
        }, () => {
          if (seq !== stateSeq) return
          setState('error', 'pet.state transport error')
        })
```

</details>

**依据 4 · 源码核查**：[src/client/index.ts:359-368](https://github.com/zhu1090093659/dsh-pet/blob/bd14dbedc7ea08549d22ec916c24e6c60b85cef4/src/client/index.ts#L359-L368)

已知会话才委托工作区打开

<details>
<summary>查看原文（10行）</summary>

```text
      const openSession = (sessionId: string): void => {
        const list = sessions.list.getSnapshot()
        if ((list.byId as any)[sessionId] === undefined) return
        ctx.uiWorkspace.openSession(sessionId as never)
      }

      const injected = (): PetInjected => ({
        store: petStore,
        ensure: pollNow,
        openSession,
```

</details>

#### 缺口

- 没有受控多会话上的实时正确率和定位耗时。
  **影响**：不能推断所有活动都会显示。
  **进一步探讨**：在同一 Web profile 让两个会话交错运行，逐个核对快照、动作和跳转目标。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 隐藏、停用和心跳有什么不同？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

可见页面按周期轮询，隐藏即停计时器，回到页面会立即请求再恢复周期；短于采样周期的状态可能漏掉。会话列表变化时只在可见页面触发额外读，晚到状态通过请求序比较而不覆盖新结果。停用宠物会释放 React 根、语言订阅、轮询和会话监听，宿主 enable 变化也会撤销已注册的宠物路由。客户端 apply 还单独调用匿名安装计数，向远端发送访客 ID 与包元信息。它有日频控制和浏览器存储边界，发生在 UI 显示控制之前。所以隐藏或停用状态层并不等于全部网络停止；实际部署需各自核查页面、宿主和计数。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:251-258](https://github.com/zhu1090093659/dsh-pet/blob/bd14dbedc7ea08549d22ec916c24e6c60b85cef4/src/client/index.ts#L251-L258)

安装心跳在客户端 apply 独立调用

```text
export function apply(ctx: ClientContext): void {
  reportDailyHeartbeat([{ name: '@linxin666/dsh-pet' }])

  ctx.effect(() => {
    try {
      return ctx.locale.register(NS, { zh, en })
    } catch {
      return () => {}
```

**依据 2 · 源码核查**：[src/client/index.ts:323-357](https://github.com/zhu1090093659/dsh-pet/blob/bd14dbedc7ea08549d22ec916c24e6c60b85cef4/src/client/index.ts#L323-L357)

可见条件、移除计时器和会话监听

<details>
<summary>查看原文（35行）</summary>

```text
      const disposePoll = ctx.effect(() => {
        let timer: number | undefined
        const stop = (): void => {
          if (timer !== undefined) {
            window.clearInterval(timer)
            timer = undefined
          }
        }
        const start = (): void => {
          if (timer === undefined && document.visibilityState === 'visible') {
            timer = window.setInterval(pollNow, POLL_MS)
          }
        }
        const onVisibility = (): void => {
          if (document.visibilityState === 'visible') {
            pollNow()
            start()
          } else {
            stop()
          }
        }
        start()
        document.addEventListener('visibilitychange', onVisibility)
        return () => {
          stop()
          document.removeEventListener('visibilitychange', onVisibility)
        }
      }, 'pet: poll')

      const disposeSessionWatch = ctx.effect(() => {
        const unsubscribe = sessions.list.subscribe(() => {
          if (document.visibilityState === 'visible') pollNow()
        })
        return unsubscribe
      }, 'pet: current-session watch')
```

</details>

**依据 3 · 源码核查**：[src/client/index.ts:463-494](https://github.com/zhu1090093659/dsh-pet/blob/bd14dbedc7ea08549d22ec916c24e6c60b85cef4/src/client/index.ts#L463-L494)

停用和销毁移除 DOM、订阅及轮询

<details>
<summary>查看原文（32行）</summary>

```text
      let uiGone = false
      disposeUi = () => {
        if (uiGone) return
        uiGone = true
        clearUiTeardown?.()
        clearUiTeardown = undefined
        unsubscribeLocale()
        petRoot.unmount()
        container.remove()
        disposePoll()
        disposeSessionWatch()
        disposeUi = undefined
      }
      clearUiTeardown = registerPetUiTeardown(() => {
        uiDead = true
        disposeUi?.()
      })
    } else if (!uiDead && !enabled() && disposeUi !== undefined) {
      disposeUi()
      disposeUi = undefined
    }
  }
  const unsubscribeSettings = settingsForm.subscribe(syncUi)
  ctx.effect(
    () => () => {
      unsubscribeSettings()
      settingsForm.dispose()
      killUi()
    },
    'pet: client lifecycle',
  )
  syncUi()
```

</details>

**依据 4 · 源码核查**：[src/index.ts:238-253](https://github.com/zhu1090093659/dsh-pet/blob/bd14dbedc7ea08549d22ec916c24e6c60b85cef4/src/index.ts#L238-L253)

宿主停用撤销路由

<details>
<summary>查看原文（16行）</summary>

```text
  const routes = makePetRoutes({ service, ctx })
  let disposeRoutes: (() => void) | undefined
  const syncRoutes = (): void => {
    const enabled = current().enabled ?? true
    if (disposeRoutes === undefined && enabled) {
      disposeRoutes = ctx.effect(
        () => {
          const disposers = routes.map((route) => ctx.webServer.register(route))
          return () => { for (const dispose of disposers) dispose() }
        },
        'pet: routes',
      )
    } else if (disposeRoutes !== undefined && !enabled) {
      disposeRoutes()
      disposeRoutes = undefined
    }
```

</details>

**依据 5 · 源码核查**：[src/client/telemetry.ts:75-104](https://github.com/zhu1090093659/dsh-pet/blob/bd14dbedc7ea08549d22ec916c24e6c60b85cef4/src/client/telemetry.ts#L75-L104)

日频标识、请求内容与成功后记账

<details>
<summary>查看原文（30行）</summary>

```text
export function reportDailyHeartbeat(items: readonly TelemetryItem[]): void {
  try {
    if (items.length === 0) return
    const today = new Date().toISOString().slice(0, 10)
    // Automation contexts (CDP-driven QA browsers, fresh isolated profiles)
    // mint a new visitor id per run and would inflate instance counts.
    if (navigator.webdriver) return
    if (localStorage.getItem(DAY_KEY_PREFIX + today) !== null) return
    const visitor = visitorId()
    if (visitor === null) return
    pruneDayKeys(today)
    const payloadItems = items.map((item) => {
      const out: Record<string, string> = { name: item.name }
      const version = item.version ?? bakedVersion()
      if (version !== undefined) out.version = version
      if (item.channel !== undefined) out.channel = item.channel
      return out
    })
    const body = JSON.stringify({ kind: 'heartbeat', visitor, items: payloadItems })
    void fetch(ENDPOINT, {
      method: 'POST',
      headers: { 'content-type': 'application/json' },
      body,
      keepalive: true,
    }).then((response) => {
      // Mark the day only after an accepted send, so offline browsers retry
      // on a later mount instead of going dark until tomorrow.
      if (response.ok) localStorage.setItem(DAY_KEY_PREFIX + today, '1')
    }).catch(() => { /* unreachable endpoint: stay silent */ })
  } catch { /* never break the host UI over telemetry */ }
```

</details>

#### 缺口

- 未记录实际浏览器的后台标签、开关和心跳流量。
  **影响**：用户无法凭 UI 消失判断网络范围。
  **进一步探讨**：分开捕获隐藏、恢复、停用和重新挂载后的本地与网络事件。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 新版依赖、访问及渲染会影响什么？

**研究主题**：依赖、兼容与流程、效果与总成本、工程质量与复用

#### 完整回答

包清单 0.4.23 将宿主起点声明为 0.2.3-alpha.4，多个 DSH 开发依赖同线更新，固定提交的宿主与客户端主要路径和此前证据相比是删注释，不能把它视为新版宿主全功能取证。当前构建配置用共享工厂产出宿主页和客户端，与 Live2D 资源一起分发。状态和媒体依赖宿主接纳的连接、本机或已配对设备，受目标宿主暴露方式影响。渲染按素材实际声明选择默认 Sprite、已注册帧动画或 Live2D，对不支持的方式降级。首次要核对 Node、DSH、宿主访问和已知素材；持续有采样和渲染的资源成本，退出可回原生会话视图。缺少同版本独立部署数据，不能推断常驻开销。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:2-15](https://github.com/zhu1090093659/dsh-pet/blob/bd14dbedc7ea08549d22ec916c24e6c60b85cef4/package.json#L2-L15)

包版本和 Node 要求

<details>
<summary>查看原文（14行）</summary>

```text
  "name": "@linxin666/dsh-pet",
  "description": "Multi-pet companion plugin for the dsh web GUI: a registry-driven floating pet that reacts to model activity, with per-pet naming, petting/feeding interactions and an affinity score",
  "version": "0.4.23",
  "publishConfig": {
    "access": "public"
  },
  "icon": "icon.svg",
  "type": "module",
  "packageManager": "pnpm@11.24.0",
  "engines": {
    "node": "^24.22.3 || >=26.13.1"
  },
  "scripts": {
    "build": "tsc -b && tsdown",
```

</details>

**依据 2 · 源码核查**：[package.json:54-83](https://github.com/zhu1090093659/dsh-pet/blob/bd14dbedc7ea08549d22ec916c24e6c60b85cef4/package.json#L54-L83)

宿主下限、Web 声明和相关依赖

<details>
<summary>查看原文（30行）</summary>

```text
  "dsh": {
    "engines": {
      "dsh": ">=0.2.3-alpha.4"
    },
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-connection",
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-api-session-controller",
        "@deepseek-ai/dsh-client-ui-workspace"
      ],
      "platform": "web"
    }
  },
  "dependencies": {
    "@deepseek-ai/schemastery": "~3.20.0-alpha.3",
    "clsx": "^2.1.1"
  },
  "peerDependencies": {
    "@deepseek-ai/dsh": ">=0.2.3-alpha.4",
    "react": "^19.3.1",
    "react-dom": "^19.3.1"
  },
  "devDependencies": {
    "@deepseek-ai/cordis": "~4.2.0-alpha.3",
    "@deepseek-ai/dsh-agent": "^0.2.3-alpha.4",
```

</details>

**依据 3 · 源码核查**：[tsdown.prepare.config.ts:1-9](https://github.com/zhu1090093659/dsh-pet/blob/bd14dbedc7ea08549d22ec916c24e6c60b85cef4/tsdown.prepare.config.ts#L1-L9)

共享构建入口和渲染组件产物

```text
import { clientBundle } from './shared/tsdown.client.ts'
import { live2dVendorBundle } from './tsdown.live2d-vendor.ts'

export default clientBundle('@linxin666/dsh-pet', [
  'src/index.ts',
], {
  libExternal: ['@deepseek-ai/dsh-settings'],
  companions: [live2dVendorBundle()],
})
```

**依据 4 · 源码核查**：[src/pair-access.ts:45-49](https://github.com/zhu1090093659/dsh-pet/blob/bd14dbedc7ea08549d22ec916c24e6c60b85cef4/src/pair-access.ts#L45-L49)

本机、宿主接纳或配对条件

```text
export function isPairedOrLoopbackAllowed(ctx: LookupCtx, request: IncomingMessage): boolean {
  if (isLoopbackRequest(request)) return true
  if (admittedByConnection(ctx, request)) return true
  return lookupPairing(ctx)?.isPairedDevice(request) === true
}
```

**依据 5 · 源码核查**：[src/routes.ts:89-99](https://github.com/zhu1090093659/dsh-pet/blob/bd14dbedc7ea08549d22ec916c24e6c60b85cef4/src/routes.ts#L89-L99)

路由实施共同的访问决定

<details>
<summary>查看原文（11行）</summary>

```text
  return false
}

function guard(ctx: Context, req: IncomingMessage, res: ServerResponse): boolean {
  if (isPetAllowed(ctx, req)) return true
  writeJson(res, 403, { ok: false, error: 'forbidden: loopback-only' })
  return false
}

function getRoute(ctx: Context, path: string, run: (req: IncomingMessage) => Promise<unknown>): WebRoute {
  return {
```

</details>

**依据 6 · 源码核查**：[src/client/renderers/PetRendererSwitch.tsx:23-59](https://github.com/zhu1090093659/dsh-pet/blob/bd14dbedc7ea08549d22ec916c24e6c60b85cef4/src/client/renderers/PetRendererSwitch.tsx#L23-L59)

按素材类型和可用渲染器选择

<details>
<summary>查看原文（37行）</summary>

```text
  const renderer = props.definition.renderer ?? 'sprite2d'
  const dragRef = useRef<{ id: string; stream: ReturnType<typeof createDragStream> } | null>(null)
  if (dragRef.current === null || dragRef.current.id !== props.definition.id) {
    dragRef.current = { id: props.definition.id, stream: createDragStream() }
  }
  const drag = props.drag ?? dragRef.current.stream
  if (renderer === 'sprite2d') return <>{props.children}</>
  if (renderer === 'frames2d' && defaultPetRendererRegistry.has('frames2d') && isValidElement<PetSpriteProps>(props.children)) {
    const visual = (
      <Frames2dVisualMount
        definition={props.definition}
        phase={props.phase}
        onPet={props.onPet}
        drag={drag}
        {...(props.bus === undefined ? {} : { bus: props.bus })}
        t={props.t}
      />
    )
    return cloneElement(props.children, { visual, onDraggingChange: (dragging: boolean) => drag.push(dragging) })
  }
  if (renderer === 'live2d' && defaultPetRendererRegistry.has('live2d') && isValidElement<PetSpriteProps>(props.children)) {
    const visual = (
      <Live2dVisualMount
        definition={props.definition}
        phase={props.phase}
        onPet={props.onPet}
        t={props.t}
      />
    )
    return cloneElement(props.children, { visual })
  }
  return (
    <span data-dsh-pet-renderer-fallback={renderer}>
      {props.t('pet.renderer.unavailable', { renderer })}
    </span>
  )
}
```

</details>

#### 缺口

- 未独立验收目标宿主上的配对、媒体兼容和帧性能。
  **影响**：不能把依赖升级当成会话安全或运行变快。
  **进一步探讨**：固定一个素材，比较隔离 Web profile 的可见性、访问决定、停用和渲染。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 是否能减少等待期间错过重要状态？

**研究主题**：采用判断、新假设与验证

#### 完整回答

可在私有测试 Web profile 试用。用同样两条短任务观察原会话列表和浮层，各记活动能否定位、打开目标所需时间及错过次数，同时加入切后台期间完成的一次任务。假设是浮层显示的当前活动与可点击会话能减少寻找成本，但若缺刷新条件或受快照上限，容易遗漏短状态。比较应保持原生视图可用，在漏看不减少或注意力干扰更高时关闭浮层。真实采用还要按网络记录独立检查心跳和 Web 路由，不用「停止显示」冒充完成退出。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:332-362](https://github.com/zhu1090093659/dsh-pet/blob/bd14dbedc7ea08549d22ec916c24e6c60b85cef4/src/client/index.ts#L332-L362)

显示条件和可定位目标连接

<details>
<summary>查看原文（31行）</summary>

```text
          if (timer === undefined && document.visibilityState === 'visible') {
            timer = window.setInterval(pollNow, POLL_MS)
          }
        }
        const onVisibility = (): void => {
          if (document.visibilityState === 'visible') {
            pollNow()
            start()
          } else {
            stop()
          }
        }
        start()
        document.addEventListener('visibilitychange', onVisibility)
        return () => {
          stop()
          document.removeEventListener('visibilitychange', onVisibility)
        }
      }, 'pet: poll')

      const disposeSessionWatch = ctx.effect(() => {
        const unsubscribe = sessions.list.subscribe(() => {
          if (document.visibilityState === 'visible') pollNow()
        })
        return unsubscribe
      }, 'pet: current-session watch')

      const openSession = (sessionId: string): void => {
        const list = sessions.list.getSnapshot()
        if ((list.byId as any)[sessionId] === undefined) return
        ctx.uiWorkspace.openSession(sessionId as never)
```

</details>

**依据 2 · 源码核查**：[src/service.ts:691-716](https://github.com/zhu1090093659/dsh-pet/blob/bd14dbedc7ea08549d22ec916c24e6c60b85cef4/src/service.ts#L691-L716)

有界会话状态样本

<details>
<summary>查看原文（26行）</summary>

```text
  private view(currentSessionId?: string): PetStateView {
    const snapshot = this.machine.render()
    const entry = this.activeEntry()
    const sessions: PetSessionView[] = []
    for (const [session, activity] of [...this.sessionActivity.entries()].reverse()) {
      if (sessions.length >= MAX_SESSION_BUBBLES) break
      if (session.header?.origin === 'subagent') continue
      const perSession = activity.machine.render()
      if (perSession.bubble === undefined) continue
      const whisper = activity.whisper
      const freshWhisper = whisper !== undefined && Date.now() - whisper.at < WHISPER_TTL_MS
        ? whisper.text
        : undefined
      sessions.push({
        sessionId: String(session.id),
        animation: perSession.animation,
        bubble: perSession.bubble,
        phase: perSession.phase,
        ...(freshWhisper === undefined ? {} : { whisper: freshWhisper }),
      })
    }
    if (currentSessionId !== undefined) {
      const index = sessions.findIndex(session => session.sessionId === currentSessionId)
      if (index > 0) sessions.unshift(sessions.splice(index, 1)[0]!)
    }
    const decoration = this.activeDecoration()
```

</details>

**依据 3 · 源码核查**：[src/client/index.ts:463-483](https://github.com/zhu1090093659/dsh-pet/blob/bd14dbedc7ea08549d22ec916c24e6c60b85cef4/src/client/index.ts#L463-L483)

可操作的界面退出

<details>
<summary>查看原文（21行）</summary>

```text
      let uiGone = false
      disposeUi = () => {
        if (uiGone) return
        uiGone = true
        clearUiTeardown?.()
        clearUiTeardown = undefined
        unsubscribeLocale()
        petRoot.unmount()
        container.remove()
        disposePoll()
        disposeSessionWatch()
        disposeUi = undefined
      }
      clearUiTeardown = registerPetUiTeardown(() => {
        uiDead = true
        disposeUi?.()
      })
    } else if (!uiDead && !enabled() && disposeUi !== undefined) {
      disposeUi()
      disposeUi = undefined
    }
```

</details>

#### 缺口

- 没有同一目标用户的等待任务及相对原列表的实测。
  **影响**：目前只能支持有界观察，不能估算注意力收益。
  **进一步探讨**：记录两种流程的正确目标、检测遗漏、唤起时间和停用后网络轨迹。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
