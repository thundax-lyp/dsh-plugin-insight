# DSH Solo Thinking

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[a77f3bb](https://github.com/fredalxin/dsh-solo-thinking/tree/a77f3bb45ae8557df8a849e03ca0ed0b2d1a9e5d)

<!-- BEGIN META -->
[![GitHub ★ 23](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=23&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/fredalxin/dsh-solo-thinking) [![npm 30d 825](https://img.shields.io/static/v1?label=npm+30d&message=825&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-solo-thinking) [![最新发布 2026-08-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-solo-thinking)
<!-- END META -->

> **功能**：把脑暴拆成可回到父会话的分支。

> **亮点**：把脑暴拆成可回到父会话的分支。 [Q01](#research-q01)

> **主要限制**：可能出现分支停在临时状态。[Q02](#research-q02)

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
  - [Q01 · 分支给普通脑暴增加什么？](#detail-section-11)
  - [Q02 · 分支状态怎样限制继续推理？](#detail-section-12)
  - [Q03 · 何时回到原会话更省事？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要分开讨论多个假设的 DSH 用户

在普通会话逐条记录，或手动开多个会话。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 思考分支 | 拆开多个假设 | 需会话服务 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 会话与已挂载工具 | 必需 | 加载固定接线 | 回原工作流 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 隔离输入与宿主配置 | 对照目标与结果 |
| 退出 | 撤试用配置 | 核回原流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | DSH 会话与已挂载工具 | 宿主、操作及恢复复核 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 增量 | 把脑暴拆成可回到父会话的分支。 | 实际收益未测 |

> **思考**：可能出现分支停在临时状态。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把脑暴拆成可回到父会话的分支。 [Q01](#research-q01)

已返回或仍等待 fork 交接的分支由 pre-step 拒绝。工具明确要求对应子分支 ID。会话结束后触发恢复临时状态，失败记日志，表示投影看到状态仍不等于恢复完成。

<a id="detail-section-5"></a>

### 1.4 主要限制

可能出现分支停在临时状态。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

需要在 DSH 区分多个方案的用户可试一次两分支脑暴。相比手动开多个会话，产品把分支交接和返回状态写入投影。若找不到原结论或不能回父会话，就恢复手工整理。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码核查。现场运行、耗时、服务和成本未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究固定组件与已引证的直接依赖。
- 下一步：用较短的脑暴比较分支内容能否确切返回，记录额外模型轮次及复核。显式结束空间后应不再显示活动投影；如果结果漂移或恢复失败，保留原会话手工整理。

**分析版本**

- **仓库**：[fredalxin/dsh-solo-thinking](https://github.com/fredalxin/dsh-solo-thinking)
- **版本号**：0.1.19（[固定提交 a77f3bb](https://github.com/fredalxin/dsh-solo-thinking/tree/a77f3bb45ae8557df8a849e03ca0ed0b2d1a9e5d)）
- **版本日期**：2026-08-21（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

比较原会话与两分支记录、时间和退出。[Q03](#research-q03)

用较短的脑暴比较分支内容能否确切返回，记录额外模型轮次及复核。显式结束空间后应不再显示活动投影；如果结果漂移或恢复失败，保留原会话手工整理。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 6 | 496 | — | — | 6595 |
| .js | source | 2 | 2562 | 2543 | 208 | — |
| .mjs | source | 4 | 478 | 435 | 3 | — |
| .tsx | source | 1 | 1288 | 1200 | 5 | — |
| .ts | source | 6 | 1622 | 1479 | 5 | — |
| .ts | test | 5 | 597 | 535 | 0 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/fredalxin/dsh-solo-thinking/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：把脑暴拆成可回到父会话的分支。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 分支给普通脑暴增加什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

开始思考空间后，可创建单独子会话并将当前分支的定向交接写入子节点。分支创建按空间串行更新，持有新 Agent 的情况下若状态写失败就释放该 Agent。由用户请求的待交接分支还要由父 Agent 完成相应子节点交接并追加更新，父会话的一般历史不会作为交接包一并移入。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:384-401](https://github.com/fredalxin/dsh-solo-thinking/blob/a77f3bb45ae8557df8a849e03ca0ed0b2d1a9e5d/src/index.ts#L384-L401)

会话投影与分支上下文

<details>
<summary>查看原文（18行）</summary>

```text
  ctx.inject(['sessionProjections'], (projectionCtx) => projectionCtx.sessionProjections.register({
    key: THINKING_PROJECTION,
    schema: thinkingSpaceSchema.nullable(),
    init: () => null as ThinkingSpace | null,
    apply: (state, event) => event.type === THINKING_STATE_EVENT ? event.data.space : state,
    view: (state) => state?.endedAt === undefined ? state : null,
    stateVersion: 1,
  }))

  ctx.systemPrompt.context({
    name: 'solo-thinking:branch-context',
    order: 50,
    text: (assembly) => {
      const agent = assembly.agent
      if (!agent) return ''
      const located = locateSpace(ctx, agent.session.id)
      return located ? renderBranchContext(located.space, located.node.id) : ''
    },
```

</details>

**依据 2 · 源码核查**：[src/index.ts:117-138](https://github.com/fredalxin/dsh-solo-thinking/blob/a77f3bb45ae8557df8a849e03ca0ed0b2d1a9e5d/src/index.ts#L117-L138)

实际 fork、挂子会话和失败释放。

<details>
<summary>查看原文（22行）</summary>

```text
  const splitThinking = async (parentAgent: Agent, title: string, handoff: string): Promise<ToolResult> => {
    const initial = requireSpace(ctx, parentAgent)
    return serializeWrite(writes, initial.space.rootSessionId, async () => {
      const located = requireSpace(ctx, parentAgent)
      const childId = `thinking-${globalThis.crypto.randomUUID()}`
      const childSessionId = SessionId(childId)
      const next = splitNode(located.space, located.node.id, {
        id: childId,
        sessionId: childSessionId,
        title,
        inheritedHandoff: handoff,
      }, config, Date.now())

      const handle = await createChildHandle(ctx, parentAgent, childSessionId)

      try {
        await appendSpace(ctx, liveSessions(ctx, next), next)
        handles.set(childSessionId, handle)
      } catch (error) {
        await handle.dispose()
        throw error
      }
```

</details>

**依据 3 · 源码核查**：[src/index.ts:257-267](https://github.com/fredalxin/dsh-solo-thinking/blob/a77f3bb45ae8557df8a849e03ca0ed0b2d1a9e5d/src/index.ts#L257-L267)

显式保存对应子会话的交接。

<details>
<summary>查看原文（11行）</summary>

```text
  const completeSplitHandoffThinking = async (parentAgent: Agent, childId: string, handoff: string): Promise<ToolResult> => {
    const initial = requireSpace(ctx, parentAgent)
    return serializeWrite(writes, initial.space.rootSessionId, async () => {
      const located = requireSpace(ctx, parentAgent)
      const child = nodeById(located.space, childId)
      const next = completeSplitHandoff(
        located.space, located.node.id, childId, handoff, config, Date.now(),
      )
      await appendSpace(ctx, liveSessions(ctx, next), next)
      return success(`Inherited Handoff prepared for "${child.title}".`, next, SessionId(child.sessionId))
    })
```

</details>

#### 缺口

- 长会话上下文增益未测
  **影响**：分支可能碎片化讨论
  **进一步探讨**：同一简报对照线性追问与两个分支

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 分支状态怎样限制继续推理？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

已返回或仍等待 fork 交接的分支由 pre-step 拒绝。工具明确要求对应子分支 ID。会话结束后触发恢复临时状态，失败记日志，表示投影看到状态仍不等于恢复完成。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:404-423](https://github.com/fredalxin/dsh-solo-thinking/blob/a77f3bb45ae8557df8a849e03ca0ed0b2d1a9e5d/src/index.ts#L404-L423)

前置拒绝及状态恢复

<details>
<summary>查看原文（20行）</summary>

```text
  ctx.on('agent/pre-step', async ({ agent }, next) => {
    const located = locateSpace(ctx, agent.session.id)
    if (located?.node.status === 'returned' || located?.node.forkHandoffPending) return { kind: 'reject' }
    return next()
  })

  ctx.on('session/event', (session, event) => {
    if (event.type === 'turn/start' || (event.type === 'user/message' && event.data.source.kind === 'user')) {
      queueMicrotask(() => {
        void markBranchStarted(ctx, writes, session.id).catch((error) => {
          ctx.logger.warn(`solo-thinking: failed to mark branch started: ${renderError(error)}`)
        })
      })
    }
    if (event.type === 'turn/end') {
      queueMicrotask(() => {
        void recoverIncompleteOperation(ctx, writes, session.id).catch((error) => {
          ctx.logger.warn(`solo-thinking: failed to recover transient state: ${renderError(error)}`)
        })
      })
```

</details>

**依据 2 · 源码核查**：[src/index.ts:443-459](https://github.com/fredalxin/dsh-solo-thinking/blob/a77f3bb45ae8557df8a849e03ca0ed0b2d1a9e5d/src/index.ts#L443-L459)

针对待交接分支的工具

<details>
<summary>查看原文（17行）</summary>

```text
  ctx.tools.register(defineTool({
    name: 'thinking_fork_handoff',
    description: 'Complete a human-requested child split with the parent Agent\'s targeted inherited Handoff. Only the exact pending child may be completed.',
    parameters: {
      childId: {
        type: 'string',
        required: true,
        description: 'Exact pending child node id from the split request.',
      },
      handoff: {
        type: 'string',
        required: true,
        description: 'Child-specific Markdown Handoff: objective/scope, confirmed conclusions, evidence/artifacts, unresolved questions, risks/assumptions, and recommended first action.',
      },
    },
    output: outputContract('Fork Handoff result'),
    execute: async (args, exec) => {
```

</details>

#### 缺口

- 中断后恢复及并发分支未测
  **影响**：可能出现分支停在临时状态
  **进一步探讨**：模拟空白分支与已返分支，核事件流

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 何时回到原会话更省事？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

对子分支执行 return 时，组件先使该节点进入 returned，再向对应父会话追加插件来源的交接消息。父会话活跃时写当前事件流；不活跃且持久化服务可用时追加到存档。所有分支的状态更新与父通知是可区分记录。试用时分别核父会话在线、关闭和重新载入能否读回交接，若返回后仍误开放分支或交接丢失就回原会话手工整理。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:379-391](https://github.com/fredalxin/dsh-solo-thinking/blob/a77f3bb45ae8557df8a849e03ca0ed0b2d1a9e5d/src/index.ts#L379-L391)

结束与活动投影边界

<details>
<summary>查看原文（13行）</summary>

```text
      await appendSpace(ctx, liveSessions(ctx, ended), ended)
      return success('Thinking space ended. Start a new brainstorm in any former branch Session when ready.', ended)
    })
  }

  ctx.inject(['sessionProjections'], (projectionCtx) => projectionCtx.sessionProjections.register({
    key: THINKING_PROJECTION,
    schema: thinkingSpaceSchema.nullable(),
    init: () => null as ThinkingSpace | null,
    apply: (state, event) => event.type === THINKING_STATE_EVENT ? event.data.space : state,
    view: (state) => state?.endedAt === undefined ? state : null,
    stateVersion: 1,
  }))
```

</details>

**依据 2 · 源码核查**：[src/index.ts:358-370](https://github.com/fredalxin/dsh-solo-thinking/blob/a77f3bb45ae8557df8a849e03ca0ed0b2d1a9e5d/src/index.ts#L358-L370)

状态变更与定位父会话。

<details>
<summary>查看原文（13行）</summary>

```text
  const returnThinking = async (agent: Agent, handoff: string): Promise<ToolResult> => {
    const initial = requireSpace(ctx, agent)
    return serializeWrite(writes, initial.space.rootSessionId, async () => {
      const located = requireSpace(ctx, agent)
      const next = returnNode(located.space, located.node.id, handoff, config, Date.now())
      const parent = nodeById(next, located.node.parentId!)
      await appendSpace(ctx, liveSessions(ctx, next), next, {
        sessionId: parent.sessionId,
        branchTitle: located.node.title,
        handoff,
      })

      return success(`Returned "${located.node.title}" to its parent and sealed the branch.`, next)
```

</details>

**依据 3 · 源码核查**：[src/index.ts:811-819](https://github.com/fredalxin/dsh-solo-thinking/blob/a77f3bb45ae8557df8a849e03ca0ed0b2d1a9e5d/src/index.ts#L811-L819)

在线会话追加及无持久化分支。

```text
  const live = new Map(sessions.map((session) => [session.id, session]))
  for (const session of sessions) {
    const current = foldThinkingSpace(session.events)
    if (current?.revision !== space.revision) session.append(THINKING_STATE_EVENT, { space })
    if (notice?.sessionId === session.id) appendReturnNotice(session, notice)
  }

  const persistence = ctx.get('sessionPersistence')
  if (!persistence) return
```

**依据 4 · 源码核查**：[src/index.ts:821-846](https://github.com/fredalxin/dsh-solo-thinking/blob/a77f3bb45ae8557df8a849e03ca0ed0b2d1a9e5d/src/index.ts#L821-L846)

非活动会话的存档追加。

<details>
<summary>查看原文（26行）</summary>

```text
  for (const node of space.nodes) {
    const sessionId = SessionId(node.sessionId)
    if (live.has(sessionId)) continue

    const stored = await persistence.load(sessionId)
    const events: SessionEvent[] = []
    let seq = stored.events.length
    const current = foldThinkingSpace(stored.events)
    if (current?.revision !== space.revision) {
      events.push({
        type: THINKING_STATE_EVENT,
        seq: seq++,
        time: Date.now(),
        data: { space: structuredClone(space) },
      })
    }
    if (notice?.sessionId === sessionId) {
      events.push({
        type: 'user/message',
        seq: seq++,
        time: Date.now(),
        data: createReturnNoticeMessage(notice),
        surfaceOp: 'append',
      })
    }
    if (events.length > 0) await persistence.append(sessionId, events)
```

</details>

**依据 5 · 源码核查**：[src/index.ts:850-864](https://github.com/fredalxin/dsh-solo-thinking/blob/a77f3bb45ae8557df8a849e03ca0ed0b2d1a9e5d/src/index.ts#L850-L864)

父会话的插件交接文本。

<details>
<summary>查看原文（15行）</summary>

```text
function appendReturnNotice(session: Session, notice: ReturnNotice): void {
  session.append('user/message', createReturnNoticeMessage(notice), { surfaceOp: 'append' })
}

function createReturnNoticeMessage(notice: ReturnNotice) {
  return createUserMessage({
    content: [{
      type: 'text',
      text: `# Handoff returned from ${notice.branchTitle}\n\n${notice.handoff.trim()}`,
    }],
    source: {
      kind: 'plugin',
      plugin: RETURN_NOTICE_SOURCE,
      form: 'notice',
      summary: boundContextSummary(`Handoff returned from ${notice.branchTitle}`),
```

</details>

#### 缺口

- 额外模型轮次和退出状态未测
  **影响**：简单问题可能增加管理动作
  **进一步探讨**：比较原会话与两分支记录、时间和退出

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
