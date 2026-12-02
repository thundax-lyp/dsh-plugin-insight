# DSH 论文伴读与译文版本

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[f48ab5b](https://github.com/GGboya/dsh-paper-reader/tree/f48ab5bdbadc8c845e600ecb1665588404f480e6)

<!-- BEGIN META -->
[![GitHub ★ 67](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=67&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/GGboya/dsh-paper-reader) [![npm 30d 14,644](https://img.shields.io/static/v1?label=npm+30d&message=14%2C644&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@ggboy123/dsh-paper-reader) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@ggboy123/dsh-paper-reader)
<!-- END META -->

> **功能**：在 DSH 读论文、回看页证据并管理译文。

> **亮点**：从阅读会话回读原句，新增可管理的整篇译文版本。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：分块起点及版本选择都能改变看见的内容。[Q03](#research-q03)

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
  - [Q01 · 伴读和新版译文选择各省掉什么？](#detail-section-11)
  - [Q02 · PDF 怎样生成可搜页码并发布新版译文？](#detail-section-12)
  - [Q03 · 论文引用与译文范围有哪些易误认状态？](#detail-section-13)
  - [Q04 · 怎样控制试读成本并验证引用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在长论文中多次提问、查页和复核原文的研究者

在原 PDF 查找并把原句复制到模型会话。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 检索 | 查论文片段及页 | 需转录 |
| 译文 | 发布不同版本 | 需真实模型及存储 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH、可读 PDF 与写入试用库 | 必需 | 转录与阅读 | 回原阅读器 |
| 模型与适用解析器 | 译文或扫描需要 | 翻译与文本提取 | 只用原文 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 导入公开 PDF | 找页证据 | 回到正确原文 |
| 选译文 | 检查活动版本和回切 | 保存原件 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 模型、PDF 与存储 | 对照原句和页码 | 费用未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 回读 | 关键词和页锚可查 | 真实正确率未知 |
| 译文 | 维护活动版本 | 异常与费用未测 |

> **思考**：分块起点及版本选择都能改变看见的内容。[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：从阅读会话回读原句，新增可管理的整篇译文版本。[Q01](#research-q01) [Q02](#research-q02)

转录及页表检索、补丁式伴读 preset、独立活动译文。

<a id="detail-section-5"></a>

### 1.4 主要限制

分块起点及版本选择都能改变看见的内容。[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

经常在 DSH 查阅长论文的研究者，可先用公开小 PDF 验证页码。相比手动复制片段，组件可从原会话检索页证据，并在同一论文管理译文版本。若标题、页码或原文引用不符，就停止自动引用并回原 PDF 查找。 [Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码核查。现场运行、耗时、服务和成本未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/index.ts、src/host.ts、src/tools.ts、src/translation-versions.ts、src/search.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究固定组件与已引证的直接依赖。
- 下一步：已在 DSH 阅读公开论文的用户应先用文本型小 PDF，保留原件与原工具。构造跨页短语和两篇相反结论，逐条回读页码、原句、实际文献。需要译文时另核选定模型、实际费用、同时生成的版本和切回旧版。取消失败或标题、页码和原话错配时，停止自动引用，回原 PDF 查找。

**分析版本**

- **仓库**：[GGboya/dsh-paper-reader](https://github.com/GGboya/dsh-paper-reader)
- **版本号**：1.16.2（[固定提交 f48ab5b](https://github.com/GGboya/dsh-paper-reader/tree/f48ab5bdbadc8c845e600ecb1665588404f480e6)）
- **版本日期**：2026-11-27（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

双 PDF 与跨页对照，可量化错文献、错页和译文退出成本。[Q04](#research-q04)

已在 DSH 阅读公开论文的用户应先用文本型小 PDF，保留原件与原工具。构造跨页短语和两篇相反结论，逐条回读页码、原句、实际文献。需要译文时另核选定模型、实际费用、同时生成的版本和切回旧版。取消失败或标题、页码和原话错配时，停止自动引用，回原 PDF 查找。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 33 | 6188 | — | — | 114690 |
| .mjs | source | 3 | 655 | 543 | 57 | — |
| .js | example | 1 | 9 | 6 | 1 | — |
| .mjs | example | 1 | 60 | 38 | 16 | — |
| .js | source | 1 | 3376 | 2756 | 584 | — |
| .ts | source | 28 | 14127 | 10680 | 2726 | — |
| .mjs | test | 73 | 28908 | 23445 | 3961 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/GGboya/dsh-paper-reader/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 11](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=11&color=737b86&logo=github)](https://github.com/GGboya/dsh-paper-reader/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 11](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=11&color=737b86&logo=github)](https://github.com/GGboya/dsh-paper-reader/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 读论文、回看页证据并管理译文。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 伴读和新版译文选择各省掉什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

在 DSH 内读公开论文、提问和回原文时，可以留在同一阅读器及伴读 preset。新版增加整篇翻译使用当前 Harness 模型的选择，开始时固定选定提供方与模型。相对手找文本、另开译文工具，能将译文和原稿作为一篇论文管理；短篇单处问题仍可直接 PDF 查找。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:7-22](https://github.com/GGboya/dsh-paper-reader/blob/f48ab5bdbadc8c845e600ecb1665588404f480e6/cordis.patch.yml#L7-L22)

独立组件与伴读 preset。

<details>
<summary>查看原文（16行）</summary>

```text
- insert:
    - id: dsh-paper-reader
      name: '@ggboy123/dsh-paper-reader'

    # dsh 0.2.x 的声明式 preset：随 bundle 安装并在 profile 启动时注册，
    # 不再复制到已废弃的 $DSH_HOME/.agent-presets/。
    - id: preset-paper-reader
      name: '@deepseek-ai/dsh-agent-preset'
      config:
        id: paper-reader
        name: 论文伴读
        description: 可选的教练式论文伴读：你先独立阅读，AI 只负责出题、校验和追问薄弱点；每个阶段答好才继续，不灌输内容，只在你真正卡住时才讲解（每篇论文一份 .study.json 学习档案）。
        order: 10
        plugins:
          # persona 是完整系统提示词，屏蔽编码 agent 身份与运行时上下文；
          # 工具面只保留宿主注册的论文工具，不带 bash/fs/todo/web。
```

</details>

**依据 2 · 源码核查**：[src/index.ts:14-22](https://github.com/GGboya/dsh-paper-reader/blob/f48ab5bdbadc8c845e600ecb1665588404f480e6/src/index.ts#L14-L22)

工具和可选 Web 服务实际注册。

```text
export function apply(ctx: Context, config: PluginConfig = {}) {
  registerTools(ctx, config)
  console.log(`[dsh-paper-reader] registered tools: list_papers, transcribe_pdf, search_paper, study_progress, study_update`)

  // webServer 是可选服务（web profile 有，headless 没有）：出现时再挂路由。
  // connection/sessionController/workspaceController/workspaceRegistry 同属 web profile（cordis 要求访问前先声明 inject）。
  // agentDefaultModel + llm 用于「全文翻译默认跟随 Harness」：只读当前选择并调用，不写宿主配置。
  ctx.inject(['webServer', 'connection', 'sessionController', 'workspaceController', 'workspaceRegistry', 'agentDefaultModel', 'llm'], (rctx) => {
    registerRoutes(rctx, config)
```

**依据 3 · 源码核查**：[src/host.ts:1585-1609](https://github.com/GGboya/dsh-paper-reader/blob/f48ab5bdbadc8c845e600ecb1665588404f480e6/src/host.ts#L1585-L1609)

新增整篇译文模型选择与固定模型。

<details>
<summary>查看原文（25行）</summary>

```text
      const { endpoint, source } = await resolveTranslation(config.translate, undefined, body.endpointId)
      if (body.endpointId && source === 'none') {
        json(res, 400, { error: '所选翻译端点不存在或配置不完整，请重新选择', code: 'endpoint-not-found' })
        return
      }
      if (body.endpointId && source !== 'none') await selectTranslateEndpoint(body.endpointId)
      const followed = source === 'harness' ? harnessModel() : null
      if (source === 'harness' && !followed) {
        json(res, 503, { error: 'Harness 当前模型不可用，请先在 Harness 模型设置中选择模型', code: 'no-endpoint' })
        return
      }
      const bridge = followed ? await openHarnessTranslationBridge(llm!, followed) : null
      const hooks = bridge ? { onFinish: bridge.close } : {}
      const runOptions = (await readTranslateEndpointStore()).options
      try {
        // 整篇 PDF 在任务开始时固定 provider/model；运行期间换 Harness 模型不会把任务切成两套模型。
        const versionMeta = {
          provider: followed?.providerName ?? (source === 'harness' ? 'Harness' : null),
          endpointId: body.endpointId ?? source,
        }
        const endpointForRun = bridge?.endpoint ?? endpoint
        const r = body.force
          ? await restartTranslation(ref, dataDir, endpointForRun, hooks, runOptions, versionMeta)
          : await startTranslation(ref, dataDir, endpointForRun, hooks, runOptions, versionMeta)
        if (!r.started) await bridge?.close()
```

</details>

#### 缺口

- Web 阅读器和模型输出未现场验证
  **影响**：切换流畅性和引文质量未证实
  **进一步探讨**：用同一公开论文观察原文、译文和回答间往返

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · PDF 怎样生成可搜页码并发布新版译文？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程

#### 完整回答

原检索路径先读缓存，缺失时运行转录再分块，结果用页表和可选 readerUrl。新版译文是另一类产物。发布逐个将产物移入新版本目录，写入活动版本索引才完成；出错只清这次的候选目录，历史版本可重新设为活动版本。所选模型或外部解析服务的实际消耗另核。

#### 证据与依据

**依据 1 · 源码核查**：[src/tools.ts:339-366](https://github.com/GGboya/dsh-paper-reader/blob/f48ab5bdbadc8c845e600ecb1665588404f480e6/src/tools.ts#L339-L366)

保留转录与页表检索。

<details>
<summary>查看原文（28行）</summary>

```text
      let cached = await readTranscript(ref)
      if (!cached) {
        const mineru = await resolveMineruConfig(config.mineru)
        await transcribePaper(ref, { source: 'auto', mineru })
        cached = await readTranscript(ref)
      }
      if (!cached) throw new Error('转录失败，无法检索')
      const chunks = chunkText(cached.text, 1500)
      const k = Math.max(1, Math.min(args.k ?? 5, 8))
      // 折叠项 1（查询侧 LaTeX 归一化）：投影侧只对 MinerU 产物做紧凑写法归一化，
      // 因此查询侧的同名变体也**只对 MinerU 来源的论文**追加；原查询永远保留 →
      // pdfjs/旧缓存论文既不丢命中也不引入新行为（与改造前逐字节一致）。
      const producer = (await readTranscriptMeta(ref))?.producer ?? null
      const variants = queryVariantsFor(producer, args.query)
      const compact = variants.length > 1 ? variants[1]! : null
      // 关键词快搜捞 shortlist（宽召回）→ 可选语义召回 → 既有重排 → top-k。
      // 凭据每次现查（设置面板保存即生效）；未配置时三段都退回纯关键词，行为与改造前一致。
      const rerankClient = await resolveRerankClient(config.typesafe)
      const embedCfg = await resolveEmbedConfig(config.embed)
      const wideRecall = Boolean(rerankClient) || embedCfg.enabled
      const recallSize = wideRecall ? Math.max(k, shortlistSize) : k
      let hits = searchChunksMulti(chunks, cached.pages, variants, recallSize)
      // 嵌入召回：惰性（首次检索该论文才算）+ 缓存（<论文>.embeddings.json）；失败只影响本次召回。
      const embedding = await embeddingRecallFor({
        configured: embedCfg.enabled,
        cachePath: embeddingsPathFor(ref.txtPath),
        chunks,
        pages: cached.pages,
```

</details>

**依据 2 · 源码核查**：[src/tools.ts:87-99](https://github.com/GGboya/dsh-paper-reader/blob/f48ab5bdbadc8c845e600ecb1665588404f480e6/src/tools.ts#L87-L99)

回读链接可空。

<details>
<summary>查看原文（13行）</summary>

```text
function readerUrl(ref: PaperRef): string | null {
  const o = readerOrigin()
  if (!o) return null
  return `${o}/paper-reader/?topic=${encodeURIComponent(ref.topic)}&name=${encodeURIComponent(ref.name)}`
}

/** 输出 schema 里的 readerUrl 字段声明（nullable：没有任何浏览器请求过时尚未捕获 origin）。 */
const readerUrlSchema = {
  oneOf: [{ type: 'string' }, { type: 'null' }],
  required: true,
  description:
    '阅读器链接基址。引用页码时在末尾拼 &page=N 生成跳转链接；要定位到具体段落再拼 &q=<该段落原文短引文，3~8个词，URL编码>，点击会高亮对应片段。为 null 时本次不带链接。',
} as const
```

</details>

**依据 3 · 源码核查**：[src/translation-versions.ts:185-228](https://github.com/GGboya/dsh-paper-reader/blob/f48ab5bdbadc8c845e600ecb1665588404f480e6/src/translation-versions.ts#L185-L228)

新译文目录、失败清理和选回旧版。

<details>
<summary>查看原文（44行）</summary>

```text
export async function publishTranslationVersion(ref: VersionPaperRef, input: PublishVersionInput): Promise<TranslationVersion> {
  if (!input.files.length) throw new Error('没有可发布的译文产物')
  assertWritableStore(ref)
  const state = listTranslationVersions(ref)
  const id = nextVersionId(ref, state.versions)
  const dir = join(translationStoreDir(ref), id)
  await mkdir(translationStoreDir(ref), { recursive: true })
  await mkdir(dir) // 已存在就失败：中断残留/孤儿目录绝不覆盖
  try {
    const variants = { zh: false, dual: false }
    let bytes = 0
    for (const file of input.files) {
      if (file.variant !== 'zh' && file.variant !== 'dual') throw new Error('未知译文变体')
      const target = join(dir, `${file.variant}.pdf`)
      await rename(file.source, target)
      variants[file.variant] = true
      bytes += fileBytes(target)
    }
    const version: TranslationVersion = {
      id,
      createdAt: new Date().toISOString(),
      model: input.model || null,
      provider: input.provider || null,
      endpointId: input.endpointId || null,
      variants,
      bytes,
    }
    const versions = [version, ...state.versions.filter((v) => v.id !== id)]
    await writeState(ref, { activeId: id, versions })
    return version
  } catch (e) {
    // 只删这次新建的候选目录；index.json 尚未指向它，当前版本与历史版本都不动。
    await rm(dir, { recursive: true, force: true })
    throw e
  }
}

export async function activateTranslationVersion(ref: VersionPaperRef, id: string): Promise<TranslationVersionState> {
  const state = listTranslationVersions(ref)
  if (state.warning) throw new Error(state.warning)
  if (!state.versions.some((v) => v.id === id)) throw new Error(`译文版本不存在：${id}`)
  await writeState(ref, { ...state, activeId: id })
  return { ...state, activeId: id }
}
```

</details>

#### 缺口

- 进程中断和缓存一致性未回放
  **影响**：文件存在与用户可读可能不同
  **进一步探讨**：分别在版本写入和发布前模拟失败并比较活动译文

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 论文引用与译文范围有哪些易误认状态？

**研究主题**：缺陷与关键质疑、工程质量与复用、功能与机制

#### 完整回答

关键词命中页码根据分块起点，跨页时命中词可以出现在下一页。上一稿记录的当前论文默认、显式目标和浏览器回落属于提示和回读边界，不能从页面打开证明指向原文。固定工具搜索仍先读缓存和页表，译文版本新增独立活动指针；向当前模型生成的译文也需和原文分别核。

#### 证据与依据

**依据 1 · 源码核查**：[src/search.ts:72-99](https://github.com/GGboya/dsh-paper-reader/blob/f48ab5bdbadc8c845e600ecb1665588404f480e6/src/search.ts#L72-L99)

关键词命中页从分块起点映射。

<details>
<summary>查看原文（28行）</summary>

```text
export function pageForOffset(pages: PageSpan[] | null, pos: number): number | null {
  if (!pages || pages.length === 0) return null
  let best: PageSpan | undefined
  for (const span of pages) {
    if (pos >= span.start && pos < span.end) return span.page
    if (!best || span.start <= pos) best = span
  }
  return best?.page ?? null
}

export interface SearchHit {
  chunk: Chunk
  score: number
  page: number | null
}

/** 关键词检索：按词项出现频次 × 词长打分，top-k 后按原文顺序返回（移植 pdfqa）。 */
export function searchChunks(chunks: Chunk[], pages: PageSpan[] | null, query: string, k = 5): SearchHit[] {
  const terms = query.toLowerCase().split(/\s+/).filter(Boolean)
  const hits: SearchHit[] = []
  for (const chunk of chunks) {
    const lc = chunk.text.toLowerCase()
    let score = 0
    for (const t of terms) {
      score += countOccurrences(lc, t) * t.length // 长词权重高
    }
    if (score > 0) hits.push({ chunk, score, page: pageForOffset(pages, chunk.start) })
  }
```

</details>

**依据 2 · 源码核查**：[src/tools.ts:339-346](https://github.com/GGboya/dsh-paper-reader/blob/f48ab5bdbadc8c845e600ecb1665588404f480e6/src/tools.ts#L339-L346)

直接读取转录缓存。

```text
      let cached = await readTranscript(ref)
      if (!cached) {
        const mineru = await resolveMineruConfig(config.mineru)
        await transcribePaper(ref, { source: 'auto', mineru })
        cached = await readTranscript(ref)
      }
      if (!cached) throw new Error('转录失败，无法检索')
      const chunks = chunkText(cached.text, 1500)
```

**依据 3 · 源码核查**：[src/translation-versions.ts:222-227](https://github.com/GGboya/dsh-paper-reader/blob/f48ab5bdbadc8c845e600ecb1665588404f480e6/src/translation-versions.ts#L222-L227)

活动译文可切换。

```text
export async function activateTranslationVersion(ref: VersionPaperRef, id: string): Promise<TranslationVersionState> {
  const state = listTranslationVersions(ref)
  if (state.warning) throw new Error(state.warning)
  if (!state.versions.some((v) => v.id === id)) throw new Error(`译文版本不存在：${id}`)
  await writeState(ref, { ...state, activeId: id })
  return { ...state, activeId: id }
```

#### 缺口

- 动态范围降级和旧链接回落未执行
  **影响**：依靠 PDF 打开而忽略标题可能错引
  **进一步探讨**：在两个标题近似的公开样本中复核原文、页号与活动译文

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样控制试读成本并验证引用？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

已在 DSH 阅读公开论文的用户应先用文本型小 PDF，保留原件与原工具。构造跨页短语和两篇相反结论，逐条回读页码、原句、实际文献。需要译文时另核选定模型、实际费用、同时生成的版本和切回旧版。取消失败或标题、页码和原话错配时，停止自动引用，回原 PDF 查找。

#### 证据与依据

**依据 1 · 源码核查**：[src/host.ts:1591-1613](https://github.com/GGboya/dsh-paper-reader/blob/f48ab5bdbadc8c845e600ecb1665588404f480e6/src/host.ts#L1591-L1613)

Harness 选择或启动失败可识别。

<details>
<summary>查看原文（23行）</summary>

```text
      const followed = source === 'harness' ? harnessModel() : null
      if (source === 'harness' && !followed) {
        json(res, 503, { error: 'Harness 当前模型不可用，请先在 Harness 模型设置中选择模型', code: 'no-endpoint' })
        return
      }
      const bridge = followed ? await openHarnessTranslationBridge(llm!, followed) : null
      const hooks = bridge ? { onFinish: bridge.close } : {}
      const runOptions = (await readTranslateEndpointStore()).options
      try {
        // 整篇 PDF 在任务开始时固定 provider/model；运行期间换 Harness 模型不会把任务切成两套模型。
        const versionMeta = {
          provider: followed?.providerName ?? (source === 'harness' ? 'Harness' : null),
          endpointId: body.endpointId ?? source,
        }
        const endpointForRun = bridge?.endpoint ?? endpoint
        const r = body.force
          ? await restartTranslation(ref, dataDir, endpointForRun, hooks, runOptions, versionMeta)
          : await startTranslation(ref, dataDir, endpointForRun, hooks, runOptions, versionMeta)
        if (!r.started) await bridge?.close()
        json(res, r.started ? 200 : 409, r)
      } catch (err) {
        await bridge?.close()
        throw err
```

</details>

**依据 2 · 源码核查**：[src/host.ts:1619-1630](https://github.com/GGboya/dsh-paper-reader/blob/f48ab5bdbadc8c845e600ecb1665588404f480e6/src/host.ts#L1619-L1630)

取消状态独立返回。

<details>
<summary>查看原文（12行）</summary>

```text
    if (sub === '/api/zh/cancel' && req.method === 'POST') {
      const body = (await readBody(req)) as { topic?: string; name?: string; path?: string }
      let ref: PaperRef
      try {
        ref = locateForWrite(body)
      } catch (err) {
        if (manageFail(res, err)) return
        throw err
      }
      const cancelled = cancelTranslation(ref)
      json(res, cancelled ? 200 : 409, { cancelled, ...(cancelled ? {} : { error: '当前没有可取消的翻译任务' }) })
      return
```

</details>

**依据 3 · 源码核查**：[src/translation-versions.ts:222-227](https://github.com/GGboya/dsh-paper-reader/blob/f48ab5bdbadc8c845e600ecb1665588404f480e6/src/translation-versions.ts#L222-L227)

可切换有效旧版本。

```text
export async function activateTranslationVersion(ref: VersionPaperRef, id: string): Promise<TranslationVersionState> {
  const state = listTranslationVersions(ref)
  if (state.warning) throw new Error(state.warning)
  if (!state.versions.some((v) => v.id === id)) throw new Error(`译文版本不存在：${id}`)
  await writeState(ref, { ...state, activeId: id })
  return { ...state, activeId: id }
```

#### 缺口

- 解析与翻译的模型费用、错页率未测
  **影响**：对短问题成本可能高于手查
  **进一步探讨**：记录同一论文手查与插件的用量、翻页时间和复核率

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
