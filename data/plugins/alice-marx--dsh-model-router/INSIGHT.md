# DSH Bot · 模型路由

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[5e204f1](https://github.com/Alice-Marx/dsh-model-router/tree/5e204f171f55a9212755b211a8136fe491e14b70)

<!-- BEGIN META -->
[![GitHub ★ 1,037](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C037&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Alice-Marx/dsh-model-router) [![npm 30d 11,614](https://img.shields.io/static/v1?label=npm+30d&message=11%2C614&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@ljwei-stak/dsh-model-route-bot) [![最新发布 2026-12-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@ljwei-stak/dsh-model-route-bot)
<!-- END META -->

> **功能**：在 DSH 规划模型路线、分派 Bot 任务并追踪执行状态，提供预算检查与回执记录。

> **亮点**：使用任务号关联依赖、尝试与验收要求，既有依赖已解除时可把有条件的旧尝试恢复为待执行。模型估价与执行回执可独立回查。[Q02](#research-q02) [Q03](#research-q03)

> **主要限制**：未确认回执、等待预算及验收条款都是中间信息；恢复的任务还须检查实际产物，厂商账单也需单独核对。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 根包与独立 Router 各适于什么？](#detail-section-11)
  - [Q02 · 计划、着手与收费证明如何分开？](#detail-section-12)
  - [Q03 · 恢复依赖与查看验收怎样避免误判完成？](#detail-section-13)
  - [Q04 · 例行任务目录损坏或文件替换失败时保留什么？](#detail-section-14)
  - [Q05 · 什么条件下值得用来代替手工分派？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有 DSH 模型配置的团队可拆分一份无敏方案，在工作台比较候选模型和费用，再跟踪每项任务的执行与验收。

人工方案通常要分别选模型、记录子任务依赖与检查已完成证据，价格、终态和重试信息分布在各端。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 计划与模型目录 | 比较已登记候选 | 凭据与网络需独立验证 |
| 预算和回执 | 查请求与计费状态 | 未收回执未知 |
| Bot 任务检查 | 追尝试、依赖和验收标准 | 按属主与会话权限 |
| 例行任务状态保存 | 记录运行和处理错误 | 损坏时保留原件 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 与 Node | 宿主必需 | 注册路由与工作区 | 改用人工流程 |
| 已配置模型及可用权限 | 执行需要 | 完成只读评审 | 模型目录显示不保证请求可发 |
| 已知价格及测试预算 | 费用控制需要 | 显示可比估计 | 未知价格须保留 |
| 获取许可的工作区与会话 | 完整 Bot 需要 | 追踪实际任务 | 缺权限时不开放链接 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 负责人核对宿主与模型 | 路线和权限清楚 |
| 规划 | 按无敏方案拆两项评审 | 预算与验收条件可见 |
| 验收 | 对照任务尝试、产物与账单 | 不把等待和回执缺失当完成 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主、模型与本地状态 | 配置身份和权限 | 耗时未测 |
| 持续 | 模型请求与状态存储 | 核对预算和产物 | 实收未知 |
| 恢复 | 运行状态及人工查账 | 核对重试和回执 | 费用不明确时暂停 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 计划和分派 | 模型候选与验收条款可查 | 净节时 |
| 依赖恢复 | 原尝试可有条件恢复 | 并发恢复和工作结果 |
| 费用 | 估算、预占和未知回执可区分 | 服务商实收 |

> **思考**：未确认回执、等待预算及验收条款都是中间信息；恢复的任务还须检查实际产物，厂商账单也需单独核对。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：使用任务号关联依赖、尝试与验收要求，既有依赖已解除时可把有条件的旧尝试恢复为待执行。模型估价与执行回执可独立回查。[Q02](#research-q02) [Q03](#research-q03)

依赖恢复限已知未开始的尝试，任务视图再核查会话权限。账本损坏报错并保留原件，文件改名仅短暂重试同一份完成数据。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-5"></a>

### 1.4 主要限制

未确认回执、等待预算及验收条款都是中间信息；恢复的任务还须检查实际产物，厂商账单也需单独核对。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先看规划与估价，用非敏任务在人工流程中对照验收；遇到不清晰的权限、费用或回执时暂停派发。[Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持根包接线、依赖恢复和预算记录边界；不把流程状态当真实执行成绩或费用。

- 已检查：作者 README、包清单、源码路径 .dsh-plugin/index.mjs、apps/integration-client/index.jsx、packages/model-router-plugin/package.json、README.zh.md、.dsh-plugin/router-core.mjs、.dsh-plugin/shared/router-planning.mjs、.dsh-plugin/shared/execution-lifecycle.mjs、packages/orchestration/src/task-journal.mjs、packages/orchestration/src/bot-routing-runtime.mjs、packages/orchestration/src/task-product.mjs、packages/orchestration/src/product-composition.mjs、packages/orchestration/src/bot-routine-store.mjs、packages/orchestration/src/atomic-file-replace.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包的路由、普通评审、任务与账本代表路径源码检查。未运行模型、远程电脑、真实宿主或厂商支付。
- 下一步：在有权的 DSH 测试环境用同一两阶段无敏评审对照手工，核对失败、恢复及真实费用的证据。

**分析版本**

- **仓库**：[Alice-Marx/dsh-model-router](https://github.com/Alice-Marx/dsh-model-router)
- **版本号**：0.86.0（[固定提交 5e204f1](https://github.com/Alice-Marx/dsh-model-router/tree/5e204f171f55a9212755b211a8136fe491e14b70)）
- **版本日期**：2026-12-09（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

把依赖恢复、验收条款和可查看的执行会话放进一个任务视图，可能减少误报完成与重复派发。用同等任务的合格率、重复请求和人工成本对照。[Q05](#research-q05)

在有权的 DSH 测试环境用同一两阶段无敏评审对照手工，核对失败、恢复及真实费用的证据。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 414 | 73239 | 61288 | 8842 | — |
| .js | source | 36 | 24693 | 20955 | 2873 | — |
| .jsx | source | 49 | 10444 | 9418 | 648 | — |
| .md | source | 22 | 2122 | — | — | 37192 |
| .js | test | 1 | 84 | 75 | 5 | — |
| .ts | source | 22 | 3090 | 2482 | 533 | — |
| .mjs | test | 257 | 40081 | 35846 | 2070 | — |
| .jsx | example | 12 | 805 | 733 | 54 | — |
| .mjs | example | 15 | 2008 | 1605 | 335 | — |
| .md | example | 1 | 5 | — | — | 55 |

</details>

**活跃度**

[![Issue 未关闭 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=9&color=737b86&logo=github)](https://github.com/Alice-Marx/dsh-model-router/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/Alice-Marx/dsh-model-router/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Alice-Marx/dsh-model-router/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：以一项拆分评审为例，团队何时可以在完整 Bot 内规划、派发、回看验收和核对费用，什么状态仍需人工确认？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 根包与独立 Router 各适于什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

根包是完整 Bot 产品，宿主入口把 Bot 运行时作为额外产品挂接到公共路由核心。浏览器端同时运行上游 Bot UI 和路由工作台，在宿主主面板再注册工作区页面。独立子包从 router-only 入口起步，不加载这个完整的产品钩子。只需要在同一份方案上比较已配置模型的用户，能够在原宿主页面用路由工具观察分配与估价。有多个配置好的 Bot 并要追踪各自任务、权限和会话进度时，完整包给出持久任务视图。作者说明两包使用同一配置空间，建议每个 profile 安装一种；保留状态来自设计声明，现场迁移仍需备份及复核。相对于手工在对话间分派与追踪，这里的可辨增量是计划和任务尝试记录能合起来查询。

#### 证据与依据

**依据 1 · 源码核查**：[.dsh-plugin/index.mjs:1-9](https://github.com/Alice-Marx/dsh-model-router/blob/5e204f171f55a9212755b211a8136fe491e14b70/.dsh-plugin/index.mjs#L1-L9)

宿主把完整产品注入共享路由入口。

```text
/** Full Bot + routing plugin; package: @ljwei-stak/dsh-model-route-bot. */
import { apply as applyRouter, createRouterConfig, inject as routerInject } from './router-core.mjs'
import * as product from './bot-product.mjs'

export * from './router-core.mjs'
// Preserve the existing Cordis ID and storage namespace across the package rename.
export const inject = [...new Set([...product.inject, ...routerInject])]
export const Config = createRouterConfig(product.configFields)
export function apply(ctx, config = {}) { return applyRouter(ctx, config, product) }
```

**依据 2 · 源码核查**：[apps/integration-client/index.jsx:70-83](https://github.com/Alice-Marx/dsh-model-router/blob/5e204f171f55a9212755b211a8136fe491e14b70/apps/integration-client/index.jsx#L70-L83)

浏览器同一入口挂载工作台与 Bot 页面。

<details>
<summary>查看原文（14行）</summary>

```text
  }, 'bot-product: styles')
  applyDs(dsContext)
  const disposeMr = await applyMr(ctx)
  ctx.effect(() => ctx.slots.inject('main', () => ctx.slots.register({ name: 'main', key: INDEPENDENT_CHAT_PANEL,
    inject: () => ({ productApi: api, openPanel, openSession: id => ctx.uiWorkspace.openSession(id) }),
  }, IndependentChatPage)), 'bot-product: independent chat')
  for (const [section, key] of Object.entries(PRODUCT_PANELS)) {
    ctx.effect(() => ctx.slots.inject('main', () => ctx.slots.register({ name: 'main', key,
      inject: () => ({ section, productApi: api, openPanel, inboxTeam,
        openSession: id => ctx.uiWorkspace.openSession(id),
      }),
    }, ProductPage)), `bot-product: ${section}`)
  }
  return disposeMr
```

</details>

**依据 3 · 源码核查**：[packages/model-router-plugin/package.json:10-20](https://github.com/Alice-Marx/dsh-model-router/blob/5e204f171f55a9212755b211a8136fe491e14b70/packages/model-router-plugin/package.json#L10-L20)

独立包的产品界限和入口。

<details>
<summary>查看原文（11行）</summary>

```text
  "engines": {
    "node": ">=22.19"
  },
  "description": "Model routing workbench for DeepSeek Harness; does not include DS Bot",
  "main": "./.dsh-plugin/router-only.mjs",
  "exports": {
    ".": "./.dsh-plugin/router-only.mjs",
    "./client": "./.dsh-plugin/client.js",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./package.json": "./package.json"
  },
```

</details>

**依据 4 · 作者声明**：[README.zh.md:27-34](https://github.com/Alice-Marx/dsh-model-router/blob/5e204f171f55a9212755b211a8136fe491e14b70/README.zh.md#L27-L34)

作者描述单 profile 单版本与配置关系。

```text
## 选择适合的工作区

| 版本 | 在「插件 → 添加插件」中输入 | 安装内容 |
| --- | --- | --- |
| **DSH Bot + 模型路由** | `@ljwei-stak/dsh-model-route-bot` | 完整 Bot 工作区、模型路由工作台、Bot 分工、远程电脑、私有资料库与例行任务。 |
| **模型路由** | `@ljwei-stak/dsh-model-router` | 在 Harness 原有界面增加「模型路由」入口，提供路线规划、工具、执行与核算，不安装 DS Bot。 |

同一个 Harness profile **选择一种版本**。两者共用路由配置；切换时，在插件管理中移除原包入口，再在同一 profile 添加另一个版本，保留数据目录并沿用已配置的 Bot home。[纯路由版本操作说明](packages/model-router-plugin/README.zh.md)。
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 计划、着手与收费证明如何分开？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

已配置路线来自 DSH 模型目录，目录只能给出已登记的 provider/model。计划根据候选与任务类别构造单路线或依赖工作包，按价格计算估值；目录可见不证明已具备有效的凭据、权限或网络连接。用户开始执行时，会用当时持久状态重新比较预算，超过策略时暂停等待明确确认；随后执行生命周期写入包的开始检查点及预算约束，检查点不能写入就不继续调度这个包。

要区分任务估计、已预占额度、已尝试执行和实际厂商账单。在任务尚未获得回执时，检查点保留待回执状态并用 null 表示未知费用，不能按 0 或有余额处理。模型分配解释与本地执行记录可以帮助查找差异，仍需凭服务商账单验收最终费用。

#### 证据与依据

**依据 1 · 源码核查**：[.dsh-plugin/router-core.mjs:305-328](https://github.com/Alice-Marx/dsh-model-router/blob/5e204f171f55a9212755b211a8136fe491e14b70/.dsh-plugin/router-core.mjs#L305-L328)

目录和计划的两个工具区分已登记与有效可用。

<details>
<summary>查看原文（24行）</summary>

```text
  product?.provideLibraries?.(ctx, config, { stateFile: routerStateStore().file, defineTool, registerPolicyTool, JSON_OUTPUT, jsonValue })
  registerOfficialToolModels(ctx, config, assertInstallPreferences)
  registerPolicyTool(ctx, config, defineTool({
    name: 'model_router_routes',
    description: 'List provider/model routes registered in the official DeepSeek Harness model directory. Credential and network availability are not verified. No API keys or endpoints are returned.',
    parameters: {},
    output: JSON_OUTPUT,
    async execute(_args, exec) {
      const routes = await discoverConfiguredRoutes(ctx, exec.signal)
      return jsonValue({ routes, count: routes.length, availabilityNotice: '目录记录不证明账号凭据和网络当前可用。' })
    },
  }))
  registerPolicyTool(ctx, config, defineTool({
    name: 'model_router_plan',
    description: 'Analyze task difficulty, recommend only configured Harness model routes, and optionally split compound work into dependent packages. Cost estimates require user-supplied USD prices for the exact routes.',
    parameters: {
      task: { type: 'string', required: true, description: 'Task to analyze.' },
      mode: { type: 'string', enum: ['single', 'team'], description: 'Use team to produce Agent Teams work packages.' },
      budgetUsd: { type: 'number', description: 'Optional local estimated cost ceiling in USD.' },
    },
    output: JSON_OUTPUT,
    async execute(args, exec) {
      return jsonValue(await createRoutePlan(ctx, args.task, config, { mode: args.mode, budgetUsd: args.budgetUsd, signal: exec.signal }))
    },
```

</details>

**依据 2 · 源码核查**：[.dsh-plugin/shared/router-planning.mjs:530-561](https://github.com/Alice-Marx/dsh-model-router/blob/5e204f171f55a9212755b211a8136fe491e14b70/.dsh-plugin/shared/router-planning.mjs#L530-L561)

真实执行重算预算、等待确认并准备持久生命周期。

<details>
<summary>查看原文（32行）</summary>

```text
export async function executeConfiguredAssignment(ctx, task, config = {}, options = {}) {
  const { taskText, direct, plan, budget: previewBudget, routes, preset } = options.preparedAssignment ?? await planAssignment(ctx, task, config, options)
  const billing = await billingContext(config, options)
  attachPlanAccounting(plan, taskText, routes, accountingContext(billing, routes))
  const budget = { ...previewBudget, ...budgetFor(config, await savedState(), plan.accounting.apiEstimatedCostUsd, { apiExposure: plan.accounting.apiExposure }) }
  if (plan.accounting.apiExposure && previewBudget.exceeded === 'run') Object.assign(budget, { exceeded: 'run', message: previewBudget.message })
  if (budget.exceeded && options.confirmOverBudget !== true) {
    return {
      plan, execution: null, paused: true,
      budget: { ...budget, paused: true,
        message: `${budget.message} 已暂停执行：${direct ? '指定模型无法自动降级。' : budget.action === 'pause' ? '设置为超预算时暂停。' : '降级后仍超出预算。'}请向用户确认后，以 confirmOverBudget: true 重新调用。` },
    }
  }
  const finished = []
  const hooks = executionHooks(ctx, { ...options, onPackage: async result => {
    finished.push(result)
    if (typeof options.onPackage === 'function') await options.onPackage(result)
  } })
  const limit = boundedInteger(valueOf(config, 'maxConsultOutputChars', 12_000), 12_000, 500, 50_000)
  const startedAt = Date.now()
  const runId = options[WORKBENCH_RUN_ID] ?? randomUUID()
  const makeRecord = execution => buildRunRecord({ id: runId, createdAt: startedAt, finishedAt: Date.now(),
    task: taskText, plan, execution, preset: plan.preset ?? preset, workspace: options.workspace ?? '',
    pricingFor: item => routePricing(routes, item), billingFor: billingForResult,
    budget: { estimateUsd: budget.estimateUsd, exceeded: budget.exceeded, downgraded: budget.downgraded === true,
      confirmed: options.confirmOverBudget === true } })
  const lifecycle = await beginExecutionLifecycle({ state: routerStateStore(),
    packageEstimates: packageEstimates(plan, taskText), settings: budgetSettings(config),
    managedExecution: options.managedExecution,
    confirmOverBudget: options.confirmOverBudget === true,
    buildRun: ({ status, results }) => makeRecord({ status, packages: results }) })
  if (!lifecycle.accepted) return { plan, execution: null, paused: true, budget: pausedExecutionBudget(lifecycle) }
```

</details>

**依据 3 · 源码核查**：[.dsh-plugin/shared/execution-lifecycle.mjs:16-37](https://github.com/Alice-Marx/dsh-model-router/blob/5e204f171f55a9212755b211a8136fe491e14b70/.dsh-plugin/shared/execution-lifecycle.mjs#L16-L37)

未收到回执记录 null 费用和未完成检查点。

<details>
<summary>查看原文（22行）</summary>

```text
  const started = new Map(), results = new Map(), completed = new Set()
  const estimates = new Map(packageEstimates.map(item => [item.id, { estimatedCostUsd: item.estimatedCostUsd ?? item.estimatedCost ?? null, billing: item.billing ?? 'api' }]))
  let workspace = {}, poisoned = null, closed = false
  const current = (status = 'running') => {
    const receipts = [...started].map(([id, item]) => results.get(id) ?? {
      ...item, id, ok: false, notStarted: true, answer: '', channel: item.channel ?? null,
    })
    for (const [id, result] of results) if (!started.has(id)) receipts.push(result)
    const run = managed.stamp(buildRun({ status, results: receipts, workspace }))
    funding?.stamp(run)
    if (status === 'running' || status === 'interrupted') {
      run.status = status
      if (status === 'running') run.finishedAt = null
      for (const item of run.packages ?? []) {
        if (!started.has(item.id) || completed.has(item.id)) continue
        item.status = 'running'; item.inFlight = true
        if (!results.has(item.id) || results.get(item.id)?.notStarted) item.billing = estimates.get(item.id)?.billing ?? 'api'
        if (!results.has(item.id)) Object.assign(item, { ran: false, costUsd: null, costSource: 'pending-receipt' })
      }
    }
    run.checkpoint = { at: Date.now(), completedIds: [...completed], startedIds: [...started.keys()] }
    return run
```

</details>

**依据 4 · 源码核查**：[.dsh-plugin/shared/execution-lifecycle.mjs:76-89](https://github.com/Alice-Marx/dsh-model-router/blob/5e204f171f55a9212755b211a8136fe491e14b70/.dsh-plugin/shared/execution-lifecycle.mjs#L76-L89)

包开始与检查预算绑定，拒绝时恢复前一内存状态。

<details>
<summary>查看原文（14行）</summary>

```text
    reservationFor: id => estimates.get(id),
    activePackageId: () => [...started.keys()].findLast(id => !completed.has(id)),
    async onCheckpointStart(item) {
      const previous = started.get(item.id)
      const alreadyStarted = started.has(item.id)
      started.set(item.id, item)
      const changed = await required(() => manager.checkpointExecution({ ...identity, run: current(),
        completedIds: [...completed], startedIds: [...started.keys()], checkBudget: true, ...settings, confirmOverBudget }))
      if (changed.accepted === false) {
        if (alreadyStarted) started.set(item.id, previous)
        else started.delete(item.id)
        rejectBudget(changed)
      }
    },
```

</details>

#### 缺口

- 实际服务商用量和退费未对账
  **影响**：不能承诺费用控制等于实际扣费
  **进一步探讨**：在已经授权的低额度测试账号用同一任务比较本地回执与账单

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 恢复依赖与查看验收怎样避免误判完成？

**研究主题**：功能与机制、工程质量与复用、贡献与相对优势

#### 完整回答

新版日志会在上游成功后检查那些从未开始、因依赖失败而被阻塞的工作包，要求计划未取消、尚未过时且所有上游成功。符合条件的记录只把旧尝试改回就绪并复用其操作号，不复制此前已调度的尝试。计划整体状态也重新按成员聚合，因此上游失败后显式重试可以让先前停止的计划再次进入等待。启动、恢复和完成仍是不同状态，阻塞意图不会自动表示执行成功。

Bot 收到派发消息时，会把工作包验收标准附到普通任务说明中。任务检查视图读取尝试、依赖、验收要求与时间线，只有会话归属通过时才展示可跳转会话。这个做法让评审人可以用共同任务标识追踪提交，但验收清单仍是预期而非产物；须查看任务回执和逐条实证。

#### 证据与依据

**依据 1 · 源码核查**：[packages/orchestration/src/task-journal.mjs:210-231](https://github.com/Alice-Marx/dsh-model-router/blob/5e204f171f55a9212755b211a8136fe491e14b70/packages/orchestration/src/task-journal.mjs#L210-L231)

未开始、未取消、时限和上游条件约束恢复，复用原尝试。

<details>
<summary>查看原文（22行）</summary>

```text
  function resumeDependencyBlockedTasks(now, upstreamPackageId = null) {
    // A dependency-blocked attempt was never dispatched. Keep its original identity.
    const rows = stmt(`SELECT t.id AS task_id,p.id AS package_id,a.id AS attempt_id,o.id AS operation_id
      FROM task_plan_packages m
      JOIN task_plans plan ON plan.id=m.plan_id
      JOIN tasks t ON t.id=m.task_id
      JOIN packages p ON p.id=m.package_id
      JOIN attempts a ON a.id=p.current_attempt
      JOIN operations o ON o.attempt_id=a.id
      WHERE plan.cancel_requested=0 AND t.deadline_ms>? AND t.state='blocked'
        AND a.started_ms IS NULL AND a.generation IS NULL AND o.started_ms IS NULL
        AND json_extract(a.result,'$.code')='DEPENDENCY_FAILED'
        AND (? IS NULL OR p.id IN (SELECT package_id FROM task_package_deps WHERE depends_on=?))
        AND NOT EXISTS(SELECT 1 FROM task_package_deps d JOIN packages parent ON parent.id=d.depends_on
          WHERE d.package_id=p.id AND parent.state!='succeeded')`).all(now,upstreamPackageId,upstreamPackageId)
    for (const row of rows) {
      stmt("UPDATE tasks SET state='ready',updated_ms=? WHERE id=?").run(now,row.task_id)
      stmt("UPDATE packages SET state='ready' WHERE id=?").run(row.package_id)
      stmt("UPDATE attempts SET state='ready',finished_ms=NULL,result=NULL WHERE id=?").run(row.attempt_id)
      stmt("UPDATE operations SET state='queued',finished_ms=NULL WHERE id=?").run(row.operation_id)
      event(row.task_id,row.attempt_id,'queued',now,{operationId:row.operation_id,code:'DEPENDENCIES_RESOLVED'})
    }
```

</details>

**依据 2 · 源码核查**：[packages/orchestration/src/task-journal.mjs:234-251](https://github.com/Alice-Marx/dsh-model-router/blob/5e204f171f55a9212755b211a8136fe491e14b70/packages/orchestration/src/task-journal.mjs#L234-L251)

重新聚合含已结束但成员变化的计划。

<details>
<summary>查看原文（18行）</summary>

```text
  const refreshPlans=(retriedTaskId = null)=>{
    let blocked
    do{
      blocked=stmt("SELECT t.id,MAX(parent_task.updated_ms) AS updated_ms FROM tasks t JOIN packages p ON p.task_id=t.id JOIN attempts a ON a.id=p.current_attempt JOIN task_package_deps d ON d.package_id=p.id JOIN packages parent ON parent.id=d.depends_on JOIN tasks parent_task ON parent_task.id=parent.task_id WHERE t.state='ready' AND a.started_ms IS NULL AND parent.state IN ('failed','cancelled','blocked','skipped') GROUP BY t.id").all()
      for(const row of blocked){const a=latest(row.id);updateAll(row.id,a,'blocked',row.updated_ms,{code:'DEPENDENCY_FAILED',notStarted:true});event(row.id,a.id,'dependency-blocked',row.updated_ms,{code:'DEPENDENCY_FAILED'})}
    }while(blocked.length)
    // Refresh live plans and settled plans with a changed member. A retry can
    // reopen a settled plan within the same clock tick, so include it explicitly.
    const candidates=stmt(`SELECT p.id,p.state,p.cancel_requested,p.updated_ms FROM task_plans p
      WHERE p.state NOT IN ('succeeded','cancelled','failed')
        OR (p.cancel_requested=1 AND p.state NOT IN ('cancelling','cancelled'))
        OR EXISTS(SELECT 1 FROM task_plan_packages m JOIN tasks t ON t.id=m.task_id WHERE m.plan_id=p.id AND (t.updated_ms>p.updated_ms OR t.id=?))`).all(retriedTaskId)
    for(const plan of candidates){
      const rows=stmt('SELECT t.state,t.updated_ms FROM task_plan_packages m JOIN tasks t ON t.id=m.task_id WHERE m.plan_id=?').all(plan.id)
      const states=rows.map(row=>row.state),pending=states.some(state=>['ready','admitting','running','cancelling','waiting-budget','needs-reconciliation'].includes(state))
      const state=plan.cancel_requested?(pending?'cancelling':'cancelled'):
        states.includes('needs-reconciliation')?'needs-reconciliation':states.includes('cancelling')?'cancelling':states.includes('running')?'running':
        states.includes('admitting')?'admitting':states.includes('ready')?'ready':states.includes('waiting-budget')?'waiting-budget':states.every(value=>value==='succeeded')?'succeeded':'failed'
```

</details>

**依据 3 · 源码核查**：[packages/orchestration/src/bot-routing-runtime.mjs:307-312](https://github.com/Alice-Marx/dsh-model-router/blob/5e204f171f55a9212755b211a8136fe491e14b70/packages/orchestration/src/bot-routing-runtime.mjs#L307-L312)

真实派发消息中携带验收条款。

```text
      const acceptance = context.acceptance?.length
        ? '\n\n验收标准。交付时逐项说明结果与证据。\n' + context.acceptance.map((item, index) => (index + 1) + '. ' + item).join('\n')
        : ''
      const message = createUserMessage({ content: [{ type: 'text', text: `[Assigned workspace: machineId=${workspace.machineId}, rootId=${workspace.rootId}. Use your committed permissions for this task.]\n${context.input.task}${acceptance}` }], source: { kind: 'bot', form: 'relay', role: 'routed-task', exchangeId: reference.runId, senderName: 'Task router', routedTask: reference.marker } })
      entry.dispatched = true
      agent.followup(message)
```

**依据 4 · 源码核查**：[packages/orchestration/src/task-product.mjs:63-85](https://github.com/Alice-Marx/dsh-model-router/blob/5e204f171f55a9212755b211a8136fe491e14b70/packages/orchestration/src/task-product.mjs#L63-L85)

任务视图按权限返回尝试、历史和期待验收。

<details>
<summary>查看原文（23行）</summary>

```text
/** The service checks the Bot's committed task/read grant and the task's owner first. */
export function inspectProductTask({ service, journal, subject, taskId, canOpenSession }) {
  const task = service.get(subject, { taskId })
  const history = journal.timeline(task.ownerBotId, task.taskId)
  const sessions = canOpenSession ? journal.botTurnSessions(task.ownerBotId, task.taskId) : null
  const attempts = task.attempts.map(row => {
    const sessionId = sessions?.get(row.id)
    return { attemptId: row.id, number: row.number, state: row.state,
      operationId: row.operation_id, startedAt: row.started_ms, finishedAt: row.finished_ms,
      ...(sessionId && canOpenSession(sessionId) ? { sessionId } : {}) }
  })
  const byId = new Map(attempts.map(row => [row.attemptId, row]))
  const acceptance = task.planId ? journal.planAcceptance(task.ownerBotId, task.taskId) : []
  const dependencies = task.planId ? journal.planDependencies(task.ownerBotId, task.taskId) : []
  return { task: projectProductTask(task), attempts,
    ...(acceptance.length ? { acceptance } : {}), ...(dependencies.length ? { dependencies } : {}), timeline: {
    total: history.total, truncated: history.truncated,
    items: history.items.map(row => {
      const detail = JSON.parse(row.detail), attempt = byId.get(row.attempt_id)
      return { seq: row.seq, kind: row.kind, at: row.at_ms, attemptId: row.attempt_id,
        attemptNumber: attempt?.number ?? null, operationId: attempt?.operationId ?? null,
        outcome: ['ready', 'running', 'succeeded', 'failed', 'cancelled', 'blocked', 'skipped', 'waiting-budget', 'needs-reconciliation', 'unknown'].includes(detail.outcome) ? detail.outcome : null,
        code: code(detail.code) }
```

</details>

**依据 5 · 源码核查**：[packages/orchestration/src/product-composition.mjs:1574-1581](https://github.com/Alice-Marx/dsh-model-router/blob/5e204f171f55a9212755b211a8136fe491e14b70/packages/orchestration/src/product-composition.mjs#L1574-L1581)

任务检查只对属主开放；会话链接需要单独匹配。

```text
            'task.inspect': ownerOnly(payload => {
              const subject = taskOwner(payload)
              const canOpenSession = sessionId => {
                try { return directory.forSession(sessionId) === subject } catch { return false }
              }
              return inspectProductTask({ service: taskService, journal, subject, taskId: payload?.taskId, canOpenSession })
            }),
            // Bot routing turns a preview into a real package: the decision names the Bot, the
```

#### 缺口

- 多次重试、掉线和跨会话恢复未实际核验
  **影响**：不能保证所有现场尝试均正确聚合
  **进一步探讨**：用人工可验的两阶段普通评审复核任务号和回执

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 例行任务目录损坏或文件替换失败时保留什么？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

例行任务定义和执行记录分别保存在目录与执行账本。新实现只把文件不存在视作空状态；已有文件格式或读入错误会报损坏并保留原始材料。执行账本还校验已知状态及证据列表，未知执行不因记录不可读被视作没有执行。写入先在同目录生成独占的临时文件再改名，暂态共享错误只重试同一份临时数据的改名，后续再失败就保留错误并清理临时文件。这改善了受共享锁影响时的落盘完整性，不能从一次改名推断多进程并发事务或被控端效果。涉及实际运行时，绑定和接收端状态仍需对账，账本损坏时不能按空计划重放。

#### 证据与依据

**依据 1 · 源码核查**：[packages/orchestration/src/bot-routine-store.mjs:26-43](https://github.com/Alice-Marx/dsh-model-router/blob/5e204f171f55a9212755b211a8136fe491e14b70/packages/orchestration/src/bot-routine-store.mjs#L26-L43)

定义仅在不存在时建立空视图，损坏则拒绝并保留。

<details>
<summary>查看原文（18行）</summary>

```text
export function createBotRoutineStore({ dir, now = Date.now, file = null } = {}) {
  if (typeof dir !== 'string' || dir === '') throw new TypeError('ROUTINE_STORE_REQUIRE_DIR')
  const path = file ?? join(dir, 'routines.json')
  const executionsFile = join(dir, 'routine-executions.json')

  const read = () => {
    let parsed
    try {
      parsed = JSON.parse(readFileSync(path, 'utf8'))
    } catch (error) {
      if (error?.code === 'ENOENT') return empty()
      fail('ROUTINE_STORE_CORRUPT', '例行任务目录无法读取，已保留原始文件。')
    }
    if (!parsed || parsed.schemaVersion !== BOT_ROUTINE_SCHEMA || !parsed.bots || typeof parsed.bots !== 'object'
      || Array.isArray(parsed.bots) || !Object.values(parsed.bots).every(Array.isArray)) {
      fail('ROUTINE_STORE_CORRUPT', '例行任务目录格式无法识别，已保留原始文件。')
    }
    return parsed
```

</details>

**依据 2 · 源码核查**：[packages/orchestration/src/bot-routine-store.mjs:51-65](https://github.com/Alice-Marx/dsh-model-router/blob/5e204f171f55a9212755b211a8136fe491e14b70/packages/orchestration/src/bot-routine-store.mjs#L51-L65)

执行记录的状态与证据校验，不自动修为空。

<details>
<summary>查看原文（15行）</summary>

```text
  // Execution uncertainty is authority, unlike an optional routine draft. Never repair this
  // journal as empty: doing so could repeat inputs which the remote computer already applied.
  const readRuns = () => {
    let state
    try { state = JSON.parse(readFileSync(executionsFile, 'utf8')) }
    catch (error) {
      if (error?.code === 'ENOENT') return empty()
      fail('ROUTINE_RUN_STORE_CORRUPT')
    }
    if (!state || state.schemaVersion !== 1 || !state.bots || Array.isArray(state.bots) || typeof state.bots !== 'object') fail('ROUTINE_RUN_STORE_CORRUPT')
    for (const [botId, rows] of Object.entries(state.bots)) {
      if (!BOT_ID.test(botId) || !Array.isArray(rows) || rows.some(row => !row || !BOT_ID.test(row.runId ?? '') || !Array.isArray(row.evidence)
        || !['running', 'succeeded', 'failed', 'cancelled', 'unknown'].includes(row.status))) fail('ROUTINE_RUN_STORE_CORRUPT')
    }
    return state
```

</details>

**依据 3 · 源码核查**：[packages/orchestration/src/atomic-file-replace.mjs:8-30](https://github.com/Alice-Marx/dsh-model-router/blob/5e204f171f55a9212755b211a8136fe491e14b70/packages/orchestration/src/atomic-file-replace.mjs#L8-L30)

只重试同一临时文件的替换，错误时清理且抛错。

<details>
<summary>查看原文（23行）</summary>

```text
/** Retry only the final rename of the same completed temporary file. */
export function replaceAtomicFile(source, target, rename = renameSync) {
  for (let attempt = 0; ; attempt++) {
    try {
      rename(source, target)
      return
    } catch (error) {
      if (attempt >= 5 || !SHARING_ERRORS.has(error?.code)) throw error
      Atomics.wait(waitWord, 0, 0, 5 * (attempt + 1))
    }
  }
}

export function writeAtomicJson(target, value) {
  mkdirSync(dirname(target), { recursive: true })
  const temporary = `${target}.${process.pid}.${randomUUID()}.tmp`
  try {
    writeFileSync(temporary, JSON.stringify(value), { flag: 'wx', mode: 0o600 })
    replaceAtomicFile(temporary, target)
  } catch (error) {
    try { rmSync(temporary, { force: true }) } catch { /* preserve the commit error */ }
    throw error
  }
```

</details>

#### 缺口

- 硬件异常、多进程写入或远程执行中断未模拟
  **影响**：不能声称替换等价于整套远程事务恢复
  **进一步探讨**：在本地副本检查损坏提示、保留原件与重新读取

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 什么条件下值得用来代替手工分派？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

可先让有现成 DSH 模型和价格表的负责人观察一份无敏方案的两项评审。人工拆成同样两项，记录各自的验收条件，比较由模型路由器规划后能否少一次界面切换、看到预算与依赖，并在等价产物上判断正确性。费用以真实服务商账单作最终数据，执行准备未完成、任务权限与预期范围不符或出现未知回执时暂停实际派发，先在当前会话人工分派与核对。不应把默认 read-only 的路由工具判断泛化到选择额外执行能力的 Bot；采用本题路径不依赖配置远程电脑。

一个可检验的假设是把依赖恢复、验收条款和可打开的执行会话放在一个任务视图，可降低人工误判完成和重发请求。以同类小任务比较人工笔记和工作台，核对合格产物、重复调度次数、人工耗时与真实账单。如果耗时没有减少，或者仍有人把等待预算、未核对回执或有验收条款当成已完成，这一收益没有获得支持。

#### 证据与依据

**依据 1 · 作者声明**：[README.zh.md:124-142](https://github.com/Alice-Marx/dsh-model-router/blob/5e204f171f55a9212755b211a8136fe491e14b70/README.zh.md#L124-L142)

作者给出可选路由比较、预算界面及只读分析边界。

<details>
<summary>查看原文（19行）</summary>

```text
## 模型路由工作台

| 页面 | 主要用途 |
| --- | --- |
| **任务与执行** | 填写任务、选择规划模式，按需比较或分配工作包，再预览和确认执行。 |
| **模型配置** | 管理已配置的准确路线、价格、质量证据、计费偏好及 CLI 模型映射。 |
| **官方工具** | 查看安装、登录与执行模式就绪状态，管理工具安装和终端。 |
| **预算与安全** | 设置 API 限额和执行策略，核对实际支出、预占与订阅用量。 |
| **执行记录** | 查看任务输出、收据、中断/未知状态、取消及受支持的恢复操作。 |

选择 **单任务** 使用一条路线，选择 **团队分工** 生成带依赖的工作包，或通过 **指定模型** 使用准确的已配置路线。**比较路由** 是可选步骤；比较后可保留算法建议，也可为每个工作包手动选择 API 模型或工具。

路由/预算与执行选项按需展开。页面重新挂载时，任务文字、模式、所选模型及本次显式估算保留在**当前窗口内存**中；关闭应用或重载客户端会清除草稿。**需要你处理** 面板可用 **×** 关闭，再由顶部入口恢复，当前设备会记住显示偏好。失败提醒会直接打开对应执行记录。停止、重试或核对收据失败时，任务面板会在操作按钮旁显示提示。

![执行预览：工作包分配、估算、工作区与执行确认](https://raw.githubusercontent.com/Alice-Marx/dsh-model-router/main/.github/assets/workbench-execution-preview.png)

*离线预览示例，未调用模型；实际工作区在确认后才启动所选模型或受支持的 CLI。*

模型路由执行只读分析。需要修改文件时，选择 **团队分工 → 官方工具协作 → 编辑文件**，核对执行预览后启动。独立工作树用于归集改动，不限制工作树以外的系统访问。
```

</details>

**依据 2 · 源码核查**：[packages/orchestration/src/task-product.mjs:63-85](https://github.com/Alice-Marx/dsh-model-router/blob/5e204f171f55a9212755b211a8136fe491e14b70/packages/orchestration/src/task-product.mjs#L63-L85)

项目审查可取验收、依赖和尝试，但不自动核验产物。

<details>
<summary>查看原文（23行）</summary>

```text
/** The service checks the Bot's committed task/read grant and the task's owner first. */
export function inspectProductTask({ service, journal, subject, taskId, canOpenSession }) {
  const task = service.get(subject, { taskId })
  const history = journal.timeline(task.ownerBotId, task.taskId)
  const sessions = canOpenSession ? journal.botTurnSessions(task.ownerBotId, task.taskId) : null
  const attempts = task.attempts.map(row => {
    const sessionId = sessions?.get(row.id)
    return { attemptId: row.id, number: row.number, state: row.state,
      operationId: row.operation_id, startedAt: row.started_ms, finishedAt: row.finished_ms,
      ...(sessionId && canOpenSession(sessionId) ? { sessionId } : {}) }
  })
  const byId = new Map(attempts.map(row => [row.attemptId, row]))
  const acceptance = task.planId ? journal.planAcceptance(task.ownerBotId, task.taskId) : []
  const dependencies = task.planId ? journal.planDependencies(task.ownerBotId, task.taskId) : []
  return { task: projectProductTask(task), attempts,
    ...(acceptance.length ? { acceptance } : {}), ...(dependencies.length ? { dependencies } : {}), timeline: {
    total: history.total, truncated: history.truncated,
    items: history.items.map(row => {
      const detail = JSON.parse(row.detail), attempt = byId.get(row.attempt_id)
      return { seq: row.seq, kind: row.kind, at: row.at_ms, attemptId: row.attempt_id,
        attemptNumber: attempt?.number ?? null, operationId: attempt?.operationId ?? null,
        outcome: ['ready', 'running', 'succeeded', 'failed', 'cancelled', 'blocked', 'skipped', 'waiting-budget', 'needs-reconciliation', 'unknown'].includes(detail.outcome) ? detail.outcome : null,
        code: code(detail.code) }
```

</details>

**依据 3 · 源码核查**：[.dsh-plugin/shared/execution-lifecycle.mjs:19-36](https://github.com/Alice-Marx/dsh-model-router/blob/5e204f171f55a9212755b211a8136fe491e14b70/.dsh-plugin/shared/execution-lifecycle.mjs#L19-L36)

未收到回执的运行记账未决，支持手工回退条件。

<details>
<summary>查看原文（18行）</summary>

```text
  const current = (status = 'running') => {
    const receipts = [...started].map(([id, item]) => results.get(id) ?? {
      ...item, id, ok: false, notStarted: true, answer: '', channel: item.channel ?? null,
    })
    for (const [id, result] of results) if (!started.has(id)) receipts.push(result)
    const run = managed.stamp(buildRun({ status, results: receipts, workspace }))
    funding?.stamp(run)
    if (status === 'running' || status === 'interrupted') {
      run.status = status
      if (status === 'running') run.finishedAt = null
      for (const item of run.packages ?? []) {
        if (!started.has(item.id) || completed.has(item.id)) continue
        item.status = 'running'; item.inFlight = true
        if (!results.has(item.id) || results.get(item.id)?.notStarted) item.billing = estimates.get(item.id)?.billing ?? 'api'
        if (!results.has(item.id)) Object.assign(item, { ran: false, costUsd: null, costSource: 'pending-receipt' })
      }
    }
    run.checkpoint = { at: Date.now(), completedIds: [...completed], startedIds: [...started.keys()] }
```

</details>

#### 缺口

- 真实团队采用率和同等产物耗时未知
  **影响**：不能推断净效益或建议长期部署
  **进一步探讨**：按同一普通评审任务对照正确性、人工和真实账单

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
