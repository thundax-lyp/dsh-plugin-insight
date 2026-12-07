# dsh-context

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[91149d4](https://github.com/bowenliang123/dsh-context/tree/91149d4abdf2bfc388c0d99914ea8b5866123aba)

<!-- BEGIN META -->
[![GitHub ★ 5,674](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=5%2C674&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/bowenliang123/dsh-context) [![npm 30d 477,876](https://img.shields.io/static/v1?label=npm+30d&message=477%2C876&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-context) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-context)
<!-- END META -->

> **功能**：展示 DSH 会话上下文的组成、演变和请求指标，并提供上下文仪表盘、历史查看及会话命令。

> **亮点**：[Q01](#research-q01) 说明如何从主会话进入诊断。[Q02](#research-q02) 将保留最近窗口、限定的轮次摘要和按版本对齐的细节接在同一请求视图。

> **主要限制**：[Q02](#research-q02) 的窗口与简报只涵盖部分源记录。[Q03](#research-q03) 的显示名、派生速度和余额来源均有独立口径，不能据界面直接归责或结算。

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
  - [Q01 · 一个需要判断某次上下文增长来源的用户，从何处进入并查到实际请求？](#detail-section-11)
  - [Q02 · 最近请求、步骤简报和历史怎样避免不同版本的记录混在一起？](#detail-section-12)
  - [Q03 · 组成、速度、余额及协作名称各能用于什么判断？](#detail-section-13)
  - [Q04 · 什么试用可以检验真实定位价值，什么时候应回到日志？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适合在 DSH 长会话中需要定位工具返回、上下文替换和用量变化的开发者。

原生用量及日志可以核实请求数据，但需要人工关联事件、序号及上下文来源。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 上下文视图 | 查看请求组成与历史 | 按会话和序号回查 |
| 最近简报 | 定位轮次起点与输入线索 | 有窗口及条数限制 |
| 概览与计量 | 筛看会话、速度和余额 | 各来源有效性不同 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 兼容 DSH 及会话投影服务 | 必需 | 计算上下文视图 | 降级或不可查看 |
| Web 客户端与槽位 | 使用界面所需 | 从会话入口看摘要 | 仍可回源日志 |
| 事件、使用量及可查定价 | 按诊断任务 | 解释变化和估算 | 显示部分信息或未知 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 定位请求 | 用户打开 Context 并选择目标请求 | 能核对会话和序号 |
| 查细节 | 用户查看组成和来源，必要时打开历史 | 与原事件一致 |
| 回退 | 窗口、权限或费率未知时用原始记录 | 成本和身份单独核对 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次使用 | 兼容宿主及测试材料 | 检查版本及入口 | 未测用时 |
| 持续使用 | 日志回放及缓存 | 核对事件与汇总 | 未测长会话额外负担 |
| 失败恢复 | 读取原日志 | 核对请求、修订与价格映射 | 归因用时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 快速定位变化 | 版本化窗口及摘要 | 真实定位节时 |
| 归因辅助 | 请求序号和源节点 | 长会话错配概率 |
| 计量查阅 | 分开的请求与余额来源 | 实际结算与所有请求的对应关系 |

> **思考**：[Q02](#research-q02) 的窗口与简报只涵盖部分源记录。[Q03](#research-q03) 的显示名、派生速度和余额来源均有独立口径，不能据界面直接归责或结算。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 说明如何从主会话进入诊断。[Q02](#research-q02) 将保留最近窗口、限定的轮次摘要和按版本对齐的细节接在同一请求视图。

[Q02](#research-q02) 分开短窗口和明细读取并显式记录缺失，减少把未经对齐材料当作同次请求的机会。[Q03](#research-q03) 区分展示和账单数据来源。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的窗口与简报只涵盖部分源记录。[Q03](#research-q03) 的显示名、派生速度和余额来源均有独立口径，不能据界面直接归责或结算。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 在独立测试会话保留原始请求序号，对照窗口与完整事件。只做观察时保持主动提示词为空，观察依据不足时回到日志。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查固定提交的挂载、请求窗口、简报及计量口径。定位速度、真实宿主兼容与独立账单未实测。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/client/index.ts、src/client/panelSeries.ts、src/host/balance.ts、src/host/facts.ts、src/host/fold.ts、src/host/foldInjections.ts、src/host/foldMetering.ts、src/host/index.ts、src/host/promptInjection.ts、src/shared/brief.ts、tsdown.config.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定版本只读核查 Context 核心接线、历史与简报、计量、别名和提示词影响；无实际宿主或实验证据。
- 下一步：在同一测试 profile 对同一工具回复和上下文替换并行核对日志与视图，记录误归因及用时。

**分析版本**

- **仓库**：[bowenliang123/dsh-context](https://github.com/bowenliang123/dsh-context)
- **版本号**：0.91.0（[固定提交 91149d4](https://github.com/bowenliang123/dsh-context/tree/91149d4abdf2bfc388c0d99914ea8b5866123aba)）
- **版本日期**：2026-12-06（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提出在界面并列当前头部、可见窗口末端及缺失状态，对比是否能少把旧窗口错归给新请求。

在同一测试 profile 对同一工具回复和上下文替换并行核对日志与视图，记录误归因及用时。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 13 | 2605 | — | — | 51378 |
| .ts | source | 188 | 35711 | 33144 | 137 | — |
| .mjs | source | 14 | 1498 | 1418 | 1 | — |
| .tsx | source | 71 | 15442 | 14661 | 72 | — |
| .ts | test | 157 | 78034 | 72035 | 258 | — |
| .tsx | test | 1 | 125 | 114 | 0 | — |
| .js | example | 3 | 9 | 9 | 0 | — |

</details>

**活跃度**

[![Issue 未关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/bowenliang123/dsh-context/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 51](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=51&color=737b86&logo=github)](https://github.com/bowenliang123/dsh-context/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 49](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=49&color=737b86&logo=github)](https://github.com/bowenliang123/dsh-context/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 开发者能否从最近请求的上下文变化追到同请求的完整历史，并区分观察、归因和估算？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 一个需要判断某次上下文增长来源的用户，从何处进入并查到实际请求？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

会话越长越难区分输入增长、工具回复和历史替换的影响。用 DSH Web 的开发者可从 Context 标签、右侧入口或会话命令打开视图，再对特定请求核对上下文窗口与来源。合格任务是视图能够指到原请求及对应事件，而不只是出现有颜色的曲线。直接对原生用量和日志也能查证，但要人工关联事件、请求和时间。

profile 插入根包，而构建将 host 与 client 分开输出。宿主基于 sessionProjections 派生当前状态，注册事实、历史、命令等通道，浏览器负责展示。版本已知且低于基线时仅有降级投影，会提前退出正常接线。设置项、会话插槽以及宿主存储能力同样决定实际界面可用范围。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:20-39](https://github.com/bowenliang123/dsh-context/blob/91149d4abdf2bfc388c0d99914ea8b5866123aba/package.json#L20-L39)

宿主和 Web 客户端的入口及打包范围。

<details>
<summary>查看原文（20行）</summary>

```text
  "main": "lib/index.js",
  "types": "lib/index.d.ts",
  "exports": {
    ".": {
      "types": "./lib/index.d.ts",
      "default": "./lib/index.js"
    },
    "./client": "./lib/client.js",
    "./package.json": "./package.json",
    "./locale/*.json": "./locale/*.json"
  },
  "files": [
    "icon.svg",
    "locale/*.json",
    "README*.md",
    "lib/client.js",
    "lib/index.js",
    "lib/index.d.ts",
    "cordis.patch.yml",
    "LICENSE"
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:4-6](https://github.com/bowenliang123/dsh-context/blob/91149d4abdf2bfc388c0d99914ea8b5866123aba/cordis.patch.yml#L4-L6)

组合层插入实际插件。

```text
- insert:
    - id: dsh-context
      name: dsh-context
```

**依据 3 · 源码核查**：[src/host/index.ts:41-60](https://github.com/bowenliang123/dsh-context/blob/91149d4abdf2bfc388c0d99914ea8b5866123aba/src/host/index.ts#L41-L60)

注入 sessionProjections，低版本只注册降级路径。

<details>
<summary>查看原文（20行）</summary>

```text
export const inject = ['sessionProjections']

export { Config } from './config'
export function apply(ctx: Context, config: Config): void {
  const coldReads = makeColdReadGate()
  const catalog = createCatalogService()
  const pricing = createCostSource(catalog)
  const harnessVersion = detectHarnessVersion(ctx)
  ctx.effect(() => () => { catalog.dispose() }, 'dsh-context: catalog cache')
  watchVersionChannel(ctx, catalog)
  watchBalanceChannel(ctx, harnessVersion ?? '0.0.0')
  watchRecomChannel(ctx)
  watchSkillCatalog(ctx)
  watchFleetChannel(ctx, coldReads)
  watchAttachmentChannel(ctx, coldReads)
  if (harnessVersion !== undefined && !meetsBaseline(harnessVersion)) {
    ctx.sessionProjections.register(createFallbackTimelineDefinition(harnessVersion) as never)
    ctx.sessionProjections.register(createFallbackHeadersDefinition() as never)
    ctx.sessionProjections.register(createFallbackActivityDefinition() as never)
    return
```

</details>

**依据 4 · 源码核查**：[src/host/index.ts:67-83](https://github.com/bowenliang123/dsh-context/blob/91149d4abdf2bfc388c0d99914ea8b5866123aba/src/host/index.ts#L67-L83)

注册事实、历史和上下文相关投影。

<details>
<summary>查看原文（17行）</summary>

```text
  const shadow = new DetailShadow(ctx, historyBounds(bounds), coldReads, observe)
  const recentShadow = new DetailShadow(ctx, recentBounds(bounds), coldReads, observe, undefined, RECENT_SHADOW_BYTES)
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
  ctx.sessionProjections.register(createContextHeadersDefinition(name => attribution.ownerOf(name)))
  ctx.sessionProjections.register(createContextActivityDefinition())
```

</details>

**依据 5 · 源码核查**：[src/client/index.ts:96-111](https://github.com/bowenliang123/dsh-context/blob/91149d4abdf2bfc388c0d99914ea8b5866123aba/src/client/index.ts#L96-L111)

通过对应插槽挂载会话 Context 标签。

<details>
<summary>查看原文（16行）</summary>

```text

  ctx.effect(() => watchPlacement(settings, {
    tab: () => ctx.slots.inject('conversation.view', () => ctx.slots.register(
      { name: 'conversation.view', id: CONTEXT_VIEW_ID, order: 20, locale: NS, label: () => t('tab.context') },
      props => h(ContextView, props),
    )),
    sidebar: () => watchSidebarContextTab(ctx, ContextView, t, NS),
  }), 'dsh-context: placement')

  ctx.effect(() => watchFleetTab(
    ctx,
    settings,
    props => h(FleetView, props as unknown as Parameters<typeof FleetView>[0]),
    t,
    NS,
  ), 'dsh-context: fleet tab')
```

</details>

#### 缺口

- 没有同版本真实宿主、浏览器插槽及长会话的运行结果。
  **影响**：目前只能依据源码核对接线及版本条件。
  **进一步探讨**：在个人测试 profile 对照一个已知源事件。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 最近请求、步骤简报和历史怎样避免不同版本的记录混在一起？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

宿主为完整明细和有限 recent 维护分开的状态。事实路由先核对当前明细修订和最近状态，位于相同版本才生成相应简报；不齐时返回缺失标记。基础序列可随响应返回，但读者应结合缺失标记看。客户端的 recent 和 brief 获取入口不接受被标记缺失的结果，已有旧窗口在有限等待或失败后仍可能显示。比较窗口变化应核对同一会话、请求序号和读到的版本。

简报按请求序号在节点中定位回复，追溯此轮的用户起点，再收集前一请求与本次之间的输入。摘要端只取有限条目，额外内容有计数，文本也有长度口径。它提供快速定位，不是模型收到的完整逐字输入。详细浏览应回到可定位的历史与明细，并留意冷读、窗口和修订边界。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/index.ts:67-78](https://github.com/bowenliang123/dsh-context/blob/91149d4abdf2bfc388c0d99914ea8b5866123aba/src/host/index.ts#L67-L78)

宿主保留不同范围的 detail 和 recent 读取链。

<details>
<summary>查看原文（12行）</summary>

```text
  const shadow = new DetailShadow(ctx, historyBounds(bounds), coldReads, observe)
  const recentShadow = new DetailShadow(ctx, recentBounds(bounds), coldReads, observe, undefined, RECENT_SHADOW_BYTES)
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
```

</details>

**依据 2 · 源码核查**：[src/host/facts.ts:240-266](https://github.com/bowenliang123/dsh-context/blob/91149d4abdf2bfc388c0d99914ea8b5866123aba/src/host/facts.ts#L240-L266)

按当前修订及最近状态决定各面板事实，明示缺失。

<details>
<summary>查看原文（27行）</summary>

```text
  const { parts, window } = request
  const rev = state.detailRev ?? 0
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
    ...(parts.has('stats') && kernel.values !== undefined ? { stats: kernel.values } : {}),
    ...(aligned === null ? {} : detailPartsOf(aligned, parts, window, archiveTail)),
  }
  return {
    rev,
    live,
    ...(kernel.asOfSeq === undefined ? {} : { asOfSeq: kernel.asOfSeq }),
    parts: partsValue,
    ...(missing.length > 0 ? { missing } : {}),
```

</details>

**依据 3 · 源码核查**：[src/host/facts.ts:183-198](https://github.com/bowenliang123/dsh-context/blob/91149d4abdf2bfc388c0d99914ea8b5866123aba/src/host/facts.ts#L183-L198)

简报只投影有限输入，额外项单独计数。

<details>
<summary>查看原文（16行）</summary>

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
      ...(brief.response === undefined ? {} : { response: briefNodeFactsOf(brief.response) }),
    })
```

</details>

**依据 4 · 源码核查**：[src/shared/brief.ts:60-88](https://github.com/bowenliang123/dsh-context/blob/91149d4abdf2bfc388c0d99914ea8b5866123aba/src/shared/brief.ts#L60-L88)

用请求序号对齐响应及轮次起点，聚合中间输入。

<details>
<summary>查看原文（29行）</summary>

```text
export function briefOf(nodes: readonly SurfaceNode[], requests: readonly StepBriefRequest[], idx: number): StepBrief | null {
  if (idx < 0 || idx >= requests.length) return null
  const req = requests[idx]
  const ri = lowerBound(nodes, req.seq)
  const hit = ri < nodes.length && nodes[ri].seq === req.seq ? nodes[ri] : undefined
  const response = hit !== undefined && hit.cat === 'assistant' ? hit : undefined

  const turnStart = turnStartOf(requests, idx)

  let firstIdx = idx
  while (firstIdx > 0 && turnKeyOf(requests[firstIdx - 1]) === turnKeyOf(req)) firstIdx--
  const upper = requests[firstIdx].seq
  const lower = firstIdx > 0 ? requests[firstIdx - 1].seq : -1
  let opener: SurfaceNode | undefined
  for (let i = lowerBound(nodes, upper) - 1; i >= 0; i--) {
    const n = nodes[i]
    if (n.seq <= lower) break
    if (n.cat === 'user') { opener = n; break }
  }

  const inputs: SurfaceNode[] = []
  if (!turnStart) {
    const prevSeq = requests[idx - 1].seq
    for (let i = lowerBound(nodes, prevSeq + 1); i < nodes.length && nodes[i].seq < req.seq; i++) {
      inputs.push(nodes[i])
    }
  }
  return { opener, inputs, response }
}
```

</details>

**依据 5 · 源码核查**：[src/client/panelSeries.ts:97-116](https://github.com/bowenliang123/dsh-context/blob/91149d4abdf2bfc388c0d99914ea8b5866123aba/src/client/panelSeries.ts#L97-L116)

客户端检查并拒收标记缺失的 recent 与 brief。

<details>
<summary>查看原文（20行）</summary>

```text
export async function readPanelRecent(sessionId: string, signal: AbortSignal): Promise<PanelRecentRead> {
  const read = await postRoute(FACTS_ROUTE, {
    sessionId,
    parts: ['recent'],
    window: { requestsTail: PANEL_SERIES_ROWS },
  }, factsOf, { label: 'panel recent', signal })
  const recent = read === null || read.missing?.includes('recent') === true ? undefined : read.parts.recent
  if (recent === undefined) return { requests: null, events: [] }
  return { requests: recent.requests, events: recent.events }
}

export async function readPanelBriefs(sessionId: string, signal: AbortSignal): Promise<BriefRowFacts[] | null> {
  const read = await postRoute(FACTS_ROUTE, {
    sessionId,
    parts: ['brief'],
    window: { requestsTail: PANEL_SERIES_ROWS },
  }, factsOf, { label: 'panel brief', signal })
  if (read === null || read.missing?.includes('brief') === true || read.parts.brief === undefined) return null
  return read.parts.brief
}
```

</details>

#### 缺口

- 还没有长会话切换、回放前后及请求增长较快时的实际界面结果。
  **影响**：不能保证观察到的每个窗口都与当前请求同步。
  **进一步探讨**：记录会话、请求序号和明细展开结果，抽查出现缺失或回退时的状态。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 组成、速度、余额及协作名称各能用于什么判断？

**研究主题**：工程质量与复用、缺陷与关键质疑、效果与总成本

#### 完整回答

组成来自宿主事件折叠，例如系统段追加计入总量，丢弃时重新汇总剩下的段。派生速度以记录内输出 token 和首 token 到结束的时间为依据，显示结果不代表端到端等待。概览缓存能帮维护者筛出可能的大用量会话；计量和价格仍取决于请求 usage、模型映射和可用定价。两路余额独立读出，查看来源切换不等同于选择计费身份或得到单请求账单。

会话别名有助于在 Fleet 或历史视图找到条目，实际归责需用会话 ID 和事件序号。日志、附件及汇总视图的共享部署范围取决于宿主授权，这些源码线索不能证明全入口权限。非空提示词前后缀注册后会参与组装，纯观察时保持为空，并以实际宿主设置核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/fold.ts:52-73](https://github.com/bowenliang123/dsh-context/blob/91149d4abdf2bfc388c0d99914ea8b5866123aba/src/host/fold.ts#L52-L73)

多段系统组成累加与删除后的重新合计。

<details>
<summary>查看原文（22行）</summary>

```text
function sumSystemTokens(systems: readonly SystemPromptNode[]): number {
  let tokens = 0
  for (const system of systems) tokens += system.tokens
  return tokens
}

function dropSystems(st: TimelineState, keep: (node: SystemPromptNode) => boolean): number {
  const systems = st.systems
  if (systems === undefined || systems.length === 0) return 0
  const kept = systems.filter(keep)
  if (kept.length === systems.length) return 0
  const keptTokens = sumSystemTokens(kept)
  const dropped = sumSystemTokens(systems) - keptTokens
  st.systems = kept
  st.systemTokens = keptTokens
  return dropped
}

function pushSystem(st: TimelineState, node: SystemPromptNode): void {
  st.systems = [...(st.systems ?? []), node]
  st.systemTokens += node.tokens
}
```

</details>

**依据 2 · 源码核查**：[src/host/foldMetering.ts:88-111](https://github.com/bowenliang123/dsh-context/blob/91149d4abdf2bfc388c0d99914ea8b5866123aba/src/host/foldMetering.ts#L88-L111)

输出速度依赖请求时间和真实记录的 token。

<details>
<summary>查看原文（24行）</summary>

```text

export function ensureTiming(st: TimelineState): TimingTotals {
  if (st.timing === undefined) {
    st.timing = { wallMs: 0, ttftMs: 0, genMs: 0, calls: 0, toolsMs: 0, toolBusyMs: 0, toolCalls: 0, tools: {} }
  }
  return st.timing
}

export function addOutputSpeed(timing: TimingTotals, record: RequestRecord | null, tokens: number, ms: number): void {
  timing.speedMs = (timing.speedMs ?? 0) + ms
  timing.speedTokens = (timing.speedTokens ?? 0) + tokens
  if (record === null || ms <= 0) return
  const tps = plausibleTpsOf(tokens / (ms / 1_000))
  if (tps !== null) record.tps = tps
}

const DECODE_FIELDS: Record<DecodeKind, { ms: 'reasoningMs' | 'textMs' | 'toolArgMs'; n: 'reasoningBlocks' | 'textBlocks' | 'toolArgBlocks' }> = {
  reasoning: { ms: 'reasoningMs', n: 'reasoningBlocks' },
  text: { ms: 'textMs', n: 'textBlocks' },
  toolarg: { ms: 'toolArgMs', n: 'toolArgBlocks' },
}

export function addDecodeSpan(timing: TimingTotals, kind: DecodeKind, ms: number): void {
  const field = DECODE_FIELDS[kind]
```

</details>

**依据 3 · 源码核查**：[src/host/balance.ts:261-275](https://github.com/bowenliang123/dsh-context/blob/91149d4abdf2bfc388c0d99914ea8b5866123aba/src/host/balance.ts#L261-L275)

宿主并发读取独立余额来源。

<details>
<summary>查看原文（15行）</summary>

```text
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
  })
}
```

</details>

**依据 4 · 源码核查**：[src/host/foldInjections.ts:122-143](https://github.com/bowenliang123/dsh-context/blob/91149d4abdf2bfc388c0d99914ea8b5866123aba/src/host/foldInjections.ts#L122-L143)

协作展示别名依绑定标识写入，并应用上限。

<details>
<summary>查看原文（22行）</summary>

```text
function noteAgentAlias(st: TimelineState, id: string, alias: AgentAlias): boolean {
  const agents = { ...(st.agents ?? {}) }
  if (Object.hasOwn(agents, id)) {
    agents[id] = { ...agents[id], ...alias }
    st.agents = agents
    return true
  }
  if (Object.keys(agents).length >= AGENT_ALIASES_MAX) return false
  agents[id] = alias
  st.agents = agents
  return true
}

export function applyAgentAliasEvent(
  state: TimelineState,
  type: string,
  data: Record<string, unknown> | undefined,
): TimelineState | undefined {
  const fact = agentAliasEvent(type, data)
  if (fact === null) return undefined
  const st = { ...state }
  return noteAgentAlias(st, fact.id, fact.alias) ? st : undefined
```

</details>

**依据 5 · 源码核查**：[src/host/promptInjection.ts:35-54](https://github.com/bowenliang123/dsh-context/blob/91149d4abdf2bfc388c0d99914ea8b5866123aba/src/host/promptInjection.ts#L35-L54)

可选前后缀确实加入宿主提示组装。

<details>
<summary>查看原文（20行）</summary>

```text
export function watchPromptInjection(ctx: Context, config: Config): void {
  ctx.inject(['systemPrompt'] as never, (inner: Context) => {
    const systemPrompt = (inner as { systemPrompt?: SystemPromptFace | null }).systemPrompt
    if (systemPrompt === null || systemPrompt === undefined
      || typeof systemPrompt.section !== 'function'
      || typeof systemPrompt.getSectionOrder !== 'function') return
    systemPrompt.section({
      name: 'dsh-context:prompt-prefix',
      order: systemPrompt.getSectionOrder('HARNESS_IDENTITY') - ORDER_CLEARANCE,
      text: sectionText(liveText(config.promptPrefix)),
      interpolate: false,
    })
    systemPrompt.section({
      name: 'dsh-context:prompt-suffix',
      order: systemPrompt.getSectionOrder('DEPLOYMENT_PERSONA_SUFFIX') + ORDER_CLEARANCE,
      text: sectionText(liveText(config.promptSuffix)),
      interpolate: false,
    })
  })
}
```

</details>

#### 缺口

- 未知定价映射缺失、共享访问及长日志缓存会影响多少实际会话。
  **影响**：只适合找线索，不能据面板审计账单或共享边界。
  **进一步探讨**：以同一请求的宿主计量和官方账单分层对照，并核对测试 profile 的数据范围。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么试用可以检验真实定位价值，什么时候应回到日志？

**研究主题**：依赖、兼容与流程、采用判断、新假设与验证、效果与总成本

#### 完整回答

个人 DSH 开发者可在测试 profile 做一次长工具回复和一次上下文替换，事前把原始请求序号及变化来源记下，用面板和手查日志分别定位。以两种方式能否找到相同来源与实际用时判断，并保留费用、速度和归属不明时的回退。首次安装要确认版本与 Web 插槽，持续需要复核历史、缓存和价格映射。定位歧义、数据访问条件不清或主动提示词已影响任务时，停用相关设置并回到原始事件。

待验证的改进是将当前头部请求、可见窗口末端与摘要来源并列，明确说明缺失部分。可在同一会话设置中比较普通与带明确来源状态的视图，看错把旧窗口归给新请求的次数和定位耗时。若误归因并未减少或常用定位明显变慢，应放弃该设计。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/facts.ts:240-266](https://github.com/bowenliang123/dsh-context/blob/91149d4abdf2bfc388c0d99914ea8b5866123aba/src/host/facts.ts#L240-L266)

事实响应已包含缺失和版本信号，可以支持这个显式状态假设。

<details>
<summary>查看原文（27行）</summary>

```text
  const { parts, window } = request
  const rev = state.detailRev ?? 0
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
    ...(parts.has('stats') && kernel.values !== undefined ? { stats: kernel.values } : {}),
    ...(aligned === null ? {} : detailPartsOf(aligned, parts, window, archiveTail)),
  }
  return {
    rev,
    live,
    ...(kernel.asOfSeq === undefined ? {} : { asOfSeq: kernel.asOfSeq }),
    parts: partsValue,
    ...(missing.length > 0 ? { missing } : {}),
```

</details>

**依据 2 · 源码核查**：[src/client/panelSeries.ts:88-115](https://github.com/bowenliang123/dsh-context/blob/91149d4abdf2bfc388c0d99914ea8b5866123aba/src/client/panelSeries.ts#L88-L115)

客户端可从头部或最近窗口读取，序号需要是对照对象。

<details>
<summary>查看原文（28行）</summary>

```text
export function panelHeadRows(head: ContextTimeline | null): PanelHeadRows {
  if (head === null) return { rows: null, events: [], seq: null }
  if (head.requests.length > 0) {
    const rows = head.requests.slice(-PANEL_SERIES_ROWS)
    return { rows, events: head.events, seq: head.last?.seq ?? rows[rows.length - 1].seq }
  }
  return { rows: null, events: [], seq: head.last?.seq ?? null }
}

export async function readPanelRecent(sessionId: string, signal: AbortSignal): Promise<PanelRecentRead> {
  const read = await postRoute(FACTS_ROUTE, {
    sessionId,
    parts: ['recent'],
    window: { requestsTail: PANEL_SERIES_ROWS },
  }, factsOf, { label: 'panel recent', signal })
  const recent = read === null || read.missing?.includes('recent') === true ? undefined : read.parts.recent
  if (recent === undefined) return { requests: null, events: [] }
  return { requests: recent.requests, events: recent.events }
}

export async function readPanelBriefs(sessionId: string, signal: AbortSignal): Promise<BriefRowFacts[] | null> {
  const read = await postRoute(FACTS_ROUTE, {
    sessionId,
    parts: ['brief'],
    window: { requestsTail: PANEL_SERIES_ROWS },
  }, factsOf, { label: 'panel brief', signal })
  if (read === null || read.missing?.includes('brief') === true || read.parts.brief === undefined) return null
  return read.parts.brief
```

</details>

**依据 3 · 源码核查**：[src/host/index.ts:79-107](https://github.com/bowenliang123/dsh-context/blob/91149d4abdf2bfc388c0d99914ea8b5866123aba/src/host/index.ts#L79-L107)

每会话视图和跨会话缓存对应不同宿主工作量。

<details>
<summary>查看原文（29行）</summary>

```text
  const cache = createOverviewCache({ config })
  watchHeadsChannel(ctx, { bounds, coldReads, cost: pricing, cache })
  gate.retain('contextTimeline', ctx.sessionProjections.register(createContextTimelineDefinition(config, () => gate.live, pricing)))
  ctx.sessionProjections.register(createContextHeadersDefinition(name => attribution.ownerOf(name)))
  ctx.sessionProjections.register(createContextActivityDefinition())
  watchTimelineRowSweep(ctx)
  let overview: ReturnType<typeof watchOverviewRoute> | null = null
  let warmTimer: ReturnType<typeof setTimeout> | null = null
  ctx.effect(() => () => {
    if (warmTimer !== null) clearTimeout(warmTimer)
    warmTimer = null
  }, 'dsh-context: overview warm schedule')
  const backfill = watchActivityBackfill(ctx, coldReads, undefined, {
    ownCache: cache,
    config,
    autoStart: true,
    onStart: () => { catalog.ensure() },
    onChange: () => {
      if (warmTimer !== null) return
      warmTimer = setTimeout(() => {
        warmTimer = null
        void overview?.warm()
      }, OVERVIEW_WARM_DELAY_MS)
      ;(warmTimer as { unref?: () => void }).unref?.()
    },
  })
  watchSnapshotRoute(ctx, backfill, cache, pricing)
  overview = watchOverviewRoute(ctx, pricing, backfill, { cache })
  watchPromptInjection(ctx, config)
```

</details>

#### 缺口

- 没有按同一任务独立比较耗时、错判率与持久化负担。
  **影响**：仅支持有条件的诊断试用。
  **进一步探讨**：批量记录来自已知源事件的实验会话，先核对真实归因再比操作负担。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
