# DSH Zotero

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[49d1cc3](https://github.com/Hongcheng-LI/dsh-zotero/tree/49d1cc3c25e5389f1cdab23afc823a209d7f4180)

<!-- BEGIN META -->
[![GitHub ★ 27](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=27&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Hongcheng-LI/dsh-zotero) [![npm 30d 2,025](https://img.shields.io/static/v1?label=npm+30d&message=2%2C025&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-zotero-local) [![最新发布 2026-11-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-zotero-local)
<!-- END META -->

> **功能**：让 DSH 检索已获准访问的 Zotero 库与相关段落，并可用 Zotero 本地授权写回笔记。

> **亮点**：[Q01](#research-q01) 用相关段落和来源缩短文献回查。

> **主要限制**：[Q02](#research-q02) 何处会生成附件副本、缓存或修改文献？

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
  - [Q01 · 对已有 Zotero 库的研究者，插件把哪些检索步骤并入 DSH？](#detail-section-11)
  - [Q02 · 读取、下载与写回产生哪些不同的副作用？](#detail-section-12)
  - [Q03 · 如何验证有用并安全退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 在会话中核对已有文献的原文依据。

人工搜 Zotero、打开 PDF、复制引用到模型会话。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 来源检索 | 段落和引文追溯 | 库运行且文档有可读文字 |
| 写回 | 保存笔记和批注 | 由 Zotero 授权 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 运行中的 Zotero 本地 API | 是 | 访问文献库 | 回人工工具 |
| PDF 文本 | 段落需要 | 排序和定位 | 人工读原文 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 检索 | 在测试库找已知结论 | 回查原文 |
| 退出 | 停用并核文件与许可 | 收回额外授权 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 本地文献与模型 | 对比来源准确性 | 用时未知 |
| 维护 | 附件副本与缓存 | 权限和恢复核对 | 存储开销未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 回查 | 按关键词定位来源段落 | 真实精度 |
| 治理 | 按读写区分 | 部署效果 |

> **思考**：[Q02](#research-q02) 何处会生成附件副本、缓存或修改文献？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 用相关段落和来源缩短文献回查。

读接口、文件副作用和写许可分别核查。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 何处会生成附件副本、缓存或修改文献？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 公开文献先验。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，真实库检索与授权未验。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/files.ts、src/index.ts、src/retrieve.ts、src/zotero-client.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 DSH 插件与本地库普通授权用法。
- 下一步：静读，未运行目标。

**分析版本**

- **仓库**：[Hongcheng-LI/dsh-zotero](https://github.com/Hongcheng-LI/dsh-zotero)
- **版本号**：0.4.0（[固定提交 49d1cc3](https://github.com/Hongcheng-LI/dsh-zotero/tree/49d1cc3c25e5389f1cdab23afc823a209d7f4180)）
- **版本日期**：2026-11-05（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 能减少已知文献定位时间。

静读，未运行目标。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 9 | 2241 | 2092 | 151 | — |
| .md | source | 3 | 225 | — | — | 3539 |
| .ts | source | 9 | 2776 | 2423 | 192 | — |
| .mjs | test | 4 | 1054 | 927 | 60 | — |
| .mjs | source | 3 | 552 | 466 | 58 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/Hongcheng-LI/dsh-zotero/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：初次研究固定 49d1cc3c25e5389f1cdab23afc823a209d7f4180，回答文献任务、文件与授权、采用退出。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 对已有 Zotero 库的研究者，插件把哪些检索步骤并入 DSH？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

使用者在 DSH 直接检索原有文献库，获取会话所需条目和相关段落。检索采取 BM25 风格词项重合，返回用于人工复核的片段和来源；实际效果依赖文献可提取文本、查询词和来源范围。缺全文、扫描件等仍要回到 Zotero 查看原 PDF。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:17-20](https://github.com/Hongcheng-LI/dsh-zotero/blob/49d1cc3c25e5389f1cdab23afc823a209d7f4180/cordis.patch.yml#L17-L20)

挂载 Zotero 模型工具

```text
- insert:
    - id: tool-zotero
      name: dsh-zotero-local
      config: {}
```

**依据 2 · 源码核查**：[src/index.ts:438-463](https://github.com/Hongcheng-LI/dsh-zotero/blob/49d1cc3c25e5389f1cdab23afc823a209d7f4180/src/index.ts#L438-L463)

注册分类和检索

<details>
<summary>查看原文（26行）</summary>

```text
  ctx.tools.register({
    name: 'zotero_collections',
    description:
      'List the collections (folders) of the Zotero library, with their keys and item counts. Use a returned collectionKey as the collection argument of zotero_search to scope a search. Requires Zotero 7+ (tested on 9.x) running locally with "Allow other applications on this computer" enabled.',
    parameters: {
      type: 'object',
      properties: {},
    },
    output: {
      schema: { type: 'object', properties: { collections: { type: 'array', items: { type: 'object', additionalProperties: true } } } },
      render: (_args: unknown, value: unknown) => renderCollections(value as ZoteroCollectionsResult),
    },
    async execute() {
      return { collections: await client.collections() }
    },
  })

  ctx.tools.register({
    name: 'zotero_search',
    description:
      'Search the local Zotero library by keyword (title/creator/year, Zotero quick-search), with filters for item type, collection, tag and publication year range, plus sorting and pagination. Control payload size with mode. Returns compact rows with item keys; use zotero_item with a key for full metadata and attachments.',
    parameters: {
      type: 'object',
      properties: {
        query: { type: 'string', description: 'Quick-search keyword (title, creator, year...); omit to list items (with filters applied)' },
        itemType: { type: 'string', description: 'Zotero item type filter, e.g. "journalArticle", "book"' },
```

</details>

**依据 3 · 源码核查**：[src/index.ts:1088-1129](https://github.com/Hongcheng-LI/dsh-zotero/blob/49d1cc3c25e5389f1cdab23afc823a209d7f4180/src/index.ts#L1088-L1129)

工具查询限定素材并返回相关段落

<details>
<summary>查看原文（42行）</summary>

```text
    name: 'zotero_retrieve',
    description:
      'Retrieve the most query-relevant passages from one Zotero item, ranked across its PDF full text (with page anchors), child notes and PDF annotations. Use it for precise quoting with page numbers, or answering "where does this paper say X".',
    parameters: {
      type: 'object',
      properties: {
        itemKey: { type: 'string', description: 'Item key (from zotero_search)' },
        query: { type: 'string', description: 'What to look for, Chinese or English; e.g. "纳米载体的副作用" or "immune related adverse events"' },
        sources: { type: 'array', items: { type: 'string' }, description: 'Which sources to search: fulltext | notes | annotations (default: all three)' },
        topK: { type: 'integer', description: 'Max passages to return, 1-20, default 8' },
        attachmentKey: { type: 'string', description: 'Limit fulltext/annotations to one attachment (from zotero_item)' },
      },
      required: ['itemKey', 'query'],
    },
    output: {
      schema: {
        type: 'object',
        properties: {
          itemKey: { type: 'string' },
          title: { type: 'string' },
          query: { type: 'string' },
          count: { type: 'integer' },
          sourcesUsed: { type: 'array', items: { type: 'string' } },
          passages: { type: 'array', items: { type: 'object', additionalProperties: true } },
        },
      },
      render: (_args: unknown, value: unknown) => renderRetrieve(value as ZoteroRetrieveResult),
    },
    async execute(rawArgs: unknown) {
      const args = rawArgs as { itemKey?: string; query?: string; sources?: unknown; topK?: number; attachmentKey?: string }
      const itemKey = requireKey(args.itemKey, 'itemKey')
      const query = (args.query ?? '').trim()
      if (query === '') throw new Error('query 不能为空（说明要找什么）')
      const attachmentKey =
        args.attachmentKey && args.attachmentKey.trim() !== '' ? requireKey(args.attachmentKey, 'attachmentKey') : undefined
      const { item } = await client.item(itemKey)
      const sources = parseSources(args.sources)
      const { passages, sourcesUsed } = await gatherPassages(itemKey, query, sources, attachmentKey)
      const topK = clampInt(args.topK, 8, 1, 20)
      const top = passages.slice(0, topK)
      return { itemKey, title: item.title, query, count: top.length, sourcesUsed, passages: top }
    },
```

</details>

**依据 4 · 源码核查**：[src/retrieve.ts:85-117](https://github.com/Hongcheng-LI/dsh-zotero/blob/49d1cc3c25e5389f1cdab23afc823a209d7f4180/src/retrieve.ts#L85-L117)

BM25 风格词项匹配

<details>
<summary>查看原文（33行）</summary>

```text
 * Rank passages against a query with a light BM25-style tf-idf overlap score.
 * Returns passages sorted by score descending (stable for ties: earlier wins).
 */
export function scorePassages(passages: PassageInput[], query: string): ScoredPassage[] {
  const pool = passages.slice(0, MAX_PASSAGES_FOR_SCORING)
  if (pool.length === 0) return []
  const queryTerms = tokenize(query)
  if (queryTerms.length === 0) {
    return pool.map((p, index) => ({ ...p, score: pool.length - index }))
  }
  const docTerms = pool.map((p) => tokenize(p.text))
  const docFreq = new Map<string, number>()
  for (const terms of docTerms) {
    for (const term of new Set(terms)) docFreq.set(term, (docFreq.get(term) ?? 0) + 1)
  }
  const idf = (term: string): number => Math.log(1 + pool.length / (docFreq.get(term) ?? 0))
  const scored = pool.map((passage, index) => {
    const tf = new Map<string, number>()
    for (const term of docTerms[index]) tf.set(term, (tf.get(term) ?? 0) + 1)
    let score = 0
    for (const term of queryTerms) {
      const freq = tf.get(term)
      if (!freq) continue
      score += (1 + Math.log(freq)) * idf(term)
    }
    // Small bonus when the passage contains an exact phrase fragment of the query.
    const phrase = query.trim().toLowerCase()
    if (phrase.length >= 8 && passage.text.toLowerCase().includes(phrase)) score += 1.5
    return { ...passage, score: Math.round(score * 1000) / 1000 }
  })
  return scored.sort((a, b) => b.score - a.score)
}

```

</details>

#### 缺口

- 无相关性或命中率实测
  **影响**：无法保证多语种、扫描件覆盖
  **进一步探讨**：用已知段落对照人工和插件并回原文

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 读取、下载与写回产生哪些不同的副作用？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

本地 API 读取与笔记写入的授权分别处理。插件从 PDF 提取时可生成全文缓存，下载会将副本留在指定目录、会话目录或进程目录，不能把从模型读文献当作没有任何文件写入。写回笔记含更新与删除能力，使用已明确授予的 Zotero 本地写权；许可可由 Zotero 侧持久化后被插件使用。模型看到的文献内容也应按会话和模型的处理政策核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:338-356](https://github.com/Hongcheng-LI/dsh-zotero/blob/49d1cc3c25e5389f1cdab23afc823a209d7f4180/src/index.ts#L338-L356)

本地 PDF 读取及缓存生成

<details>
<summary>查看原文（19行）</summary>

```text
    // 首选：/file 端点 302 的 Location 就是附件本地路径，.zotero-ft-cache 与其同目录
    const location = await client.attachmentFilePath(target.key).catch(() => null)
    if (location?.startsWith('file:')) {
      const filePath = fileUrlToPath(location)
      const cache = await readFulltextFile(join(dirname(filePath), '.zotero-ft-cache'))
      if (cache) return cacheHit(cache)
      if (existsSync(filePath)) {
        const { size } = await stat(filePath)
        // 缓存未命中：现场解析 PDF（pdfjs-dist，按页解析保留页界），并写缓存加速下次
        if ((target.contentType ?? '').includes('pdf') || /\.pdf$/i.test(filePath)) {
          try {
            const pages = await extractPdfPages(filePath)
            const extracted = pages.filter((p) => p !== '').join('\n')
            if (extracted.trim() !== '') {
              await writeFile(join(dirname(filePath), '.zotero-ft-cache'), extracted, 'utf8').catch(() => {})
              const truncated = extracted.length > resolved.maxFulltextChars
              return {
                mode: 'text',
                attachmentKey: target.key,
```

</details>

**依据 2 · 源码核查**：[src/files.ts:13-36](https://github.com/Hongcheng-LI/dsh-zotero/blob/49d1cc3c25e5389f1cdab23afc823a209d7f4180/src/files.ts#L13-L36)

附件写到配置目录或会话目录

<details>
<summary>查看原文（24行）</summary>

```text
/** 把附件字节写到下载目录（配置）或会话工作区，返回绝对路径；同名冲突时自动加序号 */
export async function writeAttachment(
  filename: string,
  bytes: Uint8Array,
  downloadDir: string | undefined,
  cwd: string | undefined,
): Promise<string> {
  const safeName = filename.replace(/[\\/:*?"<>|]/g, '_').slice(0, 180) || 'attachment.bin'
  const dir = downloadDir ? resolve(downloadDir) : cwd ? resolve(cwd) : process.cwd()
  await mkdir(dir, { recursive: true })
  const { basename, extname } = await import('node:path')
  const ext = extname(safeName)
  const base = basename(safeName, ext).slice(0, Math.max(1, 180 - ext.length))
  let target = join(dir, `${base}${ext}`)
  for (let i = 1; i < 100; i++) {
    try {
      await writeFile(target, bytes, { flag: 'wx' })
      return target
    } catch (error) {
      if ((error as NodeJS.ErrnoException).code !== 'EEXIST') throw error
      target = join(dir, `${base}(${i})${ext}`)
    }
  }
  throw new Error('附件文件名冲突过多，请换个下载目录（downloadDir）')
```

</details>

**依据 3 · 源码核查**：[src/zotero-client.ts:120-142](https://github.com/Hongcheng-LI/dsh-zotero/blob/49d1cc3c25e5389f1cdab23afc823a209d7f4180/src/zotero-client.ts#L120-L142)

读写凭据分开

<details>
<summary>查看原文（23行）</summary>

```text
  /** 解析写密钥：显式配置 > Zotero profile 中「始终允许」持久化的 key。 */
  private writeKey(): string | undefined {
    if (this.apiKey) return this.apiKey
    const stored = readStoredLocalAPIKey({ dataDir: this.cfg.dataDir })
    if (stored) {
      this.apiKey = stored
      return stored
    }
    return undefined
  }

  private async request(path: string, init: RequestInit = {}): Promise<Response> {
    const url = `${this.cfg.baseUrl}/api/${this.cfg.libraryPath}${path}`
    const method = (init.method ?? 'GET').toUpperCase()
    const isWrite = method === 'POST' || method === 'PUT' || method === 'PATCH' || method === 'DELETE'
    const headers = new Headers(init.headers)
    headers.set('Zotero-Allowed-Request', 'true')
    if (isWrite) {
      const sid = await this.ensureServerId()
      if (sid) headers.set('Zotero-Server-ID', sid)
      const key = this.writeKey()
      if (key) headers.set('Zotero-API-Key', key)
    }
```

</details>

**依据 4 · 源码核查**：[src/zotero-client.ts:190-210](https://github.com/Hongcheng-LI/dsh-zotero/blob/49d1cc3c25e5389f1cdab23afc823a209d7f4180/src/zotero-client.ts#L190-L210)

写许可由 Zotero 用户对话授予

<details>
<summary>查看原文（21行）</summary>

```text
  /**
   * 触发 Zotero 桌面端的「本地 API 授权」弹窗，返回写密钥。
   * 端点 /api/local/authorize 不在 /api/<libraryPath> 下，故直接 fetch，不走 request()。
   * 用户点「始终允许」→ remember=true，key 由 Zotero 持久化到 <profile>/localAPIKeys.json；
   * 点「允许」→ 一次性 key，首次成功写入后即被消费，下次写会 401。
   */
  async authorize(appName = 'dsh-zotero'): Promise<{ key: string; remember: boolean }> {
    const url = `${this.cfg.baseUrl}/api/local/authorize`
    const headers: Record<string, string> = {
      'Zotero-Allowed-Request': 'true',
      'Content-Type': 'application/json',
    }
    const sid = await this.ensureServerId()
    if (sid) headers['Zotero-Server-ID'] = sid
    let response: Response
    try {
      response = await fetch(url, {
        method: 'POST',
        headers,
        body: JSON.stringify({ appName }),
        signal: AbortSignal.timeout(this.cfg.authorizeTimeoutMs),
```

</details>

**依据 5 · 源码核查**：[src/index.ts:746-788](https://github.com/Hongcheng-LI/dsh-zotero/blob/49d1cc3c25e5389f1cdab23afc823a209d7f4180/src/index.ts#L746-L788)

会话工具可请求笔记更新或删除

<details>
<summary>查看原文（43行）</summary>

```text
    name: 'zotero_note',
    description:
      'Write notes to Zotero: create a child note under an item, or append to / update / delete an existing note (noteKeys from zotero_notes). Only write notes the user asked for; never invent content.',
    parameters: {
      type: 'object',
      properties: {
        action: { type: 'string', description: 'create (default) | append | update | delete' },
        itemKey: { type: 'string', description: 'Parent item key, required for create (from zotero_search)' },
        noteKey: { type: 'string', description: 'Note key, required for append/update/delete (from zotero_notes)' },
        text: { type: 'string', description: 'Note body; HTML tags allowed. Required for create/append/update' },
        tags: { type: 'array', items: { type: 'string' }, description: 'Optional tags (create/update)' },
      },
    },
    output: {
      schema: {
        type: 'object',
        properties: { action: { type: 'string' }, parentKey: { type: 'string' }, noteKey: { type: 'string' } },
      },
      render: (_args: unknown, value: unknown) => renderNote(value as ZoteroNoteResult),
    },
    async execute(rawArgs: unknown) {
      const args = rawArgs as { action?: string; itemKey?: string; noteKey?: string; text?: string; tags?: string[] }
      const action = (args.action ?? 'create') as ZoteroNoteAction
      if (!(['create', 'append', 'update', 'delete'] as const).includes(action)) {
        throw new Error(`action 只能是 create | append | update | delete（收到 "${args.action}"）`)
      }
      const text = (args.text ?? '').trim()
      const tags = Array.isArray(args.tags) ? args.tags : undefined
      if (action === 'create') {
        const itemKey = requireKey(args.itemKey, 'itemKey')
        if (text === '') throw new Error('text 不能为空')
        const noteKey = await client.addNote(itemKey, text, tags)
        return { action, parentKey: itemKey, noteKey }
      }
      const noteKey = requireKey(args.noteKey, 'noteKey')
      if (action === 'delete') {
        await client.deleteNote(noteKey)
        return { action, noteKey }
      }
      if (text === '') throw new Error(`action=${action} 时 text 不能为空`)
      if (action === 'append') await client.appendNote(noteKey, text)
      else await client.updateNote(noteKey, text, tags)
      return { action, noteKey }
```

</details>

#### 缺口

- 无权限拒绝和撤回实测
  **影响**：工作区残留与模型数据流需核
  **进一步探讨**：先用公开资料及读用途验收，写回用专用测试库

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何验证有用并安全退出？

**研究主题**：场景与需求、效果与总成本、采用判断、新假设与验证

#### 完整回答

已有 Zotero 且需在 DSH 回答文献问题的人可观察样本文献检索。相较手工复制，插件返回可带来源位置的查询片段，仍要打开原文确认引文。如果命中片段不能回原文、访问超预期库或出现不需要的写入，退出插件并核附件残留与 Zotero 写授权。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:1088-1129](https://github.com/Hongcheng-LI/dsh-zotero/blob/49d1cc3c25e5389f1cdab23afc823a209d7f4180/src/index.ts#L1088-L1129)

工具查询限定素材并返回相关段落

<details>
<summary>查看原文（42行）</summary>

```text
    name: 'zotero_retrieve',
    description:
      'Retrieve the most query-relevant passages from one Zotero item, ranked across its PDF full text (with page anchors), child notes and PDF annotations. Use it for precise quoting with page numbers, or answering "where does this paper say X".',
    parameters: {
      type: 'object',
      properties: {
        itemKey: { type: 'string', description: 'Item key (from zotero_search)' },
        query: { type: 'string', description: 'What to look for, Chinese or English; e.g. "纳米载体的副作用" or "immune related adverse events"' },
        sources: { type: 'array', items: { type: 'string' }, description: 'Which sources to search: fulltext | notes | annotations (default: all three)' },
        topK: { type: 'integer', description: 'Max passages to return, 1-20, default 8' },
        attachmentKey: { type: 'string', description: 'Limit fulltext/annotations to one attachment (from zotero_item)' },
      },
      required: ['itemKey', 'query'],
    },
    output: {
      schema: {
        type: 'object',
        properties: {
          itemKey: { type: 'string' },
          title: { type: 'string' },
          query: { type: 'string' },
          count: { type: 'integer' },
          sourcesUsed: { type: 'array', items: { type: 'string' } },
          passages: { type: 'array', items: { type: 'object', additionalProperties: true } },
        },
      },
      render: (_args: unknown, value: unknown) => renderRetrieve(value as ZoteroRetrieveResult),
    },
    async execute(rawArgs: unknown) {
      const args = rawArgs as { itemKey?: string; query?: string; sources?: unknown; topK?: number; attachmentKey?: string }
      const itemKey = requireKey(args.itemKey, 'itemKey')
      const query = (args.query ?? '').trim()
      if (query === '') throw new Error('query 不能为空（说明要找什么）')
      const attachmentKey =
        args.attachmentKey && args.attachmentKey.trim() !== '' ? requireKey(args.attachmentKey, 'attachmentKey') : undefined
      const { item } = await client.item(itemKey)
      const sources = parseSources(args.sources)
      const { passages, sourcesUsed } = await gatherPassages(itemKey, query, sources, attachmentKey)
      const topK = clampInt(args.topK, 8, 1, 20)
      const top = passages.slice(0, topK)
      return { itemKey, title: item.title, query, count: top.length, sourcesUsed, passages: top }
    },
```

</details>

**依据 2 · 源码核查**：[src/retrieve.ts:85-117](https://github.com/Hongcheng-LI/dsh-zotero/blob/49d1cc3c25e5389f1cdab23afc823a209d7f4180/src/retrieve.ts#L85-L117)

BM25 风格词项匹配

<details>
<summary>查看原文（33行）</summary>

```text
 * Rank passages against a query with a light BM25-style tf-idf overlap score.
 * Returns passages sorted by score descending (stable for ties: earlier wins).
 */
export function scorePassages(passages: PassageInput[], query: string): ScoredPassage[] {
  const pool = passages.slice(0, MAX_PASSAGES_FOR_SCORING)
  if (pool.length === 0) return []
  const queryTerms = tokenize(query)
  if (queryTerms.length === 0) {
    return pool.map((p, index) => ({ ...p, score: pool.length - index }))
  }
  const docTerms = pool.map((p) => tokenize(p.text))
  const docFreq = new Map<string, number>()
  for (const terms of docTerms) {
    for (const term of new Set(terms)) docFreq.set(term, (docFreq.get(term) ?? 0) + 1)
  }
  const idf = (term: string): number => Math.log(1 + pool.length / (docFreq.get(term) ?? 0))
  const scored = pool.map((passage, index) => {
    const tf = new Map<string, number>()
    for (const term of docTerms[index]) tf.set(term, (tf.get(term) ?? 0) + 1)
    let score = 0
    for (const term of queryTerms) {
      const freq = tf.get(term)
      if (!freq) continue
      score += (1 + Math.log(freq)) * idf(term)
    }
    // Small bonus when the passage contains an exact phrase fragment of the query.
    const phrase = query.trim().toLowerCase()
    if (phrase.length >= 8 && passage.text.toLowerCase().includes(phrase)) score += 1.5
    return { ...passage, score: Math.round(score * 1000) / 1000 }
  })
  return scored.sort((a, b) => b.score - a.score)
}

```

</details>

**依据 3 · 源码核查**：[src/files.ts:13-36](https://github.com/Hongcheng-LI/dsh-zotero/blob/49d1cc3c25e5389f1cdab23afc823a209d7f4180/src/files.ts#L13-L36)

附件写到配置目录或会话目录

<details>
<summary>查看原文（24行）</summary>

```text
/** 把附件字节写到下载目录（配置）或会话工作区，返回绝对路径；同名冲突时自动加序号 */
export async function writeAttachment(
  filename: string,
  bytes: Uint8Array,
  downloadDir: string | undefined,
  cwd: string | undefined,
): Promise<string> {
  const safeName = filename.replace(/[\\/:*?"<>|]/g, '_').slice(0, 180) || 'attachment.bin'
  const dir = downloadDir ? resolve(downloadDir) : cwd ? resolve(cwd) : process.cwd()
  await mkdir(dir, { recursive: true })
  const { basename, extname } = await import('node:path')
  const ext = extname(safeName)
  const base = basename(safeName, ext).slice(0, Math.max(1, 180 - ext.length))
  let target = join(dir, `${base}${ext}`)
  for (let i = 1; i < 100; i++) {
    try {
      await writeFile(target, bytes, { flag: 'wx' })
      return target
    } catch (error) {
      if ((error as NodeJS.ErrnoException).code !== 'EEXIST') throw error
      target = join(dir, `${base}(${i})${ext}`)
    }
  }
  throw new Error('附件文件名冲突过多，请换个下载目录（downloadDir）')
```

</details>

**依据 4 · 源码核查**：[src/zotero-client.ts:120-142](https://github.com/Hongcheng-LI/dsh-zotero/blob/49d1cc3c25e5389f1cdab23afc823a209d7f4180/src/zotero-client.ts#L120-L142)

读写凭据分开

<details>
<summary>查看原文（23行）</summary>

```text
  /** 解析写密钥：显式配置 > Zotero profile 中「始终允许」持久化的 key。 */
  private writeKey(): string | undefined {
    if (this.apiKey) return this.apiKey
    const stored = readStoredLocalAPIKey({ dataDir: this.cfg.dataDir })
    if (stored) {
      this.apiKey = stored
      return stored
    }
    return undefined
  }

  private async request(path: string, init: RequestInit = {}): Promise<Response> {
    const url = `${this.cfg.baseUrl}/api/${this.cfg.libraryPath}${path}`
    const method = (init.method ?? 'GET').toUpperCase()
    const isWrite = method === 'POST' || method === 'PUT' || method === 'PATCH' || method === 'DELETE'
    const headers = new Headers(init.headers)
    headers.set('Zotero-Allowed-Request', 'true')
    if (isWrite) {
      const sid = await this.ensureServerId()
      if (sid) headers.set('Zotero-Server-ID', sid)
      const key = this.writeKey()
      if (key) headers.set('Zotero-API-Key', key)
    }
```

</details>

**依据 5 · 源码核查**：[src/index.ts:746-788](https://github.com/Hongcheng-LI/dsh-zotero/blob/49d1cc3c25e5389f1cdab23afc823a209d7f4180/src/index.ts#L746-L788)

会话工具可请求笔记更新或删除

<details>
<summary>查看原文（43行）</summary>

```text
    name: 'zotero_note',
    description:
      'Write notes to Zotero: create a child note under an item, or append to / update / delete an existing note (noteKeys from zotero_notes). Only write notes the user asked for; never invent content.',
    parameters: {
      type: 'object',
      properties: {
        action: { type: 'string', description: 'create (default) | append | update | delete' },
        itemKey: { type: 'string', description: 'Parent item key, required for create (from zotero_search)' },
        noteKey: { type: 'string', description: 'Note key, required for append/update/delete (from zotero_notes)' },
        text: { type: 'string', description: 'Note body; HTML tags allowed. Required for create/append/update' },
        tags: { type: 'array', items: { type: 'string' }, description: 'Optional tags (create/update)' },
      },
    },
    output: {
      schema: {
        type: 'object',
        properties: { action: { type: 'string' }, parentKey: { type: 'string' }, noteKey: { type: 'string' } },
      },
      render: (_args: unknown, value: unknown) => renderNote(value as ZoteroNoteResult),
    },
    async execute(rawArgs: unknown) {
      const args = rawArgs as { action?: string; itemKey?: string; noteKey?: string; text?: string; tags?: string[] }
      const action = (args.action ?? 'create') as ZoteroNoteAction
      if (!(['create', 'append', 'update', 'delete'] as const).includes(action)) {
        throw new Error(`action 只能是 create | append | update | delete（收到 "${args.action}"）`)
      }
      const text = (args.text ?? '').trim()
      const tags = Array.isArray(args.tags) ? args.tags : undefined
      if (action === 'create') {
        const itemKey = requireKey(args.itemKey, 'itemKey')
        if (text === '') throw new Error('text 不能为空')
        const noteKey = await client.addNote(itemKey, text, tags)
        return { action, parentKey: itemKey, noteKey }
      }
      const noteKey = requireKey(args.noteKey, 'noteKey')
      if (action === 'delete') {
        await client.deleteNote(noteKey)
        return { action, noteKey }
      }
      if (text === '') throw new Error(`action=${action} 时 text 不能为空`)
      if (action === 'append') await client.appendNote(noteKey, text)
      else await client.updateNote(noteKey, text, tags)
      return { action, noteKey }
```

</details>

#### 缺口

- 无命中率、耗时或恢复数据
  **影响**：重复收益暂无法量化
  **进一步探讨**：测试库比较同一结论、授权及退出

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)
