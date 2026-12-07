# DSH BTW

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[1abbd46](https://github.com/MichengAI/dsh-btw/tree/1abbd4688d7fc471f096582c595f00f462aa3749)

<!-- BEGIN META -->
[![GitHub ★ 74](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=74&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MichengAI/dsh-btw) [![npm 30d 26,903](https://img.shields.io/static/v1?label=npm+30d&message=26%2C903&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-btw) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-btw)
<!-- END META -->

> **功能**：通过 DSH 的旁问命令基于当前会话上下文获得独立回答，可配置模型与受限工具。

> **亮点**：[Q01](#research-q01) 能够以实际会话身份组织旁问及独立取消。

> **主要限制**：[Q02](#research-q02) 支持上下文 fork 的宿主才可能带进行中信息，显式允许工具影响边界。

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
  - [Q01 · 旁问怎样挂到正在工作的会话？](#detail-section-11)
  - [Q02 · 当前未完成上下文和只读边界怎样实现？](#detail-section-12)
  - [Q03 · 兼容列表与部署证据怎样区分？](#detail-section-13)
  - [Q04 · 怎样验证旁问比手工另开会话省事？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：正在进行较长对话、只需要解释当前一步的 DSH 用户。

等待并追加主线消息，或手工复制到另一会话。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 旁问 | 快速解释当前步骤 | 不保证带上尚未完成内容 |
| 限制 | 供团队决定边界 | 检查允许工具 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 兼容 DSH 与会话服务 | 必要 | 旁问、分叉和界面 | 手工另开会话 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 旁问 | 用户提交普通说明请求 | 看到独立结果 |
| 回读 | 检查被保留的主线和工具 | 异常时取消 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 初试 | 现有宿主和模型 | 验证上下文和权限 | 实际时间未知 |
| 持续 | 旁问模型额外调用 | 归并和审核回答 | 费用未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 中途询问 | 实际会话 ID 和任务 | 准确率 |
| 权限 | guard 与显式配置 | 真实环境并行隔离 |

> **思考**：[Q02](#research-q02) 支持上下文 fork 的宿主才可能带进行中信息，显式允许工具影响边界。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 能够以实际会话身份组织旁问及独立取消。

[Q02](#research-q02) 提供具名 provider 失败回退和单独的任务取消。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 支持上下文 fork 的宿主才可能带进行中信息，显式允许工具影响边界。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 在个人合成对照中复查进行中上下文和主线状态。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持旁问、回退和工具 guard；维护者兼容说明未独立重验。

- 已检查：作者 README、包清单、源码路径 CHANGELOG.zh-CN.md、README.md、cordis.patch.yml、package.json、scripts/test-compatibility.mjs、src/index.ts、src/server/inflight-seed.ts、src/server/tool-guard.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根 v1.4.5 的旁问命令、未完成上下文、工具限制与宿主矩阵；未执行测试。
- 下一步：检查实际宿主注册、文本回执和父会话结果。

**分析版本**

- **仓库**：[MichengAI/dsh-btw](https://github.com/MichengAI/dsh-btw)
- **版本号**：1.4.5（[固定提交 1abbd46](https://github.com/MichengAI/dsh-btw/tree/1abbd4688d7fc471f096582c595f00f462aa3749)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 验证显式显示旁问上下文来源能否减少主线误判。

检查实际宿主注册、文本回执和父会话结果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 12 | 2577 | — | — | 32379 |
| .js | source | 2 | 17653 | 16000 | 1502 | — |
| .mjs | source | 6 | 281 | 263 | 11 | — |
| .tsx | source | 8 | 1617 | 1377 | 108 | — |
| .ts | source | 26 | 2908 | 2494 | 242 | — |
| .ts | test | 31 | 6307 | 5401 | 309 | — |
| .mjs | test | 3 | 108 | 95 | 2 | — |
| .tsx | test | 1 | 96 | 92 | 0 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/MichengAI/dsh-btw/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=2&color=737b86&logo=github)](https://github.com/MichengAI/dsh-btw/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/MichengAI/dsh-btw/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：主会话处理一项较长任务时，用户怎样只问眼前一步的说明，并核实结果未扰动主线？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 旁问怎样挂到正在工作的会话？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

用户输入旁问后插件读取实际父会话 ID，分配独立任务，并在取消信号出现时关闭本旁问。命令设置不把输入当普通历史写入，但模型答案是否回流仍取决于所用路径。和等待主会话去追加问题相比，可先查看解释，再由用户决定后续。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:270-293](https://github.com/MichengAI/dsh-btw/blob/1abbd4688d7fc471f096582c595f00f462aa3749/src/index.ts#L270-L293)

以真实会话和独立任务 ID 启动，清理信号。

<details>
<summary>查看原文（24行）</summary>

```text
  ctx.effect(() => ctx.commands.register({
    name: 'btw',
    description: translate()('command.description'),
    input: { hint: translate()('command.hint') },
    recordInput: false,
    handler: invocation => {
      const question = invocation.rawInput.trim()
      if (!question) return { kind: 'error', text: translate()('error.empty') }
      if (question.length > MAX_QUESTION_LENGTH) return { kind: 'error', text: translate()('error.length') }
      const sessionId = invocation.agent.session.header.id
      const id = globalThis.crypto.randomUUID()
      const task = jobs.ask(sessionId, id, question, invocation.signal, invocation.agent)
      if (invocation.signal) {
        const onAbort = () => {
          void jobs.close(sessionId, id)
        }
        invocation.signal.addEventListener('abort', onAbort, { once: true })
        void task.finally(() => {
          invocation.signal?.removeEventListener('abort', onAbort)
        })
      }
      return task
    },
  }))
```

</details>

**依据 2 · 源码核查**：[src/index.ts:40-69](https://github.com/MichengAI/dsh-btw/blob/1abbd4688d7fc471f096582c595f00f462aa3749/src/index.ts#L40-L69)

挂载工具限制和上下文 fork。

<details>
<summary>查看原文（30行）</summary>

```text
  // dsh-tui 会拒绝插件激活期间的 root.effect / root.events。
  const protection = createAnswerOnlyGuard(
    labels,
    identityOfFromContext(ctx),
    () => settingsNow().allowedTools,
    parentNameOfFromContext(ctx),
  )
  const releasePluginGuard = ctx.tools.guard(protection)
  // 注册上下文完整版 fork provider：让旁问种子包含主会话当前尚未完成的 step。
  // 旧宿主若不支持自定义 provider，或注册失败，则安全回退到官方 `fork`（只含已完成轮次）。
  let sideAskProviderName = 'fork'
  ctx.effect(() => {
    const subagents = ctx.subagents as unknown as {
      registerProvider?: (provider: unknown) => () => void
      getProvider?: (providerName: string) => unknown
    }
    if (typeof subagents.registerProvider !== 'function') return () => {}
    if (typeof subagents.getProvider === 'function' && subagents.getProvider(CONTEXT_INCLUSIVE_FORK_PROVIDER) !== undefined) {
      sideAskProviderName = CONTEXT_INCLUSIVE_FORK_PROVIDER
      return () => {}
    }
    try {
      const dispose = subagents.registerProvider(
        createContextInclusiveForkProvider(error => {
          ctx.logger?.warn?.(error)
        }),
      )
      sideAskProviderName = CONTEXT_INCLUSIVE_FORK_PROVIDER
      return () => {
        sideAskProviderName = 'fork'
```

</details>

#### 缺口

- 未实测界面答案回传。
  **影响**：无法保证正在执行时交互效果。
  **进一步探讨**：用耗时的无害操作观察旁问显示和主线。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 当前未完成上下文和只读边界怎样实现？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

插件优先装有上下文种子的 provider，宿主能力不匹配时回到常规 fork，进行中的步骤可能不可见。默认只答文字，保留适用的父会话回执和用户明确配置的允许工具。这个工具面向旁问约束，需要分别检查被允许的工具、上下文可能涉及的内容和主会话是否产生不期望的结果。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:47-83](https://github.com/MichengAI/dsh-btw/blob/1abbd4688d7fc471f096582c595f00f462aa3749/src/index.ts#L47-L83)

注册及放弃新 provider 的退路。

<details>
<summary>查看原文（37行）</summary>

```text
  const releasePluginGuard = ctx.tools.guard(protection)
  // 注册上下文完整版 fork provider：让旁问种子包含主会话当前尚未完成的 step。
  // 旧宿主若不支持自定义 provider，或注册失败，则安全回退到官方 `fork`（只含已完成轮次）。
  let sideAskProviderName = 'fork'
  ctx.effect(() => {
    const subagents = ctx.subagents as unknown as {
      registerProvider?: (provider: unknown) => () => void
      getProvider?: (providerName: string) => unknown
    }
    if (typeof subagents.registerProvider !== 'function') return () => {}
    if (typeof subagents.getProvider === 'function' && subagents.getProvider(CONTEXT_INCLUSIVE_FORK_PROVIDER) !== undefined) {
      sideAskProviderName = CONTEXT_INCLUSIVE_FORK_PROVIDER
      return () => {}
    }
    try {
      const dispose = subagents.registerProvider(
        createContextInclusiveForkProvider(error => {
          ctx.logger?.warn?.(error)
        }),
      )
      sideAskProviderName = CONTEXT_INCLUSIVE_FORK_PROVIDER
      return () => {
        sideAskProviderName = 'fork'
        try { dispose?.() } catch (err) { ctx.logger?.warn?.(err) }
      }
    } catch (error) {
      ctx.logger?.warn?.(error)
      return () => {}
    }
  })
  const childGuards = new WeakMap<object, () => void | Promise<void>>()
  const arm = (agent: GuardedAgent) => {
    // child 级 guard 只是纵深防御：确定性拦截已由 ownId 预登记承担（agent.id === childId），
    // 因此 agent.ctx 尚未就绪时静默跳过不影响拦截能力；不要往这里加唯一的必要限制。
    protection.own(agent)
    if (!agent.ctx || childGuards.has(agent)) return
    childGuards.set(agent, agent.ctx.tools.guard(protection))
```

</details>

**依据 2 · 源码核查**：[src/server/inflight-seed.ts:80-107](https://github.com/MichengAI/dsh-btw/blob/1abbd4688d7fc471f096582c595f00f462aa3749/src/server/inflight-seed.ts#L80-L107)

从当前会话快照和轮边界构造。

<details>
<summary>查看原文（28行）</summary>

```text
export async function buildSideAskSeed(
  parent: Agent | undefined,
  onFallback?: (error: unknown) => void,
): Promise<readonly unknown[]> {
  const session: any = (parent as any)?.session
  const events: readonly SessionEventLike[] | undefined = session?.snapshotEvents?.()
  if (!Array.isArray(events) || events.length === 0) return []

  if (!hasOpenTurn(events)) {
    const end = lastTurnEndIndex(events)
    return end === -1 ? [] : events.slice(0, end + 1)
  }

  // 架构决策说明：PR #28 原草案包含 guardRecall（针对 @deepseek-ai/dsh-llm 中的 dshGoRecall 会话保护）。
  // 经宿主全矩阵（0.2.2-alpha.2 ~ 0.2.2-rc.5）实测比对：
  // 1. 宿主当前并没有导出 dshGoRecall，也无 dshGoRecallHistory 属性；
  // 2. companion-recall 会话在官方 fork provider 中同样未设此类门控。
  // 故此处无需引入无用的死代码探测，后续若宿主新增 recall 门控契约再做针对性适配。
  try {
    const buildFork = await loadBuildForkSeed()
    if (buildFork !== undefined) {
      const boundary = events.length - 1
      const raw = buildFork(events, boundary)
      const seed = Array.from(raw)
      // buildForkSeed 会在 boundary 之后插入一个 session/end-seed 标记。
      // 在 subagent manager 创建子 session 时，会将 seed 整体作为 constructor seed 传入，
      // 并在 seed.length 处统一追加 session/end-seed。为保持 seed 的连续性和单一标记契约，
      // 移除中间的 end-seed 标记，并将后续收尾事件的 seq 压回连续。
```

</details>

**依据 3 · 源码核查**：[src/server/tool-guard.ts:225-236](https://github.com/MichengAI/dsh-btw/blob/1abbd4688d7fc471f096582c595f00f462aa3749/src/server/tool-guard.ts#L225-L236)

判断允许路径与拒绝回执。

<details>
<summary>查看原文（12行）</summary>

```text
    if (!agent) return undefined
    // 放行集合：把答案发回自己的父会话，加上用户配置的白名单工具。
    // 其余工具、以及发给其它 agent 的 send_message 一律拒绝。
    // 三条认领路径（预登记 id / 已认领对象 / 投影或快照 label）都必须返回 verdict，
    // 否则 isOwnedId 先短路会让回传通道在生产主路径上失效。
    const allowed = allowedNow()
    // 白名单只覆盖普通工具；回传工具的父会话归属校验由 `isReplyToParent` 独占，
    // 配置无法把「只能交回自己的主会话」放宽成「发给任意 agent」。
    const permitted = isReplyToParent(name, args, agent, parentNameOf)
      || (name !== undefined && allowed.includes(name))
    const verdict = permitted ? undefined : denyFor(allowed)
    if (isOwnedId(agent)) return verdict
```

</details>

#### 缺口

- 未测试不同宿主下分叉和守卫。
  **影响**：不能把配置或提示视为完全隔离。
  **进一步探讨**：检查不同版本的空白、忙会话和默认工具集。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 兼容列表与部署证据怎样区分？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

包支持范围从 0.2.2-rc.1 开始。兼容脚本覆盖到 alpha.4，并区分新版 session 组件装入。维护者声明完整验证，但本轮证据只检查脚本和仓库说明。实际安装、用户会话正在忙时的上下文和取消时状态仍需独立复验。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:88-102](https://github.com/MichengAI/dsh-btw/blob/1abbd4688d7fc471f096582c595f00f462aa3749/package.json#L88-L102)

声明引擎与宿主服务版本。

<details>
<summary>查看原文（15行）</summary>

```text
  "engines": {
    "node": ">=22",
    "dsh": ">=0.2.2-rc.1 <0.3.0-0"
  },
  "license": "Apache-2.0",
  "dependencies": {
    "@deepseek-ai/schemastery": ">=3.18.1 <4.0.0"
  },
  "peerDependencies": {
    "@deepseek-ai/cordis": ">=4.0.2 <5.0.0",
    "@deepseek-ai/dsh-client-ui-input-trigger": ">=0.2.2-rc.1 <0.3.0-0",
    "@deepseek-ai/dsh-client-ui-primitives": ">=0.2.2-rc.1 <0.3.0-0",
    "@deepseek-ai/dsh-client-ui-settings": ">=0.2.2-rc.1 <0.3.0-0",
    "@deepseek-ai/dsh-commands": ">=0.2.2-rc.1 <0.3.0-0",
    "@deepseek-ai/dsh-session": ">=0.2.2-rc.1 <0.3.0-0",
```

</details>

**依据 2 · 源码核查**：[scripts/test-compatibility.mjs:10-14](https://github.com/MichengAI/dsh-btw/blob/1abbd4688d7fc471f096582c595f00f462aa3749/scripts/test-compatibility.mjs#L10-L14)

兼容列表。

```text
const defaultTestedHosts = ['0.2.2-rc.1', '0.2.2-rc.2', '0.2.2-rc.3', '0.2.2-rc.4', '0.2.2-rc.5', '0.2.3-alpha.2', '0.2.3-alpha.3', '0.2.3-alpha.4']
const versions = process.argv.slice(2)
if (!versions.length) versions.push(...defaultTestedHosts)
if (!process.env.npm_execpath) throw new Error('请通过 npm run test:compat 执行')
const results = []
```

**依据 3 · 源码核查**：[scripts/test-compatibility.mjs:31-42](https://github.com/MichengAI/dsh-btw/blob/1abbd4688d7fc471f096582c595f00f462aa3749/scripts/test-compatibility.mjs#L31-L42)

新版会话依赖夹具。

<details>
<summary>查看原文（12行）</summary>

```text
      .map(([name, range]) => [name, lock.packages[`node_modules/${name}`]?.version ?? range]))
    // 内部辅助包由各版依赖图决定，不在这里钉死。
    const internal = new Set(['error', 'api-session-controller', 'subagent-in-process-driver', 'subagent-spawn-in-process', 'session-persistence', 'session-data', 'session-data-persisted', 'session-store', 'util-time', 'ptc-runtime'].map(name => `@deepseek-ai/dsh-${name}`))
    // 测试夹具在 0.2.3-alpha.4+ 会直接挂载拆分后的 session 包；对更早版本允许 404 跳过。
    const optionalFixtureHostPackages = ['@deepseek-ai/dsh-session-store', '@deepseek-ai/dsh-session-data-persisted']
    let pending = [...new Set([
      ...Object.keys(pkg.devDependencies).filter(name => name.startsWith('@deepseek-ai/dsh-') && !internal.has(name)),
      ...pkg.dsh.client.inject,
    ])]
    const seen = new Set()
    const fetchJson = async (url, { allowNotFound = false } = {}) => {
      if (manifestCache.has(url)) return manifestCache.get(url)
```

</details>

**依据 4 · 作者声明**：[CHANGELOG.zh-CN.md:3-6](https://github.com/MichengAI/dsh-btw/blob/1abbd4688d7fc471f096582c595f00f462aa3749/CHANGELOG.zh-CN.md#L3-L6)

维护者的验证声明。

```text
## [1.4.5] - 2026-12-07

- **全面验证兼容 DeepSeek Harness 0.2.3-alpha.4**：完整覆盖 `0.2.2-rc.1` 至 `0.2.3-alpha.4` 宿主版本，确保 `/btw` 旁问、划选引用与旁问配置界面在最新宿主环境下稳定可用。
- **同步更新兼容说明文档**：更新多语言说明书中的已验证宿主支持矩阵。
```

#### 缺口

- 没有本轮实际测试或运行环境。
  **影响**：无法确认目标 DSH 和旁问插件一起稳定。
  **进一步探讨**：在目标宿主隔离 profile 核对可用性。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样验证旁问比手工另开会话省事？

**研究主题**：采用判断、新假设与验证

#### 完整回答

使用合成文档的讨论，分别在主线暂停后追问、另开会话手工带上下文、在进行中开始旁问。核对答案有没有新近事实、主会话运行状态和收到的结论。若旁问状态异常或允许工具不符合预期，应回到原问题。将当前上下文来源提示给用户或能减少错误外推，需实测。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:47-75](https://github.com/MichengAI/dsh-btw/blob/1abbd4688d7fc471f096582c595f00f462aa3749/src/index.ts#L47-L75)

可因宿主差异落不同上下文路径。

<details>
<summary>查看原文（29行）</summary>

```text
  const releasePluginGuard = ctx.tools.guard(protection)
  // 注册上下文完整版 fork provider：让旁问种子包含主会话当前尚未完成的 step。
  // 旧宿主若不支持自定义 provider，或注册失败，则安全回退到官方 `fork`（只含已完成轮次）。
  let sideAskProviderName = 'fork'
  ctx.effect(() => {
    const subagents = ctx.subagents as unknown as {
      registerProvider?: (provider: unknown) => () => void
      getProvider?: (providerName: string) => unknown
    }
    if (typeof subagents.registerProvider !== 'function') return () => {}
    if (typeof subagents.getProvider === 'function' && subagents.getProvider(CONTEXT_INCLUSIVE_FORK_PROVIDER) !== undefined) {
      sideAskProviderName = CONTEXT_INCLUSIVE_FORK_PROVIDER
      return () => {}
    }
    try {
      const dispose = subagents.registerProvider(
        createContextInclusiveForkProvider(error => {
          ctx.logger?.warn?.(error)
        }),
      )
      sideAskProviderName = CONTEXT_INCLUSIVE_FORK_PROVIDER
      return () => {
        sideAskProviderName = 'fork'
        try { dispose?.() } catch (err) { ctx.logger?.warn?.(err) }
      }
    } catch (error) {
      ctx.logger?.warn?.(error)
      return () => {}
    }
```

</details>

**依据 2 · 源码核查**：[src/index.ts:275-291](https://github.com/MichengAI/dsh-btw/blob/1abbd4688d7fc471f096582c595f00f462aa3749/src/index.ts#L275-L291)

状态与取消可作为对照。

<details>
<summary>查看原文（17行）</summary>

```text
    handler: invocation => {
      const question = invocation.rawInput.trim()
      if (!question) return { kind: 'error', text: translate()('error.empty') }
      if (question.length > MAX_QUESTION_LENGTH) return { kind: 'error', text: translate()('error.length') }
      const sessionId = invocation.agent.session.header.id
      const id = globalThis.crypto.randomUUID()
      const task = jobs.ask(sessionId, id, question, invocation.signal, invocation.agent)
      if (invocation.signal) {
        const onAbort = () => {
          void jobs.close(sessionId, id)
        }
        invocation.signal.addEventListener('abort', onAbort, { once: true })
        void task.finally(() => {
          invocation.signal?.removeEventListener('abort', onAbort)
        })
      }
      return task
```

</details>

#### 缺口

- 无问答正确率或恢复成本对照。
  **影响**：只适用独立试验。
  **进一步探讨**：收集主线与旁问两个回执和耗时。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
