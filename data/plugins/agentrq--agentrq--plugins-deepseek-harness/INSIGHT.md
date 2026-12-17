# AgentRQ for DSH

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[170f4d0](https://github.com/agentrq/agentrq/tree/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness)

<!-- BEGIN META -->
[![GitHub ★ 1,214](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C214&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/agentrq/agentrq) [![npm 30d 250](https://img.shields.io/static/v1?label=npm+30d&message=250&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@agentrq/dsh-plugin-agentrq) [![最新发布 2026-10-13](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-13&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@agentrq/dsh-plugin-agentrq)
<!-- END META -->

> **功能**：在 DSH 中接入 AgentRQ 工作区工具，自动接收任务并按任务分配会话。

> **亮点**：自动推送可以回到原任务会话，空闲后仍会查任务状态再判断是否回收。主动拉取则把结果交给当前对话。[Q02](#research-q02)

> **主要限制**：相同内容在真正送达前已经记入去重表，打开会话失败时也可能挡住下一次提醒。暂停不会自动停止现有工作。[Q03](#research-q03) [Q04](#research-q04)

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
  - [Q01 · 任务管理工具出现就说明推送已连接吗？](#detail-section-11)
  - [Q02 · 主动拉取和收到推送时，任务会进入同一位置吗？](#detail-section-12)
  - [Q03 · 反复收到同一条消息，能保证只处理一次吗？](#detail-section-13)
  - [Q04 · 暂停能否停止已开始的工作？](#detail-section-14)
  - [Q05 · 分开显示收到和已送入会话，能否减少遗漏？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：多人连续分派工作时，可以在 DSH 里按任务接收后续消息，少做一次人工复制与定位。

手工从任务板复制到独立对话能保留人审环节，但需要自行维护任务和会话的对应关系。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 自动接收 | 按任务路由通知 | 依赖工作区连接 |
| 主动拉取 | 在当前对话返回任务 | 不会自动隔离历史 |
| 终态回收 | 空闲后查状态 | 需要可读任务状态 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 智能体、工具和系统提示服务 | 必需 | 注册与分派 | 插件无法正常加载 |
| 获准工作区地址 | 联网需要 | 接收通知 | 工具可见也可能无推送 |
| 模型和目录 | 新任务需要 | 执行任务 | 需要检查继承来源 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理员隔离测试队列 | 确认无真实待办 |
| 加载 | 宿主连接工作区 | 分别核对工具和推送 |
| 交接 | 用户检查两项任务 | 对照会话和目录 |
| 验收 | 核对终态与在途工作 | 有疑问暂停并人工处理 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 工作区与授权费用未知 | 配置模型和目录 | 准备时长未知 |
| 持续使用 | 推理和网络费用按环境而定 | 检查自动任务 | 单项成本未测 |
| 失败恢复 | 重复推理可能另计费用 | 核对远端和会话 | 排障耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 任务分派 | 按任务标识选择会话 | 实际漏接率 |
| 重复通知 | 有限内存去重 | 重启后重复率 |

> **思考**：相同内容在真正送达前已经记入去重表，打开会话失败时也可能挡住下一次提醒。暂停不会自动停止现有工作。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：自动推送可以回到原任务会话，空闲后仍会查任务状态再判断是否回收。主动拉取则把结果交给当前对话。[Q02](#research-q02)

终态查询前后都比较会话句柄，避免旧查询清理替换后的会话。消息去重仍需要独立确认机制。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

相同内容在真正送达前已经记入去重表，打开会话失败时也可能挡住下一次提醒。暂停不会自动停止现有工作。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

用隔离队列试两项无副作用任务，逐项核对会话和远端状态。遇到投递不明先暂停并检查已启动工作，回到人工分派。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认自动分派与有限去重，真实工作区投递可靠性未测。

- 已检查：作者 README、包清单、源码路径 plugins/deepseek-harness/README.md、plugins/deepseek-harness/package.json、plugins/deepseek-harness/cordis.patch.yml、plugins/deepseek-harness/src/index.ts、plugins/deepseek-harness/src/config.ts、plugins/deepseek-harness/src/sessions.ts、plugins/deepseek-harness/src/client.ts、plugins/deepseek-harness/src/tools.ts 及固定范围 inventory；组件：plugins/deepseek-harness。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：限于 DSH 子包，未验证线上工作区推送、模型结果及账单。
- 下一步：比较主动取任务和自动投递的实际归属，检查同文重发及创建失败后的恢复结果。

**分析版本**

- **仓库**：[agentrq/agentrq](https://github.com/agentrq/agentrq)
- **版本号**：0.2.8（[固定提交 170f4d0](https://github.com/agentrq/agentrq/tree/170f4d0ee2378dd798280f541f566970229aedc7)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

把收到、送入会话和远端终态分开确认，比较相同内容重复出现时的漏接和重复处理。[Q05](#research-q05)

比较主动取任务和自动投递的实际归属，检查同文重发及创建失败后的恢复结果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 1 | 227 | — | — | 3627 |
| .ts | source | 7 | 1294 | 692 | 505 | — |
| .ts | test | 2 | 1029 | 780 | 44 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/agentrq/agentrq/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 49](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=49&color=737b86&logo=github)](https://github.com/agentrq/agentrq/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 49](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=49&color=737b86&logo=github)](https://github.com/agentrq/agentrq/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：任务推送如何进入独立的 DSH 会话？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 任务管理工具出现就说明推送已连接吗？

**研究主题**：场景与需求、依赖、兼容与流程、功能与机制

#### 完整回答

团队在一个工作区连续分派任务时，复制任务详情到当前对话容易带入上一个任务的讨论。理想交接是新任务有独立历史，同一任务的回复还能回到原会话。作者说明将工具与宿主行为称为两行，但实际补丁只有一行。插件依赖智能体、工具和系统提示服务，按设置挂载 MCP 子插件，另外创建接收消息的工作区客户端。工具桥允许启动错误，管理工具也在异步启动前注册，单看工具列表不能确认投递。默认还会在启动时尝试取一项等待任务，因此不适合直接连接生产队列做首次检查。

#### 证据与依据

**依据 1 · 作者声明**：[plugins/deepseek-harness/README.md:3-11](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/README.md#L3-L11)

作者说明与工作区部署建议

```text
AgentRQ task manager for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness).

Create, manage, and automatically receive [AgentRQ](https://agentrq.com) tasks without leaving the harness. The bundle ships two rows: the workspace's tools bridged to the model, and the harness-side behavior a tool bridge cannot provide on its own — a supervised workspace session that opens a dedicated dsh session for each task AgentRQ pushes, and the AgentRQ working agreement as a system-prompt section.

## Install

**Requires pnpm.** `dsh plugin` is a thin forwarder to `pnpm` for every profile — installing any plugin, this one included, fails with `pnpm not found on PATH` unless pnpm is already installed (`npm install -g pnpm`, `corepack enable pnpm`, or `brew install pnpm`). This is a DeepSeek Harness CLI requirement, not something this plugin can opt out of.

**One profile per workspace.** A profile serves one AgentRQ workspace and carries its own endpoint, so name it after the workspace rather than using `default` — that is what makes [several workspaces](#multiple-workspaces) work.
```

**依据 2 · 源码核查**：[plugins/deepseek-harness/package.json:36-40](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/package.json#L36-L40)

包补丁声明

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  },
```

**依据 3 · 源码核查**：[plugins/deepseek-harness/cordis.patch.yml:14-18](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/cordis.patch.yml#L14-L18)

实际只有一个条目

```text
- insert:
    - id: agentrq
      name: '@agentrq/dsh-plugin-agentrq'
      config:
        url: !!js process.env.AGENTRQ_WORKSPACE_MCP_URL
```

**依据 4 · 源码核查**：[plugins/deepseek-harness/src/index.ts:46-47](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/index.ts#L46-L47)

宿主依赖

```text
/** Services required before this plugin loads. */
export const inject = ['agents', 'tools', 'systemPrompt']
```

**依据 5 · 源码核查**：[plugins/deepseek-harness/src/index.ts:59-70](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/index.ts#L59-L70)

条件挂载与启动策略

<details>
<summary>查看原文（12行）</summary>

```text
  if (config.mountBridge) {
    ctx.plugin(mcpClient, {
      serverName: config.serverName,
      transport: 'streamable-http',
      url: config.url,
      // One timeout for every AgentRQ call, whether the model makes it through
      // the bridge or the plugin makes it on its own session.
      toolCallTimeoutMs: config.requestTimeoutMs,
      // The bridge activating with no tools is recoverable — it re-syncs on
      // reconnect — and failing activation would take the delivery half down
      // with it for a workspace that is merely slow to come up.
      failOnStartupError: false,
```

</details>

**依据 6 · 源码核查**：[plugins/deepseek-harness/src/index.ts:77-93](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/index.ts#L77-L93)

提示和独立客户端

<details>
<summary>查看原文（17行）</summary>

```text
  if (config.guidance) {
    ctx.systemPrompt.section({
      name: GUIDANCE_SECTION_NAME,
      order: GUIDANCE_SECTION_ORDER,
      text: renderGuidanceSection(config.serverName),
    })
  }

  ctx.effect(() => {
    let manager: TaskSessionManager | undefined
    const client = new AgentRqClient({
      url: config.url,
      token: config.token,
      requestTimeoutMs: config.requestTimeoutMs,
      reconnect: config.reconnect,
      onChannelMessage: message => { void manager?.deliverPush(message) },
      onConnectionError: error => {
```

</details>

**依据 7 · 源码核查**：[plugins/deepseek-harness/src/index.ts:98-105](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/index.ts#L98-L105)

先注册工具再启动

```text
    manager = new TaskSessionManager(ctx, client, config)
    const owned = manager

    const disposeTool = registerAutoPullTool(ctx, owned)
    // Connecting and the startup catch-up are async; the effect's disposer is
    // registered synchronously, so teardown always finds this manager.
    void owned.start().catch(() => {
      // `start` reports its own failures and the client keeps retrying.
```

**依据 8 · 源码核查**：[plugins/deepseek-harness/src/config.ts:94-102](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/config.ts#L94-L102)

默认启用项

```text
  mountBridge: Schema.boolean().default(true).description('Mount the MCP bridge that gives the model AgentRQ\'s tools.'),
  serverName: Schema.string().default('agentrq').description('Namespace for the bridged tools: mcp__<serverName>__reply, and so on.'),
  deliverPushes: Schema.boolean().default(true).description('Deliver the workspace\'s tasks and messages into the live session.'),
  catchUpOnStart: Schema.boolean().default(true).description('Dequeue one task at startup, for work that predates the connection.'),
  reconnect: Schema.object({
    initialDelayMs: Schema.number().min(100).default(1000).description('Delay before the first reconnect attempt.'),
    maxDelayMs: Schema.number().min(1000).default(900000).description('Ceiling for the reconnect backoff.'),
  }).default({ initialDelayMs: 1000, maxDelayMs: 900000 }),
  guidance: Schema.boolean().default(true).description('Contribute the AgentRQ working-agreement system-prompt section.'),
```

**依据 9 · 源码核查**：[plugins/deepseek-harness/src/sessions.ts:127-136](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/sessions.ts#L127-L136)

启动补取一项任务

<details>
<summary>查看原文（10行）</summary>

```text
    await this.loadPersistedSessions()
    await this.client.start()
    if (!this.config.catchUpOnStart || this.stopping) return
    try {
      const task = await this.client.fetchNextTask(this.abort.signal)
      if (task !== undefined) await this.deliverTask(task)
    } catch (error: unknown) {
      // The workspace re-pushes an unclaimed task on its own schedule, so a
      // failed catch-up costs latency, not work.
      this.warn('startup task check failed', error)
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 主动拉取和收到推送时，任务会进入同一位置吗？

**研究主题**：贡献与相对优势、功能与机制、工程质量与复用

#### 完整回答

工作区通知经解析后交给管理器。自动推送按任务标识查找活动会话；没有活动项时尝试恢复已有记录，必要时用含任务标识与随机后缀的新会话。正在运行的智能体接收插入消息，其他状态走后续消息。相比仅能在当前聊天手工调用工具，这条路径把任务路由从人交给宿主。空闲只触发状态复查，读到 completed 或 rejected 且句柄仍匹配才执行这条回收路径。

手工 pull_now 则直接把任务作为工具结果交给当前对话，还会记住该任务内容，不会在这次调用中另开会话。需要隔离历史时不能把两种入口当作等价操作。独立会话也没有自动隔离磁盘工作区的含义。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/deepseek-harness/src/client.ts:240-242](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/client.ts#L240-L242)

工作区通知进入回调

```text
      if (notification.method !== CHANNEL_NOTIFICATION_METHOD) return
      const message = parseChannelNotification(notification.params)
      if (message !== undefined) this.options.onChannelMessage(message)
```

**依据 2 · 源码核查**：[plugins/deepseek-harness/src/sessions.ts:201-208](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/sessions.ts#L201-L208)

推送进入路由

```text
  async deliverPush(message: ChannelMessage): Promise<void> {
    if (!this.deliverable()) return
    // The workspace repeats an unclaimed task verbatim every minute.
    if (this.remember(message.chatId, message.text)) return
    this.lastDeliveredTaskId = message.chatId
    // A push carries no structured title; routeToSession fetches one itself
    // only if it turns out to be opening a brand new session.
    await this.routeToSession(message.chatId, renderPushFraming(message, this.config.serverName))
```

**依据 3 · 源码核查**：[plugins/deepseek-harness/src/sessions.ts:225-242](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/sessions.ts#L225-L242)

活动会话复用或打开后排队

<details>
<summary>查看原文（18行）</summary>

```text
  private async routeToSession(taskId: string, framed: string, knownTitle?: string): Promise<void> {
    const existing = this.sessions.get(taskId)
    if (existing !== undefined) {
      this.queue(existing.agent, framed)
      return
    }
    const handle = await this.openOrResumeSession(taskId)
    if (handle === undefined) return
    this.sessions.set(taskId, handle)
    this.watch(taskId, handle)
    // Applied to a resumed handle too, not just a freshly created one: cheap
    // and idempotent either way, and it also repairs a session that was
    // mis-titled/mis-grouped by an older, buggier build before a restart.
    const cwd = handle.agent.session.header.cwd
    if (cwd !== undefined) await this.groupSession(cwd, handle.agent.id)
    const title = knownTitle ?? await this.fetchTitle(taskId)
    if (title !== undefined && title !== '') this.applyTitle(handle, title)
    this.queue(handle.agent, framed)
```

</details>

**依据 4 · 源码核查**：[plugins/deepseek-harness/src/sessions.ts:294-302](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/sessions.ts#L294-L302)

尝试恢复已有记录

```text
    if (persistedSessionId !== undefined) {
      // Consumed either way: a failed resume (corrupted log, …) shouldn't be
      // retried forever, and a fresh session is the reasonable fallback.
      this.persistedSessions.delete(taskId)
      const resumed = await this.resumeSession(persistedSessionId, taskId)
      if (resumed !== undefined) return resumed
    }
    return this.openSession(taskId)
  }
```

**依据 5 · 源码核查**：[plugins/deepseek-harness/src/sessions.ts:315-332](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/sessions.ts#L315-L332)

新会话标识与目录

<details>
<summary>查看原文（18行）</summary>

```text
  private async openSession(taskId: string): Promise<AgentHandle | undefined> {
    try {
      const agentOptions = this.resolveAgentOptions()
      const cwd = await this.resolveCwd()
      return await this.ctx.agents.create({
        // `SessionId` brands a string at the type level only (no runtime
        // behavior), so a local cast avoids depending on `dsh-session` just
        // for its identity function. The random suffix is load-bearing, not
        // decorative: an incrementing in-process counter collides with a
        // still-persisted session from a *previous* process lifetime the
        // instant the same task gets pushed twice across a restart — the
        // store rejects the id outright as "already persisted at a
        // different cwd," which happened for real once this plugin started
        // resolving cwd correctly and a stale collision surfaced.
        sessionId: `agentrq-task-${taskId}-${randomUUID()}` as SessionId,
        signal: this.abort.signal,
        meta: { cwd },
        ...(agentOptions === undefined ? {} : { agentOptions }),
```

</details>

**依据 6 · 源码核查**：[plugins/deepseek-harness/src/sessions.ts:487-499](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/sessions.ts#L487-L499)

根据运行状态分派

<details>
<summary>查看原文（13行）</summary>

```text
  private queue(agent: Agent, text: string): void {
    const framed = createUserMessage({
      content: [{ type: 'text', text }],
      source: MESSAGE_SOURCE,
    })
    try {
      this.ctx.agents.withoutInitiator(() => {
        if (agent.status === 'running') agent.inject(framed)
        else agent.followup(framed)
      })
    } catch (error: unknown) {
      this.warn('could not deliver a workspace push', error)
    }
```

</details>

**依据 7 · 源码核查**：[plugins/deepseek-harness/src/sessions.ts:66-66](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/sessions.ts#L66-L66)

终态集合

```text
const TERMINAL_STATUSES = new Set(['completed', 'rejected'])
```

**依据 8 · 源码核查**：[plugins/deepseek-harness/src/sessions.ts:459-468](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/sessions.ts#L459-L468)

空闲时核对当前句柄

<details>
<summary>查看原文（10行）</summary>

```text
  private watch(taskId: string, handle: AgentHandle): void {
    handle.agent.ctx.on('agent/status', async ({ status }) => {
      if (status !== 'idle' || this.stopping) return
      if (this.sessions.get(taskId) !== handle) return
      if (!(await this.isTaskTerminal(taskId))) return
      if (this.sessions.get(taskId) !== handle) return
      this.sessions.delete(taskId)
      await handle.dispose().catch((error: unknown) => {
        this.warn(`could not close the session for task "${taskId}"`, error)
      })
```

</details>

**依据 9 · 源码核查**：[plugins/deepseek-harness/src/sessions.ts:476-483](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/sessions.ts#L476-L483)

回查远程任务状态

```text
  private async isTaskTerminal(taskId: string): Promise<boolean> {
    try {
      const task = await this.client.fetchTask(taskId, this.abort.signal)
      return task !== undefined && TERMINAL_STATUSES.has(task.status.toLowerCase())
    } catch (error: unknown) {
      this.warn(`could not read status for task "${taskId}"`, error)
      return false
    }
```

**依据 10 · 源码核查**：[plugins/deepseek-harness/src/tools.ts:90-100](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/tools.ts#L90-L100)

手动拉取直接返回任务

<details>
<summary>查看原文（11行）</summary>

```text
    async execute(args, exec) {
      if (args.action === 'pull_now') {
        const task = await manager.pullNow(exec.signal)
        return { ...manager.status(), task: task === undefined ? null : { id: task.id, title: task.title, status: task.status, text: task.text } }
      }
      const status = args.action === 'pause'
        ? manager.pause()
        : args.action === 'resume'
          ? manager.resume()
          : manager.status()
      return { ...status, task: null }
```

</details>

**依据 11 · 源码核查**：[plugins/deepseek-harness/src/sessions.ts:183-188](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/sessions.ts#L183-L188)

主动路径记录任务

```text
  async pullNow(signal: AbortSignal): Promise<AgentRqTask | undefined> {
    const task = await this.client.fetchNextTask(signal)
    if (task === undefined) return undefined
    this.remember(task.id, task.text)
    this.lastDeliveredTaskId = task.id
    return task
```

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 反复收到同一条消息，能保证只处理一次吗？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

推送在进入会话之前先把任务标识和原文记入内存。已有相同组合就返回，超过 200 项则淘汰最早记录。这样能过滤重复提醒，却也会折叠同一任务中的两条完全相同的真实回复。打开新会话失败可能只记警告并返回，注入异常也只告警。在这些路径中没有看到对应去重标记随失败撤回。重发相同内容时可能仍被过滤，最近投递标识也不能当成成功处理的证据。

反过来，记录淘汰或进程更换后，持久会话可以恢复，但不应凭此保证旧消息去重。移植时要区分任务身份和消息身份，并把成功确认放在真正的消费边界。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/deepseek-harness/src/sessions.ts:63-63](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/sessions.ts#L63-L63)

容量上限

```text
const SEEN_LIMIT = 200
```

**依据 2 · 源码核查**：[plugins/deepseek-harness/src/sessions.ts:201-208](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/sessions.ts#L201-L208)

先记后投

```text
  async deliverPush(message: ChannelMessage): Promise<void> {
    if (!this.deliverable()) return
    // The workspace repeats an unclaimed task verbatim every minute.
    if (this.remember(message.chatId, message.text)) return
    this.lastDeliveredTaskId = message.chatId
    // A push carries no structured title; routeToSession fetches one itself
    // only if it turns out to be opening a brand new session.
    await this.routeToSession(message.chatId, renderPushFraming(message, this.config.serverName))
```

**依据 3 · 源码核查**：[plugins/deepseek-harness/src/sessions.ts:507-516](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/sessions.ts#L507-L516)

内容键与淘汰

<details>
<summary>查看原文（10行）</summary>

```text
  private remember(chatId: string, text: string): boolean {
    const key = `${chatId} ${text}`
    if (this.seen.has(key)) return true
    this.seen.add(key)
    if (this.seen.size > SEEN_LIMIT) {
      // Insertion-ordered, so the first key is the oldest.
      const oldest = this.seen.values().next()
      if (!oldest.done) this.seen.delete(oldest.value)
    }
    return false
```

</details>

**依据 4 · 源码核查**：[plugins/deepseek-harness/src/sessions.ts:331-337](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/sessions.ts#L331-L337)

新建失败

```text
        meta: { cwd },
        ...(agentOptions === undefined ? {} : { agentOptions }),
      })
    } catch (error: unknown) {
      this.warn(`could not open a dedicated session for task "${taskId}"`, error)
      return undefined
    }
```

**依据 5 · 源码核查**：[plugins/deepseek-harness/src/sessions.ts:487-499](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/sessions.ts#L487-L499)

送入会话可能失败

<details>
<summary>查看原文（13行）</summary>

```text
  private queue(agent: Agent, text: string): void {
    const framed = createUserMessage({
      content: [{ type: 'text', text }],
      source: MESSAGE_SOURCE,
    })
    try {
      this.ctx.agents.withoutInitiator(() => {
        if (agent.status === 'running') agent.inject(framed)
        else agent.followup(framed)
      })
    } catch (error: unknown) {
      this.warn('could not deliver a workspace push', error)
    }
```

</details>

**依据 6 · 源码核查**：[plugins/deepseek-harness/src/sessions.ts:351-364](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/sessions.ts#L351-L364)

持久索引恢复的是会话

<details>
<summary>查看原文（14行）</summary>

```text
      // A task's session should not repeat, but a prior process crashing
      // mid-collision (see `openSession`) could still leave more than one
      // persisted id for the same task; keep the most recently created.
      const newest = new Map<string, { id: SessionId; createdAt: number }>()
      for (const header of headers) {
        const taskId = parseTaskIdFromSessionId(header.id)
        if (taskId === undefined) continue
        const current = newest.get(taskId)
        if (current !== undefined && current.createdAt >= header.createdAt) continue
        newest.set(taskId, { id: header.id, createdAt: header.createdAt })
      }
      for (const [taskId, { id }] of newest) this.persistedSessions.set(taskId, id)
    } catch (error: unknown) {
      this.warn('could not scan persisted sessions for tasks to resume', error)
```

</details>

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 暂停能否停止已开始的工作？

**研究主题**：采用判断、效果与总成本、依赖、兼容与流程

#### 完整回答

暂停只改变投递判断，既有智能体可以继续运行。管理工具仍有主动拉取分支。释放插件时才会中止管理器、释放客户端并等待现存句柄的清理尝试；这也不能证明远端任务已撤销。模型可来自显式配置或参考智能体，目录也可能取自参考会话，最后才退回进程目录。用户需要分开核对任务、模型和实际工作目录。

建议先用独立测试队列与无副作用任务试用。首次核对授权和目录，持续跟进模型用量和重复通知，异常时先暂停、核对在途工作和远端状态，必要时退出插件改由人工分派。若任务不容漏接，不宜仅靠自动通道。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/deepseek-harness/src/sessions.ts:161-170](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/sessions.ts#L161-L170)

暂停只设置标志

<details>
<summary>查看原文（10行）</summary>

```text
  /** Stop opening or routing into task sessions; already-open ones stay live. */
  pause(): DeliveryStatus {
    this.paused = true
    return this.status()
  }

  /** Resume opening and routing into task sessions. */
  resume(): DeliveryStatus {
    this.paused = false
    return this.status()
```

</details>

**依据 2 · 源码核查**：[plugins/deepseek-harness/src/sessions.ts:519-522](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/sessions.ts#L519-L522)

自动投递条件

```text
  /** Whether a push may open or reach a task session right now. */
  private deliverable(): boolean {
    return !this.stopping && !this.paused && this.config.deliverPushes
  }
```

**依据 3 · 源码核查**：[plugins/deepseek-harness/src/tools.ts:90-100](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/tools.ts#L90-L100)

手动拉取独立分支

<details>
<summary>查看原文（11行）</summary>

```text
    async execute(args, exec) {
      if (args.action === 'pull_now') {
        const task = await manager.pullNow(exec.signal)
        return { ...manager.status(), task: task === undefined ? null : { id: task.id, title: task.title, status: task.status, text: task.text } }
      }
      const status = args.action === 'pause'
        ? manager.pause()
        : args.action === 'resume'
          ? manager.resume()
          : manager.status()
      return { ...status, task: null }
```

</details>

**依据 4 · 源码核查**：[plugins/deepseek-harness/src/index.ts:108-112](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/index.ts#L108-L112)

释放工具和管理器

```text
    return async () => {
      disposeTool()
      await owned.dispose()
    }
  }, 'agentrq.lifecycle()')
```

**依据 5 · 源码核查**：[plugins/deepseek-harness/src/sessions.ts:141-149](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/sessions.ts#L141-L149)

清理现存句柄

```text
  async dispose(): Promise<void> {
    this.stopping = true
    this.abort.abort()
    this.stopWatchingActivity?.()
    const handles = [...this.sessions.values()]
    this.sessions.clear()
    await this.client.dispose()
    await Promise.allSettled(handles.map(handle => handle.dispose()))
  }
```

**依据 6 · 源码核查**：[plugins/deepseek-harness/src/sessions.ts:415-422](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/sessions.ts#L415-L422)

模型来源

```text
  private resolveAgentOptions(): AgentOptions | undefined {
    if (this.config.model !== '') {
      return this.config.provider === ''
        ? { model: this.config.model }
        : { provider: this.config.provider, model: this.config.model }
    }
    return this.referenceAgent()?.options
  }
```

**依据 7 · 源码核查**：[plugins/deepseek-harness/src/sessions.ts:437-448](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/sessions.ts#L437-L448)

工作目录回退

<details>
<summary>查看原文（12行）</summary>

```text
  private async resolveCwd(): Promise<string> {
    const raw = this.config.cwd !== ''
      ? this.config.cwd
      : this.referenceAgent()?.session.header.cwd ?? process.cwd()
    try {
      return await realpath(raw)
    } catch {
      // An unresolvable path (already gone, no permission, …) is still the
      // best answer available; the session/workspace calls that use it next
      // fail on their own terms rather than here.
      return raw
    }
```

</details>

#### 缺口

- 每项任务的模型和工作区费用与排障时间未知
  **影响**：不能承诺自动分派降低总成本
  **进一步探讨**：按成功验收任务比较人工分派与自动投递的账单和跟进时间

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 分开显示收到和已送入会话，能否减少遗漏？

**研究主题**：新假设与验证、贡献与相对优势

#### 完整回答

现有标识在真正排队前就更新。可以试验将已收到、已送入会话和远端终态并列显示，异常时提示核对原任务。若没有稳定的消息编号，同文重复仍可能无法区分。用重复提醒、人工同文回复和会话创建失败三类任务，对比原流程与确认提示的漏接数、重复执行数和人工核查时间。若漏接没有下降或重复执行增多，就不能支持推广。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/deepseek-harness/src/sessions.ts:203-208](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/sessions.ts#L203-L208)

标识先于实际路由更新

```text
    // The workspace repeats an unclaimed task verbatim every minute.
    if (this.remember(message.chatId, message.text)) return
    this.lastDeliveredTaskId = message.chatId
    // A push carries no structured title; routeToSession fetches one itself
    // only if it turns out to be opening a brand new session.
    await this.routeToSession(message.chatId, renderPushFraming(message, this.config.serverName))
```

**依据 2 · 源码核查**：[plugins/deepseek-harness/src/sessions.ts:231-234](https://github.com/agentrq/agentrq/blob/170f4d0ee2378dd798280f541f566970229aedc7/plugins/deepseek-harness/src/sessions.ts#L231-L234)

没有句柄会提前结束

```text
    const handle = await this.openOrResumeSession(taskId)
    if (handle === undefined) return
    this.sessions.set(taskId, handle)
    this.watch(taskId, handle)
```

#### 缺口

- 确认提示能否减少遗漏未测
  **影响**：不当作已有可靠性保证
  **进一步探讨**：按消息类型分别观察遗漏与重复

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)
