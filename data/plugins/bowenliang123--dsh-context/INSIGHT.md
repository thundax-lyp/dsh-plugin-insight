# dsh-context

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[23b0553](https://github.com/bowenliang123/dsh-context/tree/23b0553382765e4c179158f56d5149b127601d32)

<!-- BEGIN META -->
[![GitHub ★ 5,630](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=5%2C630&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/bowenliang123/dsh-context) [![npm 30d 546,179](https://img.shields.io/static/v1?label=npm+30d&message=546%2C179&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-context) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-context)
<!-- END META -->

> **功能**：用于 DeepSeek Harness 的上下文洞察插件，提供跨会话总览、会话组成和时间线、Agent 编队视图以及 /context 命令。

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 支持一条从会话入口到组成异常与源事件的诊断路径。侧栏小窗口和完整历史分开获取，时间线加入逐请求吞吐后，可在定位上下文变化时同时查看计量线索。

> **主要限制**：[Q02](#research-q02) 的有限重试允许保留同会话的旧窗口，[Q03](#research-q03) 的吞吐与组成又来自各自的估算或派生口径。解释异常前先核对序号和源事件，费用判断再对账。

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
  - [Q01 · 一个需要排查上下文变大的 DSH 用户从哪里进入诊断，安装后如何连到宿主记录？](#detail-section-11)
  - [Q02 · 最近请求曲线和完整历史怎样隔离版本与窗口，回退时会发生什么？](#detail-section-12)
  - [Q03 · 组成、吞吐、跨会话汇总与两种余额分别能支持哪些判断？](#detail-section-13)
  - [Q04 · 会话协作别名、日志读取与主动提示分别能承担什么判断？](#detail-section-14)
  - [Q05 · 什么试用任务能检验定位价值，如何区分界面便利与可信归因？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在 DSH 调试长工具返回、上下文替换或子 Agent 协作时，从会话界面找到引起组成变化的请求与源事件。

以宿主现有请求计量与直接手查会话日志为参照。前者便于看压力，后者用于核对事实，组件增加在会话内按步骤追查的路径。未做其他可视化插件的同条件对照。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 会话上下文与时间线 | 查组成增量和请求事件 | 需匹配当前会话；旧窗口可保留 |
| 完整历史分页 | 回查明细请求与事件 | 依赖持久日志或可用观察服务 |
| 账户与 API 余额 | 并列获取两种余额来源 | 来源可为空，按界面偏好显示 |
| Agent 编队和总览 | 定位相关会话或协作记录 | 需对应的日志及宿主槽位 |
| /context | 打开会话组成视图 | 依赖会话和命令挂载 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| package.json 声明的 Node 与 DSH 范围 | 是 | 装载 Cordis 宿主插件和投影接口 | 已知过低宿主版本进入降级路径 |
| Web 插件槽位与会话日志 | 正常诊断必需 | 显示面板并读取可关联的请求及事件 | 槽位或数据缺失时部分入口或曲线不可用 |
| systemPrompt 服务 | 可选 | 应用可配置提示词前后缀 | 不注册主动提示段 |
| DeepSeek 对应账号或 API 来源 | 特定操作所需 | 查询对应余额 | 该来源可为空 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户在独立 profile 核对宿主与插件版本，提示词配置留空 | 打开会话并确认 Context 标签或侧栏实际出现 |
| 定位 | 用户查看组成，沿差量曲线选中异常步骤 | 核对请求序号和相关源事件 |
| 复核 | 用户对照原始日志，费用以账单核查 | 对不上时退出图表并恢复原日志流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 包加载资源未测 | 核对宿主、槽位和配置 | 各版本的安装用时未知 |
| 持续使用 | 回放、缓存、浏览器资源未测 | 核对异常 seq 与费用来源 | 大会话吞吐和用户节省时间未知 |
| 失败恢复 | 重读日志的负载未知 | 回源核对并视情况撤回配置 | 共享环境需先独立核对权限 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 异常归因 | 组成、差量与请求窗口可联读 | 正确归因率、陈旧窗口提示效果 |
| 历史复查 | 独立分页和冷路径回放 | 大会话延迟和切换影响 |
| 使用量核对 | 已辨识模型、会话摘要和双余额可查看 | 账单覆盖和外部账户可用性 |

> **思考**：[Q02](#research-q02) 的有限重试允许保留同会话的旧窗口，[Q03](#research-q03) 的吞吐与组成又来自各自的估算或派生口径。解释异常前先核对序号和源事件，费用判断再对账。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 和 [Q02](#research-q02) 支持一条从会话入口到组成异常与源事件的诊断路径。侧栏小窗口和完整历史分开获取，时间线加入逐请求吞吐后，可在定位上下文变化时同时查看计量线索。

对齐判断横跨宿主 detailRev 和浏览器尾请求 seq，减少迟到响应直接覆盖当前窗口的机会。窗口差量以前一请求为参照，并在无可用基准时收窄展示。旧窗口退路、价格覆盖与跨用户权限仍需用真实状态确认。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的有限重试允许保留同会话的旧窗口，[Q03](#research-q03) 的吞吐与组成又来自各自的估算或派生口径。解释异常前先核对序号和源事件，费用判断再对账。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 用个人非敏感日志试查一次已知上下文突增，先保持提示词留空。把图表定位与原日志对齐；出现错位、缺失或权限无法说明时回到原日志。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查宿主注册、客户端读取、日志回放和计量构造。定位节时、账单一致性、共享部署边界及窗口标记设计仍缺实测。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/client/components/contextPanel.tsx、src/client/index.ts、src/client/panelSeries.ts、src/host/balance.ts、src/host/facts.ts、src/host/fold.ts、src/host/foldInjections.ts、src/host/foldMetering.ts、src/host/history.ts、src/host/index.ts、src/host/overviewAggregate.ts、src/host/promptInjection.ts、tsdown.config.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定仓库根。覆盖宿主与浏览器入口、页面 recent、历史回放、系统段与速度计量、概览筛选和主动提示。未覆盖全部槽位、全部账单渠道和宿主多用户部署。
- 下一步：对同一隔离日志记录头部序号、实际请求尾、源事件以及完成时间，再比较纯日志与图表路径；若源事件不能稳定对应，暂不据此作处置。

**分析版本**

- **仓库**：[bowenliang123/dsh-context](https://github.com/bowenliang123/dsh-context)
- **版本号**：0.90.0（[固定提交 23b0553](https://github.com/bowenliang123/dsh-context/tree/23b0553382765e4c179158f56d5149b127601d32)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提议显示当前头部与可见窗口末端以及数据来源，检验能否减少陈旧窗口误归因。该设计与效果均未验证。

对同一隔离日志记录头部序号、实际请求尾、源事件以及完成时间，再比较纯日志与图表路径；若源事件不能稳定对应，暂不据此作处置。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 13 | 2450 | — | — | 48366 |
| .ts | source | 185 | 35110 | 32601 | 136 | — |
| .mjs | source | 14 | 1498 | 1418 | 1 | — |
| .tsx | source | 69 | 15079 | 14318 | 71 | — |
| .ts | test | 153 | 76593 | 70682 | 258 | — |
| .tsx | test | 1 | 125 | 114 | 0 | — |
| .js | example | 3 | 9 | 9 | 0 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/bowenliang123/dsh-context/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 50](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=50&color=737b86&logo=github)](https://github.com/bowenliang123/dsh-context/issues?q=is%3Aissue+created%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z) [![近30天关闭 50](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=50&color=737b86&logo=github)](https://github.com/bowenliang123/dsh-context/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：验证个人调试者能否从上下文组成异常定位到可信的请求与源事件，并识别版本、计费与主动配置边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 一个需要排查上下文变大的 DSH 用户从哪里进入诊断，安装后如何连到宿主记录？

**研究主题**：场景与需求、功能与机制、依赖、兼容与流程

#### 完整回答

使用 Web 客户端的开发者可打开会话 Context 标签或右侧面板，也可用 /context 打开当前会话的上下文弹层。典型任务是判断一次工具输出或上下文替换是否解释下一步的窗口变化，并据此定位到请求和事件。清单公开主入口和客户端分支，Cordis 补丁装载宿主插件，构建把 src/host/index.ts 和 src/client/index.ts 分别映射到对应产物。宿主依赖 sessionProjections，在已知版本低于基线时只注册降级投影并提前退出正常诊断接线。浏览器端用槽位注册界面，也给后续注入设置卡片留出可选服务检查。原有请求计量或手读日志可作为定位参照，本组件增加了上下文组成和会话页面入口。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:19-38](https://github.com/bowenliang123/dsh-context/blob/23b0553382765e4c179158f56d5149b127601d32/package.json#L19-L38)

Node 与 DSH 约束、客户端和宿主导出。

<details>
<summary>查看原文（20行）</summary>

```text
  },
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
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:1-6](https://github.com/bowenliang123/dsh-context/blob/23b0553382765e4c179158f56d5149b127601d32/cordis.patch.yml#L1-L6)

Cordis 补丁插入宿主插件。

```text
# Bundle patch layer: the row loads the package's main entry as the host half
# (a plain Cordis plugin); the `dsh.client` declaration makes the web app load
# its ./client bundle as the browser half.
- insert:
    - id: dsh-context
      name: dsh-context
```

**依据 3 · 源码核查**：[tsdown.config.ts:215-243](https://github.com/bowenliang123/dsh-context/blob/23b0553382765e4c179158f56d5149b127601d32/tsdown.config.ts#L215-L243)

宿主和浏览器构建入口分开。

<details>
<summary>查看原文（29行）</summary>

```text

export default defineConfig([
  {
    name: pkg.name,
    entry: { index: 'src/host/index.ts' },
    outDir: 'lib',
    format: ['esm'],
    platform: 'node',
    target: 'es2024',
    fixedExtension: false,
    minify: !WATCH,
    sourcemap: false,
    // The host half's Config/projection types are the integration contract other plugins compile against.
    dts: !WATCH,
    clean: true,
    banner: () => ({ js: artifactBanner(), dts: artifactBanner() }),
    onSuccess: collectGarbage,
    outputOptions: { comments: OUTPUT_COMMENTS },
    deps: {
      neverBundle: isProductionDependency,
      alwaysBundle: (specifier: string) => !isBuiltin(specifier) && !isProductionDependency(specifier),
    },
  },
  {
    name: `${pkg.name}/client`,
    entry: { client: 'src/client/index.ts' },
    outDir: 'lib',
    format: 'cjs',
    platform: 'browser',
```

</details>

**依据 4 · 源码核查**：[src/host/index.ts:42-81](https://github.com/bowenliang123/dsh-context/blob/23b0553382765e4c179158f56d5149b127601d32/src/host/index.ts#L42-L81)

注入会话投影并注册按版本区分的通道。

<details>
<summary>查看原文（40行）</summary>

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
  }
  const attribution = createToolAttribution(ctx, harnessVersion)
  watchStepIdentity(ctx)
  const gate = createDetailGate(ctx)
  const bounds = resolveBounds(config)
  const shadow = new DetailShadow(ctx, historyBounds(bounds), coldReads, () => observeOf(ctx))
  watchDetailChannel(ctx, bounds, coldReads, gate, shadow, pricing)
  const deltaGate: DetailChannelGate = { ...gate, live: false }
  const ownerOf = attribution.ownerOf.bind(attribution)
  const coldStates = createColdTimelineStates(ctx, bounds, { coldReads, resolve: ownerOf })
  watchDeltaChannel(ctx, bounds, coldReads, deltaGate, shadow, ownerOf, coldStates)
  const detailStateOf = (id: string): Promise<TimelineState | null> => shadow.stateOf(id)
  watchFactsChannel(ctx, bounds, { gates: gate, coldStates, detailState: detailStateOf, cost: pricing })
  watchHistoryChannel(ctx, bounds, { coldReads, detailState: detailStateOf })
  watchCommandPageChannel(ctx, resolveBounds(config), coldReads)
  const cache = createOverviewCache({ config })
  watchHeadsChannel(ctx, { bounds, coldReads, cost: pricing, cache })
  gate.retain('contextTimeline', ctx.sessionProjections.register(createContextTimelineDefinition(config, () => gate.live, pricing)))
  ctx.sessionProjections.register(createContextHeadersDefinition(name => attribution.ownerOf(name)))
  ctx.sessionProjections.register(createContextActivityDefinition())
```

</details>

**依据 5 · 源码核查**：[src/client/index.ts:93-110](https://github.com/bowenliang123/dsh-context/blob/23b0553382765e4c179158f56d5149b127601d32/src/client/index.ts#L93-L110)

会话与侧栏界面按设置接线。

<details>
<summary>查看原文（18行）</summary>

```text
  const ContextView = makeContextView(ctx, kit, settings, heads)
  const FleetView = makeFleetView(ctx, kit, heads)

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

**依据 6 · 源码核查**：[src/client/index.ts:140-160](https://github.com/bowenliang123/dsh-context/blob/23b0553382765e4c179158f56d5149b127601d32/src/client/index.ts#L140-L160)

命令弹层和总览入口注册。

<details>
<summary>查看原文（21行）</summary>

```text
  registerContextCommand(ctx, kit)
  const ContextModal = makeContextModal(ctx, kit, settings)
  ctx.slots.inject('conversation.input.overlay', () => {
    return ctx.slots.register(
      { name: 'conversation.input.overlay',
        id: 'context-modal',
        order: 10,
        locale: NS,
        inject: (sessionId = '') => ({ hooks: { contextModal: modalStoreOf(sessionId) }, warm: true }) },
      props => h(ContextModal, props),
    )
  })

  const OverviewPanel = makeOverviewPanel(ctx, kit, settings)
  ctx.effect(() => watchInsightPage(
    ctx,
    settings,
    props => h(OverviewPanel, props as unknown as Parameters<typeof OverviewPanel>[0]),
    t,
    NS,
  ), 'dsh-context: insight page')
```

</details>

#### 缺口

- 固定源码未逐个核对已发布包及 DSH 客户端组合。
  **影响**：能确认接线设计，无法保证每种版本都能打开完整界面。
  **进一步探讨**：在独立 profile 中记录实际插件包、宿主版本和各入口的加载结果。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 最近请求曲线和完整历史怎样隔离版本与窗口，回退时会发生什么？

**研究主题**：功能与机制、贡献与相对优势、缺陷与关键质疑、工程质量与复用

#### 完整回答

头部有请求窗口时侧栏直接使用它，否则在当前会话及头部序号下请求 recent。服务端按请求尾部计算事件范围，detailRev 匹配才把明细视为对齐，缺失时可能带基础窗口并标记 missing。客户端拒绝标记 recent 缺失的响应，且只接受尾请求 seq 等于当前头部的结果，切换会话会取消请求。有限重试后代码允许保留同会话的前一窗口，因此旧曲线仍可能可见，应回到时间线核对源事件。面板先取前一请求当基准，再算差量和标记里程碑，单条无法构成差量窗口。完整历史另按 seq 或索引分页，优先读取活态；冷路径匹配持久化标识和修订，缺失时重新读取日志并释放观察租约。概览定位与深读分开，代价是仍需解释陈旧窗口和分页边界。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/panelSeries.ts:59-105](https://github.com/bowenliang123/dsh-context/blob/23b0553382765e4c179158f56d5149b127601d32/src/client/panelSeries.ts#L59-L105)

切片保留基准，略过标记缺失的 recent。

<details>
<summary>查看原文（47行）</summary>

```text
function panelWindowOf(rows: readonly RequestRecord[]): PanelWindow | null {
  if (rows.length < 2) return null
  const start = Math.max(1, rows.length - PANEL_STEP_COUNT)
  return { baseline: rows[start - 1], shown: rows.slice(start) }
}

export function panelShownRowsOf(rows: readonly RequestRecord[]): RequestRecord[] {
  return panelWindowOf(rows)?.shown ?? []
}

export function panelStepsOf(rows: readonly RequestRecord[]): PanelStep[] {
  const window = panelWindowOf(rows)
  if (window === null) return []
  return preprocessTimeline([window.baseline, ...window.shown], true, null).requests
    .slice(1)
    .map(stepOf)
}

export function panelFlagsOf(
  rows: readonly RequestRecord[],
  events: readonly ContextEventRecord[],
): MilestoneGroup[] {
  const window = panelWindowOf(rows)
  if (window === null) return []
  const from = window.baseline.seq
  return milestonesOf(window.shown, events.filter(event => event.seq > from), 'step')
    .filter(group => group.anchor === 'boundary')
}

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
```

</details>

**依据 2 · 源码核查**：[src/client/components/contextPanel.tsx:73-105](https://github.com/bowenliang123/dsh-context/blob/23b0553382765e4c179158f56d5149b127601d32/src/client/components/contextPanel.tsx#L73-L105)

重试、序号对齐、取消和旧同会话窗口退路。

<details>
<summary>查看原文（33行）</summary>

```text
function usePanelRecent(sessionId: string, series: PanelHeadRows): RecentFacts | null {
  const [state, setState] = useState<{ sessionId: string; seq: number; recent: RecentFacts } | null>(null)
  const seq = series.seq
  const needs = series.rows === null && sessionId !== '' && seq !== null
  useEffect(() => {
    if (!needs) return undefined
    const controller = new AbortController()
    const load = async (): Promise<void> => {
      for (let attempt = 0; attempt <= RETRIES; attempt += 1) {
        if (aborted(controller)) return
        const read = await readPanelRecent(sessionId, controller.signal).catch(() => null)
        if (aborted(controller)) return
        if (read !== null && read.requests !== null && read.requests.at(-1)?.seq === seq) {
          setState({ sessionId, seq, recent: { requests: read.requests, events: read.events } })
          return
        }
        if (attempt < RETRIES) await new Promise<void>((resolve) => { setTimeout(resolve, RETRY_MS) })
      }
      setState(current => ({
        sessionId,
        seq,
        recent: current !== null && current.sessionId === sessionId && current.seq < seq ? current.recent : EMPTY_RECENT,
      }))
    }
    void load()
    return () => {
      controller.abort()
    }
  }, [needs, sessionId, seq])
  if (series.rows !== null) return { requests: series.rows, events: series.events }
  if (!needs) return EMPTY_RECENT
  if (state === null || state.sessionId !== sessionId) return null
  return state.seq <= seq ? state.recent : null
```

</details>

**依据 3 · 源码核查**：[src/host/facts.ts:133-140](https://github.com/bowenliang123/dsh-context/blob/23b0553382765e4c179158f56d5149b127601d32/src/host/facts.ts#L133-L140)

从请求尾部配对后续事件。

```text
}

function recentPartOf(state: TimelineState, tail: number): RecentFacts {
  const requests = requestRowsOf(state, tail)
  const from = requests.length > 0 ? requests[0].seq : Number.POSITIVE_INFINITY
  return { requests, events: state.events.filter(event => event.seq > from).map(event => ({ ...event })) }
}

```

**依据 4 · 源码核查**：[src/host/facts.ts:179-195](https://github.com/bowenliang123/dsh-context/blob/23b0553382765e4c179158f56d5149b127601d32/src/host/facts.ts#L179-L195)

修订不齐时记 missing。

<details>
<summary>查看原文（17行）</summary>

```text
  const rev = state.detailRev ?? 0
  const aligned = detailState !== null && (detailState.detailRev ?? 0) === rev ? detailState : null
  const detailRequested = detailPartsRequested(parts)
  const derivedRequested = DERIVED_PARTS.filter(part => parts.has(part))
  const missing = [
    ...(aligned === null ? detailRequested : []),
    ...(aligned === null ? derivedRequested : []),
  ]
  const partsValue: Record<string, unknown> = {
    ...(parts.has('head') ? { head: withCost(cost, buildTimelineHead(state)) } : {}),
    ...(parts.has('series') ? { series: requestRowsOf(aligned ?? state, window.requestsTail) } : {}),
    ...(parts.has('recent') ? { recent: recentPartOf(aligned ?? state, window.requestsTail) } : {}),
    ...(parts.has('stats') && kernel.values !== undefined ? { stats: kernel.values } : {}),
    ...(aligned === null ? {} : detailPartsOf(aligned, parts, window, archiveTail)),
  }
  return {
    rev,
```

</details>

**依据 5 · 源码核查**：[src/host/history.ts:265-329](https://github.com/bowenliang123/dsh-context/blob/23b0553382765e4c179158f56d5149b127601d32/src/host/history.ts#L265-L329)

冷路径校验状态、回放和释放租约。

<details>
<summary>查看原文（65行）</summary>

```text
        if (!read.ok) return read.response
        const wanted = requestOf(read.body)
        if (wanted === null) return failure('dsh-context/bad-request', 'invalid history request')
        try {
          const session = getSession?.(wanted.sessionId)
          if (session !== undefined && session !== null) {
            const state = await live(wanted.sessionId)
            if (state !== null) return reply({ ok: true, value: pageValue(state, true, wanted) })
          }
          const persistence = c.get('sessionPersistence') as PersistenceLike | undefined
          const identity = serviceIdentityOf(persistence)
          const statRevision = await statRevisionOf(persistence, wanted.sessionId)
          if (statRevision === undefined) {
            const fresh = stateCache.get(wanted.sessionId, entry => entry.persistence === identity)
            if (fresh !== undefined && Date.now() - fresh.checkedAt < COLD_FRESH_MS) {
              return reply({ ok: true, value: pageValue(fresh.state, false, wanted, fresh) })
            }
          } else {
            const hit = stateCache.get(wanted.sessionId, entry => entry.persistence === identity && entry.statRevision === statRevision)
            if (hit !== undefined) {
              hit.checkedAt = Date.now()
              return reply({ ok: true, value: pageValue(hit.state, false, wanted, hit) })
            }
          }
          const value = await coldReads.admit(async () => {
            const durable = await readDurableEvents(persistence, wanted.sessionId)
            let events: SessionEvent[]
            let revision: string
            if (durable !== null) {
              events = durable
              revision = statRevision ?? coldCursorOf(durable)
            } else {
              if (observe === undefined) return null
              const observation = await observe(wanted.sessionId, { projectionMode: 'none' })
              const release = leaseOf(observation)
              try {
                const observed = asRecord(observation)?.events
                if (!Array.isArray(observed)) return null
                events = observed as SessionEvent[]
                revision = statRevision ?? revisionOf(observation) ?? coldCursorOf(events)
              } finally {
                release()
              }
            }
            const cached = stateCache.get(wanted.sessionId, entry => entry.persistence === identity
              && (statRevision === undefined ? entry.revision === revision : entry.statRevision === statRevision))
            if (cached !== undefined) {
              cached.checkedAt = Date.now()
              return pageValue(cached.state, false, wanted, cached)
            }
            const state = compactHistoryState((await foldLog(events, historyBounds(bounds))).state)
            const entry: ColdState = {
              persistence: identity,
              revision,
              ...(statRevision === undefined ? {} : { statRevision }),
              state,
              checkedAt: Date.now(),
            }
            stateCache.set(wanted.sessionId, entry)
            return pageValue(state, false, wanted, entry)
          })
          return reply({ ok: true, value: value ?? null })
        } catch (err) {
          return failure('gateway/internal', err instanceof Error ? err.message : String(err))
        }
```

</details>

#### 缺口

- 未测高事件速率、压缩与快速切换组合时的窗口可见状态。
  **影响**：无法确认所有瞬态都能让用户辨别数据新鲜度。
  **进一步探讨**：并列采集头部 seq、recent 尾 seq 和分页游标，用含替换事件的已知日志复核。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 组成、吞吐、跨会话汇总与两种余额分别能支持哪些判断？

**研究主题**：功能与机制、缺陷与关键质疑、效果与总成本

#### 完整回答

系统提示多段同时存在时，折叠逻辑将 token 逐段累加，替换区间会移除被覆盖系统段并更新计数，因此异常应先对照事件边界，而不能把旧记录中最后一段的数值当总量。输出速度以记录内输出 token 除以从首 token 到结束的时间，经过 plausibleTpsOf 后才标入请求；它不能替代端到端运行时长，也不能填补无首 token 记录。跨会话界面用持久概览缓存和筛选来定位可能的高用量会话，成本依赖已识别模型及 usage／价格资料。DeepSeek 账号余额与 API 余额在宿主端并发分别读取，可用性各自不同，界面选择来源不改变实际账单或 API 请求归属。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/fold.ts:52-72](https://github.com/bowenliang123/dsh-context/blob/23b0553382765e4c179158f56d5149b127601d32/src/host/fold.ts#L52-L72)

系统段增删时维护累积 token。

<details>
<summary>查看原文（21行）</summary>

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
```

</details>

**依据 2 · 源码核查**：[src/host/fold.ts:248-267](https://github.com/bowenliang123/dsh-context/blob/23b0553382765e4c179158f56d5149b127601d32/src/host/fold.ts#L248-L267)

替换时从被覆盖事件扣除系统段贡献。

<details>
<summary>查看原文（20行）</summary>

```text

  const op = replaceRangeOf(ev.surfaceOp)
  if (op !== null) {
    if (Array.isArray(shadowedSeqs) && shadowedSeqs.length > 0) {
      const claimedSeqs = new Set(shadowedSeqs)
      const { removed, insertAt } = removeSurfaceSeqs(st, claimedSeqs, ev.seq, bounds)
      const droppedSystemTokens = dropSystems(st, n => !claimedSeqs.has(n.seq))
      st.sums[cat] += node.tokens
      applyLiveSubsets(st, node, 1)
      st.surface.splice(insertAt, 0, surfaceNodeOf(node, bounds))
      if (shadowEventSeq !== undefined) {
        const removedSum = removed.reduce((sum, n) => sum + n.tokens, 0) + droppedSystemTokens
        const i = st.events.findIndex(e => e.seq === shadowEventSeq)
        if (i >= 0) {
          st.events[i] = {
            ...st.events[i],
            tokens: Math.max(0, removedSum - node.tokens),
            ...(st.events[i].kind === 'compaction' ? { grossTokens: removedSum } : {}),
          }
        }
```

</details>

**依据 3 · 源码核查**：[src/host/fold.ts:904-932](https://github.com/bowenliang123/dsh-context/blob/23b0553382765e4c179158f56d5149b127601d32/src/host/fold.ts#L904-L932)

首 token 到结束的计量路径。

<details>
<summary>查看原文（29行）</summary>

```text
        if (stepStart !== undefined) {
          const streamTiming = streamTimingOf(data?.stream, event.time)
          const firstToken = stepStart.firstToken ?? streamTiming.firstToken
          if (firstToken !== undefined) {
            const genMs = durOf(firstToken, event.time)
            timing.ttftMs += durOf(stepStart.time, firstToken)
            timing.genMs += genMs
            const decodeSpans: DecodeSpan[] = []
            let opened = false
            let cursor = firstToken
            for (const block of streamTiming.spans) {
              const to = Math.min(event.time, block.end)
              if (to <= block.start || to <= firstToken) continue
              const from = opened ? Math.max(cursor, block.start) : firstToken
              if (to <= from) continue
              decodeSpans.push({ kind: block.kind, start: from, end: to })
              cursor = to
              opened = true
            }
            s.stepSpans = [
              ...(s.stepSpans ?? []),
              { kind: 'ttft', start: stepStart.time, end: firstToken },
              ...decodeSpans,
            ]
            if (output !== null) addOutputSpeed(timing, full, output, genMs)
            for (const span of decodeSpans) addDecodeSpan(timing, span.kind, durOf(span.start, span.end))
          }
        }
        const asstMsg = deriveEventMessage(event as never) as MessageLike | null
```

</details>

**依据 4 · 源码核查**：[src/host/foldMetering.ts:96-102](https://github.com/bowenliang123/dsh-context/blob/23b0553382765e4c179158f56d5149b127601d32/src/host/foldMetering.ts#L96-L102)

请求 TPS 的分子、分母和过滤。

```text
export function addOutputSpeed(timing: TimingTotals, record: RequestRecord | null, tokens: number, ms: number): void {
  timing.speedMs = (timing.speedMs ?? 0) + ms
  timing.speedTokens = (timing.speedTokens ?? 0) + tokens
  if (record === null || ms <= 0) return
  const tps = plausibleTpsOf(tokens / (ms / 1_000))
  if (tps !== null) record.tps = tps
}
```

**依据 5 · 源码核查**：[src/host/overviewAggregate.ts:91-139](https://github.com/bowenliang123/dsh-context/blob/23b0553382765e4c179158f56d5149b127601d32/src/host/overviewAggregate.ts#L91-L139)

按日期、组、归档条件及文本筛选汇总记录。

<details>
<summary>查看原文（49行）</summary>

```text
function dayPredicate(filters: Filters): (key: string) => boolean {
  if (filters.day !== null) return key => key === filters.day
  return key => dayInScope(key, filters.window)
}

function inGroup(row: HostRow, group: string | null): boolean {
  if (group === null) return true
  return group === UNGROUPED_KEY ? row.group === undefined : row.group === group
}

function hasTally(row: HostRow, pick: OverviewPick, admit: (key: string) => boolean): boolean {
  const days = row.activity?.days
  if (days === undefined) return false
  for (const key of Object.keys(days)) {
    if (admit(key) && days[key][pick.field]?.[pick.name] !== undefined) return true
  }
  return false
}

export function matches(row: HostRow, filters: Filters): boolean {
  if (filters.coverage !== 'all' && row.archived !== (filters.coverage === 'archived')) return false
  if (!inGroup(row, filters.group)) return false
  let inScope = row.session.updatedAt >= filters.window.start
    && (filters.window.end === null || row.session.updatedAt <= filters.window.end)
  if (!inScope) {
    const days = row.activity?.days
    if (days !== undefined) {
      for (const key of Object.keys(days)) {
        if (dayInScope(key, filters.window) && hasActivity(days[key])) {
          inScope = true
          break
        }
      }
    }
  }
  if (!inScope) return false
  if (filters.day !== null) {
    const entry = row.activity?.days[filters.day]
    if (entry === undefined || (entry.tokens <= 0 && entry.requests <= 0)) return false
  }
  if (filters.query !== '') {
    const inTitle = row.session.title.toLowerCase().includes(filters.query)
    const inCwd = row.session.cwd !== undefined && row.session.cwd.toLowerCase().includes(filters.query)
    const lastUser = row.session.timeline?.lastUser
    const inLastUser = typeof lastUser === 'string' && lastUser.toLowerCase().includes(filters.query)
    if (!inTitle && !inCwd && !inLastUser) return false
  }
  if (filters.pick !== null && !hasTally(row, filters.pick, dayPredicate(filters))) return false
  return true
```

</details>

**依据 6 · 源码核查**：[src/host/balance.ts:256-275](https://github.com/bowenliang123/dsh-context/blob/23b0553382765e4c179158f56d5149b127601d32/src/host/balance.ts#L256-L275)

宿主返回可分别为空的账号/API 两源。

<details>
<summary>查看原文（20行）</summary>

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
  })
}
```

</details>

#### 缺口

- 旧日志的字段覆盖、价格覆盖和账单对账差异未知。
  **影响**：适合筛查异常，无法据此核销费用或跨模型比较性能。
  **进一步探讨**：固定模型和任务，对照原始用量、计费报表和缺失字段。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 会话协作别名、日志读取与主动提示分别能承担什么判断？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

Fleet 入口接受当前会话上下文，宿主注册 Fleet 和历史通道，历史优先查活态再按会话标识打开持久历史。Agent 注入标签仍限制在四类来源。会话引用从 reference.label 取展示名，其他来源先取得 senderSessionId 或 senderId，正文中出现符合模式且不同于该 ID 的标记可优先作为显示名，否则按目录名、团队发送者名、成员名或目录标签回落。别名表按事件中的 childId 或 member.id 键入，最多 512 个键并裁剪名字，同一 ID 下的显示名可以更新。因此 Fleet 及组成视图的名字可以提示去找哪条记录，身份核对仍需原始发送者会话 ID 和事件序号；同名或不同标签无法单独支持归责。会话切换取消网络读取有益于客户端状态隔离，但仅凭这些局部 handler 无法推断共享部署路由的完整访问校验。提示词配置独立于图表，要求注入 systemPrompt 服务且能注册 section、读取段序，前缀和后缀按宿主关键段前后注册，空白文本返回空字符串，并关闭插值。因此需要纯观察时保留两项为空；配置非空会主动改变后续组装，应与观察问题分开复核。界面槽位或宿主服务缺失可降级，用户应验证实际出现的入口和所使用的宿主版本。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/index.ts:50-75](https://github.com/bowenliang123/dsh-context/blob/23b0553382765e4c179158f56d5149b127601d32/src/host/index.ts#L50-L75)

Fleet 及历史通道的宿主注册。

<details>
<summary>查看原文（26行）</summary>

```text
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
  }
  const attribution = createToolAttribution(ctx, harnessVersion)
  watchStepIdentity(ctx)
  const gate = createDetailGate(ctx)
  const bounds = resolveBounds(config)
  const shadow = new DetailShadow(ctx, historyBounds(bounds), coldReads, () => observeOf(ctx))
  watchDetailChannel(ctx, bounds, coldReads, gate, shadow, pricing)
  const deltaGate: DetailChannelGate = { ...gate, live: false }
  const ownerOf = attribution.ownerOf.bind(attribution)
  const coldStates = createColdTimelineStates(ctx, bounds, { coldReads, resolve: ownerOf })
  watchDeltaChannel(ctx, bounds, coldReads, deltaGate, shadow, ownerOf, coldStates)
  const detailStateOf = (id: string): Promise<TimelineState | null> => shadow.stateOf(id)
  watchFactsChannel(ctx, bounds, { gates: gate, coldStates, detailState: detailStateOf, cost: pricing })
  watchHistoryChannel(ctx, bounds, { coldReads, detailState: detailStateOf })
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:104-110](https://github.com/bowenliang123/dsh-context/blob/23b0553382765e4c179158f56d5149b127601d32/src/client/index.ts#L104-L110)

Fleet 标签挂载。

```text
  ctx.effect(() => watchFleetTab(
    ctx,
    settings,
    props => h(FleetView, props as unknown as Parameters<typeof FleetView>[0]),
    t,
    NS,
  ), 'dsh-context: fleet tab')
```

**依据 3 · 源码核查**：[src/host/foldInjections.ts:33-96](https://github.com/bowenliang123/dsh-context/blob/23b0553382765e4c179158f56d5149b127601d32/src/host/foldInjections.ts#L33-L96)

显示名可能来自引用标签、正文模式、目录或团队名称，发送者 ID 单独取得。

<details>
<summary>查看原文（64行）</summary>

```text
const AGENT_ALIASES_MAX = 512
const AGENT_SOURCE_KINDS: ReadonlySet<string> = new Set(['agent-message', 'subagent-settled', 'team-message', 'session-reference'])
const RELAY_AGENT = /^Agent (\S+) sent a message:/
const SETTLED_AGENT = /^Background subagent (\S+)/

export function agentNameOf(value: unknown): string | undefined {
  if (typeof value !== 'string') return undefined
  const trimmed = value.trim()
  if (trimmed === '') return undefined
  return trimmed.length > TALLY_NAME_CHARS_MAX ? trimmed.slice(0, TALLY_NAME_CHARS_MAX - 1) + '…' : trimmed
}

function textAgentOf(kind: string, content: unknown, summary: string | undefined): string | undefined {
  if (kind === 'subagent-settled') {
    const text = firstFullText(content)
    const match = SETTLED_AGENT.exec(text) ?? (summary === undefined ? null : SETTLED_AGENT.exec(summary))
    return match?.[1]
  }
  return kind === 'agent-message' ? RELAY_AGENT.exec(firstFullText(content))?.[1] : undefined
}

function referenceAgentOf(source: MessageSource): string | undefined {
  const references = Array.isArray(source.references) ? source.references : []
  const labels: string[] = []
  for (const reference of references) {
    const label = agentNameOf(reference?.label)
    if (label === undefined) continue
    if (typeof reference?.sessionId === 'string' && reference.sessionId === reference.label) continue
    labels.push(label)
  }
  if (labels.length === 0) return undefined
  return labels.length === 1 ? labels[0] : labels[0] + ' +' + String(labels.length - 1)
}

function senderIdOf(source: MessageSource): string | undefined {
  if (typeof source.senderSessionId === 'string' && source.senderSessionId !== '') return source.senderSessionId
  if (typeof source.senderId === 'string' && source.senderId !== '') return source.senderId
  return undefined
}

function agentAliasOf(state: TimelineState, id: string | undefined): AgentAlias | undefined {
  if (id === undefined) return undefined
  const agents = state.agents
  return agents !== undefined && Object.hasOwn(agents, id) ? agents[id] : undefined
}

export function agentOfInjection(source: MessageSource | null | undefined, content: unknown, state: TimelineState): string | undefined {
  if (source === undefined || source === null) return undefined
  const kind = typeof source.kind === 'string' ? source.kind : ''
  if (!AGENT_SOURCE_KINDS.has(kind)) return undefined
  if (kind === 'session-reference') return referenceAgentOf(source)
  const senderId = senderIdOf(source)
  const token = textAgentOf(kind, content, source.summary)
  if (token !== undefined && token !== senderId) return agentNameOf(token)
  const alias = agentAliasOf(state, senderId)
  const aliasName = agentNameOf(alias?.catalogName)
  if (aliasName !== undefined) return aliasName
  if (kind === 'team-message') {
    const sender = agentNameOf(source.senderName)
    if (sender !== undefined && sender !== senderId) return sender
  }
  const member = agentNameOf(alias?.memberName)
  if (member !== undefined) return member
  return agentNameOf(alias?.catalogLabel)
```

</details>

**依据 4 · 源码核查**：[src/host/foldInjections.ts:99-143](https://github.com/bowenliang123/dsh-context/blob/23b0553382765e4c179158f56d5149b127601d32/src/host/foldInjections.ts#L99-L143)

别名索引以 childId/member.id 为键，限制条目数且允许同键更新。

<details>
<summary>查看原文（45行）</summary>

```text
function agentAliasEvent(type: string, data: Record<string, unknown> | undefined): { id: string; alias: AgentAlias } | null {
  if (type === 'subagent/catalog') {
    const childId = data?.childId
    if (typeof childId !== 'string' || childId === '' || childId === '__proto__') return null
    const name = agentNameOf(data?.name)
    const label = agentNameOf(data?.label)
    if (name === undefined && label === undefined) return null
    return {
      id: childId,
      alias: {
        ...(name !== undefined ? { catalogName: name } : {}),
        ...(label !== undefined ? { catalogLabel: label } : {}),
      },
    }
  }
  const member = data?.member
  if (member === null || typeof member !== 'object') return null
  const record = member as { id?: unknown; name?: unknown }
  if (typeof record.id !== 'string' || record.id === '' || record.id === '__proto__') return null
  const name = agentNameOf(record.name)
  return name === undefined ? null : { id: record.id, alias: { memberName: name } }
}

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

**依据 5 · 源码核查**：[src/host/history.ts:271-309](https://github.com/bowenliang123/dsh-context/blob/23b0553382765e4c179158f56d5149b127601d32/src/host/history.ts#L271-L309)

冷读按会话标识读取持久或观察日志。

<details>
<summary>查看原文（39行）</summary>

```text
            const state = await live(wanted.sessionId)
            if (state !== null) return reply({ ok: true, value: pageValue(state, true, wanted) })
          }
          const persistence = c.get('sessionPersistence') as PersistenceLike | undefined
          const identity = serviceIdentityOf(persistence)
          const statRevision = await statRevisionOf(persistence, wanted.sessionId)
          if (statRevision === undefined) {
            const fresh = stateCache.get(wanted.sessionId, entry => entry.persistence === identity)
            if (fresh !== undefined && Date.now() - fresh.checkedAt < COLD_FRESH_MS) {
              return reply({ ok: true, value: pageValue(fresh.state, false, wanted, fresh) })
            }
          } else {
            const hit = stateCache.get(wanted.sessionId, entry => entry.persistence === identity && entry.statRevision === statRevision)
            if (hit !== undefined) {
              hit.checkedAt = Date.now()
              return reply({ ok: true, value: pageValue(hit.state, false, wanted, hit) })
            }
          }
          const value = await coldReads.admit(async () => {
            const durable = await readDurableEvents(persistence, wanted.sessionId)
            let events: SessionEvent[]
            let revision: string
            if (durable !== null) {
              events = durable
              revision = statRevision ?? coldCursorOf(durable)
            } else {
              if (observe === undefined) return null
              const observation = await observe(wanted.sessionId, { projectionMode: 'none' })
              const release = leaseOf(observation)
              try {
                const observed = asRecord(observation)?.events
                if (!Array.isArray(observed)) return null
                events = observed as SessionEvent[]
                revision = statRevision ?? revisionOf(observation) ?? coldCursorOf(events)
              } finally {
                release()
              }
            }
            const cached = stateCache.get(wanted.sessionId, entry => entry.persistence === identity
```

</details>

**依据 6 · 源码核查**：[src/host/promptInjection.ts:26-52](https://github.com/bowenliang123/dsh-context/blob/23b0553382765e4c179158f56d5149b127601d32/src/host/promptInjection.ts#L26-L52)

空白处理、服务能力检查、前后配置段和禁止插值。

<details>
<summary>查看原文（27行）</summary>

```text
function sectionText(read: () => string): (context: unknown) => string {
  return () => {
    const text = read()
    return text.trim().length === 0 ? '' : text
  }
}

const ORDER_CLEARANCE = 1000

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
```

</details>

#### 缺口

- 未核查共享部署的宿主认证和会话访问隔离。
  **影响**：无法据此建议有多方数据访问的团队部署。
  **进一步探讨**：以两个隔离用户的普通访问测试确认会话和聚合视图权限，并检查宿主访问策略。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 什么试用任务能检验定位价值，如何区分界面便利与可信归因？

**研究主题**：采用判断、新假设与验证、效果与总成本、贡献与相对优势

#### 完整回答

在个人测试 profile 选择有已知源事件的会话，用同一段长工具返回和一次替换比较手读日志与界面。合格结果是两种办法都能指到同一请求与源事件，并区分组成估算、计费数据和时间线派生速度。初次成本来自版本与配置核对，持续成本来自日志回放、汇总缓存及异常确认，均未测量。面板允许旧窗口的实现提示一个待验证设计：显示当前头部序号、可见窗口末端及数据来源，在缺失时明确提示哪部分仍旧。比较错误归因率和完成时间；若显式标记没有减少错配，或引入足以让常规定位反而更慢的额外操作，就放弃这个设计。试用时不改提示词，归因或权限说不清时停用并回到日志。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/components/contextPanel.tsx:73-105](https://github.com/bowenliang123/dsh-context/blob/23b0553382765e4c179158f56d5149b127601d32/src/client/components/contextPanel.tsx#L73-L105)

现有接收及回退逻辑提供可比较的错配条件。

<details>
<summary>查看原文（33行）</summary>

```text
function usePanelRecent(sessionId: string, series: PanelHeadRows): RecentFacts | null {
  const [state, setState] = useState<{ sessionId: string; seq: number; recent: RecentFacts } | null>(null)
  const seq = series.seq
  const needs = series.rows === null && sessionId !== '' && seq !== null
  useEffect(() => {
    if (!needs) return undefined
    const controller = new AbortController()
    const load = async (): Promise<void> => {
      for (let attempt = 0; attempt <= RETRIES; attempt += 1) {
        if (aborted(controller)) return
        const read = await readPanelRecent(sessionId, controller.signal).catch(() => null)
        if (aborted(controller)) return
        if (read !== null && read.requests !== null && read.requests.at(-1)?.seq === seq) {
          setState({ sessionId, seq, recent: { requests: read.requests, events: read.events } })
          return
        }
        if (attempt < RETRIES) await new Promise<void>((resolve) => { setTimeout(resolve, RETRY_MS) })
      }
      setState(current => ({
        sessionId,
        seq,
        recent: current !== null && current.sessionId === sessionId && current.seq < seq ? current.recent : EMPTY_RECENT,
      }))
    }
    void load()
    return () => {
      controller.abort()
    }
  }, [needs, sessionId, seq])
  if (series.rows !== null) return { requests: series.rows, events: series.events }
  if (!needs) return EMPTY_RECENT
  if (state === null || state.sessionId !== sessionId) return null
  return state.seq <= seq ? state.recent : null
```

</details>

**依据 2 · 源码核查**：[src/client/panelSeries.ts:59-85](https://github.com/bowenliang123/dsh-context/blob/23b0553382765e4c179158f56d5149b127601d32/src/client/panelSeries.ts#L59-L85)

基准与事件窗口决定差量读法。

<details>
<summary>查看原文（27行）</summary>

```text
function panelWindowOf(rows: readonly RequestRecord[]): PanelWindow | null {
  if (rows.length < 2) return null
  const start = Math.max(1, rows.length - PANEL_STEP_COUNT)
  return { baseline: rows[start - 1], shown: rows.slice(start) }
}

export function panelShownRowsOf(rows: readonly RequestRecord[]): RequestRecord[] {
  return panelWindowOf(rows)?.shown ?? []
}

export function panelStepsOf(rows: readonly RequestRecord[]): PanelStep[] {
  const window = panelWindowOf(rows)
  if (window === null) return []
  return preprocessTimeline([window.baseline, ...window.shown], true, null).requests
    .slice(1)
    .map(stepOf)
}

export function panelFlagsOf(
  rows: readonly RequestRecord[],
  events: readonly ContextEventRecord[],
): MilestoneGroup[] {
  const window = panelWindowOf(rows)
  if (window === null) return []
  const from = window.baseline.seq
  return milestonesOf(window.shown, events.filter(event => event.seq > from), 'step')
    .filter(group => group.anchor === 'boundary')
```

</details>

**依据 3 · 源码核查**：[src/host/history.ts:288-326](https://github.com/bowenliang123/dsh-context/blob/23b0553382765e4c179158f56d5149b127601d32/src/host/history.ts#L288-L326)

定位详细记录可能需要持久读、缓存或观察回放。

<details>
<summary>查看原文（39行）</summary>

```text
          }
          const value = await coldReads.admit(async () => {
            const durable = await readDurableEvents(persistence, wanted.sessionId)
            let events: SessionEvent[]
            let revision: string
            if (durable !== null) {
              events = durable
              revision = statRevision ?? coldCursorOf(durable)
            } else {
              if (observe === undefined) return null
              const observation = await observe(wanted.sessionId, { projectionMode: 'none' })
              const release = leaseOf(observation)
              try {
                const observed = asRecord(observation)?.events
                if (!Array.isArray(observed)) return null
                events = observed as SessionEvent[]
                revision = statRevision ?? revisionOf(observation) ?? coldCursorOf(events)
              } finally {
                release()
              }
            }
            const cached = stateCache.get(wanted.sessionId, entry => entry.persistence === identity
              && (statRevision === undefined ? entry.revision === revision : entry.statRevision === statRevision))
            if (cached !== undefined) {
              cached.checkedAt = Date.now()
              return pageValue(cached.state, false, wanted, cached)
            }
            const state = compactHistoryState((await foldLog(events, historyBounds(bounds))).state)
            const entry: ColdState = {
              persistence: identity,
              revision,
              ...(statRevision === undefined ? {} : { statRevision }),
              state,
              checkedAt: Date.now(),
            }
            stateCache.set(wanted.sessionId, entry)
            return pageValue(state, false, wanted, entry)
          })
          return reply({ ok: true, value: value ?? null })
```

</details>

#### 缺口

- 无同场景对照的归因错误率、覆盖率及耗时。
  **影响**：试用判断仅适用于可重复复核的个人任务，不能推广到团队采用。
  **进一步探讨**：对同一已知日志轮换使用原生日志和图表，记录正确源事件、耗时、缺失及退出。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
