# DSH Milestone

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[3bdd8d1](https://github.com/SnowCrescenter-tech/dsh-milestone/tree/3bdd8d1327f30b64a1119aeb62c752ef1e12c713)

<!-- BEGIN META -->
[![GitHub ★ 26](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=26&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/SnowCrescenter-tech/dsh-milestone) [![npm 30d 559](https://img.shields.io/static/v1?label=npm+30d&message=559&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-milestone) [![最新发布 2026-09-12](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-12&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-milestone)
<!-- END META -->

> **功能**：在 DSH 长会话中按提问和轮次导航，并用宿主搜索和书签返回历史消息。

> **亮点**：[Q01](#research-q01) 会话旁显示提问序列并跳回原处。

> **主要限制**：[Q02](#research-q02) 分页、锚点及浏览器状态影响准确度吗？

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
  - [Q01 · 里程碑能帮长会话用户找回哪些信息？](#detail-section-11)
  - [Q02 · 如何处理消息尚未加载、会话数据和书签？](#detail-section-12)
  - [Q03 · 何时试用，怎样判定准确和退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 长会话中反复查找先前提问。

宿主搜索及手工滚动。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 提问定位 | 在长会话回查 | 依赖投影、分页和 DOM |
| 会话检索 | 发现可见会话 | 宿主索引决定结果 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 会话投影及 Web 槽位 | 是 | 装配提问条 | 回原搜索 |
| 宿主会话服务 | 搜索需要 | 跨会话与加载 | 有限使用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 定位 | 测试用户找早期提问 | 回正确原消息 |
| 退出 | 禁用并核对选择和书签 | 回宿主默认 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 会话投影资源 | 检查分页和定位 | 未量化 |
| 维护 | 浏览器存储 | 重测宿主与旧会话 | 版本边界待验 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 跳转 | 列表与锚点 | 真实成功率 |
| 搜索 | 委托宿主 | 索引覆盖和权限行为 |

> **思考**：[Q02](#research-q02) 分页、锚点及浏览器状态影响准确度吗？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 会话旁显示提问序列并跳回原处。

投影、槽位、跳转和书签存储分别核对。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 分页、锚点及浏览器状态影响准确度吗？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 测试长会话，验证定位。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，实际 UI 与长会话性能未验。

- 已检查：作者 README、包清单、源码路径 package.json、src/client/MilestoneRail.tsx、src/client/bookmarkStore.ts、src/client/index.ts、src/client/railInject.ts、src/index.ts、src/projection/milestone-messages.ts、tsdown.config.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件及 DSH 会话服务依赖。
- 下一步：仅静读固定源码。

**分析版本**

- **仓库**：[SnowCrescenter-tech/dsh-milestone](https://github.com/SnowCrescenter-tech/dsh-milestone)
- **版本号**：0.7.2（[固定提交 3bdd8d1](https://github.com/SnowCrescenter-tech/dsh-milestone/tree/3bdd8d1327f30b64a1119aeb62c752ef1e12c713)）
- **版本日期**：2026-09-12（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 长会话较早提问可能更容易返回。

仅静读固定源码。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .ts | source | 27 | 3199 | 1689 | 1331 | — |
| .md | source | 4 | 328 | — | — | 4980 |
| .ts | test | 25 | 3414 | 2706 | 305 | — |
| .tsx | source | 8 | 4510 | 3419 | 978 | — |
| .tsx | test | 22 | 5227 | 3589 | 928 | — |

</details>

**活跃度**

[![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/SnowCrescenter-tech/dsh-milestone/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/SnowCrescenter-tech/dsh-milestone/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：固定 3bdd8d1327f30b64a1119aeb62c752ef1e12c713 初研长会话找回、跳转边界及退出。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 里程碑能帮长会话用户找回哪些信息？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

宿主归纳各轮提问及元数据，Web 在会话旁显示条目。相比人工滚动，用户可以先按提问定位，再让宿主滚到目标。跨会话搜索委托宿主会话服务，搜索结果范围受宿主索引和授权控制。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:11-22](https://github.com/SnowCrescenter-tech/dsh-milestone/blob/3bdd8d1327f30b64a1119aeb62c752ef1e12c713/src/index.ts#L11-L22)

注册宿主会话投影

<details>
<summary>查看原文（12行）</summary>

```text
export const name = 'milestone'

/** The projection registry is the node half's only dependency. */
export const inject = ['sessionProjections']

/**
 * Register the milestone projection unit; the registration is an effect on
 * this plugin's fiber, so unloading removes the key.
 */
export function apply(ctx: Context): void {
  ctx.sessionProjections.register(milestoneMessagesProjectionDefinition)
}
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:64-95](https://github.com/SnowCrescenter-tech/dsh-milestone/blob/3bdd8d1327f30b64a1119aeb62c752ef1e12c713/src/client/index.ts#L64-L95)

嵌入 overlay 与会话槽

<details>
<summary>查看原文（32行）</summary>

```text
  ctx.effect(() => ctx.locale.register('dsh-milestone', { zh, en }), 'dsh-milestone: dictionaries')
  ctx.slots.inject('shell.overlay', () => ctx.slots.register(
    {
      name: 'shell.overlay',
      id: 'milestone',
      order: 100,
      children: { 'milestone.rail': { kind: 'single', scope: 'session' } },
    },
    GuardedMilestoneOverlay,
  ))
  ctx.slots.inject('milestone.rail', () => ctx.slots.register(
    // T10: store seat — a store FACTORY (framework instantiates per session
    // scope and injects the `useStore` selector hook + baked `actions` onto
    // the component props via PropsStore<H>). F3/F9: session-scoped inject
    // face — the rail receives binding-safe `loadOlder` + `forkAt` actions
    // for its own session, plus the cross-session `searchSessions` /
    // `openSession` actions (railInject.ts). `ctx.sessions` (ISessions)
    // satisfies the structural faces directly. The inject
    // factory keeps its single-parameter shape: the framework appends the
    // baked store actions as a second positional arg, which a one-arg
    // factory simply ignores.
    {
      name: 'milestone.rail',
      store: createBookmarksStore,
      locale: 'dsh-milestone',
      inject: (sessionId) => ({
        loadOlder: createLoadOlder(sessions, sessionId),
        forkAt: createForkAt(sessions, sessionId),
        searchSessions: createSessionSearch(sessions),
        openSession: createOpenSession(sessions),
      }),
    },
```

</details>

**依据 3 · 源码核查**：[src/projection/milestone-messages.ts:286-305](https://github.com/SnowCrescenter-tech/dsh-milestone/blob/3bdd8d1327f30b64a1119aeb62c752ef1e12c713/src/projection/milestone-messages.ts#L286-L305)

提问正文和预览写入投影

<details>
<summary>查看原文（20行）</summary>

```text
      case 'user/message': {
        const data = event.data as { id?: unknown; content?: readonly unknown[] }
        const content = data.content ?? []
        const text = fullText(content)
        const preview = previewText(content, MESSAGE_PREVIEW_LIMIT)
        const openTurn = state.turns[state.turns.length - 1]
        return {
          ...state,
          messages: [
            ...state.messages,
            {
              seq: SessionSeq(event.seq),
              messageId: typeof data.id === 'string' ? data.id : '',
              time: event.time,
              turn: openTurn?.turn ?? 0,
              preview,
              text,
            },
          ],
        }
```

</details>

**依据 4 · 源码核查**：[src/client/railInject.ts:64-89](https://github.com/SnowCrescenter-tech/dsh-milestone/blob/3bdd8d1327f30b64a1119aeb62c752ef1e12c713/src/client/railInject.ts#L64-L89)

跨会话请求用原生会话服务

<details>
<summary>查看原文（26行）</summary>

```text
export function createSessionSearch(
  sessions: SessionSearchLike,
): (query: string, signal: AbortSignal) => Promise<{ items: (SessionSearchResultItemLike & { title?: string })[]; hasMore: boolean }> {
  return async (query, signal) => {
    const result = await sessions.search(query, signal)
    if (!result.ok) throw new Error(result.error.message)
    const byId = sessions.list.getSnapshot().byId
    return {
      items: result.value.items.map((item) => ({
        ...item,
        title: byId[item.sessionId]?.title,
      })),
      hasMore: result.value.hasMore,
    }
  }
}

/**
 * Wrap a session `open` call into a safe action that selects a listed session
 * as current — the exact selection path the sidebar uses on click.
 *
 * @param sessions - the injected sessions service (`ctx.sessions`).
 * @returns an action that opens the given session.
 */
export function createOpenSession(sessions: SessionSearchLike): (id: SessionId) => void {
  return (id) => sessions.open(id)
```

</details>

#### 缺口

- 无长会话实际定位时长或覆盖结果
  **影响**：不能断定所有历史均能立即跳到
  **进一步探讨**：在一长一短会话对照原生搜索和手动查找

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 如何处理消息尚未加载、会话数据和书签？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

投影记录用户正文与简短预览；客户端定位依赖消息锚点，目标元素没出现时请求宿主加载旧页面，动作受实际 DOM 与宿主分页能力约束。书签独立保存键，禁用时会移除深链接监听。分享深链接前应考虑会话消息的授权范围。

#### 证据与依据

**依据 1 · 源码核查**：[src/projection/milestone-messages.ts:286-305](https://github.com/SnowCrescenter-tech/dsh-milestone/blob/3bdd8d1327f30b64a1119aeb62c752ef1e12c713/src/projection/milestone-messages.ts#L286-L305)

提问正文和预览写入投影

<details>
<summary>查看原文（20行）</summary>

```text
      case 'user/message': {
        const data = event.data as { id?: unknown; content?: readonly unknown[] }
        const content = data.content ?? []
        const text = fullText(content)
        const preview = previewText(content, MESSAGE_PREVIEW_LIMIT)
        const openTurn = state.turns[state.turns.length - 1]
        return {
          ...state,
          messages: [
            ...state.messages,
            {
              seq: SessionSeq(event.seq),
              messageId: typeof data.id === 'string' ? data.id : '',
              time: event.time,
              turn: openTurn?.turn ?? 0,
              preview,
              text,
            },
          ],
        }
```

</details>

**依据 2 · 源码核查**：[src/client/MilestoneRail.tsx:685-725](https://github.com/SnowCrescenter-tech/dsh-milestone/blob/3bdd8d1327f30b64a1119aeb62c752ef1e12c713/src/client/MilestoneRail.tsx#L685-L725)

跳转及缺失页面的按需加载

<details>
<summary>查看原文（41行）</summary>

```text
   * refresh and share preserve it. `history.replaceState` (not a
   * `location.hash` assignment) keeps the history stack clean, and it never
   * fires `hashchange`, so the deep-link listeners below never echo the
   * rail's own updates. No-op when the row is not (yet) rendered — the
   * deep-link mount retry and the load-older flow cover that case.
   */
  const jump = (key: string, messageId?: string): void => {
    const row = findRow(key, messageId)
    if (row === null) return
    row.scrollIntoView({ behavior: 'smooth', block: 'start' })
    history.replaceState(null, '', buildMessageHash(key))
  }

  /**
   * Jump to a mark, paging older history in first when its row is not rendered
   * yet. The dots cover the whole log but the DOM holds only the loaded window,
   * so without this an older dot is a silent no-op (the official rail pages
   * unloaded turns in the same way). Bounded to LOCATE_MAX_PAGES fetches; the
   * dot pulses meanwhile.
   * @param key - the mark key (deep-link payload + exact-match anchor).
   * @param messageId - the user/message id (real-harness anchor suffix).
   */
  const locateAndJump = (key: string, messageId: string): void => {
    if (findRow(key, messageId) !== null) {
      jump(key, messageId)
      return
    }
    if (!hasMore || locatingRef.current) return
    locatingRef.current = true
    setLocatingKey(key)
    void (async () => {
      try {
        for (let page = 0; page < LOCATE_MAX_PAGES; page += 1) {
          try {
            await loadOlder()
          } catch {
            return
          }
          await new Promise((resolve) => {
            window.setTimeout(resolve, LOCATE_POLL_DELAY)
          })
```

</details>

**依据 3 · 源码核查**：[src/client/railInject.ts:64-89](https://github.com/SnowCrescenter-tech/dsh-milestone/blob/3bdd8d1327f30b64a1119aeb62c752ef1e12c713/src/client/railInject.ts#L64-L89)

跨会话请求用原生会话服务

<details>
<summary>查看原文（26行）</summary>

```text
export function createSessionSearch(
  sessions: SessionSearchLike,
): (query: string, signal: AbortSignal) => Promise<{ items: (SessionSearchResultItemLike & { title?: string })[]; hasMore: boolean }> {
  return async (query, signal) => {
    const result = await sessions.search(query, signal)
    if (!result.ok) throw new Error(result.error.message)
    const byId = sessions.list.getSnapshot().byId
    return {
      items: result.value.items.map((item) => ({
        ...item,
        title: byId[item.sessionId]?.title,
      })),
      hasMore: result.value.hasMore,
    }
  }
}

/**
 * Wrap a session `open` call into a safe action that selects a listed session
 * as current — the exact selection path the sidebar uses on click.
 *
 * @param sessions - the injected sessions service (`ctx.sessions`).
 * @returns an action that opens the given session.
 */
export function createOpenSession(sessions: SessionSearchLike): (id: SessionId) => void {
  return (id) => sessions.open(id)
```

</details>

**依据 4 · 源码核查**：[src/client/bookmarkStore.ts:25-40](https://github.com/SnowCrescenter-tech/dsh-milestone/blob/3bdd8d1327f30b64a1119aeb62c752ef1e12c713/src/client/bookmarkStore.ts#L25-L40)

按宿主 Store 持久化书签键

<details>
<summary>查看原文（16行）</summary>

```text
 * Declare the bookmarks store handle. Returns a fresh handle per call; the
 * framework (or tests) create per-session instances via `create(scopeKey)`.
 */
export function createBookmarksStore() {
  return defineStore({
    init: (): BookmarksState => ({ keys: [] }),
    persist: 'dsh-milestone.bookmarks',
    actions: {
      toggle: (draft, key: string) => {
        draft.keys = toggleKey(draft.keys, key)
      },
      clear: (draft) => {
        draft.keys = []
      },
    },
  })
```

</details>

**依据 5 · 源码核查**：[src/client/MilestoneRail.tsx:1111-1129](https://github.com/SnowCrescenter-tech/dsh-milestone/blob/3bdd8d1327f30b64a1119aeb62c752ef1e12c713/src/client/MilestoneRail.tsx#L1111-L1129)

移除深链接监听

<details>
<summary>查看原文（19行）</summary>

```text
    timer = window.setTimeout(() => attempt(DEEP_LINK_MAX_POLLS, true), DEEP_LINK_INITIAL_DELAY)
    return () => {
      cancelled = true
      if (timer !== undefined) window.clearTimeout(timer)
    }
  }, [])

  useEffect(() => {
    // P3: manual URL edits (typed hash, back/forward): jump when the target
    // is a known mark. `jump` writes via replaceState, which never fires
    // hashchange, so this listener never echoes the rail's own updates.
    const onHashChange = (): void => {
      const key = parseDeepLinkHash(window.location.hash)
      if (key === null) return
      const mark = marksRef.current.find((m) => m.key === key)
      if (mark !== undefined) jump(key, mark.messageId)
    }
    window.addEventListener('hashchange', onHashChange)
    return () => window.removeEventListener('hashchange', onHashChange)
```

</details>

#### 缺口

- 未测长会话投影开销及禁用后残留
  **影响**：快捷跳转和书签隔离受宿主版本与存储范围影响
  **进一步探讨**：固定同账号权限用越过分页的目标复核

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 何时试用，怎样判定准确和退出？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断、新假设与验证

#### 完整回答

经常回查长会话提问的人可在测试配置对照宿主搜索。里程碑将提问组织为可跳转时间线并支持书签，潜在收益是在较老轮次少滚动。若跳错会话、长投影迟缓或覆盖宿主交互，停用返回原搜索，核查定位与书签状态。源码未获实际宿主性能或退出记录。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:6-24](https://github.com/SnowCrescenter-tech/dsh-milestone/blob/3bdd8d1327f30b64a1119aeb62c752ef1e12c713/package.json#L6-L24)

双入口和 DSH 依赖声明

<details>
<summary>查看原文（19行）</summary>

```text
  "main": "lib/index.js",
  "exports": {
    ".": "./lib/index.js",
    "./client": "./lib/client.js",
    "./package.json": "./package.json"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-store",
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-client-ui-layout"
      ],
      "platform": "web"
    }
  },
```

</details>

**依据 2 · 源码核查**：[src/index.ts:11-22](https://github.com/SnowCrescenter-tech/dsh-milestone/blob/3bdd8d1327f30b64a1119aeb62c752ef1e12c713/src/index.ts#L11-L22)

注册宿主会话投影

<details>
<summary>查看原文（12行）</summary>

```text
export const name = 'milestone'

/** The projection registry is the node half's only dependency. */
export const inject = ['sessionProjections']

/**
 * Register the milestone projection unit; the registration is an effect on
 * this plugin's fiber, so unloading removes the key.
 */
export function apply(ctx: Context): void {
  ctx.sessionProjections.register(milestoneMessagesProjectionDefinition)
}
```

</details>

**依据 3 · 源码核查**：[src/client/index.ts:64-95](https://github.com/SnowCrescenter-tech/dsh-milestone/blob/3bdd8d1327f30b64a1119aeb62c752ef1e12c713/src/client/index.ts#L64-L95)

嵌入 overlay 与会话槽

<details>
<summary>查看原文（32行）</summary>

```text
  ctx.effect(() => ctx.locale.register('dsh-milestone', { zh, en }), 'dsh-milestone: dictionaries')
  ctx.slots.inject('shell.overlay', () => ctx.slots.register(
    {
      name: 'shell.overlay',
      id: 'milestone',
      order: 100,
      children: { 'milestone.rail': { kind: 'single', scope: 'session' } },
    },
    GuardedMilestoneOverlay,
  ))
  ctx.slots.inject('milestone.rail', () => ctx.slots.register(
    // T10: store seat — a store FACTORY (framework instantiates per session
    // scope and injects the `useStore` selector hook + baked `actions` onto
    // the component props via PropsStore<H>). F3/F9: session-scoped inject
    // face — the rail receives binding-safe `loadOlder` + `forkAt` actions
    // for its own session, plus the cross-session `searchSessions` /
    // `openSession` actions (railInject.ts). `ctx.sessions` (ISessions)
    // satisfies the structural faces directly. The inject
    // factory keeps its single-parameter shape: the framework appends the
    // baked store actions as a second positional arg, which a one-arg
    // factory simply ignores.
    {
      name: 'milestone.rail',
      store: createBookmarksStore,
      locale: 'dsh-milestone',
      inject: (sessionId) => ({
        loadOlder: createLoadOlder(sessions, sessionId),
        forkAt: createForkAt(sessions, sessionId),
        searchSessions: createSessionSearch(sessions),
        openSession: createOpenSession(sessions),
      }),
    },
```

</details>

**依据 4 · 源码核查**：[src/client/MilestoneRail.tsx:685-725](https://github.com/SnowCrescenter-tech/dsh-milestone/blob/3bdd8d1327f30b64a1119aeb62c752ef1e12c713/src/client/MilestoneRail.tsx#L685-L725)

跳转及缺失页面的按需加载

<details>
<summary>查看原文（41行）</summary>

```text
   * refresh and share preserve it. `history.replaceState` (not a
   * `location.hash` assignment) keeps the history stack clean, and it never
   * fires `hashchange`, so the deep-link listeners below never echo the
   * rail's own updates. No-op when the row is not (yet) rendered — the
   * deep-link mount retry and the load-older flow cover that case.
   */
  const jump = (key: string, messageId?: string): void => {
    const row = findRow(key, messageId)
    if (row === null) return
    row.scrollIntoView({ behavior: 'smooth', block: 'start' })
    history.replaceState(null, '', buildMessageHash(key))
  }

  /**
   * Jump to a mark, paging older history in first when its row is not rendered
   * yet. The dots cover the whole log but the DOM holds only the loaded window,
   * so without this an older dot is a silent no-op (the official rail pages
   * unloaded turns in the same way). Bounded to LOCATE_MAX_PAGES fetches; the
   * dot pulses meanwhile.
   * @param key - the mark key (deep-link payload + exact-match anchor).
   * @param messageId - the user/message id (real-harness anchor suffix).
   */
  const locateAndJump = (key: string, messageId: string): void => {
    if (findRow(key, messageId) !== null) {
      jump(key, messageId)
      return
    }
    if (!hasMore || locatingRef.current) return
    locatingRef.current = true
    setLocatingKey(key)
    void (async () => {
      try {
        for (let page = 0; page < LOCATE_MAX_PAGES; page += 1) {
          try {
            await loadOlder()
          } catch {
            return
          }
          await new Promise((resolve) => {
            window.setTimeout(resolve, LOCATE_POLL_DELAY)
          })
```

</details>

**依据 5 · 源码核查**：[src/client/bookmarkStore.ts:25-40](https://github.com/SnowCrescenter-tech/dsh-milestone/blob/3bdd8d1327f30b64a1119aeb62c752ef1e12c713/src/client/bookmarkStore.ts#L25-L40)

按宿主 Store 持久化书签键

<details>
<summary>查看原文（16行）</summary>

```text
 * Declare the bookmarks store handle. Returns a fresh handle per call; the
 * framework (or tests) create per-session instances via `create(scopeKey)`.
 */
export function createBookmarksStore() {
  return defineStore({
    init: (): BookmarksState => ({ keys: [] }),
    persist: 'dsh-milestone.bookmarks',
    actions: {
      toggle: (draft, key: string) => {
        draft.keys = toggleKey(draft.keys, key)
      },
      clear: (draft) => {
        draft.keys = []
      },
    },
  })
```

</details>

**依据 6 · 源码核查**：[tsdown.config.ts:37-60](https://github.com/SnowCrescenter-tech/dsh-milestone/blob/3bdd8d1327f30b64a1119aeb62c752ef1e12c713/tsdown.config.ts#L37-L60)

Host 和浏览器产物构建映射

<details>
<summary>查看原文（24行）</summary>

```text
export default defineConfig(() => [
  // Node half: the host cordis loader imports this row's module.
  {
    name: ID,
    entry: ['src/index.ts'],
    outDir: 'lib',
    format: ['esm'],
    platform: 'node',
    target: 'es2024',
    // Keep the .js extension so package.json main/exports ("lib/index.js")
    // match the emitted artifact (harness preset sets this; it was missing).
    fixedExtension: false,
    dts: false,
    clean: false,
  },
  // Browser half: closure bundle pinned to lib/client.js.
  {
    name: `${ID}/client`,
    entry: { client: 'src/client/index.ts' },
    outDir: 'lib',
    format: ['cjs'],
    platform: 'browser',
    dts: false,
    sourcemap: true,
```

</details>

#### 缺口

- 缺真实任务及宿主共存数据
  **影响**：长期性能与退出成本待验
  **进一步探讨**：同一会话重复定位最早问句并记录结果

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
