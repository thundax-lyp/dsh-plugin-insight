# StrataGate AgentMemory

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[7fd2e9f](https://github.com/diqierjia/StrataGate-AgentMemory/tree/7fd2e9f9c6deb1122aaa4c62659cd700483a51ba)

<!-- BEGIN META -->
[![GitHub ★ 121](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=121&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/diqierjia/StrataGate-AgentMemory) [![npm 30d 12,390](https://img.shields.io/static/v1?label=npm+30d&message=12%2C390&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/stratagate-dsh) [![最新发布 2026-11-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/stratagate-dsh)
<!-- END META -->

> **功能**：让跨会话的项目记忆进入 DSH 请求，附带检索证据回执及后台整理。

> **亮点**：频繁切换项目会话的开发者可找回已修订决定、检查引用的当前版本和相应的旧上下文。 当前用户消息可进入请求前检索，宿主依序加入画像、项目目录、自动记忆和日记。新版为回执收束后的已有轮次分离最终输出步骤。 见 [Q01](#research-q01) 与 [Q02](#research-q02)。

> **主要限制**：持久画像可进入有会话上下文的提示，外部排序可请求发送查询和候选文本，自动整理还可能消耗宿主模型预算。回执没有进展会显式中断轮次。 见 [Q03](#research-q03)。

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
  - [Q01 · 以新输入找回被更正的决定时，用什么来核对项目范围？](#detail-section-11)
  - [Q02 · 拿到候选后，收束回执和最终答案分别怎样处理？](#detail-section-12)
  - [Q03 · 装载、外部排序和后台整理的边界在哪里？](#detail-section-13)
  - [Q04 · 只为检测出的历史指代检索会减少额外上下文吗？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：频繁切换项目会话的开发者可找回已修订决定、检查引用的当前版本和相应的旧上下文。 见 [Q01](#research-q01)。

以原始会话、项目决策记录和手工笔记为对照。上次 e2d7d6fd2078b0ccb15c7d808f786b0cfc67a054 已核对项目空间、持久画像、短期和长期记忆、采用回执及可选外部检索。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型工具 | 项目记忆检索及采用记录 | 宿主模型及证据流程 |
| 事件监听 | 请求装配、会话接受与退出 | 会接触持久日志 |
| 后台 | 记忆整理和诊断 | 明确隔离预算和状态 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容的 DSH | 是 | 事件和提示装配 | 拒绝或退回原会话 |
| 持久库 | 是 | 保留项目数据和采用记录 | 隔离配置并提前核对迁移条件 |
| 外部排序及模型服务 | 按需 | 增强排序和后台整理 | 关掉额外端点和后台自动活动 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 隔离 profile 与两个合成项目 | 一条旧决定和一条更正文档 |
| 试用 | 恢复历史并核对真实来源 | 区分检索候选和采用 |
| 退出 | 停后台并退回人工记录 | 检查留存库和宿主会话状态 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 初次 | 单独数据库及宿主模型 | 准备历史及更正样件 | 真实迁移与耗时未测 |
| 持续 | 会话上下文、后台 token、可选服务 | 复核证据和项目归属 | 计费金额未知 |
| 恢复 | 独立测试资料及原日志 | 检查回执和已写入状态 | 未演练资源回收 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 来源复核 | 接入目录、日志和采用回执 | 历史命中准确性 |
| 后台控制 | 源码对可配置阈值及中断有明确分支 | 模型费用、持久状态和修复效果 |

> **思考**：持久画像可进入有会话上下文的提示，外部排序可请求发送查询和候选文本，自动整理还可能消耗宿主模型预算。回执没有进展会显式中断轮次。 见 [Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：频繁切换项目会话的开发者可找回已修订决定、检查引用的当前版本和相应的旧上下文。 当前用户消息可进入请求前检索，宿主依序加入画像、项目目录、自动记忆和日记。新版为回执收束后的已有轮次分离最终输出步骤。 见 [Q01](#research-q01) 与 [Q02](#research-q02)。

当前用户消息可进入请求前检索，宿主依序加入画像、项目目录、自动记忆和日记。新版为回执收束后的已有轮次分离最终输出步骤。 见 [Q02](#research-q02)。

<a id="detail-section-5"></a>

### 1.4 主要限制

持久画像可进入有会话上下文的提示，外部排序可请求发送查询和候选文本，自动整理还可能消耗宿主模型预算。回执没有进展会显式中断轮次。 见 [Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

频繁切换 DSH 会话并需要确认旧决定的开发者，可以先在隔离测试项目找回一条有明确更正的合成决定。相对人工跨会话查找，StrataGate 在请求中组装项目目录与候选内容，还区分检索和真正采用，试用时应关闭不必要的外部检索和后台模型工作。若画像与项目范围不符、回执阻断输出或候选来源无法核对，就停用插件并回到原会话和决策记录。 见 [Q03](#research-q03)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持以下组件机制和可控试用条件，实际宿主功能及效果未执行。

- 已检查：作者 README、包清单、源码路径 package.json、src/index.ts、src/retrieval-finalization.ts、src/embedding.ts、src/runtime.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：以固定源码的所列分支作为分析边界，未执行目标或其测试。
- 下一步：以人工核对的更正历史准备一组必须查历史和无需历史的问题，对照当前自动装配与显式选择是否检索。记录最终来源命中率、错认旧事实和上下文量。若减少上下文却损失关键更正，或错认率和成本都没有下降，则不支持。

**分析版本**

- **仓库**：[diqierjia/StrataGate-AgentMemory](https://github.com/diqierjia/StrataGate-AgentMemory)
- **版本号**：0.3.91（[固定提交 7fd2e9f](https://github.com/diqierjia/StrataGate-AgentMemory/tree/7fd2e9f9c6deb1122aaa4c62659cd700483a51ba)）
- **版本日期**：2026-12-04（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

以准确的原始更正记录作为判据，对照在检测到历史指代后才检索的路径和默认自动记忆。若错召回未减少、遗漏有效历史或额外成本抵消节省，则否证。 见 [Q04](#research-q04)。

以人工核对的更正历史准备一组必须查历史和无需历史的问题，对照当前自动装配与显式选择是否检索。记录最终来源命中率、错认旧事实和上下文量。若减少上下文却损失关键更正，或错认率和成本都没有下降，则不支持。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 34 | 4626 | — | — | 92704 |
| .mjs | source | 36 | 7896 | 7433 | 178 | — |
| .ts | source | 66 | 32679 | 29439 | 1369 | — |
| .ts | test | 81 | 37342 | 35072 | 447 | — |
| .ts | example | 2 | 183 | 165 | 5 | — |
| .cjs | example | 1 | 40 | 39 | 1 | — |
| .mjs | example | 1 | 173 | 167 | 2 | — |
| .js | source | 9 | 17612 | 16784 | 292 | — |
| .mjs | test | 8 | 1329 | 1243 | 5 | — |
| .md | example | 2 | 12 | — | — | 93 |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/diqierjia/StrataGate-AgentMemory/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：新版 StrataGate 能怎样找回一个曾被更正的项目决定，哪些提示、回执和后台成本需要核对？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 以新输入找回被更正的决定时，用什么来核对项目范围？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

已知某条决定在另一个会话被更正，目标是拿到更正后的决定和来源，碰到旧候选还可交叉核对。新版接入用户刚入队的消息，避免首次请求使用之前的查询。系统提示依次保留持久画像、当前会话目录、自动记忆和日记。旧稿的画像广于单会话仍适用，拿到候选只能作为进入原会话的线索。建议用两个隔离项目各造一条相似但结论不同的决定，以直接来源校验边界。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:199-216](https://github.com/diqierjia/StrataGate-AgentMemory/blob/7fd2e9f9c6deb1122aaa4c62659cd700483a51ba/src/index.ts#L199-L216)

在首请求桥接用户消息并读持久画像。

<details>
<summary>查看原文（18行）</summary>

```text
  ctx.on('agent/inbox/claimed', ({ agent, message }) => {
    if (message.source.kind !== 'user') return
    runtime.noteClaimedUserMessage(agent.session, message.content)
  })
  if (AGENT_FEEDBACK_ENABLED) ctx.systemPrompt.section({ name: 'tool:stratagate-feedback', order: 114, text: FEEDBACK_PROTOCOL })
  ctx.on('system-prompt/assemble', async (_assembly, context, next) => {
    const assembled = await next()
    if (context.agent?.session && runtime.isDreamingSession(context.agent.session)) return assembled
    const contexts = [...assembled.contexts]
    try {
      const profile = runtime.renderProfileContext()
      if (profile) contexts.push({ name: 'stratagate:persistent-profile', text: profile })
    } catch (error) {
      ctx.logger.warn(`stratagate-memory profile context failed: ${renderError(error)}`)
      throw error
    }
    const session = context.agent?.session
    if (!session) return { ...assembled, contexts }
```

</details>

**依据 2 · 源码核查**：[src/index.ts:217-242](https://github.com/diqierjia/StrataGate-AgentMemory/blob/7fd2e9f9c6deb1122aaa4c62659cd700483a51ba/src/index.ts#L217-L242)

目录、自动记忆、日记和诊断。

<details>
<summary>查看原文（26行）</summary>

```text
    // Open/cache Memory through Auto Context first so cold directory navigation
    // reuses the active space. Keep the directory first in the injected prompt.
    let autoMemory: { name: string; text: string } | undefined
    try {
      const text = await runtime.buildAutoContext(session)
      autoMemory = { name: 'stratagate:auto-memory', text }
    } catch (error) {
      ctx.logger.warn(`stratagate-memory auto-context failed: ${renderError(error)}`)
      runtime.notePluginError(session, error, 'autoContext')
    }
    try {
      const directory = await runtime.buildMemoryDirectory(session)
      if (directory) contexts.push({ name: 'stratagate:memory-directory', text: directory })
    } catch (error) {
      ctx.logger.warn(`stratagate-memory directory failed: ${renderError(error)}`)
      runtime.notePluginError(session, error, 'directory')
    }
    if (autoMemory) contexts.push(autoMemory)
    const dailyNotes = await runtime.buildDailyContext(session)
    if (dailyNotes) contexts.push({ name: 'stratagate:daily-notes', text: dailyNotes })
    const toolSchemas = ctx.tools.schemas(context.agent).filter(({ name }) => name.startsWith('memory_') || name === 'feedback_prepare' || name === 'stratagate_diagnostics')
    runtime.trackDiagnosticSession(String(session.id), runtime.namespaceFor(session), estimateTokens(JSON.stringify({
      sections: assembled.sections.filter(({ name }) => name.startsWith('tool:stratagate-')),
      contexts: contexts.filter(({ name }) => name.startsWith('stratagate:')), tools: toolSchemas,
    })))
    return { ...assembled, contexts }
```

</details>

#### 缺口

- 没有运行记录显示真实项目会话隔离
  **影响**：无法推定不会混入跨项目候选
  **进一步探讨**：在两个独立测试项目核对不同版本的同名决定

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 拿到候选后，收束回执和最终答案分别怎样处理？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

旧稿的核心是候选不等于采用。当前轮停止时检查未关闭的批次，有未完成项就引导记录实际证据或明确空值。清理不前进会显式失败；批次关闭后，同一轮允许单独完成对用户的文本答复，该步不会开放工具，并通过会话事件确认答复结束。连续未得到完整的非空答复时停止并提示重试。对比原始会话手工查找，增量是机制上能区分候选、采用和最终输出；代价是部分宿主或模型响应可能需要人工处理。

#### 证据与依据

**依据 1 · 源码核查**：[src/retrieval-finalization.ts:17-35](https://github.com/diqierjia/StrataGate-AgentMemory/blob/7fd2e9f9c6deb1122aaa4c62659cd700483a51ba/src/retrieval-finalization.ts#L17-L35)

检查完整文本及恢复上限。

<details>
<summary>查看原文（19行）</summary>

```text
const MAX_ANSWER_ATTEMPTS = 3

function isCompleteAnswer(data: Extract<SessionEvent, { type: 'assistant/message' }>['data']): boolean {
  if (data.interrupted || data.message.content.some((block) => block.type === 'tool-call')) return false
  if (!data.message.content.some((block) => block.type === 'text' && block.text.trim().length > 0)) return false
  // DSH 0.2.0 embeds the terminal finish chunk in the durable message stream.
  // Older hosts without an embedded stream can still confirm visible text.
  const stream = data.stream ?? []
  for (let index = stream.length - 1; index >= 0; index--) {
    const record = stream[index]!
    if (record.type === 'chunk' && record.chunk.type === 'finish') return record.chunk.reason.kind === 'stop'
  }
  return true
}

function answerFailure(): Error {
  return new Error(`StrataGate final answer recovery failed after ${MAX_ANSWER_ATTEMPTS} attempts: no complete non-empty user-visible answer was confirmed. Retry the turn.`)
}

```

</details>

**依据 2 · 源码核查**：[src/retrieval-finalization.ts:45-83](https://github.com/diqierjia/StrataGate-AgentMemory/blob/7fd2e9f9c6deb1122aaa4c62659cd700483a51ba/src/retrieval-finalization.ts#L45-L83)

回执、拒绝及最终步骤。

<details>
<summary>查看原文（39行）</summary>

```text
  ctx.on('agent/turn-stopping', ({ agent, turn, signal }) => {
    if (signal?.aborted) return
    const pending = runtime.pendingBatchIds(agent.session)
    const recovery = recoveries.get(agent.session)
    if (pending.length === 0) {
      if (!recovery) return
      // Another stop listener may still steer. Keep confirmation until turn/end
      // so a later admitted step must produce its own complete final answer.
      if (recovery.phase === 'answer-complete') return
      if (recovery.answerAttempts >= MAX_ANSWER_ATTEMPTS) throw answerFailure()
      steer(agent, FINAL_ANSWER_INSTRUCTION)
      return
    }
    if (recovery && recovery.phase !== 'closing') {
      throw new Error('StrataGate final answer recovery created a new retrieval batch; final answer cannot be confirmed.')
    }
    // A model that ignores cleanup must fail visibly rather than loop forever.
    if (recovery && (recovery.remainingStops === 0 || ![...recovery.pending].some((id) => !pending.includes(id)))) {
      throw new Error('StrataGate retrieval cleanup made no progress; unresolved batches remain. Retry the turn to complete memory_record_use.')
    }
    recoveries.set(agent.session, { turn, phase: 'closing', pending: new Set(pending), remainingStops: recovery ? recovery.remainingStops - 1 : pending.length, answerAttempts: 0 })
    steer(agent, `StrataGate retrieval batches are still unresolved: ${pending.join(', ')}. Before answering, close every one with memory_record_use using its batch_id and exactly the evidence_refs actually adopted for the user answer, or [] if none were used. Non-empty refs still require that batch's sufficient memory_assess; do not reinforce evidence merely because it was retrieved. This is only the evidence-processing phase. Do not write a final answer or a batch-status explanation yet. After all receipts succeed, you will receive an instruction to produce the complete user answer again.`)
  })

  ctx.on('system-prompt/assemble', async (_assembly, context, next) => {
    const assembled = await next()
    const recovery = context.agent && recoveries.get(context.agent.session)
    if (!recovery || !context.agent || context.signal?.aborted) return assembled
    // Assembly runs after the entire tool step settles, including parallel calls.
    // Do not transition on an individual tools/result: a later call may create a batch.
    if (runtime.needsRecordUse(context.agent.session)) {
      if (recovery.phase !== 'closing') throw new Error('StrataGate final answer recovery created a new retrieval batch; final answer cannot be confirmed.')
      return assembled
    }
    // Do not admit another request after an exhausted failed answer, including
    // tool-call output or other steering that bypassed the stop boundary.
    if (recovery.phase !== 'answer-complete' && recovery.answerAttempts >= MAX_ANSWER_ATTEMPTS) throw answerFailure()
    // The answer step cannot create another batch. The following turn regains tools.
    return { ...assembled, tools: [], contexts: [...assembled.contexts, { name: 'stratagate:final-answer-recovery', text: FINAL_ANSWER_INSTRUCTION }] }
```

</details>

**依据 3 · 源码核查**：[src/retrieval-finalization.ts:85-102](https://github.com/diqierjia/StrataGate-AgentMemory/blob/7fd2e9f9c6deb1122aaa4c62659cd700483a51ba/src/retrieval-finalization.ts#L85-L102)

真正接纳的最终答复依据。

<details>
<summary>查看原文（18行）</summary>

```text
  ctx.on('session/event', (session, event) => {
    const recovery = recoveries.get(session)
    if (!recovery) return
    if (event.type === 'turn/end' && event.data.turn === recovery.turn) {
      recoveries.delete(session)
    } else if (event.type === 'step/start' && event.data.turn === recovery.turn) {
      if (recovery.phase === 'closing' && runtime.needsRecordUse(session)) return
      // Count admitted steps, never diagnostics/prompt assemblies. Every later
      // step invalidates the previous candidate: the final text must be last.
      recovery.phase = 'awaiting-answer'
      recovery.answerStep = event.data.step
      recovery.answerAttempts++
    } else if (event.type === 'assistant/message' && event.data.turn === recovery.turn && event.data.step === recovery.answerStep) {
      recovery.phase = isCompleteAnswer(event.data) ? 'answer-complete' : 'awaiting-answer'
    } else if (event.type === 'assistant/attempt' && event.data.turn === recovery.turn && event.data.step === recovery.answerStep) {
      recovery.phase = 'awaiting-answer'
    }
  })
```

</details>

#### 缺口

- 未用同版宿主试回执故障
  **影响**：不确定实际能否对不同模型优雅恢复
  **进一步探讨**：注入受控的无关候选和缺失回执，核对最终输出

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 装载、外部排序和后台整理的边界在哪里？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

启动核对 DSH 能力并可能迁移旧会话数据；迁移失败会拒绝启动。可选外部排序配置齐备时，查询和候选文本可发到该端点；禁用该额外端点与暂停自动整理分别处理。Dreaming 的预算分支可根据估计消耗暂停并保存状态，这不能推导出真实现金成本或整个宿主支出封顶。恢复路径是停止后台、保存必要原始会话、禁用插件并回到人工决策记录；运行库仍需单独处理。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:104-123](https://github.com/diqierjia/StrataGate-AgentMemory/blob/7fd2e9f9c6deb1122aaa4c62659cd700483a51ba/src/index.ts#L104-L123)

实际启动检查和迁移失败。

<details>
<summary>查看原文（20行）</summary>

```text
export async function apply(ctx: Context, config: StrataGateConfig): Promise<() => Promise<void>> {
  const compatibility = assertCompatibleDshRuntime()
  assertDshHostContract(ctx)
  const resolved = resolveConfig(config)
  const legacyMigration = await migrateLegacyCitationSessions(resolved.sessionRoot)
  if (legacyMigration.failures.length > 0) {
    const detail = legacyMigration.failures.map(({ path, error }) => `${path}: ${error}`).join('; ')
    throw new Error(`StrataGate could not safely migrate legacy citation events: ${detail}`)
  }
  if (legacyMigration.migrated > 0) {
    ctx.logger.info(`stratagate-memory prepared ${legacyMigration.migrated} legacy Session generation(s) for DSH ${compatibility.cliVersion}`)
  }
  await mkdir(dirname(resolved.database), { recursive: true })

  if (resolved.database !== ':memory:' && existsSync(resolved.database)) {
    try {
      dropLegacyAgentMemoriesTable(resolved.database)
    } catch (error) {
      ctx.logger.warn(`stratagate-memory legacy cleanup failed: ${renderError(error)}`)
    }
```

</details>

**依据 2 · 源码核查**：[src/embedding.ts:80-126](https://github.com/diqierjia/StrataGate-AgentMemory/blob/7fd2e9f9c6deb1122aaa4c62659cd700483a51ba/src/embedding.ts#L80-L126)

排序开关、发送范围及远端失败。

<details>
<summary>查看原文（47行）</summary>

```text
  /** True when rerank is configured (URL + key + model all present). */
  get rerankReady(): boolean {
    return Boolean(this.config.rerankUrl?.trim() && this.config.rerankKey?.trim() && this.config.rerankModel?.trim())
  }

  async embedEvents(texts: string[]): Promise<number[][] | null> {
    if (!this.embeddingReady || texts.length === 0) return null
    try {
      return await this.callEmbeddingApi(texts)
    } catch {
      return null
    }
  }

  /**
   * Rerank documents against a query. Returns one relevance score per document
   * in input order (higher = more relevant), or null when rerank is not
   * configured or the call fails — the caller then keeps its original order.
   *
   * Hard 5-second timeout: this runs on the passive-recall request path, so a
   * slow rerank service must never delay the conversation. On timeout the
   * request is aborted and null is returned silently.
   */
  async rerank(query: string, documents: string[]): Promise<number[] | null> {
    if (!this.rerankReady || documents.length === 0 || !query.trim()) return null
    const controller = new AbortController()
    const timer = setTimeout(() => controller.abort(), 5_000)
    try {
      const response = await fetch(`${this.config.rerankUrl!.trim()}/rerank`, {
        method: 'POST',
        headers: {
          'content-type': 'application/json',
          authorization: `Bearer ${this.config.rerankKey!.trim()}`,
        },
        body: JSON.stringify({
          model: this.config.rerankModel!.trim(),
          query,
          documents,
        }),
        signal: controller.signal,
      })
      if (!response.ok) return null
      const data = await response.json() as { results?: Array<{ index: number; relevance_score: number }> }
      if (!data.results || data.results.length !== documents.length) return null
      const scores = new Array<number>(documents.length).fill(0)
      for (const { index, relevance_score } of data.results) {
        if (Number.isInteger(index) && index >= 0 && index < documents.length && Number.isFinite(relevance_score)) {
```

</details>

**依据 3 · 源码核查**：[src/runtime.ts:3269-3286](https://github.com/diqierjia/StrataGate-AgentMemory/blob/7fd2e9f9c6deb1122aaa4c62659cd700483a51ba/src/runtime.ts#L3269-L3286)

预算计算及暂停理由。

<details>
<summary>查看原文（18行）</summary>

```text
    }
    return readDreamingSettings(this.config.database)
  }

  dreamingDailyUsage(additionalEstimatedTokens = 0, now = Date.now()) {
    const settings = this.dreamingSettings()
    const usage = this.diagnostics.todayStageUsage('dreamingStep', { now })
    const budgetExceeded = settings.dailyTokenBudget > 0
      && (usage.effectiveTokens + Math.max(0, additionalEstimatedTokens)) > settings.dailyTokenBudget
    return {
      ...usage,
      budget: settings.dailyTokenBudget,
      budgetExceeded,
    }
  }

  formatDreamingBudgetReason(effectiveTokens: number, budget: number): string {
    return `今日 Dreaming Token 已达上限（已用约 ${formatTokenWan(effectiveTokens)} / 上限 ${formatTokenWan(budget)}），已暂停并保留断点`
```

</details>

**依据 4 · 源码核查**：[src/runtime.ts:3799-3811](https://github.com/diqierjia/StrataGate-AgentMemory/blob/7fd2e9f9c6deb1122aaa4c62659cd700483a51ba/src/runtime.ts#L3799-L3811)

整理阶段的边界反应。

<details>
<summary>查看原文（13行）</summary>

```text
          finally { if (owned) await memory.close() }
          const preCallStop = this.dreamingAutoStopReason(run)
          if (preCallStop) {
            await mutate({ kind: 'suspend', ...claim, reason: preCallStop })
            return
          }
          const estimatedInput = estimateTokens(JSON.stringify(payload))
          const budgetStatus = this.dreamingDailyUsage(estimatedInput)
          if (budgetStatus.budgetExceeded) {
            await mutate({ kind: 'suspend', ...claim, reason: this.formatDreamingBudgetReason(budgetStatus.effectiveTokens, budgetStatus.budget) })
            return
          }
          const action = await this.models.runDetached(`dreaming:${run.id}`, () => this.models.dreamingStep(payload), controller.signal, namespace)
```

</details>

#### 缺口

- 数据库迁移、真实托管端点与账单未验证
  **影响**：不能建议在原账号真实库持续运行
  **进一步探讨**：对隔离副本在关闭出站与后台下复核挂载

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 只为检测出的历史指代检索会减少额外上下文吗？

**研究主题**：新假设与验证

#### 完整回答

以人工核对的更正历史准备一组必须查历史和无需历史的问题，对照当前自动装配与显式选择是否检索。记录最终来源命中率、错认旧事实和上下文量。若减少上下文却损失关键更正，或错认率和成本都没有下降，则不支持。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:199-234](https://github.com/diqierjia/StrataGate-AgentMemory/blob/7fd2e9f9c6deb1122aaa4c62659cd700483a51ba/src/index.ts#L199-L234)

原始问题进入当前自动上下文的基线。

<details>
<summary>查看原文（36行）</summary>

```text
  ctx.on('agent/inbox/claimed', ({ agent, message }) => {
    if (message.source.kind !== 'user') return
    runtime.noteClaimedUserMessage(agent.session, message.content)
  })
  if (AGENT_FEEDBACK_ENABLED) ctx.systemPrompt.section({ name: 'tool:stratagate-feedback', order: 114, text: FEEDBACK_PROTOCOL })
  ctx.on('system-prompt/assemble', async (_assembly, context, next) => {
    const assembled = await next()
    if (context.agent?.session && runtime.isDreamingSession(context.agent.session)) return assembled
    const contexts = [...assembled.contexts]
    try {
      const profile = runtime.renderProfileContext()
      if (profile) contexts.push({ name: 'stratagate:persistent-profile', text: profile })
    } catch (error) {
      ctx.logger.warn(`stratagate-memory profile context failed: ${renderError(error)}`)
      throw error
    }
    const session = context.agent?.session
    if (!session) return { ...assembled, contexts }
    // Open/cache Memory through Auto Context first so cold directory navigation
    // reuses the active space. Keep the directory first in the injected prompt.
    let autoMemory: { name: string; text: string } | undefined
    try {
      const text = await runtime.buildAutoContext(session)
      autoMemory = { name: 'stratagate:auto-memory', text }
    } catch (error) {
      ctx.logger.warn(`stratagate-memory auto-context failed: ${renderError(error)}`)
      runtime.notePluginError(session, error, 'autoContext')
    }
    try {
      const directory = await runtime.buildMemoryDirectory(session)
      if (directory) contexts.push({ name: 'stratagate:memory-directory', text: directory })
    } catch (error) {
      ctx.logger.warn(`stratagate-memory directory failed: ${renderError(error)}`)
      runtime.notePluginError(session, error, 'directory')
    }
    if (autoMemory) contexts.push(autoMemory)
```

</details>

**依据 2 · 源码核查**：[src/retrieval-finalization.ts:45-66](https://github.com/diqierjia/StrataGate-AgentMemory/blob/7fd2e9f9c6deb1122aaa4c62659cd700483a51ba/src/retrieval-finalization.ts#L45-L66)

已有采用回执可作识别实际采用的对照。

<details>
<summary>查看原文（22行）</summary>

```text
  ctx.on('agent/turn-stopping', ({ agent, turn, signal }) => {
    if (signal?.aborted) return
    const pending = runtime.pendingBatchIds(agent.session)
    const recovery = recoveries.get(agent.session)
    if (pending.length === 0) {
      if (!recovery) return
      // Another stop listener may still steer. Keep confirmation until turn/end
      // so a later admitted step must produce its own complete final answer.
      if (recovery.phase === 'answer-complete') return
      if (recovery.answerAttempts >= MAX_ANSWER_ATTEMPTS) throw answerFailure()
      steer(agent, FINAL_ANSWER_INSTRUCTION)
      return
    }
    if (recovery && recovery.phase !== 'closing') {
      throw new Error('StrataGate final answer recovery created a new retrieval batch; final answer cannot be confirmed.')
    }
    // A model that ignores cleanup must fail visibly rather than loop forever.
    if (recovery && (recovery.remainingStops === 0 || ![...recovery.pending].some((id) => !pending.includes(id)))) {
      throw new Error('StrataGate retrieval cleanup made no progress; unresolved batches remain. Retry the turn to complete memory_record_use.')
    }
    recoveries.set(agent.session, { turn, phase: 'closing', pending: new Set(pending), remainingStops: recovery ? recovery.remainingStops - 1 : pending.length, answerAttempts: 0 })
    steer(agent, `StrataGate retrieval batches are still unresolved: ${pending.join(', ')}. Before answering, close every one with memory_record_use using its batch_id and exactly the evidence_refs actually adopted for the user answer, or [] if none were used. Non-empty refs still require that batch's sufficient memory_assess; do not reinforce evidence merely because it was retrieved. This is only the evidence-processing phase. Do not write a final answer or a batch-status explanation yet. After all receipts succeed, you will receive an instruction to produce the complete user answer again.`)
```

</details>

#### 缺口

- 筛选方案未实施
  **影响**：不能宣称降低成本
  **进一步探讨**：以同一资料集进行两路径对照

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
