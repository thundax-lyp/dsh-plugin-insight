# DSH Enhance

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[747663e](https://github.com/IndieXiaoLong/DSH-Enhance/tree/747663e8a09088934dc748cb5314f800f5f7ffb3)

<!-- BEGIN META -->
[![GitHub ★ 48](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=48&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/IndieXiaoLong/DSH-Enhance) [![npm 30d 3,555](https://img.shields.io/static/v1?label=npm+30d&message=3%2C555&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-enhance) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-enhance)
<!-- END META -->

> **功能**：为 DSH Web 增加会话命名、文件引用、上一条提示的编辑重发、消息时间线与浮动面板。

> **亮点**：围绕现成会话状态提供结构化引用和一次操作的编辑重发，减少日常重复输入。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：重发会产生另一会话并可能归档原会话。入队失败或界面切换失败时可能留下已创建的子会话。[Q02](#research-q02)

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
  - [Q01 · 哪些辅助动作进入宿主状态，哪些依赖页面结构？](#detail-section-11)
  - [Q02 · 编辑重发会怎样处理原会话、工件和失败？](#detail-section-12)
  - [Q03 · 何时试用以及如何验证变更？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：常在 DSH Web 里整理会话和引用工作区文件的开发者。

复制文件路径和历史提示，使用宿主编辑器和显式会话分支。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 文件引用 | 把路径加入正确会话编辑器 | 依赖会话 scope 和有效选择区 |
| 会话命名 | 创建时设定易查找的标题 | 改名失败可留下新会话 |
| 编辑重发 | 使用编辑后的输入尝试新运行 | 可能创建新会话并归档旧会话 |
| 时间线和显示设置 | 定位可见历史及调整展示 | 依赖宿主 DOM 与本机设置 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 槽位与 locale | 必需 | 加载客户端界面 | 看不到浮层 |
| sessions、conversation 和工作区服务 | 视操作而定 | 查找编辑器、派生会话 | 动作提示不可用或部分完成 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 加载 | 开发者核对当前 Web 插件入口 | 能看到浮层 |
| 检查 | 开发者尝试一项引用或重发 | 确认引用和会话目标 |
| 退出 | 开发者关闭组件并处理存量分支 | 保留需继续使用的原会话 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 安装资源未知 | 验证宿主版本与 DOM | 没有跨版本测试 |
| 持续使用 | 重发可能触发模型用量 | 检查分支与消息目标 | 实际时间未知 |
| 失败恢复 | 资源费用未知 | 查看入队及归档状态 | 可能遗留新会话 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 结构化引用 | 调用宿主编辑器写入 | 跨客户端兼容 |
| 重发 | 创建或派生后提交编辑稿 | 模型完成与工件恢复 |

> **思考**：重发会产生另一会话并可能归档原会话。入队失败或界面切换失败时可能留下已创建的子会话。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：围绕现成会话状态提供结构化引用和一次操作的编辑重发，减少日常重复输入。[Q01](#research-q01) [Q02](#research-q02)

客户端通过 scope 选择引用目标。原生 DOM 属性作为索引，插件需要跟随宿主界面变动。

<a id="detail-section-5"></a>

### 1.4 主要限制

重发会产生另一会话并可能归档原会话。入队失败或界面切换失败时可能留下已创建的子会话。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用临时会话试文件引用和时间线。使用编辑重发前检查来源是否仍运行，并在切换后核对原会话和新分支。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

确认客户端入口和核心 DSH 服务调用，尚无同版本运行与恢复结果。

- 已检查：作者 README、包清单、源码路径 src/client/index.ts、src/client/file-drag.ts、src/client/edit-resend.tsx、src/client/new-session-namer.tsx、src/client/timeline.tsx、src/client/store.ts、src/index.ts、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 Web 客户端和宿主接线抽读，未运行或修改目标代码。
- 下一步：用可抛弃的短会话比较快照中原提示、重发回执和归档结果。

**分析版本**

- **仓库**：[IndieXiaoLong/DSH-Enhance](https://github.com/IndieXiaoLong/DSH-Enhance)
- **版本号**：0.1.0（[固定提交 747663e](https://github.com/IndieXiaoLong/DSH-Enhance/tree/747663e8a09088934dc748cb5314f800f5f7ffb3)）
- **版本日期**：2026-10-23（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

重发前预览会保留的历史，并单独反馈入队与归档，可能减少将部分成功当作完整重发的误判。[Q03](#research-q03)

用可抛弃的短会话比较快照中原提示、重发回执和归档结果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 4 | 754 | — | — | 6752 |
| .js | source | 2 | 3415 | 3194 | 152 | — |
| .mjs | source | 2 | 116 | 63 | 48 | — |
| .ts | source | 7 | 1229 | 1009 | 102 | — |
| .tsx | source | 6 | 2082 | 1849 | 78 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-11），可前往 [GitHub Issues](https://github.com/IndieXiaoLong/DSH-Enhance/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：日常使用 DSH Web 的开发者能否用插件更快组织会话并修改上一条提示，同时保留对旧会话与新运行的控制？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 哪些辅助动作进入宿主状态，哪些依赖页面结构？

**研究主题**：场景与需求、依赖、兼容与流程、工程质量与复用

#### 完整回答

给经常在长会话内追问的 DSH 用户，合格结果是将同一个文件引用准确插到当前编辑器，打开一个用户已命名的新会话，并在长对话内跳到目标消息。客户端在 shell.overlay 注册界面，宿主入口只参与模块发现。拖放先从编辑器卡片定位 sessionId，再以会话 scope 调用输入服务插入结构化引用；源码只展示引用行为，没有上传步骤，锁住编辑器或缺选区时显示提示。新建会话先用 workspaceId 创建并尝试打开，再请求 rename，因此命名失败可留下已创建会话。时间线只消费当前渲染且可见的 DOM 消息，不代表所有历史。浮层及宽度设置写本机 localStorage，读写受限时可临时工作。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:34-74](https://github.com/IndieXiaoLong/DSH-Enhance/blob/747663e8a09088934dc748cb5314f800f5f7ffb3/src/client/index.ts#L34-L74)

客户端装配和槽位。

<details>
<summary>查看原文（41行）</summary>

```text
export function apply(ctx: Context): void {
  installStyles()

  const fallbackTranslate = ctx.locale.bind(NS as never) as unknown as (
    key: string,
    params?: Record<string, unknown>,
  ) => string

  ctx.effect(
    () => ctx.locale.register(NS as never, { en, zh } as never),
    'dsh-enhance: locale dictionaries',
  )

  ctx.effect(() => {
    enhanceStore.start()
    return () => enhanceStore.stop()
  }, 'dsh-enhance: local settings store')

  ctx.effect(() => installFileDrag(ctx, fallbackTranslate), 'dsh-enhance: file drag references')

  const slots = ctx.slots as any

  ctx.effect(
    () =>
      slots.inject('shell.overlay', () =>
        slots.register(
          {
            name: 'shell.overlay',
            id: 'dsh-enhance.root',
            order: 900,
            locale: NS,
          },
          (props: any) =>
            createElement(OverlayRoot, {
              t: props.t ?? fallbackTranslate,
              useSessions: props.useSessions,
              ctx,
            }),
        ),
      ),
    'dsh-enhance: overlay surface',
```

</details>

**依据 2 · 源码核查**：[src/client/file-drag.ts:144-203](https://github.com/IndieXiaoLong/DSH-Enhance/blob/747663e8a09088934dc748cb5314f800f5f7ffb3/src/client/file-drag.ts#L144-L203)

目标会话、相对路径和结构化插入的真实链路。

<details>
<summary>查看原文（60行）</summary>

```text
  const sessionId = sessionOfCard(card)
  if (!sessionId) {
    enhanceStore.notify(t('fileDrag.noSession'))
    return
  }

  const editor = card.querySelector<HTMLElement>('[data-composer-input]')
  if (editor?.getAttribute('contenteditable') === 'false') {
    enhanceStore.notify(t('fileDrag.locked'))
    return
  }

  const sessions = serviceOf(ctx, 'sessions')
  const conversation = serviceOf(ctx, 'conversation')
  if (!sessions?.scope || !conversation?.input?.for) {
    enhanceStore.notify(t('fileDrag.failed', { message: 'conversation input unavailable' }))
    return
  }

  const actx = sessions.scope(sessionId)
  if (!actx) {
    enhanceStore.notify(t('fileDrag.failed', { message: 'session scope unavailable' }))
    return
  }

  const summary = sessions.list?.getSnapshot?.().byId?.[sessionId]
  const cwd = typeof summary?.cwd === 'string' ? summary.cwd : undefined
  const relative = relativizeToCwd(path, cwd)
  const directory = kind === 'directory'
  const mention = formatEntryMention(relative, directory)
  if (!mention) {
    enhanceStore.notify(t('fileDrag.unsupported'))
    return
  }

  const name = basename(path) || relative
  const label = directory ? `${name}/` : name
  try {
    const shell = conversation.input.for(actx)
    const span = shell.actions?.captureInsertion?.()
    if (!span) {
      enhanceStore.notify(t('fileDrag.failed', { message: 'editor selection unavailable' }))
      return
    }
    const inserted = shell.insertReference(
      {
        source: 'reference',
        ref: mention,
        label,
        appearance: directory ? 'folder' : 'file',
        clipboardText: mention,
      },
      span,
    )
    if (!inserted) {
      enhanceStore.notify(t('fileDrag.locked'))
      return
    }
    shell.focus?.()
  } catch (error) {
```

</details>

**依据 3 · 源码核查**：[src/client/new-session-namer.tsx:165-199](https://github.com/IndieXiaoLong/DSH-Enhance/blob/747663e8a09088934dc748cb5314f800f5f7ffb3/src/client/new-session-namer.tsx#L165-L199)

创建、打开、改名分步调用。

<details>
<summary>查看原文（35行）</summary>

```text
    const sessions = serviceOf(ctx, 'sessions')
    if (!sessions?.create || !workspace?.openSession) {
      enhanceStore.notify(t('newSession.failed', { message: 'session services unavailable' }))
      return
    }

    setBusy(true)
    let sessionId: string
    try {
      // Same fresh Session the native workspace "+" creates; deliberately not
      // `connectWorkspace`, which would reuse an existing blank and make every
      // consecutive "+" rename that one placeholder.
      sessionId = await sessions.create({ workspaceId: request.workspaceId })
    } catch (error) {
      enhanceStore.notify(t('newSession.failed', { message: errorMessage(error) }))
      setBusy(false)
      return
    }

    setRequest(null)
    setDraft('')
    setBusy(false)

    expandWorkspace(request.workspaceId)
    try {
      workspace.openSession(sessionId)
    } catch (error) {
      enhanceStore.notify(t('newSession.failed', { message: errorMessage(error) }))
    }

    if (!title) return
    try {
      await renameSession(ctx, sessionId, title)
    } catch (error) {
      enhanceStore.notify(t('newSession.renameFailed', { message: errorMessage(error) }))
```

</details>

**依据 4 · 源码核查**：[src/client/timeline.tsx:35-59](https://github.com/IndieXiaoLong/DSH-Enhance/blob/747663e8a09088934dc748cb5314f800f5f7ffb3/src/client/timeline.tsx#L35-L59)

只收集存在、可见且有对应属性的消息元素。

<details>
<summary>查看原文（25行）</summary>

```text
function collectItems(): TimelineItem[] {
  const scroller = conversationScroll()
  if (!scroller) return []
  const selector = KINDS.map(kind => `[data-chat-flow-kind="${kind}"]`).join(',')
  const items: TimelineItem[] = []
  const seen = new Set<string>()
  for (const element of Array.from(scroller.querySelectorAll<HTMLElement>(selector))) {
    if (element.hasAttribute('data-chat-group-key')) continue
    if (!isVisible(element)) continue
    const kind = normalizedKind(element)
    if (!kind) continue
    const key = element.getAttribute('data-chat-flow-key') || element.dataset.chatNodeKey || ''
    if (!key || seen.has(key)) continue
    seen.add(key)
    const text = compactText(readableText(element), 260)
    if (!text) continue
    const turnValue = Number(element.getAttribute('data-chat-turn'))
    items.push({
      element,
      key,
      kind,
      text,
      ...(Number.isSafeInteger(turnValue) && turnValue > 0 ? { turn: turnValue } : {}),
    })
  }
```

</details>

**依据 5 · 源码核查**：[src/client/store.ts:220-227](https://github.com/IndieXiaoLong/DSH-Enhance/blob/747663e8a09088934dc748cb5314f800f5f7ffb3/src/client/store.ts#L220-L227)

设置以浏览器本地数据持久化。

```text
  private commit(next: EnhanceState): void {
    this.state = next
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(next))
    } catch {
      // Storage can be unavailable in privacy mode; in-memory state still works.
    }
    this.applyAll()
```

#### 缺口

- 宿主版本改变 DOM 标记或服务接口后的覆盖未知
  **影响**：可能缺少时间线条目或部分控件无效
  **进一步探讨**：对同一长会话比较宿主消息列表与时间线，并跨一个规格版本验证插入

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 编辑重发会怎样处理原会话、工件和失败？

**研究主题**：功能与机制、贡献与相对优势、缺陷与关键质疑

#### 完整回答

比手工复制提示并创建新的对话，多了一条在历史边界派生会话并提交编辑稿的操作。执行函数先拒绝运行中的来源会话，计算上一输入入队之前的事件边界；能定位可复用的正序号则 fork，否则用 cwd 新建，后一种不保证拥有相同历史。向子会话提交 queue 并检查回执，随后刷新列表和打开子会话，然后才尝试归档原会话。入队成功只确认提交被接受，模型响应可能在之后失败。创建后入队失败、入队后 UI 打开失败都没有看到清除子会话的补偿；原会话归档失败仍保留子会话。这条链也没有回退工作目录中的文件更改，多个会话仍可能操作同一工作区。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/edit-resend.tsx:142-167](https://github.com/IndieXiaoLong/DSH-Enhance/blob/747663e8a09088934dc748cb5314f800f5f7ffb3/src/client/edit-resend.tsx#L142-L167)

定位原输入进入队列之前的历史边界。

<details>
<summary>查看原文（26行）</summary>

```text
 * Find the seq just before the turn's input was enqueued. A normal send lands
 * an `agent/inbox/spliced` event carrying the prompt immediately before
 * `turn/start`; cutting before that splice removes both the durable user
 * message and its queued inbox copy. Fallbacks move the prompt itself out of
 * the child and let the Host's fork repair close any open turn.
 */
async function findForkBoundary(sessions: any, sessionId: string, promptSeq: number): Promise<number> {
  if (promptSeq <= 1) return 0
  let boundary = promptSeq - 1
  try {
    await sessions.using(sessionId, { source: 'dshEnhanceEditResend' }, async (reference: any) => {
      try {
        await reference.binding.session.loadThrough?.(promptSeq)
      } catch {
        // The loaded window may already cover the prompt.
      }
      const entries = reference.binding.eventSource?.getSnapshot?.()?.entries ?? []
      const events = entries
        .filter((entry: any) => entry?.type === 'event')
        .map((entry: any) => entry.event)

      let promptEvent: any
      for (const event of events) {
        if (event?.type !== 'user/message' || event?.data?.source?.kind !== 'user') continue
        if (Number(event.seq) === promptSeq) {
          promptEvent = event
```

</details>

**依据 2 · 源码核查**：[src/client/edit-resend.tsx:199-227](https://github.com/IndieXiaoLong/DSH-Enhance/blob/747663e8a09088934dc748cb5314f800f5f7ffb3/src/client/edit-resend.tsx#L199-L227)

运行检查、创建或分支、提示入队与回执。

<details>
<summary>查看原文（29行）</summary>

```text
async function resendEditedPrompt(args: ResendArgs): Promise<boolean> {
  const { ctx, t, sessionId, promptSeq, text, title, cwd } = args
  const sessions = serviceOf(ctx, 'sessions')
  const workspace = serviceOf(ctx, 'uiWorkspace')
  const workspaces = serviceOf(ctx, 'workspaces')
  if (typeof sessions?.using !== 'function') throw new Error('session service unavailable')
  const summary = sessions.list?.getSnapshot?.()?.byId?.[sessionId]
  if (summary?.running === true) throw new Error(t('edit.running'))

  const boundary = await findForkBoundary(sessions, sessionId, promptSeq)
  let childId: string
  if (boundary > 0) {
    childId = await sessions.fork({ sessionId, atSeq: boundary, increaseTitle: false })
  } else {
    if (!cwd) throw new Error(t('edit.noWorkspace'))
    childId = await sessions.create({ cwd })
  }

  await sessions.using(childId, { source: 'dshEnhanceEditResend' }, async (reference: any) => {
    if (typeof title === 'string' && title.trim()) {
      try {
        await reference.binding.session.rename(title)
      } catch {
        // The child already inherits the source title on the fork path.
      }
    }
    const result = await reference.binding.session.prompt([{ type: 'text', text }], 'queue')
    if (result?.ok !== true) throw new Error(result?.error?.message ?? 'prompt rejected')
  })
```

</details>

**依据 3 · 源码核查**：[src/client/edit-resend.tsx:229-246](https://github.com/IndieXiaoLong/DSH-Enhance/blob/747663e8a09088934dc748cb5314f800f5f7ffb3/src/client/edit-resend.tsx#L229-L246)

UI 打开之后才试归档，失败后保留分支。

<details>
<summary>查看原文（18行）</summary>

```text
  try {
    await sessions.refresh?.()
  } catch {
    // The child is addressable even when the list refresh fails.
  }
  if (typeof workspace?.openSession !== 'function') throw new Error('workspace service unavailable')
  workspace.openSession(childId)

  let archived = false
  if (typeof workspaces?.archiveSession === 'function') {
    try {
      await workspaces.archiveSession(sessionId)
      archived = true
    } catch {
      // Keep the child open; the source remains in the list.
    }
  }
  return archived
```

</details>

#### 缺口

- 宿主在实际 fork 时究竟复制哪些历史和状态尚未执行
  **影响**：不能承诺工具输出和工件状态都和手动分支一致
  **进一步探讨**：用无写入测试任务核对两会话消息、排队结果并检查分支后原会话位置

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 何时试用以及如何验证变更？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

适合已经使用 Web 界面且希望少做路径复制及会话整理的人。可先试结构化引用和可见时间线，再对可丢弃的短会话验证编辑重发。安装成本是载入插件和确认宿主版本；日常负担在于 DOM 兼容与清理多出来的会话，失败时继续用当前工作区的原生历史及手动复制。关闭组件后，本地显示参数和已创建会话可能仍在，用户应按宿主功能整理。可实验把创建、排队、导航和归档分别反馈给用户，并在重发前预览获得的历史与当前工作区；若对照原版无法减少部分成功时的误判，就没有必要增加额外 UI。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/edit-resend.tsx:208-246](https://github.com/IndieXiaoLong/DSH-Enhance/blob/747663e8a09088934dc748cb5314f800f5f7ffb3/src/client/edit-resend.tsx#L208-L246)

不同阶段失效能产生部分成功。

<details>
<summary>查看原文（39行）</summary>

```text
  const boundary = await findForkBoundary(sessions, sessionId, promptSeq)
  let childId: string
  if (boundary > 0) {
    childId = await sessions.fork({ sessionId, atSeq: boundary, increaseTitle: false })
  } else {
    if (!cwd) throw new Error(t('edit.noWorkspace'))
    childId = await sessions.create({ cwd })
  }

  await sessions.using(childId, { source: 'dshEnhanceEditResend' }, async (reference: any) => {
    if (typeof title === 'string' && title.trim()) {
      try {
        await reference.binding.session.rename(title)
      } catch {
        // The child already inherits the source title on the fork path.
      }
    }
    const result = await reference.binding.session.prompt([{ type: 'text', text }], 'queue')
    if (result?.ok !== true) throw new Error(result?.error?.message ?? 'prompt rejected')
  })

  try {
    await sessions.refresh?.()
  } catch {
    // The child is addressable even when the list refresh fails.
  }
  if (typeof workspace?.openSession !== 'function') throw new Error('workspace service unavailable')
  workspace.openSession(childId)

  let archived = false
  if (typeof workspaces?.archiveSession === 'function') {
    try {
      await workspaces.archiveSession(sessionId)
      archived = true
    } catch {
      // Keep the child open; the source remains in the list.
    }
  }
  return archived
```

</details>

**依据 2 · 源码核查**：[src/client/store.ts:220-227](https://github.com/IndieXiaoLong/DSH-Enhance/blob/747663e8a09088934dc748cb5314f800f5f7ffb3/src/client/store.ts#L220-L227)

本地持久化修改对于卸载有独立生命周期。

```text
  private commit(next: EnhanceState): void {
    this.state = next
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(next))
    } catch {
      // Storage can be unavailable in privacy mode; in-memory state still works.
    }
    this.applyAll()
```

**依据 3 · 源码核查**：[src/client/index.ts:47-74](https://github.com/IndieXiaoLong/DSH-Enhance/blob/747663e8a09088934dc748cb5314f800f5f7ffb3/src/client/index.ts#L47-L74)

界面与拖放通过 effect 注册，退出时可解除工作界面接线。

<details>
<summary>查看原文（28行）</summary>

```text
  ctx.effect(() => {
    enhanceStore.start()
    return () => enhanceStore.stop()
  }, 'dsh-enhance: local settings store')

  ctx.effect(() => installFileDrag(ctx, fallbackTranslate), 'dsh-enhance: file drag references')

  const slots = ctx.slots as any

  ctx.effect(
    () =>
      slots.inject('shell.overlay', () =>
        slots.register(
          {
            name: 'shell.overlay',
            id: 'dsh-enhance.root',
            order: 900,
            locale: NS,
          },
          (props: any) =>
            createElement(OverlayRoot, {
              t: props.t ?? fallbackTranslate,
              useSessions: props.useSessions,
              ctx,
            }),
        ),
      ),
    'dsh-enhance: overlay surface',
```

</details>

#### 缺口

- 没有真实用户对照与重发失败工时
  **影响**：时间收益和迁移成本无法估算
  **进一步探讨**：用同一短会话对比人工分支和插件，记录会话副本、误判及恢复动作

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
