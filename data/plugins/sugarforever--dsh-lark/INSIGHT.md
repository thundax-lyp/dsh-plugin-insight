# DSH 飞书与 Lark 渠道

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[155df87](https://github.com/sugarforever/dsh-lark/tree/155df87e283bfdc90a79fb4ad5debc417cbe9082)

<!-- BEGIN META -->
[![GitHub ★ 26](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=26&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/sugarforever/dsh-lark) [![npm 30d 387](https://img.shields.io/static/v1?label=npm+30d&message=387&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@sugarforever/dsh-lark) [![最新发布 2026-09-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@sugarforever/dsh-lark)
<!-- END META -->

> **功能**：固定渠道可把飞书会话关联到 DSH Agent，并有运行设置页。

> **亮点**：固定渠道可把飞书会话关联到 DSH Agent，并有运行设置页。 [Q01](#research-q01)

> **主要限制**：平台重投和重启未回放。[Q02](#research-q02)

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
  - [Q01 · 飞书私聊和群消息怎样进入 DSH 并回复原目标？](#detail-section-11)
  - [Q02 · 启动与切换怎样避免积累旧运行？](#detail-section-12)
  - [Q03 · 如何试用及撤回平台接入？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要把经授权的飞书对话交给 DSH 助手的维护者

人工把对话转交助手并复制结果。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 渠道 | 连接飞书会话和 Agent | 需平台授权和完整宿主服务 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 宿主与已授权应用 | 必需 | 接入能力 | 回原入口 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 对照 | 验证两个测试对话 | 核实际结果 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 宿主已有资源 | 配置、运行和复核 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 用途 | 源码有对应链路 | 实际收益未测 |

> **思考**：平台重投和重启未回放。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：固定渠道可把飞书会话关联到 DSH Agent，并有运行设置页。 [Q01](#research-q01)

应用接线依赖 agents、sessions、持久化、模型、工作区和连接材料。渠道维护去重窗口，运行层可停止旧实例，卸载时释放。凭据、权限和真实平台回执分别检查。

<a id="detail-section-5"></a>

### 1.4 主要限制

平台重投和重启未回放。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

若会话误路由、权限或停用状态无法核实，就断开测试渠道。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查。宿主与用户收益未执行。

- 已检查：作者 README、包清单、源码路径 package.json、src/conversation.ts、src/index.ts、src/channel.ts、src/runtime.ts、src/config.ts、src/harness.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根组件及对应 DSH 入口。
- 下一步：先限测试应用和聊天，以普通内容验证消息到达、返回目标与重启恢复。观察断开后是否仍往来，检查平台授权实际撤销及旧宿主会话留存。发现误转发或停止失败就改回人工工作流。

**分析版本**

- **仓库**：[sugarforever/dsh-lark](https://github.com/sugarforever/dsh-lark)
- **版本号**：0.2.6（[固定提交 155df87](https://github.com/sugarforever/dsh-lark/tree/155df87e283bfdc90a79fb4ad5debc417cbe9082)）
- **版本日期**：2026-09-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

分别核会话、平台授权和模型供应商记录。[Q03](#research-q03)

先限测试应用和聊天，以普通内容验证消息到达、返回目标与重启恢复。观察断开后是否仍往来，检查平台授权实际撤销及旧宿主会话留存。发现误转发或停止失败就改回人工工作流。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 5 | 708 | — | — | 6716 |
| .js | source | 1 | 625 | 611 | 63 | — |
| .ts | source | 13 | 953 | 858 | 21 | — |
| .tsx | source | 1 | 266 | 240 | 3 | — |
| .ts | test | 9 | 1028 | 928 | 6 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/sugarforever/dsh-lark/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/sugarforever/dsh-lark/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/sugarforever/dsh-lark/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核对DSH 飞书与 Lark 渠道的固定入口、可验证工作流及采用成本。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 飞书私聊和群消息怎样进入 DSH 并回复原目标？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

SDK 以配置域启动 WebSocket，向 SDK 传群提及要求及群允许名单，禁用仅凭全员提及触发；私聊另传 open、allowlist 或 disabled 及私聊名单。插件默认要求提及且私聊为 open，实际策略过滤由 SDK 和飞书应用部署决定。进入 message handler 后，桥按平台域与 chatId，以及存在时的 threadId 选用 DSH 会话；同一普通群会话共享该群的会话键，没有按发送者分出 DSH 会话。桥等待 Agent 空闲，将消息正文交给 followup，再等待空闲、刷会话日志，只接受已完成且非空的助手文本。成功时向原 chatId 发送 Markdown，并关联原 messageId；有 threadId 时启用线程回复。处理失败或 Markdown 发送失败时尝试向同一目标发错误文本，错误文本再失败则只记日志。这些接线说明代码意图，实际群策略、线程呈现和投递结果仍待授权环境验证。

#### 证据与依据

**依据 1 · 源码核查**：[src/config.ts:64-72](https://github.com/sugarforever/dsh-lark/blob/155df87e283bfdc90a79fb4ad5debc417cbe9082/src/config.ts#L64-L72)

私聊 open 和群提及要求的默认设置。

```text
  return {
    appId: config.appId ?? '',
    appSecretRef,
    domain: config.domain ?? 'feishu',
    requireMention: config.requireMention ?? true,
    dmMode: config.dmMode ?? 'open',
    groupAllowlist: config.groupAllowlist ?? [],
    dmAllowlist: config.dmAllowlist ?? [],
    errorMessage,
```

**依据 2 · 源码核查**：[src/channel.ts:24-44](https://github.com/sugarforever/dsh-lark/blob/155df87e283bfdc90a79fb4ad5debc417cbe9082/src/channel.ts#L24-L44)

SDK WebSocket、群／私聊策略及去重接线。

<details>
<summary>查看原文（21行）</summary>

```text
  const channel = factory({
    appId: config.appId,
    appSecret: config.appSecret,
    transport: 'websocket',
    domain: config.domain === 'lark' ? Domain.Lark : Domain.Feishu,
    source: 'dsh-lark',
    loggerLevel: LoggerLevel.info,
    handshakeTimeoutMs: 15_000,
    policy: {
      requireMention: config.requireMention,
      dmMode: config.dmMode,
      groupAllowlist: config.groupAllowlist,
      dmAllowlist: config.dmAllowlist,
      respondToMentionAll: false,
    },
    safety: {
      chatQueue: { enabled: true },
      staleMessageWindowMs: 5 * 60_000,
      dedup: { ttl: 10 * 60_000, maxEntries: 10_000 },
    },
  })
```

</details>

**依据 3 · 源码核查**：[src/conversation.ts:12-23](https://github.com/sugarforever/dsh-lark/blob/155df87e283bfdc90a79fb4ad5debc417cbe9082/src/conversation.ts#L12-L23)

按聊天或话题构造会话键。

<details>
<summary>查看原文（12行）</summary>

```text
export function conversationKey(message: ConversationMessage): string {
  return message.threadId === undefined
    ? `chat:${message.chatId}`
    : `thread:${message.chatId}:${message.threadId}`
}

export function toSessionId(domain: DomainName, key: string): SessionId {
  const digest = createHash('sha256').update(`${domain}\0${key}`).digest('hex').slice(0, 40)
  // v2 sessions include the Harness workspace and agent-preset composition.
  // Keep them separate from sessions created by releases that lacked it.
  return SessionId(`lark-v2-${digest}`)
}
```

</details>

**依据 4 · 源码核查**：[src/harness.ts:63-78](https://github.com/sugarforever/dsh-lark/blob/155df87e283bfdc90a79fb4ad5debc417cbe9082/src/harness.ts#L63-L78)

从平台消息到宿主 followup、持久化和响应。

<details>
<summary>查看原文（16行）</summary>

```text
  async reply(message: InboundMessage): Promise<string> {
    const key = conversationKey(message)
    const handle = await this.getOrCreate(key)
    const agent = handle.agent
    await agent.whenIdle()
    const firstSeq = agent.session.seq
    agent.followup(createUserMessage({
      content: [{ type: 'text', text: message.content }],
      source: { kind: 'user' },
    }))
    await agent.whenIdle()
    await this.deps.sessions.flush(agent.session)
    const result = summarizeTurn(eventsFrom(agent.session, firstSeq), firstSeq)
    if (!result.ok) throw new Error('Harness turn did not produce a successful assistant response')
    return result.text
  }
```

</details>

**依据 5 · 源码核查**：[src/conversation.ts:33-51](https://github.com/sugarforever/dsh-lark/blob/155df87e283bfdc90a79fb4ad5debc417cbe9082/src/conversation.ts#L33-L51)

非空输出和完成状态的判断。

<details>
<summary>查看原文（19行）</summary>

```text
export function summarizeTurn(events: readonly EventLike[], firstSeq: number): TurnSummary {
  let text = ''
  let completed = false
  let failed = false
  for (const event of events) {
    if (event.seq < firstSeq) continue
    if (event.type === 'assistant/message') {
      const message = event.data.message as { content?: Array<{ type: string; text?: string }> } | undefined
      const next = message?.content?.filter(block => block.type === 'text').map(block => block.text ?? '').join('') ?? ''
      if (next !== '') text = next
    }
    if (event.type === 'turn/end') {
      const reason = event.data.reason as { kind?: string } | undefined
      completed = reason?.kind === 'completed'
      failed = reason?.kind === 'error' || reason?.kind === 'cancelled'
    }
  }
  return { text, ok: completed && !failed && text !== '' }
}
```

</details>

**依据 6 · 源码核查**：[src/channel.ts:46-64](https://github.com/sugarforever/dsh-lark/blob/155df87e283bfdc90a79fb4ad5debc417cbe9082/src/channel.ts#L46-L64)

正常回原聊天及线程，失败尝试同目标错误回执。

<details>
<summary>查看原文（19行）</summary>

```text
  const unsubscribers = [
    channel.on('message', async (message: NormalizedMessage) => {
      const replyInThread = message.threadId !== undefined
      try {
        const text = await bridge.reply(message)
        await channel.send(message.chatId, { markdown: text }, {
          replyTo: message.messageId,
          replyInThread,
        })
      } catch (error: unknown) {
        logError(`dsh-lark: message handling failed: ${error instanceof Error ? error.message : String(error)}`)
        await channel.send(message.chatId, { text: config.errorMessage }, {
          replyTo: message.messageId,
          replyInThread,
        }).catch((sendError: unknown) => {
          logError(`dsh-lark: fallback reply failed: ${sendError instanceof Error ? sendError.message : String(sendError)}`)
        })
      }
    }),
```

</details>

#### 缺口

- 实际平台的群提及、群名单和私聊模式未验证
  **影响**：SDK 归一化与实际应用权限会决定消息能否进入处理器
  **进一步探讨**：在授权试验中用模拟 SDK 分支和私聊、群、话题样本记录放行与拒绝，再由部署人员核正式配置
- 真实线程回复和发送失败结果未验证
  **影响**：正常发送与错误回执可能分别失败，宿主日志不代表平台已送达
  **进一步探讨**：用离线 SDK 替身核对原聊天、原消息号及线程选项，分别模拟模型未产出和两次发送失败

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 启动与切换怎样避免积累旧运行？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

应用接线依赖 agents、sessions、持久化、模型、工作区和连接材料。渠道维护去重窗口，运行层可停止旧实例，卸载时释放。凭据、权限和真实平台回执分别检查。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:29-43](https://github.com/sugarforever/dsh-lark/blob/155df87e283bfdc90a79fb4ad5debc417cbe9082/src/index.ts#L29-L43)

宿主依赖与缺失。

<details>
<summary>查看原文（15行）</summary>

```text
export async function apply(ctx: Context, rawConfig: PluginConfig): Promise<void> {
  const agents = ctx.get('agents')
  const sessions = ctx.get('sessions')
  const sessionPersistence = ctx.get('sessionPersistence')
  const defaultModel = ctx.get('agentDefaultModel')
  const agentPresets = ctx.get('agentPresets')
  const workspaceRegistry = ctx.get('workspaceRegistry')
  const settings = ctx.get('settings')
  const credentials = ctx.get('credentials')
  const webServer = ctx.get('webServer')
  if (agents === undefined || sessions === undefined || sessionPersistence === undefined || defaultModel === undefined || agentPresets === undefined || workspaceRegistry === undefined || settings === undefined || credentials === undefined || webServer === undefined) {
    throw new Error('dsh-lark requires Harness agent, settings, credentials, workspace, and webServer services')
  }

  const namespace = LARK_SETTINGS_NAMESPACE as SettingsNamespace
```

</details>

**依据 2 · 源码核查**：[src/channel.ts:38-46](https://github.com/sugarforever/dsh-lark/blob/155df87e283bfdc90a79fb4ad5debc417cbe9082/src/channel.ts#L38-L46)

事件去重配置。

```text
    },
    safety: {
      chatQueue: { enabled: true },
      staleMessageWindowMs: 5 * 60_000,
      dedup: { ttl: 10 * 60_000, maxEntries: 10_000 },
    },
  })

  const unsubscribers = [
```

**依据 3 · 源码核查**：[src/runtime.ts:77-91](https://github.com/sugarforever/dsh-lark/blob/155df87e283bfdc90a79fb4ad5debc417cbe9082/src/runtime.ts#L77-L91)

运行释放。

<details>
<summary>查看原文（15行）</summary>

```text
      await this.stopCurrent()
      this.snapshot = { state: 'stopped' }
    })
  }

  private enqueue(operation: () => Promise<void>): Promise<void> {
    const result = this.operations.then(operation, operation)
    this.operations = result.catch(() => undefined)
    return result
  }

  private async stopCurrent(): Promise<void> {
    const current = this.current
    this.current = undefined
    if (current !== undefined) await current.stop()
```

</details>

#### 缺口

- 平台重投和重启未回放
  **影响**：供应商重试可能生成重复消息
  **进一步探讨**：从两个可信对话记录收到的唯一事件和回应

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何试用及撤回平台接入？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

先限测试应用和聊天，以普通内容验证消息到达、返回目标与重启恢复。观察断开后是否仍往来，检查平台授权实际撤销及旧宿主会话留存。发现误转发或停止失败就改回人工工作流。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:91-101](https://github.com/sugarforever/dsh-lark/blob/155df87e283bfdc90a79fb4ad5debc417cbe9082/src/index.ts#L91-L101)

设置路由和实例销毁。

<details>
<summary>查看原文（11行）</summary>

```text
  ctx.effect(() => webServer.register({
    kind: 'exact',
    path: STATUS_PATH,
    handler: (req, res) => handleStatusRequest(req, res, api),
  }), 'dsh-lark: status route')
  ctx.effect(() => webServer.register({
    kind: 'exact',
    path: APPLY_PATH,
    handler: (req, res) => handleApplyRequest(req, res, api),
  }), 'dsh-lark: apply route')
  ctx.effect(() => () => runtime.dispose(), 'dsh-lark: runtime')
```

</details>

**依据 2 · 源码核查**：[src/runtime.ts:77-91](https://github.com/sugarforever/dsh-lark/blob/155df87e283bfdc90a79fb4ad5debc417cbe9082/src/runtime.ts#L77-L91)

实际停止路径。

<details>
<summary>查看原文（15行）</summary>

```text
      await this.stopCurrent()
      this.snapshot = { state: 'stopped' }
    })
  }

  private enqueue(operation: () => Promise<void>): Promise<void> {
    const result = this.operations.then(operation, operation)
    this.operations = result.catch(() => undefined)
    return result
  }

  private async stopCurrent(): Promise<void> {
    const current = this.current
    this.current = undefined
    if (current !== undefined) await current.stop()
```

</details>

#### 缺口

- 平台撤权及账单未知
  **影响**：停插件与已发消息留存是不同状态
  **进一步探讨**：分别核会话、平台授权和模型供应商记录

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)
