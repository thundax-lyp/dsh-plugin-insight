# Memory Eternal

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[594ad53](https://github.com/EternalNight996/memory-eternal/tree/594ad538f45d2c3695eaa3e55bb5ff453e22fbde)

<!-- BEGIN META -->
[![GitHub ★ 234](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=234&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/EternalNight996/memory-eternal) [![npm 30d 625](https://img.shields.io/static/v1?label=npm+30d&message=625&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@mengbot/mem) [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@mengbot/mem)
<!-- END META -->

> **功能**：从 DSH 对话整理本地知识卡，并在后续会话按需召回或注入批准的核心卡。

> **亮点**：把跨会话决策变成可检索条目。当前 FTS5 使用加权候选并对正文提供匹配片段，见 [Q01](#research-q01)、[Q02](#research-q02)。

> **主要限制**：知识卡留在本地的事实与蒸馏模型输入是两条路径。待审核不会阻止已发请求，批准的核心卡另走提示输入，见 [Q03](#research-q03)。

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
  - [Q01 · 什么任务适合主动召回而不是人工提取？](#detail-section-11)
  - [Q02 · 当前检索如何给正文证据并回退？](#detail-section-12)
  - [Q03 · 本地库、后台请求与批准是什么关系？](#detail-section-13)
  - [Q04 · 首次和持续使用要承担什么？](#detail-section-14)
  - [Q05 · 如何判断值得保留？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：长期维护开发项目，要在新会话找回多次讨论过的设计选择及其理由。

把已核实决策写入项目说明并在新会话手工引用。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 检索 | 从预期库读知识卡 | 可指定其他库需复核范围 | 
 | 蒸馏 | 处理会话文本并形成候选 | 会调用配置的模型 | 
 | 核心注入 | 将核心卡进入系统提示 | 有独立开关和审核条件 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 兼容 DSH、Node 和 SQLite | 必要 | 宿主入口与索引 | 工具或检索失败 | 
 | 本地库与文件权限 | 必要 | 记录、检索和人工核查 | 无法写读 | 
 | 宿主 LLM 与可选向量后端 | 按功能 | 蒸馏与语义召回 | 采用时核对路由和范围 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 准备 | 留存项目说明，选择独立无敏记忆库 | 核对工作区与开关 | 
 | 查找 | 主动查询一条人工批准的决策 | 能复核命中正文片段与库 | 
 | 退出 | 关闭自动采集、自动召回和核心注入，查实际回退 | 历史卡和外部模型留存另核 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 测试 profile 和磁盘 | 确认作用域、路由与开关 | 实际安装耗时未知 | 
 | 持续 | 可选蒸馏和向量服务 | 核对候选、误命中与审核 | 模型请求数与人工时间待实测 | 
 | 恢复 | 独立项目说明与备份 | 复查历史数据和开关 | 已发送文本与历史模型上下文另核 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 主动召回 | 提供候选、得分和正文片段 | 实际回忆质量 | 
 | 自动沉淀 | 异步路由与阈值 | 隐私与计算成本 | 
 | 核心提示 | 有独立开关和审核规则 | 宿主上下文留存 |

> **思考**：知识卡留在本地的事实与蒸馏模型输入是两条路径。待审核不会阻止已发请求，批准的核心卡另走提示输入，见 [Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把跨会话决策变成可检索条目。当前 FTS5 使用加权候选并对正文提供匹配片段，见 [Q01](#research-q01)、[Q02](#research-q02)。

将收集、模型处理、待审及召回分开检查。候选搜索有索引和较旧退路。

<a id="detail-section-5"></a>

### 1.4 主要限制

知识卡留在本地的事实与蒸馏模型输入是两条路径。待审核不会阻止已发请求，批准的核心卡另走提示输入，见 [Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

在独立测试库关闭自动采集、自动召回提示和核心卡注入，保持插件总开关开启，再做一次已核查决策的主动召回。[Q05](#research-q05) 未确认工作区、模型去向或核心卡是否进入提示时退回人工项目说明。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查固定宿主接线、检索、自动采集和核心注入，未调用模型、向量服务或宿主。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、index.js、lib/capture.js、lib/search-index.js、lib/vault.js、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：检查固定根宿主与记忆流程，限本地检索与模型输入边界。
- 下一步：在获授权独立 profile 比较手工与主动检索，并复核关闭开关后的新请求。

**分析版本**

- **仓库**：[EternalNight996/memory-eternal](https://github.com/EternalNight996/memory-eternal)
- **版本号**：0.57.0-beta.4（[固定提交 594ad53](https://github.com/EternalNight996/memory-eternal/tree/594ad538f45d2c3695eaa3e55bb5ff453e22fbde)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

比较手工说明与主动检索在预定义决策任务中的正确引用、漏召和跨库错用，见 [Q05](#research-q05)。

在获授权独立 profile 比较手工与主动检索，并复核关闭开关后的新请求。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 46 | 8025 | 6570 | 1088 | — |
| .md | source | 55 | 7503 | — | — | 173663 |
| .js | source | 96 | 86484 | 74093 | 17092 | — |
| .jsx | source | 3 | 443 | 357 | 61 | — |
| .tsx | source | 2 | 20523 | 16494 | 4189 | — |
| .mjs | test | 175 | 21114 | 17421 | 2110 | — |
| .mjs | example | 1 | 162 | 134 | 20 | — |

</details>

**活跃度**

[![Issue 未关闭 11](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=11&color=737b86&logo=github)](https://github.com/EternalNight996/memory-eternal/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 14](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=14&color=737b86&logo=github)](https://github.com/EternalNight996/memory-eternal/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=6&color=737b86&logo=github)](https://github.com/EternalNight996/memory-eternal/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：维护者能否在独立项目记忆库复用已核查的决策，并控制自动采集和模型传输？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 什么任务适合主动召回而不是人工提取？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

开发者在同一工作区继续既有设计时可直接查本地记忆。工具从当前会话解析工作区并选库，显式范围还可跨库；默认查当前激活库，摘要不附库标签。显式范围选定单库或多库时才给命中附库标签，正文片段仅在 recallIncludeBody 为 true 时返回。比人工复制多一个直接定位，跨库或漏命中仍应对照项目原始文件。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:1651-1674](https://github.com/EternalNight996/memory-eternal/blob/594ad538f45d2c3695eaa3e55bb5ff453e22fbde/index.js#L1651-L1674)

读取当前工作区、正文开关、默认范围及显式范围起点。

<details>
<summary>查看原文（24行）</summary>

```text
      async execute(args, exec) {
        const cfg = settings.get() ?? {}
        if (!cfg.enabled) return '（记忆核心已禁用）'
        const query = String(args.query || '').trim()
        if (!query) return '（未提供检索词）'
        const workspace = sessionWorkspace(exec && exec.agent)
        const cfg2 = settings.get() ?? {}
        const defLimit = Number(cfg2.recallLimit) || 5
        const defLen = Number(cfg2.recallSummaryLen) || 130
        const includeBody = cfg2.recallIncludeBody === true
        const limit = Math.min(Math.max(Number(args.limit) || defLimit, 1), 20)
        // 作用域（#10）：留空 = 当前激活库；all = 跨库聚合；库名 = 指定 profile；路径前缀 = 命中多个库
        const scope = String(args.scope || '').trim()
        const roots = vaultRoots(workspace)
        let targets = [{ name: '', root: vaultDir(workspace) }]
        let scoped = false
        if (scope) {
          const want = scope.toLowerCase()
          if (want === 'all') {
            targets = roots
            scoped = true
          } else {
            const byName = roots.filter((r) => String(r.name || '').toLowerCase() === want)
            const prefix = scope.replace(/\\/g, '/').toLowerCase()
```

</details>

**依据 2 · 源码核查**：[index.js:1669-1691](https://github.com/EternalNight996/memory-eternal/blob/594ad538f45d2c3695eaa3e55bb5ff453e22fbde/index.js#L1669-L1691)

指定范围、逐库收集和截取。

<details>
<summary>查看原文（23行）</summary>

```text
          if (want === 'all') {
            targets = roots
            scoped = true
          } else {
            const byName = roots.filter((r) => String(r.name || '').toLowerCase() === want)
            const prefix = scope.replace(/\\/g, '/').toLowerCase()
            const byPath = roots.filter((r) => r.root.replace(/\\/g, '/').toLowerCase().startsWith(prefix))
            targets = byName.length ? byName : byPath
            if (!targets.length) {
              return `未找到匹配「${scope}」的记忆库。可用：${roots.map((r) => r.name || r.root).join('、')}（也可用 scope=\"all\" 跨库检索）`
            }
            scoped = true
          }
        }
        const multi = scoped
        let hits = []
        for (const target of targets) {
          try {
            const part = await search(target.root, query, { limit, minScore: 2 })
            for (const h of part) hits.push(multi ? { ...h, vault: target.name || target.root } : h)
          } catch { /* 单个库失败不影响其它库 */ }
        }
        if (multi) hits = hits.slice(0, limit)
```

</details>

**依据 3 · 源码核查**：[index.js:1698-1704](https://github.com/EternalNight996/memory-eternal/blob/594ad538f45d2c3695eaa3e55bb5ff453e22fbde/index.js#L1698-L1704)

正文片段及来源提示。

```text
        const lines = hits.map((h, i) => {
          const tags = h.tags.length ? ` [${h.tags.join(', ')}]` : ''
          const snippet = String(h.summary || '').replace(/\s+/g, ' ').trim().slice(0, defLen)
          const body = includeBody ? `\n${String(h.excerpt || '').slice(0, 800)}` : ''
          const from = h.vault ? `（库：${h.vault}）` : ''
          const skillBadge = h.kind === 'skill' ? ' · 🧩 技能卡' : ''
          const skillHint = h.kind === 'skill' ? `\n技能：${h.title}（需要时用 skill 工具加载同名技能）` : ''
```

#### 缺口

- 真实跨库质量未知
  **影响**：可能引用另一个项目的类似决策
  **进一步探讨**：在两个独立库用无敏同名任务核对

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 当前检索如何给正文证据并回退？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

工具调用的 search 主路径导入搜索索引。FTS5 基于分列加权，把候选带回同一库取正文。先查多词同时出现，空结果再放宽，纯词法可补足低命中，配置向量时该补充路径不同。索引异常回到旧路径；可选语义召回与索引相互独立。正文片段利于核查，但提示上的语义相关标签或排名不证明事实正确。

#### 证据与依据

**依据 1 · 源码核查**：[lib/vault.js:1123-1159](https://github.com/EternalNight996/memory-eternal/blob/594ad538f45d2c3695eaa3e55bb5ff453e22fbde/lib/vault.js#L1123-L1159)

实际主路径、回退和可选向量。

<details>
<summary>查看原文（37行）</summary>

```text
  // ① 主路径：FTS5 + BM25（多列加权，自带 IDF 与长度归一）
  //    旧实现是「全表扫描 + 子串计数」，没有 IDF —— 高频词和稀有词同权，
  //    含一个「用户」的原始快照就能挤进前五（实测 precision@5 ≈ 12%）。
  try {
    const { searchIndexed } = await import('./search-index.js')
    // 查询侧只做功能词清洗（索引文本保持原样）；词项不截断。
    // 99 题金标集实测：清洗后 R@5 96.0%（持平）、Top1 87.9%→88.9%、MRR 0.913→0.920。
    // 试过但**放弃**的两条路：① 按 IDF 取前 6 词（R@5 掉到 94.9%）；
    // ② exact 短语加分（分数动了，排名一次没变，白付 4ms）。
    // 语义模式（有向量后端）下关闭低命中 OR 合并：额外候选会被向量加分重排，实测 Top1 83.5→79.8。
  let semOn = false
  try { const { settingsFor } = await import('./embeddings.js'); semOn = !!settingsFor(root) } catch { semOn = false }
  const hits = searchIndexed(db, q, { limit: Math.max(limit * 4, 80), clean, expand, mergeWeak: !semOn, wrapperStop: semOn })
    if (hits.length) {
      const scoreOf = new Map(hits.map((h) => [h.id, h.score]))
      const ids = hits.map((h) => h.id)
      const rows = db.prepare('SELECT * FROM cards WHERE id IN (' + ids.map(() => '?').join(',') + ')').all(...ids)
      out = rows.map((row) => {
        const card = rowToCard(row)
        let score = scoreOf.get(row.id) || 0
        if (semantic) score += Math.round(textSimilarity(q, `${card.title} ${card.summary}`) * 6)
        // 证据要用 **row.body**：rowToCard 刻意不带正文（列表为了省内存/流量），
        // 拿 card.body 去算永远算不到正文命中，会把词法命中误标成「语义相关」。
        const ev = evidenceOf(card, row.body, wanted, q)
        return { ...card, score, excerpt: (ev && ev.snippet) || row.body.trim().slice(0, 300), _match: ev || SEMANTIC_MATCH }
      }).filter((h) => h.score > 0 && h.score >= minScore)
    }
  } catch { out = [] } // 索引异常 → 静默降级到旧路径，绝不能因为索引坏了就搜不到

  // ①b 可选语义召回：未配置 / 未建缓存 / 服务异常时返回 null，行为与纯词法完全一致。
  //    融合策略：在 BM25 分数上做小幅排名奖励（上限 1 分）。
  //    试过并放弃：① 纯 RRF（R@5 92.7、Top1 70.6）；② 置信门控（弱查询放大向量，R@5 97.2、Top1 80.7）。
  //    两者都会让向量噪声挤掉 BM25 强命中，回退到当前保守方案。
  try {
    const { denseSearch, denseBonus } = await import('./embeddings.js')
    const dense = await denseSearch(root, q, { limit: 50 })
    if (dense && dense.length) {
```

</details>

**依据 2 · 源码核查**：[lib/search-index.js:262-294](https://github.com/EternalNight996/memory-eternal/blob/594ad538f45d2c3695eaa3e55bb5ff453e22fbde/lib/search-index.js#L262-L294)

加权词法、候选合并。

<details>
<summary>查看原文（33行）</summary>

```text
export function searchIndexed(db, query, { limit = 60, clean = true, expand = true, mergeWeak = false, assoc = false, wrapperStop = false } = {}) {
  // 查询侧清洗功能词；索引侧保持原文。词项不截断——截断会丢掉长查询里的关键低频词
  // （99 题金标集实测：按 IDF 取前 6 词反而 R@5 96.0%→94.9%）。
  const terms = tokenize(clean ? cleanQuery(query, wrapperStop) : query).filter((t) => !EN_STOP.has(t))
  if (!terms.length) return []
  ensureTables(db)
  const stmt = db.prepare(
    `SELECT rowid AS id, bm25(${FTS_TABLE}, 8.0, 1.0, 2.0, 1.5) AS s FROM ${FTS_TABLE} WHERE ${FTS_TABLE} MATCH ? ORDER BY s LIMIT ?`
  )
  let rows = []
  const andExpr = buildMatch(terms, 'and')
  if (andExpr) { try { rows = stmt.all(andExpr, limit) } catch { rows = [] } }
  if (!rows.length) {
    // AND 落空 → OR 兜底（含同义扩展 + 语料关联词）；语义/纯词法都走这一条，保证弱查询有候选。
    const extra = extraTerms(db, query, terms, { expand, assoc })
    const orTerms = extra.length ? [...terms, ...extra] : terms
    const orExpr = buildMatch(orTerms, 'or')
    if (orExpr) { try { rows = stmt.all(orExpr, limit) } catch { rows = [] } }
  } else if (mergeWeak && rows.length < 3) {
    // 纯词法下 AND 命中过少（<3）时再并一次 OR+扩展，按 id 去重后追加；
    // 语义模式不启用：额外候选会被向量加分重排，实测 Top1 83.5→79.8。
    const extra = extraTerms(db, query, terms, { expand, assoc: false })
    const orTerms = extra.length ? [...terms, ...extra] : terms
    const orExpr = buildMatch(orTerms, 'or')
    if (orExpr) {
      try {
        const seen = new Set(rows.map((r) => r.id))
        for (const r of stmt.all(orExpr, limit)) {
          if (!seen.has(r.id)) { rows.push(r); seen.add(r.id) }
        }
      } catch { /* ignore */ }
    }
  }
```

</details>

#### 缺口

- 未执行索引与向量模型
  **影响**：无法判断真实召回和速度
  **进一步探讨**：对照自有样本的关键短语和矛盾记录

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 本地库、后台请求与批准是什么关系？

**研究主题**：缺陷与关键质疑

#### 完整回答

后台采集从会话提取正文并跳过太短或噪声内容。到达蒸馏路径后，正文及近邻卡片索引随配置路由交模型，超时可在同路由重试，输出上限也可能增加。核心类候选先待审，普通类型依审核及豁免。审核针对本地条目，不能撤销已发送输入。批准核心卡可以经另一条系统提示路径进入请求，核对模型部署与保留政策才知道越出本机的范围。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:1023-1030](https://github.com/EternalNight996/memory-eternal/blob/594ad538f45d2c3695eaa3e55bb5ff453e22fbde/index.js#L1023-L1030)

实际审核状态。

```text
  // 自动审核：根据配置决定新卡 status（免审→approved，否则 pending）
  const resolveAuditStatus = (cfg, kind, submittedBy) => {
    // 核心记忆必须人工审核：自动沉淀/手动写入都先待审，避免一次误判污染每个会话。
    if (kind === 'core') return 'pending'
    if (cfg.auditMode === 'none') return 'approved'
    const agents = Array.isArray(cfg.auditExemptAgents) ? cfg.auditExemptAgents : []
    const kinds = Array.isArray(cfg.auditExemptKinds) ? cfg.auditExemptKinds : []
    if (agents.includes('__all__') || agents.includes(submittedBy)) return 'approved'
```

**依据 2 · 源码核查**：[index.js:1233-1256](https://github.com/EternalNight996/memory-eternal/blob/594ad538f45d2c3695eaa3e55bb5ff453e22fbde/index.js#L1233-L1256)

实际模型派发与重试。

<details>
<summary>查看原文（24行）</summary>

```text
      for (let i = 0; i < routes.length; i++) {
        route = routes[i]
        // issue #48：超时不再硬编码 45s（本地 30B 冷启动 40–60s 必超时），且超时后**同候选**用更长超时重试一次。
        const baseTimeout = Math.max(5000, Number(cfg.captureTimeoutMs) || 60000)
        const isTimeoutFailure = (x) => /ABORTED|TIMEOUT|ETIMEDOUT|aborted/i.test(String((x && (x.code + ' ' + x.message)) || ''))
        // issue #51：把真实会话 id 透传给 LLM（opencode-go 网关靠它注入 x-opencode-session，
        // 缺了首跳固定 400 MissingSessionID）。同一会话的蒸馏请求也因此能被网关按会话归并。
        const attempt = (budget, ms) => { llmCalls++; return summarizeTurnDetailed(llm, route, text, { signal: AbortSignal.timeout(ms), existing: neighbors, maxTokens: budget, sessionId, language: cfg.captureLanguage || 'auto' }) }
        let detailed = await attempt(maxTokens, baseTimeout)
        if (detailed.failure && isTimeoutFailure(detailed.failure)) {
          const longer = Math.min(Math.max(Math.round(baseTimeout * 2.5), baseTimeout + 30000), 180000)
          logCapture(sessionId, 'listen', `蒸馏超时（${route.provider}/${route.model}）：可能是模型冷启动 → 以 ${Math.round(longer / 1000)}s 超时重试同一候选`)
          detailed = await attempt(maxTokens, longer)
        }
        // #18 建议 3 + #24：撞输出上限不是「模型坏了」，把上限一路翻倍到 schema 上限。
        // 旧实现只翻倍**一次**：1200 → 2400 仍不够就照样退成原文卡，尽管 4000 本来装得下
        // （issue #24 里 9 次失败中有一半正是被这一限制吃掉的）。
        // #48：JSON 被截断（TRUNCATED_OUTPUT）与 MAX_TOKENS 同类处理 —— 靠加倍预算而不是换模型
        const truncLike = (x) => Boolean(x && (x.code === 'MAX_TOKENS' || x.code === 'TRUNCATED_OUTPUT'))
        let prevBudget = maxTokens
        for (const bigger of maxTokenLadder(maxTokens)) {
          if (!truncLike(detailed.failure)) break
          logCapture(sessionId, 'listen', `输出撞到上限（${detailed.failure.code}，maxTokens=${prevBudget}）→ 以 ${bigger} 重试同一候选（${route.provider}/${route.model}）`)
          detailed = await attempt(bigger, baseTimeout)
```

</details>

**依据 3 · 源码核查**：[lib/capture.js:304-308](https://github.com/EternalNight996/memory-eternal/blob/594ad538f45d2c3695eaa3e55bb5ff453e22fbde/lib/capture.js#L304-L308)

近邻提示内容。

```text
  const existing = Array.isArray(opts.existing) ? opts.existing.slice(0, DEDUP_NEIGHBORS) : []
  const existingBlock = existing.length
    ? '\n\n## 记忆库已有卡片索引（若新知识属于其中某张，必须用 append_to 追加而不是新建）\n' +
      existing.map((e, i) => `${i + 1}. [${e.path}] ${e.title}${e.summary ? `：${e.summary.slice(0, 120)}` : ''}`).join('\n')
    : ''
```

**依据 4 · 源码核查**：[lib/capture.js:332-362](https://github.com/EternalNight996/memory-eternal/blob/594ad538f45d2c3695eaa3e55bb5ff453e22fbde/lib/capture.js#L332-L362)

把正文和近邻组合为消息，并通过所选提供方和模型的 llm.stream 实际提交。

<details>
<summary>查看原文（31行）</summary>

```text
  const { BlockAssembler, createUserMessage } = await importLlmHelpers()
  const messages = [createUserMessage({
    content: [{ type: 'text', text: text + existingBlock }],
    source: { kind: 'plugin', plugin: 'memory-eternal' },
  })]

  const maxTokens = opts.maxTokens ?? DEFAULT_CAPTURE_MAX_TOKENS
  // #15：route.reasoningEffort === null 表示该 provider 明确声明不支持 reasoning effort，
  // 此时**不传**这个字段（传了会被 LLM 层硬校验拒绝，等于每次沉淀先白烧一次调用）。
  const effort = route.reasoningEffort === undefined
    ? (isEffortUnsupported(route.provider, route.model) ? null : 'off')   // 被运行时拒过就不再传（#34）
    : route.reasoningEffort
  const options = {
    provider: route.provider,
    model: route.model,
    messages,
    system,
    maxTokens,
    ...(effort ? { reasoningEffort: effort } : {}),
    purpose: 'memory-capture',
    // issue #51：透传真实会话 id（拿不到就退稳定常量）。缺这个字段时 opencode-go 的蒸馏
    // 首跳会 400 MissingSessionID，每轮白烧一次调用 + 面板误报「自动沉淀异常」。
    sessionId: resolveLlmSessionId(opts.sessionId, CAPTURE_LLM_SESSION_ID),
    signal: opts.signal ?? AbortSignal.timeout(45000),
  }
  const runOnce = async (streamOptions) => {
    const asm = new BlockAssembler()
    for await (const chunk of llm.stream(streamOptions)) asm.push(chunk)
    return asm
  }
  let activeAssembler = await runOnce(options)
```

</details>

**依据 5 · 源码核查**：[index.js:1497-1516](https://github.com/EternalNight996/memory-eternal/blob/594ad538f45d2c3695eaa3e55bb5ff453e22fbde/index.js#L1497-L1516)

独立核心提示。

<details>
<summary>查看原文（20行）</summary>

```text
    const refresh = async () => {
      try {
        const cfg = settings.get() ?? {}
        if (cfg.enabled === false || cfg.coreMemoryEnabled === false) { clearSection(); lastText = ''; return }
        const { coreMemoryPrompt } = await import('./lib/core-memory.js')
        const out = await coreMemoryPrompt(vaultDir(), {
          enabled: true,
          limit: cfg.coreMemoryLimit,
          maxChars: cfg.coreMemoryMaxChars,
        })
        if (!alive) return
        if (!out.text) { clearSection(); lastText = ''; return }
        if (out.text === lastText) return
        lastText = out.text
        clearSection()
        disposeSection = ctx.systemPrompt.section({
          name: 'memory-eternal: core-memory',
          order: 120,
          text: out.text,
        })
```

</details>

#### 缺口

- 实际模型路由和留存未知
  **影响**：不应用真实私密内容验证
  **进一步探讨**：用合成文字确认启停和处理范围

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 首次和持续使用要承担什么？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

宿主依赖 Node、DSH、可访问的本地库。autoCapture、autoRecall 和 coreMemoryEnabled 默认都开启。autoCapture 控制采集，运行时会再次读取设置；autoRecall 控制面向模型的主动检索提示；coreMemoryEnabled 控制核心卡注入，定期刷新。只测显式调用时关这三项，保持插件本身 enabled，让 memory_recall 仍可执行。关闭采集不删除历史或保证已在途请求停止；另行保留独立项目原稿。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:77-80](https://github.com/EternalNight996/memory-eternal/blob/594ad538f45d2c3695eaa3e55bb5ff453e22fbde/package.json#L77-L80)

声明版本范围。

```text
  "engines": {
    "node": ">=22",
    "dsh": ">=0.1.5-alpha.2 <0.3.0-0"
  },
```

**依据 2 · 源码核查**：[index.js:67-76](https://github.com/EternalNight996/memory-eternal/blob/594ad538f45d2c3695eaa3e55bb5ff453e22fbde/index.js#L67-L76)

按功能独立的开关。

<details>
<summary>查看原文（10行）</summary>

```text
  enabled: z.boolean().default(true),
  autoCapture: z.boolean().default(true),
  autoRecall: z.boolean().default(true),
  // 核心记忆：人工批准的核心卡，每次会话强制注入 systemPrompt（不依赖 autoRecall / 工具调用）
  coreMemoryEnabled: z.boolean().default(true),
  coreMemoryLimit: z.number().min(1).max(20).default(6),
  coreMemoryMaxChars: z.number().min(200).max(10000).default(2000),
  // 会话工作区（草稿本）：按会话隔离的 Markdown 文件，不写 SQLite、不进 FTS、不参与召回。
  // 默认开：只有写入过才有内容，空文档不注入、不占位。
  workingMemoryEnabled: z.boolean().default(true),
```

</details>

**依据 3 · 源码核查**：[index.js:1126-1149](https://github.com/EternalNight996/memory-eternal/blob/594ad538f45d2c3695eaa3e55bb5ff453e22fbde/index.js#L1126-L1149)

队列运行时再次检查。

<details>
<summary>查看原文（24行）</summary>

```text
  const runCapture = async (agent, job) => {
    const sessionId = agent?.session?.id ?? agent?.id ?? 'unknown'
    const events = Array.isArray(job?.events) ? job.events : []
    try {
      const cfg = settings.get() ?? {}
      if (cfg.enabled === false || cfg.autoCapture === false) return
      // 本会话实际使用的库（#15）：会话工作区命中 vaultProfiles[].match.workspace 时写进对应项目库。
      const root = vaultDir(sessionWorkspace(agent))
      if (root !== vaultDir()) syncAudit(root)
      const llm = ctx.get('llm')
      // 水位从 0 开始的那一轮（重启后同一会话的第一轮）会把整段历史切进来——
      // 只取尾部，避免一次超大 LLM 调用（超上下文/超时）。
      const raw = extractLastTurn(events)
      const text = raw.length > CAPTURE_TEXT_MAX ? raw.slice(-CAPTURE_TEXT_MAX) : raw
      logCapture(sessionId, 'listen', `会话事件 ${events.length} 条 → 有效对话 ${text.length} 字${raw.length > text.length ? '（超长已截尾）' : ''}`, { preview: preview(text) })
      // 噪声闸门（P0）：extractLastTurn 已剥掉运行时注入（环境快照 / team 广播 / 工具说明），
      // 这里再判一次「剥完还有没有真实内容」——只有注入残留的轮次不进 LLM、不写卡。
      if (!hasUsableContent(text)) {
        logCapture(sessionId, 'skip', `有效内容不足：剥离运行时注入后只剩 ${text.trim().length} 字（多为环境快照 / 广播 / 工具说明）`, { preview: preview(text) })
        return
      }
      if (text.length < (cfg.captureMinChars ?? 120)) {
        logCapture(sessionId, 'skip', `内容太短：${text.length} < ${cfg.captureMinChars ?? 120} 字（调小「捕获最小长度」可放宽）`, { preview: preview(text) })
        return
```

</details>

**依据 4 · 源码核查**：[index.js:1433-1446](https://github.com/EternalNight996/memory-eternal/blob/594ad538f45d2c3695eaa3e55bb5ff453e22fbde/index.js#L1433-L1446)

自动召回提示受开关控制。

<details>
<summary>查看原文（14行）</summary>

```text
  ctx.effect(() => {
    let disposeSection = null
    const refresh = (cfg) => {
      if (disposeSection) {
        const dispose = disposeSection
        disposeSection = null
        dispose()
      }
      if (!cfg || cfg.enabled === false || cfg.autoRecall === false) return
      const text = [
        '你拥有一个本地「记忆核心」（SQLite 知识库，位于 ' + vaultDir() + '）。',
        '规则：',
        '1. 每轮对话结束后，值得长期复用的内容会被自动沉淀成知识卡，你无需询问用户、也无需手动保存。',
        '2. 当任务需要项目背景、历史决策、之前讨论过的方案或领域知识时，先调用 memory_recall 检索相关卡片，再作答。',
```

</details>

**依据 5 · 源码核查**：[index.js:1497-1522](https://github.com/EternalNight996/memory-eternal/blob/594ad538f45d2c3695eaa3e55bb5ff453e22fbde/index.js#L1497-L1522)

核心刷新。

<details>
<summary>查看原文（26行）</summary>

```text
    const refresh = async () => {
      try {
        const cfg = settings.get() ?? {}
        if (cfg.enabled === false || cfg.coreMemoryEnabled === false) { clearSection(); lastText = ''; return }
        const { coreMemoryPrompt } = await import('./lib/core-memory.js')
        const out = await coreMemoryPrompt(vaultDir(), {
          enabled: true,
          limit: cfg.coreMemoryLimit,
          maxChars: cfg.coreMemoryMaxChars,
        })
        if (!alive) return
        if (!out.text) { clearSection(); lastText = ''; return }
        if (out.text === lastText) return
        lastText = out.text
        clearSection()
        disposeSection = ctx.systemPrompt.section({
          name: 'memory-eternal: core-memory',
          order: 120,
          text: out.text,
        })
      } catch { /* 核心记忆失败不能影响普通对话 */ }
    }
    refresh()
    timer = setInterval(refresh, 5000)
    if (timer && typeof timer.unref === 'function') timer.unref()
    return () => {
```

</details>

#### 缺口

- 实际成本和撤除时序未测
  **影响**：只做范围明确的有限试用
  **进一步探讨**：核对明示存储和模型边界

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 如何判断值得保留？

**研究主题**：采用判断、新假设与验证

#### 完整回答

选两条无敏设计决策，以相同新会话比较手工说明和主动召回。保留正确来源、命中遗漏、错误跨库、阅读与审核时间，避免仅比较命中数。先关闭默认启动的自动蒸馏、自动召回提示和核心注入，同时保持插件总开关开启，再单独验证显式检索；若返回错项目或许可不明，回手工说明。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:1651-1658](https://github.com/EternalNight996/memory-eternal/blob/594ad538f45d2c3695eaa3e55bb5ff453e22fbde/index.js#L1651-L1658)

主动读入口。

```text
      async execute(args, exec) {
        const cfg = settings.get() ?? {}
        if (!cfg.enabled) return '（记忆核心已禁用）'
        const query = String(args.query || '').trim()
        if (!query) return '（未提供检索词）'
        const workspace = sessionWorkspace(exec && exec.agent)
        const cfg2 = settings.get() ?? {}
        const defLimit = Number(cfg2.recallLimit) || 5
```

**依据 2 · 源码核查**：[index.js:1669-1704](https://github.com/EternalNight996/memory-eternal/blob/594ad538f45d2c3695eaa3e55bb5ff453e22fbde/index.js#L1669-L1704)

真实归属与返回。

<details>
<summary>查看原文（36行）</summary>

```text
          if (want === 'all') {
            targets = roots
            scoped = true
          } else {
            const byName = roots.filter((r) => String(r.name || '').toLowerCase() === want)
            const prefix = scope.replace(/\\/g, '/').toLowerCase()
            const byPath = roots.filter((r) => r.root.replace(/\\/g, '/').toLowerCase().startsWith(prefix))
            targets = byName.length ? byName : byPath
            if (!targets.length) {
              return `未找到匹配「${scope}」的记忆库。可用：${roots.map((r) => r.name || r.root).join('、')}（也可用 scope=\"all\" 跨库检索）`
            }
            scoped = true
          }
        }
        const multi = scoped
        let hits = []
        for (const target of targets) {
          try {
            const part = await search(target.root, query, { limit, minScore: 2 })
            for (const h of part) hits.push(multi ? { ...h, vault: target.name || target.root } : h)
          } catch { /* 单个库失败不影响其它库 */ }
        }
        if (multi) hits = hits.slice(0, limit)
        if (hits.length === 0) {
          recordLedger((targets[0] && targets[0].root) || vaultDir(workspace), { kind: 'recall', results: 0, chars: 0, note: query.slice(0, 120) })
          // 无命中也记：这类日志最能说明"召回为什么没帮上忙"
          try { logActivity((targets[0] && targets[0].root) || vaultDir(workspace), { ip: localIPv4(), agent: 'memory_recall', action: 'recall-miss', title: query.slice(0, 200) }) } catch { /* 忽略 */ }
          return `记忆库中没有与「${query}」相关的内容。`
        }
        const lines = hits.map((h, i) => {
          const tags = h.tags.length ? ` [${h.tags.join(', ')}]` : ''
          const snippet = String(h.summary || '').replace(/\s+/g, ' ').trim().slice(0, defLen)
          const body = includeBody ? `\n${String(h.excerpt || '').slice(0, 800)}` : ''
          const from = h.vault ? `（库：${h.vault}）` : ''
          const skillBadge = h.kind === 'skill' ? ' · 🧩 技能卡' : ''
          const skillHint = h.kind === 'skill' ? `\n技能：${h.title}（需要时用 skill 工具加载同名技能）` : ''
```

</details>

**依据 3 · 源码核查**：[index.js:1126-1149](https://github.com/EternalNight996/memory-eternal/blob/594ad538f45d2c3695eaa3e55bb5ff453e22fbde/index.js#L1126-L1149)

捕获开关实际检查。

<details>
<summary>查看原文（24行）</summary>

```text
  const runCapture = async (agent, job) => {
    const sessionId = agent?.session?.id ?? agent?.id ?? 'unknown'
    const events = Array.isArray(job?.events) ? job.events : []
    try {
      const cfg = settings.get() ?? {}
      if (cfg.enabled === false || cfg.autoCapture === false) return
      // 本会话实际使用的库（#15）：会话工作区命中 vaultProfiles[].match.workspace 时写进对应项目库。
      const root = vaultDir(sessionWorkspace(agent))
      if (root !== vaultDir()) syncAudit(root)
      const llm = ctx.get('llm')
      // 水位从 0 开始的那一轮（重启后同一会话的第一轮）会把整段历史切进来——
      // 只取尾部，避免一次超大 LLM 调用（超上下文/超时）。
      const raw = extractLastTurn(events)
      const text = raw.length > CAPTURE_TEXT_MAX ? raw.slice(-CAPTURE_TEXT_MAX) : raw
      logCapture(sessionId, 'listen', `会话事件 ${events.length} 条 → 有效对话 ${text.length} 字${raw.length > text.length ? '（超长已截尾）' : ''}`, { preview: preview(text) })
      // 噪声闸门（P0）：extractLastTurn 已剥掉运行时注入（环境快照 / team 广播 / 工具说明），
      // 这里再判一次「剥完还有没有真实内容」——只有注入残留的轮次不进 LLM、不写卡。
      if (!hasUsableContent(text)) {
        logCapture(sessionId, 'skip', `有效内容不足：剥离运行时注入后只剩 ${text.trim().length} 字（多为环境快照 / 广播 / 工具说明）`, { preview: preview(text) })
        return
      }
      if (text.length < (cfg.captureMinChars ?? 120)) {
        logCapture(sessionId, 'skip', `内容太短：${text.length} < ${cfg.captureMinChars ?? 120} 字（调小「捕获最小长度」可放宽）`, { preview: preview(text) })
        return
```

</details>

#### 缺口

- 净收益和持续维护未知
  **影响**：有限试用可复核
  **进一步探讨**：用标注基线对照错误类型

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
