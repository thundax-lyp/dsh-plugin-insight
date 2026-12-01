# dsh-library

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[e296d8f](https://github.com/PerryLink/dsh-library/tree/e296d8f6670423707a8b24486eb7bd2d9cb493ea)

<!-- BEGIN META -->
[![GitHub ★ 34](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=34&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PerryLink/dsh-library) [![npm 30d 5,566](https://img.shields.io/static/v1?label=npm+30d&message=5%2C566&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-library) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-library)
<!-- END META -->

> **功能**：在 DeepSeek Harness 内导入、搜索和管理文本资料，通过关键词与向量取回片段，并检查回答中的引用。

> **亮点**：[Q01](#research-q01) 把可调的检索、重排与宿主工具结合，自动返回可查片段。[Q02](#research-q02) 提供引用相似性及删除后抽样两种诊断。

> **主要限制**：[Q02](#research-q02) 引用重新检索可能改变编号，删除抽样也不覆盖资料与会话备份。[Q03](#research-q03) 外部嵌入可能改变数据传输条件。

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
  - [Q01 · 维护一小批 Markdown 运维手册时，如何在 DSH 会话拿到可定位资料？](#detail-section-11)
  - [Q02 · 引用检查和移除后的结果可以被当成事实校验或彻底删除吗？](#detail-section-12)
  - [Q03 · 使用内置或可选嵌入时，数据流和总成本怎样变化？](#detail-section-13)
  - [Q04 · 绑定搜索输出与引用，再让删除可回读，是否减少错误信心？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：反复查同一小批 Markdown 运维或项目文档、希望在 DSH 内拿到依据片段的开发者。

手工逐文件关键词检索和粘贴是简单参照，具有直接定位且无索引维护成本；插件可用于重复问题并保留来源线索。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 导入和检索 | 搜索已知资料 | 有文件授权，效果未测 |
| 结果注入 | 带来源片段进入会话 | 用户控制，注意留存 |
| 引用和移除检查 | 辅助发现错配或重复 | 只对当前查询或样本有效 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 存储域、工具和命令服务 | 是 | 挂载、存储与检索 | 无法装载 |
| DSH 文件系统服务和已授权资料 | 导入需要 | 读取文本 | 读取中止 |
| 命令、Ollama 或兼容向量接口 | 按所选模式 | 可选嵌入 | 抛错或降级依模式判断 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 导入可公开的既知资料 | 保留原文与索引标识 |
| 检索 | 用户检查来源片段 | 对照同一原文件 |
| 注入或退出 | 用户确认数据边界 | 不同意时使用手工搜索 |

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知与未知 |
| --- | --- | --- | --- |
| 首次 | 索引、磁盘用量未知 | 整理与核内容 | 内置无需模型下载 |
| 持续 | 文本检索和可选服务 | 核对引用与刷新 | 未测响应和费用 |
| 恢复 | 日志和备份占用未知 | 核对删除与留存 | 无真实恢复数据 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 定位片段 | 可选融合、重排及来源 | 搜索质量和时间 |
| 检查引用与删除 | 相似度和可见索引诊断 | 真伪、原件与全部残留 |

> **思考**：[Q02](#research-q02) 引用重新检索可能改变编号，删除抽样也不覆盖资料与会话备份。[Q03](#research-q03) 外部嵌入可能改变数据传输条件。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把可调的检索、重排与宿主工具结合，自动返回可查片段。[Q02](#research-q02) 提供引用相似性及删除后抽样两种诊断。

内容和嵌入配置共同约束复用，存储生命周期由宿主配对关闭。索引多写入和后续引用仍需真实恢复验证。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 引用重新检索可能改变编号，删除抽样也不覆盖资料与会话备份。[Q03](#research-q03) 外部嵌入可能改变数据传输条件。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 用一份可公开资料和内置嵌入试检索，先不开注入。[Q02](#research-q02) 手工核对来源及移除。无法复核就回文件搜索。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持导入、检索、可选注入与诊断。实际模型准确率、索引恢复和文档删除范围仍需对照。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、tsdown.config.ts、src/index.ts、src/embedding.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：源码级检查包根、代表性索引、查询、引用和可选嵌入，未执行目标或连接服务。
- 下一步：用有标准答案的短资料比较手工、关键词和混合，并在删库后分开看索引、会话和原件。

**分析版本**

- **仓库**：[PerryLink/dsh-library](https://github.com/PerryLink/dsh-library)
- **版本号**：0.3.4（[固定提交 e296d8f](https://github.com/PerryLink/dsh-library/tree/e296d8f6670423707a8b24486eb7bd2d9cb493ea)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 用有界来源页标识配对引用和版本，并明确移除后的范围，比较是否减少对错引和已删除的误判。

用有标准答案的短资料比较手工、关键词和混合，并在删库后分开看索引、会话和原件。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 13 | 2630 | — | — | 27908 |
| .mjs | source | 8 | 463 | 322 | 105 | — |
| .ts | source | 18 | 3675 | 2502 | 966 | — |
| .ts | test | 19 | 1588 | 1217 | 194 | — |
| .mjs | example | 1 | 29 | 17 | 9 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/PerryLink/dsh-library/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=2&color=737b86&logo=github)](https://github.com/PerryLink/dsh-library/issues?q=is%3Aissue+created%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/PerryLink/dsh-library/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断私有 Markdown／文本库能否在 DSH 内提供可核查的资料片段，弄清索引、引用、删除与数据流边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 维护一小批 Markdown 运维手册时，如何在 DSH 会话拿到可定位资料？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

使用相同手册回答重复问题的开发者可先将文件通过宿主文件系统读入，再分块并保存向量及文档记录。同内容和配置且分块仍在时复用，避免每次从头索引。检索按设置融合关键词及向量，做多样性重排和门槛过滤。需要时把限长的结果页作为宿主 Agent 消息注入。相比手工搜文件再粘贴，优点是将文档标识、片段和筛选一并返回，代价是全文扫描、重排和索引维护。合格结果是来源片段能解释回答且可手工复核，无命中时返回原文件检索。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:780-790](https://github.com/PerryLink/dsh-library/blob/e296d8f6670423707a8b24486eb7bd2d9cb493ea/src/index.ts#L780-L790)

从宿主 fs 与调用会话目录读取。

<details>
<summary>查看原文（11行）</summary>

```text
    async execute(args, exec) {
      const parsed = args as { path: string; library: string; name?: string }
      if (ctx.get('fs') === undefined) {
        throw new Error('ctx.fs is not mounted — library_add cannot read local files')
      }
      const fs = ctx.get('fs') as FileSystem
      const sessionHeader = (exec.agent?.session as unknown as { header?: { cwd?: unknown } } | undefined)?.header
      const cwd = typeof sessionHeader?.cwd === 'string' ? sessionHeader.cwd : undefined
      const target = await fs.resolve(parsed.path, { ...(cwd === undefined ? {} : { cwd }), signal: exec.signal })
      const content = await fs.readText(target, exec.signal)
      return { ok: true as const, ...(await store.add(parsed.library, parsed.name ?? parsed.path, content)) }
```

</details>

**依据 2 · 源码核查**：[src/index.ts:336-373](https://github.com/PerryLink/dsh-library/blob/e296d8f6670423707a8b24486eb7bd2d9cb493ea/src/index.ts#L336-L373)

内容与配置匹配可复用，其他情况重切分并保存。

<details>
<summary>查看原文（38行）</summary>

```text
  private async addUnlocked(library: string, docName: string, content: string): Promise<LibraryAddResult> {
    const trimmedLibrary = assertLibraryName(library)
    const bytes = Buffer.byteLength(content, 'utf8')
    if (bytes > this.config.maxFileBytes) {
      throw new Error(`document is ${bytes} bytes; the cap is ${this.config.maxFileBytes} (config maxFileBytes)`)
    }
    const documentId = documentIdOf(content)
    const embedderId = this.embedderIdentity()
    const existing = this.documents.get(documentKey(trimmedLibrary, documentId))
    if (
      existing !== undefined
      && existing.embedderId === embedderId
      && existing.chunkSize === this.config.chunkSize
      && existing.chunkOverlap === this.config.chunkOverlap
      && existing.chunks.every(chunkId => this.chunks.get(chunkKey(trimmedLibrary, chunkId)) !== undefined)
    ) {
      return {
        library: trimmedLibrary,
        documentId,
        name: existing.name,
        chunks: existing.chunks.length,
        chars: existing.chars,
        reused: true,
        embeddedChunks: 0,
      }
    }
    const slices = chunkText(content, this.config.chunkSize, this.config.chunkOverlap)
    const embeddings = await this.embed(slices.map(slice => slice.text))
    const chunkIds = slices.map((_slice, index) => chunkIdOf(documentId, index))
    for (let index = 0; index < slices.length; index += 1) {
      await this.chunks.put(chunkKey(trimmedLibrary, chunkIds[index]!), {
        library: trimmedLibrary,
        chunkId: chunkIds[index]!,
        documentId,
        seq: index,
        text: slices[index]!.text,
        embedding: embeddings[index]!,
      })
```

</details>

**依据 3 · 源码核查**：[src/index.ts:475-522](https://github.com/PerryLink/dsh-library/blob/e296d8f6670423707a8b24486eb7bd2d9cb493ea/src/index.ts#L475-L522)

检索融合分支与多样性筛选。

<details>
<summary>查看原文（48行）</summary>

```text
    const k = topK ?? this.config.search.topK
    const expansion = expandQuery(query)
    const queryEmbedding = (await this.embed([query]))[0]!
    const records = this.chunksOf(trimmedLibrary)
    const semanticScores = new Map(records.map(chunk => [chunk.chunkId, cosine(queryEmbedding, chunk.embedding)]))
    const keywordScores = new Map(records.map(chunk => [chunk.chunkId, scoreRelevance(expansion.lexicalQuery, chunk.text)]))
    const bm25Scores = new Bm25Index(records.map(chunk => ({ id: chunk.chunkId, text: chunk.text }))).score(expansion.lexicalQuery)
    let candidates: Candidate[]
    if (this.config.search.fusion === 'rrf') {
      const rankOf = (scores: ReadonlyMap<string, number>): Map<string, number> => {
        const ranked = [...scores.entries()]
          .filter(([, score]) => score > 0)
          .sort((left, right) => right[1] - left[1] || left[0].localeCompare(right[0]))
        return new Map(ranked.map(([id], index) => [id, index]))
      }
      const bm25Rank = rankOf(bm25Scores)
      const semanticRank = rankOf(semanticScores)
      const fused = new Map<string, number>()
      for (const record of records) {
        let score = 0
        const bm25Position = bm25Rank.get(record.chunkId)
        if (bm25Position !== undefined) score += 1 / (RRF_K + bm25Position)
        const semanticPosition = semanticRank.get(record.chunkId)
        if (semanticPosition !== undefined) score += 1 / (RRF_K + semanticPosition)
        fused.set(record.chunkId, score)
      }
      const max = Math.max(...fused.values(), 0)
      candidates = records.map(record => ({ chunk: record, hybrid: max === 0 ? 0 : (fused.get(record.chunkId) ?? 0) / max }))
    } else {
      candidates = records.map(chunk => {
        const semantic = semanticScores.get(chunk.chunkId) ?? 0
        const keyword = keywordScores.get(chunk.chunkId) ?? 0
        const hybrid = this.config.search.hybridWeight * semantic + (1 - this.config.search.hybridWeight) * keyword
        return { chunk, hybrid }
      })
    }
    const reranked = maximalMarginalRelevance(
      candidates.map(candidate => ({
        id: candidate.chunk.chunkId,
        relevance: candidate.hybrid,
        chunk: candidate.chunk,
        similarityTo: other => cosine(candidate.chunk.embedding, (other as unknown as { chunk: ChunkRecord }).chunk.embedding),
      })),
      this.config.search.diversityLambda,
      Math.min(candidates.length, MAX_CANDIDATE_BOUND, Math.max(1, k)),
    )
    const filtered = reranked
      .filter(entry => entry.relevance >= this.config.search.minRelevance)
```

</details>

**依据 4 · 源码核查**：[src/index.ts:935-958](https://github.com/PerryLink/dsh-library/blob/e296d8f6670423707a8b24486eb7bd2d9cb493ea/src/index.ts#L935-L958)

注入需调用者选择并受字符预算限制。

<details>
<summary>查看原文（24行）</summary>

```text
      const wantInject = parsed.inject === true && config.injection.enabled
      let injected = false
      let page = ''
      if (wantInject && hits.length > 0 && exec.agent !== undefined) {
        const id = injectId()
        page = hits.map((hit, index) => `[${index + 1}] ${hit.snippet}`).join('\n\n')
        if (page.length > config.injection.maxChars) {
          page = `${page.slice(0, config.injection.maxChars - 1)}…`
        }
        const message: UserMessage = {
          id: MessageId(`library-inject-${id}`),
          role: 'user',
          content: [{ type: 'text', text: `Library results for ${JSON.stringify(parsed.query)} (library ${parsed.library}, injectId ${id}):\n\n${page}` }],
          source: { kind: 'dsh-library' },
        }
        exec.agent.inject(message)
        audit(exec, 'library/inject', {
          injectId: id,
          library: parsed.library,
          query: parsed.query,
          chunks: hits.map(hit => hit.chunkId),
          chars: page.length,
        })
        injected = true
```

</details>

#### 缺口

- 没有真实文档集合的准确率和响应延迟。
  **影响**：不能保证关键词与语义融合优于普通搜索。
  **进一步探讨**：用一份有已知证据段的手册比对人工、关键词和混合结果。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 引用检查和移除后的结果可以被当成事实校验或彻底删除吗？

**研究主题**：缺陷与关键质疑、工程质量与复用、贡献与相对优势

#### 完整回答

引用检查为给定查询重新检索并按名次重新给来源编号，再检查引用附近文字与片段的模糊和语义分数；它可发现部分内容错配，但没绑定用户最初所见的结果页。若索引或排序变化，同一编号可指向别处，分数也不是事实蕴含。移除按文档记录删已登记分块并对同库剩余片段抽样检查签名，观察到的残留可提示重叠，未命中只对应抽样和可见存储。原文件、会话已注入消息、备份及异常后的孤块须各自处理。索引写入为多次 put，不能仅凭这段实现宣称原子替换。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:556-584](https://github.com/PerryLink/dsh-library/blob/e296d8f6670423707a8b24486eb7bd2d9cb493ea/src/index.ts#L556-L584)

引用检查重跑查询并按索引绑定来源编号。

<details>
<summary>查看原文（29行）</summary>

```text
  async citeCheck(library: string, query: string, answer: string): Promise<LibraryCiteReport> {
    const trimmedLibrary = assertLibraryName(library)
    const hits = await this.search(trimmedLibrary, query, 20)
    const sources: Record<string, string> = {}
    const byId = new Map<string, LibrarySearchHit>()
    hits.forEach((hit, index) => {
      sources[String(index + 1)] = this.chunks.get(chunkKey(trimmedLibrary, hit.chunkId))?.text ?? hit.snippet
      byId.set(String(index + 1), hit)
    })
    const fuzzy = validateCitations(answer, sources, this.config.citation.minScore)
    const semantic = verifyReferences(
      answer,
      hits.map((_hit, index) => ({ id: index + 1, content: sources[String(index + 1)]! })),
      { threshold: this.config.citation.minSemantic, dims: this.config.embedding.dims },
    )
    const semanticById = new Map(semantic.details.map(detail => [String(detail.refId), detail]))
    const details: LibraryCiteVerdict[] = fuzzy.results.map(match => {
      const source = byId.get(match.number)
      const semanticDetail = semanticById.get(match.number)
      const valid = match.is_valid && (semanticDetail?.status ?? 'missing') === 'valid'
      return {
        citation: `[${match.number}]`,
        sourceDocumentId: source?.documentId ?? '',
        sourceSeq: source?.seq ?? -1,
        valid,
        fuzzyScore: match.score,
        semanticSimilarity: semanticDetail?.similarity ?? 0,
        reason: source === undefined ? 'Source not found' : valid ? '' : match.reason || 'Low semantic similarity',
      }
```

</details>

**依据 2 · 源码核查**：[src/index.ts:405-434](https://github.com/PerryLink/dsh-library/blob/e296d8f6670423707a8b24486eb7bd2d9cb493ea/src/index.ts#L405-L434)

删除记录后检查本库剩余分块的样本。

<details>
<summary>查看原文（30行）</summary>

```text
  async remove(library: string, documentId: string): Promise<LibraryRemoveResult> {
    const trimmedLibrary = assertLibraryName(library)
    const record = this.documents.get(documentKey(trimmedLibrary, documentId))
    if (record === undefined) {
      throw new Error(`document ${JSON.stringify(documentId)} does not exist in library ${JSON.stringify(trimmedLibrary)}`)
    }
    const removedTexts: string[] = []
    for (const chunkId of record.chunks) {
      const chunk = this.chunks.get(chunkKey(trimmedLibrary, chunkId))
      if (chunk !== undefined) removedTexts.push(chunk.text)
      await this.chunks.delete(chunkKey(trimmedLibrary, chunkId))
    }
    await this.documents.delete(documentKey(trimmedLibrary, documentId))
    const remaining = [...this.chunks.entries()]
      .filter(([key]) => key.startsWith(`${trimmedLibrary}:`))
      .map(([, chunk]) => ({ id: chunk.chunkId, text: chunk.text }))
    const report = verifyPurge(remaining, removedTexts.join('\n'), {
      signatureLength: this.config.purge.signatureLength,
      maxProbes: this.config.purge.maxProbes,
    })
    const id = purgeId()
    await this.purges.put(id, {
      purgeId: id,
      library: trimmedLibrary,
      documentId,
      passed: report.passed,
      totalFound: report.totalFound,
      at: Date.now(),
    })
    return { library: trimmedLibrary, documentId, removedChunks: record.chunks.length, purgePassed: report.passed, purgeTotalFound: report.totalFound }
```

</details>

**依据 3 · 源码核查**：[src/index.ts:362-385](https://github.com/PerryLink/dsh-library/blob/e296d8f6670423707a8b24486eb7bd2d9cb493ea/src/index.ts#L362-L385)

逐块保存，再保存文档记录。

<details>
<summary>查看原文（24行）</summary>

```text
    const slices = chunkText(content, this.config.chunkSize, this.config.chunkOverlap)
    const embeddings = await this.embed(slices.map(slice => slice.text))
    const chunkIds = slices.map((_slice, index) => chunkIdOf(documentId, index))
    for (let index = 0; index < slices.length; index += 1) {
      await this.chunks.put(chunkKey(trimmedLibrary, chunkIds[index]!), {
        library: trimmedLibrary,
        chunkId: chunkIds[index]!,
        documentId,
        seq: index,
        text: slices[index]!.text,
        embedding: embeddings[index]!,
      })
    }
    await this.documents.put(documentKey(trimmedLibrary, documentId), {
      library: trimmedLibrary,
      documentId,
      name: docName.trim() || documentId,
      contentHash: documentId,
      chunks: chunkIds,
      chars: content.length,
      createdAt: Date.now(),
      embedderId,
      chunkSize: this.config.chunkSize,
      chunkOverlap: this.config.chunkOverlap,
```

</details>

#### 缺口

- 未查到运行时崩溃和存储层恢复证据。
  **影响**：不能把抽样通过用于删除合规证明。
  **进一步探讨**：用可弃的重复文档检查索引、普通文件、会话与备份的独立留存。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 使用内置或可选嵌入时，数据流和总成本怎样变化？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

装载需要 DSH 存储域、tools、commands，导入单独需要 fs。内置哈希返回固定维度、无需模型下载但表达能力有限。命令方案需要宿主 subprocess，远程兼容 API 模式需要环境中凭据和目标可用；Ollama 模式在探测无法满足时降级到内置哈希。仓库清单里的 network:none 不能据此推断所有可选模式离线。首次需建立小库、核数据和模式；持续要看缓存、重复分块、语料变更和服务成本，现金与人工量级均未知。建议先用能公开的 Markdown 在隔离配置测试内置模式与手工回查，注入或外部嵌入前确认文档授权。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:669-679](https://github.com/PerryLink/dsh-library/blob/e296d8f6670423707a8b24486eb7bd2d9cb493ea/src/index.ts#L669-L679)

打开索引域并配置卸载关闭。

<details>
<summary>查看原文（11行）</summary>

```text
export async function apply(ctx: Context, config: Config = {}): Promise<void> {
  const resolved = resolveConfig(config)
  const domain = await ctx.storageDomain.open(libraryDomainSpec)
  ctx.effect(() => () => domain.close(), 'dsh-library: storage domain')
  const deps = await storeDepsOf(ctx, resolved)
  // A02: the dependency resolution opens an await window. If the fiber was
  // disposed while it ran, every later `ctx.effect` would throw
  // INACTIVE_EFFECT and the tool/command registrations would be lost (and a
  // remount would re-open the domain on top of a live one). Stop here instead:
  // the domain effect above already closed the handle with the fiber.
  if (ctx.fiber.uid === null) return
```

</details>

**依据 2 · 源码核查**：[src/index.ts:697-708](https://github.com/PerryLink/dsh-library/blob/e296d8f6670423707a8b24486eb7bd2d9cb493ea/src/index.ts#L697-L708)

注册宿主工具与命令。

<details>
<summary>查看原文（12行）</summary>

```text
  const store = new LibraryStore(domain, resolved, deps)
  const services: LibraryServices = { ctx, config: resolved, store }

  // Service Provider — registers the tool family and the /library command through ctx.tools/ctx.commands effects.
  for (const tool of allTools(services)) {
    ctx.effect(() => ctx.tools.register(tool), `dsh-library: ${tool.name} tool`)
  }

  ctx.effect(() => ctx.commands.register({
    name: 'library',
    description: 'Local knowledge base: list libraries, count chunks, and check index health',
    handler: async (invocation: CommandInvocation) => {
```

</details>

**依据 3 · 源码核查**：[src/embedding.ts:417-464](https://github.com/PerryLink/dsh-library/blob/e296d8f6670423707a8b24486eb7bd2d9cb493ea/src/embedding.ts#L417-L464)

命令、兼容 API、Ollama 和哈希分支及失败处理。

<details>
<summary>查看原文（48行）</summary>

```text
  if (config.provider === 'command') {
    if (subprocess === undefined) {
      throw new Error('dsh-library: embedding.provider=command but ctx.subprocess is not mounted — the external embedder cannot run')
    }
    return {
      embedder: new CommandEmbedder(
        subprocess,
        splitCommandLine(config.command!),
        cwd,
        config.dims,
        { timeoutMs: config.timeoutMs, graceMs: config.graceMs, maxOutputBytes: config.maxOutputBytes },
        config.maxBatchItems,
      ),
      degraded: false,
    }
  }
  if (config.provider === 'openai') {
    const apiKey = process.env[config.openaiApiKeyEnv]
    if (apiKey === undefined || apiKey.trim() === '') {
      throw new Error(`dsh-library: embedding.provider=openai requires ${config.openaiApiKeyEnv} in the environment (the key is never stored in config)`)
    }
    return {
      embedder: new OpenAiEmbedder(
        config.openaiBaseUrl,
        config.openaiModel,
        apiKey.trim(),
        config.dims,
        config.timeoutMs,
        config.maxBatchItems,
      ),
      degraded: false,
    }
  }
  if (config.provider === 'ollama') {
    const dims = await probeOllama(config.ollamaUrl, config.ollamaModel, config.timeoutMs)
    if (dims === undefined) {
      return {
        embedder: new HashEmbedder(config.dims),
        degraded: true,
        reason: `ollama unavailable at ${config.ollamaUrl} (model ${config.ollamaModel}); degraded to the built-in hash embedder`,
      }
    }
    return {
      embedder: new OllamaEmbedder(config.ollamaUrl, config.ollamaModel, dims, config.timeoutMs, config.maxBatchItems),
      degraded: false,
    }
  }
  return { embedder: new HashEmbedder(config.dims), degraded: false }
```

</details>

**依据 4 · 源码核查**：[package.json:65-72](https://github.com/PerryLink/dsh-library/blob/e296d8f6670423707a8b24486eb7bd2d9cb493ea/package.json#L65-L72)

包清单的权限声明。

```text
    "permissions": [
      "fs:read",
      "subprocess:spawn",
      "session:append",
      "storage:write",
      "network:none",
      "native-code:none"
    ],
```

#### 缺口

- 未验证每种模式的价格、运行性能或网络传输结果。
  **影响**：敏感数据与大文档采用需先独立确认。
  **进一步探讨**：固定内置模式测临时库，分别标记文档体积、首查和后续延迟。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 绑定搜索输出与引用，再让删除可回读，是否减少错误信心？

**研究主题**：新假设与验证、工程质量与复用

#### 完整回答

待验证办法是保存检索页的有界结果标识和源版本，引用验证复用该页而非查当下排序，同时把移除的索引抽样结果与来源文件、会话和备份范围分开。用同一样本分别做资料更新前后和重复片段删除对照，检查可解释错误是否减少。若快照留存本身变成敏感索引残留，或没有提高归因正确性，则保留人工核对而不引入默认留存。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:556-575](https://github.com/PerryLink/dsh-library/blob/e296d8f6670423707a8b24486eb7bd2d9cb493ea/src/index.ts#L556-L575)

原有引用重新计算页的对照基线。

<details>
<summary>查看原文（20行）</summary>

```text
  async citeCheck(library: string, query: string, answer: string): Promise<LibraryCiteReport> {
    const trimmedLibrary = assertLibraryName(library)
    const hits = await this.search(trimmedLibrary, query, 20)
    const sources: Record<string, string> = {}
    const byId = new Map<string, LibrarySearchHit>()
    hits.forEach((hit, index) => {
      sources[String(index + 1)] = this.chunks.get(chunkKey(trimmedLibrary, hit.chunkId))?.text ?? hit.snippet
      byId.set(String(index + 1), hit)
    })
    const fuzzy = validateCitations(answer, sources, this.config.citation.minScore)
    const semantic = verifyReferences(
      answer,
      hits.map((_hit, index) => ({ id: index + 1, content: sources[String(index + 1)]! })),
      { threshold: this.config.citation.minSemantic, dims: this.config.embedding.dims },
    )
    const semanticById = new Map(semantic.details.map(detail => [String(detail.refId), detail]))
    const details: LibraryCiteVerdict[] = fuzzy.results.map(match => {
      const source = byId.get(match.number)
      const semanticDetail = semanticById.get(match.number)
      const valid = match.is_valid && (semanticDetail?.status ?? 'missing') === 'valid'
```

</details>

**依据 2 · 源码核查**：[src/index.ts:418-433](https://github.com/PerryLink/dsh-library/blob/e296d8f6670423707a8b24486eb7bd2d9cb493ea/src/index.ts#L418-L433)

清除诊断只针对当下剩余片段。

<details>
<summary>查看原文（16行）</summary>

```text
    const remaining = [...this.chunks.entries()]
      .filter(([key]) => key.startsWith(`${trimmedLibrary}:`))
      .map(([, chunk]) => ({ id: chunk.chunkId, text: chunk.text }))
    const report = verifyPurge(remaining, removedTexts.join('\n'), {
      signatureLength: this.config.purge.signatureLength,
      maxProbes: this.config.purge.maxProbes,
    })
    const id = purgeId()
    await this.purges.put(id, {
      purgeId: id,
      library: trimmedLibrary,
      documentId,
      passed: report.passed,
      totalFound: report.totalFound,
      at: Date.now(),
    })
```

</details>

#### 缺口

- 没有新机制和成对运行结果。
  **影响**：不能判定是否值得增加索引快照及敏感数据。
  **进一步探讨**：在可弃文档与会话中比较真实命中和残留。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
