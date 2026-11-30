# 鲸挑细选 · Agent Compare

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[83706cc](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/tree/83706cc744d8e80ceea5ac45b49e2ed0b0444fff)

<!-- BEGIN META -->
[![GitHub ★ 551](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=551&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare) [![npm 30d 378,029](https://img.shields.io/static/v1?label=npm+30d&message=378%2C029&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agent-compare) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agent-compare)
<!-- END META -->

> **功能**：在 DSH 对话中并行生成两至四个候选，比较回答、文件或预览页面，并检查采用结果。

> **亮点**：[Q01](#research-q01)、[Q02](#research-q02) 显示插件把候选生成、同一验收、追踪和体验带进主对话。[Q03](#research-q03) 的按路径保护及采用预检提供明确的人机交接。

> **主要限制**：[Q02](#research-q02) 的项目副本与 UI 无法单独承担权限隔离。[Q03](#research-q03) 的文件撤销也无法恢复脚本外部状态，必须确认预览与进程终止。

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
  - [Q01 · 什么任务值得多候选，哪些输入让比较具有可比性？](#detail-section-11)
  - [Q02 · 候选、预览及文本验收实际依赖哪些边界？](#detail-section-12)
  - [Q03 · 选中后的采用和撤销怎样保护用户编辑？](#detail-section-13)
  - [Q04 · 什么时候值得试用，如何计算一个合格方案的成本？](#detail-section-14)
  - [Q05 · 共同验收与留痕能否降低选择错误？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适合需要比较几份都可能成立的答案、文件或页面方案，且能为同一任务设定共同验收的 DSH 用户。

手工开多个会话和副本能独立完成比较，但会增加同步输入、运行状态和验收证据的负担；普通单解修复不需要这套流程。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 候选生成 | 执行二至四份候选 | 需宿主、模型与项目进程边界 |
| 盲看或公开比较 | 核对任务结果和过程 | 内容仍可能透露身份 |
| 预检及采用 | 将候选写入已确认目标 | 文件保护无法撤回外部影响 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| Node 与支持 tools、agents、Web 客户端的 DSH | 必需 | 组织候选及呈现状态 | 入口及界面可能不可用 |
| 宿主项目进程边界 | 必需 | 准备候选执行 | 启动拒绝 |
| 项目工具链与模型路线 | 按任务 | 生成、运行和验收 | 对应候选失败或只能比较内容 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 定义任务 | 用户固定输入、候选数及验收 | 可检查的共同判据 |
| 比较 | 宿主运行，用户检查状态与结果 | 核对实际进程和候选 |
| 采用 | 用户在确认目标后选用 | 检查文件和退出结果 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次 | 安装、依赖及副本空间 | 设置隔离和验收 | 未量化 |
| 持续 | 全部候选的模型、运行和预览 | 检查并选择 | 每个合格交付的实际成本未知 |
| 恢复 | 保留副本及重试资源 | 复核文件与进程 | 外部状态需独立处理 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 候选可比性 | 固定输入及共同验收 | 质量提升及用户名义盲看效果 |
| 采用控制 | 校验目标和文件，保护后编辑 | 全部运行环境中的实际回退效果 |

> **思考**：[Q02](#research-q02) 的项目副本与 UI 无法单独承担权限隔离。[Q03](#research-q03) 的文件撤销也无法恢复脚本外部状态，必须确认预览与进程终止。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01)、[Q02](#research-q02) 显示插件把候选生成、同一验收、追踪和体验带进主对话。[Q03](#research-q03) 的按路径保护及采用预检提供明确的人机交接。

[Q01](#research-q01) 的内容与角色摘要及 [Q03](#research-q03) 的条件写回可复用，[Q02](#research-q02) 仍需进程隔离和退出接线。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的项目副本与 UI 无法单独承担权限隔离。[Q03](#research-q03) 的文件撤销也无法恢复脚本外部状态，必须确认预览与进程终止。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 建议在独立项目先试两个候选。核对共同验收、实际目标和进程停止；条件不成立时停用并手工比较。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持候选、上下文绑定、可见文本检查与采用保护机制。宿主效果、质量、耗时与费用没有本次执行证据。

- 已检查：作者 README、包清单、源码路径 src/host/index.ts、src/host/conversation-context.ts、src/core/orchestrator.ts、src/core/checks.ts、src/host/action-access.ts、CHANGELOG.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核对固定源码、根包及发布声明、上一研究与 Git 树路径差异。未运行插件、候选、宿主或浏览器。
- 下一步：在无敏感数据的独立目录固定宿主与模型，比较同一任务的单版和双版，检查实际验收、文件变化及进程退出。

**分析版本**

- **仓库**：[lijiaqi-AI-Product-Manager/dsh-agent-compare](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare)
- **版本号**：3.4.1（[固定提交 83706cc](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/tree/83706cc744d8e80ceea5ac45b49e2ed0b0444fff)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出相同验收加全过程状态可能减少误采用，按任务质量、全部候选及人工投入比较，尚未验证。

在无敏感数据的独立目录固定宿主与模型，比较同一任务的单版和双版，检查实际验收、文件变化及进程退出。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 34 | 5658 | — | — | 103014 |
| .tsx | example | 2 | 29 | 27 | 0 | — |
| .ts | example | 2 | 24 | 22 | 0 | — |
| .js | source | 49 | 9679 | 8793 | 912 | — |
| .cjs | source | 4 | 723 | 687 | 38 | — |
| .mjs | source | 25 | 3994 | 3734 | 155 | — |
| .tsx | source | 11 | 2935 | 2632 | 233 | — |
| .ts | source | 62 | 11240 | 9443 | 1224 | — |
| .cts | source | 3 | 544 | 487 | 37 | — |
| .ts | test | 66 | 7654 | 7049 | 179 | — |
| .mjs | test | 3 | 193 | 185 | 8 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 109](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=109&color=737b86&logo=github)](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/issues?q=is%3Aissue+created%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z) [![近30天关闭 109](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=109&color=737b86&logo=github)](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z)



统计日期：2026-11-30。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：需要对照多份候选的 DSH 用户，怎样判断运行口径、盲看和采用回执能否支持一次可靠选择？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 什么任务值得多候选，哪些输入让比较具有可比性？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适用于需求存在几种合理表达、页面布局或输出内容的用户。一种合格结果须满足共同验收，并可解释为什么选择它。宿主工具接受任务、候选数量及比较模式，交给编排器，随后可读取异步状态；子 Agent 不能再次发起比较。手工开两个对话也能做同一任务，但要自行保存提示、进程与共同验收。

手动选择对话上下文时，内容和角色绑定到消息摘要。用户提供摘要而历史已不匹配，程序要求重选；不提供摘要的选取只核对标识是否还存在。关掉上下文会返回无内容。相同上下文减少比较起点差异，同模型不同风格与跨模型比较仍是不同实验，不能从选择直接推出模型排名。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/index.ts:487-510](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/83706cc744d8e80ceea5ac45b49e2ed0b0444fff/src/host/index.ts#L487-L510)

启动工具、限额选择、委派拒绝及共享上下文入口。

<details>
<summary>查看原文（24行）</summary>

```text
  ctx.effect(() => ctx.tools.register(defineTool({
    name: 'agent_compare_start',
    description:
      'Build two to four independent versions of one task (a UI, a page, files or an answer) in isolated copies, run and serve each, and run the same bound checks on each. ' +
      'Use it when the user asks to compare versions or styles, or wants to try several approaches before choosing; do not use it for bug fixes or refactors with a single right answer. ' +
      'Returns immediately after admission with a runId; generation, verification and previews continue in the conversation A|B card while the main conversation remains available. The saved number of versions, styles, blind or open comparison, models and time budget are reused unless explicitly overridden. The user then tries every version, picks one, and reviews adoption. Use agent_compare_status for progress; do not start another comparison to poll. In a blind comparison, never claim which style or model produced which version before the user has chosen.',
    parameters: {
      task: { type: 'string', required: true, description: 'The complete task, as the user stated it, plus every requirement and constraint. Every version receives exactly this text.' },
      time_limit_minutes: { type: 'number', description: 'Optional per-version generation budget, 5 to 120 minutes; defaults to the saved conversation setting.' },
      mode: { type: 'string', enum: ['same-model', 'cross-model'], description: 'Optional override; defaults to the saved comparison mode. Same-model gives each version a saved style; cross-model uses the saved model for each version.' },
      versions: { type: 'number', description: 'Optional number of versions, 2 to 4; defaults to the saved setting. More versions use more model usage.' },
    },
    output: {
      schema: { type: 'json' },
      render: (_args: unknown, value: unknown) => [{ type: 'text', text: JSON.stringify(value, null, 2) }],
    },
    async execute(args: StartToolArgs, exec: ToolExec) {
      if (exec.agent === undefined) throw new Error('agent_compare_start must be called by an agent')
      if (isDelegated(exec.agent)) return { error: 'A delegated or candidate agent cannot start another comparison.' }
      return startToolComparison(args, { ...exec, agent: exec.agent }, {
        preferences: sessionId => preferences.load(sessionId), currentRoute, repoFor,
        start: input => comparer.start(input),
        // A tool call has no ticked messages; a saved manual selection falls back to the recent exchanges.
        conversationContext: async (agent, saved) => buildConversationContext(agent.session.snapshotEvents(0), contextRequestOf(saved), await pendingNotes(agent.session)),
```

</details>

**依据 2 · 源码核查**：[src/host/conversation-context.ts:65-73](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/83706cc744d8e80ceea5ac45b49e2ed0b0444fff/src/host/conversation-context.ts#L65-L73)

摘要包含完整文本及角色。

```text

function entryDigest(entry: ContextEntry): string {
  return createHash('sha256').update(entry.role).update('\0').update(entry.text).digest('hex')
}

/** The digest identifies the complete message even when just its opening fits in the picker. */
export function listedEntries(events: readonly ContextSourceEvent[]): Array<ContextEntry & { chars: number; digest: string }> {
  return conversationEntries(events).slice(-LISTED_ENTRIES).map(entry => ({
    ...entry, chars: entry.text.length, digest: entryDigest(entry),
```

**依据 3 · 源码核查**：[src/host/conversation-context.ts:97-106](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/83706cc744d8e80ceea5ac45b49e2ed0b0444fff/src/host/conversation-context.ts#L97-L106)

关闭和选择不一致的实际分支。

<details>
<summary>查看原文（10行）</summary>

```text
export function buildConversationContext(events: readonly ContextSourceEvent[], request: ConversationContextRequest, pending: readonly string[] = []): ConversationContext | undefined {
  if (request.mode === 'none') return undefined
  const entries = conversationEntries(events)
  let chosen: ContextEntry[]
  if (request.mode === 'selected') {
    const ids = new Map(request.ids?.map((id, index) => [id, request.digests?.[index]]))
    chosen = entries.filter(entry => ids.has(entry.id))
    if (chosen.length !== ids.size || (request.digests && chosen.some(entry => ids.get(entry.id) !== entryDigest(entry)))) {
      throw new ChangedContextSelectionError()
    }
```

</details>

#### 缺口

- 真实宿主的历史恢复与候选质量未测
  **影响**：不能证明比较结果更优
  **进一步探讨**：固定同一任务和输入比较单版与双版

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 候选、预览及文本验收实际依赖哪些边界？

**研究主题**：依赖、兼容与流程、功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

编排要求宿主提供项目进程准备接口，空任务提前拒绝，接着在开辟私人目录之前解析候选计划。Git 项目使用固定树，普通目录走私有工作区。共同验收由快照及检查规则生成，再进入候选流程。候选 Agent 的工作区写模式和不自动追加审批作为会话策略交给宿主执行；文件副本、预热目录与流程顺序无法单独证明操作系统隔离。

页面验收检查渲染状态，透明祖先或透明区里的文字不能像普通可见文字一样直接通过。可执行项目仍可能运行外部依赖，预览生命周期和停机状态需要核对。盲看处理隐藏候选身份与部分追踪字段，体验材料可能泄露文字或风格。

#### 证据与依据

**依据 1 · 源码核查**：[src/core/orchestrator.ts:195-223](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/83706cc744d8e80ceea5ac45b49e2ed0b0444fff/src/core/orchestrator.ts#L195-L223)

进程接口、并行限额及工作区的准备次序。

<details>
<summary>查看原文（29行）</summary>

```text
  private async startRun(input: StartInput): Promise<RunRecord> {
    if (this.opts.prepareProjectProcess === undefined) throw new Error('项目命令没有可用的写入边界；请由宿主提供进程沙箱后开始比较')
    const task = input.task
    if (task.trim() === '') throw new Error('任务描述为空')
    if (input.windowsProcessCompat !== undefined && !['auto', 'off'].includes(input.windowsProcessCompat)) throw new Error('Windows 进程兼容设置无效')
    const active = [...this.live.values()].filter((l) => l.record.state === 'running').length
    if (active + this.startReservations.size >= (this.opts.maxActiveRuns ?? 1)) throw new BusyError('已有一轮比较正在准备或生成，请等它结束或停止后再开始新的一轮')
    const reservation = {}
    this.startReservations.add(reservation)
    try { return await this.prepareStart(input, task, reservation) }
    finally { this.startReservations.delete(reservation) }
  }

  private async prepareStart(input: StartInput, task: string, reservation: object): Promise<RunRecord> {
    // Any directory works: a repository is copied as it is; anything else
    // starts both versions in a private, empty repository of this run.
    const { mode, routes, strategies } = candidatePlan(input)
    const workspace = await resolveWorkspace(input.repo)
    this.assertOpen()
    const runId = newRunId()
    let root: string
    let projectPath: string | undefined
    let target: FolderTarget | undefined
    if (workspace.kind === 'repository') {
      root = workspace.root
      projectPath = workspace.projectPath || undefined
    } else {
      root = await createPrivateWorkspace(this.store.workspace(runId))
      target = { kind: 'folder', ...(workspace.folder ? { folder: workspace.folder } : {}) }
```

</details>

**依据 2 · 源码核查**：[src/core/orchestrator.ts:225-236](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/83706cc744d8e80ceea5ac45b49e2ed0b0444fff/src/core/orchestrator.ts#L225-L236)

从固定树生成验收条件。

<details>
<summary>查看原文（12行）</summary>

```text
    const info = await inspectProject(projectDirectory(root, projectPath))
    const blind = input.blind !== false

    const scratch = this.store.artifacts(runId)
    await mkdir(scratch, { recursive: true })
    const head = await headCommit(root)
    const tree = await snapshotTree(root, scratch, ALWAYS_EXCLUDED)
    const dirty = head === undefined ? true : tree !== (await treeOf(root, head))
    const acceptance = await buildAcceptance(root, tree, info, input.checks, input.windowsProcessCompat ?? 'auto', projectPath)
    const snapshotCommit = await commitTree(root, tree, [head], `agent-compare baseline ${runId}`)

    // A blind comparison must not let the settings' order reveal who is who.
```

</details>

**依据 3 · 源码核查**：[src/host/index.ts:279-291](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/83706cc744d8e80ceea5ac45b49e2ed0b0444fff/src/host/index.ts#L279-L291)

委派设定和取消接线。

<details>
<summary>查看原文（13行）</summary>

```text
      setup: (childCtx: ChildCtx, child: AgentLike) => {
        child.session.append('sandbox/mode', { mode: 'workspace-write', source: 'delegation' })
        if (childCtx.get('approval') !== undefined) child.session.append('approval/policy', { policy: 'never', source: 'delegation' })
        presets?.composeFrom?.(childCtx, parent.ctx)
        let order: number | undefined
        try { order = childCtx.systemPrompt?.getContextOrder?.('SUBAGENT_DELEGATION') } catch { order = undefined }
        childCtx.systemPrompt?.context({ name: 'agent-compare:candidate', ...(order === undefined ? {} : { order }), text: DELEGATION_TEXT })
      },
    })
    const child = handle.agent
    const start = child.session.seq
    const onAbort = (): void => { try { child.cancel({ kind: 'parent' }) } catch { /* already stopped */ } }
    req.signal.addEventListener('abort', onAbort, { once: true })
```

</details>

**依据 4 · 源码核查**：[src/core/checks.ts:73-93](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/83706cc744d8e80ceea5ac45b49e2ed0b0444fff/src/core/checks.ts#L73-L93)

透明内容与渲染可见性处理。

<details>
<summary>查看原文（21行）</summary>

```text
  if ([document.documentElement, body].some(el => getComputedStyle(el).opacity === '0')) return false

  // innerText already accounts for layout, line breaks and hidden elements, but includes
  // content under opacity:0. Split only where a transparent subtree contains rendered text.
  const transparent = new Set<Element>()
  const mixed = new Set<Element>()
  for (const element of body.querySelectorAll('*')) {
    if (getComputedStyle(element).opacity !== '0' || !element.getClientRects().length) continue
    const text = element instanceof HTMLElement ? element.innerText : element.textContent
    if (!text?.trim()) continue
    transparent.add(element)
    for (let p = element.parentElement; p && !mixed.has(p); p = p.parentElement) mixed.add(p)
  }
  if (!transparent.size) return true

  // Keep native whitespace for matching. Ignore layout whitespace only to locate the
  // transparent characters within that same native string.
  const compact = (value: string): string => value.replace(/[ \t\r\n\f]/g, '')
  const hidden: Array<[number, number]> = []
  let characters = ''
  let visibleMatch = false
```

</details>

**依据 5 · 源码核查**：[src/host/index.ts:824-838](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/83706cc744d8e80ceea5ac45b49e2ed0b0444fff/src/host/index.ts#L824-L838)

追踪遮盖和揭晓前差异拒绝。

<details>
<summary>查看原文（15行）</summary>

```text
    async trace(b) {
      const runId = runIdOf(b), r = await comparer.get(runId)
      const c = r?.candidates.find((x) => x.label === label(b.label))
      if (r === undefined || c === undefined) throw new HttpError(404, '没有这个候选')
      const stored = await comparer.readTrace(runId, c.label) ?? EMPTY_TRACE
      return traceView(stored, { blind: !identitiesShown(r), ...(c.strategy ? { strategy: c.strategy } : {}), summary: b.summary === true })
    },
    async patch(b) {
      const r = await comparer.get(runIdOf(b))
      const c = r?.candidates.find((x) => x.label === label(b.label))
      if (r === undefined || c?.patchFile === undefined) throw new HttpError(404, 'no patch')
      // An open comparison shows every change from the start; a blind one after the pick.
      if (!identitiesShown(r)) throw new HttpError(403, '选择之后才能查看改动')
      const text = await readFile(c.patchFile, 'utf8')
      return { sha256: c.patchSha256, truncated: text.length > 400_000, text: text.slice(0, 400_000) }
```

</details>

#### 缺口

- 宿主与预览真实终止及权限执行未验证
  **影响**：不能将文件和 UI 层作为完整隔离
  **进一步探讨**：在独立环境核对网络、文件和预览退出状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 选中后的采用和撤销怎样保护用户编辑？

**研究主题**：缺陷与关键质疑、工程质量与复用、功能与机制

#### 完整回答

选中之后并不马上写入。宿主提供预检与三类用途入口。核心会核对封存的候选提交是否仍匹配，工作区写回要求共同验收合格，已存在但未确认停止的预演会阻塞。未通过的候选可另存分支供审阅，该路径给出未验收提示。对于已有采用记录的撤销，先比较受影响文件当前树与候选树，发现后编辑即拒绝，然后交给受保护恢复流程。

跨会话操作核对宿主解析出的会话，发现与运行记录不符需明确确认。该确认限制误操作，文件撤销本身无法恢复已执行脚本的外部影响。长路径和行尾修订是固定作者说明，不能直接宣称在所有 Windows 或文件系统运行通过。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/index.ts:757-765](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/83706cc744d8e80ceea5ac45b49e2ed0b0444fff/src/host/index.ts#L757-L765)

采用理由绑定选择，预检和采用为不同入口。

```text
    async explain(b) {
      if (!(CANDIDATE_LABELS as readonly unknown[]).includes(b.pick)) throw new HttpError(400, 'pick must name the version being explained')
      const reasons = Array.isArray(b.reasons) ? b.reasons : []
      if (reasons.length > PICK_REASONS.length || reasons.some(reason => !(PICK_REASONS as readonly unknown[]).includes(reason))) throw new HttpError(400, 'reasons must be known pick reasons')
      if (b.note !== undefined && typeof b.note !== 'string') throw new HttpError(400, 'note must be text')
      return present(await comparer.explainChoice(runIdOf(b), reasons as PickReason[], typeof b.note === 'string' ? b.note : undefined, b.pick as CandidateLabel))
    },
    async preflight(b) { return { ...await comparer.adoptPreflight(runIdOf(b)), protectedWorktreeApply: true } },
    async adopt(b) { return present(await comparer.adopt(runIdOf(b), b.mode === 'branch' ? 'branch' : b.mode === 'folder' ? 'folder' : 'worktree')) },
```

**依据 2 · 源码核查**：[src/host/action-access.ts:29-36](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/83706cc744d8e80ceea5ac45b49e2ed0b0444fff/src/host/action-access.ts#L29-L36)

跨会话检查及确认要求。

```text
export async function authorizeComparisonAction(comparer: Pick<Comparer, 'get'>, caller: { session: { id: string; header?: { origin?: string } } } | undefined, runId: string, confirmation: unknown, signal?: AbortSignal): Promise<void> {
  if (!caller?.session.id || caller.session.header?.origin === 'subagent') throw new HttpError(403, '请从主对话操作这次比较。')
  signal?.throwIfAborted()
  const record = await comparer.get(runId)
  signal?.throwIfAborted()
  if (!record) throw new HttpError(404, '没有这次比较')
  if ((!record.sessionId || record.sessionId !== caller.session.id) && confirmation !== true) {
    throw new HttpError(409, '这次比较不属于当前对话。请核对项目和运行编号，再确认操作。', 'other-session-confirmation')
```

**依据 3 · 源码核查**：[src/core/orchestrator.ts:1110-1129](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/83706cc744d8e80ceea5ac45b49e2ed0b0444fff/src/core/orchestrator.ts#L1110-L1129)

候选树完整性、分支和工作区采用的不同门槛。

<details>
<summary>查看原文（20行）</summary>

```text
      if ((await treeOf(r.baseline.repoRoot, c.candidateCommit)) !== c.candidateTree) throw new AdoptError('integrity', '候选提交和封存的内容不一致')
      const repo = r.baseline.repoRoot
      const scratch = this.store.artifacts(runId)
      const nameStatus = await nameStatusOf(repo, r.baseline.snapshotCommit, c.candidateCommit)
      const touched = nameStatus.map((n) => n.path)

      if (mode === 'branch') {
        this.assertOpen()
        const verified = c.verdict?.eligible === true
        const { branch } = await adoptAsBranch({ baseline: r.baseline, candidateCommit: c.candidateCommit, nameStatus, scratchDir: scratch, branch: `agent-compare/${runId}-${pick}`, ...(verified ? {} : { note: 'not verified' }) })
        r.adoption = { label: pick, mode, state: 'adopted', startedAt: Date.now(), endedAt: Date.now(), branch, message: `已创建分支 ${branch}（含一个提交）；当前 checkout、文件和 index 均未改动${verified ? '' : '。注意：这一版没有通过共同验收'}` }
        r.state = 'adopted'
        await this.save(r)
        return r
      }

      if (c.verdict?.eligible !== true) {
        throw new AdoptError('ineligible', `这一版没有通过共同验收，不能写入工作区：${(c.verdict?.reasons ?? ['没有验收结论']).join('；')}。可以另存为分支查看。`)
      }
      if (r.adoption?.rehearsal?.stopUnconfirmed) throw new AdoptError('state', '先前预演的进程停止状态未知，副本仍保留；请先检查该任务进程')
```

</details>

**依据 4 · 源码核查**：[src/core/orchestrator.ts:1338-1352](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/83706cc744d8e80ceea5ac45b49e2ed0b0444fff/src/core/orchestrator.ts#L1338-L1352)

按受影响路径保护后编辑并保存撤销状态。

<details>
<summary>查看原文（15行）</summary>

```text
      if (r.state !== 'adopted' || a?.mode !== 'worktree' || a.preAdoptCommit === undefined || a.writtenPaths === undefined) throw new AdoptError('state', '只有写入工作区或保存到文件夹的采用可以撤销')
      const c = r.candidates.find((x) => x.label === a.label)!
      const repo = r.baseline.repoRoot
      const candidateTree = await treeOf(repo, c.candidateCommit!)
      const now = await snapshotTree(repo, this.store.artifacts(runId), ALWAYS_EXCLUDED)
      const edited = await changedPaths(repo, candidateTree, now, a.writtenPaths)
      if (edited.length > 0) throw new AdoptError('overlap', `采用之后你改过这些文件，为避免覆盖，没有撤销：${edited.slice(0, 10).join('、')}`)
      const protectedApply = a.fileTransfer !== undefined && a.transferDirection !== 'undo'
      if (!protectedApply) {
        if (a.fileTransfer) (a.retainedTransfers ??= []).push(a.fileTransfer)
        a.fileTransfer = newFileTransferRef(); a.transferDirection = 'undo'; a.transferReturn = 'adopted'
      }
      a.state = 'reverting'; r.state = 'adopting'
      await this.save(r)
      const undo = await undoAdoption(repo, this.store.artifacts(runId), { preAdoptCommit: a.preAdoptCommit, candidateCommit: c.candidateCommit!, touched: a.writtenPaths,
```

</details>

**依据 5 · 作者声明**：[CHANGELOG.md:14-17](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/83706cc744d8e80ceea5ac45b49e2ed0b0444fff/CHANGELOG.md#L14-L17)

作者记录文本验收和普通目录保存方面的改动。

```text
- Page and interaction text checks wait for fully transparent confirmations to become visible. A visible copy of the same message can still satisfy the check.
- Screen readers can identify the current candidate stage, navigate the preview sizes as one group, and distinguish a tool receipt from the comparison in the main conversation.
- Reject invalid candidate counts, styles and model selections before allocating a private workspace for a folder comparison.
- Plain-folder comparisons preserve generated line endings when saving files. On Windows, adoption and undo work when the private checkout extends beyond the usual path-length limit.
```

#### 缺口

- 跨会话权限、恢复后的文件与外部副作用未实际验证
  **影响**：不能承诺全范围撤销
  **进一步探讨**：分别核对工作区、分支与普通目录的受影响文件和外部状态

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么时候值得试用，如何计算一个合格方案的成本？

**研究主题**：效果与总成本、采用判断

#### 完整回答

在确实需要比较合理候选、能准备无敏感数据临时项目并可人工检查输出时，先用两个版本做有限试用。确认同一输入和验收、检查结果和采用目标一致，以及预览与候选均退出。普通目录在私有工作区生成，用户仍需确认最终复制的位置。

成本以一个合格交付计入每个候选的模型请求、依赖和运行消耗、人工比较、采用和回退。并行可缩短等待，无法从并行推出总成本低。候选文本、共同验收结果、工具回执和用途页面是不同状态来源；状态一旦不可靠，暂停采用，保留原任务材料并转人工比较。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/index.ts:503-518](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/83706cc744d8e80ceea5ac45b49e2ed0b0444fff/src/host/index.ts#L503-L518)

启动和异步状态明示为不同工具。

<details>
<summary>查看原文（16行）</summary>

```text
    async execute(args: StartToolArgs, exec: ToolExec) {
      if (exec.agent === undefined) throw new Error('agent_compare_start must be called by an agent')
      if (isDelegated(exec.agent)) return { error: 'A delegated or candidate agent cannot start another comparison.' }
      return startToolComparison(args, { ...exec, agent: exec.agent }, {
        preferences: sessionId => preferences.load(sessionId), currentRoute, repoFor,
        start: input => comparer.start(input),
        // A tool call has no ticked messages; a saved manual selection falls back to the recent exchanges.
        conversationContext: async (agent, saved) => buildConversationContext(agent.session.snapshotEvents(0), contextRequestOf(saved), await pendingNotes(agent.session)),
      })
    },
  })), 'agent-compare: agent_compare_start tool')

  ctx.effect(() => ctx.tools.register(defineTool({
    name: 'agent_compare_status',
    description: 'Report the state of an AgentCompare run (or the latest one for this main conversation): candidate stages, checks, adoption eligibility, the user\'s choice and adoption result. Reconcile interruption and owned previews when a previous host has exited. In a blind comparison, style and model names appear only after the user chose; an open comparison shows them throughout.',
    parameters: { run_id: { type: 'string', description: 'Run id; omit for the latest run of this conversation.' } },
```

</details>

**依据 2 · 源码核查**：[src/core/orchestrator.ts:218-234](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/83706cc744d8e80ceea5ac45b49e2ed0b0444fff/src/core/orchestrator.ts#L218-L234)

普通目录及 Git 起点的差异。

<details>
<summary>查看原文（17行）</summary>

```text
    if (workspace.kind === 'repository') {
      root = workspace.root
      projectPath = workspace.projectPath || undefined
    } else {
      root = await createPrivateWorkspace(this.store.workspace(runId))
      target = { kind: 'folder', ...(workspace.folder ? { folder: workspace.folder } : {}) }
    }
    const info = await inspectProject(projectDirectory(root, projectPath))
    const blind = input.blind !== false

    const scratch = this.store.artifacts(runId)
    await mkdir(scratch, { recursive: true })
    const head = await headCommit(root)
    const tree = await snapshotTree(root, scratch, ALWAYS_EXCLUDED)
    const dirty = head === undefined ? true : tree !== (await treeOf(root, head))
    const acceptance = await buildAcceptance(root, tree, info, input.checks, input.windowsProcessCompat ?? 'auto', projectPath)
    const snapshotCommit = await commitTree(root, tree, [head], `agent-compare baseline ${runId}`)
```

</details>

**依据 3 · 源码核查**：[src/core/orchestrator.ts:1126-1134](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/83706cc744d8e80ceea5ac45b49e2ed0b0444fff/src/core/orchestrator.ts#L1126-L1134)

验收和预演状态门槛。

```text
      if (c.verdict?.eligible !== true) {
        throw new AdoptError('ineligible', `这一版没有通过共同验收，不能写入工作区：${(c.verdict?.reasons ?? ['没有验收结论']).join('；')}。可以另存为分支查看。`)
      }
      if (r.adoption?.rehearsal?.stopUnconfirmed) throw new AdoptError('state', '先前预演的进程停止状态未知，副本仍保留；请先检查该任务进程')
      this.adoptionControllers.set(runId, { controller, record: r })
      const signal = AbortSignal.any([this.lifetime.signal, controller.signal])
      r.adoption = { label: pick, mode, state: 'rehearsing', startedAt: Date.now() }
      r.state = 'adopting'
      await this.save(r)
```

#### 缺口

- 候选全量耗时、费用与人工比较成本未测
  **影响**：不足以推广持续采用
  **进一步探讨**：以同一验收用例记录所有候选和人手审阅的时间与模型额度

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 共同验收与留痕能否降低选择错误？

**研究主题**：新假设与验证、贡献与相对优势

#### 完整回答

固定任务和同一验收，比较人工单版、双版但不显示过程、双版保留追踪和分阶段预检三种做法。事先定义误采用为选中后因共同验收、受影响文件或预览退出失败回退。分开记录选择错误、运行资源、到合格交付的时间与人工复核。可见文字检查可能降低把隐藏结果误判为完成的次数；会话和用户可见追踪也可能增加审阅负担。如果误采用不减少或总合格交付成本增长且质量无改善，假设不成立。

#### 证据与依据

**依据 1 · 源码核查**：[src/core/checks.ts:93-119](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/83706cc744d8e80ceea5ac45b49e2ed0b0444fff/src/core/checks.ts#L93-L119)

实际检视可见文本而非仅依赖存在。

<details>
<summary>查看原文（27行）</summary>

```text
  let visibleMatch = false
  const read = (element: Element): void => {
    const style = getComputedStyle(element)
    if (style.display === 'none' || style.contentVisibility === 'hidden') return
    if (transparent.has(element)) {
      const from = characters.length
      characters += compact(element instanceof HTMLElement ? element.innerText : element.textContent ?? '')
      hidden.push([from, characters.length])
    } else if (!mixed.has(element) && style.display !== 'contents' && element instanceof HTMLElement) {
      const text = element.innerText
      if (text.includes(expected)) visibleMatch = true
      characters += compact(text)
    } else {
      for (const child of element.childNodes) {
        if (child instanceof Element) read(child)
        else if (child.nodeType === Node.TEXT_NODE && style.visibility === 'visible') {
          let value = child.nodeValue ?? ''
          if (style.textTransform === 'uppercase') value = value.toUpperCase()
          else if (style.textTransform === 'lowercase') value = value.toLowerCase()
          else if (style.textTransform === 'capitalize') value = value.replace(/(^|\s)(\p{L})/gu, (_, space: string, letter: string) => space + letter.toUpperCase())
          characters += compact(value)
        }
      }
    }
  }
  read(body)
  if (visibleMatch) return true
```

</details>

**依据 2 · 源码核查**：[src/host/index.ts:824-838](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/83706cc744d8e80ceea5ac45b49e2ed0b0444fff/src/host/index.ts#L824-L838)

比较追踪和揭晓限制可作为实验变量。

<details>
<summary>查看原文（15行）</summary>

```text
    async trace(b) {
      const runId = runIdOf(b), r = await comparer.get(runId)
      const c = r?.candidates.find((x) => x.label === label(b.label))
      if (r === undefined || c === undefined) throw new HttpError(404, '没有这个候选')
      const stored = await comparer.readTrace(runId, c.label) ?? EMPTY_TRACE
      return traceView(stored, { blind: !identitiesShown(r), ...(c.strategy ? { strategy: c.strategy } : {}), summary: b.summary === true })
    },
    async patch(b) {
      const r = await comparer.get(runIdOf(b))
      const c = r?.candidates.find((x) => x.label === label(b.label))
      if (r === undefined || c?.patchFile === undefined) throw new HttpError(404, 'no patch')
      // An open comparison shows every change from the start; a blind one after the pick.
      if (!identitiesShown(r)) throw new HttpError(403, '选择之后才能查看改动')
      const text = await readFile(c.patchFile, 'utf8')
      return { sha256: c.patchSha256, truncated: text.length > 400_000, text: text.slice(0, 400_000) }
```

</details>

#### 缺口

- 只有机制和假设
  **影响**：不能声称减少采用错误
  **进一步探讨**：用非敏感临时目录固定任务并对三组采相同口径

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
