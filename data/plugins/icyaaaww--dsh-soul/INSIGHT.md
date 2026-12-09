# DSH Soul

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[3a53e7d](https://github.com/icyaaaww/dsh-soul/tree/3a53e7dcda4f23fffca85d6f2aead40643c8913b)

<!-- BEGIN META -->
[![GitHub ★ 129](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=129&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/icyaaaww/dsh-soul) [![npm 30d 6,887](https://img.shields.io/static/v1?label=npm+30d&message=6%2C887&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-soul) [![最新发布 2026-12-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-soul)
<!-- END META -->

> **功能**：为 DSH 维护按项目读取的本地会话记忆与原文索引，提供独立图压缩和可选演化。

> **亮点**：本地约束和决定可从项目卡片进入下一轮，疑问可回到事件原文核查。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：不同宿主的事件参数和数据库路由可能影响记录完整性与隔离，卡片和引用也会消耗上下文。[Q02](#research-q02) [Q04](#research-q04)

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
  - [Q01 · 默认记忆何时写入并进入提示？](#detail-section-11)
  - [Q02 · 回捞和退休后还能核查原文吗？](#detail-section-12)
  - [Q03 · 图压缩和演化是否随默认安装生效？](#detail-section-13)
  - [Q04 · 怎样比较实际续接和成本？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：长任务跨 DSH 会话时，需要接续上次的决定、约束与产物。

保留 DSH 原生压缩，并由开发者手工记录交接笔记与出处。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 本地投影 | 跨轮提示项目记忆 | 预算按字节 |
| 回捞 | 查询节点和来源 | 来源受会话保留限制 |
| 软退休 | 减少无关联旧进度 | 可选，保留记录 |
| 独立压缩 | 选择结构化目录或骨架 | 另行挂载 |
| 受控演化 | 试用候选并验收 | 默认关闭 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 和 Node 24+ | 必需 | 挂载与 SQLite | 不能确认兼容 |
| profile 或显式库路径 | 必需 | 确定数据库 | 初始化失败 |
| 原生压缩引擎 | 可选 | 独立压缩入口 | 保留原生配置 |
| 模型路由及验证条件 | 可选演化 | 试验候选 | 保持关闭 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 开发者建独立 profile | 项目与数据库可区分 |
| 读取 | 用相同虚构任务检索旧约束 | 可用原文核对 |
| 退出 | 关闭记忆并恢复交接笔记 | 续接不依赖本地库 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | SQLite 和宿主 | 核对版本、配置、备份 | 未测安装工时 |
| 持续 | 索引空间与上下文 | 复核引用与缺失产物 | 未测真实开销 |
| 失败恢复 | 数据库备份 | 恢复备份与人工交接 | 未测恢复时长 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 续接 | 有限卡片进入主模型 | 事实保留与返工 |
| 核验 | 图节点与原文片段 | 实际检索准确性 |
| 压缩 | 独立本地目录和宿主检查点 | 真实交接质量 |

> **思考**：不同宿主的事件参数和数据库路由可能影响记录完整性与隔离，卡片和引用也会消耗上下文。[Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：本地约束和决定可从项目卡片进入下一轮，疑问可回到事件原文核查。[Q01](#research-q01) [Q02](#research-q02)

以本地 SQLite 分隔默认 profile 数据，按项目检索。回捞区分节点和引文。可选压缩沿用宿主提交机制。

<a id="detail-section-5"></a>

### 1.4 主要限制

不同宿主的事件参数和数据库路由可能影响记录完整性与隔离，卡片和引用也会消耗上下文。[Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

在独立 profile 使用非敏感任务，仅开启默认记忆并核对项目边界。出现误召回或原文缺失时停用并用人工交接。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认记忆、证据回捞和独立压缩入口；实际宿主、数据库与模型未运行。

- 已检查：作者 README、包清单、源码路径 README.md、compaction.js、cordis.patch.yml、index.js、package.json、src/compaction.js、src/soft-forget.js、src/store.js、src/topics.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码的事件抽取、项目读取、证据回捞与可选压缩、演化门控。
- 下一步：用隔离 profile 对照人工笔记和默认记忆，根据原文核对必要事实并记录真实用量。

**分析版本**

- **仓库**：[icyaaaww/dsh-soul](https://github.com/icyaaaww/dsh-soul)
- **版本号**：2.3.0（[固定提交 3a53e7d](https://github.com/icyaaaww/dsh-soul/tree/3a53e7dcda4f23fffca85d6f2aead40643c8913b)）
- **版本日期**：2026-11-26（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

将小卡片与原文定位结合可能降低交接漏读；用相同模型和任务对照交接笔记验证。[Q01](#research-q01) [Q04](#research-q04)

用隔离 profile 对照人工笔记和默认记忆，根据原文核对必要事实并记录真实用量。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 21 | 2365 | 1889 | 299 | — |
| .md | source | 16 | 1059 | — | — | 22574 |
| .js | source | 34 | 8244 | 6158 | 1538 | — |
| .mjs | test | 36 | 5074 | 4492 | 172 | — |

</details>

**活跃度**

[![Issue 未关闭 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=7&color=737b86&logo=github)](https://github.com/icyaaaww/dsh-soul/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=6&color=737b86&logo=github)](https://github.com/icyaaaww/dsh-soul/issues?q=is%3Aissue+created%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/icyaaaww/dsh-soul/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z)



统计日期：2026-12-09。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：固定源码能否支持同项目续接和原文核验，有哪些运行与采用边界？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 默认记忆何时写入并进入提示？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

用户将同一项目分给多个 DSH 会话时，手写交接通常需要重复查找约束、决定和进度。Soul 按 profile 选择 SQLite 库，无法识别 profile 而且没有指定数据库时会停止初始化。正常轮结束时将事件转成记忆节点和原文索引，排除运行时提示快照以降低重复摄取；下一轮按项目作用域生成有字节上限的卡片，缺少 Agent 或目录时返回空，子代理也跳过默认投影。默认预算是 600 字节，主模型收到卡片仍会消耗上下文。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:32-46](https://github.com/icyaaaww/dsh-soul/blob/3a53e7dcda4f23fffca85d6f2aead40643c8913b/index.js#L32-L46)

profile 数据路径和显式错误。

<details>
<summary>查看原文（15行）</summary>

```text
export function settings(input = {}) {
  const profileMatch = fileURLToPath(import.meta.url).replaceAll('\\', '/').match(/\/profiles\/([^/]+)\/node_modules\//)
  const profile = input.profile ?? profileMatch?.[1] ?? (input.database ? 'explicit-database' : null)
  if (!profile) throw new Error('无法确定 profile；请显式配置 profile 或独立 database 路径，拒绝回落到共享库')
  if (!/^[a-zA-Z0-9_-]{1,80}$/.test(profile)) throw new Error('profile 标识无效')

  // `enabled` remains the legacy evolution switch; the explicit switch wins.
  const legacyEnabled = boolean(input.enabled, false, 'enabled')
  const enabled = boolean(input.evolution?.enabled, legacyEnabled, 'evolution.enabled')
  const config = {
    enabled,
    evolution: { enabled, ...(input.evolution?.holdouts === undefined ? {} : { holdouts: input.evolution.holdouts }) },
    profile,
    learning: boolean(input.learning, false, 'learning'),
    database: input.database ?? join(process.env.DSH_HOME?.trim() || join(homedir(), '.dsh'), 'dsh-soul', profile, 'evolve.sqlite'),
```

</details>

**依据 2 · 源码核查**：[index.js:57-87](https://github.com/icyaaaww/dsh-soul/blob/3a53e7dcda4f23fffca85d6f2aead40643c8913b/index.js#L57-L87)

记忆默认值和实验开关。

<details>
<summary>查看原文（31行）</summary>

```text
    memory: {
      // On by default: the projection emits nothing until the graph has nodes, so a fresh
      // project pays zero bytes, and this release exists to fix compaction amnesia.
      enabled: boolean(input.memory?.enabled, true, 'memory.enabled'),
      collaboration: boolean(input.memory?.collaboration, false, 'memory.collaboration'),
      projectionBytes: integer(input.memory?.projectionBytes, 600, 160, 2000, 'memory.projectionBytes'),
      maxNodes: integer(input.memory?.maxNodes, 500, 50, 5000, 'memory.maxNodes'),
      tieredRetention: boolean(input.memory?.tieredRetention, false, 'memory.tieredRetention'),
      rankedRecall: boolean(input.memory?.rankedRecall, false, 'memory.rankedRecall'),
      topics: boolean(input.memory?.topics, false, 'memory.topics'),
      softForget: boolean(input.memory?.softForget, false, 'memory.softForget'),
      evidenceRecall: boolean(input.memory?.evidenceRecall, true, 'memory.evidenceRecall'),
      cardAdmission: boolean(input.memory?.cardAdmission, false, 'memory.cardAdmission'),
      adaptiveRecall: boolean(input.memory?.adaptiveRecall, false, 'memory.adaptiveRecall'),
      verifyArtifacts: boolean(input.memory?.verifyArtifacts, true, 'memory.verifyArtifacts'),
      // Off by default, deliberately: it changes what the model sees every turn, and a
      // scheduling policy that has not been observed on real sessions is a hypothesis, not a
      // default. Turning it on is one line; turning it off is the same line.
      dynamics: boolean(input.memory?.dynamics, false, 'memory.dynamics'),
      // Separate from `dynamics` on purpose. That one reorders the card; this one *writes rows*,
      // and a write is a different risk from a display change. It also does something the
      // ordering cannot: extraction is narrow by design, so an error code that lived only in a
      // tool result never becomes a node, and a shadowed span is then findable only by guessing
      // its wording. A reference node costs zero card bytes and turns that into a term lookup.
      promote: boolean(input.memory?.promote, false, 'memory.promote'),
      // Sleep-time maintenance: merge provably identical nodes and decay unused edges, off the
      // turn's critical path. Both operations are invisible on the card (duplicates already
      // render once; edge weights only feed ranking), so this can be on by default — unlike
      // retirement, which changes what the model sees and stays manual.
      maintenance: boolean(input.memory?.maintenance, true, 'memory.maintenance'),
      maintenanceTurns: integer(input.memory?.maintenanceTurns, 20, 5, 500, 'memory.maintenanceTurns'),
```

</details>

**依据 3 · 源码核查**：[index.js:457-480](https://github.com/icyaaaww/dsh-soul/blob/3a53e7dcda4f23fffca85d6f2aead40643c8913b/index.js#L457-L480)

结束事件的抽取、指纹处理和索引。

<details>
<summary>查看原文（24行）</summary>

```text
        // Compile the finished turn into the skeleton. Free, local, and outside the prompt:
        // the model never sees an experience until the projection decides it is worth bytes.
        if (state?.scope && config.memory.enabled) {
          const events = memory.take(sid)
          const cwd = cwdBySession.get(sid) ?? null
          const hashOf = config.memory.verifyArtifacts && cwd ? path => fileFingerprint(cwd, path) : null
          const turn = turnCounter(store, state.scope).get()
          // Use first, then capture: a node must not count as "used" by the sentence that made it.
          const used = events.length ? (safe(() => noteTurnUse(store, state.scope, events, { turn }))() ?? []) : []
          const captured = events.length ? safe(() => capture(store, state.scope, events, { hashOf, session: sid, turn, temporal: false }))() : null
          // One Hebbian pass for the turn, gated by how the turn went, plus its temporal edges.
          safe(() => wireTurn(store, state.scope, {
            used, created: captured?.ids ?? [], turn,
            outcome: { corrections: state.corrections, toolErrors: state.toolErrors, complete: state.complete },
          }))()
          if (hashOf) safe(() => verifyArtifacts(store, state.scope, hashOf))()
          if (events.length) safe(() => driftContext(store, state.scope, turnText(events)))()
          // Then, and only then, close the coverage gap: whatever extraction did not turn into a
          // node gets a reference pointer, because a shadowed span with no node behind it is
          // findable only by guessing its wording. Zero checkpoint bytes; a handful of rows.
          if (events.length && config.memory.promote) safe(() => promoteTurn(store, state.scope, events, { session: sid }))()
          // Keep the addressable index current at turn end rather than on first lookup:
          // otherwise the card cannot say how far back it reaches until after a search.
          safe(() => ingest(store, state.scope, session))()
```

</details>

**依据 4 · 源码核查**：[index.js:517-540](https://github.com/icyaaaww/dsh-soul/blob/3a53e7dcda4f23fffca85d6f2aead40643c8913b/index.js#L517-L540)

入口、项目查询、低重合提示和失败处理。

<details>
<summary>查看原文（24行）</summary>

```text
      // The skeleton sits between C4 and C3: recomputed every call, never written into
      // history, so compaction cannot erase it. Empty while the graph is empty, which is why
      // it costs nothing on a fresh project.
      if (config.memory.enabled) {
        if(collaboration) disposers.push(ctx.systemPrompt.context({
          name:'dsh-soul:collaboration',order:939,interpolate:false,
          text:({agent})=>!agent || disposed || agent.session.header?.origin==='subagent' ? '' : collaboration.render(describe(agent).scope,String(agent.session.id)),
        }))
        disposers.push(ctx.systemPrompt.context({
          name: 'dsh-soul:memory', order: 940, interpolate: false,
          text: ({ agent }) => {
            if (!agent || disposed || agent.session.header?.origin === 'subagent') return ''
            const cwd = components.cwdFor(agent)
            if (!cwd) return ''
            try {
              const scope = projectScope({ id: agent.session.id, header: { cwd } })
              const card = projectionText(store, scope, config.memory.projectionBytes, { sessionId: String(agent.session.id), dynamics: config.memory.dynamics, promote: config.memory.promote, cues: cues.get(String(agent.session.id)) ?? null, turn: turnCounter(store, scope).get() })
              if (!card) return ''
              return needsLookup.get(String(agent.session.id))
                ? `${card}\n[提示] 本轮问题与卡片重合很低：先 soul_recall 查原文（本轮最多 3 次），再回答，不要凭印象。`
                : card
            } catch { return '' }
          },
        }))
```

</details>

#### 缺口

- 未跑实际宿主轮次
  **影响**：无法确认各客户端的目录归属和写入时序
  **进一步探讨**：在两个项目和两个 profile 录入不同约束后交叉查询

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 回捞和退休后还能核查原文吗？

**研究主题**：工程质量与复用、缺陷与关键质疑、功能与机制

#### 完整回答

普通回捞从记忆节点查起，证据不足时再补原文。明确要求核对来源时先查原文，再用来源关联扩展节点。主题目录可按需展开成员与出处，图中关系和命中仍需对照实际引文。可选软遗忘只把活跃、非置顶、无使用信号且无边的旧普通进度标为退役，每次最多 25 个，退役动作保留该行。实际原文可用程度仍受会话保留和其他容量清理影响。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:575-604](https://github.com/icyaaaww/dsh-soul/blob/3a53e7dcda4f23fffca85d6f2aead40643c8913b/index.js#L575-L604)

原文优先与图优先两个入口。

<details>
<summary>查看原文（30行）</summary>

```text
                // Explicit source requests search the raw index first. Matching spans seed graph
                // recall through their provenance, so related facts can expand without outranking
                // the source that justified the lookup. Ordinary queries keep graph-first order.
                const sourceFirst = requestsOriginalEvidence(args.query)
                let indexed = null
                let spans = []
                if (sourceFirst) {
                  indexed = ingest(store, scope, session)
                  spans = searchIndex(store, scope, args.query, {
                    limit: Math.max(1, Math.min(5, Number(args.k) || 3)),
                    sessionId: sid,
                    sourceFirst: true,
                  }).spans
                }
                const graph = recall(store, scope, args.query, {
                  previousObject: priorObject(sid, scope),
                  limit: 6, turn: turnCounter(store, scope).get(),
                  dynamicsView: config.memory.dynamics ? memoryView(store, scope, { now: Date.now(), cues: cuesOf(args.query) }) : null,
                  evidenceSpans: sourceFirst ? spans : [],
                })
                // The index half of the hippocampal index: a node points back at the span it was
                // extracted from, so a hit can bring its own evidence (pattern completion).
                const originals = []
                const loadSources = () => { for (const hit of graph.hits.slice(0, 3)) {
                  if (!hit.source) continue
                  const span = store.spanAt(scope, hit.source.session, hit.source.seq)
                  if (span?.text) { originals.push(span); hit.excerpt = bounded(span.text.replace(/\s+/g, ' ').trim(), 300) }
                } }
                loadSources()
                let evidence = store.evidenceRecall ? assessEvidence(args.query, graph.hits, originals) : null
```

</details>

**依据 2 · 源码核查**：[index.js:604-634](https://github.com/icyaaaww/dsh-soul/blob/3a53e7dcda4f23fffca85d6f2aead40643c8913b/index.js#L604-L634)

证据缺口与检索补查。

<details>
<summary>查看原文（31行）</summary>

```text
                let evidence = store.evidenceRecall ? assessEvidence(args.query, graph.hits, originals) : null
                if (evidence?.missing.includes('matched_call_result')) evidence = callEvidence(session, args.query) ?? evidence
                if (sourceFirst && !evidence && spans.length) recordLookup(store, scope, args.query, spans)
                if (!sourceFirst && (evidence ? evidence.status === 'insufficient' : graph.hits.length < 2)) {
                  indexed = ingest(store, scope, session)
                  const found = searchIndex(store, scope, args.query, {
                    limit: Math.max(1, Math.min(5, Number(args.k) || 3)),
                    sessionId: sid,
                  })
                  spans = found.spans
                  // Write the pointer back so the same question becomes a card hit next time.
                  if (spans.length && !evidence) recordLookup(store, scope, args.query, spans)
                  // And the other direction: a span hit reactivates the nodes extracted from it.
                  if (!evidence) for (const span of spans) for (const node of store.nodesAt(scope, span.session, span.seq)) {
                    store.activate(scope, { node: node.id, query: args.query, source: 'recall', turn: turnCounter(store, scope).get() })
                  }
                  if (evidence) {
                    if (indexed.added) loadSources()
                    evidence = assessEvidence(args.query, graph.hits, originals)
                  }
                }
                value = {
                  query: args.query,
                  source: spans.length ? (graph.hits.length ? 'node+span' : 'span') : 'node',
                  nodes: graph.hits,
                  ...(evidence ? { evidence, guidance: evidence.status === 'insufficient' ? '候选不是已证实的答案。检查原文；若仍不能证明，请说明缺少什么。' : '只就所列来源支持的范围作答。' } : {}),
                  neighbours: graph.neighbours,
                  spans,
                  coverage: store.spanCoverage(scope),
                  ...(indexed ? { indexed: { added: indexed.added, remaining: indexed.remaining } } : {}),
                }
```

</details>

**依据 3 · 源码核查**：[src/topics.js:107-140](https://github.com/icyaaaww/dsh-soul/blob/3a53e7dcda4f23fffca85d6f2aead40643c8913b/src/topics.js#L107-L140)

主题展开与来源条目。

<details>
<summary>查看原文（34行）</summary>

```text
export function maintainTopics(store, scope) {
  return groupsFor(store, scope).length
}

/** List current, concrete groups. Results and individual expansions are deliberately bounded. */
export function listTopics(store, scope, query = '', limit = 8) {
  const text = String(query ?? '').trim().toLowerCase()
  const wanted = new Set(termSet(text))
  const max = Number.isFinite(Number(limit)) ? Math.max(0, Math.min(MAX_LIST, Math.floor(Number(limit)))) : 8
  const groups = groupsFor(store, scope)
  const exact = text ? groups.filter(group => group.label.toLowerCase() === text) : []
  if (exact.length) return exact.slice(0, max).map(({ id, label, count }) => ({ id, label, count }))
  if (!max) return []
  return groups
    .filter(group => {
      if (!text) return true
      if (group.label.toLowerCase().includes(text)) return true
      const labelTerms = new Set(termSet(group.label))
      let shared = 0
      for (const term of wanted) if (labelTerms.has(term)) shared++
      if (wanted.size && shared / wanted.size >= 0.5) return true
      return group.members.some(node => node.claim.toLowerCase().includes(text))
    })
    .slice(0, max)
    .map(({ id, label, count }) => ({ id, label, count }))
}

/** Expand one still-current topic and dereference each node's exact session/seq source. */
export function expandTopic(store, scope, id) {
  if (typeof id !== 'string' || !id) return null
  const group = groupsFor(store, scope).find(topic => topic.id === id)
  if (!group) return null
  const members = group.members.slice(0, MAX_MEMBERS).map(node => {
    const session = String(node.session)
```

</details>

**依据 4 · 源码核查**：[src/soft-forget.js:13-35](https://github.com/icyaaaww/dsh-soul/blob/3a53e7dcda4f23fffca85d6f2aead40643c8913b/src/soft-forget.js#L13-L35)

软退休候选和写入状态。

<details>
<summary>查看原文（23行）</summary>

```text
export function softForget(store, scope, { now = store.now() } = {}) {
  if (!Number.isFinite(now)) throw new TypeError('now must be a finite timestamp')

  return store.tx(() => {
    const candidates = store.db.prepare(`SELECT n.id FROM node n
      WHERE n.scope=? AND n.state='active' AND n.valid_to IS NULL
        AND n.kind='progress' AND n.pin=0 AND n.salience=0
        AND n.hits=0 AND n.created<=? AND n.seen<=?
        AND NOT EXISTS (SELECT 1 FROM activation a WHERE a.scope=n.scope AND a.node=n.id)
        AND NOT EXISTS (SELECT 1 FROM edge e WHERE e.scope=n.scope AND (e.src=n.id OR e.dst=n.id))
      ORDER BY n.seen ASC, n.created ASC, n.id ASC LIMIT ?`).all(
      scope, now - MIN_AGE_MS, now - MIN_IDLE_MS, BATCH_LIMIT,
    )
    if (!candidates.length) return []

    const retire = store.db.prepare(`UPDATE node SET state='retired', seen=?
      WHERE id=? AND scope=? AND state='active' AND valid_to IS NULL`)
    const retired = []
    for (const { id } of candidates) {
      if (retire.run(now, id, scope).changes) retired.push(id)
    }
    return retired
  })
```

</details>

#### 缺口

- 真实任务的来源覆盖和误召回率未知
  **影响**：无法估计原文回捞能否支持真实决定
  **进一步探讨**：挑选有答案和无答案的历史问题并逐条核对引文

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 图压缩和演化是否随默认安装生效？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

主补丁默认开启记忆、关闭演化。图压缩需要单独挂载，复用宿主 BasicCompactionEngine 与检查点，要求引擎和活动 fiber 可用。摘要阶段本地选择目录或骨架，拒绝太短、空白或超限结果，返回不额外发起模型流的标志。可选演化属于另一条有配置和验收的路径，影子验证核对当前版本及任务，不能据此保证任意修改正确。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:15-30](https://github.com/icyaaaww/dsh-soul/blob/3a53e7dcda4f23fffca85d6f2aead40643c8913b/package.json#L15-L30)

版本要求、两个模块出口及补丁。

<details>
<summary>查看原文（16行）</summary>

```text
  "main": "index.js",
  "exports": {
    ".": "./index.js",
    "./compaction": "./compaction.js",
    "./package.json": "./package.json",
    "./locale/*.json": "./locale/*.json"
  },
  "engines": {
    "node": ">=24",
    "dsh": ">=0.2.1-rc.2 <0.3.0-0"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  },
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:1-10](https://github.com/icyaaaww/dsh-soul/blob/3a53e7dcda4f23fffca85d6f2aead40643c8913b/cordis.patch.yml#L1-L10)

默认安装的根入口配置。

<details>
<summary>查看原文（10行）</summary>

```text
- insert:
    - id: dsh-soul
      name: dsh-soul
      inject: [tools, systemPrompt, commands]
      config:
        enabled: false
        memory:
          enabled: true
        provider: ''
        model: ''
```

</details>

**依据 3 · 源码核查**：[compaction.js:11-33](https://github.com/icyaaaww/dsh-soul/blob/3a53e7dcda4f23fffca85d6f2aead40643c8913b/compaction.js#L11-L33)

解析宿主引擎和依赖检查。

<details>
<summary>查看原文（23行）</summary>

```text
export async function apply(ctx, config = {}) {
  let Base
  try {
    const specifier = '@deepseek-ai/dsh-compaction-basic'
    const packages = typeof ctx.get === 'function' ? ctx.get('pluginPackages') : ctx.pluginPackages
    // Use the package selected by this host, including linked source checkouts outside
    // profiles/. Never search a global npm tree or load a bundled second host runtime.
    const selected = packages?.resolution?.entries?.findLast(entry => entry.name === specifier)
    const target = selected
      ? pathToFileURL(createRequire(join(selected.packageDir, 'package.json')).resolve(specifier)).href
      : specifier
    ;({ BasicCompactionEngine: Base } = await import(target))
  } catch (cause) {
    throw new Error('dsh-soul/compaction 无法解析宿主 @deepseek-ai/dsh-compaction-basic；' +
      '请通过 DSH profile 加载，或在自建宿主中提供与宿主同版本的压缩后端。', { cause })
  }
  if (typeof Base !== 'function' || typeof Base.prototype.compactNow !== 'function') {
    throw new Error('宿主压缩后端缺少 BasicCompactionEngine.compactNow，无法挂载图压缩')
  }
  const fiber = ctx.plugin(createSkeletonEngine(Base), config)
  await fiber.await()
  if (fiber.state !== 2) throw new Error('图压缩后端未启动，请检查宿主服务及是否仍挂载默认压缩后端')
  return () => fiber.dispose()
```

</details>

**依据 4 · 源码核查**：[src/compaction.js:186-220](https://github.com/icyaaaww/dsh-soul/blob/3a53e7dcda4f23fffca85d6f2aead40643c8913b/src/compaction.js#L186-L220)

本地目录、骨架、拒绝条件。

<details>
<summary>查看原文（35行）</summary>

```text
export function skeletonSummarize(input, { mode = 'directory', budget = budgetFor(input), boost = null, seqs = null } = {}) {
  const span = spanBytes(input)
  if (span < MIN_COMPACTABLE_SPAN_BYTES) {
    throw new Error(`跨度仅 ${span} bytes，小于可压缩下限 ${MIN_COMPACTABLE_SPAN_BYTES}（checkpoint 固定开销所致）`)
  }
  const ceiling = Math.floor(span * 0.45)
  const events = fromConversation(input?.messages ?? [], seqs)
  const limit = Math.min(budget, ceiling)
  // A directory is the default: it never claims to know what the future needs, and every line
  // resolves to bytes that already exist. The skeleton remains the fallback for spans too short
  // to segment into turns.
  let text = ''
  if (mode === 'directory') {
    const blocks = normalize(events)
    // Constraints are the one thing a directory cannot carry, so they ride above it.
    const pinned = extract(blocks, { scope: 'compaction' }).nodes.filter(node => node.pin).slice(0, 3)
    const pinnedText = pinned.map(node => `- 约束: ${bounded(node.claim, 72)}`).join('\n')
    const pinnedBytes = Buffer.byteLength(pinnedText)
    const directory = buildDirectory(blocks, { budget: Math.max(200, limit - pinnedBytes - 1), addressable: Array.isArray(seqs) })
    if (directory.entries.length >= 2) text = [pinnedText, directory.text].filter(Boolean).join('\n')
  }
  if (!text) text = compact({ events, budget: limit, scope: 'compaction', boost }).text.trim()
  if (!text) throw new Error('跨度没有可提炼的结构，放弃压缩而不是提交一个空 checkpoint')
  if (Buffer.byteLength(text) > ceiling) {
    throw new Error(`骨架 ${Buffer.byteLength(text)} bytes 超过跨度的 45%（${ceiling}），放弃压缩`)
  }
  const summary = [{ type: 'text', text }]
  return {
    summary,
    rawOutput: summary,
    llmStreamCall: false,
    provider: '',
    model: '',
    maxTokens: 0,
  }
```

</details>

**依据 5 · 源码核查**：[index.js:753-797](https://github.com/icyaaaww/dsh-soul/blob/3a53e7dcda4f23fffca85d6f2aead40643c8913b/index.js#L753-L797)

影子试用任务和版本条件。

<details>
<summary>查看原文（45行）</summary>

```text
              scope, taskKey: lesson.task_key, taskTerms: lesson.terms, trigger: 'lesson',
              divergence: lessonDivergence(lesson), metrics: lesson.detail ?? EMPTY_METRICS,
              trajectory: lesson.trajectory ?? '', task: lesson.task || lesson.summary,
              lesson, cwd, checks: config.checks, parent: agent, ...override,
            })
            return { kind: result.started ? 'success' : 'error', text: JSON.stringify(result, null, 2) }
          }
          if (verb === 'verify') {
            const observation = recent.get(String(agent.session.id))?.state
            const current = evolve?.current(scope)
            const window = store.openWatches(scope).find(w => w.rev === current?.rev)
            if (!window || !observation || observation.revision !== window.rev ||
              !sameTask({ taskKey: window.task_key, terms: window.baseline?.taskTerms },
                { taskKey: observation.taskKey, terms: observation.terms })) {
              return { kind: 'error', text: '需要在当前试用版本下完成一次同类任务，再验收。' }
            }
            if (observation.verified) return { kind: 'error', text: '这一轮已验收，不能重复推进窗口。' }
            if (observation.verifying || recorder.get(String(agent.session.id))) return { kind: 'error', text: '任务或验收尚在运行。' }
            const replay = window.baseline.verification
            if (!replay || !cwd) return { kind: 'error', text: '旧版试用缺少固定验收定义，请回滚并重新演化。' }
            observation.verifying = true
            try {
              await assertVerifier(cwd, replay)
              const checks = await runChecks(cwd, replay.checks, { signal })
              await assertVerifier(cwd, replay)
              if (evolve.current(scope)?.rev !== window.rev || recent.get(String(agent.session.id))?.state !== observation || recorder.get(String(agent.session.id))) return { kind: 'error', text: '版本或任务已改变，验收作废。' }
              observation.verified = true
              const ok = checks.length > 0 && checks.every(c => c.ok)
              const decisions = evolve.observe({ scope, taskKey: observation.taskKey, taskTerms: observation.terms,
                corrections: observation.corrections, toolErrors: observation.toolErrors,
                complete: observation.complete && ok, verified: ok })
              // A passed verifier is the only online signal that can prove a deliverable.
              // It becomes positive contrast for the same task family, not a prompt.
              const lesson = ok ? evolve.recordVerified({ scope, taskKey: observation.taskKey,
                taskTerms: observation.terms, task: observation.text, state: observation,
                rev: window.rev, checks }) : null
              store.log({ scope, rev: window.rev, action: 'trial_verification', actor: 'user',
                detail: { checks, decisions, lesson: lesson?.id ?? null } })
              return { kind: ok ? 'success' : 'error', text: JSON.stringify({ checks, decisions,
                lesson: lesson ? lessonView(lesson) : null,
                remaining: store.openWatches(scope)[0]?.remaining ?? 0 }, null, 2) }
            } catch (error) {
              if (!signal?.aborted && evolve.current(scope)?.rev === window.rev) evolve.observe({ scope, taskKey: observation.taskKey, taskTerms: observation.terms, corrections: 0, toolErrors: 0, complete: false })
              throw error
            } finally { observation.verifying = false }
```

</details>

#### 缺口

- 没有实测独立压缩器和多实例持久化
  **影响**：不能确认热切换下数据库路由与宿主回放一致
  **进一步探讨**：先固定常规压缩，在隔离环境验证宿主检查点后再比较后端

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样比较实际续接和成本？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

本地抽取省去专门的抽取模型请求，但常驻卡片、回查引文和可选演化仍要分别计量。作者提供了测试和合成基准，也说明字符串工具参数可能遗漏文件产物，真实回放计分受限制，并记录了多实例共享路由风险。先用隔离 profile 的非敏感项目比较手写交接与默认记忆，使用同一模型、任务及原生压缩，核对必要约束、决定、原文支持和实际 token。发现串项目、误引用或未能保留必要约束时停用并使用交接笔记。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:34-46](https://github.com/icyaaaww/dsh-soul/blob/3a53e7dcda4f23fffca85d6f2aead40643c8913b/README.md#L34-L46)

作者的发行说明、裸包名区别及数据库备份边界。

<details>
<summary>查看原文（13行）</summary>

````text
## 安装与升级

需要 Node.js 24+，DSH 支持范围为 `>=0.2.1-rc.2 <0.3.0-0`。0.2.0-rc.2 不在支持范围。CI 验证 rc.2 的接入与旧版拒绝路径，本机另验证了桌面端 0.2.1-rc.5。

当前最新公开安装包为 [v2.3.0 Release](https://github.com/icyaaaww/dsh-soul/releases/tag/v2.3.0)。

```powershell
 dsh plugin --profile tui add "https://github.com/icyaaaww/dsh-soul/releases/download/v2.3.0/dsh-soul-2.3.0.tgz"
```

`tui` 替换为实际 profile。请使用本仓库的 Release 安装包；npm 上的裸名 `dsh-soul` 可能指向另一位作者的项目。

升级前停止使用该数据库的插件实例，并备份对应 profile 的 `evolve.sqlite` 及相关 WAL 文件。该插件的旧版数据库会自动迁移到 Schema 9；旧插件不能打开更高版本数据库，降级需恢复升级前备份。不要让不同插件版本同时写入同一数据库。
````

</details>

**依据 2 · 源码核查**：[index.js:177-209](https://github.com/icyaaaww/dsh-soul/blob/3a53e7dcda4f23fffca85d6f2aead40643c8913b/index.js#L177-L209)

本地库和进程级库路径交接。

<details>
<summary>查看原文（33行）</summary>

```text
export function apply(ctx, input = {}) {
  if ((input.evolution?.enabled ?? input.enabled ?? false) === false && input.memory?.enabled === false) return
  const config = settings(input)
  if (!config.enabled && !config.memory.enabled) return

  const store = new Store(config.database, { maxNodes: config.memory.maxNodes, tieredRetention: config.memory.tieredRetention, rankedRecall: config.memory.rankedRecall, adaptiveRecall: config.memory.adaptiveRecall })
  store.evidenceRecall = config.memory.evidenceRecall
  store.cardAdmission = config.memory.cardAdmission
  const collaboration = config.memory.enabled && config.memory.collaboration ? new Collaboration(store,config.profile) : null
  // The compaction backend is a separate plugin; one env var is the whole handshake it needs
  // to weight compression by the knowledge graph instead of by word counts alone.
  if (config.memory.enabled) process.env.DSH_SOUL_DATABASE = config.database
  const recorder = new Recorder()
  const disposers = []
  const recent = new Map()      // session -> last finished observation
  const lastTurn = new Map()    // session -> { intent } to detect corrections
  const memory = new MemoryBuffer()
  // Buffer a host event with its host seq. The human's message was already buffered at pre-step
  // (that is where its text is known); its session event only supplies the seq. Runtime-context
  // snapshots are skipped: they are the card itself, and compiling the card back into the graph
  // would make the memory read its own output.
  const bufferEvent = (sid, event) => {
    if (event.type === 'user/message') {
      const source = event.data?.source?.kind ?? event.data?.message?.source?.kind
      if (source === 'runtime-context') return
      if (source === 'user') {
        const text = textBlocks(event.data?.message?.content ?? event.data?.content)
        if(collaboration && preferenceOf(text)) return
        if (memory.settle(sid, buffered => buffered.type === 'user/message'
          && textBlocks(buffered.data?.message?.content) === text, event.seq)) return
      }
    }
    memory.push(sid, { type: event.type, seq: event.seq, data: event.data })
```

</details>

**依据 3 · 作者声明**：[README.md:64-85](https://github.com/icyaaaww/dsh-soul/blob/3a53e7dcda4f23fffca85d6f2aead40643c8913b/README.md#L64-L85)

默认上下文成本和功能开关。

<details>
<summary>查看原文（22行）</summary>

```text
| 配置 | 默认 | 作用 |
| --- | --- | --- |
| `memory.enabled` | `true` | 本地记忆、投影与回捞 |
| `memory.projectionBytes` | `600` | 投影字节预算，不是 token 数 |
| `memory.maxNodes` | `500` | 自动剪枝与合并使用的容量上限 |
| `memory.evidenceRecall` | `true` | 2.2 开发版：图检索不再强化权重或共现边。`soul_recall` 按证据缺口回查原文；关闭可回到旧的按命中数回查和强化行为。 |
| `memory.cardAdmission` | `false` | 实验：普通进度须被工具在两个不同回合触及才可进入卡片。图中仍保留并可检索，不改变约束或置顶的候选资格。 |
| `memory.tieredRetention` | `false` | 2.2 实验：活跃区满时先归档，非置顶节点总数超过 `4 × maxNodes` 后再删除；不增加模型调用 |
| `memory.rankedRecall` | `false` | 2.2 实验：本地 FTS5/BM25 召回，再按对象和词项覆盖重排；与分层保留独立。详见[检索评测](docs/GRAPH-RETRIEVAL.md) |
| `memory.adaptiveRecall` | `false` | 2.2 实验：补充上一轮唯一文件或实例的指代线索，以及 `/mem confirm <节点id> <问法>` 明确确认的问法；不改变基础排序器，可用 `/mem forget-cue <问法>` 撤销。 |
| `memory.topics` | `false` | 主题/事件目录索引；子节点保留原文来源，使用 `/mem topics` 或 `soul_topic` 展开。 |
| `memory.softForget` | `false` | 保守软退休孤立、长期闲置的普通进度节点；不物理删除，见 2.3 更新。 |
| `memory.verifyArtifacts` | `true` | 校验已抽取产物的文件内容指纹 |
| `memory.dynamics` | `false` | 使用历史、线索与图关联参与卡片排序 |
| `memory.promote` | `false` | 为未抽取成节点的环境事实补充引用节点 |
| `memory.maintenance` | `true` | 合并重复节点、整理学习边 |
| `memory.maintenanceTurns` | `20` | 两次常规整理至少间隔的轮数 |
| `evolution.enabled` | `false` | 显式启用受控演化 |

旧顶层 `enabled` 是**演化**开关别名，显式 `evolution.enabled` 优先。旧 `enabled: false` 不会关闭默认记忆；完全停用需同时关闭记忆与演化。`injectHarness: false` 只控制演化组件注入，不关闭记忆投影。

数据库默认位于 `DSH_HOME/dsh-soul/<profile>/evolve.sqlite`；未配置 `DSH_HOME` 时使用 `~/.dsh`。不同 profile 不共享默认库，记忆另按项目作用域区分。无法确定 profile 且未指定 `database` 时会明确报错。
```

</details>

**依据 4 · 源码核查**：[src/store.js:45-48](https://github.com/icyaaaww/dsh-soul/blob/3a53e7dcda4f23fffca85d6f2aead40643c8913b/src/store.js#L45-L48)

向后使用数据库版本的检查。

```text
    const version = this.db.prepare('PRAGMA user_version').get().user_version
    if (version > SCHEMA_VERSION) {
      this.db.close()
      throw new Error(`数据库版本 ${version} 高于插件支持的 ${SCHEMA_VERSION}`)
```

#### 缺口

- 没有同质量真实交接和用量对照
  **影响**：无法估计时间、检索和返工成本
  **进一步探讨**：重复运行盲评任务并按来源覆盖率和实际用量比较

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
