# DSH Model Route Bot

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[ee2058c](https://github.com/Alice-Marx/dsh-model-router/tree/ee2058c330661350234f386ac4dc82bb00408570)

<!-- BEGIN META -->
[![GitHub ★ 1,032](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C032&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Alice-Marx/dsh-model-router) [![npm 30d 11,521](https://img.shields.io/static/v1?label=npm+30d&message=11%2C521&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@ljwei-stak/dsh-model-route-bot) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@ljwei-stak/dsh-model-route-bot)
<!-- END META -->

> **功能**：规划多模型分工、汇总预计费用，并通过宿主或 Bot 关联持续任务。

> **亮点**：用已配置模型制作分工及计费计划，待正式执行再登记额度，见 [Q01](#research-q01)、[Q02](#research-q02)。

> **主要限制**：本地预占不能证明厂商扣费，未取得回执需保留不确定状态，见 [Q03](#research-q03)。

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
  - [Q01 · 两个发行包适用于什么？](#detail-section-11)
  - [Q02 · 计划与真实模型请求如何分开？](#detail-section-12)
  - [Q03 · 失败时如何处理不确定的费用？](#detail-section-13)
  - [Q04 · 何时值得以 Bot 代替手工分派？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：团队维护者将同一份无敏方案分成几项可独立核查的评审。

在宿主手工选用模型、分派和对账。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 规划 | 形成模型分工 | 兼容与估价条件 | 
 | 对账 | 记录和核对 | 独立厂商结算 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 兼容 DSH、Node 和已选模型 | 必要 | 计划和执行 | 仅保留人工 | 
 | 宿主 Typert/桌面后台 | 按功能 | 工作台和远程任务 | 无对应工作台 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 准备 | 隔离测试 profile、费用及原资料 | 明确授权 | 
 | 规划 | 核对分工与预计成本 | 停止前仍需确认 | 
 | 退出 | 检查本地状态和厂商账单 | 不以本地回执作全局证明 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 宿主、模型和本地状态 | 配置信任范围 | 耗时未知 | 
 | 持续 | 模型和检查点 | 核对价格与任务 | 实收未验 | 
 | 恢复 | 手工流程 | 检查未证实的费用 | 不会自动退款 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 分派 | 可解释计划与检查点 | 净收益 | 
 | 费用 | 预占和未知状态 | 真实扣费 |

> **思考**：本地预占不能证明厂商扣费，未取得回执需保留不确定状态，见 [Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：用已配置模型制作分工及计费计划，待正式执行再登记额度，见 [Q01](#research-q01)、[Q02](#research-q02)。

规划、资源预占和厂商回执是独立事实。

<a id="detail-section-5"></a>

### 1.4 主要限制

本地预占不能证明厂商扣费，未取得回执需保留不确定状态，见 [Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

先观察规划和估价。[Q04](#research-q04) 若估价、终止或回执不明则回手工。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码核对根包、计划、预占、回执与退出，未调用模型。

- 已检查：作者 README、包清单、源码路径 .dsh-plugin/index.mjs、.dsh-plugin/router-core.mjs、.dsh-plugin/shared/budget-reservations.mjs、.dsh-plugin/shared/execution-lifecycle.mjs、.dsh-plugin/shared/router-planning.mjs、package.json、packages/model-router-plugin/package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根 Bot 及独立 Router 定位，覆盖普通评审、费用与回退。
- 下一步：获授权宿主对比计划、接入和账单，不运行目标。

**分析版本**

- **仓库**：[Alice-Marx/dsh-model-router](https://github.com/Alice-Marx/dsh-model-router)
- **版本号**：0.83.0（[固定提交 ee2058c](https://github.com/Alice-Marx/dsh-model-router/tree/ee2058c330661350234f386ac4dc82bb00408570)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

以同一多项非敏评审比较手工与计划执行时长、正确性及费用差，见 [Q04](#research-q04)。

获授权宿主对比计划、接入和账单，不运行目标。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 413 | 73083 | 61133 | 8847 | — |
| .js | source | 36 | 24699 | 20961 | 2873 | — |
| .jsx | source | 49 | 10351 | 9327 | 646 | — |
| .md | source | 20 | 2064 | — | — | 35185 |
| .js | test | 1 | 84 | 75 | 5 | — |
| .ts | source | 22 | 3090 | 2482 | 533 | — |
| .mjs | test | 257 | 39744 | 35529 | 2068 | — |
| .jsx | example | 12 | 805 | 733 | 54 | — |
| .mjs | example | 15 | 2008 | 1605 | 335 | — |
| .md | example | 1 | 5 | — | — | 55 |

</details>

**活跃度**

[![Issue 未关闭 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=9&color=737b86&logo=github)](https://github.com/Alice-Marx/dsh-model-router/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=9&color=737b86&logo=github)](https://github.com/Alice-Marx/dsh-model-router/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Alice-Marx/dsh-model-router/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：团队能否比手工选模型更快规划只读评审，同时知道调用何时产生费用？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 两个发行包适用于什么？

**研究主题**：场景与需求、贡献与相对优势、依赖、兼容与流程

#### 完整回答

固定根包是完整 Bot，有独立宿主入口并将平台能力一起组合。Router-only 是另一包，清单明确不含 Bot。因此同一评审任务先选所需范围；若仅需规划，不应将完整 Bot 的能力都归给轻包。DSH 和 Node 声明只说明接线条件。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:2-39](https://github.com/Alice-Marx/dsh-model-router/blob/ee2058c330661350234f386ac4dc82bb00408570/package.json#L2-L39)

根包身份及入口。

<details>
<summary>查看原文（38行）</summary>

```text
  "name": "@ljwei-stak/dsh-model-route-bot",
  "version": "0.83.0",
  "type": "module",
  "description": "DSH Bot workspace with integrated model routing, official tools and remote computers",
  "repository": {
    "type": "git",
    "url": "git+https://github.com/Alice-Marx/dsh-model-router.git"
  },
  "homepage": "https://github.com/Alice-Marx/dsh-model-router#readme",
  "bugs": {
    "url": "https://github.com/Alice-Marx/dsh-model-router/issues"
  },
  "publishConfig": {
    "access": "public"
  },
  "main": "./.dsh-plugin/index.mjs",
  "exports": {
    ".": "./.dsh-plugin/index.mjs",
    "./client": "./.dsh-plugin/client.js",
    "./web-search": "./modules/bot-runtime/web-search.mjs",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./package.json": "./package.json"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-api-remotes",
        "@deepseek-ai/dsh-api-session-controller",
        "@deepseek-ai/dsh-client-ui-layout",
        "@deepseek-ai/dsh-client-ui-sidebar",
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-ui-plugin-manager"
      ]
    }
```

</details>

**依据 2 · 源码核查**：[packages/model-router-plugin/package.json:2-19](https://github.com/Alice-Marx/dsh-model-router/blob/ee2058c330661350234f386ac4dc82bb00408570/packages/model-router-plugin/package.json#L2-L19)

Router-only 身份。

<details>
<summary>查看原文（18行）</summary>

```text
  "name": "@ljwei-stak/dsh-model-router",
  "version": "0.83.0",
  "type": "module",
  "license": "MIT",
  "repository": {
    "type": "git",
    "url": "git+https://github.com/Alice-Marx/dsh-model-router.git"
  },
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
```

</details>

**依据 3 · 源码核查**：[.dsh-plugin/index.mjs:1-9](https://github.com/Alice-Marx/dsh-model-router/blob/ee2058c330661350234f386ac4dc82bb00408570/.dsh-plugin/index.mjs#L1-L9)

实际入口组合。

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

#### 缺口

- 发布资产和实际宿主未验证
  **影响**：不要混装判断功能
  **进一步探讨**：核对所选发行物

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 计划与真实模型请求如何分开？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

实际规划收集宿主模型和可用性，按预算及准备状态构建方案再附上费用估算。计划本身与显式专家调用不同，后者验证 provider/model 并经宿主 LLM 传入任务。相对手工选择，计划能让评审看见分工和预计账单。

#### 证据与依据

**依据 1 · 源码核查**：[.dsh-plugin/router-core.mjs:320-349](https://github.com/Alice-Marx/dsh-model-router/blob/ee2058c330661350234f386ac4dc82bb00408570/.dsh-plugin/router-core.mjs#L320-L349)

真实工具到计划／执行。

<details>
<summary>查看原文（30行）</summary>

```text
    parameters: {
      task: { type: 'string', required: true, description: 'Task to analyze.' },
      mode: { type: 'string', enum: ['single', 'team'], description: 'Use team to produce Agent Teams work packages.' },
      budgetUsd: { type: 'number', description: 'Optional local estimated cost ceiling in USD.' },
    },
    output: JSON_OUTPUT,
    async execute(args, exec) {
      return jsonValue(await createRoutePlan(ctx, args.task, config, { mode: args.mode, budgetUsd: args.budgetUsd, signal: exec.signal }))
    },
  }))
  registerPolicyTool(ctx, config, defineTool({
    name: 'model_router_consult',
    description: 'Ask one already configured Harness model for an independent opinion. Supply both provider and model for an explicit route, or omit both for a recommended route different from the current model when available.',
    parameters: {
      task: { type: 'string', required: true, description: 'Task or question for the consulted model.' },
      provider: { type: 'string', description: 'Configured provider id; pair with model.' },
      model: { type: 'string', description: 'Configured model id; pair with provider.' },
      outputLimit: { type: 'number', description: 'Maximum returned characters, from 500 to 50000.' },
      confirmOverBudget: { type: 'boolean', description: 'Only after explicit user approval when the API budget is exceeded or unverified.' },
    },
    output: JSON_OUTPUT,
    async execute(args, exec) {
      const routes = await discoverConfiguredRoutes(ctx, exec.signal)
      if (routes.length === 0) throw new Error('Harness 模型目录中没有可用路线；请先在官方“模型”页添加模型。')
      const requested = explicitRoute(args, routes)
      const plan = requested ? null : await createRoutePlan(ctx, args.task, config, { signal: exec.signal })
      const route = requested ?? chooseConsultRoute(plan, routes, exec.agent)
      const fallback = valueOf(config, 'maxConsultOutputChars', 12_000)
      const limit = boundedInteger(args.outputLimit, finiteNumber(fallback, 12_000), 500, 50_000)
      return jsonValue(await executeBudgetedConsult(ctx, route, args.task, config, { routes, limit, signal: exec.signal, confirmOverBudget: args.confirmOverBudget === true }))
```

</details>

**依据 2 · 源码核查**：[.dsh-plugin/shared/router-planning.mjs:91-123](https://github.com/Alice-Marx/dsh-model-router/blob/ee2058c330661350234f386ac4dc82bb00408570/.dsh-plugin/shared/router-planning.mjs#L91-L123)

规划构成。

<details>
<summary>查看原文（33行）</summary>

```text
export async function createRoutePlan(ctx, task, config = {}, options = {}) {
  const taskText = text(task)
  if (!taskText) throw new Error('任务内容为空，请先描述任务。')
  const mode = options.mode === 'team' ? 'team' : 'single'
  const configuredBudget = valueOf(config, 'budgetUsd', DEFAULT_ROUTER_SETTINGS.budgetUsd)
  const budgetUsd = Math.max(0, finiteNumber(options.budgetUsd, finiteNumber(configuredBudget, 0)))
  const saved = await routingSavedState(config)
  const [availableRoutes, installed] = await Promise.all([
    routesWithLearning(ctx, config, options.signal, saved.runs, saved.dynamicData, saved.routingLearning),
    options.skipToolProbe === true
      ? Promise.resolve(Array.isArray(options.installedToolIds) ? options.installedToolIds : [])
      : installedToolIds(),
  ])
  const readiness = Array.isArray(options.readiness) ? options.readiness : options.skipToolProbe === true ? []
    : await Promise.all(installed.map(id => officialToolReadiness(id, options.workspace ?? process.cwd())))
  const executable = new Set(Array.isArray(options.runnableToolIds)
    ? options.runnableToolIds : readiness.filter(item => item.ready && (item.readyModes ?? item.modes ?? []).includes('read-only')).map(item => item.id))
  const loggedOut = options.skipToolProbe === true
    ? (Array.isArray(options.loggedOutToolIds) ? options.loggedOutToolIds : [])
    : loggedOutIds(await currentHealth())
  const planningBilling = await billingContext(config, options)
  const context = accountingContext(planningBilling, availableRoutes)
  const fundingPrices = planningFundingPrices(availableRoutes, context, route => channelForProvider(route.provider, installed, [...executable], route, loggedOut).kind)
  const plan = createPlanFromRoutes(taskText, availableRoutes, {
    ...planDataOptions(saved, config), pricing: fundingPrices.pricing,
    mode, budgetUsd, installedToolIds: installed,
    runnableToolIds: installed.filter(id => executable.has(id)),
    preset: routingPresetOf(config, options.preset),
    loggedOutToolIds: loggedOut,
  })
  plan.subscriptionPricedRoutes = fundingPrices.subscriptionPricedRoutes
  attachPlanAccounting(plan, taskText, availableRoutes, context)
  return { ...plan, packagePlanKey: packagePlanKey(plan, taskText), budgetStatus: budgetFor(config, saved, plan.accounting.apiEstimatedCostUsd, { apiExposure: plan.accounting.apiExposure }) }
```

</details>

**依据 3 · 源码核查**：[.dsh-plugin/shared/router-planning.mjs:127-157](https://github.com/Alice-Marx/dsh-model-router/blob/ee2058c330661350234f386ac4dc82bb00408570/.dsh-plugin/shared/router-planning.mjs#L127-L157)

明确模型调用。

<details>
<summary>查看原文（31行）</summary>

```text
export async function consultConfiguredModel(ctx, route, task, outputLimit = 12_000, signal) {
  const provider = text(route?.provider)
  const model = text(route?.model)
  const taskText = text(task)
  if (!provider || !model) throw new Error('需要提供已配置的 provider 和 model。')
  if (!taskText) throw new Error('任务内容为空，请先描述任务。')
  throwIfAborted(signal)
  const limit = boundedInteger(outputLimit, 12_000, 1, 50_000)
  const reasoning = apiReasoningRequest(route)
  if (reasoning.error) {
    return {
      ok: false, provider, model, answer: '', truncated: false, finish: { kind: 'unknown' },
      error: reasoning.error, ...reasoning.fields, notStarted: true,
    }
  }
  const messageText = `You are an independent specialist consulted by another AI agent. Give a concise, evidence-oriented answer in the task's language.\n\nTask:\n${taskText}`
  const startedAt = Date.now()
  const controller = new AbortController()
  const onAbort = () => controller.abort(signal.reason)
  signal?.addEventListener('abort', onAbort, { once: true })
  let answer = ''
  let characterLimitReached = false
  let finish = { kind: 'unknown' }
  let usage = null
  let usageIncomplete = false
  try {
    const stream = ctx.llm.stream({
      provider,
      model,
      messages: [{
        role: 'user',
```

</details>

#### 缺口

- 真实适配及分工效果未知
  **影响**：只比较计划
  **进一步探讨**：核对两种任务发生了哪些请求

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 失败时如何处理不确定的费用？

**研究主题**：缺陷与关键质疑、效果与总成本

#### 完整回答

执行会先保存并申请预算，后续保存失败将阻止启动下一步。回执缺失的项记 pending，费用字段为空。未证实是否实际调用或已经扣费时不能以零计算，已发请求需对照厂商汇总。已有历史不足也可影响后续可否开始。

#### 证据与依据

**依据 1 · 源码核查**：[.dsh-plugin/shared/execution-lifecycle.mjs:17-63](https://github.com/Alice-Marx/dsh-model-router/blob/ee2058c330661350234f386ac4dc82bb00408570/.dsh-plugin/shared/execution-lifecycle.mjs#L17-L63)

请求前持久化和缺失回执信息。

<details>
<summary>查看原文（47行）</summary>

```text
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
  }
  const initial = current()
  await managed.prepared(initial.id)
  const accepted = await manager.beginExecution({ run: initial, packageEstimates, ownerToken, ...settings, confirmOverBudget })
  if (!accepted.accepted) return accepted
  funding?.bind({runId:initial.id,packageId:()=>[...started.keys()].findLast(id=>!completed.has(id)),active:()=>!closed&&!poisoned})
  const identity = { reservationId: accepted.reservationId, ownerToken }
  const rejectBudget = changed => {
    const error = new Error(changed.budget?.message || '费用或预占已变化，已暂停启动后续步骤，请重新核对预算。')
    error.code = 'ROUTER_BUDGET_CHANGED'
    error.budget = { ...changed.budget, paused: true, exceeded: changed.budget?.exceeded ?? 'unknown' }
    error.runId = initial.id
    error.reason = changed.reason
    throw error
  }
  const required = async operation => {
    if (poisoned) throw poisoned
    try { return await operation() }
    catch (cause) {
      poisoned = new Error('执行检查点保存失败，已停止启动后续步骤；请核对历史记录与费用。', { cause })
      poisoned.code = 'ROUTER_CHECKPOINT_FAILED'
      throw poisoned
    }
  }
  const save = run => required(() => manager.checkpointExecution({ ...identity, run,
    completedIds: [...completed], startedIds: [...started.keys()] }))
```

</details>

**依据 2 · 源码核查**：[.dsh-plugin/shared/budget-reservations.mjs:183-205](https://github.com/Alice-Marx/dsh-model-router/blob/ee2058c330661350234f386ac4dc82bb00408570/.dsh-plugin/shared/budget-reservations.mjs#L183-L205)

后续预算复查。

<details>
<summary>查看原文（23行）</summary>

```text
        // may have settled meanwhile. Recheck the full remaining occupancy at
        // this dispatch boundary without double-counting our previous hold.
        const prospective = { ...current, runs: current.runs.map(item => item.id === run.id ? budgetRun : item) }
        const checks = currentBudget(prospective, now(), remaining, options, entry.id)
        const starting = entry.packages.filter(item => started.has(item.id) && !item.started)
        if (starting.length && starting.every(item => item.billing === 'subscription')) {
          // A later API step retains its hold and will be checked at its own
          // dispatch boundary; it cannot make this subscription consume money.
          Object.assign(checks.budget, { apiExposure: false, exceeded: null, estimateUsd: 0, estimateKnown: true,
            message: '当前订阅步骤单独统计用量，不占用 API 金额预算。' })
          checks.unknownBudget = false
        }
        if (current.historyIncomplete && checks.budget.apiExposure) return { accepted: false, reason: 'history-incomplete', ...checks }
        if (checks.budget.exceeded && options.confirmOverBudget !== true) return { accepted: false, reason: 'budget', ...checks }
        if (checks.unknownBudget && options.confirmOverBudget !== true) return { accepted: false, reason: 'budget-unknown', ...checks }
        const funding=fundingCheck({current,run:budgetRun,packages:remaining,excludeRunId:entry.id,previousRun:current.runs.find(item=>item.id===run.id)})
        if(funding)return {...checks,...funding}
      }
      entry.packages = remaining
      entry.completedIds = [...completed]
      entry.updatedAt = now()
      upsertRun(current, run)
      return { accepted: true, reservationId, run, ...reservationSpending(current) }
```

</details>

#### 缺口

- 真实结算与中断未验
  **影响**：维持独立对账
  **进一步探讨**：用测试请求比较预估及结算

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时值得以 Bot 代替手工分派？

**研究主题**：采用判断、新假设与验证

#### 完整回答

选择同一非敏文档和只读约束，比对分工命中、完成时间、费用差及失败后未确认任务数。工作台卸载会通知本地终端和运行作业清理，但外部调用完成度须独立看。关键账单或外部任务未确认前仅观察。

#### 证据与依据

**依据 1 · 源码核查**：[.dsh-plugin/router-core.mjs:241-249](https://github.com/Alice-Marx/dsh-model-router/blob/ee2058c330661350234f386ac4dc82bb00408570/.dsh-plugin/router-core.mjs#L241-L249)

宿主释放终端及作业。

```text
  if (ctx.typert) {
    const terminals = createRouterTerminals()
    const runJobs = createRunJobs()
    // Plugin unload or patch reload kills every interactive session.
    ctx.effect(() => {
      const onExit = () => { terminals.disposeAll('dispose'); runJobs.dispose() }
      process.once('exit', onExit)
      return () => { process.off('exit', onExit); terminals.disposeAll('dispose'); runJobs.dispose() }
    }, 'model-router-galgame: interactive terminals')
```

**依据 2 · 源码核查**：[.dsh-plugin/shared/execution-lifecycle.mjs:39-63](https://github.com/Alice-Marx/dsh-model-router/blob/ee2058c330661350234f386ac4dc82bb00408570/.dsh-plugin/shared/execution-lifecycle.mjs#L39-L63)

预算和检查点。

<details>
<summary>查看原文（25行）</summary>

```text
  const initial = current()
  await managed.prepared(initial.id)
  const accepted = await manager.beginExecution({ run: initial, packageEstimates, ownerToken, ...settings, confirmOverBudget })
  if (!accepted.accepted) return accepted
  funding?.bind({runId:initial.id,packageId:()=>[...started.keys()].findLast(id=>!completed.has(id)),active:()=>!closed&&!poisoned})
  const identity = { reservationId: accepted.reservationId, ownerToken }
  const rejectBudget = changed => {
    const error = new Error(changed.budget?.message || '费用或预占已变化，已暂停启动后续步骤，请重新核对预算。')
    error.code = 'ROUTER_BUDGET_CHANGED'
    error.budget = { ...changed.budget, paused: true, exceeded: changed.budget?.exceeded ?? 'unknown' }
    error.runId = initial.id
    error.reason = changed.reason
    throw error
  }
  const required = async operation => {
    if (poisoned) throw poisoned
    try { return await operation() }
    catch (cause) {
      poisoned = new Error('执行检查点保存失败，已停止启动后续步骤；请核对历史记录与费用。', { cause })
      poisoned.code = 'ROUTER_CHECKPOINT_FAILED'
      throw poisoned
    }
  }
  const save = run => required(() => manager.checkpointExecution({ ...identity, run,
    completedIds: [...completed], startedIds: [...started.keys()] }))
```

</details>

**依据 3 · 源码核查**：[package.json:376-388](https://github.com/Alice-Marx/dsh-model-router/blob/ee2058c330661350234f386ac4dc82bb00408570/package.json#L376-L388)

宿主支持声明。

<details>
<summary>查看原文（13行）</summary>

```text
  "engines": {
    "node": ">=22.19"
  },
  "packageManager": "pnpm@10.34.6",
  "peerDependencies": {
    "@deepseek-ai/cordis": "~4.0.4 || ~4.1.0",
    "@deepseek-ai/dsh-commands": "0.2.0-rc.1 || 0.2.0-rc.2 || 0.2.1-rc.2 || 0.2.1-rc.3 || 0.2.1-rc.4 || 0.2.1-rc.5 || 0.2.2-rc.1 || 0.2.2-rc.2 || 0.2.2-rc.3 || 0.2.2-rc.5",
    "@deepseek-ai/dsh-llm": "0.2.0-rc.1 || 0.2.0-rc.2 || 0.2.1-rc.2 || 0.2.1-rc.3 || 0.2.1-rc.4 || 0.2.1-rc.5 || 0.2.2-rc.1 || 0.2.2-rc.2 || 0.2.2-rc.3 || 0.2.2-rc.5",
    "@deepseek-ai/dsh-sandbox": "0.2.0-rc.1 || 0.2.0-rc.2 || 0.2.1-rc.2 || 0.2.1-rc.3 || 0.2.1-rc.4 || 0.2.1-rc.5 || 0.2.2-rc.1 || 0.2.2-rc.2 || 0.2.2-rc.3 || 0.2.2-rc.5",
    "@deepseek-ai/dsh-scope": "0.2.0-rc.1 || 0.2.0-rc.2 || 0.2.1-rc.2 || 0.2.1-rc.3 || 0.2.1-rc.4 || 0.2.1-rc.5 || 0.2.2-rc.1 || 0.2.2-rc.2 || 0.2.2-rc.3 || 0.2.2-rc.5",
    "@deepseek-ai/dsh-settings": "0.2.0-rc.1 || 0.2.0-rc.2 || 0.2.1-rc.2 || 0.2.1-rc.3 || 0.2.1-rc.4 || 0.2.1-rc.5 || 0.2.2-rc.1 || 0.2.2-rc.2 || 0.2.2-rc.3 || 0.2.2-rc.5",
    "@deepseek-ai/dsh-tools": "0.2.0-rc.1 || 0.2.0-rc.2 || 0.2.1-rc.2 || 0.2.1-rc.3 || 0.2.1-rc.4 || 0.2.1-rc.5 || 0.2.2-rc.1 || 0.2.2-rc.2 || 0.2.2-rc.3 || 0.2.2-rc.5",
    "@deepseek-ai/dsh-typert-protocol": "0.2.0-rc.1 || 0.2.0-rc.2 || 0.2.1-rc.2 || 0.2.1-rc.3 || 0.2.1-rc.4 || 0.2.1-rc.5 || 0.2.2-rc.1 || 0.2.2-rc.2 || 0.2.2-rc.3 || 0.2.2-rc.5",
```

</details>

#### 缺口

- 实际兼容和退场未知
  **影响**：保持手工基线
  **进一步探讨**：收集同一任务权威对账

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
