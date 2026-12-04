# DSH Focus Chat

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[af0030b](https://github.com/dingyi222666/dsh-focus-chat/tree/af0030b140581ec74ef448e601cf6adf6ae5d9df)

<!-- BEGIN META -->
[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dingyi222666/dsh-focus-chat) [![npm 30d 283](https://img.shields.io/static/v1?label=npm+30d&message=283&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dingyi222666/dsh-focus-chat) [![最新发布 2026-09-11](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-11&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@dingyi222666/dsh-focus-chat)
<!-- END META -->

> **功能**：在 DSH Web 对话中提供聚焦读法，把相邻工具运行合并为可展开的过程摘要。

> **亮点**：独立标签将相邻工具动作折成摘要，按类别统计并保留展开发生顺序和轨迹定位。[Q01](#research-q01)

> **主要限制**：远端折叠和第三方卡片有明确呈现边界。插件已由作者宣布归档，普通折叠已有原生替代线索，持续兼容由用户承担。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 独立聚焦页给回看工具密集会话的人增加了什么？](#detail-section-11)
  - [Q02 · 长会话如何折叠并读回，降级时缺的是哪一部分？](#detail-section-12)
  - [Q03 · 有原生紧凑过程时，谁还会保留这个插件？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：DSH Web 用户需要先读答复，再从一轮密集执行中定位一个调用及其结果。[Q01](#research-q01)

已有用户可先使用原生 Work details 及官方轨迹，原生替代的可用范围以自己的宿主版本核对。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 聚焦标签 | 紧凑阅读相邻工具过程 | 依赖会话槽位及原始节点 |
| 展开或跳到轨迹 | 定位指定调用 | 第三方工具扩展呈现用官方视图复核 |
| 旧轮次索引 | 按范围调取历史事件 | 仅处理已结束轮次并依赖 RPC |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 宿主的会话和槽位 | 是 | 挂载聚焦标签 | 无法呈现 |
| connection 与 sessionQuery | 对旧轮次必需 | 读取索引与明细 | 只显示当前窗口 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 核对 | 既有用户用一段代表性会话比较两种视图 | 关键工具、错误及切回轨迹均可定位 |
| 迁移 | 以原生设置接管后移除旧包并重启 | 原对话和过程信息仍能定位 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 未测 | 核对宿主和可用视图 | 原生设置减少额外挂载 |
| 持续 | 旧轮历史开销未知 | 自行担负归档包兼容 | 无维护承诺 |
| 退出 | 未测 | 回读代表性会话 | 不直接删原始会话 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 概要阅读 | 聚焦视图折叠与展开 | 独立用户阅读收益 |
| 定位工具 | 按调用 ID 交给轨迹 | 全部第三方视图对等 |
| 旧轮次 | 按已结束范围读取 | 超长日志性能 |

> **思考**：远端折叠和第三方卡片有明确呈现边界。插件已由作者宣布归档，普通折叠已有原生替代线索，持续兼容由用户承担。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：独立标签将相邻工具动作折成摘要，按类别统计并保留展开发生顺序和轨迹定位。[Q01](#research-q01)

宿主读取日志时关闭投影装配，服务未注册会将旧轮折叠关闭；本地窗口保留，降级限定在可用数据。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

远端折叠和第三方卡片有明确呈现边界。插件已由作者宣布归档，普通折叠已有原生替代线索，持续兼容由用户承担。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

新用户优先核对宿主的内置详略设置。既有用户用同一会话确认能从紧凑行回查关键失败，再停用旧包。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查固定插件源码与维护声明。原生替代、兼容和实际迁移未运行。

- 已检查：作者 README、包清单、源码路径 src/client/apply.ts、src/client/model/flow.ts、src/client/view/FocusView.tsx、src/index.ts、src/host/rpc.ts、README.md、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅固定插件源码。其中原生替代时间来自该仓维护者声明，未复核各宿主目录的实现。
- 下一步：让现有用户以同一段日志定位失败、比对原生展开路径与聚焦视图，并确认真实重启后插件已移除。

**分析版本**

- **仓库**：[dingyi222666/dsh-focus-chat](https://github.com/dingyi222666/dsh-focus-chat)
- **版本号**：0.7.20（[固定提交 af0030b](https://github.com/dingyi222666/dsh-focus-chat/tree/af0030b140581ec74ef448e601cf6adf6ae5d9df)）
- **版本日期**：2026-09-22（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证设想是在原生折叠行稳定标记出现异常的调用，并用同一任务比较错过异常的比率与回查时间。[Q03](#research-q03)

让现有用户以同一段日志定位失败、比对原生展开路径与聚焦视图，并确认真实重启后插件已移除。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 2 | 188 | — | — | 2652 |
| .ts | source | 35 | 8206 | 5890 | 1899 | — |
| .tsx | source | 31 | 6663 | 5378 | 978 | — |
| .ts | test | 4 | 922 | 801 | 52 | — |
| .tsx | test | 3 | 4025 | 2911 | 962 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-04），可前往 [GitHub Issues](https://github.com/dingyi222666/dsh-focus-chat/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：回看密集工具执行的对话时，独立聚焦页能保留哪些证据，归档后是否仍值得采用？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 独立聚焦页给回看工具密集会话的人增加了什么？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

在 DSH Web 做代码或文档任务，用户常需要先读结论，再定位某个搜查或修改。完整聊天能保留原顺序，但连续执行较密时要自己筛选。聚焦页在公开的 conversation.view 另注册 focus，把相邻工具运行折成一行，分别汇总命令、编辑、文件和检索量，同时保留展开顺序。有普通回复或命令等可见内容隔开时不跨过去合并；检查按钮可把该调用的 ID 交还官方轨迹。固定源码支持历史实现的阅读增量，计数只描述活动，并不验证操作效果或任务正确性。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/apply.ts:205-227](https://github.com/dingyi222666/dsh-focus-chat/blob/af0030b140581ec74ef448e601cf6adf6ae5d9df/src/client/apply.ts#L205-L227)

独立槽位与作用域绑定。

<details>
<summary>查看原文（23行）</summary>

```text
  ctx.slots.inject('conversation.view', () => {
    const dispose = ctx.slots.register({
    name: 'conversation.view',
    id: 'focus',
    order: 5,
    label: () => t('view.label'),
    locale: NS,
    // NOTE: no `children` declaration — the chat view (B5) already declared
    // 'conversation.message.images', and a second conversation.view entry
    // cannot re-declare it (the ledger rejects duplicate declarations). The
    // focus view renders message images with its own gallery instead.
    inject: (sessionId: SessionId): FocusViewInjected & FocusHooksInjected => {
      const feedback = feedbackControllerFor(sessionId)
      // This Session's run-card index (page-local, retained across remounts):
      // a Run card's successful result lands here, and every card of the same
      // Package reads the newest pointer from it.
      const cordisCards = cordisRunCards.forSession(sessionId)
      return {
        // Session-authorized historical image resolution (the chat view's
        // image gallery loader, served by the Conversation assembly).
        loadImage: Object.assign(
          (attachment: ImageAttachmentRef) => ctx.uiConversation.imageUrl(sessionId, attachment),
          { peek: (attachment: ImageAttachmentRef) => ctx.uiConversation.peekImageUrl(sessionId, attachment) },
```

</details>

**依据 2 · 源码核查**：[src/client/model/flow.ts:779-817](https://github.com/dingyi222666/dsh-focus-chat/blob/af0030b140581ec74ef448e601cf6adf6ae5d9df/src/client/model/flow.ts#L779-L817)

相邻工具组汇总、可见内容保留和类别统计。

<details>
<summary>查看原文（39行）</summary>

```text
      const group = toolGroup(runBlocks, cwd, null, [], home, cache?.rows === undefined ? undefined : { rows: cache.rows })
      // A notice-form injection (a tool-jobs settlement) is background-job
      // activity, not context the user loaded: it counts into the jobs
      // family ("后台任务 N 个" / "N background jobs") and leaves the loaded
      // context count to the non-notice injections. Its row still expands
      // inside the group with the notice body.
      const noticeJobs = absorbedContext.filter(item => item.context?.form === 'notice').length
      const folded: FocusToolGroup = {
        ...group,
        nodeKeys: runKeys,
        items: [...absorbedContext, ...group.items],
        contextCount: absorbedContext.length - noticeJobs,
        context: absorbedContext,
        metrics: { ...group.metrics, jobs: group.metrics.jobs + noticeJobs },
      }
      // Merge directly-consecutive runs — in the flow or in the turn-fold
      // buffer — into one summary line: metrics and thinking time aggregate,
      // the rows keep flow order. Anything between two runs — an assistant
      // row (its Think disclosure or its reply), a command, a message —
      // keeps them separate.
      const previousItem = pendingFold.length > 0
        ? pendingFold[pendingFold.length - 1]
        : flow.at(-1)
      if (previousItem !== undefined && previousItem.kind === 'tools') {
        const prev = previousItem.group
        const merged: FocusToolGroup = {
          nodeKeys: [...prev.nodeKeys, ...folded.nodeKeys],
          items: [...prev.items, ...folded.items],
          running: prev.running || folded.running,
          metrics: {
            commands: prev.metrics.commands + folded.metrics.commands,
            edits: prev.metrics.edits + folded.metrics.edits,
            searches: prev.metrics.searches + folded.metrics.searches,
            webSearches: prev.metrics.webSearches + folded.metrics.webSearches,
            fetches: prev.metrics.fetches + folded.metrics.fetches,
            files: prev.metrics.files + folded.metrics.files,
            dirs: prev.metrics.dirs + folded.metrics.dirs,
            subagents: prev.metrics.subagents + folded.metrics.subagents,
            todos: prev.metrics.todos + folded.metrics.todos,
```

</details>

**依据 3 · 源码核查**：[src/client/view/FocusView.tsx:600-604](https://github.com/dingyi222666/dsh-focus-chat/blob/af0030b140581ec74ef448e601cf6adf6ae5d9df/src/client/view/FocusView.tsx#L600-L604)

以调用 ID 跳回官方轨迹。

```text
  // Reveal one tool call in the trajectory view (the chat's Inspect action:
  // the details panel is gone in 0.1.5, replaced by this cross-view focus).
  const inspectCall = useCallback((callId: string) => { openView('trajectory', callId) }, [openView])
  const closeFileOpenError = useCallback(() => {
    fileOpenRequest.current += 1
```

#### 缺口

- 没有对同任务的定位时间和漏读做对照
  **影响**：无法量化阅读效率
  **进一步探讨**：同一会话让编辑分别从原生视图与聚焦视图找到指定失败工具

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 长会话如何折叠并读回，降级时缺的是哪一部分？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

宿主通过 connection 注册通道，读取 sessionQuery 的原日志并生成完成轮次索引，按所选轮次的序号范围取回明细。请求无查询服务、会话无已完成轮或日志失败时给出错误，而注册失败只禁用远端折叠，浏览器仍可基于现有窗口显示。客户端按 session 缓存索引，在出现更新的完成轮时重取。轮次展开以 query 获取的日志和本地投影为依据，无证据表明它与原聊天的第三方卡及全部扩展语义等价。作者说明远端折叠缺部分行内资源与分支操作；需要核对关键状态时应跳官方轨迹。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:61-84](https://github.com/dingyi222666/dsh-focus-chat/blob/af0030b140581ec74ef448e601cf6adf6ae5d9df/src/index.ts#L61-L84)

宿主通道挂载异常时降级而不使 profile 启动失败。

<details>
<summary>查看原文（24行）</summary>

```text
/**
 * Register the focus RPC channel without ever aborting the profile boot.
 *
 * The channel rides the host connection's generic RPC registry, whose
 * registration resolves `webServer` from the *connection plugin's* own
 * context. A connection build that cannot resolve it there throws (the
 * registry's owner context injects `credentials` only), and that throw used
 * to fail the whole `dsh web` boot. A missing optional capability must
 * degrade instead: the browser half then keeps the window-only flow and the
 * remote turn folds stay unavailable, so the failure is logged and the
 * channel becomes a no-op disposer.
 *
 * @param ctx - host context carrying the connection registry.
 * @returns the channel's disposer (a no-op when registration failed).
 */
function registerFocusChannel(ctx: Context): () => Promise<void> {
  try {
    return registerFocusRpc(ctx);
  } catch (error: unknown) {
    ctx.logger("dsh-focus-chat").warn(
      "focus rpc channel registration failed; remote turn folds stay disabled: %s",
      error instanceof Error ? error.message : String(error),
    );
    return async () => {};
```

</details>

**依据 2 · 源码核查**：[src/host/rpc.ts:108-150](https://github.com/dingyi222666/dsh-focus-chat/blob/af0030b140581ec74ef448e601cf6adf6ae5d9df/src/host/rpc.ts#L108-L150)

原始会话观察、轮次索引、已结束轮事件边界和错误处理。

<details>
<summary>查看原文（43行）</summary>

```text
export async function handleFocusRpc(
  ctx: Context,
  endpoint: string,
  payload: unknown,
  signal: AbortSignal,
): Promise<FocusRpcResult> {
  const parsed = parseRequest(endpoint, payload)
  if (!('endpoint' in parsed)) return parsed
  const sessionQuery = ctx.get('sessionQuery') as FocusSessionQuery | undefined
  if (sessionQuery === undefined) {
    return fail('internal', 'session-query service is not mounted', { sessionId: parsed.sessionId })
  }
  const sessionId = parsed.sessionId as SessionId
  try {
    using observation = await sessionQuery.observeSession(sessionId, {
      signal,
      // The index and the slice read the raw log only; no consumer here reads
      // projection state, so the projection work stays off this read.
      projectionMode: 'none',
    })
    if (parsed.endpoint === 'focus/turnIndex') {
      const index = computeTurnIndex(observation.events)
      const value: TurnIndexResponse = { turns: index.turns, cursor: index.cursor }
      return ok(value)
    }
    const summary = computeTurnIndex(observation.events).turns
      .find(turn => turn.turn === parsed.turn)
    if (summary === undefined) {
      return fail('turn-not-found', `session "${parsed.sessionId}" has no completed turn ${parsed.turn}`, {
        sessionId: parsed.sessionId,
        turn: parsed.turn,
      })
    }
    const events = observation.events.filter(event => event.seq >= summary.startSeq && event.seq <= summary.endSeq)
    const value: TurnEventsResponse = {
      startSeq: summary.startSeq,
      endSeq: summary.endSeq,
      events,
    }
    return ok(value)
  } catch (error: unknown) {
    return observationError(error, parsed.sessionId)
  }
```

</details>

**依据 3 · 源码核查**：[src/client/apply.ts:294-311](https://github.com/dingyi222666/dsh-focus-chat/blob/af0030b140581ec74ef448e601cf6adf6ae5d9df/src/client/apply.ts#L294-L311)

客户端按 session 及已关闭轮次使用缓存。

<details>
<summary>查看原文（18行）</summary>

```text
        // The Host's completed-turn index (the remote turn folds, and the
        // durable thinking-duration fallback for a reloaded window). Cached
        // per session until the caller reports a newer closed Turn. The
        // optional service degrades to the window-only flow when the channel
        // is not registered (an older host half).
        turnIndex: (id, throughTurn) => {
          const cached = turnIndexCache.get(id)
          if (cached !== undefined && (throughTurn === undefined || cached.through >= throughTurn)) {
            return Promise.resolve(cached.response)
          }
          return focusRpc<TurnIndexResponse>('focus/turnIndex', { sessionId: id })
            .then(response => {
              turnIndexCache.set(id, {
                response,
                through: response.turns.at(-1)?.turn ?? -1,
              })
              return response
            })
```

</details>

**依据 4 · 作者声明**：[README.md:69-77](https://github.com/dingyi222666/dsh-focus-chat/blob/af0030b140581ec74ef448e601cf6adf6ae5d9df/README.md#L69-L77)

作者列出第三方卡、可用文件资源和远端轮次限制。

```text
## What's missing

Focus chat is a faithful reading surface, not a second chat view:

- **Inspect focuses the trajectory view.** A tool row's Inspect action opens the official trajectory view on that call (`openView('trajectory', callId)`) — the 0.1.5 replacement for the removed details panel. Focus cannot render third-party keyed tool views (see the next bullet).
- **Third-party tool-card extensions don't render here.** Cards that other plugins add to the chat view won't appear in the focus view; the built-in card renderers are used instead.
- **Folding is per consecutive tool-run.** Any visible content between two runs (a reply, a command, your interjection) keeps them separate.
- **Inline file links need the optional file-mentions service** — the same off switch the chat view uses.
- **Remote fold lines lack a few window-only readings.** The turn navigator rail lists window turns only; remote turns render no produced-file list (the ui-deliverables turn data), no inline file mentions, and their closing reply cannot fork (branching stays available on window turns). Per-message feedback (like/dislike) is unaffected.
```

#### 缺口

- 未跑超长日志与宿主通信的耗时和资源测试
  **影响**：不能核实大型会话中的延迟边界
  **进一步探讨**：对照相同日志的索引延迟与工作台内存，确认第三方卡仍可在官方视图找回

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 有原生紧凑过程时，谁还会保留这个插件？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断、新假设与验证

#### 完整回答

作者已宣布归档，并称 0.1.7-alpha.1 起内置 Work details 可折叠轮次；本轮只核查这份维护声明及插件实现，不验证所有历史宿主的原生功能对等。既有用户先用一段包含成功、等待和失败的会话在内置设置核对详略档与官方轨迹，能看清结果再按作者说明从 web profile 移除并重启。插件首次运行需要槽位、会话与查询服务，持续维护由用户承担；没有理由为了普通折叠新增这个归档依赖。待验证方向是在原生折叠行同时保留异常提示与跳转，和独立聚焦视图对比是否漏掉失败子调用。若检索并不更准或阅读增加负担，停止设想。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:7-21](https://github.com/dingyi222666/dsh-focus-chat/blob/af0030b140581ec74ef448e601cf6adf6ae5d9df/README.md#L7-L21)

作者宣布归档、推荐原生视图并给出现有安装迁移范围。

<details>
<summary>查看原文（15行）</summary>

````text
> [!WARNING]
> **This project is archived and no longer developed.**
>
> The official dsh web UI now supports this plugin's functionality natively: **Settings → Work details** (`Compact` / `Detailed` / `Expanded`) folds a turn's process into a compact reading line, and it has shipped since dsh **0.1.7-alpha.1**. There is no longer any reason to install this plugin.
>
> ![The official Work details setting](screenshots/official-work-details.png)
>
> **Migrating off the plugin** — remove it from your web profile and restart; the built-in setting takes over:
>
> ```sh
> dsh plugin --profile web remove @dingyi222666/dsh-focus-chat
> dsh web
> ```
>
> The repository is read-only from here on: no further releases, issues, or pull requests.
````

</details>

**依据 2 · 源码核查**：[package.json:32-47](https://github.com/dingyi222666/dsh-focus-chat/blob/af0030b140581ec74ef448e601cf6adf6ae5d9df/package.json#L32-L47)

包声明 Web 客户端，并列出会话、聊天、连接、区域设置和其他宿主注入模块。

<details>
<summary>查看原文（16行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-api-remotes",
        "@deepseek-ai/dsh-client-connection",
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-chat",
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-client-ui-input-trigger",
        "@deepseek-ai/dsh-client-ui-settings"
      ],
      "platform": "web"
    }
```

</details>

**依据 3 · 源码核查**：[src/client/view/FocusView.tsx:600-604](https://github.com/dingyi222666/dsh-focus-chat/blob/af0030b140581ec74ef448e601cf6adf6ae5d9df/src/client/view/FocusView.tsx#L600-L604)

回官方轨迹可作为退出与条件对照的证据。

```text
  // Reveal one tool call in the trajectory view (the chat's Inspect action:
  // the details panel is gone in 0.1.5, replaced by this cross-view focus).
  const inspectCall = useCallback((callId: string) => { openView('trajectory', callId) }, [openView])
  const closeFileOpenError = useCallback(() => {
    fileOpenRequest.current += 1
```

#### 缺口

- 没有绑定上游宿主版本的真实迁移实验
  **影响**：未证实用户定义的所有视图行为都保留
  **进一步探讨**：用同一会话核对关键调用、失败和文件跳转后再停用旧视图

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
