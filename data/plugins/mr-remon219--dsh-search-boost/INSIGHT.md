# DSH Search Boost

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[be1c151](https://github.com/Mr-remon219/dsh-search-boost/tree/be1c151741dee5844daf75c3b4b93dbc6bb85c57)

<!-- BEGIN META -->
[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Mr-remon219/dsh-search-boost) [![npm 30d 1,531](https://img.shields.io/static/v1?label=npm+30d&message=1%2C531&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-search-boost) [![最新发布 2026-08-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-search-boost)
<!-- END META -->

> **功能**：以多个搜索引擎合并公开网页结果，并提供页面读取和出处候选。

> **亮点**：[Q01](#research-q01) 多个搜索结果统一归并并保留来源标识。

> **主要限制**：[Q02](#research-q02) 低延迟或多命中没有证明来源完整和可信。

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
  - [Q01 · 比较搜索与读取，核心路径怎样走？](#detail-section-11)
  - [Q02 · 部分来源失败或重复时还有哪些边界？](#detail-section-12)
  - [Q03 · 缓存、抓取与成本怎样独立确认？](#detail-section-13)
  - [Q04 · 何时从原 DSH 搜索改选融合？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要比较多个索引的公开材料研究者。

使用原 DSH 搜索及可信网站直接查询。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 融合 | 合并来源候选 | 不证明可信 |
| 读取 | 查看公开正文 | 独立核查截断 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 兼容 DSH Web | 必要 | 配合 provider | 保持原生 |
| 可用公开引擎 | 必要 | 候选检索 | 手查官方网站 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 查询 | 用户输入同一问题 | 比对来源 |
| 回读 | 验证官方原文 | 截断则手查 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次 | 隔离配置 | 保存原 provider | 未知 |
| 持续 | 查询、读取与上游额度 | 正文核验 | 未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 覆盖 | 多引擎归并 | 实际长尾 |

> **思考**：[Q02](#research-q02) 低延迟或多命中没有证明来源完整和可信。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 多个搜索结果统一归并并保留来源标识。

[Q02](#research-q02) 缓存、空列表和真实无结果需分开回查。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 低延迟或多命中没有证明来源完整和可信。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 从一条官方材料检索对照开始。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持归并及失败路径，未运行引擎。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、index.js、lib/fusion.js、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根 v0.1.3。范围限公开资料检索、融合和普通文档回查；未运行任何服务或请求。
- 下一步：核查原官网、引擎统计及切回。

**分析版本**

- **仓库**：[Mr-remon219/dsh-search-boost](https://github.com/Mr-remon219/dsh-search-boost)
- **版本号**：0.1.3（[固定提交 be1c151](https://github.com/Mr-remon219/dsh-search-boost/tree/be1c151741dee5844daf75c3b4b93dbc6bb85c57)）
- **版本日期**：2026-08-18（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 用结果来源与当前时间提示检验能否降低误引。

核查原官网、引擎统计及切回。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 8 | 733 | — | — | 7166 |
| .js | source | 13 | 5531 | 4733 | 543 | — |
| .mjs | source | 4 | 620 | 530 | 44 | — |
| .mjs | test | 2 | 1380 | 1252 | 129 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Mr-remon219/dsh-search-boost/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/Mr-remon219/dsh-search-boost/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)

暂未获取：近30天关闭。

统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：查一份需要可引用出处的公开资料时，融合检索能增加有效来源吗，部分引擎失效又如何识别？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 比较搜索与读取，核心路径怎样走？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

配置将 Web 搜索和读取同时指向扩展。搜索根据复杂度和入口配置挑引擎、并行发请求、按规范化 URL 合并并累积分数。和单一站点查询相比，能提供多个引擎的一组候选，最后仍应从主站打开原件核查。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:6-13](https://github.com/Mr-remon219/dsh-search-boost/blob/be1c151741dee5844daf75c3b4b93dbc6bb85c57/cordis.patch.yml#L6-L13)

覆盖 Web 两类 provider。

```text
- id: web
  config:
    searchProvider: dsh-search-boost
    fetchProvider: dsh-search-boost

- insert:
    - id: dsh-search-boost
      name: dsh-search-boost
```

**依据 2 · 源码核查**：[index.js:132-168](https://github.com/Mr-remon219/dsh-search-boost/blob/be1c151741dee5844daf75c3b4b93dbc6bb85c57/index.js#L132-L168)

选择引擎参数并调用融合。

<details>
<summary>查看原文（37行）</summary>

```text
async function runFused(engines, { query, queries, engineList, maxResults, includeDomains, excludeDomains, recency, complexity = 'auto', layer = null, signal }) {
  const active = layer ?? getLayer()
  const resolvedTier = complexity === 'auto' ? estimateComplexity(query) : complexity
  const tierTable = layerTierTable(active)
  const engineNames = availableEngines(engines, engineList ?? tierTable[resolvedTier] ?? tierTable.simple)
  const key = searchCacheKey({
    query,
    queries: queries ?? [],
    engines: engineNames,
    includeDomains: includeDomains ?? [],
    excludeDomains: excludeDomains ?? [],
    recency: recency ?? null,
    maxResults,
    tier: resolvedTier,
    layer: active,
  })
  const cached = SEARCH_CACHE.get(key)
  if (cached) {
    stats.cacheHits++
    stats.recent.unshift({ query, layer: active, tookMs: 0, results: cached.results.length, cacheHit: true })
    if (stats.recent.length > 20) stats.recent.pop()
    return { ...cached, cacheHit: true, tookMs: 0 }
  }
  stats.cacheMisses++
  const result = await fusedSearch({
    query,
    queries,
    engines: engineNames,
    maxResults,
    includeDomains,
    excludeDomains,
    recency,
    tier: resolvedTier,
    layer: active,
    signal,
    runOne: (engineName, q, n, o) => runEngine(engines, engineName, q, n, o),
  })
```

</details>

**依据 3 · 源码核查**：[lib/fusion.js:293-316](https://github.com/Mr-remon219/dsh-search-boost/blob/be1c151741dee5844daf75c3b4b93dbc6bb85c57/lib/fusion.js#L293-L316)

规范化 URL 合并和来源标记。

<details>
<summary>查看原文（24行）</summary>

```text
  // merge
  const merged = new Map()
  for (const task of tasks) {
    const hits = perEngineHits.get(`${task.engine}\u0000${task.query}`) ?? []
    hits.forEach((hit, rank) => {
      const key = normalizeUrl(hit.url)
      const shown = displayUrl(hit.url)
      if (!/^https?:\/\//i.test(shown) && !/^https?:\/\//i.test(key)) return
      const domain = hostOf(shown) || hostOf(key)
      if (!domain) return
      if (excludeDomains.some((d) => domainMatches(domain, d))) return
      if (includeDomains.length > 0 && !includeDomains.some((d) => domainMatches(domain, d))) return
      const existing = merged.get(key)
      const score = (ENGINE_WEIGHT[task.engine] ?? 1.0) * Math.max(0, 1 - rank / 10)
      const published = hit.published ? parseDate(hit.published) : null
      if (existing) {
        if (!existing.engines.includes(task.engine)) existing.engines.push(task.engine)
        existing.score += score
        if (rank === 0) existing.snippet = existing.snippet || hit.snippet
        if (existing.published == null && published) existing.published = published
        if (hit.content && (!existing.content || hit.content.length > existing.content.length)) existing.content = hit.content
      } else {
        merged.set(key, { title: hit.title || shown, url: shown, domain, snippet: hit.snippet ?? '', engines: [task.engine], score, published, content: hit.content })
      }
```

</details>

#### 缺口

- 未访问真实搜索引擎。
  **影响**：不能把多引擎当更多可靠证据。
  **进一步探讨**：同一公开问题核对链接和原文。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 部分来源失败或重复时还有哪些边界？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

各引擎出错变空列表并计入失败；慢引擎在等待预算耗尽后也可能贡献空列表。重复页面聚为一个，但分数由多源或多变体叠加，热门重复不代表内容真实。研究者应记可验证原站和失败，不把没命中当不存在。

#### 证据与依据

**依据 1 · 源码核查**：[lib/fusion.js:260-291](https://github.com/Mr-remon219/dsh-search-boost/blob/be1c151741dee5844daf75c3b4b93dbc6bb85c57/lib/fusion.js#L260-L291)

慢引擎和单独失败处理。

<details>
<summary>查看原文（32行）</summary>

```text
  const perEngineHits = new Map()
  const engineStats = {}
  for (const e of engineNames) engineStats[e] = { used: false, errors: 0 }

  const tasks = []
  for (const e of engineNames) tasks.push({ engine: e, query: variants[0] })
  const secondaryPool = SECONDARY_VARIANTS[layer === 'free' ? 'free' : 'api']
  for (let i = 1; i < variants.length; i++) {
    for (const e of secondaryPool) {
      if (engineNames.includes(e)) tasks.push({ engine: e, query: variants[i] })
    }
  }

  await Promise.all(tasks.map(async (task) => {
    const key = `${task.engine}\u0000${task.query}`
    engineStats[task.engine].used = true
    try {
      let hitsPromise = runOne(task.engine, task.query, maxPerEngine, { includeDomains, excludeDomains, recency, depth: resolvedTier === 'complex' ? 'advanced' : 'basic', signal })
      if (SLOW_ENGINES.has(task.engine)) {
        hitsPromise = Promise.race([
          hitsPromise,
          new Promise((resolve) => { setTimeout(() => resolve([]), SLOW_ENGINE_BUDGET_MS) }),
        ])
      }
      const hits = await hitsPromise
      perEngineHits.set(key, hits)
    } catch (err) {
      engineStats[task.engine].errors++
      engineStats[task.engine].note = (err instanceof Error ? err.message : String(err)).slice(0, 120)
      perEngineHits.set(key, [])
    }
  }))
```

</details>

**依据 2 · 源码核查**：[lib/fusion.js:303-326](https://github.com/Mr-remon219/dsh-search-boost/blob/be1c151741dee5844daf75c3b4b93dbc6bb85c57/lib/fusion.js#L303-L326)

聚合评分和来源数。

<details>
<summary>查看原文（24行）</summary>

```text
      if (excludeDomains.some((d) => domainMatches(domain, d))) return
      if (includeDomains.length > 0 && !includeDomains.some((d) => domainMatches(domain, d))) return
      const existing = merged.get(key)
      const score = (ENGINE_WEIGHT[task.engine] ?? 1.0) * Math.max(0, 1 - rank / 10)
      const published = hit.published ? parseDate(hit.published) : null
      if (existing) {
        if (!existing.engines.includes(task.engine)) existing.engines.push(task.engine)
        existing.score += score
        if (rank === 0) existing.snippet = existing.snippet || hit.snippet
        if (existing.published == null && published) existing.published = published
        if (hit.content && (!existing.content || hit.content.length > existing.content.length)) existing.content = hit.content
      } else {
        merged.set(key, { title: hit.title || shown, url: shown, domain, snippet: hit.snippet ?? '', engines: [task.engine], score, published, content: hit.content })
      }
    })
  }

  // score
  const halfLifeMs = recency ? RECENCY_HALF_LIFE_DAYS[recency] * 86400000 : undefined
  const relTerms = queryTerms(query)
  const ranked = [...merged.values()]
    .map((r) => {
      const cross = Math.min(2.4, (r.engines.length - 1) * 0.8)
      const hay = `${r.title} ${r.snippet}`.toLowerCase()
```

</details>

#### 缺口

- 未模拟实际引擎故障与争用。
  **影响**：无法评定覆盖或响应。
  **进一步探讨**：用已知的开放网页验证长尾来源。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 缓存、抓取与成本怎样独立确认？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

缓存键包含引擎层和过滤条件，命中时返回缓存结果。网页读取经另一路返回内容和截断标记。使用者如需准确引文应查官方原文和日期，遇截断则手工查看完整段落。多请求的时间和第三方服务额度需按实际配置核查。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:137-154](https://github.com/Mr-remon219/dsh-search-boost/blob/be1c151741dee5844daf75c3b4b93dbc6bb85c57/index.js#L137-L154)

缓存键和回执。

<details>
<summary>查看原文（18行）</summary>

```text
  const key = searchCacheKey({
    query,
    queries: queries ?? [],
    engines: engineNames,
    includeDomains: includeDomains ?? [],
    excludeDomains: excludeDomains ?? [],
    recency: recency ?? null,
    maxResults,
    tier: resolvedTier,
    layer: active,
  })
  const cached = SEARCH_CACHE.get(key)
  if (cached) {
    stats.cacheHits++
    stats.recent.unshift({ query, layer: active, tookMs: 0, results: cached.results.length, cacheHit: true })
    if (stats.recent.length > 20) stats.recent.pop()
    return { ...cached, cacheHit: true, tookMs: 0 }
  }
```

</details>

**依据 2 · 源码核查**：[index.js:217-236](https://github.com/Mr-remon219/dsh-search-boost/blob/be1c151741dee5844daf75c3b4b93dbc6bb85c57/index.js#L217-L236)

读取结果暴露截断。

<details>
<summary>查看原文（20行）</summary>

```text
function registerFetchProvider(ctx) {
  return ctx.web.registerFetchProvider({
    id: 'dsh-search-boost',
    available: () => true,
    async fetch(request, signal) {
      try {
        const page = await fetchPage(request.url, undefined, PAGE_CACHE, signal)
        return {
          url: page.url,
          statusCode: 200,
          body: { kind: 'text', content: page.content },
          truncated: page.truncated,
        }
      } catch (err) {
        if (isSsrfError(err)) {
          throw new Error(`dsh-search-boost: ${err instanceof Error ? err.message : String(err)}`)
        }
        throw err
      }
    },
```

</details>

#### 缺口

- 无当前引擎额度与实时结果。
  **影响**：作者资料无法直接证明使用成本。
  **进一步探讨**：同批查询分别测缓存与新请求。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时从原 DSH 搜索改选融合？

**研究主题**：采用判断、新假设与验证

#### 完整回答

选同一份已发布官方资料，分别用现有 DSH 与融合查找文件。记录独立原件数、错误日期、失败引擎以及首次查询时间。无法复核出处时切回默认入口或直接查主站。可测试是否让每条结果旁显示命中来源与有效时间有助于减少误引。

#### 证据与依据

**依据 1 · 源码核查**：[lib/fusion.js:293-315](https://github.com/Mr-remon219/dsh-search-boost/blob/be1c151741dee5844daf75c3b4b93dbc6bb85c57/lib/fusion.js#L293-L315)

归并结果保留来源。

<details>
<summary>查看原文（23行）</summary>

```text
  // merge
  const merged = new Map()
  for (const task of tasks) {
    const hits = perEngineHits.get(`${task.engine}\u0000${task.query}`) ?? []
    hits.forEach((hit, rank) => {
      const key = normalizeUrl(hit.url)
      const shown = displayUrl(hit.url)
      if (!/^https?:\/\//i.test(shown) && !/^https?:\/\//i.test(key)) return
      const domain = hostOf(shown) || hostOf(key)
      if (!domain) return
      if (excludeDomains.some((d) => domainMatches(domain, d))) return
      if (includeDomains.length > 0 && !includeDomains.some((d) => domainMatches(domain, d))) return
      const existing = merged.get(key)
      const score = (ENGINE_WEIGHT[task.engine] ?? 1.0) * Math.max(0, 1 - rank / 10)
      const published = hit.published ? parseDate(hit.published) : null
      if (existing) {
        if (!existing.engines.includes(task.engine)) existing.engines.push(task.engine)
        existing.score += score
        if (rank === 0) existing.snippet = existing.snippet || hit.snippet
        if (existing.published == null && published) existing.published = published
        if (hit.content && (!existing.content || hit.content.length > existing.content.length)) existing.content = hit.content
      } else {
        merged.set(key, { title: hit.title || shown, url: shown, domain, snippet: hit.snippet ?? '', engines: [task.engine], score, published, content: hit.content })
```

</details>

**依据 2 · 源码核查**：[index.js:148-154](https://github.com/Mr-remon219/dsh-search-boost/blob/be1c151741dee5844daf75c3b4b93dbc6bb85c57/index.js#L148-L154)

缓存命中信号。

```text
  const cached = SEARCH_CACHE.get(key)
  if (cached) {
    stats.cacheHits++
    stats.recent.unshift({ query, layer: active, tookMs: 0, results: cached.results.length, cacheHit: true })
    if (stats.recent.length > 20) stats.recent.pop()
    return { ...cached, cacheHit: true, tookMs: 0 }
  }
```

#### 缺口

- 无准确率和回退验证。
  **影响**：采用限于小试。
  **进一步探讨**：对照官方发布页和用户实际引文。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
