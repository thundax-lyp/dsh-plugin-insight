# DSH UX Plus

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[1999da3](https://github.com/plyflai/dsh-ux-plus/tree/1999da3085f1fad85df0e121c2fb3e900bb6477b)

<!-- BEGIN META -->
[![GitHub ★ 23](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=23&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/plyflai/dsh-ux-plus)
<!-- END META -->

> **功能**：为 DSH Web 增加快捷提问、工作区导航、会话继承和界面提示。

> **亮点**：缩短临时提问与继承的操作步骤，并提供按能力开关。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：隐藏导航不等于隔离或清除数据，失败也可能留下真实会话。[Q02](#research-q02)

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
  - [Q01 · Quick Ask 省去哪些步骤？](#detail-section-11)
  - [Q02 · 隐藏工作区与继承的限制是什么？](#detail-section-12)
  - [Q03 · 怎样判断快捷入口值得保留？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要临时提问但不想一路先建项目的 Web 用户可使用 Quick Ask。[Q01](#research-q01)

使用 DSH 原生工作区和新会话，手工转移摘要。[Q03](#research-q03)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 快捷提问 | 少做工作区操作 | 创建真实会话 |
| 继承 | 让新会话归纳旧进展 | 模型做摘要 |
| 开关 | 选择保留的增强 | 数据仍由宿主管理 |

**流程与依赖**

| 条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 匹配 DSH Web | 是 | 设置与工作区 | 不加载 |
| 宿主模型和目录 | 快捷问需要 | 选择并运行 | 用户看到错误 |

| 阶段 | 操作 | 判据 |
| --- | --- | --- |
| 发问 | 用户输入合成问题 | 出现正确工作区和会话 |
| 比较 | 使用原生流程对照 | 历史与摘要可查 |
| 退出 | 关闭特性 | 按宿主确认遗留 |

**效果与成本**

| 阶段 | 资源 | 人工 | 未知 |
| --- | --- | --- | --- |
| 初用 | 会话与本机目录 | 查默认范围 | 时长未测 |
| 持续 | 模型与历史 | 处理失败对象 | 成本未测 |
| 退出 | 另一入口 | 清查记录 | 恢复未测 |

| 效果 | 已有 | 待验 |
| --- | --- | --- |
| 快捷 | 实际创建及 prompt | 省多少时间 |
| 继承 | 模型队列和重试 | 摘要质量 |
| 清理 | 特性可切换 | 记录可找 |

> **思考**：隐藏导航不等于隔离或清除数据，失败也可能留下真实会话。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：缩短临时提问与继承的操作步骤，并提供按能力开关。[Q01](#research-q01) [Q02](#research-q02)

检查 Host 目录、Web 导航、持久会话及继承各自的一致性。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

隐藏导航不等于隔离或清除数据，失败也可能留下真实会话。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

用可丢任务对照原生操作，先确认失败对象和会话范围。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码核实组件、持久范围和失败边界，未运行宿主。

- 已检查：作者 README、包清单、源码路径 features/workspace-quick-search/src/index.js、features/workspace-session-inherit/src/index.js、src/index.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包的 feature 组合与快捷、继承两条链。
- 下一步：只核固定源码，未运行浏览器或模型。

**分析版本**

- **仓库**：[plyflai/dsh-ux-plus](https://github.com/plyflai/dsh-ux-plus)
- **版本号**：0.5.27（[固定提交 1999da3](https://github.com/plyflai/dsh-ux-plus/tree/1999da3085f1fad85df0e121c2fb3e900bb6477b)）
- **版本日期**：2026-11-24（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

若少点击且没有难查残留，快捷入口有价值；否则保持原生操作。[Q03](#research-q03)

只核固定源码，未运行浏览器或模型。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 4 | 699 | — | — | 20797 |
| .js | source | 14 | 12193 | 7782 | 4062 | — |
| .mjs | test | 7 | 6583 | 5500 | 769 | — |

</details>

**活跃度**

[![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/plyflai/dsh-ux-plus/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/plyflai/dsh-ux-plus/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：快捷提问和继承使用哪个工作区，会怎样落持久对象？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · Quick Ask 省去哪些步骤？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

频繁在 DSH 暂时问一个不属于当前项目的问题的人，可用 Quick Ask 免去手工创建项目。插件默认配置启用多项界面增强；宿主为该入口准备目录，客户端首次使用时登记专用工作区。提交创建真实宿主 session，可选明确模型，再进入正常 prompt 队列。结果回到该会话。快速表面只是缩短操作，实际任务仍消耗用户模型和本机存储。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:37-50](https://github.com/plyflai/dsh-ux-plus/blob/1999da3085f1fad85df0e121c2fb3e900bb6477b/src/index.js#L37-L50)

独立特性开关

<details>
<summary>查看原文（14行）</summary>

```text
/** The seven feature modules in frozen order (new ids are appended, never reordered). */
export const FEATURES = [conversationTypography, workspaceSessionMenu, workspaceRecencyOrder, toolAskQuestionExpanded, workspaceSessionInherit, attentionFavicon, workspaceQuickSearch]


/** Host configuration for the per-feature UX Plus switches. */
export const Config = z.object({
  'conversation-typography': z.boolean().default(true),
  'workspace-session-menu': z.boolean().default(true),
  'workspace-recency-order': z.boolean().default(true),
  'tool-ask-question-expanded': z.boolean().default(true),
  'workspace-session-inherit': z.boolean().default(true),
  'attention-favicon': z.boolean().default(true),
  'workspace-quick-search': z.boolean().default(true),
}).volatile()
```

</details>

**依据 2 · 源码核查**：[src/index.js:103-114](https://github.com/plyflai/dsh-ux-plus/blob/1999da3085f1fad85df0e121c2fb3e900bb6477b/src/index.js#L103-L114)

宿主准备本地目录及只读时降级

<details>
<summary>查看原文（12行）</summary>

```text
function prepareQuickSearchDirectory(ctx) {
  const directory = searchWorkspacePath(homedir())
  if (directory === null) {
    warn(ctx, 'quick search box: no home directory, its workspace cannot be prepared')
    return () => {}
  }
  try {
    mkdirSync(directory, { recursive: true })
  } catch (error) {
    warn(ctx, `quick search box: cannot prepare "${directory}": ${error instanceof Error ? error.message : String(error)}`)
  }
  return () => {}
```

</details>

**依据 3 · 源码核查**：[features/workspace-quick-search/src/index.js:1039-1071](https://github.com/plyflai/dsh-ux-plus/blob/1999da3085f1fad85df0e121c2fb3e900bb6477b/features/workspace-quick-search/src/index.js#L1039-L1071)

真实工作区、会话创建和队列提示

<details>
<summary>查看原文（33行）</summary>

```text
  async function submit() {
    if (state.busy) return
    const text = currentQuery()
    if (text === '') return
    state.busy = true
    setStatus('busy', t('starting'))
    try {
      const workspaceId = await resolveWorkspace(true)
      if (workspaceId === null) throw new Error(t('noWorkspace'))
      const sessions = deps && deps.sessions
      if (!sessions || typeof sessions.create !== 'function') throw new Error(t('createFailed'))
      const sessionId = await sessions.create({ workspaceId })
      // Hide the new row before the host list even refreshes: the promise this
      // feature makes is that the search never shows up in the sidebar.
      state.extraHidden.add(sessionId)
      applyHiddenCss()
      const picked = selectedRow()
      const remote = ctx && ctx.remote
      const session = remote && remote.session
      if (!session || typeof session.prompt !== 'function') throw new Error(t('promptFailed'))
      // Only pay for a selectModel write when the pick differs from the host default.
      if (picked !== null && selectionKey(picked) !== state.defaultKey && typeof session.selectModel === 'function') {
        const selected = await session.selectModel({ sessionId, provider: picked.provider, model: picked.model })
        if (selected !== null && selected !== undefined && selected.ok === false) throw new Error(t('createFailed'))
      }
      const prompted = await session.prompt({
        requestId: mintRequestId(),
        sessionId,
        mode: 'queue',
        content: [{ type: 'text', text }],
      })
      if (prompted !== null && prompted !== undefined && prompted.ok === false) throw new Error(t('promptFailed'))
      state.history = pushHistory(state.history, {
```

</details>

#### 缺口

- 目标 DSH Web 的真实首次打开未验证。
  **影响**：快捷入口存在不能证明执行可用。
  **进一步探讨**：在专门的合成会话验证创建与回读。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 隐藏工作区与继承的限制是什么？

**研究主题**：缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

Quick Ask 创建后立即用前端样式隐藏新行；这不改变宿主存在的工作区、会话或其权限。之后 prompt 失败分支只设置 UI 错误，因而已创建会话可能留下。继承路径最多借助当前调用中的 carry 复用该新会话，再向用户所选模型排队一条继承提示。它依赖后续模型产出摘要，不能推定旧上下文原样搬运。

#### 证据与依据

**依据 1 · 源码核查**：[features/workspace-quick-search/src/index.js:1046-1064](https://github.com/plyflai/dsh-ux-plus/blob/1999da3085f1fad85df0e121c2fb3e900bb6477b/features/workspace-quick-search/src/index.js#L1046-L1064)

会话实际创建，UI 使用隐藏样式

<details>
<summary>查看原文（19行）</summary>

```text
      const workspaceId = await resolveWorkspace(true)
      if (workspaceId === null) throw new Error(t('noWorkspace'))
      const sessions = deps && deps.sessions
      if (!sessions || typeof sessions.create !== 'function') throw new Error(t('createFailed'))
      const sessionId = await sessions.create({ workspaceId })
      // Hide the new row before the host list even refreshes: the promise this
      // feature makes is that the search never shows up in the sidebar.
      state.extraHidden.add(sessionId)
      applyHiddenCss()
      const picked = selectedRow()
      const remote = ctx && ctx.remote
      const session = remote && remote.session
      if (!session || typeof session.prompt !== 'function') throw new Error(t('promptFailed'))
      // Only pay for a selectModel write when the pick differs from the host default.
      if (picked !== null && selectionKey(picked) !== state.defaultKey && typeof session.selectModel === 'function') {
        const selected = await session.selectModel({ sessionId, provider: picked.provider, model: picked.model })
        if (selected !== null && selected !== undefined && selected.ok === false) throw new Error(t('createFailed'))
      }
      const prompted = await session.prompt({
```

</details>

**依据 2 · 源码核查**：[features/workspace-quick-search/src/index.js:1071-1088](https://github.com/plyflai/dsh-ux-plus/blob/1999da3085f1fad85df0e121c2fb3e900bb6477b/features/workspace-quick-search/src/index.js#L1071-L1088)

导航与失败分支

<details>
<summary>查看原文（18行）</summary>

```text
      state.history = pushHistory(state.history, {
        sessionId,
        query: text,
        provider: picked === null ? undefined : picked.provider,
        model: picked === null ? undefined : picked.model,
        at: Date.now(),
      })
      persistHistory()
      if (refs.input !== null) refs.input.value = ''
      setStatus('', '')
      openSessionById(sessionId)
    } catch (error) {
      setStatus('error', error && error.message ? String(error.message) : t('createFailed'))
    } finally {
      state.busy = false
      if (refs.input !== null && typeof refs.input.focus === 'function') refs.input.focus()
    }
  }
```

</details>

**依据 3 · 源码核查**：[features/workspace-session-inherit/src/index.js:58-79](https://github.com/plyflai/dsh-ux-plus/blob/1999da3085f1fad85df0e121c2fb3e900bb6477b/features/workspace-session-inherit/src/index.js#L58-L79)

重试携带创建结果，后续排队为提示

<details>
<summary>查看原文（22行）</summary>

```text
 * the picked model, queue the inherit prompt and open it. `carry` survives a
 * failed attempt so a retry does not leave a second blank session behind.
 */
export async function startInheritance({ ctx, deps, sessionId, provider, model, promptText, carry = {} }) {
  if (carry.createdId === undefined) {
    const workspaceId = findWorkspaceOf(deps, sessionId)
    carry.createdId = await deps.sessions.create(workspaceId === undefined ? {} : { workspaceId })
  }
  const createdId = carry.createdId
  const session = ctx.remote.session
  const selected = await session.selectModel({ sessionId: createdId, provider, model })
  if (!selected || selected.ok === false) throw new Error('inherit: selectModel failed')
  const prompted = await session.prompt({
    requestId: mintRequestId(),
    sessionId: createdId,
    mode: 'queue',
    content: [{ type: 'text', text: promptText }],
  })
  if (!prompted || prompted.ok === false) throw new Error('inherit: prompt failed')
  const uiWorkspace = typeof ctx.get === 'function' ? ctx.get('uiWorkspace') : undefined
  if (uiWorkspace) uiWorkspace.openSession(createdId)
  return createdId
```

</details>

#### 缺口

- 重新载入后失败会话的可发现性与清理。
  **影响**：影响查找数据及重复尝试。
  **进一步探讨**：用可丢工作区正常失败后查看实际会话列表。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样判断快捷入口值得保留？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

同一个无敏感问题，通过原生工作区和 Quick Ask 各完成一次，再对照继承得到的摘要时间、失败会话与人工清理。假设少点击且不增加难以发现的历史对象；若找不到工作区、重复遗留会话或摘要遗漏重要决定，继续使用原生步骤。当前可独立关闭所选增强，持久对象要通过宿主核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:37-50](https://github.com/plyflai/dsh-ux-plus/blob/1999da3085f1fad85df0e121c2fb3e900bb6477b/src/index.js#L37-L50)

功能分开启停

<details>
<summary>查看原文（14行）</summary>

```text
/** The seven feature modules in frozen order (new ids are appended, never reordered). */
export const FEATURES = [conversationTypography, workspaceSessionMenu, workspaceRecencyOrder, toolAskQuestionExpanded, workspaceSessionInherit, attentionFavicon, workspaceQuickSearch]


/** Host configuration for the per-feature UX Plus switches. */
export const Config = z.object({
  'conversation-typography': z.boolean().default(true),
  'workspace-session-menu': z.boolean().default(true),
  'workspace-recency-order': z.boolean().default(true),
  'tool-ask-question-expanded': z.boolean().default(true),
  'workspace-session-inherit': z.boolean().default(true),
  'attention-favicon': z.boolean().default(true),
  'workspace-quick-search': z.boolean().default(true),
}).volatile()
```

</details>

**依据 2 · 源码核查**：[features/workspace-quick-search/src/index.js:1039-1088](https://github.com/plyflai/dsh-ux-plus/blob/1999da3085f1fad85df0e121c2fb3e900bb6477b/features/workspace-quick-search/src/index.js#L1039-L1088)

可对照实际提交和错误

<details>
<summary>查看原文（50行）</summary>

```text
  async function submit() {
    if (state.busy) return
    const text = currentQuery()
    if (text === '') return
    state.busy = true
    setStatus('busy', t('starting'))
    try {
      const workspaceId = await resolveWorkspace(true)
      if (workspaceId === null) throw new Error(t('noWorkspace'))
      const sessions = deps && deps.sessions
      if (!sessions || typeof sessions.create !== 'function') throw new Error(t('createFailed'))
      const sessionId = await sessions.create({ workspaceId })
      // Hide the new row before the host list even refreshes: the promise this
      // feature makes is that the search never shows up in the sidebar.
      state.extraHidden.add(sessionId)
      applyHiddenCss()
      const picked = selectedRow()
      const remote = ctx && ctx.remote
      const session = remote && remote.session
      if (!session || typeof session.prompt !== 'function') throw new Error(t('promptFailed'))
      // Only pay for a selectModel write when the pick differs from the host default.
      if (picked !== null && selectionKey(picked) !== state.defaultKey && typeof session.selectModel === 'function') {
        const selected = await session.selectModel({ sessionId, provider: picked.provider, model: picked.model })
        if (selected !== null && selected !== undefined && selected.ok === false) throw new Error(t('createFailed'))
      }
      const prompted = await session.prompt({
        requestId: mintRequestId(),
        sessionId,
        mode: 'queue',
        content: [{ type: 'text', text }],
      })
      if (prompted !== null && prompted !== undefined && prompted.ok === false) throw new Error(t('promptFailed'))
      state.history = pushHistory(state.history, {
        sessionId,
        query: text,
        provider: picked === null ? undefined : picked.provider,
        model: picked === null ? undefined : picked.model,
        at: Date.now(),
      })
      persistHistory()
      if (refs.input !== null) refs.input.value = ''
      setStatus('', '')
      openSessionById(sessionId)
    } catch (error) {
      setStatus('error', error && error.message ? String(error.message) : t('createFailed'))
    } finally {
      state.busy = false
      if (refs.input !== null && typeof refs.input.focus === 'function') refs.input.focus()
    }
  }
```

</details>

**依据 3 · 源码核查**：[features/workspace-session-inherit/src/index.js:61-79](https://github.com/plyflai/dsh-ux-plus/blob/1999da3085f1fad85df0e121c2fb3e900bb6477b/features/workspace-session-inherit/src/index.js#L61-L79)

可核对继承产物

<details>
<summary>查看原文（19行）</summary>

```text
export async function startInheritance({ ctx, deps, sessionId, provider, model, promptText, carry = {} }) {
  if (carry.createdId === undefined) {
    const workspaceId = findWorkspaceOf(deps, sessionId)
    carry.createdId = await deps.sessions.create(workspaceId === undefined ? {} : { workspaceId })
  }
  const createdId = carry.createdId
  const session = ctx.remote.session
  const selected = await session.selectModel({ sessionId: createdId, provider, model })
  if (!selected || selected.ok === false) throw new Error('inherit: selectModel failed')
  const prompted = await session.prompt({
    requestId: mintRequestId(),
    sessionId: createdId,
    mode: 'queue',
    content: [{ type: 'text', text: promptText }],
  })
  if (!prompted || prompted.ok === false) throw new Error('inherit: prompt failed')
  const uiWorkspace = typeof ctx.get === 'function' ? ctx.get('uiWorkspace') : undefined
  if (uiWorkspace) uiWorkspace.openSession(createdId)
  return createdId
```

</details>

#### 缺口

- 真实用户完成时间和失败恢复无固定数据。
  **影响**：只建议小规模试验，不作效率承诺。
  **进一步探讨**：记录同题耗时与遗留会话。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
