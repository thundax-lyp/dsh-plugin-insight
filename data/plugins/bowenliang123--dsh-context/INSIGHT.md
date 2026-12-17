# dsh-context

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[4ad609b](https://github.com/bowenliang123/dsh-context/tree/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3)

<!-- BEGIN META -->
[![GitHub ★ 5,655](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=5%2C655&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/bowenliang123/dsh-context) [![npm 30d 491,276](https://img.shields.io/static/v1?label=npm+30d&message=491%2C276&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-context) [![最新发布 2026-12-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-context)
<!-- END META -->

> **功能**：在 DSH 提供上下文仪表板和 /context 命令，展示会话上下文组成、请求变化与用量。

> **亮点**：时间线将请求序号和输入简报放到同一诊断流程里。详细记录暂未对齐时，事实接口还能区分可返回的数据和缺失部分。[Q02](#research-q02)

> **主要限制**：可见曲线可能只覆盖部分请求，每行简报也会截断。工具名称与账户余额无法单独证明某次调用的成本。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 如何从当前对话进入上下文诊断？](#detail-section-11)
  - [Q02 · 时间线有数据，为什么某轮简报不全？](#detail-section-12)
  - [Q03 · 能否依据工具名称、速度和余额确定谁造成费用增长？](#detail-section-13)
  - [Q04 · 何时值得用它代替手工整理日志？](#detail-section-14)
  - [Q05 · 如何减少对不完整窗口的误读？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：多轮任务的输入突然变大时，开发者可以在当前会话查看请求时间线和对应的输入摘要。

手查日志能看到原始事件，供应方账单便于核对费用。两者都要另行关联到当前会话的具体轮次。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 会话诊断 | 按轮次查看变化 | 受保留窗口限制 |
| 输入简报 | 查看前三项输入 | 隐藏项需再核对 |
| 余额查询 | 区分账号和 API | 可能部分缺失 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 宿主会话投影 | 必需 | 汇总会话事件 | 旧版可能只提供降级视图 |
| Web 槽位 | 界面需要 | 加载页签与侧栏 | 入口可能不可见 |
| 账户或 API 配置 | 余额查询需要 | 读取对应余额 | 该来源可为空 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户选择可对照日志的会话 | 记录目标轮次 |
| 加载 | 宿主加载补丁 | 确认入口与投影数据 |
| 诊断 | 用户打开 /context 并选轮次 | 核对请求序号和缺失状态 |
| 验收 | 对照原始输入和用量 | 错位时回查日志 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 安装和加载资源，金额未知 | 核对宿主与数据路径 | 准备时长未知 |
| 持续使用 | 缓存、事件读取与可选外部请求 | 核对不同来源 | 占用和费用未测 |
| 失败恢复 | 重新读取的资源未知 | 停用并重查日志 | 耗时因会话而异 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 轮次定位 | 有序号和受限简报 | 定位耗时改善 |
| 用量分析 | 分别统计缓存与输出 | 实际结算和归属 |

> **思考**：可见曲线可能只覆盖部分请求，每行简报也会截断。工具名称与账户余额无法单独证明某次调用的成本。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：时间线将请求序号和输入简报放到同一诊断流程里。详细记录暂未对齐时，事实接口还能区分可返回的数据和缺失部分。[Q02](#research-q02)

缓存复用同时约束版本和持久化服务身份。移植时需保留可比较的会话修订号，并分别处理头部与明细的覆盖范围。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

可见曲线可能只覆盖部分请求，每行简报也会截断。工具名称与账户余额无法单独证明某次调用的成本。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先拿一段已知发生输入增长的会话对照日志，检查序号、输入与缓存字段。无法对齐时停止依据面板归因，改查原始事件。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对投影与数据范围，定位效率和误读改善未验证。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、tsdown.config.ts、src/client/index.ts、src/client/command.ts、src/host/index.ts、src/host/timeline.ts、src/host/fold.ts、src/host/foldState.ts、src/host/detail.ts、src/host/facts.ts、src/client/components/timelineOverview.tsx、src/host/attribution.ts、src/host/foldMetering.ts、src/host/balance.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查宿主投影、事实接口、计量及客户端入口，未验证实际账单或长会话负载。
- 下一步：比较已知真值的请求在窗口裁剪、快速切换与重复展开时是否仍能正确定位。

**分析版本**

- **仓库**：[bowenliang123/dsh-context](https://github.com/bowenliang123/dsh-context)
- **版本号**：0.96.0（[固定提交 4ad609b](https://github.com/bowenliang123/dsh-context/tree/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

把可见请求范围和未对齐提示放在同一轮次旁，检验读者能否更少把旧记录归到新请求。[Q05](#research-q05)

比较已知真值的请求在窗口裁剪、快速切换与重复展开时是否仍能正确定位。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 13 | 2713 | — | — | 54325 |
| .ts | source | 196 | 36753 | 34091 | 141 | — |
| .mjs | source | 14 | 1498 | 1418 | 1 | — |
| .tsx | source | 72 | 16457 | 15620 | 78 | — |
| .ts | test | 176 | 78353 | 72170 | 257 | — |
| .tsx | test | 1 | 85 | 75 | 0 | — |
| .js | example | 3 | 9 | 9 | 0 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/bowenliang123/dsh-context/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 51](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=51&color=737b86&logo=github)](https://github.com/bowenliang123/dsh-context/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 54](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=54&color=737b86&logo=github)](https://github.com/bowenliang123/dsh-context/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：哪些会话指标可以解释一次上下文增长？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 如何从当前对话进入上下文诊断？

**研究主题**：场景与需求、依赖、兼容与流程、功能与机制

#### 完整回答

多轮调用工具的开发者常要查明某轮为何输入陡增。手看聊天可还原意图，却很难对齐一次请求的缓存、输出及时间信息。合格诊断应能从可疑轮次返回同一请求的记录，而不能仅凭总量归责。插件将宿主与浏览器分开构建，补丁挂载宿主，Web 端按配置注册会话页或侧栏。输入触发服务可用时，精确输入 /context 可以打开当前会话弹窗。宿主发现版本低于基线会注册降级投影后提前返回，因此看到入口不证明时间线数据齐全。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:17-19](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/README.md#L17-L19)

作者列出概览和会话页

```text
[`dsh-context`](https://www.npmjs.com/package/dsh-context) 提供完整的上下文生命周期管理功能。
- **上下文洞察页面** — 跨会话总览，作为一级侧边栏面板（与 Plugins 和 Automation tasks 并列）：包含 7 天 Token/成本使用图表的 KPI 栏、活动热力图、汇总组成环形图，以及可筛选并可直接跳转至任一会话的会话卡片。
- **Context 标签页** — DeepSeek Harness 上下文统计、组成、时间线、事件、消息和命令执行的 UI 上下文仪表板。
```

**依据 2 · 源码核查**：[package.json:56-69](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/package.json#L56-L69)

补丁和 Web 服务

<details>
<summary>查看原文（14行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-api-remotes",
        "@deepseek-ai/dsh-client-connection",
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-ui-sidebar-right"
      ],
      "platform": "web"
```

</details>

**依据 3 · 源码核查**：[cordis.patch.yml:4-6](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/cordis.patch.yml#L4-L6)

挂载根包

```text
- insert:
    - id: dsh-context
      name: dsh-context
```

**依据 4 · 源码核查**：[tsdown.config.ts:219-219](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/tsdown.config.ts#L219-L219)

宿主入口

```text
    entry: { index: 'src/host/index.ts' },
```

**依据 5 · 源码核查**：[tsdown.config.ts:242-242](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/tsdown.config.ts#L242-L242)

客户端入口

```text
    entry: { client: 'src/client/index.ts' },
```

**依据 6 · 源码核查**：[src/client/index.ts:98-104](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/client/index.ts#L98-L104)

选择页签或侧栏

```text
  ctx.effect(() => watchPlacement(settings, {
    tab: () => ctx.slots.inject('conversation.view', () => ctx.slots.register(
      { name: 'conversation.view', id: CONTEXT_VIEW_ID, order: 20, locale: NS, label: () => t('tab.context') },
      props => h(ContextView, props),
    )),
    sidebar: () => watchSidebarContextTab(ctx, ContextView, t, NS),
  }), 'dsh-context: placement')
```

**依据 7 · 源码核查**：[src/client/index.ts:145-148](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/client/index.ts#L145-L148)

注册命令与弹窗

```text
  registerContextCommand(ctx, kit)
  const ContextModal = makeContextModal(ctx, kit, settings)
  ctx.slots.inject('conversation.input.overlay', () =>
    ctx.slots.register(
```

**依据 8 · 源码核查**：[src/client/command.ts:6-14](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/client/command.ts#L6-L14)

依赖输入触发器

```text
const COMMAND = 'context'
const LINE = `/${COMMAND}`

export function registerContextCommand(ctx: ClientCtx, kit: ViewKit): void {
  ctx.inject(['inputTriggers'], (ictx) => {
    const inputTriggers = (ictx as ClientCtx).get('inputTriggers') as InputTriggersFace | undefined
    if (inputTriggers === undefined || typeof inputTriggers.registerSource !== 'function') return
    ictx.effect(() => inputTriggers.registerSource({
      trigger: '/',
```

**依据 9 · 源码核查**：[src/client/command.ts:34-39](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/client/command.ts#L34-L39)

匹配命令并打开对应会话

```text
      matchEnter: (session, line) => {
        if (line !== LINE) return Promise.resolve(undefined)
        setPendingConsume(session.sessionId, { kind: 'bare-token', token: LINE })
        modalStoreOf(session.sessionId).set(true)
        return Promise.resolve<'handled'>('handled')
      },
```

**依据 10 · 源码核查**：[src/host/index.ts:56-61](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/host/index.ts#L56-L61)

旧版本降级

```text
  if (harnessVersion !== undefined && !meetsBaseline(harnessVersion)) {
    ctx.sessionProjections.register(createFallbackTimelineDefinition(harnessVersion) as never)
    ctx.sessionProjections.register(createFallbackHeadersDefinition() as never)
    ctx.sessionProjections.register(createFallbackActivityDefinition() as never)
    return
  }
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 时间线有数据，为什么某轮简报不全？

**研究主题**：功能与机制、贡献与相对优势、缺陷与关键质疑、工程质量与复用

#### 完整回答

宿主按会话事件更新投影，可只发出头部或构造时间线视图。折叠过程会限制保留轮数、请求步数和事件量。读取细节时，缓存复用要匹配会话版本和持久化服务身份，未命中可从观察到的事件重建。相比单看输入总数，这让人有机会沿请求序号检查上下文变化，又不必每次展开所有内容。

事实接口分别核对细节修订号和最近请求末尾的序号。详细序列对不上时，仍可给出主状态中的数据并标明缺失。最近窗口对不上时，最近记录也能退回主状态，简报却会省略。两边都没有末项时序号相等也不证明窗口有内容。即使对齐，每行只直接提供前三项输入，更多项由隐藏计数表示。总览还按轮次块宽度决定是否显示编号，窄块仍可点击。因此缺号、缺简报和没有活动是三种不同情况，排查前应先核对窗口和原始记录。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/index.ts:69-82](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/host/index.ts#L69-L82)

接入细节、事实与会话投影

<details>
<summary>查看原文（14行）</summary>

```text
  watchDetailChannel(ctx, bounds, coldReads, gate, shadow, pricing)
  const deltaGate: DetailChannelGate = { ...gate, live: false }
  const ownerOf = attribution.ownerOf.bind(attribution)
  const coldStates = createColdTimelineStates(ctx, bounds, { coldReads, resolve: ownerOf })
  watchDeltaChannel(ctx, bounds, coldReads, deltaGate, shadow, ownerOf, coldStates)
  const detailStateOf = shadow.stateOf.bind(shadow)
  const recentStateOf = recentShadow.stateOf.bind(recentShadow)
  watchFactsChannel(ctx, bounds, { gates: gate, coldStates, detailState: detailStateOf, recentState: recentStateOf, cost: pricing })
  watchHistoryChannel(ctx, bounds, { coldReads, detailState: detailStateOf })
  watchCommandPageChannel(ctx, resolveBounds(config), coldReads)
  const cache = createOverviewCache({ config })
  watchHeadsChannel(ctx, { bounds, coldReads, cost: pricing, cache })
  gate.retain('contextTimeline', ctx.sessionProjections.register(createContextTimelineDefinition(config, () => gate.live, pricing)))
  gate.retain('contextHeaders', ctx.sessionProjections.register(createContextHeadersDefinition(name => attribution.ownerOf(name))))
```

</details>

**依据 2 · 源码核查**：[src/host/timeline.ts:412-422](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/host/timeline.ts#L412-L422)

按事件更新和选择视图

<details>
<summary>查看原文（11行）</summary>

```text
  const bounds = resolveBounds(config)
  const headBounds: FoldBounds = { ...bounds, headOnly: true }
  const view = (state: TimelineState): ContextTimeline =>
    withCost(cost, slim() ? buildTimelineHead(state) : buildTimelineView(state, bounds))
  const definition: WiredProjection<'contextTimeline', TimelineState> = {
    key: 'contextTimeline',
    stateSchema: timelineStateSchema,
    wire: { viewSchema: contextTimelineSchema, view, summary: false },
    init: () => createTimelineState(),
    apply: (state: TimelineState, event: SessionEvent) => applyTimeline(state, event as Parameters<typeof applyTimeline>[1], headBounds),
    stateVersion: TIMELINE_STATE_VERSION,
```

</details>

**依据 3 · 源码核查**：[src/host/fold.ts:981-989](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/host/fold.ts#L981-L989)

裁剪状态与异常保留

```text
  } catch {
    st = undefined
  }

  if (st !== undefined) {
    trimState(st, bounds)
    return st
  }
  return state
```

**依据 4 · 源码核查**：[src/host/foldState.ts:388-399](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/host/foldState.ts#L388-L399)

限制轮数、请求及事件

<details>
<summary>查看原文（12行）</summary>

```text
export function trimState(st: TimelineState, bounds: FoldBounds): void {
  st.turnRuns = st.turnRuns ?? countTurnRuns(st.requests)
  if (st.turnRuns > bounds.maxKeptTurns) {
    st.requests = trimToLastTurns(st.requests, bounds.maxKeptTurns)
    st.turnRuns = countTurnRuns(st.requests)
  }
  if (st.requests.length > bounds.maxRequestSteps) {
    st.requests = st.requests.slice(-bounds.maxRequestSteps)
    st.turnRuns = countTurnRuns(st.requests)
  }
  if (st.events.length > bounds.maxEvents) st.events = st.events.slice(-bounds.maxEvents)
  if (st.spans.length > bounds.maxSpans) st.spans = st.spans.slice(-bounds.maxSpans)
```

</details>

**依据 5 · 源码核查**：[src/host/detail.ts:122-142](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/host/detail.ts#L122-L142)

缓存匹配及重算

<details>
<summary>查看原文（21行）</summary>

```text
              const persistence = serviceIdentityOf(ctx.get('sessionPersistence'))
              const revision = revisionOf(observation)
              if (revision !== undefined) {
                const hit = payloads.get(sessionId, cached => cached.revision === revision && cached.persistence === persistence)
                if (hit !== undefined) {
                  if (headOnly) {
                    /* v8 ignore next 1 */
                    return hit.value.head === undefined
                      ? { rev: hit.value.rev }
                      : { rev: hit.value.rev, head: withCost(cost, hit.value.head) }
                  }
                  return withDetailCost(cost, hit.value)
                }
              }
              const events = asRecord(observation)?.events
              if (!Array.isArray(events)) return null
              const state = (await foldLog(events, bounds)).state
              if (headOnly) return headPayloadOf(state, cost)
              const detail = buildTimelineDetail(state, bounds)
              if (revision === undefined) return withDetailCost(cost, detail)
              payloads.set(sessionId, { persistence, revision, value: detail })
```

</details>

**依据 6 · 源码核查**：[src/host/facts.ts:56-66](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/host/facts.ts#L56-L66)

两类对齐条件

<details>
<summary>查看原文（11行）</summary>

```text
function alignedState(state: TimelineState | null, rev: number): TimelineState | null {
  return state !== null && (state.detailRev ?? 0) === rev ? state : null
}

function lastRequestSeq(state: TimelineState): number | undefined {
  return state.requests.at(-1)?.seq
}

function alignedRecent(state: TimelineState, recent: TimelineState | null): TimelineState | null {
  return recent !== null && lastRequestSeq(recent) === lastRequestSeq(state) ? recent : null
}
```

</details>

**依据 7 · 源码核查**：[src/host/facts.ts:237-252](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/host/facts.ts#L237-L252)

退回主状态或省略

<details>
<summary>查看原文（16行）</summary>

```text
  const aligned = alignedState(states.detail, rev)
  const recentAligned = alignedRecent(state, states.recent)
  const seriesRequested = parts.has('series')
  const detailRequested = detailPartsRequested(parts)
  const missing: string[] = []
  if (aligned === null) missing.push(...detailRequested)
  if (aligned === null && seriesRequested) missing.push('series')
  if (recentAligned === null) {
    if (parts.has('recent')) missing.push('recent')
    if (parts.has('brief')) missing.push('brief')
  }
  const partsValue: Record<string, unknown> = {
    ...(parts.has('head') ? { head: withCost(cost, buildTimelineHead(state)) } : {}),
    ...(seriesRequested ? { series: requestRowsOf(aligned ?? state, window.requestsTail) } : {}),
    ...(parts.has('recent') ? { recent: recentPartOf(recentAligned ?? state, window.requestsTail) } : {}),
    ...(parts.has('brief') && recentAligned !== null ? { brief: briefPartOf(recentAligned, window.requestsTail) } : {}),
```

</details>

**依据 8 · 源码核查**：[src/host/facts.ts:258-263](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/host/facts.ts#L258-L263)

返回缺失标记

```text
    rev,
    live,
    ...(kernel.asOfSeq === undefined ? {} : { asOfSeq: kernel.asOfSeq }),
    parts: partsValue,
    ...(missing.length > 0 ? { missing } : {}),
  }
```

**依据 9 · 源码核查**：[src/host/facts.ts:178-191](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/host/facts.ts#L178-L191)

每行可见输入数量

<details>
<summary>查看原文（14行）</summary>

```text
function briefPartOf(state: TimelineState, tail: number): BriefRowFacts[] {
  const nodes = briefNodesFor(state)
  const start = Math.max(0, state.requests.length - tail)
  const rows: BriefRowFacts[] = []
  for (let idx = start; idx < state.requests.length; idx++) {
    const brief = briefOf(nodes, state.requests, idx)
    /* v8 ignore next 1 */
    if (brief === null) continue
    const turnStart = turnStartOf(state.requests, idx)
    rows.push({
      seq: state.requests[idx].seq,
      ...(brief.opener === undefined || !turnStart ? {} : { opener: briefNodeFactsOf(brief.opener) }),
      inputs: brief.inputs.slice(0, 3).map(briefNodeFactsOf),
      ...(brief.inputs.length > 3 ? { hiddenInputs: brief.inputs.length - 3 } : {}),
```

</details>

**依据 10 · 源码核查**：[src/client/components/timelineOverview.tsx:317-320](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/client/components/timelineOverview.tsx#L317-L320)

按宽度判断编号

```text
    const turnLabelFits = (gi: number): boolean => {
      const grp = groups[gi]
      return grp.count / n * contentWidth >= String(grp.turn).length * TURN_LABEL_CHAR_PX + TURN_LABEL_PAD_PX
    }
```

**依据 11 · 源码核查**：[src/client/components/timelineOverview.tsx:566-572](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/client/components/timelineOverview.tsx#L566-L572)

编号与选择操作分离

```text
                      if (ev.key !== 'Enter' && ev.key !== ' ') return
                      ev.preventDefault()
                      props.onPickTurn(grp.turn)
                    }}
                    onMouseEnter={() => { props.onHoverTurn(grp.turn) }}
                    onClick={() => { props.onPickTurn(grp.turn) }}
                  >{turnLabelFits(gi) ? <span className="lc-turn-label">{`${grp.turn}`}</span> : null}</span>
```

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 能否依据工具名称、速度和余额确定谁造成费用增长？

**研究主题**：缺陷与关键质疑、功能与机制、工程质量与复用

#### 完整回答

不能直接做这种归因。工具来源解析先查 MCP 来源，再看实时映射及指定版本对应信息，最后还可能只知道启动时见过该名称。用量按请求拆成普通输入、缓存读写及输出，部分字段缺失时可能在分桶中补零。模型身份缺失时成本累计会跳过该项。输出速度按输出数量和生成时间推导，还要通过合理性筛选，不能代替包括等待工具的整轮耗时。

余额来自另一条链路。宿主账号与 API 配置分别读取，并行返回。接口成功时其中一侧仍可能为空。账户可能还负担别的会话，不能用前后余额差结算当前工具。应以原始请求、模型身份和供应方账单做交叉核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/index.ts:81-83](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/host/index.ts#L81-L83)

来源解析用于头部投影

```text
  gate.retain('contextTimeline', ctx.sessionProjections.register(createContextTimelineDefinition(config, () => gate.live, pricing)))
  gate.retain('contextHeaders', ctx.sessionProjections.register(createContextHeadersDefinition(name => attribution.ownerOf(name))))
  gate.retain('contextActivity', ctx.sessionProjections.register(createContextActivityDefinition()))
```

**依据 2 · 源码核查**：[src/host/attribution.ts:170-174](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/host/attribution.ts#L170-L174)

名称归属来源顺序

```text
  return {
    ownerOf: name =>
      mcpSourceOf(name) ?? live.get(name) ?? pinnedSourceOf(name, harnessVersion)
        ?? (boot.has(name) ? UNKNOWN_TOOL_SOURCE : undefined),
  }
```

**依据 3 · 源码核查**：[src/host/fold.ts:858-868](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/host/fold.ts#L858-L868)

部分缺失的用量分桶

<details>
<summary>查看原文（11行）</summary>

```text
          output = tokenCountOf(usage.outputTokens)
          if (input !== null || cacheRead !== null || cacheWrite !== null || output !== null) {
            const buckets = { uncached: input ?? 0, cacheRead: cacheRead ?? 0, cacheWrite: cacheWrite ?? 0, output: output ?? 0 }
            usageIn = buckets
            record.prompt = buckets.uncached + buckets.cacheRead + buckets.cacheWrite
            if (full !== null) {
              if (cacheRead !== null) full.cacheRead = cacheRead
              if (output !== null) full.output = output
            }
            accumulateCost(s, event.time, buckets)
          }
```

</details>

**依据 4 · 源码核查**：[src/host/foldMetering.ts:76-80](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/host/foldMetering.ts#L76-L80)

缺模型时跳过累计

```text
export function accumulateCost(st: TimelineState, time: number, usage: BilledUsage): void {
  const model = st.model
  if (model === undefined) return
  st.cost = addBilledUsage(st.cost, st.provider ?? '', model, time, usage)
}
```

**依据 5 · 源码核查**：[src/host/fold.ts:903-909](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/host/fold.ts#L903-L909)

传入生成时长

```text
            s.stepSpans = [
              ...(s.stepSpans ?? []),
              { kind: 'ttft', start: stepStart.time, end: firstToken },
              ...decodeSpans,
            ]
            if (output !== null) addOutputSpeed(timing, full, output, genMs)
            const decoded = decodeSpans.map(span => ({ kind: span.kind, ms: durOf(span.start, span.end) }))
```

**依据 6 · 源码核查**：[src/host/foldMetering.ts:94-100](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/host/foldMetering.ts#L94-L100)

派生速度与筛选

```text
export function addOutputSpeed(timing: Pick<TimingTotals, 'speedMs' | 'speedTokens'>, record: RequestRecord | null, tokens: number, ms: number): void {
  timing.speedMs = (timing.speedMs ?? 0) + ms
  timing.speedTokens = (timing.speedTokens ?? 0) + tokens
  if (record === null || ms <= 0) return
  const tps = plausibleTpsOf(tokens / (ms / 1_000))
  if (tps !== null) record.tps = tps
}
```

**依据 7 · 源码核查**：[src/host/index.ts:49-52](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/host/index.ts#L49-L52)

启动余额通道

```text
  ctx.effect(() => () => { catalog.dispose() }, 'dsh-context: catalog cache')
  watchVersionChannel(ctx, catalog)
  watchBalanceChannel(ctx, harnessVersion ?? '0.0.0')
  watchRecomChannel(ctx, { warm: true })
```

**依据 8 · 源码核查**：[src/host/balance.ts:218-228](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/host/balance.ts#L218-L228)

查询失败可返回空值

<details>
<summary>查看原文（11行）</summary>

```text
    let value: PlatformBalance | null = null
    try {
      const response = await fetcher(`${facts.baseUrl}/user/balance`, {
        headers: { accept: 'application/json', authorization: `Bearer ${facts.apiKey}` },
        signal: AbortSignal.timeout(FETCH_TIMEOUT_MS),
      })
      if (response.ok) value = balanceOfPayload(await response.json())
    } catch {
    }
    return value
  })()
```

</details>

**依据 9 · 源码核查**：[src/host/balance.ts:237-242](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/host/balance.ts#L237-L242)

宿主账号服务

```text
async function readAccountBalance(ctx: Context, version: string): Promise<PlatformBalance | null> {
  try {
    const account = ctx.get('deepseekAccount') as AccountHostFace | undefined
    const getBalance = typeof account?.getBalance === 'function' ? account.getBalance.bind(account) : undefined
    if (getBalance === undefined) return null
    return accountBalanceOf(await getBalance({ version, locale: 'en', timezoneOffsetSeconds: 0 }))
```

**依据 10 · 源码核查**：[src/host/balance.ts:248-265](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/host/balance.ts#L248-L265)

并行返回两类结果

<details>
<summary>查看原文（18行）</summary>

```text
async function readApiBalance(ctx: Context): Promise<PlatformBalance | null> {
  const facts = await resolveFacts(ctx)
  return facts === null ? null : readBalance(facts)
}

export function watchBalanceChannel(ctx: Context, version = '0.0.0'): void {
  mountPostRoute({
    ctx,
    deps: ['connection'],
    path: BALANCE_ROUTE,
    label: 'dsh-context: balance route',
    handler: () => async (): Promise<Response> => {
      const [account, api] = await Promise.all([
        readAccountBalance(ctx, version),
        readApiBalance(ctx),
      ])
      return reply({ ok: true, value: { account, api } })
    },
```

</details>

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时值得用它代替手工整理日志？

**研究主题**：采用判断、效果与总成本、依赖、兼容与流程

#### 完整回答

需要经常定位多轮请求变化、又能查到原始记录的团队适合先试用。选一个已知有长输入的会话，对照原日志、请求序号、可见输入和缓存字段。插件增加了宿主折叠、缓存和重读事件的开销，使用余额功能还涉及外部请求。首次要确认宿主版本和允许的数据路径，持续需要复查用量来源。若工作仅是每月核对总账，供应方账单更直接。

缺少可靠修订号时，细节可以计算后返回却不进入这一路缓存。长会话反复读取的代价应实际测量。若无法对齐或交互明显变慢，停用插件，回到原始会话日志与账单。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/detail.ts:136-143](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/host/detail.ts#L136-L143)

重算及缓存写入条件

```text
              const events = asRecord(observation)?.events
              if (!Array.isArray(events)) return null
              const state = (await foldLog(events, bounds)).state
              if (headOnly) return headPayloadOf(state, cost)
              const detail = buildTimelineDetail(state, bounds)
              if (revision === undefined) return withDetailCost(cost, detail)
              payloads.set(sessionId, { persistence, revision, value: detail })
              return withDetailCost(cost, detail)
```

**依据 2 · 源码核查**：[src/host/balance.ts:213-224](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/host/balance.ts#L213-L224)

并发复用及外部读取

<details>
<summary>查看原文（12行）</summary>

```text
async function readBalance(facts: DeepSeekFacts): Promise<PlatformBalance | null> {
  const key = `${facts.baseUrl}\u0000${facts.apiKey}`
  const pending = inFlight.get(key)
  if (pending !== undefined) return pending
  const promise = (async () => {
    let value: PlatformBalance | null = null
    try {
      const response = await fetcher(`${facts.baseUrl}/user/balance`, {
        headers: { accept: 'application/json', authorization: `Bearer ${facts.apiKey}` },
        signal: AbortSignal.timeout(FETCH_TIMEOUT_MS),
      })
      if (response.ok) value = balanceOfPayload(await response.json())
```

</details>

**依据 3 · 源码核查**：[src/host/index.ts:46-50](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/host/index.ts#L46-L50)

目录缓存和清理

```text
  const catalog = createCatalogService()
  const pricing = createCostSource(catalog)
  const harnessVersion = detectHarnessVersion(ctx)
  ctx.effect(() => () => { catalog.dispose() }, 'dsh-context: catalog cache')
  watchVersionChannel(ctx, catalog)
```

#### 缺口

- 长会话下的计算、等待与人工节省缺少对照
  **影响**：不能断言比手查更快
  **进一步探讨**：在相同会话比较冷启动、重复展开和正确定位所需时间，记录内存峰值

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 如何减少对不完整窗口的误读？

**研究主题**：新假设与验证、贡献与相对优势

#### 完整回答

事实响应已经能携带缺失标志，下一步可试验在同一轮次旁并列最新请求序号、实际可见范围和简报未对齐提示。这样不用从曲线是否可见猜测资料是否完整。对已经熟悉日志的用户，额外文字也可能挤占窄屏空间。用相同的完整窗口、错位窗口和输入超过三项的样例，比较既有界面与并列提示下的错误归因次数和耗时。若没有减少错误或明显延迟正确选择，则不支持该提示。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/facts.ts:241-252](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/host/facts.ts#L241-L252)

区分有值与缺失

<details>
<summary>查看原文（12行）</summary>

```text
  const missing: string[] = []
  if (aligned === null) missing.push(...detailRequested)
  if (aligned === null && seriesRequested) missing.push('series')
  if (recentAligned === null) {
    if (parts.has('recent')) missing.push('recent')
    if (parts.has('brief')) missing.push('brief')
  }
  const partsValue: Record<string, unknown> = {
    ...(parts.has('head') ? { head: withCost(cost, buildTimelineHead(state)) } : {}),
    ...(seriesRequested ? { series: requestRowsOf(aligned ?? state, window.requestsTail) } : {}),
    ...(parts.has('recent') ? { recent: recentPartOf(recentAligned ?? state, window.requestsTail) } : {}),
    ...(parts.has('brief') && recentAligned !== null ? { brief: briefPartOf(recentAligned, window.requestsTail) } : {}),
```

</details>

**依据 2 · 源码核查**：[src/host/facts.ts:190-191](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/host/facts.ts#L190-L191)

截断时有计数

```text
      inputs: brief.inputs.slice(0, 3).map(briefNodeFactsOf),
      ...(brief.inputs.length > 3 ? { hiddenInputs: brief.inputs.length - 3 } : {}),
```

**依据 3 · 源码核查**：[src/client/components/timelineOverview.tsx:317-320](https://github.com/bowenliang123/dsh-context/blob/4ad609b05a30428a91c93cb9a8b3d6d2b90ac9e3/src/client/components/timelineOverview.tsx#L317-L320)

可用宽度受限

```text
    const turnLabelFits = (gi: number): boolean => {
      const grp = groups[gi]
      return grp.count / n * contentWidth >= String(grp.turn).length * TURN_LABEL_CHAR_PX + TURN_LABEL_PAD_PX
    }
```

#### 缺口

- 提示的真实净效益未测
  **影响**：不能作为当前产品收益
  **进一步探讨**：按窗口宽度和日志熟悉程度分别统计错误归因

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
