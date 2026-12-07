# DSH Auto Memory

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[57ac233](https://github.com/AskTheWay/dsh-auto-memory/tree/57ac233d7532ce664bfdd7a3137518c0656c6ae0)

<!-- BEGIN META -->
[![GitHub ★ 146](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=146&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AskTheWay/dsh-auto-memory) [![npm 30d 26,472](https://img.shields.io/static/v1?label=npm+30d&message=26%2C472&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-auto-memory) [![最新发布 2026-12-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-auto-memory)
<!-- END META -->

> **功能**：为 DSH 保存并召回项目记忆，提供事件时间线、检索与自动固化。

> **亮点**：事件从一般项目约定中分出，可以保存发生日和用户证据供后续核查。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：相同引用、无日期与重复发生，及跨项目查询都会影响计数和归属。[Q01](#research-q01) [Q02](#research-q02)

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
  - [Q01 · 不同发生记录会怎样成为独立记忆？](#detail-section-11)
  - [Q02 · 检索可按哪些范围和日期？](#detail-section-12)
  - [Q03 · 何时会动用模型，面板与评测支持什么？](#detail-section-13)
  - [Q04 · 怎么验证时间收益与事件正确性？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：持续跟进项目发生项的人可以按事件和日期追溯上次会话描述。[Q01](#research-q01)

在项目日志按日期维护原文、事件和更正记录。[Q04](#research-q04)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 事件提取 | 记录独立发生项 | 依赖来源、日期和模型 |
| 范围检索 | 在当前和明确其它范围回读 | 权限及日期运算 |
| 时间线 | 按月核对记录 | 无日期单列 |

**流程与依赖**

| 条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| DSH 宿主 | 是 | 工具和会话 | 不装配 |
| 模型 | 自动固化需要 | 提取事例 | 手动补记 |

| 阶段 | 操作 | 判据 |
| --- | --- | --- |
| 记录 | 输入合成发生项 | 每条有发生日期或声明未知 |
| 检索 | 按期与项目查询 | 归属正确 |
| 回退 | 保留人工日志 | 重查旧事例 |

**效果与成本**

| 阶段 | 资源 | 人工 | 未知 |
| --- | --- | --- | --- |
| 首次 | 本地盘 | 设置项目 | 耗时未测 |
| 持续 | 模型用量 | 核查条目 | 词元未测 |
| 退出 | 人工日志 | 检查误写 | 恢复未测 |

| 效果 | 已有 | 待验 |
| --- | --- | --- |
| 事件分开 | 确定性标识 | 重复口语 |
| 日期 | 闭区间 | 无日期查找 |
| 归属 | 范围检查 | 真实跨项目 |

> **思考**：相同引用、无日期与重复发生，及跨项目查询都会影响计数和归属。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：事件从一般项目约定中分出，可以保存发生日和用户证据供后续核查。[Q01](#research-q01) [Q02](#research-q02)

将提取、落盘、日期、访问和面板分别验证。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

相同引用、无日期与重复发生，及跨项目查询都会影响计数和归属。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

按四类样本对照，核对每个条目与原文后再纳入真实事件。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

确认固定源码的事件、时间与访问路径，实际效果待验证。

- 已检查：作者 README、包清单、源码路径 CHANGELOG.md、src/client/EventTimeline.tsx、src/consolidate.ts、src/index.ts、src/recall-ranking.ts、src/tools.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包的事件写入、工具筛选和客户端时间线。
- 下一步：只读 Git 版本与源码，未运行模型或插件。

**分析版本**

- **仓库**：[AskTheWay/dsh-auto-memory](https://github.com/AskTheWay/dsh-auto-memory)
- **版本号**：1.13.0（[固定提交 57ac233](https://github.com/AskTheWay/dsh-auto-memory/tree/57ac233d7532ce664bfdd7a3137518c0656c6ae0)）
- **版本日期**：2026-12-04（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

对同一批发生项，带原文的自动写入能减少重复操作；出现误合并、串项目或耗时不减即否决。[Q04](#research-q04)

只读 Git 版本与源码，未运行模型或插件。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 14 | 2202 | — | — | 27815 |
| .ts | source | 32 | 8260 | 6601 | 1306 | — |
| .mjs | source | 8 | 1086 | 980 | 40 | — |
| .ts | test | 29 | 4481 | 3924 | 334 | — |
| .tsx | source | 13 | 2002 | 1843 | 10 | — |

</details>

**活跃度**

[![Issue 未关闭 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=10&color=737b86&logo=github)](https://github.com/AskTheWay/dsh-auto-memory/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=5&color=737b86&logo=github)](https://github.com/AskTheWay/dsh-auto-memory/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/AskTheWay/dsh-auto-memory/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：能否把同一主题的多次事件分开保存、按日期回读，并避免扩大跨项目暴露？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 不同发生记录会怎样成为独立记忆？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

同一项目里需要回溯多次独立事件的人，可让固化把用户明确追踪的发生项分为多条记录。自动路径需要 candidate.event 和 evidence；用日期和规范化后的引用生成确定性名称，同名重试使用 onlyIfAbsent，显式纠正只面向同范围可修改候选。和人工在项目日志按日期写条相比，复用线索更自动，但重复句子或日期缺失可能映射到同一身份，自动日志仍须复核。

#### 证据与依据

**依据 1 · 源码核查**：[src/consolidate.ts:310-324](https://github.com/AskTheWay/dsh-auto-memory/blob/57ac233d7532ce664bfdd7a3137518c0656c6ae0/src/consolidate.ts#L310-L324)

提示要求区分发生项与显式纠正

<details>
<summary>查看原文（15行）</summary>

```text
- Existing memories (do not duplicate them): ${known}
- Exception for a user-tracked series: record a completed occurrence that the USER
  explicitly asks to remember/track, or describes while explicitly tracking that
  topic. Ignore incidental amounts, hypotheticals, and guesses by the assistant.
  Return one item per occurrence, with "event":true, the topic and observed value
  with units in the description/body, and an exact USER quote covering the topic
  and value together when available. Preserve the original topic wording as a keyword.
  Include "occurredOn":"YYYY-MM-DD" only when an exact day is supported. Keep
  imprecise or relative timing in the body without guessing the day.
  Do not replace a different occurrence on the same topic. Only when the USER
  explicitly corrects the same occurrence, add "correctsEvent" with its exact
  saved name. If the correction's target is unclear, omit that item.
  Saved events available for correction: ${knownEvents || '(none)'}
- If a non-event fact UPDATES an existing memory, output it with that memory's EXACT
  existing name — reusing the name replaces the old version; a new name
```

</details>

**依据 2 · 源码核查**：[src/consolidate.ts:568-589](https://github.com/AskTheWay/dsh-auto-memory/blob/57ac233d7532ce664bfdd7a3137518c0656c6ae0/src/consolidate.ts#L568-L589)

事件标识、仅首次写入与纠正约束

<details>
<summary>查看原文（22行）</summary>

```text
          if (candidate.event && candidate.evidence) {
            const { correctsEvent, ...event } = withValidUntil(candidate)
            const target = correctsEvent === undefined ? undefined : existingAll.find(record =>
              record.name === correctsEvent && record.scope === event.scope && record.event)
            if (correctsEvent !== undefined && (target?.status !== 'candidate' || !target.evidence || target.disabled)) continue
            if (target?.evidence?.quote === candidate.evidence.quote) continue
            if (target === undefined && ((event.importance ?? DEFAULT_IMPORTANCE[event.type]) < options.minImportance
              || isChitchat(event.body))) continue
            // The source quote identifies an occurrence across extraction retries. The title remains human-readable.
            const id = createHash('sha256').update(JSON.stringify([
              event.occurredOn ?? '', candidate.evidence.quote.normalize('NFC').replace(/\s+/g, ' '),
            ])).digest('hex').slice(0, 32)
            const { status, ...fields } = event
            const saved = await store.write({
              ...fields,
              name: target?.name ?? 'event-' + id,
              title: event.title ?? event.description,
              ...(target?.evidence ? { expectedEventEvidence: target.evidence } : { status, onlyIfAbsent: true }),
            }, event.scope, cwd)
            if (saved !== null) written += 1
            continue
          }
```

</details>

**依据 3 · 源码核查**：[src/index.ts:82-98](https://github.com/AskTheWay/dsh-auto-memory/blob/57ac233d7532ce664bfdd7a3137518c0656c6ae0/src/index.ts#L82-L98)

宿主实际注册固化及工具

<details>
<summary>查看原文（17行）</summary>

```text
  const worktrees = new WorktreeReferences(rootDir)
  const modes = new SessionMemoryModes(rootDir, id => ctx.get('sessions')?.get(id))
  const sessionMode: SessionMemoryModes['mode'] = session => modes.mode(session)
  registerMemoryTools(ctx, store, live, { worktrees, sessionMode, onSearch: event => appendSearchExposure(rootDir, event) })
  ctx.on('session/event', (session, event) => {
    if (event.type === 'turn/start' || event.type === 'user/message' || event.type === 'request/header') modes.markStarted(session)
  })

  const consolidation = registerConsolidation(ctx, store, live, run => appendAudit(rootDir, run), sessionMode)

  // P2-2:Web 面板 API(宿主半路由)。connection 服务由 web-app 组合提供,
  // 加载顺序晚于本插件——用 inject 回调等待服务就绪再注册(非 web 组合永不回调)。
  // 回调使用框架给的 fiber ctx 注册,依赖消失时路由 effect 随作用域自动回收。
  // 1.4.0:传 live 对象——预算/淘汰参数在设置变更后立即反映到面板
  ctx.inject(['connection'], fiberCtx => {
    registerMemoryApi(fiberCtx, store, rootDir, live as unknown as Parameters<typeof registerMemoryApi>[3], profileDefaults as unknown as Record<string, unknown>, modes, worktrees)
  })
```

</details>

#### 缺口

- 相同措辞的两次独立无日期记录是否误合并。
  **影响**：影响统计与追溯。
  **进一步探讨**：输入两次真实不同但同文的合成事件并核查计数。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 检索可按哪些范围和日期？

**研究主题**：工程质量与复用、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

memory_search 原有会话访问策略仍决定候选来源，跨项目单独检查权限。事件日期是 YYYY-MM-DD 的闭区间，有起止筛选会排除无发生日期项。排名还吃 eventQuote，给同一主题原文留一个检索路径。Web 时间线另有未知月份组，面板可见条数不能替代实际搜索结果或完整汇总。

#### 证据与依据

**依据 1 · 源码核查**：[src/tools.ts:561-595](https://github.com/AskTheWay/dsh-auto-memory/blob/57ac233d7532ce664bfdd7a3137518c0656c6ae0/src/tools.ts#L561-L595)

会话访问、跨项目和日期过滤

<details>
<summary>查看原文（35行）</summary>

```text
    async execute(args, exec) {
      const session = exec.agent?.session
      const policy = access(session)
      const cwd = session?.header.cwd
      const query = String(args.query ?? '').trim()
      if (query.length === 0) throw new Error('query must be a non-empty string')
      const from = args.occurredFrom
      const through = args.occurredThrough
      if ((from !== undefined && !isEventDate(from)) || (through !== undefined && !isEventDate(through))
        || (from !== undefined && through !== undefined && from > through)) {
        throw new Error('Use an ascending inclusive date range in YYYY-MM-DD form.')
      }
      const dated = from !== undefined || through !== undefined
      const events = args.eventOnly === true || dated
      const crossProject = args.scope === 'cross_project'
      if (args.project !== undefined && !crossProject) throw new Error('The project parameter requires scope cross_project.')
      if (crossProject) {
        requireCrossProjectAccess(session)
        if (query.length > LIBRARY_QUERY_LIMIT) throw new Error(`Use a cross-project query of at most ${LIBRARY_QUERY_LIMIT} characters.`)
      }
      const grant = crossProject ? undefined : await readOnlySource(args.scope, session, exec.signal)
      const sources = crossProject ? await crossProjectSources(store, requireCwd(cwd), args.project, exec.signal) : []
      const all = crossProject ? await loadCrossProjectMemories(store, sources, exec.signal)
        : grant !== undefined ? await store.listReference(grant.source, exec.signal)
        : (await Promise.all(policy.scopes(parseExplicitScope(args.scope)).map(scope =>
          store.list(scope, scope === 'project' ? requireCwd(cwd) : undefined, exec.signal)))).flat()
      const now = Date.now()
      const currentOnly = args.currentOnly ?? (crossProject || events)
      const candidates = all.filter(record => (!currentOnly || isCurrentMemory(record, now))
        && (args.procedureOnly !== true || record.procedure === true)
        && (!events || record.event === true)
        && (!dated || (record.occurredOn !== undefined
          && (from === undefined || record.occurredOn >= from)
          && (through === undefined || record.occurredOn <= through))))
      const ranked = searchRecall(candidates, query, now, { preferVerified: crossProject })
```

</details>

**依据 2 · 源码核查**：[src/recall-ranking.ts:96-109](https://github.com/AskTheWay/dsh-auto-memory/blob/57ac233d7532ce664bfdd7a3137518c0656c6ae0/src/recall-ranking.ts#L96-L109)

事件原文用作排名

<details>
<summary>查看原文（14行）</summary>

```text
  if (queryTerms.size === 0 || records.length === 0) return { matches: [], evidenceWeights, excerptTokens }

  const documentFrequency = new Map<string, number>()
  const fieldLengths: number[] = fields.map(() => 0)
  const fieldDocuments: number[] = fields.map(() => 0)
  const documents = records.map(record => {
    const matched = new Set<string>()
    const stats = fields.map(({ field }, i) => {
      // Separate individual aliases so a phrase cannot be formed across neighboring keyword entries.
      const value = field === 'eventQuote' ? (record.event ? record.evidence?.quote ?? '' : '')
        : field === 'keywords' ? (record.keywords ?? []).join('\0') : record[field] ?? ''
      // Characters are a cheap field-length proxy. Only tokenize fields that can contain a query term.
      const length = value.length
      fieldLengths[i]! += length
```

</details>

**依据 3 · 源码核查**：[src/client/EventTimeline.tsx:7-17](https://github.com/AskTheWay/dsh-auto-memory/blob/57ac233d7532ce664bfdd7a3137518c0656c6ae0/src/client/EventTimeline.tsx#L7-L17)

按月份累计并保留未知项

<details>
<summary>查看原文（11行）</summary>

```text

export function eventMonthCounts(records: ReadonlyArray<Pick<PanelMemory, 'occurredOn'>>): Array<[string, number]> {
  const counts = new Map<string, number>()
  for (const record of records) {
    const key = eventMonthKey(record)
    counts.set(key, (counts.get(key) ?? 0) + 1)
  }
  const months = [...counts].filter(([key]) => key !== 'unknown').sort(([a], [b]) => b.localeCompare(a))
  const unknown = counts.get('unknown')
  if (unknown !== undefined) months.push(['unknown', unknown])
  return months
```

</details>

#### 缺口

- 两项目隔离、无日期及后续跨语召回未实测。
  **影响**：不能直接用工具条数作为月度报表。
  **进一步探讨**：用两个假项目和已知日期、未知日期交叉对照。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 何时会动用模型，面板与评测支持什么？

**研究主题**：功能与机制、效果与总成本、工程质量与复用

#### 完整回答

Host 注册固化事件处理，模型抽取会走 llm.stream；它与只读时间线的本地筛选分开。软件可以自动复用依据，代价是带来模型用量和非确定抽取。作者登记的新评测归档覆盖旧 v1.12.0 的少量回放，不能验证当前事件能力、实际交接时间或费用。复核时记录发起固化、模型是否响应、候选落盘以及面板可回查。

#### 证据与依据

**依据 1 · 源码核查**：[src/consolidate.ts:407-431](https://github.com/AskTheWay/dsh-auto-memory/blob/57ac233d7532ce664bfdd7a3137518c0656c6ae0/src/consolidate.ts#L407-L431)

注册固化与会话触发

<details>
<summary>查看原文（25行）</summary>

```text
export function registerConsolidation(ctx: Context, store: MemoryStore, options: ConsolidationOptions,
  recordResult?: (run: ConsolidationRun) => Promise<void>,
  sessionMode?: (session: Session) => SessionMemoryMode,
): ConsolidationHandle {
  const captures = new Map<string, SessionCapture>()
  // autoSummarize=false 时无固化,但仍保留 USER 捕获(#18 相关性截断的词集源,
  // 与固化开关解耦——注入侧的相关性不应依赖后台总结是否开启)
  const active = new Set<Promise<void>>()
  // teardown 时中止在途 LLM 调用(否则排空只能干等截断输出;审查 minor 修复)
  const abort = new AbortController()

  ctx.on('session/event', (session, event) => {
    if (sessionMode?.(session) === 'off') return
    if (event.type === 'user/message') {
      const message = event.data
      // 只捕获真实人类输入(插件注入的上下文不含持久价值)
      if (message.source?.kind !== 'user') return
      const text = captureText('user', message as { content: unknown })
      if (text === null) return
      const cap = captures.get(session.id) ?? { cwd: session.header.cwd, lines: [] }
      cap.cwd = session.header.cwd ?? cap.cwd
      cap.lines = appendCapped(cap.lines, `USER: ${text}`)
      captures.set(session.id, cap)
    } else if (event.type === 'assistant/message') {
      if (!options.autoSummarize) return // 固化关:只留 USER 捕获(词集),ASSISTANT 不需要
```

</details>

**依据 2 · 源码核查**：[src/consolidate.ts:506-525](https://github.com/AskTheWay/dsh-auto-memory/blob/57ac233d7532ce664bfdd7a3137518c0656c6ae0/src/consolidate.ts#L506-L525)

实际模型流和解析

<details>
<summary>查看原文（20行）</summary>

```text
            .map(r => JSON.stringify({ name: r.name, scope: r.scope, occurredOn: r.occurredOn, description: r.description })).join('\n'),
        )
        const assembler = new BlockAssembler()
        const request: GenerateOptions = {
          provider,
          model,
          messages: [createUserMessage({
            content: [{ type: 'text', text: prompt }],
            source: { kind: 'dsh-auto-memory' },
          })],
          maxTokens: options.autoSummarizeMaxTokens,
          sessionId: agent.session.id,
          signal: abort.signal,
        }
        for await (const chunk of llm.stream(request)) assembler.push(chunk)
        // finish 是 getter 属性(非方法);失败/中止以终止分片形式返回,不是异常
        const finish = assembler.finish
        if (finish.kind === 'error') {
          ctx.logger.warn('[dsh-auto-memory] consolidation llm failed')
          return
```

</details>

**依据 3 · 作者声明**：[CHANGELOG.md:11-22](https://github.com/AskTheWay/dsh-auto-memory/blob/57ac233d7532ce664bfdd7a3137518c0656c6ae0/CHANGELOG.md#L11-L22)

本次事件功能和旧评测适用范围

<details>
<summary>查看原文（12行）</summary>

```text
## [1.13.0] - 2026-12-04

### Added

- Memory Library includes an event timeline with monthly counts, filtering for undated events, and source excerpts. Event occurrence dates appear separately from update and effective dates.
- Automatic consolidation saves separate occurrences when users explicitly track a topic. Each event retains a quote from the user. Replayed evidence avoids duplicate entries, and explicit corrections can update the relevant draft.
- `memory_search` supports `eventOnly`, `occurredFrom`, and `occurredThrough`. Event ranking also uses the original quote, so it can match when the saved summary uses a different language.

### Evaluation

- Archived a paired six-question LongMemEval-S replay for v1.12.0 with 4 KiB, 16 KiB, and untruncated index budgets.

```

</details>

#### 缺口

- 当前版一次科目和一次更正的 token、耗时和成功率。
  **影响**：无法量化接入价值。
  **进一步探讨**：使用固定少量文本核对调用和资料落盘。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎么验证时间收益与事件正确性？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

用同一个虚构项目把日期明确、日期缺失、同文重复与显式更正分别录入人工日志和插件，比较检索结果、实际写盘和审核时长。假设自动复用减少重复记录的时间，同时不漏记、不混项目；若发生合并真正独立事件、跨项目检索异常或纠错难回看，保留人工日志。

#### 证据与依据

**依据 1 · 源码核查**：[src/consolidate.ts:568-589](https://github.com/AskTheWay/dsh-auto-memory/blob/57ac233d7532ce664bfdd7a3137518c0656c6ae0/src/consolidate.ts#L568-L589)

决定事件身份和写入时机

<details>
<summary>查看原文（22行）</summary>

```text
          if (candidate.event && candidate.evidence) {
            const { correctsEvent, ...event } = withValidUntil(candidate)
            const target = correctsEvent === undefined ? undefined : existingAll.find(record =>
              record.name === correctsEvent && record.scope === event.scope && record.event)
            if (correctsEvent !== undefined && (target?.status !== 'candidate' || !target.evidence || target.disabled)) continue
            if (target?.evidence?.quote === candidate.evidence.quote) continue
            if (target === undefined && ((event.importance ?? DEFAULT_IMPORTANCE[event.type]) < options.minImportance
              || isChitchat(event.body))) continue
            // The source quote identifies an occurrence across extraction retries. The title remains human-readable.
            const id = createHash('sha256').update(JSON.stringify([
              event.occurredOn ?? '', candidate.evidence.quote.normalize('NFC').replace(/\s+/g, ' '),
            ])).digest('hex').slice(0, 32)
            const { status, ...fields } = event
            const saved = await store.write({
              ...fields,
              name: target?.name ?? 'event-' + id,
              title: event.title ?? event.description,
              ...(target?.evidence ? { expectedEventEvidence: target.evidence } : { status, onlyIfAbsent: true }),
            }, event.scope, cwd)
            if (saved !== null) written += 1
            continue
          }
```

</details>

**依据 2 · 源码核查**：[src/tools.ts:567-595](https://github.com/AskTheWay/dsh-auto-memory/blob/57ac233d7532ce664bfdd7a3137518c0656c6ae0/src/tools.ts#L567-L595)

用日期和作用域验收

<details>
<summary>查看原文（29行）</summary>

```text
      const from = args.occurredFrom
      const through = args.occurredThrough
      if ((from !== undefined && !isEventDate(from)) || (through !== undefined && !isEventDate(through))
        || (from !== undefined && through !== undefined && from > through)) {
        throw new Error('Use an ascending inclusive date range in YYYY-MM-DD form.')
      }
      const dated = from !== undefined || through !== undefined
      const events = args.eventOnly === true || dated
      const crossProject = args.scope === 'cross_project'
      if (args.project !== undefined && !crossProject) throw new Error('The project parameter requires scope cross_project.')
      if (crossProject) {
        requireCrossProjectAccess(session)
        if (query.length > LIBRARY_QUERY_LIMIT) throw new Error(`Use a cross-project query of at most ${LIBRARY_QUERY_LIMIT} characters.`)
      }
      const grant = crossProject ? undefined : await readOnlySource(args.scope, session, exec.signal)
      const sources = crossProject ? await crossProjectSources(store, requireCwd(cwd), args.project, exec.signal) : []
      const all = crossProject ? await loadCrossProjectMemories(store, sources, exec.signal)
        : grant !== undefined ? await store.listReference(grant.source, exec.signal)
        : (await Promise.all(policy.scopes(parseExplicitScope(args.scope)).map(scope =>
          store.list(scope, scope === 'project' ? requireCwd(cwd) : undefined, exec.signal)))).flat()
      const now = Date.now()
      const currentOnly = args.currentOnly ?? (crossProject || events)
      const candidates = all.filter(record => (!currentOnly || isCurrentMemory(record, now))
        && (args.procedureOnly !== true || record.procedure === true)
        && (!events || record.event === true)
        && (!dated || (record.occurredOn !== undefined
          && (from === undefined || record.occurredOn >= from)
          && (through === undefined || record.occurredOn <= through))))
      const ranked = searchRecall(candidates, query, now, { preferVerified: crossProject })
```

</details>

**依据 3 · 源码核查**：[src/index.ts:82-98](https://github.com/AskTheWay/dsh-auto-memory/blob/57ac233d7532ce664bfdd7a3137518c0656c6ae0/src/index.ts#L82-L98)

从独立项目进入真实宿主工具路径

<details>
<summary>查看原文（17行）</summary>

```text
  const worktrees = new WorktreeReferences(rootDir)
  const modes = new SessionMemoryModes(rootDir, id => ctx.get('sessions')?.get(id))
  const sessionMode: SessionMemoryModes['mode'] = session => modes.mode(session)
  registerMemoryTools(ctx, store, live, { worktrees, sessionMode, onSearch: event => appendSearchExposure(rootDir, event) })
  ctx.on('session/event', (session, event) => {
    if (event.type === 'turn/start' || event.type === 'user/message' || event.type === 'request/header') modes.markStarted(session)
  })

  const consolidation = registerConsolidation(ctx, store, live, run => appendAudit(rootDir, run), sessionMode)

  // P2-2:Web 面板 API(宿主半路由)。connection 服务由 web-app 组合提供,
  // 加载顺序晚于本插件——用 inject 回调等待服务就绪再注册(非 web 组合永不回调)。
  // 回调使用框架给的 fiber ctx 注册,依赖消失时路由 effect 随作用域自动回收。
  // 1.4.0:传 live 对象——预算/淘汰参数在设置变更后立即反映到面板
  ctx.inject(['connection'], fiberCtx => {
    registerMemoryApi(fiberCtx, store, rootDir, live as unknown as Parameters<typeof registerMemoryApi>[3], profileDefaults as unknown as Record<string, unknown>, modes, worktrees)
  })
```

</details>

#### 缺口

- 没有同版真实沙盒的收益和回退记录。
  **影响**：建议限在合成事件中验证。
  **进一步探讨**：先对照四类事件，逐条开原文验证。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
