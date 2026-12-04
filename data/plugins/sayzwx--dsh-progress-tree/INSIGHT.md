# Progress Tree

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[2e98ab1](https://github.com/sayzwx/dsh-progress-tree/tree/2e98ab1e89a11daa872adba87dee5315269cce0a)

<!-- BEGIN META -->
[![GitHub ★ 2](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/sayzwx/dsh-progress-tree)
<!-- END META -->

> **功能**：在 DSH 侧栏和输入区展示多步任务、当前活动和产物，并支持浏览器内手动标记。

> **亮点**：把模型声明的计划、宿主活动与产物连接在一个会话界面。[Q01](#research-q01)

> **主要限制**：自动确认及本地覆盖都影响计数，完成结论需要核对实际产物。[Q02](#research-q02)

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
  - [Q01 · 多步会话如何同时显示当前活动和任务树？](#detail-section-11)
  - [Q02 · 完成百分比可以承担什么职责？](#detail-section-12)
  - [Q03 · 何时值得在现有会话界面增加进度树？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：回看较长的 DSH 多步会话时，从侧栏定位当前任务和阻塞。[Q01](#research-q01)

以 DSH 已有工具和会话事件逐条查看为基线。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 会话投影 | 回看当前工作 | 依赖会话事件 |
| 进度显示 | 聚合完成和阻塞 | 自动确认及手动覆盖分开核对 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 会话投影和客户端槽位 | 是 | 提供状态与展示 | 相应入口失效 |
| 浏览器存储 | 对跨刷新手动标记必需 | 保存当前浏览器覆盖 | 覆盖无法持久 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 观察 | 用无敏感数据的短会话比较原生和进度树 | 能定位失败和下一步 |
| 复核 | 检查自动确认与产物 | 完成标记与实际结果分别审阅 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 使用 | 额外事件和投影；开销未测 | 安装与复核 | 宿主匹配及模型工具调用频次均待测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 会话定位 | 当前活动与计划同屏 | 节省时间幅度 |
| 完成与产物 | 支持显示和手动覆盖 | 真实任务完成需外部证据 |

> **思考**：自动确认及本地覆盖都影响计数，完成结论需要核对实际产物。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把模型声明的计划、宿主活动与产物连接在一个会话界面。[Q01](#research-q01)

投影和浏览器覆盖各有状态，且侧栏和输入区共用宿主投影。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

自动确认及本地覆盖都影响计数，完成结论需要核对实际产物。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

经常要恢复多步或多代理 DSH 会话的操作者，可以挑一条产物可独立核验的任务试用 Progress Tree，定位失败动作和下一步。相对逐条翻原生会话，面板把计划、当前活动与本地标注集中起来，自动确认仍只是待核对线索。若出现独立泳道误标完成、核对变慢或浏览器覆盖与产物冲突，就关闭面板并回到原生会话和原始产物核验。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持主要接入和推断边界；兼容性与收益未复现。

- 已检查：作者 README、包清单、源码路径 index.js、client.js、README.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根组件静态研究。
- 下一步：对同一多步骤任务对照原生事件与面板，分别记录失败定位时间、跨泳道完成误报及停用后覆盖。出现误判时按原始工具返回和实际产物复核。

**分析版本**

- **仓库**：[sayzwx/dsh-progress-tree](https://github.com/sayzwx/dsh-progress-tree)
- **版本号**：0.1.0（[固定提交 2e98ab1](https://github.com/sayzwx/dsh-progress-tree/tree/2e98ab1e89a11daa872adba87dee5315269cce0a)）
- **版本日期**：2026-11-26（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

用同一多步任务按原生事件与面板两种方式定位失败动作，记录定位时长与完成误报率，以实际产物为对照。若时间没有缩短，或自动确认导致更多错误结案，则不支持聚合能降低恢复成本的假设。 [Q03](#research-q03)

对同一多步骤任务对照原生事件与面板，分别记录失败定位时间、跨泳道完成误报及停用后覆盖。出现误判时按原始工具返回和实际产物复核。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 2 | 1968 | 1826 | 40 | — |
| .md | source | 2 | 141 | — | — | 2003 |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/sayzwx/dsh-progress-tree/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/sayzwx/dsh-progress-tree/issues?q=is%3Aissue+created%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/sayzwx/dsh-progress-tree/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z)



统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核验长会话进度投影的来源、完成信号含义与采用条件。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 多步会话如何同时显示当前活动和任务树？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

插件在 DSH 宿主注册会话投影、计划/更新/备注工具和系统提示；投影把用户、助手和工具事件折叠为计划和当前活动。Web 客户端通过原有侧栏和输入区槽位呈现。即使本轮没调用进度工具，助手叙述和可解析的工具调用也可进入活动状态。相较逐条翻会话事件，它把当前动作与计划归在同一处。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:837-849](https://github.com/sayzwx/dsh-progress-tree/blob/2e98ab1e89a11daa872adba87dee5315269cce0a/index.js#L837-L849)

宿主注册投影、三项工具和提示。

<details>
<summary>查看原文（13行）</summary>

```text
export async function apply(ctx) {
  const handle = await ctx.sessionProjections.register(definition)
  ctx.effect(() => () => handle.dispose(), 'dsh-progress-tree: projection')

  ctx.effect(() => ctx.tools.register(planTool), 'dsh-progress-tree: progress_plan')
  ctx.effect(() => ctx.tools.register(updateTool), 'dsh-progress-tree: progress_update')
  ctx.effect(() => ctx.tools.register(noteTool), 'dsh-progress-tree: progress_note')

  ctx.effect(
    () => ctx.systemPrompt.section({ name: 'dsh-progress-tree:guidance', order: 90, text: GUIDANCE }),
    'dsh-progress-tree: guidance',
  )
}
```

</details>

**依据 2 · 源码核查**：[index.js:546-574](https://github.com/sayzwx/dsh-progress-tree/blob/2e98ab1e89a11daa872adba87dee5315269cce0a/index.js#L546-L574)

助手叙述与工具调用进入活动，指定进度工具进入按调用 ID 的暂存。

<details>
<summary>查看原文（29行）</summary>

```text
    if (event.type === 'assistant/message') {
      const text = assistantText(event)
      if (text === undefined) return state
      const live = [...state.live, { at: event.time, text }].slice(-6)
      const activity =
        state.activity === null
          ? null
          : { ...state.activity, narration: text.slice(0, 240), updatedAt: event.time }
      return { ...state, live, activity, revision: state.revision + 1, updatedAt: event.time }
    }

    if (event.type === 'tool/call') {
      const { callId, name, arguments: raw } = event.data
      const args = parseArgs(raw)
      if (args === undefined) return state
      const activity =
        state.activity === null
          ? null
          : {
              ...state.activity,
              tool: { name, detail: toolDetail(name, args), callId, at: event.time },
              updatedAt: event.time,
            }
      const base = activity === null ? state : { ...state, activity }
      if (TOOL_NAMES.has(name)) {
        return { ...base, pending: { ...base.pending, [callId]: { name, args, at: event.time } } }
      }
      if (SUBAGENT_TOOLS.has(name)) {
        const title = asText(args.description, 200) ?? asText(args.prompt, 80) ?? '子 agent'
```

</details>

**依据 3 · 源码核查**：[index.js:664-685](https://github.com/sayzwx/dsh-progress-tree/blob/2e98ab1e89a11daa872adba87dee5315269cce0a/index.js#L664-L685)

投影输出计划、活动，并按最近用户请求时间判定旧计划。

<details>
<summary>查看原文（22行）</summary>

```text
  wire: {
    viewSchema: { parse: value => value },
    view(state) {
      const plan = state.plan
      const counts = computeCounts(plan)
      return {
        version: 1,
        revision: state.revision,
        mode: plan?.mode ?? 'serial',
        plan,
        nodes: plan?.nodes ?? [],
        counts,
        currentNodeId: currentNodeId(plan),
        lastError: state.lastError,
        notes: state.notes,
        live: state.live,
        lastUserAt: state.lastUserAt,
        lastUserText: state.lastUserText,
        activity: state.activity,
        stale: plan !== null && state.lastUserAt > plan.updatedAt,
        updatedAt: state.updatedAt,
      }
```

</details>

**依据 4 · 源码核查**：[client.js:1075-1114](https://github.com/sayzwx/dsh-progress-tree/blob/2e98ab1e89a11daa872adba87dee5315269cce0a/client.js#L1075-L1114)

注册右侧栏与输入区，后者从同一会话读取投影。

<details>
<summary>查看原文（40行）</summary>

```text
        ctx.effect(
          () =>
            ctx.sidebarRightTabs.register({
              id: ID,
              kind: KIND,
              priority: 'extension',
              keepMounted: true,
              title: () => t('title'),
              guide: [
                {
                  title: () => t('guideTitle'),
                  description: () => t('guideDescription'),
                },
              ],
            }),
          'dsh-progress-tree: sidebar type',
        )

        ctx.slots.inject('sidebar.right.pane.tab', () =>
          ctx.slots.register({ name: 'sidebar.right.pane.tab', key: ID, locale: NS }, ProgressPane),
        )

        // A compact dock above the composer, modeled on the official Timeline
        // TaskDock: plan title + segmented progress + percent + reopen button.
        const progressFace = sessionId => {
          const binding = bindingOf(sessionId, ctx.sessions)
          const openTab = () => ctx.sidebarRight.openTab(KIND)
          if (binding === undefined) return { sessionId, face: undefined, openTab }
          try {
            return { sessionId, face: binding.session.projections.faceOf('progressTree'), openTab }
          } catch {
            return { sessionId, face: undefined, openTab }
          }
        }
        ctx.slots.inject('conversation.input.dock', () =>
          ctx.slots.register(
            { name: 'conversation.input.dock', id: 'progress-tree', order: 3, locale: NS, inject: progressFace },
            ProgressDock,
          ),
        )
```

</details>

#### 缺口

- 尚未取得当前 DSH 版本的安装与浏览器运行证据
  **影响**：宿主 API 变动可能导致入口或更新失效
  **进一步探讨**：在临时配置用相同会话核对两个入口和请求切换

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 完成百分比可以承担什么职责？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

靠前、同父且待开始的步骤可因后续步骤开始而变完成，判断没有比较泳道，虽保留自动确认标识，仍可能把独立工作计入完成。手动完成和跳过按会话 ID 存于当前浏览器，重算显示计数。子代理标记依据匹配工具返回的错误位，具体交付仍需回读正确产物。一般工具调用只进入活动，匹配返回分支仅接受暂存中的调用，普通工具名可能保留直到轮次结束或被其他活动覆盖。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:416-439](https://github.com/sayzwx/dsh-progress-tree/blob/2e98ab1e89a11daa872adba87dee5315269cce0a/index.js#L416-L439)

按先后、父节点及待开始状态确认前置兄弟，没有泳道条件。

<details>
<summary>查看原文（24行）</summary>

```text
// When a step starts or finishes, earlier steps under the same parent are
// treated as confirmed. Agents often forget to close them; leaving them
// pending makes the whole tree look stalled.
function confirmEarlierSiblings(nodes, targetIndex, at) {
  const target = nodes[targetIndex]
  if (target === undefined) return nodes
  if (target.status !== 'active' && target.status !== 'done') return nodes
  let changed = false
  const next = nodes.map((node, index) => {
    if (index >= targetIndex) return node
    if (node.parentId !== target.parentId) return node
    if (node.status !== 'pending') return node
    changed = true
    return {
      ...node,
      status: 'done',
      autoDone: true,
      note: node.note ?? '自动确认：后续步骤已推进',
      startedAt: node.startedAt ?? at,
      endedAt: at,
      updatedAt: at,
    }
  })
  return changed ? next : nodes
```

</details>

**依据 2 · 源码核查**：[index.js:557-626](https://github.com/sayzwx/dsh-progress-tree/blob/2e98ab1e89a11daa872adba87dee5315269cce0a/index.js#L557-L626)

指定工具与子代理调用进入暂存，返回按调用 ID 归属，子代理由错误位判定。

<details>
<summary>查看原文（70行）</summary>

```text
    if (event.type === 'tool/call') {
      const { callId, name, arguments: raw } = event.data
      const args = parseArgs(raw)
      if (args === undefined) return state
      const activity =
        state.activity === null
          ? null
          : {
              ...state.activity,
              tool: { name, detail: toolDetail(name, args), callId, at: event.time },
              updatedAt: event.time,
            }
      const base = activity === null ? state : { ...state, activity }
      if (TOOL_NAMES.has(name)) {
        return { ...base, pending: { ...base.pending, [callId]: { name, args, at: event.time } } }
      }
      if (SUBAGENT_TOOLS.has(name)) {
        const title = asText(args.description, 200) ?? asText(args.prompt, 80) ?? '子 agent'
        return addNode(
          {
            ...base,
            pending: { ...base.pending, [callId]: { name, args, at: event.time } },
          },
          {
            id: 'agent-' + callId,
            title,
            parentId: null,
            lane: null,
            kind: 'agent',
            status: 'active',
            note: null,
            severity: null,
            artifacts: [],
            startedAt: event.time,
            endedAt: null,
          },
          event.time,
        )
      }
      return base
    }

    if (event.type === 'tool/result') {
      const message = event.data.message
      const callId = message?.toolCallId ?? message?.source?.callId
      if (callId === undefined || state.pending[callId] === undefined) return state
      const pending = { ...state.pending }
      const call = pending[callId]
      delete pending[callId]
      const at = event.time
      const failed = message?.isError === true
      const activity =
        state.activity === null
          ? null
          : { ...state.activity, tool: null, lastTool: call.name, updatedAt: at }
      const base = activity === null ? state : { ...state, activity }

      if (SUBAGENT_TOOLS.has(call.name)) {
        const id = 'agent-' + callId
        let next = { ...base, pending }
        next = patchNode(
          next,
          id,
          failed
            ? { status: 'blocked', severity: 'error', note: errorText(message) }
            : { status: 'done', severity: null, note: '子 agent 已完成' },
          at,
        )
        if (failed) next = { ...next, lastError: { nodeId: id, text: errorText(message), at } }
        return next
```

</details>

**依据 3 · 源码核查**：[client.js:317-376](https://github.com/sayzwx/dsh-progress-tree/blob/2e98ab1e89a11daa872adba87dee5315269cce0a/client.js#L317-L376)

覆盖写本地存储并重算界面计数，不改宿主投影。

<details>
<summary>查看原文（60行）</summary>

```text
    // User overrides live in localStorage only: the host projection stays the
    // source of truth, and a refresh keeps whatever the user checked or skipped.
    const MANUAL_PREFIX = 'dsh.progress-tree.manual.'
    const manualStore = new Map()
    const manualListeners = new Set()

    function readManual(sessionId) {
      try {
        const raw = window.localStorage.getItem(MANUAL_PREFIX + sessionId)
        if (!raw) return {}
        const parsed = JSON.parse(raw)
        return parsed !== null && typeof parsed === 'object' && !Array.isArray(parsed) ? parsed : {}
      } catch {
        return {}
      }
    }

    function snapshotManual(sessionId) {
      if (!manualStore.has(sessionId)) manualStore.set(sessionId, readManual(sessionId))
      return manualStore.get(sessionId)
    }

    function subscribeManual(listener) {
      manualListeners.add(listener)
      return () => {
        manualListeners.delete(listener)
      }
    }

    function writeManual(sessionId, manual) {
      manualStore.set(sessionId, manual)
      try {
        window.localStorage.setItem(MANUAL_PREFIX + sessionId, JSON.stringify(manual))
      } catch {
        // storage may be unavailable; overrides just do not persist
      }
      for (const listener of manualListeners) listener()
    }

    const MANUAL_STATUSES = new Set(['pending', 'done', 'skipped'])

    function applyManual(view, manual) {
      if (view === undefined || view === null || view.plan === undefined || view.plan === null) return view
      const nodes = (Array.isArray(view.plan.nodes) ? view.plan.nodes : []).map(node => {
        const override = manual[node.id]
        if (!MANUAL_STATUSES.has(override)) return node
        return { ...node, status: override, manual: true, autoDone: false }
      })
      const counts = { total: nodes.length, done: 0, active: 0, pending: 0, blocked: 0, paused: 0, skipped: 0 }
      for (const node of nodes) {
        if (counts[node.status] !== undefined) counts[node.status] += 1
      }
      const active = nodes.find(node => node.status === 'active')
      return {
        ...view,
        plan: { ...view.plan, nodes },
        nodes,
        counts,
        currentNodeId: active !== undefined ? active.id : null,
      }
```

</details>

#### 缺口

- 未测自动确认在并行真实会话的误报比例
  **影响**：面板百分比不能直接用作验收或同步共享进度
  **进一步探讨**：分别观察同父跨泳道、工具失败和两个浏览器的行为

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 何时值得在现有会话界面增加进度树？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

适合需要快速恢复上下文的可逆个人试用。对照同一多步任务的原生会话，测定位失败动作和下一步所需时间，同时记录自动确认误报。模型调用额外工具并留下事件，人工回读交付仍有成本。关闭面板或移除插件可以回到事件浏览，浏览器覆盖按原有存储独立存在。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:638-656](https://github.com/sayzwx/dsh-progress-tree/blob/2e98ab1e89a11daa872adba87dee5315269cce0a/index.js#L638-L656)

计划、更新及备注在成功工具结果路径折叠，备注最多保留五十项。

<details>
<summary>查看原文（19行）</summary>

```text
      let next = { ...base, pending, lastError: null }
      if (call.name === 'progress_plan') {
        const plan = normalizePlan(call.args, call.at, state.plan)
        if (plan !== undefined) {
          next = { ...next, plan, revision: next.revision + 1, updatedAt: call.at }
        }
      } else if (call.name === 'progress_update') {
        const updated = normalizeUpdate(next, call.args, call.at)
        if (updated !== undefined) next = updated.state
      } else if (call.name === 'progress_note') {
        const text = asText(call.args.text, 1000)
        if (text !== undefined) {
          const note = {
            at: call.at,
            text,
            nodeId: asText(call.args.nodeId, 80) ?? null,
            severity: typeof call.args.severity === 'string' && SEVERITIES.has(call.args.severity) ? call.args.severity : 'info',
          }
          next = { ...next, notes: [...next.notes, note].slice(-50), revision: next.revision + 1, updatedAt: call.at }
```

</details>

**依据 2 · 源码核查**：[client.js:1065-1073](https://github.com/sayzwx/dsh-progress-tree/blob/2e98ab1e89a11daa872adba87dee5315269cce0a/client.js#L1065-L1073)

样式注册带卸载清理。

```text
        clientSessions = ctx.sessions
        openProgressTab = () => ctx.sidebarRight.openTab(KIND)
        ctx.effect(() => ctx.locale.register(NS, { zh, en }), 'dsh-progress-tree: locale')
        const t = ctx.locale.bind(NS)

        ctx.effect(() => {
          const style = ensureStyle()
          return () => style.remove()
        }, 'dsh-progress-tree: styles')
```

**依据 3 · 作者声明**：[README.md:34-39](https://github.com/sayzwx/dsh-progress-tree/blob/2e98ab1e89a11daa872adba87dee5315269cce0a/README.md#L34-L39)

作者称其环境已验证投影及两个客户端接入点。

````text

```powershell
# 在 DSH 会话里执行（host 工具）
plugin_manager install_bundle D:\Dsh-dailywork\plugins\dsh-progress-tree
```

````

#### 缺口

- 独立使用耗时、误判率和重载行为待测
  **影响**：目前仅支持设计层面收益
  **进一步探讨**：在含失败步骤的短任务比较面板和原生事件的定位时间，并回读实际文件

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
