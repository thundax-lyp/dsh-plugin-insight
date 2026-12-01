# DSH Claude Style

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[c2aea7a](https://github.com/Nwflower/dsh-claude-style/tree/c2aea7ac428c735593287fbadf12a7808449feca)

<!-- BEGIN META -->
[![GitHub ★ 751](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=751&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Nwflower/dsh-claude-style) [![npm 30d 56,323](https://img.shields.io/static/v1?label=npm+30d&message=56%2C323&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-claude-style) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-claude-style)
<!-- END META -->

> **功能**：为 DSH Web 提供主题、会话折叠、用量展示及部分交互调整。

> **亮点**：[Q01](#research-q01) 提供按偏好折叠视图，[Q02](#research-q02) 将分支继承计量和真实子事件区分。

> **主要限制**：[Q03](#research-q03) 权限和归档会触发真实状态，不能按纯视觉主题验收。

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
  - [Q01 · 长会话查看者能怎样查最终回答和必要过程？](#detail-section-11)
  - [Q02 · 长会话性能和分支计量各改了哪一层？](#detail-section-12)
  - [Q03 · 更改权限或删除归档会话为什么要与外观试用分开？](#detail-section-13)
  - [Q04 · 试用能否只检验阅读，不承担管理行为？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要迅速定位长 DSH 会话最终回答并能回看过程。

原生 Web 已能浏览和展开会话。组件提供交互优化，需要核原生基线。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 主题与折叠 | 查长会话 | 同类插件可能共存限制 |
| 用量展示 | 核对会话计量 | 不作账单 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Host 与 Web | 必需 | 挂载读面和部分管理 | 退回原生 |
| 独立样本 | 试用需用 | 避免影响业务会话 | 不做写入 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户选择可丢弃长对话 | 知道目标回答 |
| 核对 | 查定位和样式 | 与原生比较 |
| 退出 | 关子功能或退原生 | 确认状态 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 未测 | 核宿主与插件 | 未执行 |
| 持续 | 浏览器资源未知 | 回看有意义的过程 | 节时未测 |
| 恢复 | 未测 | 恢复原生状态 | 核真实写入 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 读长会话 | 折叠与样式 | 节时和准确 |
| 分支用量 | 继承事件处理 | 全部日志兼容 |

> **思考**：[Q03](#research-q03) 权限和归档会触发真实状态，不能按纯视觉主题验收。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 提供按偏好折叠视图，[Q02](#research-q02) 将分支继承计量和真实子事件区分。

区分布局、CSS 和计量，失败时从宿主本身回查。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 权限和归档会触发真实状态，不能按纯视觉主题验收。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 在隔离长会话只读查看，避免真实权限切换或删除。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持界面、分支计量与删除路径，未验证实际性能和宿主授权。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、packages/client/src/entry.ts、packages/client/src/features/chat-fold/chat-fold.ts、packages/client/src/features/permissions/permissions.ts、packages/client/src/features/row-skip/row-skip.ts、packages/client/src/features/sodium/sodium.ts、packages/host/src/index.ts、packages/host/src/routes.ts、packages/host/src/usage-fold.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：抽读浏览器折叠、性能、用量及部分管理操作，未覆盖全部表面与共存插件。
- 下一步：用已知长会话对照性能和可见内容。未运行。

**分析版本**

- **仓库**：[Nwflower/dsh-claude-style](https://github.com/Nwflower/dsh-claude-style)
- **版本号**：0.22.6（[固定提交 c2aea7a](https://github.com/Nwflower/dsh-claude-style/tree/c2aea7ac428c735593287fbadf12a7808449feca)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 将阅读优化分开测量，检验是否减少误归因。

用已知长会话对照性能和可见内容。未运行。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 51 | 6943 | — | — | 169171 |
| .mjs | source | 124 | 23351 | 17833 | 4602 | — |
| .ts | source | 519 | 75246 | 51733 | 18400 | — |
| .js | source | 58 | 8938 | 6839 | 2021 | — |
| .mjs | test | 102 | 10751 | 8341 | 1746 | — |
| .mjs | example | 18 | 932 | 707 | 179 | — |
| .ts | example | 18 | 691 | 520 | 110 | — |
| .ts | test | 142 | 15192 | 11924 | 1902 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Nwflower/dsh-claude-style/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查 DSH 长会话界面改变、分支用量与写入边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 长会话查看者能怎样查最终回答和必要过程？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

读长对话的人希望先定位最终答复，也能展开诊断。根补丁启用宿主及浏览器客户端，宿主为设置、私有路由和用量数据使用独立装载；浏览器按当前页面、偏好与共存插件管理子功能。布局功能并非一直强占，折叠安装等待首个真实偏好，再提供消息、过程和原因 chevron 的处理。相对原生浏览，提供聚焦入口和优先阅读顺序，是否减轻滚动须通过实测。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-4](https://github.com/Nwflower/dsh-claude-style/blob/c2aea7ac428c735593287fbadf12a7808449feca/cordis.patch.yml#L1-L4)

挂载。

```text
# Claude Code Desktop theme bundle patch: inserts its dsh.client row into the web roster.
- insert:
    - id: ui-skin-claude-style
      name: 'dsh-claude-style'
```

**依据 2 · 源码核查**：[packages/host/src/index.ts:31-46](https://github.com/Nwflower/dsh-claude-style/blob/c2aea7ac428c735593287fbadf12a7808449feca/packages/host/src/index.ts#L31-L46)

Host 装载设置和路由。

<details>
<summary>查看原文（16行）</summary>

```text
export function apply(ctx: DshContext, config?: Record<string, unknown>) {
  // Share one usage aggregator between HTTP routes and widget-board capabilities
  // so both surfaces reuse the same folded cache and never double-scan logs.
  const usage = createUsage(ctx)
  ctx.effect?.(() => () => { usage.dispose() })

  // The property read inside registerRoutes (`scope.webServer`) is gated by the
  // fiber's inject declaration, and the host half re-applies while the web
  // server is already running (a hot relink after a client-bundle rebuild), so
  // the scope comes from inject; a host without it still activates the skin.
  if (typeof ctx.inject === 'function') ctx.inject(['webServer'], (scope: DshScope) => { registerRoutes(ctx, scope, config, usage) })
  else registerRoutes(ctx, ctx as DshScope, config, usage)

  registerSettings(ctx)
  registerWidgetUsage(ctx, usage)
}
```

</details>

**依据 3 · 源码核查**：[packages/client/src/entry.ts:133-150](https://github.com/Nwflower/dsh-claude-style/blob/c2aea7ac428c735593287fbadf12a7808449feca/packages/client/src/entry.ts#L133-L150)

浏览器 feature 所有权和释放。

<details>
<summary>查看原文（18行）</summary>

```text
   * live, the feature was not retired after failing, a bisecting run did not
   * switch it off, the page's owner keeps it (`keep`; null while this theme
   * has the page, D74), and, for a live one, its switch and the plugins it
   * yields to still want it. Whether it is installed already is the caller's
   * own bookkeeping, since a teardown needs the entry it removes.
   */
  function shouldStand(feature: Feature, keep: string[] | null) {
    if (disposed || failed.has(feature.id) || switchedOffHere(feature.id)) return false
    if (keep !== null && !keep.includes(feature.id)) return false
    return !isLive(feature) || isWanted(feature)
  }

  /**
   * Give the page back, keeping the features `keep` names: run every other
   * feature's teardown and take this package's body attributes and stylesheet
   * away. A yield keeps the owner's KEPT_FOR features and the preference
   * binding: another plugin taking the screen uninstalls nothing of the
   * reader's (D74).
```

</details>

**依据 4 · 源码核查**：[packages/client/src/features/chat-fold/chat-fold.ts:20-46](https://github.com/Nwflower/dsh-claude-style/blob/c2aea7ac428c735593287fbadf12a7808449feca/packages/client/src/features/chat-fold/chat-fold.ts#L20-L46)

折叠和配置的调用。

<details>
<summary>查看原文（27行）</summary>

```text
/* One preference controls every fold behaviour. Install only while dsh-chat-ux is absent (D76);
   ui.chatFold lets the follow guard exclude an active glide and disappears on teardown. */
export function install(_ctx: HostContext, ui: FeatureUi<typeof manifest>) {
  document.body.setAttribute(CHAT_FOLD_ATTR, '')
  const stream = createReasoningStream()
  let stopReasoning: (() => void) | null = null
  const startReasoning = () => {
    // An automatic press needs the saved choice: the defaults holding until the
    // first form snapshot must not open a row whose stored choice is collapsed.
    if (stopReasoning !== null || !prefsFromForm()) return
    stopReasoning = createReasoningFold(rows => {
      for (const row of rows) stream.queueRow(row)
    })
  }
  startReasoning()
  const stopPrefs = subscribePrefs(startReasoning)
  const stopProcess = createProcessFold()
  const summary = createProcessSummary()
  const messageFold = createMessageFold(() => ui.schedule?.())
  const stopGlide = installChatFoldGlide()
  ui.chatFold = {
    isBusy: isChatFoldBusy,
    measure: () => messageFold.measure(),
    sync: () => messageFold.sync(),
    // Assistant text cannot change a user bubble; structural and size changes
    // request their own full pass from message-fold's registries.
    skipOnContentOnly: true,
```

</details>

#### 缺口

- 没有真实浏览器任务。
  **影响**：界面必须按宿主和共存插件实际核对。
  **进一步探讨**：打开隔离长会话，找同一最终答复并展开关键过程。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 长会话性能和分支计量各改了哪一层？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

行高缓存命中时复用已测尺寸，排版变化时去掉标记；Sodium 另根据持久偏好启动 CSS 处理，监听样式变化并在退出时清理。两者分别控制排版和样式，不代表同一优化或页面一定加速。新版 Host 用量折叠识别分支日志里的继承结束标志，清掉已统计的继承父前缀，然后只累计后续事件，避免父日志与分支一起计算；缺少该标志的宿主日志行为需另核。该计数主要用于读数，不能据此估账单或用量节约。

#### 证据与依据

**依据 1 · 源码核查**：[packages/client/src/features/row-skip/row-skip.ts:75-105](https://github.com/Nwflower/dsh-claude-style/blob/c2aea7ac428c735593287fbadf12a7808449feca/packages/client/src/features/row-skip/row-skip.ts#L75-L105)

标记和行高缓存。

<details>
<summary>查看原文（31行）</summary>

```text
  /** Take the mark and the kept height off a row whose layout is about to change. */
  const unmark = (row: Element) => {
    row.removeAttribute(LAID_OUT_ATTR)
    row.removeAttribute(ROW_HEIGHT_ATTR)
    if (row instanceof HTMLElement) row.style.removeProperty('contain-intrinsic-size')
  }

  /**
   * Mark a row the cache already holds the height of, before its first layout.
   * @returns whether the row was marked.
   */
  const applyCached = (row: HTMLElement) => {
    if (row.hasAttribute(LAID_OUT_ATTR)) return false
    const key = rowHeightKey(row)
    if (key === null) return false
    const height = heights.get(key)
    if (height === undefined) return false
    row.style.setProperty('contain-intrinsic-size', `auto ${height}px`)
    row.setAttribute(ROW_HEIGHT_ATTR, '')
    row.setAttribute(LAID_OUT_ATTR, '')
    return true
  }

  /**
   * Mark the rows waiting now, two frames on: the first frame's layout is the one
   * that lays them out unmarked, and the mark lands before the second frame's.
   * A row arriving in between waits for the next round.
   */
  const schedule = () => {
    if (cancelFrame !== null || waiting.size === 0) return
    cancelFrame = requestFrame({
```

</details>

**依据 2 · 源码核查**：[packages/client/src/features/sodium/sodium.ts:17-49](https://github.com/Nwflower/dsh-claude-style/blob/c2aea7ac428c735593287fbadf12a7808449feca/packages/client/src/features/sodium/sodium.ts#L17-L49)

偏好及退出。

<details>
<summary>查看原文（33行）</summary>

```text
export function install() {
  const engine = createSodiumEngine()
  let disposed = false
  /** A probe's write is on its way: the next look waits for the form to answer. */
  let probing = false

  function probe() {
    if (probing || !prefsFromForm() || readPrefs().sodium !== SODIUM_UNDECIDED) return
    probing = true
    const count = engine.survey()
    const write = disposed || count === 0 || readPrefs().sodium !== SODIUM_UNDECIDED ? Promise.resolve(null) : savePrefs({ sodium: SODIUM_ON })
    void write.finally(() => { probing = false })
  }

  function follow() {
    if (readPrefs().sodium === SODIUM_ON) engine.start()
    else engine.stop()
    probe()
  }

  const stopPrefs = subscribePrefs(follow)
  const stopHead = subscribeMutations(document.head, { childList: true, subtree: true }, () => {
    engine.refresh()
    probe()
  })
  follow()

  return () => {
    disposed = true
    stopPrefs()
    stopHead()
    engine.stop()
  }
```

</details>

**依据 3 · 源码核查**：[packages/host/src/usage-fold.ts:206-237](https://github.com/Nwflower/dsh-claude-style/blob/c2aea7ac428c735593287fbadf12a7808449feca/packages/host/src/usage-fold.ts#L206-L237)

分支继承标志与继续累计。

<details>
<summary>查看原文（32行）</summary>

```text
  for (const event of events) {
    if (typeof event?.seq === 'number' && Number.isFinite(event.seq)) {
      if (cursor.nextSeq !== null) {
        if (event.seq < cursor.nextSeq) continue
        cursor.nextSeq = event.seq + 1
      }
    } else {
      cursor.nextSeq = null
    }
    const type = event?.type
    // A fork log starts with the parent's copied events and marks their end
    // with `session/end-seed { inherited: true }`; the parent's own log already
    // accounts for that prefix. Dropping what was folded before the marker keeps
    // one settlement on one day, while later child-owned events still count.
    if (type === 'session/end-seed' && event.data?.inherited === true) {
      days.clear()
      hours.fill(0)
      cursor.last = null
      continue
    }
    if (type === 'llm/retry-started') {
      const data = event.data
      if (cursor.last !== null && cursor.last.turn === data?.turn && cursor.last.step === data?.step) cursor.last = null
      continue
    }
    if (type !== 'assistant/message' && type !== 'assistant/attempt') continue
    const usage = usageOf(event)
    if (usage === undefined) continue
    if (typeof event.time !== 'number') continue
    const day = dayKey(event.time)
    if (day === null) continue
    const hour = new Date(event.time).getHours()
```

</details>

#### 缺口

- 无真实长会话录屏、性能或全部日志版本覆盖。
  **影响**：不能将用量修正当运行提速。
  **进一步探讨**：分别比较同会话滚动响应和父分支日志中的已知计量项。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 更改权限或删除归档会话为什么要与外观试用分开？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用、效果与总成本

#### 完整回答

权限界面实际发宿主命令，再检查成功与匹配命令；同值不会主动写入，失败状态可留在显示。归档删除另走服务端检查，解析会话、确认当前不是活跃会话并验证真实路径归属，执行移除后再更新归档状态。这不是可逆皮肤修改，路由介于真实账户和磁盘状态。先只读测试，权限、删除和失误恢复只能用可丢弃会话单独验收。

#### 证据与依据

**依据 1 · 源码核查**：[packages/client/src/features/permissions/permissions.ts:123-147](https://github.com/Nwflower/dsh-claude-style/blob/c2aea7ac428c735593287fbadf12a7808449feca/packages/client/src/features/permissions/permissions.ts#L123-L147)

宿主命令、active 值和失败。

<details>
<summary>查看原文（25行）</summary>

```text
    const settled = session.command(`/permission ${preset}`)
    if (settled === undefined || settled === null) return
    settled.then((result) => {
      if (result === null || typeof result !== 'object' || result.ok !== true) {
        submitError = new Error(`permission: the /permission ${preset} command was refused`)
      } else if (result.value === null || typeof result.value !== 'object' || result.value.matched !== true) {
        submitError = new Error('permission: the host offers no /permission command')
      } else {
        submitError = null
      }
      ui.schedule!()
    }, () => {
      submitError = new Error(`permission: the /permission ${preset} command failed`)
      ui.schedule!()
    })
  }

  /**
   * Request the switch for every row, gated presets included. A same-value
   * pick writes nothing.
   */
  function pick(preset: string | null, session: HostSession | null) {
    if (session === null || preset === null) return
    if (preset === currentPreset(session)) return
    submitPreset(preset, session)
```

</details>

**依据 2 · 源码核查**：[packages/host/src/routes.ts:155-169](https://github.com/Nwflower/dsh-claude-style/blob/c2aea7ac428c735593287fbadf12a7808449feca/packages/host/src/routes.ts#L155-L169)

请求和活跃会话检查。

<details>
<summary>查看原文（15行）</summary>

```text
async function deleteSession(ctx: DshContext, req: DshRequest, res: DshResponse, peer?: DshPeerScope) {
  if (fenceRefused(ctx, req, res, peer)) return
  const body = await readJsonBody(req, res, DELETE_BODY_MAX)
  if (!body.ok) return
  const request = body.value !== null && typeof body.value === 'object' ? body.value as { sessionId?: unknown } : null
  const sessionId = typeof request?.sessionId === 'string' ? request.sessionId : ''
  if (!SESSION_ID_RE.test(sessionId)) {
    sendJson(res, 400, { ok: false, error: 'invalid session id' })
    return
  }
  // The id is looked up under the name the storage holds it under, never under
  // its own spelling: `:` and `@` in a plugin-generated id are escaped there.
  const storedName = sessionDirectoryName(sessionId)
  if (sessionIsLive(ctx, sessionId)) {
    sendJson(res, 409, { ok: false, error: 'session is open' })
```

</details>

**依据 3 · 源码核查**：[packages/host/src/routes.ts:184-207](https://github.com/Nwflower/dsh-claude-style/blob/c2aea7ac428c735593287fbadf12a7808449feca/packages/host/src/routes.ts#L184-L207)

删除与归档状态的顺序。

<details>
<summary>查看原文（24行）</summary>

```text
  if (dir === null) {
    await unarchiveSession(ctx, sessionId)
    sendJson(res, 200, { ok: true, ghost: true })
    return
  }
  // The comparison has to be between resolved paths: an entry inside the root
  // that is itself a symlink carries a recursive removal out of it, and
  // `resolve` only normalizes the spelling (D75).
  const realRoot = realpathSync(root)
  if (!realpathSync(dir).startsWith(realRoot + sep)) {
    sendJson(res, 403, { ok: false, error: 'session directory outside the sessions root' })
    return
  }
  // A session opened while the scan above ran is live by now, and the first
  // check could not see it: asking again leaves only the gap between this check
  // and the removal.
  if (sessionIsLive(ctx, sessionId)) {
    sendJson(res, 409, { ok: false, error: 'session is open' })
    return
  }
  // A storage fault propagates to the route's 500 answer, carrying the OS error.
  rmSync(dir, { recursive: true, force: true })
  await unarchiveSession(ctx, sessionId)
  sendJson(res, 200, { ok: true, ghost: false })
```

</details>

#### 缺口

- 未在宿主测试状态变更和中断。
  **影响**：外观验证不能支撑真实写入权限。
  **进一步探讨**：隔离会话分别查看不修改时、权限拒绝和取消操作是否保持状态。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 试用能否只检验阅读，不承担管理行为？

**研究主题**：采用判断、新假设与验证、效果与总成本、依赖、兼容与流程

#### 完整回答

可用本机隔离 profile 和一份可丢弃长会话，对比原生与主题找指定回答的成功率、人工总时和加载体验，不在试用中触发真实权限或删除。首次要配宿主版本、主题和共存插件，持续要核更新驱动的兼容；异常退回原生界面并检查界面随卸载释放。可证伪假设是把长会话折叠、尺寸缓存及作者主题的其他功能分开验收，能减少错误归因，若孤立变更没有改善则保持原生。

#### 证据与依据

**依据 1 · 源码核查**：[packages/client/src/entry.ts:133-150](https://github.com/Nwflower/dsh-claude-style/blob/c2aea7ac428c735593287fbadf12a7808449feca/packages/client/src/entry.ts#L133-L150)

子功能独立进入或退出。

<details>
<summary>查看原文（18行）</summary>

```text
   * live, the feature was not retired after failing, a bisecting run did not
   * switch it off, the page's owner keeps it (`keep`; null while this theme
   * has the page, D74), and, for a live one, its switch and the plugins it
   * yields to still want it. Whether it is installed already is the caller's
   * own bookkeeping, since a teardown needs the entry it removes.
   */
  function shouldStand(feature: Feature, keep: string[] | null) {
    if (disposed || failed.has(feature.id) || switchedOffHere(feature.id)) return false
    if (keep !== null && !keep.includes(feature.id)) return false
    return !isLive(feature) || isWanted(feature)
  }

  /**
   * Give the page back, keeping the features `keep` names: run every other
   * feature's teardown and take this package's body attributes and stylesheet
   * away. A yield keeps the owner's KEPT_FOR features and the preference
   * binding: another plugin taking the screen uninstalls nothing of the
   * reader's (D74).
```

</details>

**依据 2 · 源码核查**：[packages/client/src/features/row-skip/row-skip.ts:75-105](https://github.com/Nwflower/dsh-claude-style/blob/c2aea7ac428c735593287fbadf12a7808449feca/packages/client/src/features/row-skip/row-skip.ts#L75-L105)

可单独测量的行高缓存。

<details>
<summary>查看原文（31行）</summary>

```text
  /** Take the mark and the kept height off a row whose layout is about to change. */
  const unmark = (row: Element) => {
    row.removeAttribute(LAID_OUT_ATTR)
    row.removeAttribute(ROW_HEIGHT_ATTR)
    if (row instanceof HTMLElement) row.style.removeProperty('contain-intrinsic-size')
  }

  /**
   * Mark a row the cache already holds the height of, before its first layout.
   * @returns whether the row was marked.
   */
  const applyCached = (row: HTMLElement) => {
    if (row.hasAttribute(LAID_OUT_ATTR)) return false
    const key = rowHeightKey(row)
    if (key === null) return false
    const height = heights.get(key)
    if (height === undefined) return false
    row.style.setProperty('contain-intrinsic-size', `auto ${height}px`)
    row.setAttribute(ROW_HEIGHT_ATTR, '')
    row.setAttribute(LAID_OUT_ATTR, '')
    return true
  }

  /**
   * Mark the rows waiting now, two frames on: the first frame's layout is the one
   * that lays them out unmarked, and the mark lands before the second frame's.
   * A row arriving in between waits for the next round.
   */
  const schedule = () => {
    if (cancelFrame !== null || waiting.size === 0) return
    cancelFrame = requestFrame({
```

</details>

#### 缺口

- 没有同任务性能、兼容和可撤销实测。
  **影响**：仅建议隔离、只读的试用。
  **进一步探讨**：对同长会话记录定位准确和耗时，关闭开关核对恢复。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
