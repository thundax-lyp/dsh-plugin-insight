# dsh-myintent

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[32ff1a3](https://github.com/angel291592/dsh-myintent/tree/32ff1a3768bb8d131e9be225cb72c6b49e44e861)

<!-- BEGIN META -->
[![GitHub ★ 122](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=122&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/angel291592/dsh-myintent) [![npm 30d 350](https://img.shields.io/static/v1?label=npm+30d&message=350&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-myintent) [![最新发布 2026-12-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-myintent)
<!-- END META -->

> **功能**：在 DSH 会话里查看模型记录的意图、修正需求并跟踪尚未验证的标准。

> **亮点**：[Q01](#research-q01) 按消息标识追踪修正，[Q02](#research-q02) 让旧的检查结果在内容变化后失效，减少人工比对修订的步骤。

> **主要限制**：[Q02](#research-q02) 对证据的检查可拦住空文本，却无法证明所述结果真实。送达更正也无法保证任务已改。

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
  - [Q01 · 谁能发起更正，界面如何确认送达？](#detail-section-11)
  - [Q02 · 模型给出的通过结论能保留多久？](#detail-section-12)
  - [Q03 · 怎样验证更正真正改变交付？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在长任务中需要多次调整交付范围的人可以逐条更正并追踪反馈。[Q01](#research-q01)

普通聊天也能修改要求，使用者需手动找出哪些旧结论已不适用。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 更正投递 | 选择只注入或唤起回复 | 需要根 Agent 和会话服务 |
| 检查记录 | 按当前内容修订核对结果 | 证据文字需人工复查 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 会话投影、命令、工具 | 必需 | 读写意图 | 初始化失败 |
| 根身份查询 | 更正时必需 | 限制写入对象 | 拒绝更正 |
| 右侧栏服务 | 侧栏需要 | 展示意图 | 不能据此确认侧栏可用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 维护者核对 profile 与测试数据 | 确认版本和投影 |
| 修正 | 用户更改一个范围 | 检查回执与修订 |
| 验收 | 用户直接查交付文件 | 不符时回到原始要求 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 测试会话资源 | 核实版本 | 耗时未知 |
| 持续使用 | 模型调用和会话事件 | 查看更正与记录 | 用量增幅未知 |
| 失败恢复 | 会话记录仍可能保留 | 手工核对旧要求 | 返工成本未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 反馈追踪 | 有消息标识与投影确认 | 实际执行是否改变 |
| 检查时效 | 内容修改重置记录 | 记录真实性 |

> **思考**：[Q02](#research-q02) 对证据的检查可拦住空文本，却无法证明所述结果真实。送达更正也无法保证任务已改。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 按消息标识追踪修正，[Q02](#research-q02) 让旧的检查结果在内容变化后失效，减少人工比对修订的步骤。

[Q02](#research-q02) 用待处理调用和参数指纹约束回放，适合具备稳定事件标识的宿主。迁移前要验证元数据保留和事件顺序。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 对证据的检查可拦住空文本，却无法证明所述结果真实。送达更正也无法保证任务已改。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 用虚构数据改变一次导出范围，对照草稿、回执和实际文件。若投影不一致，停用并按原始消息核对。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持投递跟踪和检查失效。未验证模型遵循程度或交付质量。

- 已检查：作者 README、包清单、源码路径 README.md、client.js、cordis.patch.yml、index.js、package.json、src/commands.js、src/contract.js、src/projection.js、src/tool.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码支持投递跟踪和检查失效。未验证模型遵循程度或交付质量。
- 下一步：在相同错误样例上比较现有面板和带样例的版本，若漏判未降或耗时增加就撤回改动。

**分析版本**

- **仓库**：[angel291592/dsh-myintent](https://github.com/angel291592/dsh-myintent)
- **版本号**：3.0.0（[固定提交 32ff1a3](https://github.com/angel291592/dsh-myintent/tree/32ff1a3768bb8d131e9be225cb72c6b49e44e861)）
- **版本日期**：2026-12-21（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 可将本次修订与真实产物样例并排，检验是否减少误认旧范围的情况。

在相同错误样例上比较现有面板和带样例的版本，若漏判未降或耗时增加就撤回改动。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 42 | 8078 | — | — | 99645 |
| .js | source | 6 | 5367 | 5078 | 99 | — |
| .md | example | 8 | 163 | — | — | 874 |
| .ts | example | 5 | 180 | 138 | 13 | — |
| .mjs | source | 1 | 427 | 383 | 17 | — |
| .js | test | 5 | 4805 | 4537 | 86 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/angel291592/dsh-myintent/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/angel291592/dsh-myintent/issues?q=is%3Aissue+created%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/angel291592/dsh-myintent/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z)



统计日期：2026-12-22。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：频繁改需求时，如何核对更正送达和验收依据？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 谁能发起更正，界面如何确认送达？

**研究主题**：场景与需求、功能与机制、依赖、兼容与流程

#### 完整回答

多次修改同一交付范围的人可以将更正放进当前会话。插件要求投影、命令和工具三项服务，先等投影注册完成。发送命令还须有 subagents 服务能确认当前对象为根 Agent，锁内再次检查身份和状态。用户可选择主动唤起或仅注入。重复操作也可能得到成功回复，重发前还会核查队列。投影按消息标识推进接收状态，客户端在反馈或回执匹配后才移除相应待发草稿。相较重新发一句聊天，维护者可以追踪是哪一次修订被接收，仍要另查实际内容。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:55-58](https://github.com/angel291592/dsh-myintent/blob/32ff1a3768bb8d131e9be225cb72c6b49e44e861/README.md#L55-L58)

作者说明面向任务执行中的需求更正

```text
## DeepSeek Harness plugin: manage intent after the request

The original Skill converges a vague request before work starts. The plugin keeps that intent present while the work runs: the right-side pane separates what you said, what the AI understood, what is still a guess, and what was checked; you correct one item at a time and the main agent gets the change with its still-active constraints. What you see is the understanding and proposed edits the AI has recorded, not its private thinking, step-by-step execution progress, or every internal decision.

```

**依据 2 · 源码核查**：[package.json:11-37](https://github.com/angel291592/dsh-myintent/blob/32ff1a3768bb8d131e9be225cb72c6b49e44e861/package.json#L11-L37)

版本条件、入口与客户端

<details>
<summary>查看原文（27行）</summary>

```text
  "engines": {
    "dsh": "^0.3.0-rc.2"
  },
  "exports": {
    ".": "./index.js",
    "./client": "./client.js",
    "./locale/*.json": "./locale/*.json",
    "./icon": "./icon.svg"
  },
  "files": [
    "index.js",
    "client.js",
    "src",
    "cordis.patch.yml",
    "locale/*.json",
    "icon.svg"
  ],
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "immediately": true,
      "inject": [
        "@deepseek-ai/dsh-client-ui-conversation"
      ]
```

</details>

**依据 3 · 源码核查**：[cordis.patch.yml:1-3](https://github.com/angel291592/dsh-myintent/blob/32ff1a3768bb8d131e9be225cb72c6b49e44e861/cordis.patch.yml#L1-L3)

挂载插件

```text
- insert:
    - id: dsh-myintent
      name: dsh-myintent
```

**依据 4 · 源码核查**：[index.js:15-38](https://github.com/angel291592/dsh-myintent/blob/32ff1a3768bb8d131e9be225cb72c6b49e44e861/index.js#L15-L38)

等待投影与依赖检查

<details>
<summary>查看原文（24行）</summary>

```text
export const inject = ['sessionProjections', 'commands', 'tools']

const registeredContexts = new WeakSet()

export async function apply(ctx) {
  if (registeredContexts.has(ctx)) return
  registeredContexts.add(ctx)
  try {
    const projections = ctx.get('sessionProjections')
    const commands = ctx.get('commands')
    const tools = ctx.get('tools')
    if (projections === undefined || commands === undefined || tools === undefined) {
      throw new Error('dsh-myintent requires sessionProjections, commands, and tools services')
    }
    const projectionHandle = await projections.register(projectionDefinition)
    registerActions(ctx, projectionHandle)
    registerAlignment(ctx, projectionHandle)
    ctx.effect(() => () => {
      registeredContexts.delete(ctx)
    }, 'intent-router: registration lifetime')
  } catch (error) {
    registeredContexts.delete(ctx)
    throw error
  }
```

</details>

**依据 5 · 源码核查**：[src/commands.js:32-47](https://github.com/angel291592/dsh-myintent/blob/32ff1a3768bb8d131e9be225cb72c6b49e44e861/src/commands.js#L32-L47)

根身份判定

<details>
<summary>查看原文（16行）</summary>

```text
export function authorizeAgent(ctx, agent) {
  if (agent === null || typeof agent !== 'object' || agent.session === null || typeof agent.session !== 'object') {
    return { ok: false, text: HOST_ERROR_TEXT.unavailable }
  }
  if (typeof agent.id === 'string' && typeof agent.session?.id === 'string' && agent.id !== agent.session.id) {
    return { ok: false, text: HOST_ERROR_TEXT.unavailable }
  }
  const subagents = ctx.get('subagents')
  if (subagents === undefined || typeof subagents.rootOf !== 'function') {
    return { ok: false, text: HOST_ERROR_TEXT.unavailable }
  }
  try {
    if (subagents.rootOf(agent) !== agent) return { ok: false, text: HOST_ERROR_TEXT.unavailable }
  } catch {
    return { ok: false, text: HOST_ERROR_TEXT.unavailable }
  }
```

</details>

**依据 6 · 源码核查**：[src/commands.js:242-285](https://github.com/angel291592/dsh-myintent/blob/32ff1a3768bb8d131e9be225cb72c6b49e44e861/src/commands.js#L242-L285)

锁内复核、去重、发信

<details>
<summary>查看原文（44行）</summary>

```text
async function handleCommand(ctx, projectionHandle, invocation) {
  const { agent, signal } = invocation
  if (Array.isArray(invocation.attachments) && invocation.attachments.length > 0) {
    return { kind: 'error', text: HOST_ERROR_TEXT.input }
  }
  const payload = parseCommandPayload(invocation.rawInput)
  if (payload === undefined) return { kind: 'error', text: HOST_ERROR_TEXT.input }
  if (signal?.aborted) return { kind: 'error', text: HOST_ERROR_TEXT.cancelled }
  const initialAuth = authorizeAgent(ctx, agent)
  if (!initialAuth.ok) return { kind: 'error', text: initialAuth.text }
  try {
    return await withSessionLock(agent.session, signal, async () => {
      if (signal?.aborted) return { kind: 'error', text: HOST_ERROR_TEXT.cancelled }
      const auth = authorizeAgent(ctx, agent)
      if (!auth.ok) return { kind: 'error', text: auth.text }
      let state
      try {
        state = projectionHandle.stateOf(agent.session)
      } catch {
        return { kind: 'error', text: HOST_ERROR_TEXT.unavailable }
      }
      const result = decide(state, payload, 'user')
      if (!result.ok) return { kind: 'error', text: commandErrorText(result) }
      if (result.duplicate || result.noop || result.changed !== true) {
        if (result.duplicate) return { kind: 'success', text: successTextFor(payload.action) }
        return { kind: 'success', text: payload.action === 'mode' ? 'Mode unchanged.' : 'No change.' }
      }
      const retry = payload.action === 'retryFeedback' ? state.direction?.feedback : payload.action === 'resend' ? state.receipt : undefined
      if (retry !== undefined && retry.phase !== 'acknowledged' && retry.phase !== 'entered') {
        const pending = messageInInbox(agent, retry.messageId)
        if (pending === true) return { kind: 'error', text: HOST_ERROR_TEXT.queued }
        if (pending === undefined) return { kind: 'error', text: HOST_ERROR_TEXT.unavailable }
      }
      if (signal?.aborted) return { kind: 'error', text: HOST_ERROR_TEXT.cancelled }
      const message = buildHumanMessage(state, result.state, payload, result)
      try {
        // One explicit user choice: inject without waking, or steer to start a reply.
        if (payload.wake === true) agent.steer(message)
        else agent.inject(message)
      } catch {
        return { kind: 'error', text: HOST_ERROR_TEXT.send }
      }
      return { kind: 'success', text: successTextFor(payload.action) }
    })
```

</details>

**依据 7 · 源码核查**：[src/commands.js:293-301](https://github.com/angel291592/dsh-myintent/blob/32ff1a3768bb8d131e9be225cb72c6b49e44e861/src/commands.js#L293-L301)

注册 ir-intent

```text
export function registerActions(ctx, projectionHandle) {
  const commands = ctx.commands ?? ctx.get('commands')
  ctx.effect(() => commands.register({
    name: 'ir-intent',
    description: 'Read or update the dsh-myintent state for this session.',
    recordInput: false,
    handler: invocation => handleCommand(ctx, projectionHandle, invocation),
  }), 'intent-router: command')
}
```

**依据 8 · 源码核查**：[src/projection.js:227-245](https://github.com/angel291592/dsh-myintent/blob/32ff1a3768bb8d131e9be225cb72c6b49e44e861/src/projection.js#L227-L245)

回执推进

<details>
<summary>查看原文（19行）</summary>

```text
export function apply(state, event) {
  try {
    if (state.incompatible || !isPlainObject(event) || typeof event.type !== 'string') return state
    switch (event.type) {
      case 'user/message': {
        const data = event.data
        if (!isPlainObject(data)) return state
        if (isOwnInjectedMessage(data) && futureVersion(data.source.version)) return { ...state, incompatible: true }
        let next = feedbackDelivered(state, data)
        // A delivery confirmation only advances the receipt.
        const receipt = next.receipt
        if (receipt !== undefined && data.id === receipt.messageId
          && isPlainObject(data.source) && data.source.kind === 'intent-router'
          && data.source.type === 'intent-router/change'
          && (receipt.phase === 'queued' || receipt.phase === 'unanswered')) {
          next = { ...next, receipt: { ...receipt, phase: 'entered' } }
        }
        if (!isPlainObject(data.source) || data.source.kind !== 'user') return next
        if (next.hasRequest) return next
```

</details>

**依据 9 · 源码核查**：[client.js:1223-1234](https://github.com/angel291592/dsh-myintent/blob/32ff1a3768bb8d131e9be225cb72c6b49e44e861/client.js#L1223-L1234)

草稿按消息对应关系清除

<details>
<summary>查看原文（12行）</summary>

```text
        // A successful command result alone does not prove that it reached the projection.
        for (const [key, pending] of route.drafts) {
          if (!pending.sent || (feedback?.messageId !== pending.sent && receipt?.messageId !== pending.sent)) continue
          route.drafts.delete(key)
          if (route.selected === key) {
            route.selected = undefined
            route.focus = true
          }
          refreshRoute(n => n + 1)
        }
      }, [route, draft, feedback?.messageId, receipt?.messageId])
      // Keeping the original also records “reject”, but does not remove a draft.
```

</details>

**依据 10 · 源码核查**：[client.js:2559-2589](https://github.com/angel291592/dsh-myintent/blob/32ff1a3768bb8d131e9be225cb72c6b49e44e861/client.js#L2559-L2589)

输入区与侧栏入口

<details>
<summary>查看原文（31行）</summary>

```text
        ctx.slots.inject('conversation.input.dock', () => ctx.slots.register({
          name: 'conversation.input.dock',
          id: TAB_ID,
          order: 30,
          locale: NS,
          inject: sessionId => ({
            directionUi: store.directionUi(sessionId),
            hooks: {
              paneVisible: store.paneSource(sessionId),
              inlineOpen: store.inlineSource(sessionId),
            },
            send: payload => sendIntent(sessionId, payload),
            openManual: () => openManual(sessionId),
            closeInline: () => store.setInline(sessionId, false),
          }),
        }, IntentDock))

        ctx.inject(['slots', 'locale', 'sidebarRight', 'sidebarRightTabs', 'sessions'], (scope) => {
          const sidebar = scope.get('sidebarRight')
          const tabs = scope.get('sidebarRightTabs')
          const sessions = scope.get('sessions')
          if (sidebar === undefined || tabs === undefined || sessions === undefined) return
          const scopeT = scope.locale.bind(NS)
          scope.effect(() => tabs.register({
            id: TAB_ID,
            kind: TAB_KIND,
            priority: 'extension',
            title: () => scopeT('title'),
          }), 'intent-router: sidebar tab type')

          scope.slots.inject('sidebar.right.pane.tab', () => scope.slots.register({
```

</details>

#### 缺口

- 未在真实宿主重放排队和断线。
  **影响**：不能保证界面及时反映真实送达。
  **进一步探讨**：记录一次正常发送和一次延迟回执，对比消息标识和草稿。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 模型给出的通过结论能保留多久？

**研究主题**：贡献与相对优势、缺陷与关键质疑、工程质量与复用

#### 完整回答

模型工具读取状态或按调用标识提交变更，工具结果还需对应待处理调用、当前内容修订与原始参数。错误响应或过期内容不会作为新记录落入视图。内容改变后检查会重置。检查必须指向已有标准，缺证据的通过或未通过都会退回未验证。存在未明影响或关联反馈仍待处理时还会拒绝通过。与把验收结论贴在聊天里相比，修订关联减少沿用过期结果的机会。非空文字仍可能描述错误，不能代替运行测试。

#### 证据与依据

**依据 1 · 源码核查**：[src/tool.js:235-264](https://github.com/angel291592/dsh-myintent/blob/32ff1a3768bb8d131e9be225cb72c6b49e44e861/src/tool.js#L235-L264)

工具读写与回放标记

<details>
<summary>查看原文（30行）</summary>

```text
  const clean = normalizeToolArgs(args)
  if (clean.action === 'read') {
    const { state } = readStateForTool(ctx, projectionHandle, exec)
    return { message: JSON.stringify(readPayload(state)) }
  }
  if (exec.signal?.aborted) throw new Error('Operation cancelled.')
  const initial = readStateForTool(ctx, projectionHandle, exec)
  return withSessionLock(initial.agent.session, exec.signal, async () => {
    if (exec.signal?.aborted) throw new Error('Operation cancelled.')
    const { agent, state } = readStateForTool(ctx, projectionHandle, exec)
    const request = { ...clean, opId: exec.callId }
    const result = decide(state, request, 'ai')
    if (!result.ok) throw new Error(toolErrorText(result))
    if (result.duplicate) return { message: summaryMessage(clean.action, false) }
    if (result.noop || result.changed !== true) return { message: summaryMessage(clean.action, true) }
    const marker = {
      type: 'intent-router/post',
      version: result.post.direction ? 2 : 1,
      stateVersion: result.post.direction ? STATE_VERSION : 1,
      callId: exec.callId,
      action: clean.action,
      baseRev: clean.baseRev,
      contentRev: clean.contentRev ?? state.contentRev,
      post: result.post,
    }
    return {
      message: summaryMessage(clean.action, false),
      meta: marker,
    }
  })
```

</details>

**依据 2 · 源码核查**：[src/tool.js:272-288](https://github.com/angel291592/dsh-myintent/blob/32ff1a3768bb8d131e9be225cb72c6b49e44e861/src/tool.js#L272-L288)

注册模型工具

<details>
<summary>查看原文（17行）</summary>

```text
export function registerAlignment(ctx, projectionHandle) {
  const tools = ctx.tools ?? ctx.get('tools')
  const definition = {
    name: TOOL_NAME,
    description: 'Read the current intent and versions; propose requirements, ack a user correction, report consequential choices or operations and their impact, respond to delivered feedback, and check acceptance criteria with evidence. User-only edits, confirmation, rejection, removal, undo, restart and mode switches are not available here.',
    parameters: PARAMETERS,
    output: OUTPUT,
    guidance: {
      order: 'TOOL_GOAL',
      text: GUIDANCE,
    },
    async execute(args, exec) {
      return executeTool(ctx, projectionHandle, args, exec)
    },
  }
  ctx.effect(() => tools.register(definition), 'intent-router: tool')
}
```

</details>

**依据 3 · 源码核查**：[src/projection.js:133-151](https://github.com/angel291592/dsh-myintent/blob/32ff1a3768bb8d131e9be225cb72c6b49e44e861/src/projection.js#L133-L151)

错误和无匹配调用被过滤

<details>
<summary>查看原文（19行）</summary>

```text
function applyToolResult(state, event) {
  const data = event.data
  if (!isPlainObject(data)) return state
  const message = isPlainObject(data.message) ? data.message : undefined
  const callId = message?.toolCallId ?? message?.source?.callId
  if (typeof callId !== 'string' || callId.length === 0) return state
  if (!Object.hasOwn(state.pendingCalls, callId)) return state
  const pending = state.pendingCalls[callId]
  const pendingCalls = { ...state.pendingCalls }
  delete pendingCalls[callId]
  const base = { ...state, pendingCalls }
  if (data.isError === true || data.error !== undefined || message?.isError === true) {
    return carryCachedView(state, base)
  }
  const marker = isPlainObject(data.meta) && isPlainObject(data.meta.intentRouter)
    ? data.meta.intentRouter
    : undefined
  if (marker === undefined) return carryCachedView(state, base)
  if (marker.type !== 'intent-router/post' || marker.callId !== callId || message?.role !== 'tool') {
```

</details>

**依据 4 · 源码核查**：[src/projection.js:163-184](https://github.com/angel291592/dsh-myintent/blob/32ff1a3768bb8d131e9be225cb72c6b49e44e861/src/projection.js#L163-L184)

内容修订及调用参数核对

<details>
<summary>查看原文（22行）</summary>

```text
  if (typeof marker.baseRev !== 'number' || !Number.isSafeInteger(marker.baseRev) || marker.baseRev < 0) {
    return carryCachedView(state, base)
  }
  if (typeof marker.contentRev !== 'number' || marker.contentRev !== state.contentRev) {
    return carryCachedView(state, base)
  }
  if (marker.action !== pending.action) return carryCachedView(state, base)
  try {
    validatePost(marker.post)
  } catch {
    return carryCachedView(state, base)
  }
  let args
  try {
    args = JSON.parse(pending.arguments)
  } catch {
    return carryCachedView(state, base)
  }
  if (!isPlainObject(args) || stableStringify(args) !== pending.fingerprint) return carryCachedView(state, base)
  if (Object.hasOwn(args, 'opId')) return carryCachedView(state, base)
  if (args.action !== pending.action || args.baseRev !== marker.baseRev) return carryCachedView(state, base)
  if (args.contentRev !== undefined && args.contentRev !== marker.contentRev) return carryCachedView(state, base)
```

</details>

**依据 5 · 源码核查**：[src/contract.js:1526-1549](https://github.com/angel291592/dsh-myintent/blob/32ff1a3768bb8d131e9be225cb72c6b49e44e861/src/contract.js#L1526-L1549)

内容变化更新修订并重置检查

<details>
<summary>查看原文（24行）</summary>

```text
        if (!contentChanged && !candidateChanged) return noopResult(state, 'proposal unchanged')
        const rev = state.rev + 1
        const changeId = changeIdFor(request.opId)
        let next
        if (contentChanged) {
          const contentRev = state.contentRev + 1
          const checks = resetChecks(state.checks, items, contentRev)
          const entries = history.map(entry => historyEntry({
            revision: contentRev,
            changeId,
            action: entry.action,
            itemId: entry.itemId,
            before: entry.before,
            after: entry.after,
            actor: 'ai',
          }))
          next = {
            ...state,
            ...closeDirection(state, 'content'),
            rev,
            contentRev,
            items,
            proposals,
            checks,
```

</details>

**依据 6 · 源码核查**：[src/contract.js:1591-1626](https://github.com/angel291592/dsh-myintent/blob/32ff1a3768bb8d131e9be225cb72c6b49e44e861/src/contract.js#L1591-L1626)

证据、检查项和未处理影响条件

<details>
<summary>查看原文（36行）</summary>

```text
          const path = `request.checks[${index}]`
          assertPlainObject(input, path)
          assertKeys(input, ['criterionId', 'result', 'evidence'], ['criterionId', 'result'], path)
          assertId(input.criterionId, `${path}.criterionId`)
          if (!criterionIds.has(input.criterionId)) {
            return errorResult(state, 'NOT_FOUND', 'criterion does not exist')
          }
          if (seen.has(input.criterionId)) return errorResult(state, 'INVALID_REQUEST', 'duplicate criterion in one check call')
          seen.add(input.criterionId)
          if (!['unverified', 'met', 'missed'].includes(input.result)) {
            return errorResult(state, 'INVALID_REQUEST', 'check result is invalid')
          }
          const evidence = input.evidence === undefined ? undefined : assertString(input.evidence, `${path}.evidence`)
          let result = input.result
          let evidenceOut = evidence === undefined ? undefined : evidence.trim()
          if (result === 'met' || result === 'missed') {
            if (evidenceOut === undefined || evidenceOut.length === 0) {
              result = 'unverified'
              evidenceOut = undefined
            }
          } else {
            evidenceOut = undefined
          }
          if (result === 'met' && state.direction) {
            const feedback = state.direction.feedback
            const pending = feedback && feedback.phase !== 'acknowledged' && state.direction.topics.find(t => t.key === feedback.key)
            if (hasUnknownImpact(state) || pending?.affected?.includes(input.criterionId)) {
              return errorResult(state, 'STALE_CHANGE', 'Check the impact and respond to feedback before marking this as met')
            }
          }
          const nextCheck = {
            criterionId: input.criterionId,
            revision: state.contentRev,
            result,
            ...(evidenceOut === undefined ? {} : { evidence: evidenceOut }),
          }
```

</details>

#### 缺口

- 未实测宿主对工具元数据的传递。
  **影响**：标记缺失可使模型声称完成但面板无变化。
  **进一步探讨**：对照同一调用的结果和投影记录。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样验证更正真正改变交付？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

适合先用非敏感测试任务修改一次导出范围。用户承担初次版本确认、每轮查看草稿和回执、对照真实文件的时间，模型工具也会占用上下文。没有独立结果时回到原需求逐项对照，停用插件不等于清除会话记录。可把当前修订和实际结果样例并排，让两组维护者分别使用现有界面和附样例界面判断同一批故意保留旧范围的结果。若漏判不降或耗时增加，放弃该建议。

#### 证据与依据

**依据 1 · 源码核查**：[src/contract.js:1603-1626](https://github.com/angel291592/dsh-myintent/blob/32ff1a3768bb8d131e9be225cb72c6b49e44e861/src/contract.js#L1603-L1626)

证据以字符串记录并绑定内容版本

<details>
<summary>查看原文（24行）</summary>

```text
          const evidence = input.evidence === undefined ? undefined : assertString(input.evidence, `${path}.evidence`)
          let result = input.result
          let evidenceOut = evidence === undefined ? undefined : evidence.trim()
          if (result === 'met' || result === 'missed') {
            if (evidenceOut === undefined || evidenceOut.length === 0) {
              result = 'unverified'
              evidenceOut = undefined
            }
          } else {
            evidenceOut = undefined
          }
          if (result === 'met' && state.direction) {
            const feedback = state.direction.feedback
            const pending = feedback && feedback.phase !== 'acknowledged' && state.direction.topics.find(t => t.key === feedback.key)
            if (hasUnknownImpact(state) || pending?.affected?.includes(input.criterionId)) {
              return errorResult(state, 'STALE_CHANGE', 'Check the impact and respond to feedback before marking this as met')
            }
          }
          const nextCheck = {
            criterionId: input.criterionId,
            revision: state.contentRev,
            result,
            ...(evidenceOut === undefined ? {} : { evidence: evidenceOut }),
          }
```

</details>

**依据 2 · 作者声明**：[README.md:65-67](https://github.com/angel291592/dsh-myintent/blob/32ff1a3768bb8d131e9be225cb72c6b49e44e861/README.md#L65-L67)

作者区分回执、验收和留存

```text
- **A reply is not execution.** See if your feedback arrived, what AI said it would change, and what the result shows. Feedback does not approve actions, stop background work, or restore data. AI cannot confirm its own suggestion.
- **Separate checks from acceptance.** Checks record evidence against the current content version. Content changes expire old checks; missing evidence stays unverified. **An AI check isn’t your acceptance: the plugin doesn’t run your tests, and important facts still need verification at the source.**
- **Coexists and stops cleanly.** Team messages, task titles, file/terminal tabs, and other plugins are not treated as intent edits; the plugin does not modify task boards, old `.intent/` records, or other plugins. Disabling or uninstalling it leaves the original DSH sessions and their records in place. The plugin adds no external service calls and no separate content log; its state is derived from the DSH session log by a projection.
```

**依据 3 · 源码核查**：[src/commands.js:269-283](https://github.com/angel291592/dsh-myintent/blob/32ff1a3768bb8d131e9be225cb72c6b49e44e861/src/commands.js#L269-L283)

重发有条件且唤醒选择分开

<details>
<summary>查看原文（15行）</summary>

```text
      const retry = payload.action === 'retryFeedback' ? state.direction?.feedback : payload.action === 'resend' ? state.receipt : undefined
      if (retry !== undefined && retry.phase !== 'acknowledged' && retry.phase !== 'entered') {
        const pending = messageInInbox(agent, retry.messageId)
        if (pending === true) return { kind: 'error', text: HOST_ERROR_TEXT.queued }
        if (pending === undefined) return { kind: 'error', text: HOST_ERROR_TEXT.unavailable }
      }
      if (signal?.aborted) return { kind: 'error', text: HOST_ERROR_TEXT.cancelled }
      const message = buildHumanMessage(state, result.state, payload, result)
      try {
        // One explicit user choice: inject without waking, or steer to start a reply.
        if (payload.wake === true) agent.steer(message)
        else agent.inject(message)
      } catch {
        return { kind: 'error', text: HOST_ERROR_TEXT.send }
      }
```

</details>

#### 缺口

- 未比较返工量、工具调用开销和过期结果漏判率。
  **影响**：只能建议隔离试用。
  **进一步探讨**：记录相同任务下的核查时间、误判和模型用量。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
