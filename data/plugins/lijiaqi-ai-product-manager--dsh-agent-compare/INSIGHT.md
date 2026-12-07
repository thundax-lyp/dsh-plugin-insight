# 鲸挑细选 · Agent Compare

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[4f89a2a](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/tree/4f89a2a712a04ff1cfbcc9601a4320af9fe1b537)

<!-- BEGIN META -->
[![GitHub ★ 577](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=577&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare) [![npm 30d 500,939](https://img.shields.io/static/v1?label=npm+30d&message=500%2C939&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agent-compare) [![最新发布 2026-12-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agent-compare)
<!-- END META -->

> **功能**：在 DSH 主对话中生成两至四份回答、文件或网页方案，按共同条件比较，并审查后采用。

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 追到同一任务快照、并行候选与一致验收。[Q03](#research-q03) 表明用户能在确认受影响路径后才写入目标，并从采用记录中核查结果。

> **主要限制**：[Q02](#research-q02) 的归属判决依赖宿主产生的事件记录，无法替代宿主隔离。[Q03](#research-q03) 的文件撤销只覆盖掌握的路径，项目脚本引发的外部状态需独立处理。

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
  - [Q01 · 什么任务值得并排比较，任务、上下文和候选身份如何绑定？](#detail-section-11)
  - [Q02 · 候选副本、宿主边界与共同验收怎样支持同口径比较？](#detail-section-12)
  - [Q03 · 选中之后，采用、撤销及清理分别保护哪些状态？](#detail-section-13)
  - [Q04 · 什么任务适合先试用，预热和恢复如何影响每份合格交付的投入？](#detail-section-14)
  - [Q05 · 共同验收与状态留痕能否减少 DSH 用户的误采用？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适合需要比较多个同样合理的页面、文件或回答方案，并能提前约定共同验收的 DSH 用户。

手工开多个会话也可比较方案，不过需要各自保存提示、同步基线、运行检查并记录选用结果。若任务可以明确地单版验收，额外候选可能只增加复核。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 发起并查看比较 | 把同一任务交给两至四个候选 | 需有具备所需服务的 DSH 主会话 |
| 盲选与揭示 | 先看结果再查看候选风格或模型 | 输出内容可能被用户辨识 |
| 文件与页面检查 | 比较文件或运行预览，按共同条件检查 | 浏览器验证受项目和宿主环境约束 |
| 审查采用 | 预览受影响文件并确认写入或另存 | 直接写入 Git 工作区要求候选合格 |
| 状态与恢复 | 查阅最近进度并检查已记录的写入或预览 | 外部状态及归属无法证实的资源需分别处理 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 清单指定的 Node 与 DSH，及宿主 agents、tools、commands、sandbox | 必需 | 挂载工具、启动候选并准备项目进程边界 | 能力检查阻止正常发起 |
| Web 客户端功能及已认证宿主路由 | 使用对话界面时 | 显示和控制候选 | 部分界面或路由不可用 |
| Git、项目工具链和可用模型路线 | 生成及检查方式所需 | 绑定快照、生成及验证候选 | 生成失败，或仅保留可读结果 |
| 浏览器和 Playwright | 指定页面检查时 | 展示并检查页面交互 | 不能获得对应浏览器检查结果 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 准备 | 用户以独立小项目约定任务和共同检查 | 可以用同一判据审阅两版 |
| 比较 | 宿主从同一基线创建候选，用户检查进度和证据 | 检查失败或归属异常须显式处理 |
| 审查并采用 | 用户比较结果并确认具体目的地 | Git 工作区写入需通过资格及目标预查 |
| 退出 | 用户复核采用结果、预览结束与副本状态 | 待恢复项先处理，不把资源释放当作文件撤销 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次使用 | 插件、工具链与样例项目空间 | 配置宿主与共同检查 | 实作耗时未知 |
| 持续使用 | 各候选模型调用、副本、安装与预览 | 逐版验收及选择 | 预热只适用部分依赖，实际调用费用未知 |
| 失败恢复 | 保留副本、重跑检查及日志 | 核对进程、状态和受影响文件 | 外部副作用需另行处理，恢复时长未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 结果并排比较 | 统一基线和验收，候选有单独状态 | 可比性在真实任务中的提高幅度 |
| 采用过程 | 资格、目标冲突和尝试写入可追踪 | 宿主中断后的实际恢复率 |
| 减少重复安装 | 合格项目可复制一次预热的依赖 | 不同项目缓存命中、时间和模型总费用 |

> **思考**：[Q02](#research-q02) 的归属判决依赖宿主产生的事件记录，无法替代宿主隔离。[Q03](#research-q03) 的文件撤销只覆盖掌握的路径，项目脚本引发的外部状态需独立处理。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 追到同一任务快照、并行候选与一致验收。[Q03](#research-q03) 表明用户能在确认受影响路径后才写入目标，并从采用记录中核查结果。

[Q02](#research-q02) 将封存树、验收漂移和宿主事件分别判定，便于明确某次失败属于候选内容还是环境。[Q03](#research-q03) 将写入意图、结果核对及恢复状态分开持久化，便于处理部分写入和并发编辑。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的归属判决依赖宿主产生的事件记录，无法替代宿主隔离。[Q03](#research-q03) 的文件撤销只覆盖掌握的路径，项目脚本引发的外部状态需独立处理。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先对两个可丢弃页面方案设置一项共同交互检查，比较实际行为和采用前的路径清单。若副本归属、环境或预览停止状态无法查清，保留主项目并在独立会话手工比较。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码显示候选、共同验收、归属判定及写入保护机制。真实宿主兼容、方案质量、资源费用及误选率未核实。

- 已检查：作者 README、包清单、源码路径 CHANGELOG.md、README.md、cordis.patch.yml、lib/host/index.js、package.json、src/client/index.tsx、src/core/adopt.ts、src/core/checks.ts、src/core/deps-warm.ts、src/core/orchestrator.ts、src/core/run-view.ts、src/host/capabilities.ts、src/host/conversation-context.ts、src/host/index.ts、src/host/request.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：按固定根包核查包导出、宿主和客户端入口及主要运行与采用链路。相邻历史版本的结论仅用于确定复核问题；真实包下载和宿主执行均没有本次证据。
- 下一步：独立项目先确认支持的宿主与 Node，保留两版的用量、共同验收、人工审查及退出记录；随后用同条件手工多版做反证。

**分析版本**

- **仓库**：[lijiaqi-AI-Product-Manager/dsh-agent-compare](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare)
- **版本号**：3.6.1（[固定提交 4f89a2a](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/tree/4f89a2a712a04ff1cfbcc9601a4320af9fe1b537)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出把共同验收、候选归属和采用状态交给审阅者，可能降低误选未达标方案的概率。需对照同模型、同任务的手工多版流程验证。

独立项目先确认支持的宿主与 Node，保留两版的用量、共同验收、人工审查及退出记录；随后用同条件手工多版做反证。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 34 | 5733 | — | — | 105672 |
| .tsx | example | 2 | 29 | 27 | 0 | — |
| .ts | example | 2 | 24 | 22 | 0 | — |
| .js | source | 49 | 10186 | 9215 | 997 | — |
| .cjs | source | 4 | 723 | 687 | 38 | — |
| .mjs | source | 25 | 4331 | 4058 | 162 | — |
| .tsx | source | 11 | 3138 | 2814 | 252 | — |
| .ts | source | 64 | 11893 | 9965 | 1320 | — |
| .cts | source | 3 | 544 | 487 | 37 | — |
| .ts | test | 67 | 7958 | 7320 | 191 | — |
| .mjs | test | 3 | 193 | 185 | 8 | — |

</details>

**活跃度**

[![Issue 未关闭 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=5&color=737b86&logo=github)](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 51](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=51&color=737b86&logo=github)](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 50](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=50&color=737b86&logo=github)](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在共享任务和验收条件下，DSH 用户怎样判断两至四份方案的可比性、候选归属和最终采用结果？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 什么任务值得并排比较，任务、上下文和候选身份如何绑定？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

当两个页面结构都可能满足任务，且用户能预先写出共同验收条件，插件把候选生成、查看、选中与后续采用集中在一条 DSH 主对话。合格结果应同时通过共同检查并便于用户解释取舍。手工开独立会话也能得到多份方案，但使用者要自行统一输入、切换进度并记录选择。如果工作只有一个明确修复目标，多候选增加的审查成本缺乏明确回报。

宿主的启动工具读取会话偏好，拒绝由委派候选再次启动；后续状态工具通过原会话读取进度。上下文选择用消息内容与角色摘要识别变化，且历史文字片段有单条及总体上限。生成过程让不同候选共享任务、上下文与验收，但允许不同风格或模型路线。同模型不同风格更适合比较方案；跨模型是在该任务、分配和预算下比较观测结果。盲选默认打乱分配、在选择前限制公开身份及部分元数据，输出内容本身仍可能带有可识别风格。最终回答按字符边界留下截断提示，长答完整性仍有上限。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/index.ts:547-582](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/4f89a2a712a04ff1cfbcc9601a4320af9fe1b537/src/host/index.ts#L547-L582)

启动与状态工具分工明确，委派代理不能再发起比较。

<details>
<summary>查看原文（36行）</summary>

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
      })
    },
  })), 'agent-compare: agent_compare_start tool')

  ctx.effect(() => ctx.tools.register(defineTool({
    name: 'agent_compare_status',
    description: 'Report the state of an AgentCompare run (or the latest one for this main conversation): candidate stages, checks, adoption eligibility, the user\'s choice and adoption result. Reconcile interruption and owned previews when a previous host has exited. In a blind comparison, style and model names appear only after the user chose; an open comparison shows them throughout.',
    parameters: { run_id: { type: 'string', description: 'Run id; omit for the latest run of this conversation.' } },
    output: { schema: { type: 'json' }, render: (_a: unknown, v: unknown) => [{ type: 'text', text: JSON.stringify(v, null, 2) }] },
    async execute(args: { run_id?: string }, exec: ToolExec) {
      const status = await readComparisonStatus(comparer, exec.agent, args.run_id, exec.signal)
      return 'error' in status ? status : { ...brief(status.record), control: status.control }
```

</details>

**依据 2 · 源码核查**：[src/host/conversation-context.ts:62-78](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/4f89a2a712a04ff1cfbcc9601a4320af9fe1b537/src/host/conversation-context.ts#L62-L78)

列出消息时按角色和内容生成摘要，支持核对选择时所见版本。

<details>
<summary>查看原文（17行）</summary>

```text
export class ChangedContextSelectionError extends Error {
  constructor() { super('所选的主对话消息已变更或不在当前对话中，请重新选择。') }
}

function entryDigest(entry: ContextEntry): string {
  return createHash('sha256').update(entry.role).update('\0').update(entry.text).digest('hex')
}

/** The digest identifies the complete message even when just its opening fits in the picker. */
export function listedEntries(events: readonly ContextSourceEvent[]): Array<ContextEntry & { chars: number; digest: string }> {
  return conversationEntries(events).slice(-LISTED_ENTRIES).map(entry => ({
    ...entry, chars: entry.text.length, digest: entryDigest(entry),
    text: entry.text.length > 400 ? `${entry.text.slice(0, characterBoundary(entry.text, 400))}…` : entry.text,
  }))
}

const LABEL: Record<ContextRole, string> = { user: 'User', assistant: 'Assistant', summary: 'Conversation summary', note: 'AgentCompare result' }
```

</details>

**依据 3 · 源码核查**：[src/core/orchestrator.ts:237-253](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/4f89a2a712a04ff1cfbcc9601a4320af9fe1b537/src/core/orchestrator.ts#L237-L253)

基线树与共同验收在候选分配前绑定，默认盲选顺序随机化。

<details>
<summary>查看原文（17行）</summary>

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
    const order = strategies.map((_, i) => i)
    if (blind && input.assignment !== 'fixed') {
      for (let i = order.length - 1; i > 0; i--) { const j = randomInt(i + 1); [order[i], order[j]] = [order[j]!, order[i]!] }
    }
    const mk = (label: CandidateLabel, i: number): Candidate => ({ label, strategy: strategies[i]!, route: routes[i]!, stage: 'queued', timings: {} })
```

</details>

**依据 4 · 源码核查**：[src/core/orchestrator.ts:501-511](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/4f89a2a712a04ff1cfbcc9601a4320af9fe1b537/src/core/orchestrator.ts#L501-L511)

保留最终回答并经上限函数处理。

<details>
<summary>查看原文（11行）</summary>

```text
      c.stopReason = result.stopReason
      c.usage = result.usage
      if (result.childId !== undefined) c.childId = result.childId
      if (result.actualRoute !== undefined) c.actualRoute = result.actualRoute
      // An answer is the result itself: keep it whole up to a generous bound, cut on a
      // complete character, and say so when it was cut.
      if (result.summary !== undefined) c.summary = boundSummary(result.summary)
      if (result.outsideWrites?.length) {
        c.outsideWrites = result.outsideWrites.slice(0, 50)
        // A sibling that already has a verdict may have been written into; judge it again.
        for (const other of record.candidates) if (other !== c && other.verdict !== undefined) other.verdict = verdictOf(other, record.acceptance, record.candidates)
```

</details>

**依据 5 · 源码核查**：[src/core/run-view.ts:173-207](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/4f89a2a712a04ff1cfbcc9601a4320af9fe1b537/src/core/run-view.ts#L173-L207)

公开结构根据揭示状态隐藏模型等身份及多项元数据。

<details>
<summary>查看原文（35行）</summary>

```text
    }),
    candidates: candidates.map((candidate) => {
      const c = revealed ? candidate : { ...candidate, ...blindEvidence(candidate) }
      const shownText = (text: string): string => revealed ? text : maskStyle(text, candidate.strategy)
      return {
      label: c.label,
      stage: c.stage,
      timings: c.timings,
      hasScreenshot: c.screenshot !== undefined,
      hasMobileScreenshot: c.mobileScreenshot !== undefined,
      // A copy sealed with no change has nothing to verify: offering it would only repeat the same failure.
      salvageable: (r.state === 'judging' || r.state === 'interrupted') && (c.stage === 'failed' || c.stage === 'interrupted')
        && (c.error?.stage === 'generating' || c.error?.stage === 'sealing') && !candidate.error?.message.includes(NO_CHANGES)
        && c.dir !== undefined && existsSync(c.dir),
      canReopenPreview: c.stage === 'ready' && c.preview === undefined && c.result === undefined && c.dir !== undefined && existsSync(c.dir),
      ...(candidate.result === undefined || c.stage !== 'ready' ? {} : { result: candidate.result }),
      ...(candidate.previewNote === undefined ? {} : { previewNote: candidate.previewNote }),
      ...(candidate.result === 'answer' && c.stage === 'ready' && candidate.summary ? { answer: shownText(candidate.summary) } : {}),
      // The reply is part of the result: shown as soon as generation ends, beside whatever was built.
      ...(candidate.result !== 'answer' && candidate.summary && c.stage !== 'generating' && c.stage !== 'queued' && c.stage !== 'preparing' ? { reply: shownText(candidate.summary) } : {}),
      ...(candidate.result === 'files' && c.stage === 'ready' && candidate.touchedFiles ? { resultFiles: candidate.touchedFiles.slice(0, 500) } : {}),
      canRetryVerification: canRetryVerification(r, c),
      ...(c.install === undefined ? {} : { install: c.install }),
      ...(c.verificationHistory === undefined ? {} : { verificationHistory: c.verificationHistory }),
      ...(c.generation === undefined ? {} : { generation: c.generation }),
      ...(c.progress === undefined || c.stage !== 'generating' ? {} : { progress: c.progress }),
      ...(c.preview === undefined ? {} : { previewUrl: c.preview.url, previewKind: c.preview.kind }),
      ...(c.checks === undefined ? {} : { checks: c.checks }),
      ...(c.execution === undefined ? {} : { execution: c.execution }),
      ...(!revealed || c.patchStats === undefined ? {} : { patchStats: c.patchStats }),
      ...(!revealed || c.touchedFiles === undefined ? {} : { touchedFiles: c.touchedFiles }),
      ...(c.error === undefined ? {} : { error: c.error }),
      ...(c.verdict === undefined ? {} : { verdict: c.verdict }),
      ...(!revealed || c.usage === undefined ? {} : { usage: c.usage }),
      ...(revealed ? { strategy: c.strategy, route: c.route, ...(c.actualRoute ? { actualRoute: c.actualRoute } : {}), ...(c.summary === undefined ? {} : { summary: c.summary }) } : {}),
```

</details>

#### 缺口

- 缺少目标用户持续使用时的重复任务频率和盲选辨识结果。
  **影响**：只支持明确工作流上的有条件采用推断。
  **进一步探讨**：对有多版设计任务的团队记录任务频率，并在揭示前收集身份猜测。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 候选副本、宿主边界与共同验收怎样支持同口径比较？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

开始时对当前 Git 项目取快照，普通文件夹流程使用内部私有工作区。编排器为候选创建同基线副本，再由宿主创建带各自 cwd 和 workspace-write 请求的会话，并行运行。同一候选封存树与实际待验收目录先核对一致，验收后的漂移仍单独记载。页面检查使用浏览器可见文本、交互步骤及控制台／页面错误，运行时错误后若当前步骤失败，会将后续计划步骤标为未执行；移动端截图另走导航。截图和验收通过只能证明检查覆盖的路径，不能评价完整体验。

候选写入边界依赖宿主，启动能力探针要求 sandbox.confine、环境能力和 commands 等接线。宿主从已记录事件提取副本外写入线索，编排将它保存为拒绝依据，受影响的兄弟候选也会重新判定。这是事后按记录归属并阻止直接采用，和阻止副作用发生是两道不同的控制；事件未覆盖的行为无法靠判决补证。路由接收新宿主提供的已认证 peer，并保留旧入口校验。候选环境或浏览器条件不满足时，应按状态与报错判断可以看静态文件、重试验收，还是要退出比较。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/capabilities.ts:17-24](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/4f89a2a712a04ff1cfbcc9601a4320af9fe1b537/src/host/capabilities.ts#L17-L24)

宿主执行依赖缺失会列为缺项，恢复能力缺失仅给出警告。

```text
  const missing: string[] = [], warnings: string[] = []
  if (services.isolation === 'own-root' && typeof services.agents?.create !== 'function') missing.push('agents.create')
  if (services.isolation === 'shared-root' && typeof services.subagents?.startActivation !== 'function') missing.push('subagents.startActivation')
  if (typeof services.sandbox?.confine !== 'function') missing.push('sandbox.confine')
  if (!services.scrubbedParentEnv) missing.push('scrubbedParentEnv')
  if (typeof services.commands?.register !== 'function') missing.push('commands.register')
  if (typeof services.sessionController?.resolveAgent !== 'function') warnings.push('sessionController.resolveAgent')
  return { ok: missing.length === 0, missing, warnings }
```

**依据 2 · 源码核查**：[src/host/index.ts:320-350](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/4f89a2a712a04ff1cfbcc9601a4320af9fe1b537/src/host/index.ts#L320-L350)

候选拥有自身会话与 cwd，由宿主接收写入边界及取消请求。

<details>
<summary>查看原文（31行）</summary>

```text
    const presets = parent.ctx.get('agentPresets') as PresetService | undefined
    const agentPreset = presets?.composedPreset?.(parent.ctx)
    const handle = await this.agents.create({
      sessionId: randomUUID(),
      parentAgent: parent,
      meta: {
        cwd: req.cwd,
        parentSession: parent.session.id,
        isSeeded: false,
        origin: 'subagent',
        delegationDepth: (parent.session.header.delegationDepth ?? 0) + 1,
        ...(agentPreset === undefined ? {} : { agentPreset }),
      },
      ...(agentOptions === undefined ? {} : { agentOptions }),
      signal: req.signal,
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
    try {
      // A stop that landed while the session was being created would otherwise never reach it.
      if (req.signal.aborted) throw new Error('cancelled before the candidate started')
```

</details>

**依据 3 · 源码核查**：[src/host/index.ts:366-379](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/4f89a2a712a04ff1cfbcc9601a4320af9fe1b537/src/host/index.ts#L366-L379)

从宿主会话事件提取最终回答、用量、失败及外部写入线索。

<details>
<summary>查看原文（14行）</summary>

```text
      const events = child.session.snapshotEvents(start)
      const summary = finalText(events)
      const actual = observedRoute(child)
      const failure = req.signal.aborted ? undefined : turnFailure(events)
      const outside = writesOutside(events, req.cwd)
      return {
        stopReason: req.signal.aborted ? 'aborted' : stopReasonOf(events),
        ...(failure === undefined ? {} : { failure }),
        ...(outside.length ? { outsideWrites: outside } : {}),
        childId: child.session.id,
        ...(summary === '' ? {} : { summary }),
        usage: usageFromEvents(events),
        trace: traceOf(events, startedAt),
        ...(actual?.model === undefined ? {} : { actualRoute: { ...(actual.provider === undefined ? {} : { provider: actual.provider }), model: actual.model, ...(actual.reasoningEffort === undefined ? {} : { reasoningEffort: actual.reasoningEffort }) } }),
```

</details>

**依据 4 · 源码核查**：[src/host/request.ts:45-62](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/4f89a2a712a04ff1cfbcc9601a4320af9fe1b537/src/host/request.ts#L45-L62)

新宿主 peer 与旧认证检查存在清晰分支。

<details>
<summary>查看原文（18行）</summary>

```text
export async function routeRejection(request: IncomingMessage, connection: RouteConnection | undefined, peer?: RoutePeer): Promise<401 | 403 | 503 | undefined> {
  try {
    if (typeof connection?.requestRejection === 'function') {
      const rejection = await connection.requestRejection(request)
      // Preserve the legacy handler's response. The host admission check still owns the decision.
      return rejection === undefined ? undefined : 403
    }
    // Newer WebServer handlers receive the peer admitted by auth: 'required'.
    if (peer !== undefined) return peerRejection(peer)
    if (typeof connection?.admit !== 'function') return 503
    const result = await connection.admit(request)
    if (result === null || typeof result !== 'object') return 503
    if ('rejection' in result) {
      return result.rejection === 401 || result.rejection === 403 ? result.rejection : 503
    }
    return peerRejection((result as { peer?: RoutePeer }).peer)
  } catch {
    return 503
```

</details>

**依据 5 · 源码核查**：[src/core/orchestrator.ts:501-522](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/4f89a2a712a04ff1cfbcc9601a4320af9fe1b537/src/core/orchestrator.ts#L501-L522)

保存副本外写入线索并重算兄弟候选判决，之后仍走封存检查。

<details>
<summary>查看原文（22行）</summary>

```text
      c.stopReason = result.stopReason
      c.usage = result.usage
      if (result.childId !== undefined) c.childId = result.childId
      if (result.actualRoute !== undefined) c.actualRoute = result.actualRoute
      // An answer is the result itself: keep it whole up to a generous bound, cut on a
      // complete character, and say so when it was cut.
      if (result.summary !== undefined) c.summary = boundSummary(result.summary)
      if (result.outsideWrites?.length) {
        c.outsideWrites = result.outsideWrites.slice(0, 50)
        // A sibling that already has a verdict may have been written into; judge it again.
        for (const other of record.candidates) if (other !== c && other.verdict !== undefined) other.verdict = verdictOf(other, record.acceptance, record.candidates)
      }
      if (result.trace) saveTrace(result.trace)
      await traceWrites
      await this.noteOutsideChanges(record)
      signal.throwIfAborted()
      // How generation ended is a fact to show, not a verdict: whatever the
      // agent wrote is sealed and verified by the same acceptance either way.
      c.generation = budget.aborted
        ? { ended: 'budget' }
        : result.stopReason === 'completed' ? { ended: 'completed' } : { ended: 'agent-stopped', stopReason: result.stopReason }
      await this.sealAndVerify(lr, c, signal, enter, budget.aborted ? undefined : result.failure)
```

</details>

**依据 6 · 源码核查**：[src/core/run-view.ts:48-89](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/4f89a2a712a04ff1cfbcc9601a4320af9fe1b537/src/core/run-view.ts#L48-L89)

候选外写、兄弟候选进入本副本、完整性或验收问题会影响资格。

<details>
<summary>查看原文（42行）</summary>

```text
/** Decide adoption eligibility from recorded facts only; siblings tell whether another version wrote into this copy. */
export function verdictOf(c: Candidate, acceptance: Acceptance, siblings: readonly Candidate[] = []): Verdict {
  const reasons: string[] = []
  const warnings: string[] = []
  if (c.outsideWrites?.length) {
    reasons.push(WROTE_OUTSIDE)
    warnings.push(`副本之外的写入：${c.outsideWrites.slice(0, 5).join('、')}${c.outsideWrites.length > 5 ? ` 等 ${c.outsideWrites.length} 个` : ''}`)
  }
  const into = c.dir === undefined ? [] : siblings.filter(other => other !== c).flatMap(other => (other.outsideWrites ?? []).filter(target => insideCopy(c.dir!, target)))
  if (into.length) {
    reasons.push(WRITTEN_INTO)
    warnings.push(`被另一版写入的文件：${into.slice(0, 5).map(target => path.relative(c.dir!, target).replace(/\\/g, '/')).join('、')}`)
  }
  if (c.install?.runtime && (c.install.runtime.hostNode !== acceptance.runtime.node || c.install.runtime.platform !== acceptance.runtime.platform)) warnings.push('验收宿主环境与基线记录不同；请在检查依据中核对版本，不能据此视为完全相同的运行条件')
  // No installation and no project command means no project process to constrain.
  const ranProjectProcesses = c.execution !== undefined || c.install !== undefined || (c.checks ?? []).some(k => k.name !== 'browser')
  if (c.execution?.enforcement === 'partial') warnings.push('宿主报告部分文件写入约束，不能视为完整安全沙箱；文件读取和网络也不在此边界内')
  else if (ranProjectProcesses && c.execution?.enforcement !== 'full') warnings.push('没有完整的项目进程约束记录，不能据此认定执行已隔离')
  const NAMES: Record<string, string> = { typecheck: '类型检查', lint: 'Lint', test: '测试', build: '构建', browser: '页面验收' }
  for (const k of c.checks ?? []) {
    if (k.outcome === 'failed' || k.outcome === 'timeout') reasons.push(`${NAMES[k.name] ?? k.name}${k.outcome === 'timeout' ? '超时' : '未通过'}`)
  }
  const browser = c.checks?.find((k) => k.name === 'browser')
  const scripted = acceptance.checks.browser?.steps?.length || acceptance.checks.browser?.expectSelector || acceptance.checks.browser?.expectText
  // An answer changed nothing, so there is no page of its own to accept. Files
  // with nothing to serve have no page to load either; only a scripted page acceptance expects one of them.
  const pageExpected = c.result === undefined || (c.result === 'files' && !!scripted)
  if (acceptance.checks.browser !== undefined && pageExpected && (browser === undefined || browser.outcome === 'skipped')) {
    if (scripted) reasons.push('页面验收没有运行')
    else warnings.push(`页面加载检查没有运行${browser?.reason ? `（${browser.reason}）` : ''}`)
  }
  // Without a shared build there is no failed build behind a dev server.
  if (c.preview?.kind === 'dev' && acceptance.checks.commands.some(k => k.name === 'build')) reasons.push('构建未通过，只能以开发模式预览')
  if (c.previewNote) warnings.push(c.previewNote)
  if ((c.acceptanceTouched ?? []).length > 0) reasons.push(`改动了验收相关文件：${c.acceptanceTouched!.slice(0, 5).join('、')}`)
  if ((c.drift ?? []).length > 0) reasons.push(`验收过程中副本出现未封存的改动：${c.drift!.slice(0, 5).join('、')}。如为生成的构建产物，请先将输出目录加入 .gitignore，再开始新的比较；已跟踪的源码仍会检查。`)
  if (c.checkedTree === undefined || c.checkedTree !== c.candidateTree) reasons.push('验收的内容不是封存的版本')
  if (c.generation?.ended === 'budget') warnings.push('生成被时间预算截断，Agent 没有说完成；以上结论针对截断时已写的文件')
  if (c.generation?.ended === 'agent-stopped') warnings.push(`Agent 没有正常结束（${c.generation.stopReason ?? '未知'}）；以上结论针对它已写的文件`)
  if (c.dependencyChange) warnings.push('改动了依赖（已按锁文件安装）')
  if (c.install && !c.install.frozen) warnings.push('项目没有锁文件，依赖版本可能与你本地不同')
  return { eligible: c.stage !== 'failed' && reasons.length === 0, reasons, warnings }
```

</details>

**依据 7 · 源码核查**：[src/core/orchestrator.ts:761-777](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/4f89a2a712a04ff1cfbcc9601a4320af9fe1b537/src/core/orchestrator.ts#L761-L777)

实际副本树与封存树先比对，验收后记录漂移。

<details>
<summary>查看原文（17行）</summary>

```text
    const checkedTree = await ownedCopyTree(dir, copy, sealedTree)
    if (checkedTree !== sealedTree) throw new StageFailure('sealing', '副本内容与封存的版本不一致，拒绝验收')
    // Let Git exclude untracked output while retaining tracked source, even
    // inside ignored folders. The baseline .gitignore is bound acceptance;
    // folder names alone never justify skipping source changes.
    const driftOf = async (): Promise<string[]> => changedPaths(copy.repo, sealedTree, await ownedCopyTree(dir, copy, sealedTree))
    // A reply without files has nothing to install, check or serve.
    if (scope.answerOnly) return { checks: [], checkedTree, drift: await driftOf(), result: 'answer' }
    const projectDir = projectDirectory(dir, scope.projectPath)
    const project = await profileProject(projectDir)
    const usable = project.info.kind === 'vite' || project.info.node === true
    const sharedCommands = acceptance.checks.commands.length > 0
    // Installing serves the shared commands, or a server the project needs to show itself.
    if (!usable || !(sharedCommands || project.profile === 'vite' || project.profile === 'node-web')) {
      return this.serveFiles(acceptance, projectDir, dir, project, shotBase, signal, driftOf, checkedTree, enter, project.note)
    }
    return this.verifyNodeCopy(acceptance, dir, projectDir, copy, project, shotBase, signal, driftOf, checkedTree, enter, onEvidence, scope.warm)
```

</details>

**依据 8 · 源码核查**：[src/core/checks.ts:338-364](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/4f89a2a712a04ff1cfbcc9601a4320af9fe1b537/src/core/checks.ts#L338-L364)

浏览器检查记录可见文本、交互结果及明确中止边界。

<details>
<summary>查看原文（27行）</summary>

```text
    page.on('pageerror', (e) => { uncaught++; consoleErrors.push(e.message) })
    const target = new URL(check.path ?? '/', url).href
    await page.goto(target, { waitUntil: 'networkidle', timeout: 30_000 })
    const problems: string[] = []
    if (check.expectSelector !== undefined) {
      try { await page.waitForSelector(check.expectSelector, { timeout: 5_000 }) } catch { problems.push(`selector not found: ${check.expectSelector}`) }
    }
    if (check.expectText !== undefined) {
      if (!await hasRenderedText(page, check.expectText)) problems.push(`text not visible after 5 s: ${check.expectText}`)
    }
    await mkdir(path.dirname(screenshotFile), { recursive: true })
    await page.screenshot({ path: screenshotFile, fullPage: false })
    const steps: Array<{ label: string; ok: boolean; detail?: string }> = []
    const planned = check.steps ?? []
    for (let i = 0; i < planned.length; i++) {
      const s = planned[i]!
      const detail = await runStep(page, s)
      steps.push({ label: stepLabel(s), ok: detail === undefined, ...(detail === undefined ? {} : { detail }) })
      // A failed step on a page that threw an uncaught error has already decided
      // the outcome; waiting out every later step only delays the result.
      if (detail !== undefined && uncaught > 0) {
        for (const rest of planned.slice(i + 1)) steps.push({ label: stepLabel(rest), ok: false, detail: '未执行：页面运行时已报错' })
        break
      }
    }
    const failedSteps = steps.filter((s) => !s.ok)
    if (failedSteps.length > 0) problems.push(`验收步骤未通过：${failedSteps.map((s) => `${s.label}（${s.detail}）`).slice(0, 3).join('；')}`)
```

</details>

#### 缺口

- 未取得同版本不同宿主的租约、隔离与浏览器验收结果。
  **影响**：无法保证当前 DSH 版本及操作系统组合的运行兼容。
  **进一步探讨**：在独立空项目用宿主官方能力检查和无外部写入的验收样例验证。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 选中之后，采用、撤销及清理分别保护哪些状态？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

用户选择完成后应先决定目的地。Git 工作区写入要求候选合格，预查比较基线和目标在受影响路径的变化。若只有其他文件变化，系统计算叠加后的目标树，并在必要时预演共同验收；重叠直接停止。分支另存为审阅给未通过检查的候选保留出口，当前工作区不切换。普通目录将文件保存在新目录，纯回答则进入对话，没有文件写入可供采用。

写入采用日志后才做写入与结果核对。遇到部分写入失败，程序按记录的路径尝试恢复；若内容已改或无法恢复，则保留待处置状态。主动撤销也首先检查采用后的用户编辑，避免用旧内容覆盖它。候选预览可按原记录重新打开，资源释放根据归属和实际退出状态进行。项目失联时清理只在证明副本归属后执行，不能证明归属的文件继续保留。项目命令对工作树之外造成的副作用不受文件撤销覆盖。

#### 证据与依据

**依据 1 · 源码核查**：[src/core/adopt.ts:55-71](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/4f89a2a712a04ff1cfbcc9601a4320af9fe1b537/src/core/adopt.ts#L55-L71)

将受影响路径与目标实际变化比较，并生成预期目标树。

<details>
<summary>查看原文（17行）</summary>

```text
export async function preflight(input: AdoptInput): Promise<Preflight> {
  const repo = input.baseline.repoRoot
  const touched = input.nameStatus.map((n) => n.path)
  const target = await targetState(repo, input.scratchDir, touched)
  for (const file of touched) {
    if (target.files![file]?.kind !== 'missing' && await gitTry(repo, ['cat-file', '-e', `${target.tree}:${file}`]) === undefined) {
      return { ok: false, reason: 'overlap', overlapping: [file], target }
    }
  }
  if (target.tree !== input.baseline.snapshotTree) {
    const overlapping = await changedPaths(repo, input.baseline.snapshotTree, target.tree, touched)
    if (overlapping.length > 0) return { ok: false, reason: 'overlap', overlapping, target }
  }
  const expectedTree = target.tree === input.baseline.snapshotTree
    ? await treeOf(repo, input.candidateCommit)
    : await overlayTree(repo, input.scratchDir, target.tree, input.candidateCommit, input.nameStatus)
  return { ok: true, targetChanged: target.tree !== input.baseline.snapshotTree, target, expectedTree }
```

</details>

**依据 2 · 源码核查**：[src/core/orchestrator.ts:1112-1137](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/4f89a2a712a04ff1cfbcc9601a4320af9fe1b537/src/core/orchestrator.ts#L1112-L1137)

工作区、普通目录、纯回答与另存分支走不同采用规则。

<details>
<summary>查看原文（26行）</summary>

```text
  private async preflightAdoption(runId: string): Promise<{ ok: boolean; eligible: boolean; reasons: string[]; overlapping?: string[]; targetChanged?: boolean; rehearsal?: boolean }> {
    const r = await this.mustLoad(runId)
    const c = r.candidates.find((x) => x.label === r.choice?.pick)
    if (!c?.candidateCommit) return { ok: false, eligible: false, reasons: ['没有选中的候选'] }
    if (r.target !== undefined) return { ok: false, eligible: c.verdict?.eligible === true, reasons: ['这次比较从非 Git 目录开始，请用「保存到当前目录」把选中的版本存成新文件夹'] }
    if (c.result === 'answer') return { ok: false, eligible: false, reasons: ['这一版只有回答，没有可以写入的文件；回答已写入主对话'] }
    const nameStatus = await nameStatusOf(r.baseline.repoRoot, r.baseline.snapshotCommit, c.candidateCommit)
    const p = await preflight({ baseline: r.baseline, candidateCommit: c.candidateCommit, nameStatus, scratchDir: this.store.artifacts(runId) })
    const verdict = c.verdict ?? { eligible: false, reasons: ['没有验收结论'], warnings: [] }
    return p.ok
      ? { ok: verdict.eligible, eligible: verdict.eligible, reasons: verdict.reasons, targetChanged: p.targetChanged, rehearsal: p.expectedTree !== c.candidateTree }
      : { ok: false, eligible: verdict.eligible, reasons: verdict.reasons, overlapping: p.overlapping }
  }

  /**
   * Land the chosen candidate.
   *
   * `worktree` (eligible candidates only): compute the tree the checkout will
   * have afterwards; when it differs from the checked candidate (the user
   * changed other files since), build and check it in a scratch copy first.
   * Only then persist a journal, write, and verify the checkout equals that
   * tree. HEAD, the index and commits are never touched.
   *
   * `branch`: create a branch with the candidate, switching nothing. Allowed
   * for any finished candidate, so an unverified one can still be inspected.
   */
```

</details>

**依据 3 · 源码核查**：[src/core/orchestrator.ts:1175-1207](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/4f89a2a712a04ff1cfbcc9601a4320af9fe1b537/src/core/orchestrator.ts#L1175-L1207)

分支不切换当前 checkout，直接写入先检查资格和目标。

<details>
<summary>查看原文（33行）</summary>

```text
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
      this.adoptionControllers.set(runId, { controller, record: r })
      const signal = AbortSignal.any([this.lifetime.signal, controller.signal])
      r.adoption = { label: pick, mode, state: 'rehearsing', startedAt: Date.now() }
      r.state = 'adopting'
      await this.save(r)
      const blocked = async (message: string, attention?: string[]): Promise<RunRecord> => {
        r.adoption!.state = 'blocked'
        r.adoption!.endedAt = Date.now()
        r.adoption!.message = `${message}尚未写入任何文件。`
        if (r.adoption!.writtenPaths !== undefined) r.adoption!.writtenPaths = []
        if (attention) r.adoption!.attention = attention
        r.state = 'revealed'
        await this.save(r)
        return r
      }

      let pf: Awaited<ReturnType<typeof preflight>>
      try { pf = await preflight({ baseline: r.baseline, candidateCommit: c.candidateCommit, nameStatus, scratchDir: scratch }) }
      catch (error) { return blocked(`无法完成采用检查：${(error as Error).message}。`) }
```

</details>

**依据 4 · 源码核查**：[src/core/orchestrator.ts:1263-1296](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/4f89a2a712a04ff1cfbcc9601a4320af9fe1b537/src/core/orchestrator.ts#L1263-L1296)

写入失败后按尝试路径恢复，冲突转待恢复状态。

<details>
<summary>查看原文（34行）</summary>

```text
      } catch (error) {
        if (error instanceof CandidateWriteError) {
          attempted = error.attemptedPaths
          if (attempted.length === 0) return blocked(`写入前检查已停止采用：${error.message}${error.changedLocations?.length ? `（${error.changedLocations.slice(0, 10).join('、')}）` : ''}。`, error.changedLocations ? [...error.changedLocations] : undefined)
          if (error.changedLocations) r.adoption.attention = [...error.changedLocations]
        }
        problem = `写入失败：${(error as Error).message}`
      }
      // Once the successful write is durable, cleanup cannot turn it into a
      // failed adoption or roll back the user's selected result.
      if (completed) {
        try { await this.releaseResources(r) } catch (error) {
          r.leftovers = [...(r.leftovers ?? []), `资源回收未完成：${(error as Error).message}`]
        }
        await this.save(r)
        return r
      }
      // Drop the pending intent when its precondition failed before the write began.
      r.adoption.writtenPaths = attempted
      await this.save(r)
      const undo = await undoAdoption(repo, scratch, { preAdoptCommit: preAdopt, candidateCommit: c.candidateCommit, touched: attempted, ...(r.adoption.fileTransfer ? { transfer: r.adoption.fileTransfer } : {}) })
      r.adoption.endedAt = Date.now()
      if (undo.conflicts.length === 0) {
        r.adoption.state = 'rolled-back'
        r.adoption.message = `${problem}。已把本次尝试写入的 ${attempted.length} 个文件恢复到采用前。`
        r.state = 'revealed'
      } else {
        r.adoption.state = 'needs-recovery'
        r.adoption.attention = undo.conflicts
        r.adoption.message = `${problem}。这些文件无法自动恢复，请检查：${undo.conflicts.slice(0, 10).join('、')}`
        r.state = 'recovery'
      }
      await this.save(r)
      return r
```

</details>

**依据 5 · 源码核查**：[src/core/orchestrator.ts:1383-1419](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/4f89a2a712a04ff1cfbcc9601a4320af9fe1b537/src/core/orchestrator.ts#L1383-L1419)

文件夹与工作区撤销都保护之后的编辑，并记录恢复结果。

<details>
<summary>查看原文（37行）</summary>

```text
      if (r.state === 'adopted' && a?.mode === 'folder' && a.exportPath && a.exportDigests) {
        const retained = exportUndoDirectory(a.exportPath)
        // Persist the location before moving any saved file, including an
        // interrupted undo. Originals are never part of preview cleanup.
        ;(a.retainedExports ??= []).push(retained)
        await this.save(r)
        const undo = await removeExport(a.exportPath, a.exportDigests, retained)
        if (undo.changed.length > 0) throw new AdoptError('overlap', `保存之后你改过这些文件，为避免丢失，没有撤销：${undo.changed.slice(0, 10).join('、')}`)
        a.state = 'reverted'
        a.message = undo.folderRemoved ? `已撤销：删除了保存的 ${undo.removed.length} 个文件和文件夹` : `已撤销：删除了保存的 ${undo.removed.length} 个文件；文件夹里还有其它内容，予以保留`
        r.state = 'revealed'
        await this.save(r)
        return r
      }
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
        ...(protectedApply ? { transfer: a.fileTransfer! } : { legacyRestore: a.fileTransfer! }),
      })
      a.state = undo.conflicts.length === 0 ? 'reverted' : 'needs-recovery'
      a.message = undo.conflicts.length === 0 ? `已撤销：${undo.restored.length} 个文件恢复到采用前的内容` : `部分文件无法恢复：${undo.conflicts.slice(0, 10).join('、')}`
      if (undo.conflicts.length > 0) a.attention = undo.conflicts
      r.state = undo.conflicts.length === 0 ? 'revealed' : 'recovery'
      await this.save(r)
      return r
```

</details>

**依据 6 · 源码核查**：[src/core/orchestrator.ts:1051-1076](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/4f89a2a712a04ff1cfbcc9601a4320af9fe1b537/src/core/orchestrator.ts#L1051-L1076)

检查已保存候选和预览条件，由已持有运行状态重开预览。

<details>
<summary>查看原文（26行）</summary>

```text
  private async reopenRunPreview(runId: string, label: CandidateLabel): Promise<RunRecord> {
    const r = await this.mustLoad(runId)
    return this.serial(runId, async () => {
      const lr: LiveRun = this.live.get(runId) ?? { record: r, hostContext: undefined, controller: new AbortController(), perCandidate: new Map(), previews: new Map(), done: Promise.resolve() }
      this.live.set(runId, lr)
      const c = lr.record.candidates.find((x) => x.label === label)
      if (c === undefined || c.stage !== 'ready') throw new Error('只有已完成验收的候选可以重新打开预览')
      await this.forgetExitedPreviews(lr)
      if (lr.previews.has(label) && c.preview !== undefined) return lr.record
      if (c.dir === undefined || !existsSync(c.dir)) throw new Error('这个候选的副本已经清理，只能查看截图')
      if (!c.ownerToken) throw new Error('候选缺少副本归属凭据，拒绝重新打开预览')
      await ownedWorktreeAdmin(r.baseline.repoRoot, c.dir, { runId: r.runId, label: c.label, token: c.ownerToken })
      if (c.result !== undefined) throw new Error('这个结果没有可打开的页面')
      const projectDir = projectDirectory(c.dir, r.baseline.projectPath)
      const project = await profileProject(projectDir)
      const timeoutMs = this.opts.previewTimeoutMs ?? 60_000
      const prepare: PrepareProjectProcess = request => prepareProjectProcess({ ...request, windowsProcessCompat: lr.record.acceptance.runtime.windowsProcessCompat ?? 'auto' }, this.opts.prepareProjectProcess)
      let handle: Preview
      let kind: PreviewInfo['kind']
      if (project.profile === 'vite') {
        kind = c.checks?.find((k) => k.name === 'build')?.outcome === 'passed' && existsSync(path.join(projectDir, 'dist')) ? 'build' : 'dev'
        handle = await startVitePreview(projectDir, { kind, timeoutMs, signal: this.lifetime.signal, prepareProjectProcess: prepare })
      } else if (project.profile === 'node-web' && existsSync(path.join(projectDir, 'node_modules'))) {
        kind = 'script'
        handle = await startScriptPreview(projectDir, scriptArgv(project.info, project.script!), { timeoutMs, signal: this.lifetime.signal, prepareProjectProcess: prepare })
      } else {
```

</details>

**依据 7 · 源码核查**：[src/core/orchestrator.ts:1529-1554](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/4f89a2a712a04ff1cfbcc9601a4320af9fe1b537/src/core/orchestrator.ts#L1529-L1554)

项目丢失时先核对归属和关闭预览，再处理副本。

<details>
<summary>查看原文（26行）</summary>

```text
  private async releaseOrphanedCopies(r: RunRecord): Promise<void> {
    const lr = this.live.get(r.runId)
    const leftovers: string[] = []
    const copiesRoot = this.store.copies(r.runId)
    const targets = [...r.candidates.map(c => ({ label: c.label as string, dir: c.dir, candidate: c })), ...(r.adoption?.rehearsal?.dir ? [{ label: 'R', dir: r.adoption.rehearsal.dir, candidate: undefined }] : [])]
    for (const target of targets) {
      const c = target.candidate
      if (c !== undefined) {
        try {
          if (lr?.previews.has(c.label)) await this.stopPreview(lr, c.label)
          else if (c.preview !== undefined) await stopOwnedPreview(c.preview)
          delete c.preview
        } catch (error) {
          leftovers.push(`候选 ${c.label} 预览未停止：${(error as Error).message}${target.dir ? `；保留副本：${target.dir}` : ''}`)
          continue
        }
      }
      if (target.dir === undefined || !existsSync(target.dir)) continue
      try {
        await attestOrphanedCopy(r.baseline.repoRoot, copiesRoot, target.label, target.dir)
        await rm(target.dir, { recursive: true, force: true, maxRetries: 5, retryDelay: 200 })
        if (existsSync(target.dir)) leftovers.push(`${target.dir}（删除未完成）`)
      } catch (error) { leftovers.push(`${target.dir}（${(error as Error).message}）`) }
    }
    await rmdir(copiesRoot).catch(() => {})
    if (leftovers.length) r.leftovers = leftovers
```

</details>

#### 缺口

- 没有不同宿主的进程退出、写入中断与现场恢复记录。
  **影响**：只可据源码理解文件保护，不能评估实际恢复可靠度。
  **进一步探讨**：在可丢弃项目核对目标树、撤销记录、剩余独立副本和宿主进程状态。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么任务适合先试用，预热和恢复如何影响每份合格交付的投入？

**研究主题**：效果与总成本、采用判断、依赖、兼容与流程

#### 完整回答

适合已有兼容 DSH、能用两套小型页面方案进行验证且可隔离项目副作用的用户。第一次需要核对物理环境、包和宿主版本并确定检查；之后每次消耗全部候选的模型用量、副本空间、依赖和预览，以及操作者逐版体验、验收与采用的时间。重复比较时若页面与依赖相近，可以摊销共同验收配置，实际节省依任务而定。应把失败和取消的候选也计入每份通过验收并采用的交付成本。

对于合格 npm 项目，预热会复制锁定清单和符合条件的项目内打包依赖，候选匹配摘要且预热成功才复制独立依赖目录；修改包或拷贝失败回到正常安装。这会把一部分安装延迟和资源转移到公共预热，不能消除模型费用，也不涵盖任意项目工具链。作者报告的安装和提早失败示例仅是其案例。先在无敏感状态的独立目录试做两版，出现验收不稳、资源释放不明或计划只需唯一修复时，退出并改为单版或手工对照。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:52-59](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/4f89a2a712a04ff1cfbcc9601a4320af9fe1b537/package.json#L52-L59)

Node 与 DSH 版本范围，以及安装包构建路径。

```text
  "engines": {
    "node": "^22.22.2 || ^24.15.0 || >=26.0.0",
    "dsh": ">=0.2.1-rc.3 <0.3.0-0"
  },
  "scripts": {
    "build": "node -e \"require('node:fs').rmSync('lib',{recursive:true,force:true})\" && tsc -p tsconfig.json && tsc -p tsconfig.client.json && node scripts/wrap-client.mjs",
    "typecheck": "tsc -p tsconfig.json --noEmit && tsc -p tsconfig.client.json --noEmit",
    "check:docs": "node scripts/check-docs.mjs",
```

**依据 2 · 源码核查**：[src/core/deps-warm.ts:68-100](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/4f89a2a712a04ff1cfbcc9601a4320af9fe1b537/src/core/deps-warm.ts#L68-L100)

预热限定适用项目、从锁文件识别内部包并纳入拷贝。

<details>
<summary>查看原文（33行）</summary>

```text
export async function warmable(projectDir: string): Promise<{ ok: true; tarballs: string[] } | { ok: false; reason: string }> {
  let pkg: { scripts?: Record<string, unknown>; packageManager?: unknown }
  let lock: { packages?: Record<string, { link?: boolean; resolved?: string }> }
  try {
    pkg = JSON.parse(await readFile(path.join(projectDir, 'package.json'), 'utf8'))
    lock = JSON.parse(await readFile(path.join(projectDir, 'package-lock.json'), 'utf8'))
  } catch { return { ok: false, reason: 'no npm lockfile' } }
  if (typeof pkg.packageManager === 'string' && !pkg.packageManager.startsWith('npm@')) return { ok: false, reason: 'another package manager' }
  if (existsSync(path.join(projectDir, 'pnpm-lock.yaml')) || existsSync(path.join(projectDir, 'yarn.lock'))) return { ok: false, reason: 'several lockfiles' }
  if (ROOT_SCRIPTS.some(name => typeof pkg.scripts?.[name] === 'string')) return { ok: false, reason: 'root install scripts' }
  const tarballs = new Set<string>()
  for (const entry of Object.values(lock.packages ?? {})) {
    if (entry?.link === true) return { ok: false, reason: 'local packages' }
    if (typeof entry?.resolved !== 'string' || !entry.resolved.startsWith('file:')) continue
    const tarball = await localTarball(projectDir, entry.resolved)
    if (tarball === undefined) return { ok: false, reason: 'local packages' }
    tarballs.add(tarball)
  }
  return { ok: true, tarballs: [...tarballs].sort() }
}

/** Copy the manifest files, and the packed package files the lockfile names, into the warm directory. */
export async function stageManifests(projectDir: string, warmDir: string, tarballs: readonly string[] = []): Promise<WarmPlan> {
  await mkdir(warmDir, { recursive: true })
  for (const file of [...NPM_MANIFESTS, ...tarballs]) {
    const from = path.join(projectDir, file)
    if (!existsSync(from)) continue
    const to = path.join(warmDir, file)
    await mkdir(path.dirname(to), { recursive: true })
    await copyFile(from, to)
  }
  return { manifests: await manifestDigests(warmDir, tarballs) }
}
```

</details>

**依据 3 · 源码核查**：[src/core/orchestrator.ts:398-428](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/4f89a2a712a04ff1cfbcc9601a4320af9fe1b537/src/core/orchestrator.ts#L398-L428)

预热失败或摘要不符转普通安装，成功时按候选复制依赖。

<details>
<summary>查看原文（31行）</summary>

```text
    const able = await warmable(projectDir)
    if (!able.ok) return
    const dir = this.store.warmDeps(record.runId)
    await removeTree(dir)
    const plan = await stageManifests(projectDir, dir, able.tarballs)
    const stopper = new AbortController()
    const signal = AbortSignal.any([lr.controller.signal, stopper.signal, this.lifetime.signal])
    const prepare: PrepareProjectProcess = request => prepareProjectProcess({ ...request, windowsProcessCompat: record.acceptance.runtime.windowsProcessCompat ?? 'auto' }, this.opts.prepareProjectProcess)
    const ready = runProjectProcess(installArgv(project).argv, { cwd: dir, timeoutMs: 600_000, signal, env: { CI: '1' } }, prepare)
      .then(r => r.code === 0 && !r.aborted && !r.timedOut && existsSync(path.join(dir, 'node_modules')), () => false)
    lr.warm = { dir, manifests: plan.manifests, tarballs: able.tarballs, ready, stop: () => stopper.abort() }
  }

  /**
   * Copy the warm install into a version's copy when its manifest files are
   * the baseline's. Returns how long that took, or undefined to install normally.
   */
  private async useWarmInstall(warm: WarmInstall | undefined, projectDir: string): Promise<number | undefined> {
    if (!warm) return undefined
    const t0 = Date.now()
    if (!sameManifests(warm.manifests, await manifestDigests(projectDir, warm.tarballs))) return undefined
    if (!(await warm.ready)) return undefined
    const target = path.join(projectDir, 'node_modules')
    try {
      // Whatever the version left in its own node_modules is replaced, as a fresh install would.
      await removeTree(target)
      await copyTree(path.join(warm.dir, 'node_modules'), target)
      return Date.now() - t0
    } catch {
      await removeTree(target).catch(() => {})
      return undefined
```

</details>

**依据 4 · 作者声明**：[CHANGELOG.md:9-14](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/4f89a2a712a04ff1cfbcc9601a4320af9fe1b537/CHANGELOG.md#L9-L14)

作者给出受控安装和页面失败时间，不提供本次研究的复现数据。

```text
- A comparison that cannot start now says why beside the A|B settings. In a new conversation the draft used to stay in place without any message, for example while another comparison was still running or before both models of a cross-model comparison were chosen.
- Answers are kept whole up to 60,000 characters instead of being cut at 8,000 without notice; a longer answer ends on a complete character with […].
- Dependencies install ahead of time when the lockfile names a packed package file inside the project, as the built-in example does. The file is copied with the manifests and fingerprinted; a version that changes it installs on its own. In the controlled setup, three Vite versions installed in 1.5–3 seconds instead of 12–14.
- Page acceptance ends after a failed step once the page has thrown an uncaught error, instead of waiting out every remaining step. A broken example page reports in about 30 seconds instead of about 90.
- Replies and plain pages no longer show "Installing dependencies". Checking the sealed copy is part of sealing; the installation stage appears only when something is installed.
- When the model service keeps failing after DSH's own retries, the version reports a failed model request, and the service's response is shown after the reveal, instead of a sealing failure. Each automatic retry appears as a step with its failure class and attempt number, without the service's words, which can name a model in a blind cross-model comparison.
```

#### 缺口

- 全部候选的实际 token、缓存命中率、时间及人工复核时长未知。
  **影响**：无法计算可比的单位交付成本。
  **进一步探讨**：在同一任务和模型条件下按冷／暖缓存分别记录每版与退路的全成本。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 共同验收与状态留痕能否减少 DSH 用户的误采用？

**研究主题**：新假设与验证

#### 完整回答

一个待验证的方向是将共同验收结果、候选归属及最终采用状态绑定给审阅者，看它能否降低选中不合格结果的概率。依据是插件已有候选判决和会话状态记录，且采用目标可作为终点核对。候选生成越多则越可能占用审查时间，检查覆盖不足时，记录越齐全也可能让人更相信过窄的通过条件。

可在固定任务、同模型和同预算下比较插件两版流程与手工两版流程。两组共享预设检查和独立审查者，以最终选中交付是否复核通过、用户是否发现归属不明、总复核时间及失败后的资源回收作为判据。如果误选没有下降，或发现率相当但审查与恢复时间显著上升，就无法支持该假设。当前源码只说明记录可取得，并未测量质量差异。

#### 证据与依据

**依据 1 · 源码核查**：[src/core/run-view.ts:23-34](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/4f89a2a712a04ff1cfbcc9601a4320af9fe1b537/src/core/run-view.ts#L23-L34)

自动评分只表示共同检查偏好的候选，未决平分可保留。

<details>
<summary>查看原文（12行）</summary>

```text
/** Which candidate the checks favour: eligibility first, then passes minus failures; a shared best score is a tie. */
export function favoured(cands: readonly Candidate[]): RunRecord['checksFavoured'] {
  const scored = cands.flatMap(c => c.stage === 'ready' ? [{ label: c.label, score: (c.verdict?.eligible ? 1000 : 0) + (checksScore(c.checks) ?? 0) }] : [])
  if (scored.length === 0) return 'none'
  const best = Math.max(...scored.map(item => item.score))
  const top = scored.filter(item => item.score === best)
  return top.length === 1 ? top[0]!.label : 'tie'
}

/** Whether identities are visible: after the pick, or from the start of an open comparison. */
export function identitiesShown(r: Pick<RunRecord, 'state' | 'revealedAt' | 'blind'>): boolean {
  return r.blind === false || REVEALED_STATES.has(r.state) || r.revealedAt !== undefined
```

</details>

**依据 2 · 源码核查**：[src/core/run-view.ts:48-89](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/4f89a2a712a04ff1cfbcc9601a4320af9fe1b537/src/core/run-view.ts#L48-L89)

可据候选记录和检查解释采用资格，便于设计事后复核指标。

<details>
<summary>查看原文（42行）</summary>

```text
/** Decide adoption eligibility from recorded facts only; siblings tell whether another version wrote into this copy. */
export function verdictOf(c: Candidate, acceptance: Acceptance, siblings: readonly Candidate[] = []): Verdict {
  const reasons: string[] = []
  const warnings: string[] = []
  if (c.outsideWrites?.length) {
    reasons.push(WROTE_OUTSIDE)
    warnings.push(`副本之外的写入：${c.outsideWrites.slice(0, 5).join('、')}${c.outsideWrites.length > 5 ? ` 等 ${c.outsideWrites.length} 个` : ''}`)
  }
  const into = c.dir === undefined ? [] : siblings.filter(other => other !== c).flatMap(other => (other.outsideWrites ?? []).filter(target => insideCopy(c.dir!, target)))
  if (into.length) {
    reasons.push(WRITTEN_INTO)
    warnings.push(`被另一版写入的文件：${into.slice(0, 5).map(target => path.relative(c.dir!, target).replace(/\\/g, '/')).join('、')}`)
  }
  if (c.install?.runtime && (c.install.runtime.hostNode !== acceptance.runtime.node || c.install.runtime.platform !== acceptance.runtime.platform)) warnings.push('验收宿主环境与基线记录不同；请在检查依据中核对版本，不能据此视为完全相同的运行条件')
  // No installation and no project command means no project process to constrain.
  const ranProjectProcesses = c.execution !== undefined || c.install !== undefined || (c.checks ?? []).some(k => k.name !== 'browser')
  if (c.execution?.enforcement === 'partial') warnings.push('宿主报告部分文件写入约束，不能视为完整安全沙箱；文件读取和网络也不在此边界内')
  else if (ranProjectProcesses && c.execution?.enforcement !== 'full') warnings.push('没有完整的项目进程约束记录，不能据此认定执行已隔离')
  const NAMES: Record<string, string> = { typecheck: '类型检查', lint: 'Lint', test: '测试', build: '构建', browser: '页面验收' }
  for (const k of c.checks ?? []) {
    if (k.outcome === 'failed' || k.outcome === 'timeout') reasons.push(`${NAMES[k.name] ?? k.name}${k.outcome === 'timeout' ? '超时' : '未通过'}`)
  }
  const browser = c.checks?.find((k) => k.name === 'browser')
  const scripted = acceptance.checks.browser?.steps?.length || acceptance.checks.browser?.expectSelector || acceptance.checks.browser?.expectText
  // An answer changed nothing, so there is no page of its own to accept. Files
  // with nothing to serve have no page to load either; only a scripted page acceptance expects one of them.
  const pageExpected = c.result === undefined || (c.result === 'files' && !!scripted)
  if (acceptance.checks.browser !== undefined && pageExpected && (browser === undefined || browser.outcome === 'skipped')) {
    if (scripted) reasons.push('页面验收没有运行')
    else warnings.push(`页面加载检查没有运行${browser?.reason ? `（${browser.reason}）` : ''}`)
  }
  // Without a shared build there is no failed build behind a dev server.
  if (c.preview?.kind === 'dev' && acceptance.checks.commands.some(k => k.name === 'build')) reasons.push('构建未通过，只能以开发模式预览')
  if (c.previewNote) warnings.push(c.previewNote)
  if ((c.acceptanceTouched ?? []).length > 0) reasons.push(`改动了验收相关文件：${c.acceptanceTouched!.slice(0, 5).join('、')}`)
  if ((c.drift ?? []).length > 0) reasons.push(`验收过程中副本出现未封存的改动：${c.drift!.slice(0, 5).join('、')}。如为生成的构建产物，请先将输出目录加入 .gitignore，再开始新的比较；已跟踪的源码仍会检查。`)
  if (c.checkedTree === undefined || c.checkedTree !== c.candidateTree) reasons.push('验收的内容不是封存的版本')
  if (c.generation?.ended === 'budget') warnings.push('生成被时间预算截断，Agent 没有说完成；以上结论针对截断时已写的文件')
  if (c.generation?.ended === 'agent-stopped') warnings.push(`Agent 没有正常结束（${c.generation.stopReason ?? '未知'}）；以上结论针对它已写的文件`)
  if (c.dependencyChange) warnings.push('改动了依赖（已按锁文件安装）')
  if (c.install && !c.install.frozen) warnings.push('项目没有锁文件，依赖版本可能与你本地不同')
  return { eligible: c.stage !== 'failed' && reasons.length === 0, reasons, warnings }
```

</details>

**依据 3 · 源码核查**：[src/host/index.ts:482-490](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/4f89a2a712a04ff1cfbcc9601a4320af9fe1b537/src/host/index.ts#L482-L490)

对话可在后续提示组装中读取最近一次比较状态。

```text
  const store = new RunStore(config.home ?? defaultHome())
  ctx.effect(() => ctx.on('system-prompt/assemble', (_assembly: ComparisonAssembly, context: { agent?: AgentLike; scope?: unknown; signal?: AbortSignal }, next: () => Promise<ComparisonAssembly>) => withCurrentComparisonState(context, next, {
    latest: async sessionId => (await store.list()).filter(record => record.sessionId === sessionId).sort((a, b) => b.updatedAt - a.updatedAt || b.rev - a.rev)[0],
    warn: message => ctx.logger.warn(message),
  })), 'agent-compare: current state in scoped prompt assembly')
  const preferences = new PreferencesStore(store, defaultPreferences(config.generationMinutes ?? 30))
  // Each milestone of a run becomes one model-facing note in its conversation,
  // so the conversation remembers what was compared, chosen and adopted. The
  // note enters the conversation's own next step (see StepMemory).
```

#### 缺口

- 没有固定任务的等预算对照和独立标注。
  **影响**：不能把假设写成已发生的质量收益。
  **进一步探讨**：按相同输入、模型和比较版本先对照手工方式，盲评最终产物。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
