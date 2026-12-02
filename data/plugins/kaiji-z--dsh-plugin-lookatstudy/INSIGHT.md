# Lookatstudy

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[e9044f2](https://github.com/Kaiji-Z/dsh-plugin-lookatstudy/tree/e9044f2ae44abd0210ef0e6895d0004bf114c6c6)

<!-- BEGIN META -->
[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Kaiji-Z/dsh-plugin-lookatstudy) [![npm 30d 5,074](https://img.shields.io/static/v1?label=npm+30d&message=5%2C074&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-lookatstudy) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-lookatstudy)
<!-- END META -->

> **功能**：在 DSH 中按课程组织学习对话、记录进度并安排到期复习。

> **亮点**：[Q01](#research-q01) 复用课程状态和到期复习清单。

> **主要限制**：[Q02](#research-q02) 个人资料、文件及课业进度如何处置？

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
  - [Q01 · 学习者能怎样从普通会话进入持续复习？](#detail-section-11)
  - [Q02 · 学习状态、提案和 Web 管理受到哪些约束？](#detail-section-12)
  - [Q03 · 谁适合试用，怎样评估实际收益？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 学习者在多次会话持续复习一门课程。

普通 DSH 聊天和手工笔记。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 课程 | 记录并继续学习 | 需确认模型及资料治理 |
| 复习 | 显示到期项 | 实际学习效果待验证 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 宿主与可用模型 | 是 | 工具及会话 | 回原笔记 |
| Web 客户端 | 面板需要 | 显示课程和进度 | 使用有限入口 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 试用 | 以公开资料建测试课程 | 课业与会话相符 |
| 退出 | 停用并核课程数据 | 恢复原笔记 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 学习 | 模型资源及本地文件 | 课程核查与复习 | 用时无实测 |
| 退出 | 持久状态 | 核导入和保留 | 跨环境未验 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 复习 | 存在到期记录 | 长期学习收益 |
| 会话 | 显式激活和状态 | 退出效果 |

> **思考**：[Q02](#research-q02) 个人资料、文件及课业进度如何处置？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 复用课程状态和到期复习清单。

激活、模型快照和持久状态分开核查。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 个人资料、文件及课业进度如何处置？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 一门公开课程对照。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，真实学习效果与退出未验。

- 已检查：作者 README、包清单、源码路径 package.json、src/client/index.ts、src/commands.ts、src/dashboard.ts、src/index.ts、src/state.ts、src/surface.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件及其明确宿主场景。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[Kaiji-Z/dsh-plugin-lookatstudy](https://github.com/Kaiji-Z/dsh-plugin-lookatstudy)
- **版本号**：0.32.0（[固定提交 e9044f2](https://github.com/Kaiji-Z/dsh-plugin-lookatstudy/tree/e9044f2ae44abd0210ef0e6895d0004bf114c6c6)）
- **版本日期**：2026-11-26（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 持久状态可减少重新讲述学习任务。

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 7 | 877 | — | — | 20439 |
| .mjs | source | 53 | 6941 | 5448 | 1028 | — |
| .ts | source | 35 | 14999 | 11247 | 3107 | — |
| .tsx | source | 16 | 7100 | 5490 | 1401 | — |
| .ts | test | 57 | 11316 | 9227 | 1287 | — |
| .md | example | 2 | 228 | — | — | 611 |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/Kaiji-Z/dsh-plugin-lookatstudy/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/Kaiji-Z/dsh-plugin-lookatstudy/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/Kaiji-Z/dsh-plugin-lookatstudy/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：首次研究固定 e9044f2ae44abd0210ef0e6895d0004bf114c6c6 的课程任务、个人状态和采用边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 学习者能怎样从普通会话进入持续复习？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

学习者显式启动后，插件持久化激活并把首条学习消息交当前会话，挂 Web 学习入口。已导入课程可用到期复习集合推进；工具和会话来源分开。相较散开问答，固定状态可跨对话保存课程进度，但不说明教学效果。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:33-49](https://github.com/Kaiji-Z/dsh-plugin-lookatstudy/blob/e9044f2ae44abd0210ef0e6895d0004bf114c6c6/src/index.ts#L33-L49)

持久激活状态与可卸工具面

<details>
<summary>查看原文（17行）</summary>

```text
export function apply(ctx: Context, config: Config): void {
  const statePath = resolveStatePath(config.statePath)
  const fresh = !existsSync(statePath)
  const state = loadState(statePath)
  // Config seeds the initial soul; afterwards the persisted choice (switchable
  // via study_set_mode) wins.
  if (fresh) state.mode = config.mode
  // Boot-time operator override (headless compositions have no dashboard
  // route to click); 'auto' — the default — leaves the persisted choice.
  if (config.active !== 'auto') state.active = config.active === 'on'
  const store = {
    get: () => state,
    save: () => saveState(statePath, state),
  }
  const surface = createStudySurface(ctx.tools, store)
  surface.sync()
  ctx.effect(() => () => surface.dispose(), 'lookatstudy.studySurface()')
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:81-103](https://github.com/Kaiji-Z/dsh-plugin-lookatstudy/blob/e9044f2ae44abd0210ef0e6895d0004bf114c6c6/src/client/index.ts#L81-L103)

浏览器设置与工具卡挂载

<details>
<summary>查看原文（23行）</summary>

```text
    shell.dispose()
  }, 'lookatstudy.studyPanel()')

  ctx.slots.inject('settings.section', () => ctx.slots.register(
    { name: 'settings.section', id: 'lookatstudy', order: 30, label: () => tr('settings.nav'), locale: 'lookatstudy' },
    StudySettingsSection,
  ))
  ctx.slots.inject('conversation.composer.dock', () => ctx.slots.register(
    { name: 'conversation.composer.dock', id: 'lookatstudy-status', order: 10, locale: 'lookatstudy' },
    StudyDockPill,
  ))
  // Learning-aware cards for the conversation tab's tool rows (keyed by wire
  // tool name; unregistered study tools keep the generic row).
  const toolviews: ReadonlyArray<[string, (props: ToolViewProps) => ReactNode]> = [
    ['study_record_answer', StudyAnswerView],
    ['study_lesson', StudyLessonView],
    ['study_due_reviews', StudyDueView],
    ['study_exam_result', StudyExamView],
  ]
  for (const [tool, component] of toolviews) {
    ctx.slots.inject('tool.call.toolview', () => ctx.slots.register(
      { name: 'tool.call.toolview', key: tool, locale: 'lookatstudy' },
      component,
```

</details>

**依据 3 · 源码核查**：[src/commands.ts:64-75](https://github.com/Kaiji-Z/dsh-plugin-lookatstudy/blob/e9044f2ae44abd0210ef0e6895d0004bf114c6c6/src/commands.ts#L64-L75)

显式激活及会话后续消息

<details>
<summary>查看原文（12行）</summary>

```text
  const state = deps.store.get()
  if (!state.active) {
    state.active = true
    deps.store.save()
    // Same ordering guarantee as the dashboard's POST /api/active: the tools
    // exist before the queued prompt reaches the model.
    deps.onActiveChange(true)
  }
  const text = invocation.rawInput.trim() === '' ? studyKickoffPrompt() : invocation.rawInput.trim()
  invocation.agent.followup(userMessage(text))
  return { kind: 'success', text: '学习模式已就位 — 回复马上开始;点上方「学习」页签进入学习界面 / Study mode is on — open the Study tab above for the study UI.' }
}
```

</details>

**依据 4 · 源码核查**：[src/state.ts:2191-2207](https://github.com/Kaiji-Z/dsh-plugin-lookatstudy/blob/e9044f2ae44abd0210ef0e6895d0004bf114c6c6/src/state.ts#L2191-L2207)

按日期与课程选到期待复习

<details>
<summary>查看原文（17行）</summary>

```text
export function dueReviews(state: LearningState, courseId: string | undefined, now: Date): DueReview[] {
  const courses = courseId ? [findCourse(state, courseId)] : state.courses
  const due: DueReview[] = []
  for (const course of courses) {
    for (const lesson of course.sections.flatMap(s => s.lessons)) {
      if (lesson.status !== 'mastered' || lesson.dueAt === null) continue
      if (Date.parse(lesson.dueAt) > now.getTime()) continue
      due.push({
        lessonId: lesson.id,
        courseId: course.id,
        courseTitle: course.title,
        lessonTitle: lesson.title,
        dueAt: lesson.dueAt,
        overdueDays: Math.floor((now.getTime() - Date.parse(lesson.dueAt)) / DAY_MS),
      })
    }
  }
```

</details>

#### 缺口

- 没有学习成绩或长期使用数据
  **影响**：无法推断记忆保留显著提高
  **进一步探讨**：对同一段公开课程比较下次复习是否顺利

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 学习状态、提案和 Web 管理受到哪些约束？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

固定状态持久化课程与学习相关设置；提示层会将一部分学习状态及待确认提案给当前模型。掌握度提案从待决状态按所选答复推进。面板验证本机 Host 及写请求保护信号，但实际身份与隔离仍需核宿主。停用释放工具面，持久课程或导入副本须另处置。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:33-49](https://github.com/Kaiji-Z/dsh-plugin-lookatstudy/blob/e9044f2ae44abd0210ef0e6895d0004bf114c6c6/src/index.ts#L33-L49)

持久激活状态与可卸工具面

<details>
<summary>查看原文（17行）</summary>

```text
export function apply(ctx: Context, config: Config): void {
  const statePath = resolveStatePath(config.statePath)
  const fresh = !existsSync(statePath)
  const state = loadState(statePath)
  // Config seeds the initial soul; afterwards the persisted choice (switchable
  // via study_set_mode) wins.
  if (fresh) state.mode = config.mode
  // Boot-time operator override (headless compositions have no dashboard
  // route to click); 'auto' — the default — leaves the persisted choice.
  if (config.active !== 'auto') state.active = config.active === 'on'
  const store = {
    get: () => state,
    save: () => saveState(statePath, state),
  }
  const surface = createStudySurface(ctx.tools, store)
  surface.sync()
  ctx.effect(() => () => surface.dispose(), 'lookatstudy.studySurface()')
```

</details>

**依据 2 · 源码核查**：[src/state.ts:590-616](https://github.com/Kaiji-Z/dsh-plugin-lookatstudy/blob/e9044f2ae44abd0210ef0e6895d0004bf114c6c6/src/state.ts#L590-L616)

持久状态写入

<details>
<summary>查看原文（27行）</summary>

```text
export function saveState(path: string, state: LearningState): void {
  mkdirSync(dirname(path), { recursive: true })
  const tmp = `${path}.${process.pid}-${randomBytes(4).toString('hex')}.tmp`
  writeFileSync(tmp, `${JSON.stringify(state, null, 2)}\n`, 'utf8')
  try {
    const fd = openSync(tmp, 'r+')
    try { fsyncSync(fd) } finally { closeSync(fd) }
  } catch { /* best-effort durability; the rename is atomic either way */ }
  if (existsSync(path)) {
    try { copyFileSync(path, `${path}.bak`) } catch { /* best-effort recovery generation */ }
  }
  for (let attempt = 0; ; attempt++) {
    try {
      renameSync(tmp, path)
      return
    } catch (error) {
      const code = (error as NodeJS.ErrnoException).code
      if ((code === 'EPERM' || code === 'EACCES' || code === 'EBUSY') && attempt < 5) {
        Atomics.wait(new Int32Array(new SharedArrayBuffer(4)), 0, 0, 20 * (attempt + 1))
        continue
      }
      throw error
    }
  }
}

/**
```

</details>

**依据 3 · 源码核查**：[src/state.ts:1842-1864](https://github.com/Kaiji-Z/dsh-plugin-lookatstudy/blob/e9044f2ae44abd0210ef0e6895d0004bf114c6c6/src/state.ts#L1842-L1864)

待决提案与接受分支

<details>
<summary>查看原文（23行）</summary>

```text
export function resolveProposal(state: LearningState, proposalId: string, accept: boolean, now: Date): MasteryProposal {
  const proposal = state.proposals.find(p => p.id === proposalId)
  if (!proposal) throw new Error(`lookatstudy-plugin: unknown proposal id ${JSON.stringify(proposalId)}`)
  if (proposal.status !== 'pending') {
    throw new Error(`lookatstudy-plugin: proposal ${JSON.stringify(proposalId)} is already ${proposal.status}`)
  }
  if (accept) {
    const ref = findLesson(state, proposal.lessonId)
    // Upstream v0.41 提议撤销: snapshot the rows this apply touches BEFORE
    // mutating — revoke (below) restores exactly these. Status and unlocks
    // stay out of the snapshot by design (a revert never re-locks).
    proposal.appliedSnapshot = {
      mastery: ref.lesson.mastery,
      conceptMastery: ref.lesson.conceptMastery === null ? null : { ...ref.lesson.conceptMastery },
      humanGraded: ref.lesson.humanGraded === true,
      completedAt: ref.lesson.completedAt,
      sm2: ref.lesson.sm2 === null ? null : { ...ref.lesson.sm2 },
      dueAt: ref.lesson.dueAt,
      xpTotalBefore: state.xp.total,
      // Today's apply awards no XP itself (graduation XP rides recordAnswer
      // only) — recorded anyway so a future XP-on-apply reverts correctly.
      xpAwarded: 0,
    }
```

</details>

**依据 4 · 源码核查**：[src/surface.ts:144-166](https://github.com/Kaiji-Z/dsh-plugin-lookatstudy/blob/e9044f2ae44abd0210ef0e6895d0004bf114c6c6/src/surface.ts#L144-L166)

学习状态和提案进入模型上下文

<details>
<summary>查看原文（23行）</summary>

```text
export function snapshotSectionText(state: LearningState): string {
  if (!state.active) return ''
  const snap = learnerSnapshot(state, new Date())
  if (snap.focus === null) {
    return snap.dueCount === 0 ? '' : `【学习者当前状态】\n今日待复习: ${snap.dueCount} 项(study_due_reviews)`
  }
  const lines: string[] = ['【学习者当前状态】']
  lines.push(`焦点: ${sanitizePromptText(snap.focus.courseTitle)} [courseId ${snap.focus.courseId}] / ${sanitizePromptText(snap.focus.lessonTitle)} [lessonId ${snap.focus.lessonId}](${snap.focus.status}${snap.focus.masteryPct === null ? '' : `, 掌握度 ${snap.focus.masteryPct}%`})`)
  if (snap.strategy !== null) lines.push(`教学策略: ${snap.strategy}`)
  if (snap.concepts !== null && snap.concepts.length > 0) {
    lines.push(`知识点(课级掌握度 = 最薄弱知识点): ${snap.concepts.map(c => `${sanitizePromptText(c.title)} ${c.masteryPct}%${c.weak ? ' ⚡薄弱' : ''}`).join(' · ')}`)
  }
  if (snap.friction.length > 0) {
    lines.push(`近期卡点(共 ${snap.friction.length} 条): ${snap.friction.map(f => `${f.category}${f.summary === null ? '' : `: ${sanitizePromptText(f.summary, 80)}`}`).join(' / ')}`)
  }
  const memory = [
    snap.memoryGlobal === null ? '' : `整体: ${sanitizePromptText(snap.memoryGlobal, 200)}`,
    snap.memoryLesson === null ? '' : `本课: ${sanitizePromptText(snap.memoryLesson, 200)}`,
    snap.memoryPattern === null ? '' : `模式: ${sanitizePromptText(snap.memoryPattern, 200)}`,
  ].filter(Boolean)
  if (memory.length > 0) lines.push(`记忆: ${memory.join(' | ')}`)
  if (snap.dueCount > 0) lines.push(`今日待复习: ${snap.dueCount} 项`)
  if (snap.pendingProposal !== null) lines.push(`待决提案 ${snap.pendingProposal.id}: ${sanitizePromptText(snap.pendingProposal.rationale, 160)}(等学习者表态)`)
```

</details>

**依据 5 · 源码核查**：[src/dashboard.ts:471-479](https://github.com/Kaiji-Z/dsh-plugin-lookatstudy/blob/e9044f2ae44abd0210ef0e6895d0004bf114c6c6/src/dashboard.ts#L471-L479)

对宿主本机地址与写请求做保护校验

```text
function requestPassesGate(req: RequestLike): boolean {
  if (!LOCAL_HOSTNAMES.has(hostNameOf(req))) return false
  if (req.method === 'POST') {
    if (headerValue(req, 'x-lks-request') !== '1') return false
    const origin = headerValue(req, 'origin').trim()
    if (origin !== '' && !originIsLocal(origin)) return false
  }
  return true
}
```

#### 缺口

- 无真实隔离、退出和模型留存数据
  **影响**：处理个人记录必须核准范围
  **进一步探讨**：用公开内容与测试学习资料核数据与退出

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 谁适合试用，怎样评估实际收益？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

想在 DSH 持续读一门公开课程的人可观察。相比用多段独立聊天记进度，插件记录持久课程状态并给到期复习入口。若课程关联不一致、进度错误或个人数据的处理范围未确认，停用并恢复手工笔记及原会话。

#### 证据与依据

**依据 1 · 源码核查**：[src/commands.ts:64-75](https://github.com/Kaiji-Z/dsh-plugin-lookatstudy/blob/e9044f2ae44abd0210ef0e6895d0004bf114c6c6/src/commands.ts#L64-L75)

显式激活及会话后续消息

<details>
<summary>查看原文（12行）</summary>

```text
  const state = deps.store.get()
  if (!state.active) {
    state.active = true
    deps.store.save()
    // Same ordering guarantee as the dashboard's POST /api/active: the tools
    // exist before the queued prompt reaches the model.
    deps.onActiveChange(true)
  }
  const text = invocation.rawInput.trim() === '' ? studyKickoffPrompt() : invocation.rawInput.trim()
  invocation.agent.followup(userMessage(text))
  return { kind: 'success', text: '学习模式已就位 — 回复马上开始;点上方「学习」页签进入学习界面 / Study mode is on — open the Study tab above for the study UI.' }
}
```

</details>

**依据 2 · 源码核查**：[src/state.ts:590-616](https://github.com/Kaiji-Z/dsh-plugin-lookatstudy/blob/e9044f2ae44abd0210ef0e6895d0004bf114c6c6/src/state.ts#L590-L616)

持久状态写入

<details>
<summary>查看原文（27行）</summary>

```text
export function saveState(path: string, state: LearningState): void {
  mkdirSync(dirname(path), { recursive: true })
  const tmp = `${path}.${process.pid}-${randomBytes(4).toString('hex')}.tmp`
  writeFileSync(tmp, `${JSON.stringify(state, null, 2)}\n`, 'utf8')
  try {
    const fd = openSync(tmp, 'r+')
    try { fsyncSync(fd) } finally { closeSync(fd) }
  } catch { /* best-effort durability; the rename is atomic either way */ }
  if (existsSync(path)) {
    try { copyFileSync(path, `${path}.bak`) } catch { /* best-effort recovery generation */ }
  }
  for (let attempt = 0; ; attempt++) {
    try {
      renameSync(tmp, path)
      return
    } catch (error) {
      const code = (error as NodeJS.ErrnoException).code
      if ((code === 'EPERM' || code === 'EACCES' || code === 'EBUSY') && attempt < 5) {
        Atomics.wait(new Int32Array(new SharedArrayBuffer(4)), 0, 0, 20 * (attempt + 1))
        continue
      }
      throw error
    }
  }
}

/**
```

</details>

**依据 3 · 源码核查**：[src/state.ts:2191-2207](https://github.com/Kaiji-Z/dsh-plugin-lookatstudy/blob/e9044f2ae44abd0210ef0e6895d0004bf114c6c6/src/state.ts#L2191-L2207)

按日期与课程选到期待复习

<details>
<summary>查看原文（17行）</summary>

```text
export function dueReviews(state: LearningState, courseId: string | undefined, now: Date): DueReview[] {
  const courses = courseId ? [findCourse(state, courseId)] : state.courses
  const due: DueReview[] = []
  for (const course of courses) {
    for (const lesson of course.sections.flatMap(s => s.lessons)) {
      if (lesson.status !== 'mastered' || lesson.dueAt === null) continue
      if (Date.parse(lesson.dueAt) > now.getTime()) continue
      due.push({
        lessonId: lesson.id,
        courseId: course.id,
        courseTitle: course.title,
        lessonTitle: lesson.title,
        dueAt: lesson.dueAt,
        overdueDays: Math.floor((now.getTime() - Date.parse(lesson.dueAt)) / DAY_MS),
      })
    }
  }
```

</details>

**依据 4 · 源码核查**：[src/surface.ts:144-166](https://github.com/Kaiji-Z/dsh-plugin-lookatstudy/blob/e9044f2ae44abd0210ef0e6895d0004bf114c6c6/src/surface.ts#L144-L166)

学习状态和提案进入模型上下文

<details>
<summary>查看原文（23行）</summary>

```text
export function snapshotSectionText(state: LearningState): string {
  if (!state.active) return ''
  const snap = learnerSnapshot(state, new Date())
  if (snap.focus === null) {
    return snap.dueCount === 0 ? '' : `【学习者当前状态】\n今日待复习: ${snap.dueCount} 项(study_due_reviews)`
  }
  const lines: string[] = ['【学习者当前状态】']
  lines.push(`焦点: ${sanitizePromptText(snap.focus.courseTitle)} [courseId ${snap.focus.courseId}] / ${sanitizePromptText(snap.focus.lessonTitle)} [lessonId ${snap.focus.lessonId}](${snap.focus.status}${snap.focus.masteryPct === null ? '' : `, 掌握度 ${snap.focus.masteryPct}%`})`)
  if (snap.strategy !== null) lines.push(`教学策略: ${snap.strategy}`)
  if (snap.concepts !== null && snap.concepts.length > 0) {
    lines.push(`知识点(课级掌握度 = 最薄弱知识点): ${snap.concepts.map(c => `${sanitizePromptText(c.title)} ${c.masteryPct}%${c.weak ? ' ⚡薄弱' : ''}`).join(' · ')}`)
  }
  if (snap.friction.length > 0) {
    lines.push(`近期卡点(共 ${snap.friction.length} 条): ${snap.friction.map(f => `${f.category}${f.summary === null ? '' : `: ${sanitizePromptText(f.summary, 80)}`}`).join(' / ')}`)
  }
  const memory = [
    snap.memoryGlobal === null ? '' : `整体: ${sanitizePromptText(snap.memoryGlobal, 200)}`,
    snap.memoryLesson === null ? '' : `本课: ${sanitizePromptText(snap.memoryLesson, 200)}`,
    snap.memoryPattern === null ? '' : `模式: ${sanitizePromptText(snap.memoryPattern, 200)}`,
  ].filter(Boolean)
  if (memory.length > 0) lines.push(`记忆: ${memory.join(' | ')}`)
  if (snap.dueCount > 0) lines.push(`今日待复习: ${snap.dueCount} 项`)
  if (snap.pendingProposal !== null) lines.push(`待决提案 ${snap.pendingProposal.id}: ${sanitizePromptText(snap.pendingProposal.rationale, 160)}(等学习者表态)`)
```

</details>

#### 缺口

- 无真实复习体验和迁移数据
  **影响**：无法估计长期维护开销
  **进一步探讨**：记录同一课程两次复习及退出

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
