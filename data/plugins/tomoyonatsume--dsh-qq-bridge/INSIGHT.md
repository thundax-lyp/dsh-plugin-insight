# DSH QQ Bridge

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[6e13f95](https://github.com/TomoyoNatsume/dsh-qq-bridge/tree/6e13f95415bf58c9534b4616ed074087dc5e5631)

<!-- BEGIN META -->
[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/TomoyoNatsume/dsh-qq-bridge) [![npm 30d 1,160](https://img.shields.io/static/v1?label=npm+30d&message=1%2C160&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@yachangchang/dsh-qq-bridge) [![最新发布 2026-09-07](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-07&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@yachangchang/dsh-qq-bridge)
<!-- END META -->

> **功能**：把 QQ 消息送入 DeepSeek Harness Agent，并将结果回复到原聊天。

> **亮点**：[Q01](#research-q01) 将授权消息、原宿主会话和同渠道回复组合为一个流程。

> **主要限制**：[Q02](#research-q02) 的群会话以群为键，[Q03](#research-q03) 的超时回执也不会保证宿主停止。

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
  - [Q01 · 授权操作者如何从 QQ 发一条任务并看到原会话回复？](#detail-section-11)
  - [Q02 · 平台、发送者授权和会话归属分别由哪些条件决定？](#detail-section-12)
  - [Q03 · 连接成功、任务回执、超时和停用如何区分？](#detail-section-13)
  - [Q04 · 什么时候值得把手机入口保留，如何证明没有多一套复杂运维？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 的操作者在手机上需要向自己的 DSH 发一条短查询。

通过自有 Web 客户端完成任务并检查结果。QQ 桥增加移动入口，但也增加平台、会话隐私和送达链路。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 消息转接 | 把授权内容送入宿主 | 需受控平台和白名单 |
| 会话续接 | 保留同一私聊或群聊上下文 | 群会话可能由多人共享 |
| 回复与停用 | 回传结果和释放连接 | 发送成功和宿主完成分开检查 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| AgentLoop、Presets、SessionQuery | 必需 | 管理任务会话 | 不能接入宿主 |
| 授权 QQ Bot 或 OneBot | 二选一 | 收发获授权消息 | 桥挂载但不能收发 |
| 自有受控工作区 | 采用条件 | 限制可触及的数据 | 维持原 Web 入口 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理员用私有通道和短合成文本 | 权限与宿主状态可查 |
| 发送 | 用测试身份请求并观察三层状态 | 等待原聊天收到实际结果 |
| 退出 | 出现不一致时停桥回 Web | 以宿主终态确认未重复执行 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主和通道资源 | 授权和隔离配置 | 费用未知 |
| 持续 | 模型及平台连接 | 维护账号和通道 | 恢复时延未知 |
| 失败恢复 | 可能重复请求服务 | 检查回执和宿主并停止 | 不保证重发安全 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 移动入口 | 授权消息接回宿主 | 真实用时和任务稳定性 |
| 结果反馈 | 宿主完成后按作用域回复 | 平台实际送达 |
| 会话处理 | 区分群和私聊以及超时 | 复杂工作区隔离和底层取消 |

> **思考**：[Q02](#research-q02) 的群会话以群为键，[Q03](#research-q03) 的超时回执也不会保证宿主停止。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将授权消息、原宿主会话和同渠道回复组合为一个流程。

[Q03](#research-q03) 将外部通道和宿主任务生命周期分开，[Q02](#research-q02) 的作用域必须由部署者理解。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的群会话以群为键，[Q03](#research-q03) 的超时回执也不会保证宿主停止。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 建议限定私聊和无业务数据操作，所有异常先回宿主确认再试。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已静态核查消息桥和宿主连接，平台、发送效果及宿主均待验。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、src/handlers/agent.ts、src/plugin.ts、src/router.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定包入口、授权、路由、会话和停用源码；没有实际发送消息或登录任何账号。
- 下一步：仅用自有受控通道与合成短文本验证鉴权、回复与退出。

**分析版本**

- **仓库**：[TomoyoNatsume/dsh-qq-bridge](https://github.com/TomoyoNatsume/dsh-qq-bridge)
- **版本号**：1.0.6（[固定提交 6e13f95](https://github.com/TomoyoNatsume/dsh-qq-bridge/tree/6e13f95415bf58c9534b4616ed074087dc5e5631)）
- **版本日期**：2026-09-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 比较三阶段可观测输出，若仍无法区分漏发、迟到或任务错误，应保留 Web。

仅用自有受控通道与合成短文本验证鉴权、回复与退出。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 16 | 1894 | — | — | 18085 |
| .js | source | 3 | 993 | 924 | 5 | — |
| .ts | source | 35 | 7211 | 6274 | 286 | — |
| .ts | test | 30 | 3985 | 3512 | 56 | — |

</details>

**活跃度**

[![Issue 未关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/TomoyoNatsume/dsh-qq-bridge/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/TomoyoNatsume/dsh-qq-bridge/issues?q=is%3Aissue+created%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/TomoyoNatsume/dsh-qq-bridge/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：拥有自管 DSH 的操作者能否通过已授权 QQ 私聊完成短任务，如何区分接收、处理完毕和实际送达？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 授权操作者如何从 QQ 发一条任务并看到原会话回复？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

自管 DSH 的授权操作者在手机端临时需要一项短查询，可通过已经配置好的 QQ 渠道投递，Bridge 在宿主运行 Agent 并按消息类型回复。相比回电脑打开 Web 或手工复制对话，增量是接收入口、Agent 执行及同渠道回复由一个可管理的桥串起来。默认 bundle 挂载并不自动启动桥，配置完成后由运行实例选传输与管理员身份；界面就绪不表示平台已连。

#### 证据与依据

**依据 1 · 源码核查**：[src/plugin.ts:151-163](https://github.com/TomoyoNatsume/dsh-qq-bridge/blob/6e13f95415bf58c9534b4616ed074087dc5e5631/src/plugin.ts#L151-L163)

注入 Agent 与会话服务，配置驱动桥接，释放时停用运行实例。

<details>
<summary>查看原文（13行）</summary>

```text
export const name = 'dsh-qq-bridge'
export const inject = ['agentLoop', 'agentPresets', 'sessionQuery']

export async function apply(ctx: DshCtx, options: DshQqBridgeConfig): Promise<() => Promise<void>> {
  console.info('请到Web UI的设置中配置<QQ bridge>')
  const entry = DshQqBridgeConfig.parse(options)
  const runtime = createBridgeRuntime(ctx)
  const settings = await installQqBridgeSettings(ctx, entry, (next) => runtime.reconcile(next))
  if (settings === undefined) await runtime.reconcile(entry)
  return async () => {
    settings?.dispose()
    await runtime.dispose()
  }
```

</details>

**依据 2 · 源码核查**：[src/plugin.ts:215-241](https://github.com/TomoyoNatsume/dsh-qq-bridge/blob/6e13f95415bf58c9534b4616ed074087dc5e5631/src/plugin.ts#L215-L241)

选择平台身份、白名单和出站传输，再构建路由。

<details>
<summary>查看原文（27行）</summary>

```text
async function startQqBridge(ctx: DshCtx, cfg: DshQqBridgeConfig): Promise<() => Promise<void>> {
  assertPlatformConfig(cfg)
  const officialMode = cfg.platform === 'official'
  const adminTarget: MessageTargetId = officialMode ? cfg.official.adminOpenId : cfg.access.adminQq

  const gate = new AccessGate({
    adminQq: cfg.access.adminQq,
    adminId: adminTarget,
    allowlist: officialMode ? cfg.official.allowlistOpenIds : cfg.access.allowlist,
    commandPrefix: cfg.access.commandPrefix,
    mode: cfg.access.mode,
  })

  const client = createBridgeClient(cfg)
  const notifyAgentReply = agentReplyNotificationsEnabled(cfg)
  const replyNotifier = notifyAgentReply
    ? createAgentReplyNotifier(ctx, client, adminTarget)
    : () => {}

  const outbound: OutboundSender = async (scope, targetId, text, replyTarget) => {
    if (scope === 'private') await client.sendPrivate(targetId, text, replyTarget)
    else await client.sendGroup(targetId, text, replyTarget)
  }
  const interactions = new QqInteractionBridge(outbound, cfg.access.commandPrefix)
  const unregisterInteractions = interactions.register(ctx)
  const webActivity = DshWebActivityGate.register(ctx)
  const router = new MessageRouter(gate, outbound, interactions)
```

</details>

**依据 3 · 源码核查**：[src/router.ts:61-87](https://github.com/TomoyoNatsume/dsh-qq-bridge/blob/6e13f95415bf58c9534b4616ed074087dc5e5631/src/router.ts#L61-L87)

先验证用户和输入，再按私聊或群聊目标回送，发送错误单独记录。

<details>
<summary>查看原文（27行）</summary>

```text
  async route(evt: OnebotMessageEvent): Promise<boolean> {
    if (!this.gate.allow(evt)) return false

    const scope: 'private' | 'group' = evt.message_type === 'private' ? 'private' : 'group'
    const payload = this.gate.stripPrefix(evt.raw_message)
    if (payload === null) return false

    const targetId = scope === 'private' ? evt.user_id : evt.group_id!
    const respond = async (text: string): Promise<void> => {
      try {
        await this.outbound(scope, targetId, text, evt.reply_target)
      } catch (err) {
        console.warn(
          `[dsh-qq-bridge] failed to send ${scope} message to ${targetId}: ${
            err instanceof Error ? err.message : String(err)
          }`,
        )
      }
    }

    const ctx: HandlerContext = {
      userId: evt.user_id,
      scope,
      groupId: evt.group_id,
      payload,
      respond,
    }
```

</details>

**依据 4 · 源码核查**：[src/handlers/agent.ts:123-173](https://github.com/TomoyoNatsume/dsh-qq-bridge/blob/6e13f95415bf58c9534b4616ed074087dc5e5631/src/handlers/agent.ts#L123-L173)

建立工作会话、等待宿主空闲并处理回执、结果及错误。

<details>
<summary>查看原文（51行）</summary>

```text
  async run(ctx: HandlerContext): Promise<void> {
    const sessionKey = sessionKeyOf(ctx)
    const styleSkill = this.nextQqStyleSkillInjection(sessionKey)
    const payload = formatQqReplyStyleSkillPrompt(ctx.payload, styleSkill)
    const gate = this.opts.webActivityGate
    if (gate?.isBusy()) {
      await this.respondChunk(ctx, this.opts.webBusyMessage ?? '当前 Web 会话正在运行，请稍后...')
      await gate.enqueueWhenIdle(() => this.runAgentTurn(ctx, sessionKey, payload))
      return
    }
    await this.runAgentTurn(ctx, sessionKey, payload)
  }

  private async runAgentTurn(ctx: HandlerContext, sessionKey: string, payload: string): Promise<void> {
    const ackMessage = this.opts.ackMessage ?? '收到，正在处理...'
    const timeoutMs = this.opts.timeoutMs
    const timeoutMessage = this.opts.timeoutMessage ?? 'agent 无响应，请稍后重试。'
    let active = true
    try {
      if (ackMessage) await this.respondChunk(ctx, ackMessage)
      const canStreamText = this.opts.streamText && !this.opts.controlDispatcher
      if (!canStreamText) {
        // AgentExecutor.run resolve 即本轮完成标志:DSH executor 在内部等待 agent.whenIdle()。
        const result = await withTimeout(this.executor.run(sessionKey, payload), timeoutMs)
        active = false
        await this.respondAgentOutput(ctx, sessionKey, result || '(no output)')
        return
      }

      const streamedText: string[] = []
      // 分段返回:agent 边产出边回发,用户不必等整轮结束。
      // 默认只回发「思考结果」(kind='text');思考过程(reasoning)默认忽略,
      // 避免逐 token 的思考增量在聊天框刷屏。可用 streamReasoning 开启。
      const result = await withTimeout(this.executor.run(sessionKey, payload, (chunk, kind) => {
        if (!active) return
        if (kind === 'reasoning' && !this.opts.streamReasoning) return
        if (kind === 'text') streamedText.push(chunk)
        void this.respondChunk(ctx, chunk)
      }), timeoutMs)
      active = false
      const final = result || '(no output)'
      // 若流式 text 分段已经覆盖最终结果,不再重复发送最终完整版。
      if (streamedText.join('').trim() === final.trim()) return
      // 最终结果(若与已分段内容不同,回发最终完整版作为收尾;超长自动拆分)。
      await this.respondAgentOutput(ctx, sessionKey, final)
    } catch (err) {
      active = false
      const message = err instanceof AgentTimeoutError
        ? timeoutMessage
        : `agent error: ${err instanceof Error ? err.message : String(err)}`
      await this.respondChunk(ctx, message)
```

</details>

#### 缺口

- 真实消息、回复身份和宿主均未跑通
  **影响**：不能确认安装后发出消息即可到达
  **进一步探讨**：使用自有隔离通道和短文本，逐段看授权、宿主和目标回复

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 平台、发送者授权和会话归属分别由哪些条件决定？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

固定配置有官方机器人和 NapCat/OneBot 两条路径，分别使用平台用户身份下的白名单。入站先检查发送者，再按消息类型形成会话键，私聊按用户、群聊按群；授权发送者可触发群会话，但这不把同群不同人的上下文拆开。平台认证、群成员行为和宿主 Agent 权限需要独立限制。未知部署应先使用自己的受控官方私聊，避免让溢出权限或业务材料进入外部聊天。

#### 证据与依据

**依据 1 · 源码核查**：[src/plugin.ts:215-241](https://github.com/TomoyoNatsume/dsh-qq-bridge/blob/6e13f95415bf58c9534b4616ed074087dc5e5631/src/plugin.ts#L215-L241)

选择平台身份、白名单和出站传输，再构建路由。

<details>
<summary>查看原文（27行）</summary>

```text
async function startQqBridge(ctx: DshCtx, cfg: DshQqBridgeConfig): Promise<() => Promise<void>> {
  assertPlatformConfig(cfg)
  const officialMode = cfg.platform === 'official'
  const adminTarget: MessageTargetId = officialMode ? cfg.official.adminOpenId : cfg.access.adminQq

  const gate = new AccessGate({
    adminQq: cfg.access.adminQq,
    adminId: adminTarget,
    allowlist: officialMode ? cfg.official.allowlistOpenIds : cfg.access.allowlist,
    commandPrefix: cfg.access.commandPrefix,
    mode: cfg.access.mode,
  })

  const client = createBridgeClient(cfg)
  const notifyAgentReply = agentReplyNotificationsEnabled(cfg)
  const replyNotifier = notifyAgentReply
    ? createAgentReplyNotifier(ctx, client, adminTarget)
    : () => {}

  const outbound: OutboundSender = async (scope, targetId, text, replyTarget) => {
    if (scope === 'private') await client.sendPrivate(targetId, text, replyTarget)
    else await client.sendGroup(targetId, text, replyTarget)
  }
  const interactions = new QqInteractionBridge(outbound, cfg.access.commandPrefix)
  const unregisterInteractions = interactions.register(ctx)
  const webActivity = DshWebActivityGate.register(ctx)
  const router = new MessageRouter(gate, outbound, interactions)
```

</details>

**依据 2 · 源码核查**：[src/router.ts:61-87](https://github.com/TomoyoNatsume/dsh-qq-bridge/blob/6e13f95415bf58c9534b4616ed074087dc5e5631/src/router.ts#L61-L87)

先验证用户和输入，再按私聊或群聊目标回送，发送错误单独记录。

<details>
<summary>查看原文（27行）</summary>

```text
  async route(evt: OnebotMessageEvent): Promise<boolean> {
    if (!this.gate.allow(evt)) return false

    const scope: 'private' | 'group' = evt.message_type === 'private' ? 'private' : 'group'
    const payload = this.gate.stripPrefix(evt.raw_message)
    if (payload === null) return false

    const targetId = scope === 'private' ? evt.user_id : evt.group_id!
    const respond = async (text: string): Promise<void> => {
      try {
        await this.outbound(scope, targetId, text, evt.reply_target)
      } catch (err) {
        console.warn(
          `[dsh-qq-bridge] failed to send ${scope} message to ${targetId}: ${
            err instanceof Error ? err.message : String(err)
          }`,
        )
      }
    }

    const ctx: HandlerContext = {
      userId: evt.user_id,
      scope,
      groupId: evt.group_id,
      payload,
      respond,
    }
```

</details>

**依据 3 · 源码核查**：[src/handlers/agent.ts:18-22](https://github.com/TomoyoNatsume/dsh-qq-bridge/blob/6e13f95415bf58c9534b4616ed074087dc5e5631/src/handlers/agent.ts#L18-L22)

会话键在私聊和群聊按不同标识生成。

```text

export function sessionKeyOf(ctx: Pick<HandlerContext, 'scope' | 'userId' | 'groupId'>): string {
  return `${ctx.scope}:${ctx.scope === 'private' ? ctx.userId : ctx.groupId}`
}

```

**依据 4 · 作者声明**：[README.md:59-76](https://github.com/TomoyoNatsume/dsh-qq-bridge/blob/6e13f95415bf58c9534b4616ed074087dc5e5631/README.md#L59-L76)

作者说明两条桥接路径和部分会话限制。

<details>
<summary>查看原文（18行）</summary>

````text
dsh-qq-bridge 是一个 DeepSeek Harness（DSH）Web profile 插件，用来把 QQ 消息转成 DSH Agent 会话请求，再把 Agent 回复发回 QQ。最常用的链路是：

```text
QQ 发送消息 -> NapCat / OneBot -> dsh-qq-bridge -> DSH Agent -> QQ 回复
```

默认推荐走 **NapCat / OneBot**：用一个 QQ 号登录 NapCat，然后从手机 QQ 给自己发消息，不需要额外准备机器人小号。也支持双号模式：一个 QQ 登录 NapCat，另一个 QQ 负责发指令。

如果不想使用 NapCat，也可以选择 **腾讯官方 QQ 开放平台机器人**。官方模式不需要扫码登录 NapCat，但需要在 QQ 开放平台创建机器人，并提供 AppID、AppSecret，再通过一次性 `pair <code>` 配对写入管理员 openid。

当前不支持通过 QQ 的“我的电脑”会话完整交互；这类消息可以被日志捕获，但回复会回到当前 QQ 自身，链路不完整。项目背景和架构说明见 [docs/project-overview.md](docs/project-overview.md)，使用导图见 [docs/usage-guide.html](docs/usage-guide.html)。

## 功能

- **QQ 遥控 Agent**：白名单用户可直接在 QQ 里发任务，插件会转成 DSH live session，并把最终回复发回 QQ。
- **工作区、模型、权限和会话控制**：支持 `/dir`、`/new-session`、`/models`、`/model`、`/reasoningEff`、`/permission` 等 bridge 侧指令，也支持用自然语言完成常用切换。
- **定时提醒和 memo**：支持一次性定时任务和备忘记录，数据通过 DSH `storageDomain` 持久化。
- **Web 会话完成提醒**：非 QQ Web 会话结束后，可主动给管理员 QQ 发提醒；QQ 发起的会话只返回实际 Agent 回复。
````

</details>

#### 缺口

- 实际开放平台权限规则及工作区隔离未验证
  **影响**：不支持从白名单推导群内独立上下文或附件私密
  **进一步探讨**：在只含测试参与者的私有环境核对不同会话归属与拒绝结果

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 连接成功、任务回执、超时和停用如何区分？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

桥接可在 Web 忙时排队，执行前发接收回执，随后用宿主 Agent 的真正轮次结果回送。超时用 Promise 竞速并清定时器，未沿这一步取消底层 Agent，不能一看到超时就重复发有副作用的任务。出站失败在路由层独立记录，因此宿主已完成也可能没有收到 QQ 回复。连接故障不会自动使整个宿主卸载，停用时尝试释放桥、Agent 和连接，外部已经发送或已经执行的东西需另行确认。

#### 证据与依据

**依据 1 · 源码核查**：[src/handlers/agent.ts:123-173](https://github.com/TomoyoNatsume/dsh-qq-bridge/blob/6e13f95415bf58c9534b4616ed074087dc5e5631/src/handlers/agent.ts#L123-L173)

建立工作会话、等待宿主空闲并处理回执、结果及错误。

<details>
<summary>查看原文（51行）</summary>

```text
  async run(ctx: HandlerContext): Promise<void> {
    const sessionKey = sessionKeyOf(ctx)
    const styleSkill = this.nextQqStyleSkillInjection(sessionKey)
    const payload = formatQqReplyStyleSkillPrompt(ctx.payload, styleSkill)
    const gate = this.opts.webActivityGate
    if (gate?.isBusy()) {
      await this.respondChunk(ctx, this.opts.webBusyMessage ?? '当前 Web 会话正在运行，请稍后...')
      await gate.enqueueWhenIdle(() => this.runAgentTurn(ctx, sessionKey, payload))
      return
    }
    await this.runAgentTurn(ctx, sessionKey, payload)
  }

  private async runAgentTurn(ctx: HandlerContext, sessionKey: string, payload: string): Promise<void> {
    const ackMessage = this.opts.ackMessage ?? '收到，正在处理...'
    const timeoutMs = this.opts.timeoutMs
    const timeoutMessage = this.opts.timeoutMessage ?? 'agent 无响应，请稍后重试。'
    let active = true
    try {
      if (ackMessage) await this.respondChunk(ctx, ackMessage)
      const canStreamText = this.opts.streamText && !this.opts.controlDispatcher
      if (!canStreamText) {
        // AgentExecutor.run resolve 即本轮完成标志:DSH executor 在内部等待 agent.whenIdle()。
        const result = await withTimeout(this.executor.run(sessionKey, payload), timeoutMs)
        active = false
        await this.respondAgentOutput(ctx, sessionKey, result || '(no output)')
        return
      }

      const streamedText: string[] = []
      // 分段返回:agent 边产出边回发,用户不必等整轮结束。
      // 默认只回发「思考结果」(kind='text');思考过程(reasoning)默认忽略,
      // 避免逐 token 的思考增量在聊天框刷屏。可用 streamReasoning 开启。
      const result = await withTimeout(this.executor.run(sessionKey, payload, (chunk, kind) => {
        if (!active) return
        if (kind === 'reasoning' && !this.opts.streamReasoning) return
        if (kind === 'text') streamedText.push(chunk)
        void this.respondChunk(ctx, chunk)
      }), timeoutMs)
      active = false
      const final = result || '(no output)'
      // 若流式 text 分段已经覆盖最终结果,不再重复发送最终完整版。
      if (streamedText.join('').trim() === final.trim()) return
      // 最终结果(若与已分段内容不同,回发最终完整版作为收尾;超长自动拆分)。
      await this.respondAgentOutput(ctx, sessionKey, final)
    } catch (err) {
      active = false
      const message = err instanceof AgentTimeoutError
        ? timeoutMessage
        : `agent error: ${err instanceof Error ? err.message : String(err)}`
      await this.respondChunk(ctx, message)
```

</details>

**依据 2 · 源码核查**：[src/handlers/agent.ts:244-253](https://github.com/TomoyoNatsume/dsh-qq-bridge/blob/6e13f95415bf58c9534b4616ed074087dc5e5631/src/handlers/agent.ts#L244-L253)

超时竞争只清除计时器。

<details>
<summary>查看原文（10行）</summary>

```text
function withTimeout<T>(promise: Promise<T>, timeoutMs: number | undefined): Promise<T> {
  if (timeoutMs === undefined || !Number.isFinite(timeoutMs) || timeoutMs <= 0) return promise
  let timer: ReturnType<typeof setTimeout> | undefined
  const timeout = new Promise<never>((_, reject) => {
    timer = setTimeout(() => reject(new AgentTimeoutError(timeoutMs)), timeoutMs)
  })
  return Promise.race([promise, timeout]).finally(() => {
    if (timer) clearTimeout(timer)
  })
}
```

</details>

**依据 3 · 源码核查**：[src/router.ts:61-87](https://github.com/TomoyoNatsume/dsh-qq-bridge/blob/6e13f95415bf58c9534b4616ed074087dc5e5631/src/router.ts#L61-L87)

先验证用户和输入，再按私聊或群聊目标回送，发送错误单独记录。

<details>
<summary>查看原文（27行）</summary>

```text
  async route(evt: OnebotMessageEvent): Promise<boolean> {
    if (!this.gate.allow(evt)) return false

    const scope: 'private' | 'group' = evt.message_type === 'private' ? 'private' : 'group'
    const payload = this.gate.stripPrefix(evt.raw_message)
    if (payload === null) return false

    const targetId = scope === 'private' ? evt.user_id : evt.group_id!
    const respond = async (text: string): Promise<void> => {
      try {
        await this.outbound(scope, targetId, text, evt.reply_target)
      } catch (err) {
        console.warn(
          `[dsh-qq-bridge] failed to send ${scope} message to ${targetId}: ${
            err instanceof Error ? err.message : String(err)
          }`,
        )
      }
    }

    const ctx: HandlerContext = {
      userId: evt.user_id,
      scope,
      groupId: evt.group_id,
      payload,
      respond,
    }
```

</details>

**依据 4 · 源码核查**：[src/plugin.ts:298-309](https://github.com/TomoyoNatsume/dsh-qq-bridge/blob/6e13f95415bf58c9534b4616ed074087dc5e5631/src/plugin.ts#L298-L309)

连接失败未冒泡到全插件启动。

<details>
<summary>查看原文（12行）</summary>

```text
  // 连接健康检查失败不应拖垮整个 DSH Host 的插件挂载。
  // NapCat 模式保持静默并在后台自动重连；官方模式仍输出连接引导。
  // 依旧保持插件挂载(WS 端点在时才真正收发),避免瞬时断连导致整棵 tree 回滚。
  let recovery: NapcatRecovery | undefined
  const unsubMessages = client.onMessage((evt: OnebotMessageEvent) => {
    recovery?.observeOnline()
    if (!officialMode && isNapcatSelfKeepAliveMessage(evt.raw_message)) return
    void router.route(evt)
  })
  client.connect().catch((err) => {
    if (officialMode) console.warn(buildOfficialConnectGuidance(cfg, err))
  })
```

</details>

**依据 5 · 源码核查**：[src/plugin.ts:343-360](https://github.com/TomoyoNatsume/dsh-qq-bridge/blob/6e13f95415bf58c9534b4616ed074087dc5e5631/src/plugin.ts#L343-L360)

停用负责释放常驻 Agent、消息订阅、恢复监督及连接。

<details>
<summary>查看原文（18行）</summary>

```text
  return async () => {
    unregisterAgent()
    unregisterBridgeControl()
    unregisterShell()
    unregisterInteractions()
    webActivity.dispose()
    llmAccess.dispose()
    commandsAccess.dispose()
    storageDomainAccess.dispose()
    workspaceAttachment.dispose()
    taskScheduler.dispose()
    recovery?.stop()
    await customMemoryStore.close()
    unsubMessages()
    replyNotifier()
    selfLogInput?.stop()
    await executor.disposeAll() // 释放全部常驻 agent
    await client.disconnect()
```

</details>

#### 缺口

- 断线重试、停止中的任务和真实平台投递未验
  **影响**：不能用回执证明送达或取消
  **进一步探讨**：记录合成任务的宿主终态、发送状态和插件停用日志

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么时候值得把手机入口保留，如何证明没有多一套复杂运维？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

只需尝试一个低风险手机短查询的自管管理员可先观察。首次需要宿主服务、授权的机器人或传输、测试账号和明确的工作区边界；持续需要维护通道凭据、平台连接与模型服务；失败时可退回 Web 直接核对宿主任务，不能通过重发弥补发送不确定。尚无现金和人工用时。可行的对照是同一短查询从接收、完成到送达的三阶段记录；若丢回复时无法区分宿主失败与发送失败，或维护成本大于少切一次设备，就保留 Web。

#### 证据与依据

**依据 1 · 源码核查**：[src/plugin.ts:151-163](https://github.com/TomoyoNatsume/dsh-qq-bridge/blob/6e13f95415bf58c9534b4616ed074087dc5e5631/src/plugin.ts#L151-L163)

注入 Agent 与会话服务，配置驱动桥接，释放时停用运行实例。

<details>
<summary>查看原文（13行）</summary>

```text
export const name = 'dsh-qq-bridge'
export const inject = ['agentLoop', 'agentPresets', 'sessionQuery']

export async function apply(ctx: DshCtx, options: DshQqBridgeConfig): Promise<() => Promise<void>> {
  console.info('请到Web UI的设置中配置<QQ bridge>')
  const entry = DshQqBridgeConfig.parse(options)
  const runtime = createBridgeRuntime(ctx)
  const settings = await installQqBridgeSettings(ctx, entry, (next) => runtime.reconcile(next))
  if (settings === undefined) await runtime.reconcile(entry)
  return async () => {
    settings?.dispose()
    await runtime.dispose()
  }
```

</details>

**依据 2 · 源码核查**：[src/router.ts:61-87](https://github.com/TomoyoNatsume/dsh-qq-bridge/blob/6e13f95415bf58c9534b4616ed074087dc5e5631/src/router.ts#L61-L87)

先验证用户和输入，再按私聊或群聊目标回送，发送错误单独记录。

<details>
<summary>查看原文（27行）</summary>

```text
  async route(evt: OnebotMessageEvent): Promise<boolean> {
    if (!this.gate.allow(evt)) return false

    const scope: 'private' | 'group' = evt.message_type === 'private' ? 'private' : 'group'
    const payload = this.gate.stripPrefix(evt.raw_message)
    if (payload === null) return false

    const targetId = scope === 'private' ? evt.user_id : evt.group_id!
    const respond = async (text: string): Promise<void> => {
      try {
        await this.outbound(scope, targetId, text, evt.reply_target)
      } catch (err) {
        console.warn(
          `[dsh-qq-bridge] failed to send ${scope} message to ${targetId}: ${
            err instanceof Error ? err.message : String(err)
          }`,
        )
      }
    }

    const ctx: HandlerContext = {
      userId: evt.user_id,
      scope,
      groupId: evt.group_id,
      payload,
      respond,
    }
```

</details>

**依据 3 · 源码核查**：[src/handlers/agent.ts:123-173](https://github.com/TomoyoNatsume/dsh-qq-bridge/blob/6e13f95415bf58c9534b4616ed074087dc5e5631/src/handlers/agent.ts#L123-L173)

建立工作会话、等待宿主空闲并处理回执、结果及错误。

<details>
<summary>查看原文（51行）</summary>

```text
  async run(ctx: HandlerContext): Promise<void> {
    const sessionKey = sessionKeyOf(ctx)
    const styleSkill = this.nextQqStyleSkillInjection(sessionKey)
    const payload = formatQqReplyStyleSkillPrompt(ctx.payload, styleSkill)
    const gate = this.opts.webActivityGate
    if (gate?.isBusy()) {
      await this.respondChunk(ctx, this.opts.webBusyMessage ?? '当前 Web 会话正在运行，请稍后...')
      await gate.enqueueWhenIdle(() => this.runAgentTurn(ctx, sessionKey, payload))
      return
    }
    await this.runAgentTurn(ctx, sessionKey, payload)
  }

  private async runAgentTurn(ctx: HandlerContext, sessionKey: string, payload: string): Promise<void> {
    const ackMessage = this.opts.ackMessage ?? '收到，正在处理...'
    const timeoutMs = this.opts.timeoutMs
    const timeoutMessage = this.opts.timeoutMessage ?? 'agent 无响应，请稍后重试。'
    let active = true
    try {
      if (ackMessage) await this.respondChunk(ctx, ackMessage)
      const canStreamText = this.opts.streamText && !this.opts.controlDispatcher
      if (!canStreamText) {
        // AgentExecutor.run resolve 即本轮完成标志:DSH executor 在内部等待 agent.whenIdle()。
        const result = await withTimeout(this.executor.run(sessionKey, payload), timeoutMs)
        active = false
        await this.respondAgentOutput(ctx, sessionKey, result || '(no output)')
        return
      }

      const streamedText: string[] = []
      // 分段返回:agent 边产出边回发,用户不必等整轮结束。
      // 默认只回发「思考结果」(kind='text');思考过程(reasoning)默认忽略,
      // 避免逐 token 的思考增量在聊天框刷屏。可用 streamReasoning 开启。
      const result = await withTimeout(this.executor.run(sessionKey, payload, (chunk, kind) => {
        if (!active) return
        if (kind === 'reasoning' && !this.opts.streamReasoning) return
        if (kind === 'text') streamedText.push(chunk)
        void this.respondChunk(ctx, chunk)
      }), timeoutMs)
      active = false
      const final = result || '(no output)'
      // 若流式 text 分段已经覆盖最终结果,不再重复发送最终完整版。
      if (streamedText.join('').trim() === final.trim()) return
      // 最终结果(若与已分段内容不同,回发最终完整版作为收尾;超长自动拆分)。
      await this.respondAgentOutput(ctx, sessionKey, final)
    } catch (err) {
      active = false
      const message = err instanceof AgentTimeoutError
        ? timeoutMessage
        : `agent error: ${err instanceof Error ? err.message : String(err)}`
      await this.respondChunk(ctx, message)
```

</details>

**依据 4 · 源码核查**：[src/plugin.ts:343-360](https://github.com/TomoyoNatsume/dsh-qq-bridge/blob/6e13f95415bf58c9534b4616ed074087dc5e5631/src/plugin.ts#L343-L360)

停用负责释放常驻 Agent、消息订阅、恢复监督及连接。

<details>
<summary>查看原文（18行）</summary>

```text
  return async () => {
    unregisterAgent()
    unregisterBridgeControl()
    unregisterShell()
    unregisterInteractions()
    webActivity.dispose()
    llmAccess.dispose()
    commandsAccess.dispose()
    storageDomainAccess.dispose()
    workspaceAttachment.dispose()
    taskScheduler.dispose()
    recovery?.stop()
    await customMemoryStore.close()
    unsubMessages()
    replyNotifier()
    selfLogInput?.stop()
    await executor.disposeAll() // 释放全部常驻 agent
    await client.disconnect()
```

</details>

#### 缺口

- 端到端时延、平台变化和重连维护成本未知
  **影响**：仅可观察，不声称聊天入口可长期稳定使用
  **进一步探讨**：在私聊合成任务记录状态、人工用时和退出过程

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
