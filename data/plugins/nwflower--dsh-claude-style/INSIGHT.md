# DSH Claude Style

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[beba9bc](https://github.com/Nwflower/dsh-claude-style/tree/beba9bc10edadd0ae4ad0b91f6f3f743d7c76f1d)

<!-- BEGIN META -->
[![GitHub ★ 795](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=795&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Nwflower/dsh-claude-style) [![npm 30d 51,962](https://img.shields.io/static/v1?label=npm+30d&message=51%2C962&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-claude-style) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-claude-style)
<!-- END META -->

> **功能**：为 DeepSeek Harness Web 提供对话主题、长会话折叠、会话控件与用量显示。

> **亮点**：把长会话按需折叠并保持实际会话，用宿主调用 ID 与继承标记分别降低视图重挂和分支计量的重复。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：界面折叠不代表变更会话，估算不等于账单，而归档等管理操作会改变宿主状态。远端文件标记不可恢复时不可依赖本机回退。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 长会话阅读时这一皮肤改变了什么？](#detail-section-11)
  - [Q02 · 为什么切换视图与分支会出现不同的计量问题？](#detail-section-12)
  - [Q03 · 主题包装的控件何时会触及宿主真实状态？](#detail-section-13)
  - [Q04 · 怎样在只读条件下判断这个主题值得保留？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要回看长 DSH 会话的开发者，可以从折叠视图先找最终答复，再展开相关过程。[Q01](#research-q01)

原生界面可凭滚动和搜索核对同一会话；皮肤带来按偏好折叠和面板阅读流程。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 长会话阅读 | 收合过程或回看调用 | 依用户偏好与宿主组件 |
| 会话用量展示 | 显示稳定结算与流式估算 | 不能替供应商账单 |
| 宿主管理包装 | 从皮肤菜单调用宿主管理 | 操作涉及真实状态，远端不能假定可恢复 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 匹配 DSH Web | 是 | 装配皮肤与宿主路由 | 返回原生 |
| 独立安全会话样例 | 试读所需 | 隔离真实记录 | 不操作真实归档 |
| 宿主管理能力 | 状态动作才需 | 承载实际操作 | 仅保留读面 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 使用已复制长会话 | 保持权限与数据不动 |
| 比较 | 定位答复并展开过程 | 判断内容和归属准确 |
| 退出 | 切回原生界面 | 状态与原工作区一致 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 环境资源未知 | 核对版本和其它插件 | 未运行 |
| 持续 | 渲染与日志读取成本未知 | 核对实际过程与估算 | 节时未测 |
| 失败恢复 | 重建视图开销未知 | 恢复原生与核对状态 | 远端不可依赖本机还原 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 长会话 | 折叠和过程摘要 | 实测定位时间 |
| 计量 | 两层去重与重置 | 供应商账单及旧日志兼容 |
| 回退 | 远端标记不可恢复 | 真实环境恢复结果 |

> **思考**：界面折叠不代表变更会话，估算不等于账单，而归档等管理操作会改变宿主状态。远端文件标记不可恢复时不可依赖本机回退。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把长会话按需折叠并保持实际会话，用宿主调用 ID 与继承标记分别降低视图重挂和分支计量的重复。[Q01](#research-q01) [Q02](#research-q02)

用宿主身份而非 DOM 节点识别调用，日志从继承结束重置；Host 与页面作用域和生命周期分开核对。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

界面折叠不代表变更会话，估算不等于账单，而归档等管理操作会改变宿主状态。远端文件标记不可恢复时不可依赖本机回退。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

在安全长会话副本只读比较一次最终答定位与回看。不要据估算核账或在试读执行真实归档、权限和文件回退。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持界面分层和两条计量纠偏路径，兼容性、阅读效率及恢复状态未实测。

- 已检查：作者 README、包清单、源码路径 packages/client/src/features/chat-fold/chat-fold.ts、packages/client/src/features/chat-wait/chat-wait.ts、packages/host/src/index.ts、docs/CHANGELOG.md、packages/client/src/features/context-stats/stream-estimate.ts、packages/host/src/usage-fold.ts、package.json、packages/client/src/features/workspace/workspace-view.ts、packages/host/src/session-rewind.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：抽读浏览器折叠与状态行、浏览器估算和宿主日志、归档与远程回退。未运行固定版本或操作真实文件、权限或归档。
- 下一步：用具短答、长过程、分支和不同环境标签的合成会话比较读面、估算与不可恢复提示。[Q04](#research-q04)

**分析版本**

- **仓库**：[Nwflower/dsh-claude-style](https://github.com/Nwflower/dsh-claude-style)
- **版本号**：0.22.8（[固定提交 beba9bc](https://github.com/Nwflower/dsh-claude-style/tree/beba9bc10edadd0ae4ad0b91f6f3f743d7c76f1d)）
- **版本日期**：2026-12-06（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可比较同一长会话中最终答复定位、误读和实际计量三项，验证阅读优化能否保持过程判断。尚未验证。[Q04](#research-q04)

用具短答、长过程、分支和不同环境标签的合成会话比较读面、估算与不可恢复提示。[Q04](#research-q04)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 51 | 7007 | — | — | 170754 |
| .mjs | source | 126 | 23733 | 18210 | 4593 | — |
| .ts | source | 525 | 75395 | 52209 | 18032 | — |
| .js | source | 58 | 8937 | 6856 | 2003 | — |
| .mjs | test | 105 | 11003 | 8557 | 1761 | — |
| .mjs | example | 19 | 972 | 747 | 175 | — |
| .ts | example | 18 | 687 | 520 | 106 | — |
| .ts | test | 144 | 15478 | 12215 | 1856 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Nwflower/dsh-claude-style/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 234](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=234&color=737b86&logo=github)](https://github.com/Nwflower/dsh-claude-style/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 245](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=245&color=737b86&logo=github)](https://github.com/Nwflower/dsh-claude-style/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：长 DSH 会话的阅读、估算和宿主状态分别怎样核对，才能判断界面改变是否有帮助？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 长会话阅读时这一皮肤改变了什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

已有 DSH Web 的开发者可在一段包含长工具过程和最终答复的会话中先找最终结论，再展开关联过程。原始 DSH 亦可滚动和搜索；插件将按偏好的折叠、过程摘要和布局放在原有会话表面。折叠需要先取得表单偏好再自动处理，避免设置未加载时误展开；输入和滚动的布局状态与宿主联动，需要宿主状态提供真实值。新版状态行使用实时输入区高度在测量后下一步写入，减少根据陈旧高度布局的可能。页面更可读的实际收益仍需固定长会话对照，视觉折叠只是展示选择，不应解释为删除部分会话内容。

#### 证据与依据

**依据 1 · 源码核查**：[packages/client/src/features/chat-fold/chat-fold.ts:22-50](https://github.com/Nwflower/dsh-claude-style/blob/beba9bc10edadd0ae4ad0b91f6f3f743d7c76f1d/packages/client/src/features/chat-fold/chat-fold.ts#L22-L50)

处理偏好、长消息、过程和摘要。

<details>
<summary>查看原文（29行）</summary>

```text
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
    onCopyChange: () => {
      summary.rewrite()
      stream.sync()
      messageFold.onCopyChange()
```

</details>

**依据 2 · 源码核查**：[packages/client/src/features/chat-wait/chat-wait.ts:309-333](https://github.com/Nwflower/dsh-claude-style/blob/beba9bc10edadd0ae4ad0b91f6f3f743d7c76f1d/packages/client/src/features/chat-wait/chat-wait.ts#L309-L333)

从读取输入区高度到状态行位置写入。

<details>
<summary>查看原文（25行）</summary>

```text
  /** Read the pin's classification and live composer height before any frame task writes its words. */
  function readTails() {
    if (stopped || tailReadings !== null) return
    const readings = new Map<HTMLElement, { tail: boolean, composerHeight: string }>()
    if (hostChatSeat(ctx) !== null) {
      const now = Date.now()
      for (const row of runningRows.all()) {
        readings.set(row, { tail: tailOf(row, shapeOf(row), now), composerHeight: composerHeight.read(row) })
      }
    }
    tailReadings = readings
  }

  /** The first writer consumes the readings; later writers have none to reuse. */
  function writeTails() {
    const readings = tailReadings
    tailReadings = null
    if (stopped || readings === null) return
    for (const [row, reading] of readings) {
      if (!row.isConnected || !row.matches(CHAT_RUNNING_SELECTOR)) continue
      row.toggleAttribute(TAIL_ATTR, reading.tail)
      if (reading.tail) composerHeight.write(row, reading.composerHeight)
      else composerHeight.release(row)
    }
  }
```

</details>

**依据 3 · 源码核查**：[packages/host/src/index.ts:31-45](https://github.com/Nwflower/dsh-claude-style/blob/beba9bc10edadd0ae4ad0b91f6f3f743d7c76f1d/packages/host/src/index.ts#L31-L45)

宿主提供路由和用量，客户端视觉层仍有独立执行。

<details>
<summary>查看原文（15行）</summary>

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
```

</details>

**依据 4 · 作者声明**：[docs/CHANGELOG.md:9-15](https://github.com/Nwflower/dsh-claude-style/blob/beba9bc10edadd0ae4ad0b91f6f3f743d7c76f1d/docs/CHANGELOG.md#L9-L15)

作者说明当前对宿主运行状态、侧栏等适配。

```text
<h3 id="cn-0.22.8">体验优化</h3>

- 适配宿主 0.2.3-alpha.4 变更，兼容 span 结构的状态加载指示器，透传输入区高度以保持运行状态行贴底位置，在 DeepSeek 账号与官方 API 模型选择器中隐藏非默认 Off 推理等级，跳过不可折叠的程序调用行动画，跟随会话岛胶囊宽度重排桌面标题栏，并在启用远程执行环境时让出静态本机行与标记远程文件改动不可本地回退

<h3 id="en-0.22.8">Improvements</h3>

- Adapted to host 0.2.3-alpha.4 by styling the span-based ongoing StateDot loader, forwarding live composer height to keep the pinned running status row aligned, hiding non-default Off reasoning effort on DeepSeek account and official API providers, skipping fold animation on non-expandable open DisclosureRows, resizing desktop caption placement with the animated Session island pill, yielding the static local-machine row when the host environment row renders, and marking remote-environment file mutations non-restorable in local rewind checkpoints
```

#### 缺口

- 没有在指定宿主比较原生和插件对同一长会话的阅读和定位。
  **影响**：视觉变化不能推定实际节时或可访问性收益。
  **进一步探讨**：以同会话找最终答和回看某次调用作为双重验收。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 为什么切换视图与分支会出现不同的计量问题？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

浏览器流式统计把宿主调用 ID 当稳定身份。同一调用换了 DOM 节点也会被命中原来的集合；切换会话后先重新取已呈现的历史调用作基线，下一批实际新增调用才进入流式估算。宿主日志则在 fork 的继承结束标记处清除前面滚入的日期、小时和最后一次状态，之后子会话自有的结算再计入，以免父日志已经计量的片段重复出现。这两条机制处理不同的重复来源，浏览器数字仍是暂估，不能以它代替服务账单或真实模型收费。现有证据也不能将迁移前缺少继承标记的全部旧日志纳入正确性保证。

#### 证据与依据

**依据 1 · 源码核查**：[packages/client/src/features/context-stats/stream-estimate.ts:99-111](https://github.com/Nwflower/dsh-claude-style/blob/beba9bc10edadd0ae4ad0b91f6f3f743d7c76f1d/packages/client/src/features/context-stats/stream-estimate.ts#L99-L111)

旧调用用宿主 ID 和历史基线识别。

<details>
<summary>查看原文（13行）</summary>

```text
  /** The host's stable identity for a call row: a view switch mounts a new node and keeps this value. */
  function callIdentity(row: Element) {
    return row.getAttribute(CHAT_CALL_ID_ATTRIBUTE) ?? ''
  }

  /**
   * Take the call rows already on the page as history after a session switch.
   * The host mounts the new session's settled calls in one batch, and their
   * output is in `settled`; counting their prices would add that output again.
   * A reading with no row yet leaves nothing to hold, so later rows stay new work.
   */
  function takeHistory() {
    const scroller = findConversationScroller()
```

</details>

**依据 2 · 源码核查**：[packages/client/src/features/context-stats/stream-estimate.ts:253-275](https://github.com/Nwflower/dsh-claude-style/blob/beba9bc10edadd0ae4ad0b91f6f3f743d7c76f1d/packages/client/src/features/context-stats/stream-estimate.ts#L253-L275)

对同一调用计数和流式列归属作判断。

<details>
<summary>查看原文（23行）</summary>

```text
  function readCalls(scroller: Element | null) {
    if (readBatches === batches) return grown
    readBatches = batches
    const streaming = streamingSeen !== null
    const nodes = batchNodes
    batchNodes = []
    for (const node of nodes) if (node.isConnected) noteRows(conversationOf(node), node)
    const rows = batchRows.splice(0)
    for (let index = 0; index < rows.length; index += 2) {
      const row = rows[index] as Element
      const key = callIdentity(row)
      if (!row.isConnected || holds.has(key)) continue
      const price = callTokens(toolOf(row))
      if (streaming) {
        // The step that streams owns the rows its column has just taken in.
        if (conversationOf(row) !== scroller) continue
        grown += price
        holds.add(key)
      } else {
        holds.add(key)
        if (settled !== null) grown += price
      }
    }
```

</details>

**依据 3 · 源码核查**：[packages/client/src/features/context-stats/stream-estimate.ts:344-354](https://github.com/Nwflower/dsh-claude-style/blob/beba9bc10edadd0ae4ad0b91f6f3f743d7c76f1d/packages/client/src/features/context-stats/stream-estimate.ts#L344-L354)

会话换代创建新基线。

<details>
<summary>查看原文（11行）</summary>

```text
    reset() {
      forget()
      rebase = true
    },
    /** Forget the estimate and let the bus go (the teardown). */
    stop() {
      watching?.()
      watching = null
      watchingToken += 1
      forget()
      rebase = false
```

</details>

**依据 4 · 源码核查**：[packages/host/src/usage-fold.ts:216-241](https://github.com/Nwflower/dsh-claude-style/blob/beba9bc10edadd0ae4ad0b91f6f3f743d7c76f1d/packages/host/src/usage-fold.ts#L216-L241)

继承结束标记清零，之后处理助手结算。

<details>
<summary>查看原文（26行）</summary>

```text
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
    const buckets = bucketsFrom(usage)
    const model = modelOf(event)
    const turn = event.data?.turn
    const step = event.data?.step
```

</details>

#### 缺口

- 缺真实会话重挂、继承日志版本和供应商结算对照。
  **影响**：不能将统计栏作为计费核验来源，也未证明所有旧日志都正确。
  **进一步探讨**：让固定父会话与子分支各有独立结算，分别比对重挂的估算和宿主记录。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 主题包装的控件何时会触及宿主真实状态？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

包要求可用 DSH 与 Web 入口。折叠和状态行是界面行为，归档动作却调用实际宿主的工作区服务，入口不可用会失败并提示。版本新增远程执行边界：回退跟踪在前置工具事件记录运行环境，遇到远程文件操作就将当前检查点标为不可恢复并返回，避免试读本机同名路径。不能因皮肤提供一个回退界面，就假定所有文件变化都能撤销。管理会话和权限设置应按它们的宿主动作授权另行验证；普通只读读面不需要启用回退或处置远端任务。作者列举其他 0.22.8 兼容变化，范围内重点核对运行行、分支去重及远程回退，未覆盖各第三方皮肤和所有选择器。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:32-49](https://github.com/Nwflower/dsh-claude-style/blob/beba9bc10edadd0ae4ad0b91f6f3f743d7c76f1d/package.json#L32-L49)

根、Web 入口和宿主版本要求。

<details>
<summary>查看原文（18行）</summary>

```text
  "exports": {
    ".": "./lib/host/index.js",
    "./client": "./lib/client.js",
    "./package.json": "./package.json",
    "./locale/*": "./locale/*"
  },
  "dsh": {
    "engines": {
      "dsh": ">=0.2.2-rc.3"
    },
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [],
      "platform": "web"
    }
  },
```

</details>

**依据 2 · 源码核查**：[packages/client/src/features/workspace/workspace-view.ts:73-89](https://github.com/Nwflower/dsh-claude-style/blob/beba9bc10edadd0ae4ad0b91f6f3f743d7c76f1d/packages/client/src/features/workspace/workspace-view.ts#L73-L89)

恢复归档实际调用宿主服务。

<details>
<summary>查看原文（17行）</summary>

```text
      /** Open through the host's own navigation; an unavailable action fails at the press (D12). */
      open(id) {
        const seat = uiWorkspace as HostUiWorkspaceService | null
        if (seat === null || typeof seat.openSession !== 'function') throw new Error('workspace: host uiWorkspace.openSession is unavailable')
        seat.openSession(id)
      },
      /** Take the conversation back to 进行中 through the host's workspace service; the archive set's own subscription drops the row. */
      unarchive(id) {
        const service = workspaces
        if (service === null || typeof service.unarchiveSession !== 'function') throw new Error('workspace: host unarchiveSession is unavailable')
        service.unarchiveSession(id).then(() => {
          list.sync()
        }).catch((reason: unknown) => {
          console.warn('dsh-claude-style: session unarchive rejected:', reason)
        })
      },
      remove: (id) => actions.removeArchived(id),
```

</details>

**依据 3 · 源码核查**：[packages/host/src/session-rewind.ts:260-284](https://github.com/Nwflower/dsh-claude-style/blob/beba9bc10edadd0ae4ad0b91f6f3f743d7c76f1d/packages/host/src/session-rewind.ts#L260-L284)

记录远程标志，回退捕获标记不可恢复。

<details>
<summary>查看原文（25行）</summary>

```text
    listen('tools/pre-execute', async (exec: { agent?: { session?: HostLiveSession }, environment?: unknown }, next: () => Promise<unknown>) => {
      const recorder = exec.agent?.session === undefined ? undefined : this.recorders.get(exec.agent.session.id)
      if (recorder !== undefined) {
        this.mutations.set(exec as object, { recorder, remote: exec.environment !== undefined })
        await recorder.settled()
      }
      return next()
    })
    const capture = async (target: unknown, actor: object | undefined): Promise<void> => {
      const entry = actor === undefined ? undefined : this.mutations.get(actor)
      if (entry === undefined) return
      // Non-local execution environments (dsh-fs-env, 0.2.3-alpha.4) encode target keys as
      // `<handle>\0<realpath>`; mark the turn non-restorable instead of reading the local host.
      if (entry.remote) {
        await entry.recorder.markIncomplete('remote-environment')
        return
      }
      const fs = this.ctx.get('fs')
      if (typeof fs?.processPath !== 'function') throw new Error('session rewind: host fs.processPath is unavailable')
      const targetPath = fs.processPath(target)
      if (targetPath.includes('\u0000')) {
        await entry.recorder.markIncomplete('remote-environment')
        return
      }
      await entry.recorder.capture(targetPath)
```

</details>

**依据 4 · 作者声明**：[docs/CHANGELOG.md:9-15](https://github.com/Nwflower/dsh-claude-style/blob/beba9bc10edadd0ae4ad0b91f6f3f743d7c76f1d/docs/CHANGELOG.md#L9-L15)

其他宿主变动是作者兼容范围。

```text
<h3 id="cn-0.22.8">体验优化</h3>

- 适配宿主 0.2.3-alpha.4 变更，兼容 span 结构的状态加载指示器，透传输入区高度以保持运行状态行贴底位置，在 DeepSeek 账号与官方 API 模型选择器中隐藏非默认 Off 推理等级，跳过不可折叠的程序调用行动画，跟随会话岛胶囊宽度重排桌面标题栏，并在启用远程执行环境时让出静态本机行与标记远程文件改动不可本地回退

<h3 id="en-0.22.8">Improvements</h3>

- Adapted to host 0.2.3-alpha.4 by styling the span-based ongoing StateDot loader, forwarding live composer height to keep the pinned running status row aligned, hiding non-default Off reasoning effort on DeepSeek account and official API providers, skipping fold animation on non-expandable open DisclosureRows, resizing desktop caption placement with the animated Session island pill, yielding the static local-machine row when the host environment row renders, and marking remote-environment file mutations non-restorable in local rewind checkpoints
```

#### 缺口

- 没有同版本远程环境与本机的双向恢复测试，未切换真实权限或归档。
  **影响**：不宜依赖主题作可恢复性或授权判断。
  **进一步探讨**：只在隔离会话以合成记录检查不可恢复提示和原生相应状态。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样在只读条件下判断这个主题值得保留？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

使用已有匹配 DSH 环境且经常读长会话的人可以用复制的无敏感会话，核对能否迅速找到最终答案和一条有意义的因果过程。首次要检查宿主版本、其它交互插件和配置，持续成本包括对 DOM 做测量、维护版本兼容、检查可见与隐藏状态；回退需关闭包装后核对原生页面和会话状态。建议保留原生功能做对照，不点权限、归档恢复或文件回退。可在同一长会话上分别测最终答定位、复核过去工具出的关键判断以及支出估算是否因重挂变化；如果阅读虽快但错失关键过程的比例增加，或错把暂估作账单，则保留原生阅读。该比较未实测。

#### 证据与依据

**依据 1 · 源码核查**：[packages/client/src/features/chat-fold/chat-fold.ts:22-50](https://github.com/Nwflower/dsh-claude-style/blob/beba9bc10edadd0ae4ad0b91f6f3f743d7c76f1d/packages/client/src/features/chat-fold/chat-fold.ts#L22-L50)

可直接对照长会话的展示。

<details>
<summary>查看原文（29行）</summary>

```text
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
    onCopyChange: () => {
      summary.rewrite()
      stream.sync()
      messageFold.onCopyChange()
```

</details>

**依据 2 · 源码核查**：[packages/client/src/features/context-stats/stream-estimate.ts:253-275](https://github.com/Nwflower/dsh-claude-style/blob/beba9bc10edadd0ae4ad0b91f6f3f743d7c76f1d/packages/client/src/features/context-stats/stream-estimate.ts#L253-L275)

回看工具计量应确认宿主 ID 去重。

<details>
<summary>查看原文（23行）</summary>

```text
  function readCalls(scroller: Element | null) {
    if (readBatches === batches) return grown
    readBatches = batches
    const streaming = streamingSeen !== null
    const nodes = batchNodes
    batchNodes = []
    for (const node of nodes) if (node.isConnected) noteRows(conversationOf(node), node)
    const rows = batchRows.splice(0)
    for (let index = 0; index < rows.length; index += 2) {
      const row = rows[index] as Element
      const key = callIdentity(row)
      if (!row.isConnected || holds.has(key)) continue
      const price = callTokens(toolOf(row))
      if (streaming) {
        // The step that streams owns the rows its column has just taken in.
        if (conversationOf(row) !== scroller) continue
        grown += price
        holds.add(key)
      } else {
        holds.add(key)
        if (settled !== null) grown += price
      }
    }
```

</details>

**依据 3 · 源码核查**：[packages/host/src/session-rewind.ts:260-284](https://github.com/Nwflower/dsh-claude-style/blob/beba9bc10edadd0ae4ad0b91f6f3f743d7c76f1d/packages/host/src/session-rewind.ts#L260-L284)

只读样本避免触发远程文件回退。

<details>
<summary>查看原文（25行）</summary>

```text
    listen('tools/pre-execute', async (exec: { agent?: { session?: HostLiveSession }, environment?: unknown }, next: () => Promise<unknown>) => {
      const recorder = exec.agent?.session === undefined ? undefined : this.recorders.get(exec.agent.session.id)
      if (recorder !== undefined) {
        this.mutations.set(exec as object, { recorder, remote: exec.environment !== undefined })
        await recorder.settled()
      }
      return next()
    })
    const capture = async (target: unknown, actor: object | undefined): Promise<void> => {
      const entry = actor === undefined ? undefined : this.mutations.get(actor)
      if (entry === undefined) return
      // Non-local execution environments (dsh-fs-env, 0.2.3-alpha.4) encode target keys as
      // `<handle>\0<realpath>`; mark the turn non-restorable instead of reading the local host.
      if (entry.remote) {
        await entry.recorder.markIncomplete('remote-environment')
        return
      }
      const fs = this.ctx.get('fs')
      if (typeof fs?.processPath !== 'function') throw new Error('session rewind: host fs.processPath is unavailable')
      const targetPath = fs.processPath(target)
      if (targetPath.includes('\u0000')) {
        await entry.recorder.markIncomplete('remote-environment')
        return
      }
      await entry.recorder.capture(targetPath)
```

</details>

#### 缺口

- 没有读取任务实际用时、性能或卸载结果。
  **影响**：只能限定在可回退的试读，不能声称生产收益。
  **进一步探讨**：用相同设备与会话在两种界面记录定位秒数、误判和回退结果。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
