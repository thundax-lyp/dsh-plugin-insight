# WeKnora DSH

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[91da837](https://github.com/Tencent/WeKnora/tree/91da837714736d80502eaf963d036bc5e89939a4/packages/dsh-weknora)

<!-- BEGIN META -->
[![GitHub ★ 38,964](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=38%2C964&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Tencent/WeKnora) [![npm 30d 8,677](https://img.shields.io/static/v1?label=npm+30d&message=8%2C677&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@wxg-prc-cpg/dsh-weknora) [![最新发布 2026-08-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@wxg-prc-cpg/dsh-weknora)
<!-- END META -->

> **功能**：DSH 模型工具调用 WeKnora 负责检索与分段阅读，也可经独立的有状态流式问答。

> **亮点**：检索保留知识条目、分段与截断信息，并把只命中标题同命中文本区分开。[Q01](#research-q01)

> **主要限制**：主动问答在没有既有 session ID 时会创建一个服务端会话；流必须收到完成事件才保留答案。[Q02](#research-q02)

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
  - [Q01 · 如何从标题命中走到可复核的条文？](#detail-section-11)
  - [Q02 · 索引、权限和问答会话分别如何影响回执？](#detail-section-12)
  - [Q03 · 同一个制度查证的成本与准确性怎么验证？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：有 WeKnora 服务的制度资料管理员反复核对条文与例外，漏掉跨页条款会让实际解释失真。

在现有知识库页面人工定位章节、核原文件，再将段落和条件复述至 DSH。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型工具 | 核对制度检索和原文段落 | 需获准服务和完整索引 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 目标版本 DSH 与插件入口 | 是 | DSH 模型工具调用 WeKnora 负责检索与分段阅读，也可经独立的有状态流式问答。 | 用原路径 |
| 隔离测试资料 | 验证需要 | 约束观察与变更范围 | 保持观察结论为待证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确定基准 | 在现有知识库页面人工定位章节、核原文件，再将段落和条件复述至 DSH。 | 确认原状态 |
| 检查代表路径 | 每周复核制度的资料管理员可先试验隔离库跨页条文。 | 分页与元数据软失败。 |
| 对照和恢复 | 用两份有原文的合成制度计时人工门户与插件并记录缺页。 | 不能从工具齐备推出实际的足量复核。 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | DSH 和隔离服务 | 构建合成条文库 | 工时未知 |
| 持续 | 索引更新和会话存储 | 对照分页及权限 | 费用未知 |
| 恢复 | 原门户 | 手工补漏与确认会话 | 耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 现有能力 | 检索保留知识条目、分段与截断信息，并把只命中标题同命中文本区分开。 | 不能从工具齐备推出实际的足量复核。 |
| 假设目标 | 未验证假设：分页标记和条文链接可以减少重复门户切换。 | 没有跨页查证耗时、问答资源及人工复核数据。 |

> **思考**：主动问答在没有既有 session ID 时会创建一个服务端会话；流必须收到完成事件才保留答案。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：检索保留知识条目、分段与截断信息，并把只命中标题同命中文本区分开。[Q01](#research-q01)

查询范围、会话创建及回执。 主动问答在没有既有 session ID 时会创建一个服务端会话；流必须收到完成事件才保留答案。

<a id="detail-section-5"></a>

### 1.4 主要限制

主动问答在没有既有 session ID 时会创建一个服务端会话；流必须收到完成事件才保留答案。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

每周复核制度的资料管理员可先试验隔离库跨页条文。相比人工复制，DSH 可在同一任务追到分页和中断回执。条文落点不全或权限不明时回资料门户。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认固定源码中的接线、处理条件和范围，实际运行及采用效果未验证。

- 已检查：作者 README、包清单、源码路径 packages/dsh-weknora/cordis.patch.yml、packages/dsh-weknora/src/index.ts、packages/dsh-weknora/src/tools.ts、packages/dsh-weknora/src/client.ts、internal/router/routes_knowledge.go、internal/application/service/knowledge_process.go 及固定范围 inventory；组件：packages/dsh-weknora。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：DSH 子目录及明确影响检索数据的同仓服务；无部署、网络访问或数据入库。
- 下一步：用两份有原文的合成制度计时人工门户与插件并记录缺页。

**分析版本**

- **仓库**：[Tencent/WeKnora](https://github.com/Tencent/WeKnora)
- **版本号**：0.1.0（[固定提交 91da837](https://github.com/Tencent/WeKnora/tree/91da837714736d80502eaf963d036bc5e89939a4)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：分页标记和条文链接可以减少重复门户切换。[Q03](#research-q03)

用两份有原文的合成制度计时人工门户与插件并记录缺页。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 2 | 347 | — | — | 3564 |
| .ts | source | 6 | 1311 | 1068 | 151 | — |
| .mjs | test | 8 | 1618 | 1324 | 162 | — |

</details>

**活跃度**

[![Issue 未关闭 610](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=610&color=737b86&logo=github)](https://github.com/Tencent/WeKnora/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 275](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=275&color=737b86&logo=github)](https://github.com/Tencent/WeKnora/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 162](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=162&color=737b86&logo=github)](https://github.com/Tencent/WeKnora/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：已有制度库的团队能否在 DSH 内给出可复查的段落引用，并在索引未就绪或流中断时退回人工资料门户？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 如何从标题命中走到可复核的条文？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

检索保留知识条目、分段与截断信息，并把只命中标题同命中文本区分开。读取按知识条目和页取段落，首屏元数据取不到仍可给内容。用跨两页的合成制度验证首段、例外及页码均对应原文，缺失和截断能看见。优势来自在同一 DSH 任务内核补证，检索结果质量仍由服务索引决定。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-weknora/cordis.patch.yml:4-14](https://github.com/Tencent/WeKnora/blob/91da837714736d80502eaf963d036bc5e89939a4/packages/dsh-weknora/cordis.patch.yml#L4-L14)

固定子包显式挂载及配置。

<details>
<summary>查看原文（11行）</summary>

```text
- insert:
    - id: weknora
      # Must be the published package name — the loader imports this specifier.
      # Quoted because YAML reserves a leading '@' in plain scalars.
      name: "@wxg-prc-cpg/dsh-weknora"
      config:
        baseUrl: !!js process.env.WEKNORA_BASE_URL ?? 'http://localhost:8080/api/v1'
        apiKey: !!js process.env.WEKNORA_API_KEY
        knowledgeBaseIds: !!js (process.env.WEKNORA_KNOWLEDGE_BASE_IDS ?? '').split(',').filter(Boolean)
        agentId: !!js process.env.WEKNORA_AGENT_ID
        resourceUrls: !!js process.env.WEKNORA_RESOURCE_URLS || 'public'
```

</details>

**依据 2 · 源码核查**：[packages/dsh-weknora/src/index.ts:28-36](https://github.com/Tencent/WeKnora/blob/91da837714736d80502eaf963d036bc5e89939a4/packages/dsh-weknora/src/index.ts#L28-L36)

解析配置、构造 client 和注册模型工具。

```text
export function apply(ctx: HarnessContext, config: unknown): void {
  const resolved = resolveConfig(config as never)
  const client = new WeknoraClient(resolved)
  const registered: string[] = []
  for (const definition of createTools(client, resolved)) {
    ctx.tools.register(definition)
    registered.push(definition.name)
  }
  ctx.logger?.info(`dsh-weknora: registered ${registered.join(', ')} against ${resolved.baseUrl}`)
```

**依据 3 · 源码核查**：[packages/dsh-weknora/src/tools.ts:313-346](https://github.com/Tencent/WeKnora/blob/91da837714736d80502eaf963d036bc5e89939a4/packages/dsh-weknora/src/tools.ts#L313-L346)

标题和片段分开、无访问范围显式报错。

<details>
<summary>查看原文（34行）</summary>

```text
                `- ${document.title} · knowledge_id: ${document.knowledge_id} · in ${document.knowledge_base}`).join('\n')
          if (result.count === 0) {
            if (named === '') {
              return text(`Nothing in WeKnora matched "${result.query}" `
                + `(searched: ${describeScope(result.knowledge_base_ids)}). `
                + 'Try a differently worded query, or widen the knowledge base scope.')
            }
            return text(`No passage matched "${result.query}", but its name matches document(s).${named}`)
          }
          const blocks = result.results.map(hit =>
            `[${hit.rank}] ${hit.document} · score ${formatScore(hit.score)} · chunk ${hit.chunk_index} `
            + `· knowledge_id: ${hit.knowledge_id}\n${hit.content}${hit.truncated ? '\n(passage truncated)' : ''}`)
          return text(`${result.count} passage(s) for "${result.query}" `
            + `(searched: ${describeScope(result.knowledge_base_ids)}):\n\n${blocks.join('\n\n')}${named}`)
        },
      },
      async execute(args, exec): Promise<SearchValue> {
        const toolName = name('search')
        const query = requiredString(args, 'query', toolName)
        const knowledgeIds = stringArrayArg(args, 'knowledge_ids')
        const knowledgeBaseIds = await resolveScope(
          stringArrayArg(args, 'knowledge_base_ids'),
          knowledgeIds,
          exec.signal,
        )
        // Fail here rather than let WeKnora answer 400: the model can act on a
        // message naming the argument to supply, not on a transport error.
        if (knowledgeBaseIds.length === 0 && knowledgeIds.length === 0) {
          throw new Error(`${toolName}: this WeKnora credential can see no knowledge base, so there is `
            + 'nothing to search. Check the deployment\'s API key scope.')
        }
        const limit = boundedIntArg(args, 'max_results', config.maxResults, config.maxResults)
        const [hits, named] = await Promise.all([
          client.search({ query, knowledgeBaseIds, knowledgeIds }, exec.signal),
```

</details>

**依据 4 · 源码核查**：[packages/dsh-weknora/src/tools.ts:400-430](https://github.com/Tencent/WeKnora/blob/91da837714736d80502eaf963d036bc5e89939a4/packages/dsh-weknora/src/tools.ts#L400-L430)

分页与元数据软失败。

<details>
<summary>查看原文（31行）</summary>

```text
        },
        render: (_args, value) => {
          const result = value as DocumentValue
          const label = result.title === '' ? result.knowledge_id : `${result.title} (${result.knowledge_id})`
          if (result.returned_chunks === 0) {
            return text(`Document ${label} has no passage on page ${result.page} `
              + `(${result.total_chunks} passage(s) in total).`)
          }
          // The summary lets the model judge a long document from page 1
          // instead of paging blindly to find out what it is holding.
          const summary = result.summary === '' ? '' : `\n\nSummary: ${result.summary}`
          const more = result.has_more ? `\n\n(more passages available: request page ${result.page + 1})` : ''
          const cut = result.truncated ? '\n(content truncated)' : ''
          return text(`Document ${label}, passages ${result.returned_chunks} of ${result.total_chunks} `
            + `(page ${result.page}):${summary}\n\n${result.content}${cut}${more}`)
        },
      },
      async execute(args, exec): Promise<DocumentValue> {
        const toolName = name('read_document')
        const knowledgeId = requiredString(args, 'knowledge_id', toolName)
        const page = boundedIntArg(args, 'page', 1, 10_000)
        const pageSize = boundedIntArg(args, 'page_size', 20, 100)
        const [result, metadata] = await Promise.all([
          client.listChunks({ knowledgeId, page, pageSize }, exec.signal),
          // Only page 1 is worth the extra call and the summary's tokens: by
          // page 2 the model has already seen what this document is. Metadata
          // is context, not the payload, so a deployment that cannot serve it
          // must still hand over the text.
          page === 1
            ? client.getDocument(knowledgeId, exec.signal).catch(() => ({}) as DocumentRecord)
            : Promise.resolve({} as DocumentRecord),
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 索引、权限和问答会话分别如何影响回执？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

主动问答在没有既有 session ID 时会创建一个服务端会话；流必须收到完成事件才保留答案。默认库是请求参数选择，访问权限由目标服务决定，本次不使用生产内容。同仓服务新版加入 Wiki 状态与单独授权的重试，并在重解析时排除和文档原件重叠的提取图像清理对象。它们改变部署端资料恢复与可见状态，未改变子包搜索、读取或问答调用。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-weknora/src/tools.ts:523-545](https://github.com/Tencent/WeKnora/blob/91da837714736d80502eaf963d036bc5e89939a4/packages/dsh-weknora/src/tools.ts#L523-L545)

查询范围、会话创建及回执。

<details>
<summary>查看原文（23行）</summary>

```text
        // A custom agent resolves its own scope server-side from its
        // KBSelectionMode, and ids sent here would override that as an explicit
        // mention. The RAG pipeline has no such default: it retrieves only what
        // the request names, and answers from nothing when it names nothing.
        const knowledgeBaseIds = agentId === undefined
          ? await resolveScope(requested, [], exec.signal)
          : requested.length > 0 ? requested : config.knowledgeBaseIds
        if (agentId === undefined && knowledgeBaseIds.length === 0) {
          throw new Error(`${toolName}: this WeKnora credential can see no knowledge base, so there is `
            + 'nothing to answer from. Check the deployment\'s API key scope.')
        }
        const webSearch = argRecord(args)['web_search'] === true
        const sessionId = optionalStringArg(args, 'session_id')
          ?? await client.createSession(`dsh: ${clip(query, 60).text}`, exec.signal)
        const streamed = await client.ask({ sessionId, query, knowledgeBaseIds, agentId, webSearch }, exec.signal)
        return {
          answer: streamed.answer.trim(),
          session_id: streamed.sessionId,
          pipeline: agentId === undefined ? 'rag' : 'agent',
          tool_calls: streamed.toolCalls,
          references: streamed.references.slice(0, config.maxResults).map(reference => ({
            knowledge_id: typeof reference.knowledge_id === 'string' ? reference.knowledge_id : '',
            document: documentLabel(reference),
```

</details>

**依据 2 · 源码核查**：[packages/dsh-weknora/src/client.ts:416-432](https://github.com/Tencent/WeKnora/blob/91da837714736d80502eaf963d036bc5e89939a4/packages/dsh-weknora/src/client.ts#L416-L432)

流中断拒绝。

<details>
<summary>查看原文（17行）</summary>

```text
    if (!completed && buffer !== '') consumeLine(buffer.replace(/\r$/, ''))
  } catch (cause) {
    if (cause instanceof WeknoraApiError) throw cause
    throw new WeknoraApiError(`POST ${path} stream failed: ${describeTransportFailure(cause, callerSignal)}`)
  } finally {
    await reader.cancel().catch(() => undefined)
  }

  // WeKnora ends every answer with a `complete` event. Without it the stream was
  // cut short, and handing the model the partial text would present a truncated
  // answer as a whole one.
  if (!completed) {
    throw new WeknoraApiError(`POST ${path} ended before WeKnora completed the answer; `
      + `${answer.join('').length} character(s) had streamed`)
  }

  return { answer: answer.join(''), references, sessionId: resolvedSessionId, toolCalls }
```

</details>

**依据 3 · 源码核查**：[internal/router/routes_knowledge.go:379-388](https://github.com/Tencent/WeKnora/blob/91da837714736d80502eaf963d036bc5e89939a4/internal/router/routes_knowledge.go#L379-L388)

Wiki 源结果与重试审批。

<details>
<summary>查看原文（10行）</summary>

```text

		// Special pages
		wikiRead.GET("/index", g.Viewer(), g.KBAccessRead("kb_id"), wikiHandler.GetIndex)

		// Source document results and recovery
		wikiRead.GET("/documents", g.Viewer(), g.KBAccessRead("kb_id"), wikiHandler.ListDocuments)
		wiki.POST("/retry", g.OwnedWikiKBOrAdmin(), g.KBAccessWrite("kb_id"), wikiHandler.RetryDocuments)

		// Graph and stats
		wikiRead.GET("/graph", g.Viewer(), g.KBAccessRead("kb_id"), wikiHandler.GetGraph)
```

</details>

**依据 4 · 源码核查**：[internal/application/service/knowledge_process.go:635-655](https://github.com/Tencent/WeKnora/blob/91da837714736d80502eaf963d036bc5e89939a4/internal/application/service/knowledge_process.go#L635-L655)

重解析时保护同索引标识的源对象。

<details>
<summary>查看原文（21行）</summary>

```text
		// 不返回错误，继续处理（可能没有旧数据）
	}
	if len(obsoleteImageURLs) > 0 {
		// Never delete or release the document's own source file when an
		// extracted image shares the same content-deduplicated handle.
		filtered := make([]string, 0, len(obsoleteImageURLs))
		for _, url := range obsoleteImageURLs {
			if url != "" && url != knowledge.FilePath {
				filtered = append(filtered, url)
			}
		}
		if len(filtered) > 0 {
			deleteExtractedImagesWithResolver(
				ctx,
				s.newPathFileServiceResolver(ctx, kb, s.resolveFileService(ctx, kb)),
				knowledgeResourceOwners(s.resourceCatalog, knowledge.ID),
				filtered,
			)
		}
	}

```

</details>

#### 缺口

- 未确认所用实际服务版本和该部署的索引可见范围。
  **影响**：不能从子包字节相同断言文档恢复和查询返回不变。
  **进一步探讨**：用预置完整、跨页和未入库合成文档分别核对 Web 与 DSH 的可见结果。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 同一个制度查证的成本与准确性怎么验证？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

未验证假设：分页标记和条文链接可以减少重复门户切换。首次要准备获准的隔离库和版本一致的 DSH；持续检查资料索引、服务权限、分页及问答留下的会话；超时或缺页回资料门户。以两个明确例外的样本量总耗时、准确率和恢复用时，未测费用、调用次数和效率。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-weknora/src/tools.ts:400-430](https://github.com/Tencent/WeKnora/blob/91da837714736d80502eaf963d036bc5e89939a4/packages/dsh-weknora/src/tools.ts#L400-L430)

分页可作为人工核对项。

<details>
<summary>查看原文（31行）</summary>

```text
        },
        render: (_args, value) => {
          const result = value as DocumentValue
          const label = result.title === '' ? result.knowledge_id : `${result.title} (${result.knowledge_id})`
          if (result.returned_chunks === 0) {
            return text(`Document ${label} has no passage on page ${result.page} `
              + `(${result.total_chunks} passage(s) in total).`)
          }
          // The summary lets the model judge a long document from page 1
          // instead of paging blindly to find out what it is holding.
          const summary = result.summary === '' ? '' : `\n\nSummary: ${result.summary}`
          const more = result.has_more ? `\n\n(more passages available: request page ${result.page + 1})` : ''
          const cut = result.truncated ? '\n(content truncated)' : ''
          return text(`Document ${label}, passages ${result.returned_chunks} of ${result.total_chunks} `
            + `(page ${result.page}):${summary}\n\n${result.content}${cut}${more}`)
        },
      },
      async execute(args, exec): Promise<DocumentValue> {
        const toolName = name('read_document')
        const knowledgeId = requiredString(args, 'knowledge_id', toolName)
        const page = boundedIntArg(args, 'page', 1, 10_000)
        const pageSize = boundedIntArg(args, 'page_size', 20, 100)
        const [result, metadata] = await Promise.all([
          client.listChunks({ knowledgeId, page, pageSize }, exec.signal),
          // Only page 1 is worth the extra call and the summary's tokens: by
          // page 2 the model has already seen what this document is. Metadata
          // is context, not the payload, so a deployment that cannot serve it
          // must still hand over the text.
          page === 1
            ? client.getDocument(knowledgeId, exec.signal).catch(() => ({}) as DocumentRecord)
            : Promise.resolve({} as DocumentRecord),
```

</details>

**依据 2 · 源码核查**：[packages/dsh-weknora/src/client.ts:424-432](https://github.com/Tencent/WeKnora/blob/91da837714736d80502eaf963d036bc5e89939a4/packages/dsh-weknora/src/client.ts#L424-L432)

失败分支可模拟。

```text
  // WeKnora ends every answer with a `complete` event. Without it the stream was
  // cut short, and handing the model the partial text would present a truncated
  // answer as a whole one.
  if (!completed) {
    throw new WeknoraApiError(`POST ${path} ended before WeKnora completed the answer; `
      + `${answer.join('').length} character(s) had streamed`)
  }

  return { answer: answer.join(''), references, sessionId: resolvedSessionId, toolCalls }
```

#### 缺口

- 没有跨页查证耗时、问答资源及人工复核数据。
  **影响**：不能从工具齐备推出实际的足量复核。
  **进一步探讨**：用两份有原文的合成制度计时人工门户与插件并记录缺页。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
