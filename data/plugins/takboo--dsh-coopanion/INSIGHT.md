# DSH Coopanion

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[7973e48](https://github.com/takboo/dsh-coopanion/tree/7973e48b46ba955a6d22ce52ab8a9a5f86204dd1)

<!-- BEGIN META -->
[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/takboo/dsh-coopanion) [![npm 30d 7,267](https://img.shields.io/static/v1?label=npm+30d&message=7%2C267&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@takboo/dsh-coopanion) [![最新发布 2026-11-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@takboo/dsh-coopanion)
<!-- END META -->

> **功能**：用桌面挂件显示 DSH 会话和待处理通知，并把显式回复交给现有会话。

> **亮点**：将宿主状态和需要用户处理的问题显示在桌面，同时沿用实际会话入口。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：历史状态、实时任务、等待和已排队回复必须分别解释。[Q01](#research-q01) [Q02](#research-q02)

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
  - [Q01 · 挂件跟踪的是什么状态？](#detail-section-11)
  - [Q02 · 消息和用户问题怎样避免串会话？](#detail-section-12)
  - [Q03 · 怎样判断比保留主窗口更方便？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：桌面用户可以在等待任务时通过挂件看到 DSH 的选定状态。[Q01](#research-q01)

保留 DSH 主窗和系统通知。[Q03](#research-q03)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 提示 | 查看工作状态 | 以真实宿主为准 |
| 回复 | 明确回到原会话 | 只排队，未承诺完成 |
| 控制 | 关闭桌面界面 | 确认真机结束 |

**流程与依赖**

| 条件 | 是否需要 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 匹配的 DSH Desktop | 是 | 会话和模型 | 不可提供交互 |
| Electron 桥 | 是 | 可见挂件 | 回主窗 |

| 阶段 | 操作 | 判据 |
| --- | --- | --- |
| 准备 | 使用现有小任务 | 身份一致 |
| 观察 | 查提醒并明确回复 | 回原会话可查 |
| 停止 | 关闭并看原状态 | 主窗可继续 |

**效果与成本**

| 阶段 | 资源 | 人工 | 未知 |
| --- | --- | --- | --- |
| 首次 | 本机进程 | 检查版本 | 耗时未测 |
| 持续 | 前台与通知状态 | 避免提醒干扰 | 性能未测 |
| 退出 | 原界面 | 查看是否关闭 | 实机未跑 |

| 效果 | 已有 | 待验 |
| --- | --- | --- |
| 提示 | 宿主事件 | 实时质量 |
| 回复 | 会话守卫 | 实际用户体验 |
| 退出 | 控制入口 | 真实进程状态 |

> **思考**：历史状态、实时任务、等待和已排队回复必须分别解释。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将宿主状态和需要用户处理的问题显示在桌面，同时沿用实际会话入口。[Q01](#research-q01) [Q02](#research-q02)

分开宿主活跃状态、Electron 显示和消息排队。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

历史状态、实时任务、等待和已排队回复必须分别解释。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

比较主窗口、提示和退出，再决定是否保留挂件。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码完成宿主事件、回复和设置路径核查，未启动 Electron。

- 已检查：作者 README、包清单、源码路径 README.md、src/chat.ts、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包、宿主事件、消息提交与桌面边界。
- 下一步：仅固定静态源码，不运行 Electron 或宿主。

**分析版本**

- **仓库**：[takboo/dsh-coopanion](https://github.com/takboo/dsh-coopanion)
- **版本号**：0.4.27（[固定提交 7973e48](https://github.com/takboo/dsh-coopanion/tree/7973e48b46ba955a6d22ce52ab8a9a5f86204dd1)）
- **版本日期**：2026-11-25（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

桌面提示可减少切换且不会错认活跃会话，若不能同时达到则关闭。[Q03](#research-q03)

仅固定静态源码，不运行 Electron 或宿主。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 34 | 2067 | — | — | 54163 |
| .cjs | source | 8 | 487 | 463 | 21 | — |
| .mjs | source | 47 | 3149 | 3040 | 88 | — |
| .js | example | 1 | 31 | 29 | 3 | — |
| .ts | source | 21 | 2873 | 2615 | 184 | — |
| .tsx | source | 1 | 164 | 159 | 2 | — |
| .js | test | 14 | 939 | 907 | 2 | — |
| .mjs | test | 42 | 5442 | 5135 | 180 | — |
| .ts | test | 18 | 2479 | 2381 | 35 | — |
| .ts | example | 1 | 3 | 2 | 1 | — |
| .mjs | example | 4 | 350 | 343 | 7 | — |
| .cjs | example | 2 | 45 | 41 | 4 | — |
| .tsx | example | 1 | 42 | 41 | 0 | — |
| .js | source | 24 | 4231 | 3620 | 501 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-07），可前往 [GitHub Issues](https://github.com/takboo/dsh-coopanion/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：桌边挂件能否正确反映当前本机任务、等待用户与回到正确会话？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 挂件跟踪的是什么状态？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

会同时开几个 DSH 会话又常切前台的桌面用户，可在小挂件看活跃状态和提示。Cordis 根包启动 Electron bridge，实际订阅 agent/status、assistant stream 和 durable session 事件。恢复会话时用当前运行中的 Agent 列表，历史未结束记录不算新进程活动。高频输出合并刷新以减少 UI 更新。相比一直盯主窗口，它改变观察入口而保留宿主控制。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:48-62](https://github.com/takboo/dsh-coopanion/blob/7973e48b46ba955a6d22ce52ab8a9a5f86204dd1/src/index.ts#L48-L62)

桥接初始化和生命周期

<details>
<summary>查看原文（15行）</summary>

```text
/** Mounts the pet on public Harness events, delegates approvals, and routes explicit user chat through the public Session Controller. */
export async function apply(ctx: Context, config: Config): Promise<void> {
  ctx.inject(['settings'], child => { child.effect(() => child.settings.configure({ auto: false }, ctx.fiber)); });
  await mountPet(ctx, config, new ElectronBridge());
}

/** Shared assembly used by integration tests with an IPC substitute for the native window. */
export async function mountPet(ctx: Context, options: Config, bridge: PetBridge): Promise<void> {
  const model = new PetModel();
  const chat = new ChatSubmission(ctx);
  const chatLifetime = new AbortController();
  ctx.effect(() => () => chatLifetime.abort());
  const preferences: Partial<Pick<DesktopOptions, 'roam' | 'notifications' | 'companionship'>> = {};
  let savePreference: ((field: 'roam' | 'notifications' | 'companionship', value: boolean | CompanionshipMode) => Promise<void>) | undefined;
  ctx.inject(['settings'], child => { savePreference = (field, value) => child.settings.mutate('dsh-coopanion', [{ op: 'set', path: [field], value }]); });
```

</details>

**依据 2 · 源码核查**：[src/index.ts:196-200](https://github.com/takboo/dsh-coopanion/blob/7973e48b46ba955a6d22ce52ab8a9a5f86204dd1/src/index.ts#L196-L200)

恢复后识别实际活动

```text
  const restoreSession = (session: Session, running = ctx.agents.list().some(agent => agent.session.id === session.id && agent.status === 'running')) => {
    model.restore(session);
    // A stored open turn is history, not evidence of an Agent running in this Host.
    if (running) model.running(session); else model.idle(session.id);
    broker.restore(session); questions?.(session, false);
```

**依据 3 · 源码核查**：[src/index.ts:222-232](https://github.com/takboo/dsh-coopanion/blob/7973e48b46ba955a6d22ce52ab8a9a5f86204dd1/src/index.ts#L222-L232)

实时事件和流合并

<details>
<summary>查看原文（11行）</summary>

```text
  ctx.on('session/created', session => { restoreSession(session); syncNotifications(); update(); });
  ctx.on('agent/created', ({ agent }) => { restoreSession(agent.session, agent.status === 'running'); syncNotifications(); update(); return undefined; });
  ctx.on('agent/status', ({ agent, status }) => { if (status === 'running') model.running(agent.session); else model.idle(agent.session.id); update(); });
  ctx.on('agent/assistant-stream', ({ agent, frame }) => {
    if (!model.stream(agent.session, frame) || streamUpdate) return;
    // Coalesce high-frequency provider deltas; durable events still publish immediately.
    streamUpdate = setTimeout(() => { streamUpdate = undefined; update(); }, 40);
  });
  ctx.on('agent/disposed', ({ agent }) => { model.idle(agent.session.id); model.detached(agent.session.id); update(); });
  ctx.on('session/event', (session, event) => { broker.consume(session, event); model.consume(session, event); questions?.(session); syncNotifications(); update(); });
  ctx.on('session/disposed', session => { broker.remove(session.id); model.idle(session.id); model.detached(session.id); update(); });
```

</details>

#### 缺口

- 真实桌面弹窗和前后台切换未运行。
  **影响**：不能保证各系统都呈现一致进展。
  **进一步探讨**：选两条无敏感会话对比主窗与挂件。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 消息和用户问题怎样避免串会话？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

挂件提交明确消息时根据 sessionId 查目标，验证工作区与会话来源，拒绝子代理会话并使用宿主 SessionController 排队。同一会话的发送串行化。宿主问题的显示走独立拦截，缺会话或来自子代理时回原操作，结束也清理通知。挂件显示待处理不能替代用户确认，更不能由收到排队回执推出最终任务成功。

#### 证据与依据

**依据 1 · 源码核查**：[src/chat.ts:21-55](https://github.com/takboo/dsh-coopanion/blob/7973e48b46ba955a6d22ce52ab8a9a5f86204dd1/src/chat.ts#L21-L55)

串行化并验证实际会话再向宿主排队

<details>
<summary>查看原文（35行）</summary>

```text
    this.requests.set(input.requestId, identity);
    if (this.requests.size > 512) this.requests.delete(this.requests.keys().next().value!);
    const previous = this.tails.get(input.sessionId) ?? Promise.resolve();
    const task = previous.catch(() => {}).then(async () => {
      try { await this.admit(input, signal); return result('accepted'); }
      catch (error) {
        const code = signal.aborted ? 'gateway/cancelled' : chatErrorCode(error);
        return result('failed', code);
      }
    });
    this.tails.set(input.sessionId, task);
    try { return await task; } finally { if (this.tails.get(input.sessionId) === task) this.tails.delete(input.sessionId); }
  }
  private async admit(input: ChatRequest, signal: AbortSignal): Promise<void> {
    const reject = (code: string): never => { throw Object.assign(new Error(code), { code }); };
    signal.throwIfAborted();
    const controller = this.ctx.get('sessionController'), query = this.ctx.get('sessionQuery');
    if (!controller || !query) reject('coopanion/service-unavailable');
    // Re-read the exact target and persisted identity, including requests still in the inbox.
    const observed = await query!.observeSession(SessionId(input.sessionId), { signal });
    try {
      if (observed.header.id !== input.sessionId || !observed.header.cwd) reject('session/not-found');
      if (observed.header.origin === 'subagent') reject('session/subagent-owned');
      const messages = observed.events.flatMap(event => event.type === 'user/message' ? [event.data] : event.type === 'agent/inbox/spliced' ? event.data.inserted : []);
      const matches = messages.filter(message => message.source.kind === 'user' && 'rpcId' in message.source && message.source.rpcId === input.requestId);
      if (matches.length) {
        if (matches.some(message => JSON.stringify(message.content) !== JSON.stringify([{ type: 'text', text: input.text }]) || !('clientTimeZone' in message.source) || message.source.clientTimeZone !== input.clientTimeZone)) reject('coopanion/request-conflict');
        return; // Surviving durable admissions include claimed and cancelled inbox entries.
      }
      const catalog = await controller!.modelCatalog();
      const selected = observed.projections?.values.modelSelection?.next ?? catalog.default;
      if (!catalog.groups.some(group => group.id === selected.provider && group.models.some(model => model.id === selected.model))) reject('session/model-unavailable');
    } finally { observed[Symbol.dispose](); }
    signal.throwIfAborted();
    const receipt = await controller!.prompt({ sessionId: SessionId(input.sessionId), requestId: input.requestId as SessionPromptRequest['requestId'], mode: 'queue', content: [{ type: 'text', text: input.text }], clientTimeZone: input.clientTimeZone }, signal);
```

</details>

**依据 2 · 源码核查**：[src/index.ts:233-246](https://github.com/takboo/dsh-coopanion/blob/7973e48b46ba955a6d22ce52ab8a9a5f86204dd1/src/index.ts#L233-L246)

用户问题的通知和销毁

<details>
<summary>查看原文（14行）</summary>

```text
  ctx.inject(['userQuestions'], child => {
    child.on('user-questions/request', async (request, next) => {
      const session = request.agent?.session;
      if (!session || session.header.origin === 'subagent') return next();
      model.observe(session);
      const events: readonly NotificationEvent[] = session.snapshotEvents();
      const callId = request.wait?.callId;
      const origin = callId ? events.findLast(event => (event.type === 'tool/call' && event.data.callId === callId) || (event.type === 'tool/ptc-dispatch' && event.data.subCallId === callId)) : undefined;
      const anchor = origin ?? events.at(-1);
      const turnEvent = events.findLast(event => event.type === 'turn/start');
      const finish = broker.question(session, { nativeId: origin && callId ? callId : randomUUID(), turn: turnEvent?.type === 'turn/start' ? turnEvent.data.turn : 0, seq: anchor?.seq ?? 0, preview: request.questions.map(q => q.question).join('\n'), signal: request.signal, source: origin ? 'event' : 'runtime' });
      questions?.(session); syncNotifications();
      try { return await next(); }
      finally { questions?.(session); finish(); syncNotifications(); }
```

</details>

**依据 3 · 源码核查**：[src/index.ts:183-193](https://github.com/takboo/dsh-coopanion/blob/7973e48b46ba955a6d22ce52ab8a9a5f86204dd1/src/index.ts#L183-L193)

Host Connection 路由查请求结构

<details>
<summary>查看原文（11行）</summary>

```text
    // Exact Connection routes coexist with the Gateway's exclusive /api interceptor.
    // The Connection carrier applies its normal Host/Origin and authentication checks.
    for (const endpoint of ['status', 'control', 'navigation', 'locale', ...notificationEndpoints] as const) {
      child.effect(() => child.connection.fetch.register({
        path: `/api/coopanion/${endpoint}`, methods: ['POST'], requestBody: 'buffered',
        fetch: async request => {
          const parsed = wire.object({ type: wire.literal('client-request'), rpcId: wire.string().min(1).max(128), method: wire.literal(`coopanion/${endpoint}`), payload: wire.unknown() }).strict().safeParse(await request.json().catch(() => undefined));
          if (!parsed.success) return Response.json({ error: 'Invalid desktop pet request' }, { status: 400 });
          return Response.json({ type: 'server-response', rpcId: parsed.data.rpcId, result: await dispatch(endpoint, parsed.data.payload, request.signal) });
        },
      }));
```

</details>

#### 缺口

- 在真实平台上跨会话切换和过期通知是否最终解除。
  **影响**：若身份不清，操作应回主窗。
  **进一步探讨**：展示两会话同名任务的合成提示，用主窗确认最终归属。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样判断比保留主窗口更方便？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

已有匹配 DSH Desktop 的用户，用一次等进度和一次等待用户输入的合成任务对照主窗通知，查看来源、回复回执和关闭。假设桌边提示降低来回切换且仍能确认任务身份；若提示干扰、运行时耗费不可接受、旧通知仍显示或退出不可靠则关闭挂件回主窗。主要费用来自额外本机进程、可能的模型工作和配置维护。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:178-193](https://github.com/takboo/dsh-coopanion/blob/7973e48b46ba955a6d22ce52ab8a9a5f86204dd1/src/index.ts#L178-L193)

独立控制和错误结果

<details>
<summary>查看原文（16行）</summary>

```text
        if (endpoint !== 'control') throw new Error('未知的桌宠操作');
        const { command } = wire.object({ command: wire.enum(['start', 'show', 'hide', 'restart', 'stop', 'characters']) }).strict().parse(payload);
        return { ok: true, value: await controls.command(command) };
      } catch (error) { return { ok: false, error: { code: 'coopanion/rejected', message: String(error instanceof Error ? error.message : error).slice(0, 600), details: {} } }; }
    };
    // Exact Connection routes coexist with the Gateway's exclusive /api interceptor.
    // The Connection carrier applies its normal Host/Origin and authentication checks.
    for (const endpoint of ['status', 'control', 'navigation', 'locale', ...notificationEndpoints] as const) {
      child.effect(() => child.connection.fetch.register({
        path: `/api/coopanion/${endpoint}`, methods: ['POST'], requestBody: 'buffered',
        fetch: async request => {
          const parsed = wire.object({ type: wire.literal('client-request'), rpcId: wire.string().min(1).max(128), method: wire.literal(`coopanion/${endpoint}`), payload: wire.unknown() }).strict().safeParse(await request.json().catch(() => undefined));
          if (!parsed.success) return Response.json({ error: 'Invalid desktop pet request' }, { status: 400 });
          return Response.json({ type: 'server-response', rpcId: parsed.data.rpcId, result: await dispatch(endpoint, parsed.data.payload, request.signal) });
        },
      }));
```

</details>

**依据 2 · 源码核查**：[src/index.ts:196-200](https://github.com/takboo/dsh-coopanion/blob/7973e48b46ba955a6d22ce52ab8a9a5f86204dd1/src/index.ts#L196-L200)

不能把旧会话误当运行

```text
  const restoreSession = (session: Session, running = ctx.agents.list().some(agent => agent.session.id === session.id && agent.status === 'running')) => {
    model.restore(session);
    // A stored open turn is history, not evidence of an Agent running in this Host.
    if (running) model.running(session); else model.idle(session.id);
    broker.restore(session); questions?.(session, false);
```

**依据 3 · 作者声明**：[README.md:53-59](https://github.com/takboo/dsh-coopanion/blob/7973e48b46ba955a6d22ce52ab8a9a5f86204dd1/README.md#L53-L59)

作者兼容范围说明

```text
## 开始一起工作

需要 **DeepSeek Harness Desktop 0.2.0-rc.2、0.2.1-alpha.1、0.2.1-rc.1、0.2.1-rc.2、0.2.1-rc.3、0.2.1-rc.5、0.2.2-rc.1、0.2.2-rc.2、0.2.2-rc.3 或 0.2.2-rc.5**。这是 Harness 插件，聊天使用你在 Harness 中配置的模型，无需另填 API Key。

### 在 Harness 中从 npm 安装（推荐）

打开侧边栏 **插件 → 添加插件**，在「包名或地址」中填入：
```

#### 缺口

- 硬件消耗、真机关闭和用户打扰频次未知。
  **影响**：只建议匹配宿主的小范围试用。
  **进一步探讨**：比较同题所需操作和退出。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
