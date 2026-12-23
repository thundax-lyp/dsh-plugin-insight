# 提问引导

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[8d062cb](https://github.com/DoreiHime/dsh-help-me-to-ask/tree/8d062cb2973e818467bc68c660b872839cca9d60)

<!-- BEGIN META -->
[![GitHub ★ 48](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=48&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/DoreiHime/dsh-help-me-to-ask) [![npm 30d 7,281](https://img.shields.io/static/v1?label=npm+30d&message=7%2C281&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-help-me-to-ask) [![最新发布 2026-10-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-help-me-to-ask)
<!-- END META -->

> **功能**：在生成前追问需求并整理目标、约束与验收条件。

> **亮点**：把追问结果组织成任务说明，随会话带入后续生成。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：没有点过确认也可能得到已确认的说明，不能据此放行操作。[Q02](#research-q02)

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
  - [Q01 · 谁能收到澄清问题？](#detail-section-11)
  - [Q02 · 未确认是否中止原任务？](#detail-section-12)
  - [Q03 · 什么时候追问值得等待？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：经常用一句话布置任务的用户想在生成前消除交付形式上的歧义。

手工写清目标和验收条件。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力|主要用途|使用条件与边界 |
| ---|---|--- |
| 澄清问题|补全意图|可能直接回退 |
| 任务说明|汇总验收条件|不作授权依据 |

#### 启动与依赖

| 依赖或条件|是否必需|用途|缺失或不满足时 |
| ---|---|---|--- |
| 主会话与流式模型|必需|分析文本|无路由无法生成说明 |
| 网页服务和输入槽位|交互必需|展示追问|无人认领回退 |

#### 启动步骤

| 步骤|执行者与动作|成功判据或失败处理 |
| ---|---|--- |
| 准备|用户选无写入任务|写下预期交付 |
| 加载|网页主会话启用确认|检查输入区 |
| 验收|编辑说明后核对最终文本|错标即停用 |

#### 成本

| 阶段|现金与资源成本|人工与时间投入|已知条件与未知项 |
| ---|---|---|--- |
| 首次使用|模型费用未知|核对路由|耗时未测 |
| 持续使用|额外生成费用未知|回答追问|轮数依任务而定 |
| 失败恢复|重发开销未知|手写原任务|返工量未测 |

#### 效果

| 效果项|当前证据支持|尚不能确定 |
| ---|---|--- |
| 意图整理|追加结构化说明|返工降幅未知 |

> **思考**：没有点过确认也可能得到已确认的说明，不能据此放行操作。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把追问结果组织成任务说明，随会话带入后续生成。[Q01](#research-q01) [Q02](#research-q02)

按会话领取待答项避免阻塞无人使用的入口，但领取不证明阅读。

<a id="detail-section-5"></a>

### 1.4 主要限制

没有点过确认也可能得到已确认的说明，不能据此放行操作。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

仅用可丢弃文案试验，核对最终说明，误标便禁用并改用手写。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

澄清流程可查，分状态提示尚待验证。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、index.js、client.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：聚焦首轮说明，未验证后续漂移检测。
- 下一步：在关闭确认、编辑与无人领取时核对说明及等待时间。

**分析版本**

- **仓库**：[DoreiHime/dsh-help-me-to-ask](https://github.com/DoreiHime/dsh-help-me-to-ask)
- **版本号**：1.0.5（[固定提交 8d062cb](https://github.com/DoreiHime/dsh-help-me-to-ask/tree/8d062cb2973e818467bc68c660b872839cca9d60)）
- **版本日期**：2026-10-26（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

按明确采用、自动重建与跳过标记状态，可能降低误读。[Q03](#research-q03)

在关闭确认、编辑与无人领取时核对说明及等待时间。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 2 | 329 | — | — | 4132 |
| .js | source | 2 | 3095 | 2887 | 95 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/DoreiHime/dsh-help-me-to-ask/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/DoreiHime/dsh-help-me-to-ask/issues?q=is%3Aissue+created%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/DoreiHime/dsh-help-me-to-ask/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z)



统计日期：2026-12-23。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：模糊任务能否在生成前获得用户确认？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 谁能收到澄清问题？

**研究主题**：场景与需求、依赖、兼容与流程、功能与机制

#### 完整回答

面向常把目标说得过简、需要反复返工的主会话用户。作者希望先澄清再形成说明。补丁加载双入口，服务端跳过子代理并在第一步检查启用状态和主代理身份，网页输入区按会话查询待答内容并提交决定。分析还需可用的流式模型与路由，缺失时不能指望弹出有效问题。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:13-15](https://github.com/DoreiHime/dsh-help-me-to-ask/blob/8d062cb2973e818467bc68c660b872839cca9d60/README.md#L13-L15)

作者描述返工与确认愿望。

```text
做这个小插件的原因其实挺朴素的：我在 DSH 里干活的时候，经常一开始只说一句“帮我搞一下这个”，等模型吭哧吭哧做完，才发现方向不太对，又要推倒重来。后来就想，要是有个东西能在动手之前先轻轻问一句“你是想要 A 还是 B 呀”，大概能少很多来回。

所以有了它：回答之前，先帮你把话问清楚，再把你的回答整理成一张小小的「任务说明」（也可以理解成开工前的小单子），你确认之后才交给模型。就这些，没有别的了。
```

**依据 2 · 源码核查**：[package.json:7-9](https://github.com/DoreiHime/dsh-help-me-to-ask/blob/8d062cb2973e818467bc68c660b872839cca9d60/package.json#L7-L9)

双入口。

```text
  "exports": {
    ".": "./index.js",
    "./client": "./client.js",
```

**依据 3 · 源码核查**：[package.json:23-33](https://github.com/DoreiHime/dsh-help-me-to-ask/blob/8d062cb2973e818467bc68c660b872839cca9d60/package.json#L23-L33)

补丁和客户端服务。

<details>
<summary>查看原文（11行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "immediately": true,
      "inject": [
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-settings"
      ]
```

</details>

**依据 4 · 源码核查**：[cordis.patch.yml:3-7](https://github.com/DoreiHime/dsh-help-me-to-ask/blob/8d062cb2973e818467bc68c660b872839cca9d60/cordis.patch.yml#L3-L7)

加载本包。

```text
- insert:
    - id: dsh-help-me-to-ask
      name: 'dsh-help-me-to-ask'
      config:
        enabled: true
```

**依据 5 · 源码核查**：[index.js:195-205](https://github.com/DoreiHime/dsh-help-me-to-ask/blob/8d062cb2973e818467bc68c660b872839cca9d60/index.js#L195-L205)

主流程监听。

<details>
<summary>查看原文（11行）</summary>

```text
    const offCreated = ctx.on('agent/created', ({ agent }) => {
      if (!agent || disposers.has(agent)) return
      if (isSubagentSession(agent)) {
        diag('skip-agent', { sessionId: idOf(agent), reason: 'subagent' })
        return
      }
      try {
        diag('agent-created', { sessionId: idOf(agent) })
        const dispose = agent.ctx.on('agent/pre-step', (payload, next) =>
          handlePreStep(ctx, config, seen, pendings, sessions, agent, payload, next, log, diag),
        )
```

</details>

**依据 6 · 源码核查**：[index.js:264-267](https://github.com/DoreiHime/dsh-help-me-to-ask/blob/8d062cb2973e818467bc68c660b872839cca9d60/index.js#L264-L267)

步骤与角色过滤。

```text
    if (step !== 1) return next()
    if (config.enabled.get() !== true) return next()
    if (signal?.aborted) return next()
    if (!isRootAgent(ctx, agent)) return next()
```

**依据 7 · 源码核查**：[index.js:643-650](https://github.com/DoreiHime/dsh-help-me-to-ask/blob/8d062cb2973e818467bc68c660b872839cca9d60/index.js#L643-L650)

模型和路由缺失。

```text
  const llm = ctx.get('llm')
  if (!llm || typeof llm.stream !== 'function') return undefined
  const catalog = await getCatalog(ctx, undefined)
  const route = await resolveBrain(ctx, config, catalog, undefined)
  if (!route) {
    diag('brain', { error: 'no-route' })
    return undefined
  }
```

**依据 8 · 源码核查**：[index.js:232-239](https://github.com/DoreiHime/dsh-help-me-to-ask/blob/8d062cb2973e818467bc68c660b872839cca9d60/index.js#L232-L239)

网页服务路由。

```text
    ctx.inject(['webServer'], (child) => {
      try {
        child.effect(
          () =>
            child.webServer.register({
              kind: 'prefix',
              path: ROUTE_PREFIX,
              handler: (req, res) => handleRoute(ctx, config, pendings, sessions, req, res, diag),
```

**依据 9 · 源码核查**：[client.js:1943-1947](https://github.com/DoreiHime/dsh-help-me-to-ask/blob/8d062cb2973e818467bc68c660b872839cca9d60/client.js#L1943-L1947)

输入区面板。

```text
        ctx.slots.inject('conversation.input.dock', () =>
          ctx.slots.register(
            { name: 'conversation.input.dock', id: 'dsh-help-me-to-ask-pending', order: 5, locale: NS, inject: () => ({ scope }) },
            PendingCard,
          ),
```

**依据 10 · 源码核查**：[client.js:828-832](https://github.com/DoreiHime/dsh-help-me-to-ask/blob/8d062cb2973e818467bc68c660b872839cca9d60/client.js#L828-L832)

按会话取待答项。

```text
          try {
            const response = await fetch(API + '/pending?sessionId=' + encodeURIComponent(sessionId), { cache: 'no-store' })
            if (response.ok) {
              const data = await response.json()
              if (alive) setPending(data?.pending ?? null)
```

**依据 11 · 源码核查**：[client.js:932-937](https://github.com/DoreiHime/dsh-help-me-to-ask/blob/8d062cb2973e818467bc68c660b872839cca9d60/client.js#L932-L937)

提交决定。

```text
        try {
          const response = await fetch(API + '/decide', {
            method: 'POST',
            headers: { 'content-type': 'application/json' },
            body: JSON.stringify({ sessionId, ...payload }),
          })
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 未确认是否中止原任务？

**研究主题**：工程质量与复用、缺陷与关键质疑、贡献与相对优势

#### 完整回答

不会保证中止。相比手写任务提示，插件能组织目标、交付物和验收条件，并将说明保存到会话并入消息。但确认开关关闭时可以直接采用，开启后选择编辑也会在重建后直接进入保存路径。网页无人认领时交互回退，非回答或异常会继续原流程。说明文本仍写着已经确认，因此不能把它当成人工签字或高风险操作许可。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:373-400](https://github.com/DoreiHime/dsh-help-me-to-ask/blob/8d062cb2973e818467bc68c660b872839cca9d60/index.js#L373-L400)

可选确认、重建及继续原流程。

<details>
<summary>查看原文（28行）</summary>

```text
      ? await buildBrief(ctx, config, { text, answers: undefined, diag, mode: 'auto' })
      : await buildBrief(ctx, config, { text, answers, diag, mode: 'answers' })
    if (!brief) return next()

    let finalBrief = brief
    if (config.briefConfirm.get() === true) {
      const outcome = await requestInteraction(ctx, config, pendings, agent, signal, 'brief', { brief, mode: 'first' }, diag)
      if (outcome.type !== 'answer') return next()
      if (outcome.action === 'apply') {
        finalBrief = brief
      } else if (outcome.action === 'edit') {
        const second = await requestInteraction(ctx, config, pendings, agent, signal, 'clarify', { analysis, round: 0 }, diag)
        if (second.type !== 'answer' || second.value?.skip === true) return next()
        const rebuilt = await buildBrief(ctx, config, { text, answers: second.value ?? {}, diag, mode: 'answers' })
        if (!rebuilt) return next()
        finalBrief = rebuilt
      } else {
        return next()
      }
    }

    diag('brief', { sessionId, brief: finalBrief })
    sessions.set(sessionId, { brief: finalBrief })
    return finishMessages(await next(), [briefMessage(finalBrief)])
  } catch (error) {
    diag('error', { sessionId, message: errorText(error), stack: error instanceof Error ? error.stack : undefined })
    log('warn', `pre-step skipped: ${errorText(error)}`)
    return next()
```

</details>

**依据 2 · 源码核查**：[index.js:411-417](https://github.com/DoreiHime/dsh-help-me-to-ask/blob/8d062cb2973e818467bc68c660b872839cca9d60/index.js#L411-L417)

格式化文本中的确认表述。

```text
  if (brief.goal) lines.push(`目标：${brief.goal}`)
  if (brief.deliverable) lines.push(`交付物：${brief.deliverable}`)
  if (Array.isArray(brief.constraints) && brief.constraints.length) lines.push(`范围/限制：${brief.constraints.join('；')}`)
  if (Array.isArray(brief.acceptance) && brief.acceptance.length) lines.push(`验收标准：${brief.acceptance.join('；')}`)
  if (Array.isArray(brief.outOfScope) && brief.outOfScope.length) lines.push(`不做：${brief.outOfScope.join('；')}`)
  if (Array.isArray(brief.assumptions) && brief.assumptions.length) lines.push(`假设：${brief.assumptions.join('；')}`)
  lines.push('（以上由「提问引导」在生成前与你确认；后续回复请围绕这份任务说明展开。目标变化时可以更新它。）')
```

**依据 3 · 源码核查**：[index.js:885-891](https://github.com/DoreiHime/dsh-help-me-to-ask/blob/8d062cb2973e818467bc68c660b872839cca9d60/index.js#L885-L891)

无人认领回退。

```text
    schedule(600_000)
    if (signal !== undefined && typeof signal.addEventListener === 'function') {
      signal.addEventListener('abort', () => finish({ type: 'aborted' }), { once: true })
    }
    setTimeout(() => {
      if (!pending.claimed) finish({ type: 'fallback' })
    }, claimWaitMs)
```

**依据 4 · 源码核查**：[index.js:921-926](https://github.com/DoreiHime/dsh-help-me-to-ask/blob/8d062cb2973e818467bc68c660b872839cca9d60/index.js#L921-L926)

领取标记在查询时写入。

```text
    if (req.method === 'GET' && path === '/pending') {
      const sessionId = url.searchParams.get('sessionId') ?? ''
      const pending = pendings.get(sessionId)
      if (!pending) return sendJson(res, 200, { ok: true, pending: null })
      pending.claimed = true
      return sendJson(res, 200, { ok: true, pending: serializePending(pending) })
```

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么时候追问值得等待？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

适合在无副作用的文案任务上试验，只有返工减少能抵消等待与额外推理时才保留。建议把用户明确采用、编辑后自动重建与跳过分开标识，避免误读。对同批模糊和明确任务比较手写、当前提示和分状态提示，记录误认确认、等待和一次验收率；若误认不降或总耗时增加就退回手写。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:651-658](https://github.com/DoreiHime/dsh-help-me-to-ask/blob/8d062cb2973e818467bc68c660b872839cca9d60/index.js#L651-L658)

额外推理有预算和超时。

```text
  for (let attempt = 0; attempt < BRAIN_TOKEN_BUDGETS.length; attempt += 1) {
    const maxTokens = BRAIN_TOKEN_BUDGETS[attempt]
    const controller = new AbortController()
    const timer = setTimeout(() => {
      try {
        controller.abort(new Error('brain timeout'))
      } catch {}
    }, BRAIN_TIMEOUT_MS)
```

**依据 2 · 源码核查**：[index.js:378-396](https://github.com/DoreiHime/dsh-help-me-to-ask/blob/8d062cb2973e818467bc68c660b872839cca9d60/index.js#L378-L396)

不同确认路径共用说明。

<details>
<summary>查看原文（19行）</summary>

```text
    if (config.briefConfirm.get() === true) {
      const outcome = await requestInteraction(ctx, config, pendings, agent, signal, 'brief', { brief, mode: 'first' }, diag)
      if (outcome.type !== 'answer') return next()
      if (outcome.action === 'apply') {
        finalBrief = brief
      } else if (outcome.action === 'edit') {
        const second = await requestInteraction(ctx, config, pendings, agent, signal, 'clarify', { analysis, round: 0 }, diag)
        if (second.type !== 'answer' || second.value?.skip === true) return next()
        const rebuilt = await buildBrief(ctx, config, { text, answers: second.value ?? {}, diag, mode: 'answers' })
        if (!rebuilt) return next()
        finalBrief = rebuilt
      } else {
        return next()
      }
    }

    diag('brief', { sessionId, brief: finalBrief })
    sessions.set(sessionId, { brief: finalBrief })
    return finishMessages(await next(), [briefMessage(finalBrief)])
```

</details>

#### 缺口

- 缺少对照任务账单和返工数据
  **影响**：无法判断每份合格说明净收益
  **进一步探讨**：分组记录模型费用、交互时长和修改次数。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
