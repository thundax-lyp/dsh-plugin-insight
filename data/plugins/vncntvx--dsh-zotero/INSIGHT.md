# DSH Zotero

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[2c2e62b](https://github.com/Vncntvx/dsh-zotero/tree/2c2e62bdd347a172eac0d6e86f83b13b5a0da9af)

<!-- BEGIN META -->
[![GitHub ★ 92](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=92&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Vncntvx/dsh-zotero) [![npm 30d 12,116](https://img.shields.io/static/v1?label=npm+30d&message=12%2C116&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-zotero) [![最新发布 2026-11-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-zotero)
<!-- END META -->

> **功能**：将 Zotero 本地文库的检索、原文片段定位与受控修改接入 DSH。

> **亮点**：有 Zotero 文库的研究者可在 DSH 看候选条目、片段与已知范围，并回原 PDF核对文字和出处。 核心组件按服务来源读有限的段落或全文窗口。新增组件分离允许挂入可选语义排序，核心在无该组件时使用词面排序。 见 [Q01](#research-q01) 与 [Q02](#research-q02)。

> **主要限制**：无匹配或截断仍受指定资料与预算限制。写入默认关，启用后仍独立校验策略与计划，批量操作可能部分成功。 见 [Q03](#research-q03)。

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
  - [Q01 · 有本地文库的研究者可以把什么成果用于原文核对？](#detail-section-11)
  - [Q02 · 新版范围和可选排序怎样影响片段与全文读取？](#detail-section-12)
  - [Q03 · 为什么建议核心只读，批准能否保证所有写入可回滚？](#detail-section-13)
  - [Q04 · 比起机械扩展，人工核对变体或语义增强能否找回关键段落？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：有 Zotero 文库的研究者可在 DSH 看候选条目、片段与已知范围，并回原 PDF核对文字和出处。 见 [Q01](#research-q01)。

在 Zotero 手工检索并阅读 PDF、引用条目，或另用已有本地检索。旧固定版本 043e4c8bc17c12ead6b718aa462eb149e31551d9 已有稳定条目引用、词面检索、预算、写授权及可选学术组件。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型工具 | 读条目、检索和输出证据 | 核心默认只读 |
| 界面 | 研究条目和证据呈现 | 以同版本宿主核对 |
| Skill | 研究工作流的指导 | 并非原文正确性的证据 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 运行中的 Zotero 本地库和兼容 DSH | 是 | 读来源与呈现 | 保留原 Zotero 工作流 |
| 增强与学术组件 | 按需 | 语义排序及外部学术工作流 | 核心词面与原文核查继续使用 |
| 用户写审批 | 只在另行授权写入时 | 核对写操作计划 | 关闭写、回原应用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 隔离公开副本 | 记录已知引文与条目 |
| 检索 | 只开核心并查候选片段 | 核对无匹配和截断后果 |
| 退出 | 卸载插件回原文库 | 核对权限与副本状态 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 初次 | Zotero 本地服务和副本 | 核对引用合成样本 | 宿主兼容未测 |
| 持续 | 本地读取和可选增强资源 | 核验真实词句、来源和截断 | 召回、耗时未测 |
| 恢复 | 原文库可独立使用 | 任何已写入项目需逐件复核 | 无批量回滚证据 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 引用核对 | 条目和片段作为来源并标明范围 | 不同查询策略的实际召回 |
| 写保护 | 门控和非原子结果可定位 | 往返宿主、拒绝与局部恢复未验 |

> **思考**：无匹配或截断仍受指定资料与预算限制。写入默认关，启用后仍独立校验策略与计划，批量操作可能部分成功。 见 [Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：有 Zotero 文库的研究者可在 DSH 看候选条目、片段与已知范围，并回原 PDF核对文字和出处。 核心组件按服务来源读有限的段落或全文窗口。新增组件分离允许挂入可选语义排序，核心在无该组件时使用词面排序。 见 [Q01](#research-q01) 与 [Q02](#research-q02)。

核心组件按服务来源读有限的段落或全文窗口。新增组件分离允许挂入可选语义排序，核心在无该组件时使用词面排序。 见 [Q02](#research-q02)。

<a id="detail-section-5"></a>

### 1.4 主要限制

无匹配或截断仍受指定资料与预算限制。写入默认关，启用后仍独立校验策略与计划，批量操作可能部分成功。 见 [Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

已经在 Zotero 管理资料且经常验证引用的研究者，可以对一份核心组件只读的公开副本做证据片段对照。相对在 Zotero 逐项打开文档，这个插件把条目和受限片段带进 DSH，仍需回到原 PDF 核对截断、词面和来源。若插件拿不到已知引文、界面显示的库与预期不符或开始要求外部组件和写权限，就停止试用并回到 Zotero 手工查原文。 见 [Q03](#research-q03)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持以下组件机制和可控试用条件，实际宿主功能及效果未执行。

- 已检查：作者 README、包清单、源码路径 package.json、src/tools/retrieve.ts、src/service.ts、src/enrichment/service.ts、src/config.ts、src/write-http.ts、src/scholarly/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：以固定源码的所列分支作为分析边界，未执行目标或其测试。
- 下一步：旧报告的同义扩展从假设进入对照方案。当前版的工具已允许查询变体，增强也允许把语义和词面命中分别标出；尚未测的是如何用已核准的措辞改写来提高可引用答案。使用同真实引文集盲比三条路径，统计真实原文命中、错把语义候选当词面和每题耗时。若真实命中不变或错引增加，拒绝额外增强的主张。

**分析版本**

- **仓库**：[Vncntvx/dsh-zotero](https://github.com/Vncntvx/dsh-zotero)
- **版本号**：1.6.0-alpha.2（[固定提交 2c2e62b](https://github.com/Vncntvx/dsh-zotero/tree/2c2e62bdd347a172eac0d6e86f83b13b5a0da9af)）
- **版本日期**：2026-12-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

用无词面重合的实际引用做样本，比较原查询、人工批准的同义变体与单独启用的语义增强。无词面重合样本的正确引用若不改善，或错引、处理时间超出预定容许，就否证。 见 [Q04](#research-q04)。

旧报告的同义扩展从假设进入对照方案。当前版的工具已允许查询变体，增强也允许把语义和词面命中分别标出；尚未测的是如何用已核准的措辞改写来提高可引用答案。使用同真实引文集盲比三条路径，统计真实原文命中、错把语义候选当词面和每题耗时。若真实命中不变或错引增加，拒绝额外增强的主张。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 31 | 6995 | — | — | 139388 |
| .mjs | source | 65 | 17165 | 13300 | 3531 | — |
| .ts | source | 450 | 100389 | 79544 | 15713 | — |
| .tsx | source | 122 | 29542 | 26751 | 1852 | — |
| .ts | test | 743 | 135773 | 119441 | 9779 | — |
| .tsx | test | 228 | 45569 | 40727 | 2386 | — |
| .md | example | 1 | 28 | — | — | 219 |
| .mjs | test | 2 | 271 | 249 | 11 | — |
| .md | test | 1 | 496 | — | — | 4684 |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-04），可前往 [GitHub Issues](https://github.com/Vncntvx/dsh-zotero/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在现有 Zotero 副本文库核对一条来源时，核心检索、可选增强、全文一致性和写入的边界分别是什么？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 有本地文库的研究者可以把什么成果用于原文核对？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

目标是复核一条确实存在于某个本地条目中的引文。旧报告的稳定条目 ref 和局部证据仍能作为定位入口。相对在多个 Zotero 界面手工翻阅，核心输出会报告条目、段落、结果数与截断状态，且可以在取得片段后独立返回原文。片段未提供的页码不靠模型猜测，实际引用文本和页码由原件核实。

#### 证据与依据

**依据 1 · 源码核查**：[src/tools/retrieve.ts:1-9](https://github.com/Vncntvx/dsh-zotero/blob/2c2e62bdd347a172eac0d6e86f83b13b5a0da9af/src/tools/retrieve.ts#L1-L9)

文库片段归并和原文页码边界。

```text
/**
 * The `zotero_retrieve` tool: gather evidence passages for one item and
 * rank them against a query. Annotations, notes, the abstract, and
 * full-text chunks compete in one ranked passage corpus; each passage reports
 * why it was returned (`matchKind`) so a meaning-level hit is never presented
 * as wording the source contains. The result is capped by passage count and
 * character budget with a `truncated` flag instead of mid-passage edits.
 * Full-text passages never carry invented page locators; only annotations keep
 * Zotero's own page label.
```

**依据 2 · 源码核查**：[src/tools/retrieve.ts:683-708](https://github.com/Vncntvx/dsh-zotero/blob/2c2e62bdd347a172eac0d6e86f83b13b5a0da9af/src/tools/retrieve.ts#L683-L708)

对模型和面板呈现的范围、无匹配与截断。

<details>
<summary>查看原文（26行）</summary>

```text
    `Evidence for ${value.ref} (${value.evidence.length} passage${value.evidence.length === 1 ? '' : 's'})`,
  ]
  if (value.evidence.length === 0) {
    if (value.noMatch === 'no-sources') {
      lines.push(NO_SOURCES_MESSAGE, NO_SOURCES_REMEDY)
    } else if (value.noMatch === 'no-overlap') {
      // The meaning claim is only made when the semantic route actually ran.
      lines.push(
        value.rankedRoutes?.includes('semantic') === true
          ? NO_MATCH_MESSAGE
          : NO_MATCH_TERMS_ONLY_MESSAGE,
      )
      // A termless query explains an empty answer only when the lexical route
      // was the whole call. A semantic route can legitimately return nothing
      // without any content words, so the wording claim would misexplain it.
      if (value.queryTerms.length === 0 && !value.rankedRoutes?.includes('semantic')) {
        lines.push(NO_CONTENT_TERMS_MESSAGE)
      } else {
        lines.push(NO_MATCH_REMEDY)
      }
    } else if (value.truncated) {
      // Matches existed, but the passage/character budgets omitted every one.
      // Say that; never claim "no match" alongside "more matches omitted".
      lines.push(RETRIEVE_TRUNCATED_MESSAGE, RETRIEVE_TRUNCATED_REMEDY)
    }
    // No `noMatch` and no truncation: an empty evidence list with no recorded
```

</details>

**依据 3 · 源码核查**：[src/service.ts:376-390](https://github.com/Vncntvx/dsh-zotero/blob/2c2e62bdd347a172eac0d6e86f83b13b5a0da9af/src/service.ts#L376-L390)

注册读工具、提示与结果路由。

<details>
<summary>查看原文（15行）</summary>

```text
    registerPromptSection(ctx, () => this.config)
    ctx.effect(
      () => () => {
        for (const dispose of this.writeToolDisposes) dispose()
        this.writeToolDisposes = []
        this.readTools?.dispose()
        this.fulltextSnapshots.clear()
      },
      'zotero: dynamic tools teardown',
    )
    installShellWriteApproval(ctx, () => this.config, this.diagnostics)
    installToolDiagnostics(ctx, this.diagnostics)
    installParameterCorrection(ctx, [...ZOTERO_TOOL_NAMES, PARSED_SEARCH_TOOL])
    this.readTools = registerReadTools(ctx, this, this.resultDelivery)
    registerResultRoute(ctx, this.resultDelivery)
```

</details>

#### 缺口

- 缺少同一引文的真实最近版本对照
  **影响**：不能宣称能够覆盖引用库
  **进一步探讨**：在公开副本对照已知引文和软件返回

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 新版范围和可选排序怎样影响片段与全文读取？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

核心仍在每次调用按配置解析 provider，确认它能提供所请求读取。证据和全文模式不同，全文可切窗，快照要求会话和相容 provider，不能与整份一次性模式混用。独立增强组件可注入排序；组件移除后核心复用词面排序。结果会记录词面、语义或组合依据，并明确未命中只说明读到的指定范围；查实际引文仍须翻原文。

#### 证据与依据

**依据 1 · 源码核查**：[src/service.ts:896-913](https://github.com/Vncntvx/dsh-zotero/blob/2c2e62bdd347a172eac0d6e86f83b13b5a0da9af/src/service.ts#L896-L913)

核心词面与可拔插排序。

<details>
<summary>查看原文（18行）</summary>

```text
   * Install or withdraw the optional evidence-ranking strategy. Called by
   * `dsh-zotero/enrichment` from a fiber-scoped effect, so unmounting the row
   * restores the core's lexical ranker. Passing `undefined` is the withdrawal.
   * @param ranker - the strategy to use, or none.
   */
  setEvidenceRanker(ranker: EvidenceRanker | undefined): void {
    this.installedEvidenceRanker = ranker
  }

  /**
   * The ranking strategy in force: the installed one, or the core's own
   * lexical ranker while none is installed. Read per request, so a settings
   * flip or a component mount applies to the next call without a rebuild.
   * @returns the strategy `zotero_retrieve` must rank through.
   */
  evidenceRanker(): EvidenceRanker {
    return this.installedEvidenceRanker ?? bm25EvidenceRanker
  }
```

</details>

**依据 2 · 源码核查**：[src/service.ts:993-1019](https://github.com/Vncntvx/dsh-zotero/blob/2c2e62bdd347a172eac0d6e86f83b13b5a0da9af/src/service.ts#L993-L1019)

读能力、两种模式和全文快照要求。

<details>
<summary>查看原文（27行）</summary>

```text
  async retrieve(
    request: ZoteroRetrieveRequest,
    signal?: AbortSignal,
    spill?: import('./fulltext-spill.js').FulltextSpillSink,
    sessionId?: string,
  ): Promise<ZoteroRetrieveResult> {
    const provider = this.resolveProvider()
    // Retrieve and changes consume full-text sources internally; the public
    // domain gate is the capability for the requested operation, not a raw-text method.
    this.requireCapability(provider, 'retrieve')
    const retrieve = this.requireMethod(provider, 'retrieve')
    if (request.mode !== 'fulltext') return await retrieve(request, signal)
    if ('complete' in request && 'consistency' in request && request.consistency === 'snapshot')
      throw new ZoteroError(
        'complete cannot be combined with snapshot consistency.',
        ZOTERO_INVALID_ARGUMENT,
      )
    if ('complete' in request || request.consistency !== 'snapshot')
      return await retrieve(request, signal, spill)
    if (sessionId === undefined || sessionId === '' || !(provider instanceof LocalApiProvider))
      throw snapshotExpired()
    const generationIsCurrent = this.fulltextSnapshots.capture()
    return await provider.retrieve(request, signal, spill, {
      registry: this.fulltextSnapshots,
      sessionId,
      current: () =>
        generationIsCurrent() &&
```

</details>

**依据 3 · 源码核查**：[src/tools/retrieve.ts:795-807](https://github.com/Vncntvx/dsh-zotero/blob/2c2e62bdd347a172eac0d6e86f83b13b5a0da9af/src/tools/retrieve.ts#L795-L807)

匹配类型、预算与全读说明。

<details>
<summary>查看原文（13行）</summary>

```text
  ctx: Context,
  service: ZoteroService,
  wrap: ToolWrapper = identityToolWrapper,
): void {
  ctx.tools.register(
    wrap(
      defineTool({
        name: 'zotero_retrieve',
        description: [
          'mode="evidence": rank passages from one item\u2019s annotations, notes, abstract and full-text chunks against a query; matchKind: lexical = own words carry the query, semantic = meaning only (never quote as carrying the terms), hybrid = both; matchedFields names text or comment, truncated/sourcesSkipped report coverage; noMatch never means the item is silent on the subject.',
          'mode="fulltext": read one document (bounded by maxFulltextChars); source is an attachment ref or stored artifactId. complete=true reads it whole in one call and returns the text or a spillRef; complete excludes start, maxChars, continuation, and consistency. Otherwise read windows from start=0, following nextStart and the continuation token until isTruncated is false. Pass consistency="snapshot" on every window to reuse the first authorized text for up to ten minutes in this session. Windows may be inline or files; the first may name a whole-text spillRef. Parsed Markdown is preferred; Zotero index text is reported as text. Reads never start a parse or upload.',
          'Evidence mode: queryVariants adds phrasings (best score per passage wins); a note item contributes its own body and child notes every chunk (chunkIndex/chunkCount locate each); attachmentPolicy picks best (default), allIndexed, or specified via attachmentRefs (this item\u2019s children); results are capped by passage count and characters; truncated signals omitted evidence.',
        ].join(' '),
```

</details>

**依据 4 · 源码核查**：[src/enrichment/service.ts:750-770](https://github.com/Vncntvx/dsh-zotero/blob/2c2e62bdd347a172eac0d6e86f83b13b5a0da9af/src/enrichment/service.ts#L750-L770)

单独增强组件挂载和撤回排序。

<details>
<summary>查看原文（21行）</summary>

```text
    // inject callback over the old instance left semantic ranking dead while
    // the namespace still reported ready.
    ctx.inject(['zotero'], (scoped) => {
      const zotero: EnrichmentCoreLink = scoped.zotero
      const previous = this.loader
      const loader = this.loaderFactory()
      this.loader = loader
      if (previous !== undefined && previous !== loader) {
        void previous.dispose().catch((error: unknown) => {
          ctx.logger?.warn?.(`semantic loader replacement disposal: ${errorMessageOf(error)}`)
        })
      }
      zotero.setFulltextEnhancer(this.enhancer)
      zotero.setEvidenceRanker(this.liveEvidenceRanker)
      scoped.effect(() => async () => {
        zotero.setFulltextEnhancer(undefined)
        zotero.setEvidenceRanker(undefined)
        if (this.loader === loader) this.loader = undefined
        await loader.dispose()
      })
    })
```

</details>

#### 缺口

- 未验证语义模型和真实附件的新旧索引
  **影响**：不能确认语义增益或全文一致性的实际覆盖
  **进一步探讨**：用已知副本、两种窗口和禁用增强分别比对

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 为什么建议核心只读，批准能否保证所有写入可回滚？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

核心以本机 Zotero API 启动，写入默认关闭；独立学术组件是额外部署。开启写入后先看 provider 能力和参数，处理审批以及计划确认后再实际调用。请求可受版本前置条件保护，然而批次按对象提交，成功项并不会被另一个失败回滚。核心只读在原文库外复制试用的成本相对可辨，出错回到原 Zotero；没有真实写复核前不因为可审批而扩大到主库。

#### 证据与依据

**依据 1 · 源码核查**：[src/config.ts:148-159](https://github.com/Vncntvx/dsh-zotero/blob/2c2e62bdd347a172eac0d6e86f83b13b5a0da9af/src/config.ts#L148-L159)

本地入口及搜索预算。

<details>
<summary>查看原文（12行）</summary>

```text
  maxInlineResultTokens: Schema.number().default(4000).step(1).min(1).volatile(),
  maxInlineResultBytes: Schema.number().default(65536).step(1).min(1).volatile(),
  baseUrl: Schema.string().default('http://127.0.0.1:23119/api').volatile(),
  provider: Schema.string().default(LOCAL_PROVIDER_ID).volatile(),
  timeoutMs: Schema.number().default(5000).step(1).min(1).volatile(),
  maxInFlightRequests: Schema.number().default(8).step(1).min(1).volatile(),
  maxSearchResults: Schema.number().default(20).step(1).min(1).volatile(),
  maxNoteScanRecords: Schema.number().default(200).step(1).min(1).volatile(),
  searchConcurrency: Schema.number().default(4).step(1).min(1).volatile(),
  maxEvidenceChars: Schema.number().default(ZOTERO_MAX_EVIDENCE_CHARS).step(1).min(1).volatile(),
  maxEvidencePassages: Schema.number().default(4).step(1).min(1).volatile(),
  maxNoteChars: Schema.number().default(2000).step(1).min(1).volatile(),
```

</details>

**依据 2 · 源码核查**：[src/config.ts:180-188](https://github.com/Vncntvx/dsh-zotero/blob/2c2e62bdd347a172eac0d6e86f83b13b5a0da9af/src/config.ts#L180-L188)

写开关默认关闭。

```text
  maxChangesResults: Schema.number().default(50).step(1).min(1).volatile(),
  scopeListingTtlMs: Schema.number().default(30_000).step(1).min(1).volatile(),
  defaultStyle: Schema.string().default('apa').volatile(),
  defaultLocale: Schema.string().default('en-US').volatile(),
  writeEnabled: Schema.boolean().default(false).volatile(),
  writePersistKey: Schema.boolean().default(true).volatile(),
  writeNoteMaxChars: Schema.number().default(65_536).step(1).min(1).volatile(),
  writeFieldMaxChars: Schema.number().default(16_384).step(1).min(1).volatile(),
  writeListMaxItems: Schema.number()
```

**依据 3 · 源码核查**：[src/service.ts:1102-1132](https://github.com/Vncntvx/dsh-zotero/blob/2c2e62bdd347a172eac0d6e86f83b13b5a0da9af/src/service.ts#L1102-L1132)

provider 检查、用户审批到真正写。

<details>
<summary>查看原文（31行）</summary>

```text
  private async dispatchWrite<M extends ZoteroWriteMethod>(
    call: ZoteroWriteCall,
    methodName: M,
    request: Parameters<NonNullable<ZoteroProvider[M]>>[0],
    preflight?: ZoteroWritePreflight,
    beforeCommit?: (signal: AbortSignal) => Promise<void>,
  ): Promise<Awaited<ReturnType<NonNullable<ZoteroProvider[M]>>> | ZoteroWriteDeclined> {
    const provider = this.resolveProvider()
    this.requireCapability(provider, 'write')
    // Method presence before the plan card: a provider that cannot serve the
    // write must not spend the user's approval on a call that cannot run.
    const method = this.requireMethod(provider, methodName)
    assertWritePayload(request, this.config.writeFieldMaxChars, this.config.writeNoteMaxChars)
    if (preflight !== undefined)
      await this.requireMethod(provider, 'preflightWrite')(preflight, call.exec.signal)
    const approval = await this.approveWrite(call)
    if (!approval.approved)
      return {
        kind: 'declined',
        ...(approval.feedback === undefined ? {} : { feedback: approval.feedback }),
      }
    const invoke = method as (
      req: Parameters<NonNullable<ZoteroProvider[M]>>[0],
      signal?: AbortSignal,
    ) => Promise<Awaited<ReturnType<NonNullable<ZoteroProvider[M]>>>>
    return await runWriteOperation(this.writeOperationGate, call.exec.signal, (signal) =>
      (async () => {
        await beforeCommit?.(signal)
        return await invoke(request, signal)
      })(),
    )
```

</details>

**依据 4 · 源码核查**：[src/service.ts:1328-1356](https://github.com/Vncntvx/dsh-zotero/blob/2c2e62bdd347a172eac0d6e86f83b13b5a0da9af/src/service.ts#L1328-L1356)

两步批准与不可用失败。

<details>
<summary>查看原文（29行）</summary>

```text
  /**
   * The confirmation gates every write passes through, in order: the session
   * approval policy (`ctx.approval`, where `never` auto-rejects and the
   * request is audited), then the plan-review card. There is no opt-out and no
   * config field behind either: a write that cannot clear the policy or show
   * the user its plan does not happen. Both asks fail closed, and a missing
   * channel refuses the write rather than letting it through unapproved.
   * @param call - the asking write call.
   * @returns true when the write may proceed.
   */
  private async approveWrite(call: ZoteroWriteCall): Promise<WritePlanDecision> {
    const policy = await requestWriteApproval(this.ctx, call)
    this.diagnostics.sink.info('write.gate', `write policy decision: ${policy}`, {
      tool: call.exec.name,
    })
    if (policy === 'declined') return { approved: false }
    if (policy === 'unavailable') {
      this.diagnostics.sink.error('write.gate', 'approval channel unavailable; write refused', {
        tool: call.exec.name,
      })
      throw new ZoteroError(WRITE_APPROVAL_UNAVAILABLE_MESSAGE, ZOTERO_WRITE_APPROVAL_UNAVAILABLE)
    }
    const approved = await askPlanApproval(this.ctx, call)
    this.diagnostics.sink.info(
      'write.gate',
      approved.approved ? 'plan review approved' : 'plan review declined',
      { tool: call.exec.name },
    )
    return approved
```

</details>

**依据 5 · 源码核查**：[src/write-http.ts:1-23](https://github.com/Vncntvx/dsh-zotero/blob/2c2e62bdd347a172eac0d6e86f83b13b5a0da9af/src/write-http.ts#L1-L23)

版本前提与逐对象批次。

<details>
<summary>查看原文（23行）</summary>

```text
import { stringifyWriteBody } from './write-bounds.js'
/**
 * The Local API write boundary. Zotero 10 gates every local write behind a
 * locally issued API key and the serving instance id, and applies batched
 * objects one transaction each, so this client carries the protocol the
 * running Zotero implements (source-level facts:
 * `chrome/content/zotero/xpcom/server/server_localAPI.js` at 10.0.2):
 *
 * - every write requires the `Zotero-Server-ID` header (428 without, 412 on
 *   mismatch) and a `Zotero-API-Key` issued by `/api/local/authorize`;
 * - single-use keys are consumed at authentication time, before the write
 *   runs, so a failed batch still burns them and 401 means "authorize again";
 * - batches are NOT atomic: each object commits in its own transaction and
 *   per-object outcomes land in the response buckets, so callers map the
 *   buckets and never replay blindly;
 * - `PATCH` merges arrays wholesale (they replace, never union), which is
 *   why the tag/collection domain reads-merges-writes around this client.
 *
 * The transport runs zero retries and no identity refresh: a 401 is reported
 * to the domain, which may authorize once and replay the same batch; a 412
 * that is not an identity mismatch is a version conflict and reaches the
 * model as `ZOTERO_WRITE_CONFLICT`.
 * @module dsh-zotero/write-http
```

</details>

**依据 6 · 源码核查**：[src/scholarly/index.ts:1-10](https://github.com/Vncntvx/dsh-zotero/blob/2c2e62bdd347a172eac0d6e86f83b13b5a0da9af/src/scholarly/index.ts#L1-L10)

独立加载的学术组件。

<details>
<summary>查看原文（10行）</summary>

```text
/**
 * `dsh-zotero/scholarly` — the bundle component entry point.
 *
 * The Loader mounts the default export with the row's validated config, so this
 * module exports exactly what a component entry must:
 *
 * - the service class and its default export (the Loader's class-plugin form),
 * - the config schema, so a host can validate a section without instantiating
 *   the service,
 * - the domain types a consumer composes with.
```

</details>

#### 缺口

- 没有真正写入、授权撤回和局部恢复演练
  **影响**：不能保证任何整库写操作的退出
  **进一步探讨**：先在隔离副本仅核对可读与只读可见面

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 比起机械扩展，人工核对变体或语义增强能否找回关键段落？

**研究主题**：新假设与验证

#### 完整回答

旧报告的同义扩展从假设进入对照方案。当前版的工具已允许查询变体，增强也允许把语义和词面命中分别标出；尚未测的是如何用已核准的措辞改写来提高可引用答案。使用同真实引文集盲比三条路径，统计真实原文命中、错把语义候选当词面和每题耗时。若真实命中不变或错引增加，拒绝额外增强的主张。

#### 证据与依据

**依据 1 · 源码核查**：[src/tools/retrieve.ts:513-540](https://github.com/Vncntvx/dsh-zotero/blob/2c2e62bdd347a172eac0d6e86f83b13b5a0da9af/src/tools/retrieve.ts#L513-L540)

说明标签判据和未落入预算。

<details>
<summary>查看原文（28行）</summary>

```text
 * The bracket suffix naming why a passage was returned, empty for the ordinary
 * case (the passage's own words carry the query), which readers assume.
 * Other kinds change how the passage may be used, so they are labeled.
 *
 * An absent kind renders as nothing: sessions recorded before this field
 * replay with `matchKind` missing, and indexing the label table with
 * `undefined` would print "undefined" into the evidence.
 * @param kind - the recorded match kind, possibly absent on a replayed record.
 * @returns the suffix, empty when there is nothing to say.
 */
function matchSuffix(kind: EvidenceMatchKind | undefined): string {
  if (kind === undefined || kind === 'lexical') return ''
  return `, ${MATCH_KIND_LABELS[kind]}`
}

/** The one-line note explaining what a semantic-only hit did and did not do. */
export const SEMANTIC_ONLY_NOTE =
  'matched on meaning, not on wording: do not quote this passage as containing the query\u2019s terms'

/** The model-facing note for an attachment Zotero has not indexed. */
export const ATTACHMENT_UNINDEXED_NOTE = "no full text in Zotero's index"

/** The model-facing note for an attachment this call's cap left unread. */
export const ATTACHMENT_LIMIT_NOTE = 'not read: this call was already at its attachment limit'

/** The model-facing note for indexed text that yielded no passage within the budget. */
export const ATTACHMENT_BUDGET_EXHAUSTED_NOTE =
  'no passage within this call\u2019s character budget'
```

</details>

**依据 2 · 源码核查**：[src/tools/retrieve.ts:795-807](https://github.com/Vncntvx/dsh-zotero/blob/2c2e62bdd347a172eac0d6e86f83b13b5a0da9af/src/tools/retrieve.ts#L795-L807)

展示现有变体和匹配路径，作为对照条件。

<details>
<summary>查看原文（13行）</summary>

```text
  ctx: Context,
  service: ZoteroService,
  wrap: ToolWrapper = identityToolWrapper,
): void {
  ctx.tools.register(
    wrap(
      defineTool({
        name: 'zotero_retrieve',
        description: [
          'mode="evidence": rank passages from one item\u2019s annotations, notes, abstract and full-text chunks against a query; matchKind: lexical = own words carry the query, semantic = meaning only (never quote as carrying the terms), hybrid = both; matchedFields names text or comment, truncated/sourcesSkipped report coverage; noMatch never means the item is silent on the subject.',
          'mode="fulltext": read one document (bounded by maxFulltextChars); source is an attachment ref or stored artifactId. complete=true reads it whole in one call and returns the text or a spillRef; complete excludes start, maxChars, continuation, and consistency. Otherwise read windows from start=0, following nextStart and the continuation token until isTruncated is false. Pass consistency="snapshot" on every window to reuse the first authorized text for up to ten minutes in this session. Windows may be inline or files; the first may name a whole-text spillRef. Parsed Markdown is preferred; Zotero index text is reported as text. Reads never start a parse or upload.',
          'Evidence mode: queryVariants adds phrasings (best score per passage wins); a note item contributes its own body and child notes every chunk (chunkIndex/chunkCount locate each); attachmentPolicy picks best (default), allIndexed, or specified via attachmentRefs (this item\u2019s children); results are capped by passage count and characters; truncated signals omitted evidence.',
        ].join(' '),
```

</details>

#### 缺口

- 未做词面和语义取样对照
  **影响**：不得声称已提升引用正确率
  **进一步探讨**：准备人工核定原文的样本，保留漏检和错引

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
