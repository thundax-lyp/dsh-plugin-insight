# DSH Memory Eternal

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[604c1aa](https://github.com/EternalNight996/dsh-memory-eternal/tree/604c1aa3dfac0c40e4b9e0a9ae0b85d9f7abe888)

<!-- BEGIN META -->
[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/EternalNight996/dsh-memory-eternal) [![npm 30d 1,459](https://img.shields.io/static/v1?label=npm+30d&message=1%2C459&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-memory-eternal) [![最新发布 2026-08-31](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-31&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-memory-eternal)
<!-- END META -->

> **功能**：将 DSH 会话内容整理为本地 Markdown 知识卡，提供检索、审核和回收管理。

> **亮点**：[Q01](#research-q01) 将捕获、Markdown 存储与按需召回接入 DSH。[Q02](#research-q02) 提供新卡状态和回收流程。

> **主要限制**：[Q02](#research-q02) 直接追加保留旧卡批准状态，故审核不覆盖每次正文修改；同会话后台调度也出现待验证的漏记时序。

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
  - [Q01 · 会话末尾怎样产生可再次查阅的知识卡？](#detail-section-11)
  - [Q02 · 审核、追加与还原会怎样改变可召回内容？](#detail-section-12)
  - [Q03 · 本地 Markdown 和跨宿主设置会带来哪些成本和数据范围？](#detail-section-13)
  - [Q04 · 什么情况下比手工项目笔记有用，怎样测审核改善？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要多次查找旧项目决定的个人开发者希望将信息留在可独立编辑的本地库。

人工写项目 Markdown 或查阅原转录可保持明确选择；自动覆盖更多回合，也会扩大审阅及数据范围。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 自动捕获 | 把原文或提取内容转成 Markdown | 进程配额与配置约束，持续负载需校验 |
| 按需召回 | 提供相关卡片摘要 | 模型受提示决定何时调用，默认只查批准和当前库 |
| 审阅与恢复 | 管理新卡状态和删除 | 不是全部追加的审查门槛，恢复自动为批准 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 设置与系统提示 | 宿主必需 | 控制捕获与召回 | 无法装配相应组件 |
| 已配置的宿主模型 | 仅蒸馏时 | 提炼卡和比较近邻 | 无模型时可存原文，部分失败可能略过 |
| 本机可写知识库 | 必需 | 留存卡和审核状态 | 持久化会失败 |
| 独立服务或 MCP | 按场景 | 组织其它客户端 | 单宿主可不开 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 建立隔离知识库和简单样本 | 范围明确，无真实敏感记录 |
| 捕获与核验 | 宿主排队、用户核新卡和旧卡差异 | 正确证明保存与状态 |
| 查询退出 | 用户确认内容可查并保留备份 | 发现错误或范围不清时关闭相关接线 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 独立目录和宿主服务 | 整理隐私与配置 | 实际成本未知 |
| 持续 | 模型蒸馏、存储和索引读取 | 逐卡审核及查找复核 | 配额仅当前进程 |
| 恢复 | 需备份原始材料 | 确认独立服务关闭和卡片状态 | 恢复正文不是逐字回滚机制 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 跨会话资料 | 知识卡状态和检索接口 | 准确率及召回调用比例 |
| 审核和恢复 | 新卡进入待审，软删可恢复 | 已批准卡新增正文是否被人工有效监督 |
| 格式迁移 | 本机 Markdown | 其它宿主的实际同步质量 |

> **思考**：[Q02](#research-q02) 直接追加保留旧卡批准状态，故审核不覆盖每次正文修改；同会话后台调度也出现待验证的漏记时序。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将捕获、Markdown 存储与按需召回接入 DSH。[Q02](#research-q02) 提供新卡状态和回收流程。

[Q02](#research-q02) 审核状态、正文改变和异步队列需要独立看待。[Q03](#research-q03) 原文捕获无需蒸馏模型，但扩大保存文本范围。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 直接追加保留旧卡批准状态，故审核不覆盖每次正文修改；同会话后台调度也出现待验证的漏记时序。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先在隔离库验证新增与追加，若无法核对批准状态或资料缺失，保留独立 Markdown 作为依据。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认捕获、检索和候选审核；真实召回准确率、后台漏记时序和跨宿主权限未做验证。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、index.js、lib/capture.js、lib/vault.js、lib/web.js、package.json、src/client/index.tsx 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只核 DSH 真实接线、固定文件及关联库；跨宿主安装、外部接口接入和后端行为未运行。
- 下一步：使用小样会话比较原始事件、卡文本及状态，补测试同会话紧邻回合与宿主关闭。

**分析版本**

- **仓库**：[EternalNight996/dsh-memory-eternal](https://github.com/EternalNight996/dsh-memory-eternal)
- **版本号**：0.7.0（[固定提交 604c1aa](https://github.com/EternalNight996/dsh-memory-eternal/tree/604c1aa3dfac0c40e4b9e0a9ae0b85d9f7abe888)）
- **版本日期**：2026-08-31（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 设想为已批准卡新增独立待审更新，先对照是否降低错误注入而不拖慢项目查阅。

使用小样会话比较原始事件、卡文本及状态，补测试同会话紧邻回合与宿主关闭。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 3 | 336 | 264 | 53 | — |
| .md | source | 5 | 671 | — | — | 6050 |
| .js | source | 14 | 3651 | 2986 | 474 | — |
| .tsx | source | 1 | 2590 | 2426 | 91 | — |
| .jsx | source | 1 | 15 | 7 | 5 | — |
| .mjs | test | 3 | 521 | 459 | 19 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-03），可前往 [GitHub Issues](https://github.com/EternalNight996/dsh-memory-eternal/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 中哪些会话材料会成为可搜索的本地知识卡，审批、回收以及宿主外服务各适用哪些边界？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 会话末尾怎样产生可再次查阅的知识卡？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

需要跨会话复用项目决策、操作说明的个人开发者，可以把关键信息整理为本地 Markdown。固定宿主入口监听回合停止，读取新增事件，按会话去重排进后台 Promise 队列，不让收尾等待模型。捕获取回合摘要、检查最小长度与近 24 小时进程配额；未有 LLM 或关掉蒸馏时可存原文卡，蒸馏时取近邻提示后交给宿主模型，按模型结果创建或追加。和人工写项目 README 比，它让自动提取与搜索集中处理，条目质量与粒度仍需核对。

“自动召回”在实际入口里是一段系统提示指示模型在需要时调用 memory_recall，非每轮自动检索。工具只查当前选定库，对候选 Markdown 做词项匹配，并依配置回传摘要或摘录；关键词空或无可见卡时返回提示。关闭自动召回只移除提示，工具执行仍单独以插件 enabled 判定。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:141-155](https://github.com/EternalNight996/dsh-memory-eternal/blob/604c1aa3dfac0c40e4b9e0a9ae0b85d9f7abe888/index.js#L141-L155)

基于会话的增量合并和后台排队。

<details>
<summary>查看原文（15行）</summary>

```text
  const scheduleCapture = (agent, events, lastSeq) => {
    const cfg = settings.get() ?? {}
    if (!cfg.enabled || !cfg.autoCapture) return
    const sessionId = agent?.session?.id ?? agent?.id ?? 'unknown'
    const newEvents = sliceNewEvents(events, lastSeq)
    if (newEvents.length === 0) return
    const existing = pending.get(sessionId)
    if (existing) {
      // 连续轮次合并：把新事件接到待处理队列尾，一次 LLM 调用处理。
      pending.set(sessionId, [...existing, ...newEvents])
      return
    }
    pending.set(sessionId, newEvents)
    captureQueue = captureQueue.then(() => runCapture(agent, pending.get(sessionId) ?? newEvents))
  }
```

</details>

**依据 2 · 源码核查**：[index.js:167-189](https://github.com/EternalNight996/dsh-memory-eternal/blob/604c1aa3dfac0c40e4b9e0a9ae0b85d9f7abe888/index.js#L167-L189)

捕获门槛及原文卡分支。

<details>
<summary>查看原文（23行）</summary>

```text
  const runCapture = async (agent, events) => {
    try {
      const cfg = settings.get() ?? {}
      if (!cfg.enabled || !cfg.autoCapture) return
      const llm = ctx.get('llm')
      const text = extractLastTurn(events)
      if (text.length < (cfg.captureMinChars ?? 200)) return
      // 日配额：防止一次大扫荡烧光 token。
      if (!(await underDailyQuota(cfg.maxCardsPerDay))) return
      // 成本控制：distillEnabled=false 时不调 LLM，直接存原文卡（零蒸馏成本）
      const source = DSH_AGENT
      if (cfg.distillEnabled === false || !llm) {
        await captureCard(vaultDir(), {
          kind: 'content',
          title: text.replace(/\s+/g, ' ').slice(0, 40) || '未命名记录',
          tags: ['raw'],
          body: text,
          source,
          status: resolveAuditStatus(cfg, 'content', source || 'unknown'),
          submittedBy: source || 'unknown',
          severity: 'info',
          reason: 'AI 自动沉淀（原文卡）',
        }, { threshold: cfg.dedupThreshold })
```

</details>

**依据 3 · 源码核查**：[index.js:192-221](https://github.com/EternalNight996/dsh-memory-eternal/blob/604c1aa3dfac0c40e4b9e0a9ae0b85d9f7abe888/index.js#L192-L221)

用近邻启动蒸馏并处理生成结果。

<details>
<summary>查看原文（30行）</summary>

```text
      const route = await resolveRoute(llm)
      if (!route) return
      // 语义去重近邻：把已有卡片索引喂给模型，让模型决定新建 vs 追加。
      // 成本控制：dedupByLLM=false 时跳过喂 LLM 的近邻采样（纯词法去重兜底）。
      const draft = { title: '', body: text.slice(0, 400) }
      const neighbors = cfg.dedupByLLM === false ? [] : await pickNeighbors(vaultDir(), draft, 8)
      const result = await summarizeTurn(llm, route, text, { signal: AbortSignal.timeout(45000), existing: neighbors, maxTokens: cfg.captureMaxTokens ?? 900 })
      if (!result || result.save !== true) return
      if (result.append_to) {
        // 模型判定属于已有卡 → 追加更新记录，不新建（boujoy 语义）。
        await captureUpdate(vaultDir(), result.append_to, result.update, { threshold: cfg.dedupThreshold })
        return
      }
      const card = {
        kind: result.kind,
        title: result.title,
        tags: result.tags,
        body: result.body,
        source: DSH_AGENT,
        status: resolveAuditStatus(cfg, result.kind, DSH_AGENT),
        submittedBy: DSH_AGENT,
        severity: 'info',
        reason: 'AI 自动沉淀（蒸馏卡）',
      }
      const out = await captureCard(vaultDir(), card, { threshold: cfg.dedupThreshold })
      if (!out.ok && out.duplicate) {
        // 词法兜底：高度相似 → 追加更新记录而不是再建一张重复卡。
        await captureUpdate(vaultDir(), out.duplicate.path, `${result.title}：${result.body.slice(0, 400)}`, {
          threshold: cfg.dedupThreshold,
        })
```

</details>

**依据 4 · 源码核查**：[index.js:241-279](https://github.com/EternalNight996/dsh-memory-eternal/blob/604c1aa3dfac0c40e4b9e0a9ae0b85d9f7abe888/index.js#L241-L279)

实际回合订阅和工具使用提示。

<details>
<summary>查看原文（39行）</summary>

```text
  const lastSeqs = new Map() // sessionId -> last processed seq
  ctx.on('agent/turn-stopping', ({ agent }) => {
    const events = agent?.session?.events
    if (!Array.isArray(events)) return
    const sessionId = agent?.session?.id ?? agent?.id ?? 'unknown'
    const lastSeq = lastSeqs.get(sessionId) ?? 0
    scheduleCapture(agent, events, lastSeq)
    lastSeqs.set(sessionId, events.length ? events[events.length - 1].seq : lastSeq)
  })

  // -- 2. 自动召回：systemPrompt 分段 + memory_recall 工具 -----------------
  ctx.effect(() => {
    let disposeSection = null
    const refresh = (cfg) => {
      if (disposeSection) {
        const dispose = disposeSection
        disposeSection = null
        dispose()
      }
      if (!cfg || cfg.enabled === false || cfg.autoRecall !== true) return
      const text = [
        '你拥有一个本地「记忆核心」（Markdown 知识库，位于 ' + vaultDir() + '）。',
        '规则：',
        '1. 每轮对话结束后，值得长期复用的内容会被自动沉淀成知识卡，你无需询问用户、也无需手动保存。',
        '2. 当任务需要项目背景、历史决策、之前讨论过的方案或领域知识时，先调用 memory_recall 检索相关卡片，再作答。',
        '3. 若检索结果为空，就诚实说明当前记忆库没有相关内容，不要编造。',
        '4. 知识卡是普通 Markdown 文件，你可以用文件工具直接读写它。',
      ].join('\n')
      disposeSection = ctx.systemPrompt.section({
        name: 'memory-eternal: auto-recall',
        order: 600,
        text,
      })
    }
    refresh(settings.get())
    const unwatch = settings.watch(refresh)
    return () => {
      if (typeof unwatch === 'function') unwatch()
      if (disposeSection) disposeSection()
```

</details>

**依据 5 · 源码核查**：[index.js:299-319](https://github.com/EternalNight996/dsh-memory-eternal/blob/604c1aa3dfac0c40e4b9e0a9ae0b85d9f7abe888/index.js#L299-L319)

只查当前库并返回限量摘要。

<details>
<summary>查看原文（21行）</summary>

```text
      async execute(args) {
        const cfg = settings.get() ?? {}
        if (!cfg.enabled) return '（记忆核心已禁用）'
        const query = String(args.query || '').trim()
        if (!query) return '（未提供检索词）'
        const cfg2 = settings.get() ?? {}
        const defLimit = Number(cfg2.recallLimit) || 5
        const defLen = Number(cfg2.recallSummaryLen) || 130
        const includeBody = cfg2.recallIncludeBody === true
        const limit = Math.min(Math.max(Number(args.limit) || defLimit, 1), 20)
        const hits = await search(vaultDir(), query, { limit, minScore: 2 })
        if (hits.length === 0) return `记忆库中没有与「${query}」相关的内容。`
        const lines = hits.map((h, i) => {
          const tags = h.tags.length ? ` [${h.tags.join(', ')}]` : ''
          const snippet = String(includeBody ? h.summary : h.summary || '')
            .replace(/\s+/g, ' ').trim().slice(0, defLen)
          const body = includeBody ? `\n${String(h.excerpt || '')}` : ''
          return `### ${i + 1}. ${h.title}${tags}\n路径：${h.path}\n${snippet}${body}`
        })
        return `从记忆核心检索到 ${hits.length} 条相关卡片：\n\n${lines.join('\n\n')}`
      },
```

</details>

**依据 6 · 源码核查**：[lib/vault.js:448-470](https://github.com/EternalNight996/dsh-memory-eternal/blob/604c1aa3dfac0c40e4b9e0a9ae0b85d9f7abe888/lib/vault.js#L448-L470)

实际读卡并按词项和可选相似度打分。

<details>
<summary>查看原文（23行）</summary>

```text
export async function search(root, query, { limit = 30, minScore = 0, semantic = false } = {}) {
  const q = String(query || '').trim()
  if (!q) return []
  const cards = await listCards(root)
  const wanted = queryTerms(q)
  const out = []
  for (const card of cards) {
    let text
    try {
      text = await fs.readFile(path.join(root, card.path), 'utf8')
    } catch {
      continue
    }
    const haystack = `${card.path}\n${card.title}\n${text}`.toLowerCase()
    let score = 0
    if (haystack.includes(q.toLowerCase())) score = 3
    for (const term of wanted) {
      if (haystack.includes(term.toLowerCase())) score += 1
    }
    // 本地语义加分：Jaccard bigram 相似度（无 embedding 依赖），覆盖「同义改写/片段命中」
    if (semantic) score += Math.round(textSimilarity(q, `${card.title} ${card.summary}`) * 6)
    if (score > 0 && score >= minScore) {
      out.push({ ...card, score })
```

</details>

#### 缺口

- 模型选择调用 recall 的频率和跨会话命中率未验
  **影响**：无法推断其能自动回答项目问题
  **进一步探讨**：在隔离库由独立会话查找三条固定决策，对照人工全文检索

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 审核、追加与还原会怎样改变可召回内容？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

初始捕获通常以 pending 新建，免审规则可直接设为 approved。检索的默认列表只包含 approved，审核 API 明确更新新卡状态。关键例外是重复或模型建议合并时直接用 captureUpdate 追加老卡，该路径保留原 frontmatter 状态。因此追加到已批准卡的正文并未重新进入待审流程，后续搜索可能立即读入更新。恢复软删卡也统一置 approved，不回到删除前的待审或驳回状态。软删有时间字段，定时清理可永久移除超保留期记录。工作台的审核按钮不能据此视为所有记忆更新的持久批准边界。

还有一处后台覆盖边界。回合捕获先推进每会话 seq；同一会话运行中的任务已拿到一份 events 参数，如果此时新增事件被合并到 Map 的另一数组，原任务收尾无条件删除这一项。该时序可造成没有第二次队列任务消费新数组，尚未运行复现。并行后台或长模型任务不宜假定所有重要回合均落盘。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:141-164](https://github.com/EternalNight996/dsh-memory-eternal/blob/604c1aa3dfac0c40e4b9e0a9ae0b85d9f7abe888/index.js#L141-L164)

新卡审核状态和同会话队列的合并。

<details>
<summary>查看原文（24行）</summary>

```text
  const scheduleCapture = (agent, events, lastSeq) => {
    const cfg = settings.get() ?? {}
    if (!cfg.enabled || !cfg.autoCapture) return
    const sessionId = agent?.session?.id ?? agent?.id ?? 'unknown'
    const newEvents = sliceNewEvents(events, lastSeq)
    if (newEvents.length === 0) return
    const existing = pending.get(sessionId)
    if (existing) {
      // 连续轮次合并：把新事件接到待处理队列尾，一次 LLM 调用处理。
      pending.set(sessionId, [...existing, ...newEvents])
      return
    }
    pending.set(sessionId, newEvents)
    captureQueue = captureQueue.then(() => runCapture(agent, pending.get(sessionId) ?? newEvents))
  }

  // 自动审核：根据配置决定新卡 status（免审→approved，否则 pending）
  const resolveAuditStatus = (cfg, kind, submittedBy) => {
    if (cfg.auditMode === 'none') return 'approved'
    const agents = Array.isArray(cfg.auditExemptAgents) ? cfg.auditExemptAgents : []
    const kinds = Array.isArray(cfg.auditExemptKinds) ? cfg.auditExemptKinds : []
    if (agents.includes('__all__') || agents.includes(submittedBy)) return 'approved'
    if (kinds.includes('__all__') || kinds.includes(kind)) return 'approved'
    return 'pending'
```

</details>

**依据 2 · 源码核查**：[index.js:194-228](https://github.com/EternalNight996/dsh-memory-eternal/blob/604c1aa3dfac0c40e4b9e0a9ae0b85d9f7abe888/index.js#L194-L228)

直接追加；任务收尾无条件删除聚合键。

<details>
<summary>查看原文（35行）</summary>

```text
      // 语义去重近邻：把已有卡片索引喂给模型，让模型决定新建 vs 追加。
      // 成本控制：dedupByLLM=false 时跳过喂 LLM 的近邻采样（纯词法去重兜底）。
      const draft = { title: '', body: text.slice(0, 400) }
      const neighbors = cfg.dedupByLLM === false ? [] : await pickNeighbors(vaultDir(), draft, 8)
      const result = await summarizeTurn(llm, route, text, { signal: AbortSignal.timeout(45000), existing: neighbors, maxTokens: cfg.captureMaxTokens ?? 900 })
      if (!result || result.save !== true) return
      if (result.append_to) {
        // 模型判定属于已有卡 → 追加更新记录，不新建（boujoy 语义）。
        await captureUpdate(vaultDir(), result.append_to, result.update, { threshold: cfg.dedupThreshold })
        return
      }
      const card = {
        kind: result.kind,
        title: result.title,
        tags: result.tags,
        body: result.body,
        source: DSH_AGENT,
        status: resolveAuditStatus(cfg, result.kind, DSH_AGENT),
        submittedBy: DSH_AGENT,
        severity: 'info',
        reason: 'AI 自动沉淀（蒸馏卡）',
      }
      const out = await captureCard(vaultDir(), card, { threshold: cfg.dedupThreshold })
      if (!out.ok && out.duplicate) {
        // 词法兜底：高度相似 → 追加更新记录而不是再建一张重复卡。
        await captureUpdate(vaultDir(), out.duplicate.path, `${result.title}：${result.body.slice(0, 400)}`, {
          threshold: cfg.dedupThreshold,
        })
      }
    } catch (error) {
      console.error('[memory-eternal] capture failed:', error)
    } finally {
      const sessionId = agent?.session?.id ?? agent?.id ?? 'unknown'
      pending.delete(sessionId)
    }
```

</details>

**依据 3 · 源码核查**：[index.js:241-249](https://github.com/EternalNight996/dsh-memory-eternal/blob/604c1aa3dfac0c40e4b9e0a9ae0b85d9f7abe888/index.js#L241-L249)

收尾同步推进增量序列。

```text
  const lastSeqs = new Map() // sessionId -> last processed seq
  ctx.on('agent/turn-stopping', ({ agent }) => {
    const events = agent?.session?.events
    if (!Array.isArray(events)) return
    const sessionId = agent?.session?.id ?? agent?.id ?? 'unknown'
    const lastSeq = lastSeqs.get(sessionId) ?? 0
    scheduleCapture(agent, events, lastSeq)
    lastSeqs.set(sessionId, events.length ? events[events.length - 1].seq : lastSeq)
  })
```

**依据 4 · 源码核查**：[lib/capture.js:120-129](https://github.com/EternalNight996/dsh-memory-eternal/blob/604c1aa3dfac0c40e4b9e0a9ae0b85d9f7abe888/lib/capture.js#L120-L129)

捕获直接调 vault append。

<details>
<summary>查看原文（10行）</summary>

```text
/** 写卡（带目录级去重守卫），命中返回 duplicate 而非写卡。 */
export async function captureCard(root, card, opts = {}) {
  const threshold = opts.threshold ?? DEDUP_THRESHOLD
  return writeCard(root, card, { threshold, dedup: true })
}

/** 追加更新记录（去重命中时）。 */
export async function captureUpdate(root, rel, text, opts = {}) {
  return appendUpdate(root, rel, text, { threshold: opts.threshold ?? DEDUP_THRESHOLD })
}
```

</details>

**依据 5 · 源码核查**：[lib/vault.js:150-165](https://github.com/EternalNight996/dsh-memory-eternal/blob/604c1aa3dfac0c40e4b9e0a9ae0b85d9f7abe888/lib/vault.js#L150-L165)

默认列出已批准卡。

<details>
<summary>查看原文（16行）</summary>

```text
export async function listCards(root, { status } = {}) {
  // 默认 status=['approved']（主库视图/统计/检索只用已批卡）；audit/recycle 显式传 ['pending','rejected'] / ['deleted']
  const want = status ?? ['approved']
  const cards = []
  const files = await walkAll(root)
  for (const rel of files) {
    try {
      const full = path.join(root, rel)
      const text = await fs.readFile(full, 'utf8')
      const { meta, body, summary } = parseCard(text)
      const stat = await fs.stat(full)
      const s = meta.status || 'approved'
      if (want && !want.includes(s)) continue
      const topDir = rel.split('/')[0]
      cards.push({
        path: rel,
```

</details>

**依据 6 · 源码核查**：[lib/vault.js:411-439](https://github.com/EternalNight996/dsh-memory-eternal/blob/604c1aa3dfac0c40e4b9e0a9ae0b85d9f7abe888/lib/vault.js#L411-L439)

追加保存旧状态并写入新增部分。

<details>
<summary>查看原文（29行）</summary>

```text
/** 向已存在的卡追加「更新记录」段（去重命中时的正确动作，移植 boujoy 语义）。 */
export async function appendUpdate(root, rel, updateText, { threshold = 0.62 } = {}) {
  const target = resolveInside(root, rel)
  if (!target) throw new Error('路径越界')
  const existing = await fs.readFile(target, 'utf8')
  const { meta, body } = parseCard(existing)
  const now = new Date().toISOString()
  const updated = [
    '---',
    `formatVersion: 1`,
    `kind: ${meta.kind || 'knowledge'}`,
    `title: ${yamlString(meta.title)}`,
    `tags: [${(meta.tags || []).map((t) => yamlString(t)).join(', ')}]`,
    `created: ${meta.created || now}`,
    `updated: ${now}`,
    `status: ${meta.status || 'pending'}`,
    ...(meta.submittedBy ? [`submittedBy: ${yamlString(meta.submittedBy)}`] : []),
    ...(meta.severity ? [`severity: ${meta.severity}`] : []),
    ...(meta.reason ? [`reason: ${yamlString(meta.reason)}`] : []),
    ...(meta.source ? [`source: ${meta.source}`] : []),
    ...(meta.deletedAt ? [`deletedAt: ${meta.deletedAt}`] : []),
    '---',
    '',
    body.trim(),
    '',
    '## 更新记录',
    '',
    `- ${now.slice(0, 10)}：${updateText.trim()}`,
    '',
```

</details>

**依据 7 · 源码核查**：[lib/vault.js:308-334](https://github.com/EternalNight996/dsh-memory-eternal/blob/604c1aa3dfac0c40e4b9e0a9ae0b85d9f7abe888/lib/vault.js#L308-L334)

软删除后恢复为已批准。

<details>
<summary>查看原文（27行）</summary>

```text
/** 恢复软删卡：status=approved，清除 deletedAt。 */
export async function restoreCard(root, rel) {
  const target = resolveInside(root, rel)
  if (!target) throw new Error('路径越界')
  const text = await fs.readFile(target, 'utf8')
  const { meta, body } = parseCard(text)
  const now = new Date().toISOString()
  const rewritten = [
    '---',
    `formatVersion: 1`,
    `kind: ${meta.kind || 'knowledge'}`,
    `title: ${yamlString(meta.title)}`,
    `tags: [${(meta.tags || []).map((t) => yamlString(t)).join(', ')}]`,
    `created: ${meta.created || now}`,
    `updated: ${now}`,
    `status: approved`,
    ...(meta.submittedBy ? [`submittedBy: ${yamlString(meta.submittedBy)}`] : []),
    ...(meta.severity ? [`severity: ${meta.severity}`] : []),
    ...(meta.reason ? [`reason: ${yamlString(meta.reason)}`] : []),
    ...(meta.source ? [`source: ${meta.source}`] : []),
    '---',
    '',
    body.trim(),
    '',
  ].join('\n')
  await fs.writeFile(target, rewritten, 'utf8')
  return { ok: true, restored: true }
```

</details>

**依据 8 · 源码核查**：[index.js:334-340](https://github.com/EternalNight996/dsh-memory-eternal/blob/604c1aa3dfac0c40e4b9e0a9ae0b85d9f7abe888/index.js#L334-L340)

定时触发回收过期清理。

```text
  // 回收站清理：每 30 分钟永久删除超过保留期（默认 30 天）的软删卡。
  const purgeTimer = setInterval(() => {
    const cfg = settings.get() ?? {}
    const days = Number(cfg.recycleRetentionDays) || 30
    import('./lib/vault.js').then((v) => v.purgeExpired(vaultDir(), days)).catch(() => {})
  }, 30 * 60 * 1000)
  ctx.effect(() => () => clearInterval(purgeTimer), 'memory-eternal: recycle purge timer')
```

#### 缺口

- 后台覆盖时序和旧卡追加在真实并发下缺少测试
  **影响**：影响是否能作为高可靠项目记录
  **进一步探讨**：用同一会话两个紧邻回合与旧批准卡做固定样例，核对文件及检索状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 本地 Markdown 和跨宿主设置会带来哪些成本和数据范围？

**研究主题**：依赖、兼容与流程、效果与总成本、缺陷与关键质疑

#### 完整回答

DSH 需要设置和系统提示服务，启用搜索及管理页还依赖工具或 Web 入口。默认知识卡是本机可读 Markdown；原文模式没有额外蒸馏调用，但保留更多对话文字；蒸馏模式会经宿主模型发送回合及候选摘要，实际费用看服务和用量。日配额为进程内尝试计数，不能当成跨重启或跨工具的总账。独立 Web 进程默认回环地址，复用 API，并读取共享配置文件，设置同步写失败时没有显式回执；自定义部署需要独立确认访问控制和数据范围。

可选 MCP 接线和进程保活有独立开关，README 的多宿主用法不能推出都由一个卸载动作撤销。退出时应停掉对应的可选 Web 进程和 MCP 接入，保留有价值的卡，分别检查共享设置和宿主外配置。Markdown 只改变存储可移植性，无法自动证明敏感内容不出现在卡片、模型输入或其它客户端。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:32-39](https://github.com/EternalNight996/dsh-memory-eternal/blob/604c1aa3dfac0c40e4b9e0a9ae0b85d9f7abe888/index.js#L32-L39)

宿主声明与默认启用。

```text
export const name = 'memory-eternal'
export const inject = ['systemPrompt', 'settings']

export const Config = z.object({
  enabled: z.boolean().default(true),
  autoCapture: z.boolean().default(true),
  autoRecall: z.boolean().default(true),
  vaultDir: z.string().default(''),
```

**依据 2 · 源码核查**：[index.js:127-135](https://github.com/EternalNight996/dsh-memory-eternal/blob/604c1aa3dfac0c40e4b9e0a9ae0b85d9f7abe888/index.js#L127-L135)

共享配置的同步写入与静默失败。

```text
  // 把完整配置写入共享文件，使独立 web / MCP hook 捕获与 DSH 设置同步（不同步修复）。
  const syncConfigFile = async () => {
    try {
      const cfg = settings.get() ?? {}
      const { configFilePath } = await import('./lib/capture-run.js')
      await (await import('node:fs')).promises.writeFile(configFilePath(process.env), JSON.stringify(cfg, null, 2), 'utf8')
    } catch { /* 静默 */ }
  }
  syncConfigFile()
```

**依据 3 · 源码核查**：[index.js:192-211](https://github.com/EternalNight996/dsh-memory-eternal/blob/604c1aa3dfac0c40e4b9e0a9ae0b85d9f7abe888/index.js#L192-L211)

送往宿主模型的文字及近邻。

<details>
<summary>查看原文（20行）</summary>

```text
      const route = await resolveRoute(llm)
      if (!route) return
      // 语义去重近邻：把已有卡片索引喂给模型，让模型决定新建 vs 追加。
      // 成本控制：dedupByLLM=false 时跳过喂 LLM 的近邻采样（纯词法去重兜底）。
      const draft = { title: '', body: text.slice(0, 400) }
      const neighbors = cfg.dedupByLLM === false ? [] : await pickNeighbors(vaultDir(), draft, 8)
      const result = await summarizeTurn(llm, route, text, { signal: AbortSignal.timeout(45000), existing: neighbors, maxTokens: cfg.captureMaxTokens ?? 900 })
      if (!result || result.save !== true) return
      if (result.append_to) {
        // 模型判定属于已有卡 → 追加更新记录，不新建（boujoy 语义）。
        await captureUpdate(vaultDir(), result.append_to, result.update, { threshold: cfg.dedupThreshold })
        return
      }
      const card = {
        kind: result.kind,
        title: result.title,
        tags: result.tags,
        body: result.body,
        source: DSH_AGENT,
        status: resolveAuditStatus(cfg, result.kind, DSH_AGENT),
```

</details>

**依据 4 · 源码核查**：[index.js:231-238](https://github.com/EternalNight996/dsh-memory-eternal/blob/604c1aa3dfac0c40e4b9e0a9ae0b85d9f7abe888/index.js#L231-L238)

滚动配额按当前进程保存。

```text
  const lastDayStamps = []
  const underDailyQuota = async (max) => {
    const now = Date.now()
    const dayStart = now - 86400000
    while (lastDayStamps.length && lastDayStamps[0] < dayStart) lastDayStamps.shift()
    if (lastDayStamps.length >= (max ?? 60)) return false
    lastDayStamps.push(now)
    return true
```

**依据 5 · 源码核查**：[lib/web.js:28-44](https://github.com/EternalNight996/dsh-memory-eternal/blob/604c1aa3dfac0c40e4b9e0a9ae0b85d9f7abe888/lib/web.js#L28-L44)

独立 Web 的回环默认和共享 API。

<details>
<summary>查看原文（17行）</summary>

```text
export function startWebServer({ port = DEFAULT_WEB_PORT, vaultRoot = defaultVaultDir(), host = '127.0.0.1' } = {}) {
  const handleApi = createApi({
    vaultDir: () => vaultRoot,
    vaultRoots: () => [{ name: '', root: vaultRoot }],
    // 读 DSH 写入的共享配置文件 → web 端与 DSH 设置同步（不同步修复）
    getSettings: () => { try { return JSON.parse(readFileSync(configFilePath(process.env), 'utf8')) } catch { return {} } },
    getDshInfo: () => ({ name: 'deepseek-harness', label: 'DeepSeek Harness（当前宿主）', installed: true, memoryRecallTool: true, autoCapture: true, autoRecall: true, vaultDir: vaultRoot, version: VERSION }),
  })

  const server = http.createServer(async (req, res) => {
    try {
      const url = new URL(req.url, 'http://localhost')
      const p = url.pathname
      if (p.startsWith(API_PREFIX)) return await handleApi(req, res)
      if (req.method !== 'GET' && req.method !== 'HEAD') {
        res.writeHead(405, { 'Content-Type': 'application/json' })
        return res.end(JSON.stringify({ ok: false, error: 'method not allowed' }))
```

</details>

**依据 6 · 源码核查**：[index.js:476-501](https://github.com/EternalNight996/dsh-memory-eternal/blob/604c1aa3dfac0c40e4b9e0a9ae0b85d9f7abe888/index.js#L476-L501)

可选外部 MCP 配置与常驻服务。

<details>
<summary>查看原文（26行）</summary>

```text
  // -- 4. 多宿主常驻：MCP 挂载 + web server 保活（按设置项分层） -----------------
  // 全部后台异步、静默失败：插件激活不能被外部环境问题卡住。
  let intervalTimer = null
  let watchdogProc = null
  ctx.effect(() => {
    const cfg0 = settings.get() ?? {}
    if (cfg0.enabled === false) return () => {}

    // (1) MCP 自动挂载：默认关闭；只有用户显式开启才动外部配置。
    if (cfg0.autoMcpSetup === true && process.env.MEMORY_ETERNAL_SKIP_AUTO !== '1') {
      import('./lib/setup.js')
        .then((m) => m.runSetup({ log: () => {} }))
        .catch(() => {})
    }

    // (2) web server：根据 autoWeb + autoWebMode 决策
    const mode = cfg0.autoWebMode || 'init'
    const port = Number(cfg0.webPort) || 7999
    const ensureOpts = { port, vaultRoot: vaultDir() }
    const ensureWeb = () => import('./lib/web.js')
      .then((m) => m.ensureWebServer(ensureOpts))
      .then((info) => { refreshWebInfo(info); return info })
      .catch((error) => console.error('[memory-eternal] web server failed:', error?.message || error))

    if (cfg0.autoWeb === true) {
      if (mode === 'manual') {
```

</details>

**依据 7 · 作者声明**：[README.md:139-156](https://github.com/EternalNight996/dsh-memory-eternal/blob/604c1aa3dfac0c40e4b9e0a9ae0b85d9f7abe888/README.md#L139-L156)

作者给出配置和费用条件。

<details>
<summary>查看原文（18行）</summary>

```text
### 一、最常用

| 配置项 | 默认 | 大白话说明 |
|---|---|---|
| 自动沉淀 | 开 | 每轮聊完自动把有用的内容存成知识卡 |
| 自动召回 | 开 | AI 需要历史时自动帮你查记忆 |
| 记忆库目录 | `~/.dsh/memory-vault` | 记忆存哪，纯 Markdown 可 git 管理 |

### 二、省钱包（重要）

| 配置项 | 默认 | 大白话说明 |
|---|---|---|
| **蒸馏知识卡** | 开 | 把对话**压缩**成精炼知识卡（要调 AI，花钱）。**关掉 = 存原文**，一分钱不花 |
| **语义去重喂 AI** | 开 | 判断新内容是不是重复（要调 AI）。**关掉 = 用简单去重**，省一次 AI 调用 |
| 蒸馏输出上限 | 900 | 压缩一次最多写多少字，越大越准越费钱 |
| 召回相关性阈值 | 2 | 检索要「多像」才返回，越大越准但漏得越多（越省） |
| 捕获最小长度 | 200 | 对话太短不存，避免闲聊浪费 |
| 日配额 | 60 | 一天最多存几张，防 AI 烧钱 |
```

</details>

#### 缺口

- 后台访问控制、模型实际费用及服务卸载未验证
  **影响**：生产数据不能以默认设置直接导入
  **进一步探讨**：先用非敏感隔离库核对请求字段、日志及拓扑

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么情况下比手工项目笔记有用，怎样测审核改善？

**研究主题**：采用判断、新假设与验证

#### 完整回答

适合确实经常重复查询旧决策的个人，先用独立库和几条无敏感信息的假设样本。分别检查新卡 pending 后批准才出现在搜索、追加到旧卡的状态、删除和还原是否符合预期。模型调用前核对自动捕获、是否保存全文与是否需要外部 Web 或 MCP。若旧卡无需确认就发生新改写，或同会话后台遗漏影响项目连续性，继续使用已有的可核 Markdown 和记账流程。一个可验证的增量是把追加建议保存成等待审核的变更，批准后才进入老卡摘要。比较原自动追加和待审变更在同样案例中的错误注入率、人工处理及检索可用性；若已有操作规程足以避免错误，且等待明显拖慢查找，则不该直接把这项改动定为收益。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:194-221](https://github.com/EternalNight996/dsh-memory-eternal/blob/604c1aa3dfac0c40e4b9e0a9ae0b85d9f7abe888/index.js#L194-L221)

现有直接追加给出实验基线。

<details>
<summary>查看原文（28行）</summary>

```text
      // 语义去重近邻：把已有卡片索引喂给模型，让模型决定新建 vs 追加。
      // 成本控制：dedupByLLM=false 时跳过喂 LLM 的近邻采样（纯词法去重兜底）。
      const draft = { title: '', body: text.slice(0, 400) }
      const neighbors = cfg.dedupByLLM === false ? [] : await pickNeighbors(vaultDir(), draft, 8)
      const result = await summarizeTurn(llm, route, text, { signal: AbortSignal.timeout(45000), existing: neighbors, maxTokens: cfg.captureMaxTokens ?? 900 })
      if (!result || result.save !== true) return
      if (result.append_to) {
        // 模型判定属于已有卡 → 追加更新记录，不新建（boujoy 语义）。
        await captureUpdate(vaultDir(), result.append_to, result.update, { threshold: cfg.dedupThreshold })
        return
      }
      const card = {
        kind: result.kind,
        title: result.title,
        tags: result.tags,
        body: result.body,
        source: DSH_AGENT,
        status: resolveAuditStatus(cfg, result.kind, DSH_AGENT),
        submittedBy: DSH_AGENT,
        severity: 'info',
        reason: 'AI 自动沉淀（蒸馏卡）',
      }
      const out = await captureCard(vaultDir(), card, { threshold: cfg.dedupThreshold })
      if (!out.ok && out.duplicate) {
        // 词法兜底：高度相似 → 追加更新记录而不是再建一张重复卡。
        await captureUpdate(vaultDir(), out.duplicate.path, `${result.title}：${result.body.slice(0, 400)}`, {
          threshold: cfg.dedupThreshold,
        })
```

</details>

**依据 2 · 源码核查**：[lib/vault.js:411-439](https://github.com/EternalNight996/dsh-memory-eternal/blob/604c1aa3dfac0c40e4b9e0a9ae0b85d9f7abe888/lib/vault.js#L411-L439)

已批准状态可能延续到新增正文。

<details>
<summary>查看原文（29行）</summary>

```text
/** 向已存在的卡追加「更新记录」段（去重命中时的正确动作，移植 boujoy 语义）。 */
export async function appendUpdate(root, rel, updateText, { threshold = 0.62 } = {}) {
  const target = resolveInside(root, rel)
  if (!target) throw new Error('路径越界')
  const existing = await fs.readFile(target, 'utf8')
  const { meta, body } = parseCard(existing)
  const now = new Date().toISOString()
  const updated = [
    '---',
    `formatVersion: 1`,
    `kind: ${meta.kind || 'knowledge'}`,
    `title: ${yamlString(meta.title)}`,
    `tags: [${(meta.tags || []).map((t) => yamlString(t)).join(', ')}]`,
    `created: ${meta.created || now}`,
    `updated: ${now}`,
    `status: ${meta.status || 'pending'}`,
    ...(meta.submittedBy ? [`submittedBy: ${yamlString(meta.submittedBy)}`] : []),
    ...(meta.severity ? [`severity: ${meta.severity}`] : []),
    ...(meta.reason ? [`reason: ${yamlString(meta.reason)}`] : []),
    ...(meta.source ? [`source: ${meta.source}`] : []),
    ...(meta.deletedAt ? [`deletedAt: ${meta.deletedAt}`] : []),
    '---',
    '',
    body.trim(),
    '',
    '## 更新记录',
    '',
    `- ${now.slice(0, 10)}：${updateText.trim()}`,
    '',
```

</details>

**依据 3 · 源码核查**：[lib/vault.js:150-165](https://github.com/EternalNight996/dsh-memory-eternal/blob/604c1aa3dfac0c40e4b9e0a9ae0b85d9f7abe888/lib/vault.js#L150-L165)

检索可见性依托卡状态。

<details>
<summary>查看原文（16行）</summary>

```text
export async function listCards(root, { status } = {}) {
  // 默认 status=['approved']（主库视图/统计/检索只用已批卡）；audit/recycle 显式传 ['pending','rejected'] / ['deleted']
  const want = status ?? ['approved']
  const cards = []
  const files = await walkAll(root)
  for (const rel of files) {
    try {
      const full = path.join(root, rel)
      const text = await fs.readFile(full, 'utf8')
      const { meta, body, summary } = parseCard(text)
      const stat = await fs.stat(full)
      const s = meta.status || 'approved'
      if (want && !want.includes(s)) continue
      const topDir = rel.split('/')[0]
      cards.push({
        path: rel,
```

</details>

#### 缺口

- 审查成本与项目查询准确率未测
  **影响**：当前建议仅围绕观察
  **进一步探讨**：用固定历史记录和对照搜索任务测漏记和错误答案

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
