# WeKnora DSH

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[975b10c](https://github.com/Tencent/WeKnora/tree/975b10c3df8b99c6ec0917fb034e5d4a6dadec71/packages/dsh-weknora)

<!-- BEGIN META -->
[![GitHub ★ 38,602](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=38%2C602&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Tencent/WeKnora) [![npm 30d 10,111](https://img.shields.io/static/v1?label=npm+30d&message=10%2C111&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@wxg-prc-cpg/dsh-weknora) [![最新发布 2026-08-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@wxg-prc-cpg/dsh-weknora)
<!-- END META -->

> **功能**：为 DeepSeek Harness 提供 WeKnora 知识库检索、文档补读和问答工具。

> **亮点**：[Q01](#research-q01) 使已有服务的检索和补证进入一个任务上下文。[Q02](#research-q02) 的流式完成判定和会话标识为下一轮追问提供可核对记录。

> **主要限制**：[Q03](#research-q03) 的默认库不能当作服务端权限边界，[Q04](#research-q04) 的服务器和索引变化也会改变返回结果。问答的会话写入须纳入退出流程。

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
  - [Q01 · 怎么在同一 DSH 任务找到制度条目并核对原文？](#detail-section-11)
  - [Q02 · 问答何时创建或续接会话，怎样区分完整和中断结果？](#detail-section-12)
  - [Q03 · 默认库、API 能力与资源链接分别约束什么？](#detail-section-13)
  - [Q04 · 同一连接器实现为什么仍可能收到不同的服务端搜索结果？](#detail-section-14)
  - [Q05 · 什么团队值得限量试用，何时退回手工核对？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 的对象是已有资料管理员和 WeKnora 服务、需要在一次 DSH 任务里核对制度原文的团队。

网页可逐项检查资料，直接调用 API 可自选参数。集成价值是同一任务里把检索和补读变成带来源线索的工具结果，底层检索质量仍由 WeKnora 部署决定。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 列知识库 | 确定可见库 | 由服务键和租户决定 |
| 搜索 | 找段落及相关文档 | 按名增强可能降级 |
| 补读 | 跨页查看原文 | 关注页码和截断 |
| 问答 | 按会话获取综合与引用 | 需要聊天权限并写入远端会话 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 工具服务 | 必需 | 提供工具注册 | 无法注册 |
| WeKnora API 和权限 | 必需 | 按部署检索 | 请求拒绝或无可用库 |
| 服务聊天权限 | 仅问答 | 会话和流式综合 | 仅保留检索与补读 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理员选合成库和最小权限 | 工具只见预期范围 |
| 检索 | Agent 找原文并补读 | 核对文档和分页 |
| 采用判断 | 用户核对引用和异常 | 必要时回退网页 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 独立部署和索引资源 | 分配凭据及配置 | 真实用量未知 |
| 持续 | 检索及可选模型请求 | 维护索引与兼容 | 价格与吞吐未测 |
| 失败恢复 | 复检可能再请求服务 | 核对分页、授权和会话记录 | 恢复时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 引用补读 | 从命中衔接文档分页 | 本文档召回与节时 |
| 问答 | 显式完成并返回引用记录 | 目标服务中断语义和正确率 |
| 权限 | 检索和问答分开授权 | 实际部署键和资源可见性 |

> **思考**：[Q03](#research-q03) 的默认库不能当作服务端权限边界，[Q04](#research-q04) 的服务器和索引变化也会改变返回结果。问答的会话写入须纳入退出流程。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 使已有服务的检索和补证进入一个任务上下文。[Q02](#research-q02) 的流式完成判定和会话标识为下一轮追问提供可核对记录。

[Q01](#research-q01) 保留主要检索而隔离增强失败，[Q02](#research-q02) 把流中断明确转成错误。[Q04](#research-q04) 的版本一致性检查属于独立 WeKnora 服务器。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 的默认库不能当作服务端权限边界，[Q04](#research-q04) 的服务器和索引变化也会改变返回结果。问答的会话写入须纳入退出流程。

<a id="detail-section-6"></a>

### 1.5 使用建议

先按 [Q05](#research-q05) 做一次原文查证。仍无法给出段落落点时，应退出自动检索并使用现有资料门户。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认同提交子包挂载、结果运行机制与同仓服务变化。远端实际效果未验证，采用假设留待对照。

- 已检查：作者 README、包清单、源码路径 internal/application/service/knowledgebase_search_results.go、internal/router/routes_chat.go、packages/dsh-weknora/README_CN.md、packages/dsh-weknora/cordis.patch.yml、packages/dsh-weknora/package.json、packages/dsh-weknora/src/client.ts、packages/dsh-weknora/src/index.ts、packages/dsh-weknora/src/tools.ts 及固定范围 inventory；组件：packages/dsh-weknora。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定子包、构建声明和有限同仓服务器源码。作者所述模拟集成环境没有在本轮执行。
- 下一步：用专门的合成库验证授权、原文分页、会话写入和中断结果，并核对目标部署版本。

**分析版本**

- **仓库**：[Tencent/WeKnora](https://github.com/Tencent/WeKnora)
- **版本号**：0.1.0（[固定提交 975b10c](https://github.com/Tencent/WeKnora/tree/975b10c3df8b99c6ec0917fb034e5d4a6dadec71)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出以分页标记和人工原文复核作为制度类任务的最小验收。用有明确答案的合成制度与网页比较，若遗漏内容或增加操作时间就放弃。

用专门的合成库验证授权、原文分页、会话写入和中断结果，并核对目标部署版本。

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

[![Issue 未关闭 576](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=576&color=737b86&logo=github)](https://github.com/Tencent/WeKnora/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 331](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=331&color=737b86&logo=github)](https://github.com/Tencent/WeKnora/issues?q=is%3Aissue+created%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z) [![近30天关闭 181](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=181&color=737b86&logo=github)](https://github.com/Tencent/WeKnora/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：已有 WeKnora 部署的团队怎样在 DSH 核对制度原文，为什么连接器执行文件相同仍需核对服务端结果？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 怎么在同一 DSH 任务找到制度条目并核对原文？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

已有内部 WeKnora 的开发者在 DSH 出具制度说明时，需要找到相关原文，能精确定位并补读上下文。包在宿主注册独立的检索和阅读工具，Agent 可在同一任务里搜索段落，利用标题匹配发现候选文档，然后按文档标识补读。段落检索和按名补充并行，按名错误降级为空，所以找不到按名增强不能解释为知识库没有该文档。阅读按分块索引排序，分页状态和截断独立返回，首屏摘要失败仍可保留正文；完整引用需根据这两个标记决定是否继续。相比在网页手工复制或维护裸 API 提示，增量是把证据收集组合成可调用结果，而原文命中质量决定于服务端和库内容。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-weknora/src/index.ts:22-36](https://github.com/Tencent/WeKnora/blob/975b10c3df8b99c6ec0917fb034e5d4a6dadec71/packages/dsh-weknora/src/index.ts#L22-L36)

apply 校验配置后将工具逐个注册到宿主。

<details>
<summary>查看原文（15行）</summary>

```text
/**
 * Register the configured tools. Each registration is an effect, so unloading
 * or reconfiguring the plugin withdraws the tools without a restart.
 * @param ctx - the Cordis context, with `ctx.tools` injected.
 * @param config - the plugin's `config` row; validated here so a typo fails the load.
 */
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

</details>

**依据 2 · 源码核查**：[packages/dsh-weknora/src/tools.ts:338-357](https://github.com/Tencent/WeKnora/blob/975b10c3df8b99c6ec0917fb034e5d4a6dadec71/packages/dsh-weknora/src/tools.ts#L338-L357)

段落是主要检索结果，按名匹配可单独失败。

<details>
<summary>查看原文（20行）</summary>

```text
        // Fail here rather than let WeKnora answer 400: the model can act on a
        // message naming the argument to supply, not on a transport error.
        if (knowledgeBaseIds.length === 0 && knowledgeIds.length === 0) {
          throw new Error(`${toolName}: this WeKnora credential can see no knowledge base, so there is `
            + 'nothing to search. Check the deployment\'s API key scope.')
        }
        const limit = boundedIntArg(args, 'max_results', config.maxResults, config.maxResults)
        const [hits, named] = await Promise.all([
          client.search({ query, knowledgeBaseIds, knowledgeIds }, exec.signal),
          // By-name matching is an enrichment, and older WeKnora builds may not
          // route it. Losing it must not cost the model its passages.
          client.findDocuments({ keyword: query, limit }, exec.signal).catch(() => []),
        ])
        const results = hits.slice(0, limit).map((hit, index) => projectHit(hit, index + 1, config.maxChunkChars))
        return {
          query,
          knowledge_base_ids: knowledgeBaseIds,
          count: results.length,
          results,
          documents: projectNamedDocuments(named, results, knowledgeBaseIds, knowledgeIds),
```

</details>

**依据 3 · 源码核查**：[packages/dsh-weknora/src/tools.ts:417-449](https://github.com/Tencent/WeKnora/blob/975b10c3df8b99c6ec0917fb034e5d4a6dadec71/packages/dsh-weknora/src/tools.ts#L417-L449)

分页和截断分别表示不同的不完整，元数据缺失仍能返回正文。

<details>
<summary>查看原文（33行）</summary>

```text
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
        ])
        const ordered = [...result.chunks].sort(orderByChunkIndex)
        const joined = ordered.map(chunk => typeof chunk.content === 'string' ? chunk.content : '').join('\n\n')
        const clipped = clip(joined, config.maxChunkChars * Math.max(1, Math.min(ordered.length, 10)))
        const title = typeof metadata.title === 'string' && metadata.title.trim() !== ''
          ? metadata.title.trim()
          : typeof metadata.file_name === 'string' ? metadata.file_name.trim() : ''
        return {
          knowledge_id: knowledgeId,
          title,
          summary: clip(typeof metadata.description === 'string' ? metadata.description.trim() : '', config.maxChunkChars).text,
          page: result.page,
          page_size: result.pageSize,
          total_chunks: result.total,
          returned_chunks: ordered.length,
          has_more: result.page * result.pageSize < result.total,
          truncated: clipped.truncated,
          content: clipped.text,
        }
```

</details>

#### 缺口

- 缺少同一内部制度的手工与工具对照
  **影响**：节时和引用正确率无法量化
  **进一步探讨**：用带答案的两份合成制度比较引用准确与为用户补证的步骤数

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 问答何时创建或续接会话，怎样区分完整和中断结果？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

提供会话标识时复用，缺少时调用服务端新建。工具按是否选择服务端 Agent 切换问答形态，发送查询并返回引用、会话、流水线和调用痕迹；会话问答是有状态的。更新说明现在明确撤掉笼统的只读说法，对知识内容的无写工具与服务端会话写入作了区分。客户端按 SSE 类型接收内容及引用，等待 complete 事件，缺少终止事件时报错并撤销读取，而不是把已经取得的半截内容当成答案。已有引用上限与正文截断仍会缩短可见材料，完整事件不足以保证结论正确。

#### 证据与依据

**依据 1 · 作者声明**：[packages/dsh-weknora/README_CN.md:97-103](https://github.com/Tencent/WeKnora/blob/975b10c3df8b99c6ec0917fb034e5d4a6dadec71/packages/dsh-weknora/README_CN.md#L97-L103)

作者对知识内容和服务端会话的写入范围分别说明。

```text

## 权限与数据流

插件不提供入库、修改分块或删除知识库内容的工具。列出知识库、检索和读取文档只需要 `retrieve` 权限。
`weknora_ask` 还需要 `chat` 权限。未提供 `session_id` 时，它会在 WeKnora 服务端创建会话；提供时则继续该会话。
这次问答会记录在 WeKnora 会话中；插件会流式获取答案，并返回会话 ID 供后续追问。

```

**依据 2 · 源码核查**：[packages/dsh-weknora/src/tools.ts:518-548](https://github.com/Tencent/WeKnora/blob/975b10c3df8b99c6ec0917fb034e5d4a6dadec71/packages/dsh-weknora/src/tools.ts#L518-L548)

没有会话标识才新建；返回形态含引用和会话 ID。

<details>
<summary>查看原文（31行）</summary>

```text
      async execute(args, exec): Promise<AskValue> {
        const toolName = name('ask')
        const query = requiredString(args, 'query', toolName)
        const requested = stringArrayArg(args, 'knowledge_base_ids')
        const agentId = optionalStringArg(args, 'agent_id') ?? config.agentId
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
            chunk_index: typeof reference.chunk_index === 'number' ? reference.chunk_index : -1,
            content: clip(typeof reference.content === 'string' ? reference.content : '', config.maxChunkChars).text,
          })),
```

</details>

**依据 3 · 源码核查**：[packages/dsh-weknora/src/client.ts:379-397](https://github.com/Tencent/WeKnora/blob/975b10c3df8b99c6ec0917fb034e5d4a6dadec71/packages/dsh-weknora/src/client.ts#L379-L397)

流事件区分正文、引用、错误和完成。

<details>
<summary>查看原文（19行）</summary>

```text
    if (typeof event.session_id === 'string' && event.session_id !== '') resolvedSessionId = event.session_id
    switch (event.response_type) {
      case 'answer':
        if (typeof event.content === 'string') answer.push(event.content)
        break
      case 'references':
        if (Array.isArray(event.knowledge_references)) references = event.knowledge_references
        break
      case 'tool_call':
        for (const call of event.tool_calls ?? []) {
          const name = call.function?.name ?? call.name
          if (typeof name === 'string' && name !== '' && !toolCalls.includes(name)) toolCalls.push(name)
        }
        break
      case 'error':
        throw new WeknoraApiError(`POST ${path} streamed an error: ${event.content ?? 'unknown error'}`)
      case 'complete':
        completed = true
        break
```

</details>

**依据 4 · 源码核查**：[packages/dsh-weknora/src/client.ts:403-432](https://github.com/Tencent/WeKnora/blob/975b10c3df8b99c6ec0917fb034e5d4a6dadec71/packages/dsh-weknora/src/client.ts#L403-L432)

流提前结束会明确失败。

<details>
<summary>查看原文（30行）</summary>

```text
  try {
    while (!completed) {
      const { done, value } = await reader.read()
      if (done) break
      buffer += decoder.decode(value, { stream: true })
      let newline = buffer.indexOf('\n')
      while (newline >= 0) {
        consumeLine(buffer.slice(0, newline).replace(/\r$/, ''))
        buffer = buffer.slice(newline + 1)
        if (completed) break
        newline = buffer.indexOf('\n')
      }
    }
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

#### 缺口

- 真实服务中断后的远端问答记录和重试表现未测
  **影响**：不能假设客户端失败等于服务端不存在新记录
  **进一步探讨**：在隔离服务分别检查新建、续接和流中断后的记录状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 默认库、API 能力与资源链接分别约束什么？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

默认库是调用便利：调用方显式传库优先，未指定时依次看默认配置、文档限定及服务可见库。段落和按名查找并行，但后者发送关键字和上限，不发送默认库；工具在得到结果之后才按要求的库或特定文档过滤。按文档 ID 的摘要及分块读取也不应用默认库。自定义 Agent 分支未给出显式或配置范围时省略库参数，让服务端选择。因而配置默认库不能约束这些出站行为，结果过滤也不能替代服务权限。边界应由服务端最小 API 能力和租户权限承担，连接配置中的租户选择也不等于该键具备租户权限。当前服务路由对检索和聊天要求独立能力，适合只做制度核查的部署可先不启用问答。公开资源模式只是请求；服务拒绝特定公开资源模式时客户端改用句柄重试。普通 403 不触发这一退回，它还要求响应理由明确对应公开模式拒绝。用户不得把可读段落、可见库和可分发资源视作同一授权。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-weknora/src/tools.ts:168-184](https://github.com/Tencent/WeKnora/blob/975b10c3df8b99c6ec0917fb034e5d4a6dadec71/packages/dsh-weknora/src/tools.ts#L168-L184)

作用域选择的优先级和可见库缓存。

<details>
<summary>查看原文（17行）</summary>

```text
  let everyId: Promise<string[]> | undefined
  const allKnowledgeBaseIds = async (signal: AbortSignal): Promise<string[]> => {
    everyId ??= client.listKnowledgeBases(signal).then(
      bases => bases.map(kb => typeof kb.id === 'string' ? kb.id : '').filter(id => id !== ''),
      (error: unknown) => {
        everyId = undefined
        throw error
      },
    )
    return await everyId
  }
  const resolveScope = async (requested: string[], knowledgeIds: string[], signal: AbortSignal): Promise<string[]> => {
    if (requested.length > 0) return requested
    if (config.knowledgeBaseIds.length > 0) return config.knowledgeBaseIds
    if (knowledgeIds.length > 0) return []
    return await allKnowledgeBaseIds(signal)
  }
```

</details>

**依据 2 · 源码核查**：[packages/dsh-weknora/src/client.ts:222-250](https://github.com/Tencent/WeKnora/blob/975b10c3df8b99c6ec0917fb034e5d4a6dadec71/packages/dsh-weknora/src/client.ts#L222-L250)

同一客户端的标题查找和按文档读取都未发送知识库约束。

<details>
<summary>查看原文（29行）</summary>

```text
  async findDocuments(
    input: { keyword: string, limit: number },
    signal: AbortSignal,
  ): Promise<DocumentRecord[]> {
    const envelope = await this.fetchJson<DocumentRecord[]>('/knowledge/search', {
      method: 'GET',
      query: { keyword: input.keyword, limit: input.limit },
    }, signal)
    return Array.isArray(envelope.data) ? envelope.data : []
  }

  /** A document's metadata, including the generated summary WeKnora stores as `description`. */
  async getDocument(knowledgeId: string, signal: AbortSignal): Promise<DocumentRecord> {
    const envelope = await this.fetchJson<DocumentRecord>(
      `/knowledge/${encodeURIComponent(knowledgeId)}`,
      { method: 'GET' },
      signal,
    )
    return envelope.data ?? {}
  }

  /** One page of a document's stored chunks, in storage order. */
  async listChunks(
    input: { knowledgeId: string, page: number, pageSize: number },
    signal: AbortSignal,
  ): Promise<ChunkPage> {
    const envelope = await this.fetchJson<ChunkRecord[]>(`/chunks/${encodeURIComponent(input.knowledgeId)}`, {
      method: 'GET',
      query: { page: input.page, page_size: input.pageSize },
```

</details>

**依据 3 · 源码核查**：[packages/dsh-weknora/src/tools.ts:126-148](https://github.com/Tencent/WeKnora/blob/975b10c3df8b99c6ec0917fb034e5d4a6dadec71/packages/dsh-weknora/src/tools.ts#L126-L148)

按名结果在收到之后按文档或知识库过滤。

<details>
<summary>查看原文（23行）</summary>

```text
function projectNamedDocuments(
  named: DocumentRecord[],
  passages: SearchHit[],
  knowledgeBaseIds: string[],
  knowledgeIds: string[],
): DocumentMatch[] {
  const already = new Set(passages.map(hit => hit.knowledge_id))
  const scope = new Set(knowledgeBaseIds)
  const wanted = new Set(knowledgeIds)
  const out: DocumentMatch[] = []
  for (const document of named) {
    const id = typeof document.id === 'string' ? document.id : ''
    const kbId = typeof document.knowledge_base_id === 'string' ? document.knowledge_base_id : ''
    if (id === '' || already.has(id)) continue
    if (wanted.size > 0 ? !wanted.has(id) : !scope.has(kbId)) continue
    const title = typeof document.title === 'string' && document.title.trim() !== ''
      ? document.title.trim()
      : typeof document.file_name === 'string' ? document.file_name : id
    out.push({
      knowledge_id: id,
      title,
      knowledge_base_id: kbId,
      knowledge_base: typeof document.knowledge_base_name === 'string' ? document.knowledge_base_name : kbId,
```

</details>

**依据 4 · 源码核查**：[packages/dsh-weknora/src/tools.ts:521-537](https://github.com/Tencent/WeKnora/blob/975b10c3df8b99c6ec0917fb034e5d4a6dadec71/packages/dsh-weknora/src/tools.ts#L521-L537)

Agent 分支的范围由显式范围或配置给出，两者为空时保持空集合。

<details>
<summary>查看原文（17行）</summary>

```text
        const requested = stringArrayArg(args, 'knowledge_base_ids')
        const agentId = optionalStringArg(args, 'agent_id') ?? config.agentId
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
```

</details>

**依据 5 · 源码核查**：[packages/dsh-weknora/src/client.ts:289-296](https://github.com/Tencent/WeKnora/blob/975b10c3df8b99c6ec0917fb034e5d4a6dadec71/packages/dsh-weknora/src/client.ts#L289-L296)

空集合不发送范围字段，让服务端选择。

```text
    const route = input.agentId === undefined ? 'knowledge-chat' : 'agent-chat'
    const path = `/${route}/${encodeURIComponent(input.sessionId)}`
    const body = {
      query: input.query,
      channel: 'api',
      ...input.knowledgeBaseIds.length > 0 ? { knowledge_base_ids: input.knowledgeBaseIds } : {},
      ...input.agentId === undefined ? {} : { agent_id: input.agentId, agent_enabled: true },
      ...input.webSearch ? { web_search_enabled: true } : {},
```

**依据 6 · 源码核查**：[packages/dsh-weknora/src/client.ts:127-163](https://github.com/Tencent/WeKnora/blob/975b10c3df8b99c6ec0917fb034e5d4a6dadec71/packages/dsh-weknora/src/client.ts#L127-L163)

设置租户标题和资源模式，按已识别的拒绝原因降级。

<details>
<summary>查看原文（37行）</summary>

```text
    if (this.config.apiKey !== undefined) headers['X-API-Key'] = this.config.apiKey
    if (this.config.tenantId !== undefined) headers['X-Tenant-ID'] = this.config.tenantId
    return headers
  }

  private resourceMode(): 'handle' | 'public' {
    return this.config.resourceUrls === 'public' && !this.publicModeBlocked ? 'public' : 'handle'
  }

  private url(path: string, query?: Record<string, string | number | undefined>): string {
    const url = new URL(`${this.config.baseUrl}${path}`)
    for (const [key, value] of Object.entries(query ?? {})) {
      if (value !== undefined) url.searchParams.set(key, String(value))
    }
    if (this.resourceMode() === 'public') url.searchParams.set('resource_urls', 'public')
    return url.toString()
  }

  private isPublicModeForbidden(error: unknown): boolean {
    return error instanceof WeknoraApiError
      && this.config.resourceUrls === 'public'
      && !this.publicModeBlocked
      && error.status === 403
      && error.message.includes('resource_urls=public')
  }

  private async fetchJson<T>(
    path: string,
    init: { method: 'GET' | 'POST', body?: unknown, query?: Record<string, string | number | undefined> },
    signal: AbortSignal,
  ): Promise<Envelope<T>> {
    try {
      return await this.fetchJsonOnce(path, init, signal)
    } catch (error) {
      if (!this.isPublicModeForbidden(error)) throw error
      this.publicModeBlocked = true
      return await this.fetchJsonOnce(path, init, signal)
```

</details>

**依据 7 · 源码核查**：[internal/router/routes_chat.go:145-165](https://github.com/Tencent/WeKnora/blob/975b10c3df8b99c6ec0917fb034e5d4a6dadec71/internal/router/routes_chat.go#L145-L165)

同仓服务器将知识检索和有状态问答绑定不同的授权能力。

<details>
<summary>查看原文（21行）</summary>

```text
// surfaces; Viewer+ is sufficient because per-session/per-agent
// authorisation is enforced inside the handlers.
func RegisterChatRoutes(r *gin.RouterGroup, handler *session.Handler, g *rbacGuards) {
	// These POST routes append messages and run generation, so a scoped key
	// needs the explicit chat capability unless it has full tenant access.
	knowledgeChat := g.apiKeyGroup(r.Group("/knowledge-chat", g.Viewer()), apiKeyChat(apiKeyFullAccess()))
	{
		knowledgeChat.POST("/:session_id", handler.KnowledgeQA)
	}

	// Agent-based chat
	agentChat := g.apiKeyGroup(r.Group("/agent-chat", g.Viewer()), apiKeyChat(apiKeyFullAccess()))
	{
		agentChat.POST("/:session_id", handler.AgentQA)
	}

	// 新增知识检索接口，不需要session_id
	knowledgeSearch := g.apiKeyGroup(r.Group("/knowledge-search", g.Viewer()), apiKeyRetrieve(apiKeyFullAccess()))
	{
		knowledgeSearch.POST("", handler.SearchKnowledge)
	}
```

</details>

#### 缺口

- 目标部署的键、共享库和资源策略未知
  **影响**：不能确认某个实际团队只能访问预期文档
  **进一步探讨**：以独立合成测试库验证授权范围和不同能力的拒绝结果

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 同一连接器实现为什么仍可能收到不同的服务端搜索结果？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

子包执行文件在两个固定 Git 提交之间未变，README 新增问答持久化说明和模拟集成环境。独立运行的服务实现另有变化。旧版先以知识对象状态判断候选并花掉主命中槽位；当前服务先保留有限候选池并批量读取实际分块，再跳过不可搜索和重复分块，已持有预期内容版本时还拒绝重排所用版本不一致的分块。取消解析或不存在的知识对象仍先排除。这些边界有助于防止陈旧命中占据名额，但候选池大小和数据版本仍限制召回，不能推断实际部署的答案更准。客户端仍按 data 取回段落，本轮不把源码根提交变动当作远端服务器升级证据。

#### 证据与依据

**依据 1 · 源码核查**：[internal/application/service/knowledgebase_search_results.go:33-65](https://github.com/Tencent/WeKnora/blob/975b10c3df8b99c6ec0917fb034e5d4a6dadec71/internal/application/service/knowledgebase_search_results.go#L33-L65)

候选池受限，缺失及取消知识对象在分配结果前排除。

<details>
<summary>查看原文（33行）</summary>

```text
	tenantID := types.MustTenantIDFromContext(ctx)

	chunks = chunks[:min(len(chunks), maxRetrievalPoolSize)]
	knowledgeIDs := make([]string, 0, len(chunks))
	seenKnowledge := make(map[string]bool, len(chunks))
	for _, chunk := range chunks {
		if !seenKnowledge[chunk.KnowledgeID] {
			knowledgeIDs = append(knowledgeIDs, chunk.KnowledgeID)
			seenKnowledge[chunk.KnowledgeID] = true
		}
	}

	// Batch fetch knowledge data (include shared KB so cross-tenant retrieval works)
	logger.Infof(ctx, "Fetching knowledge data for %d IDs", len(knowledgeIDs))
	knowledgeMap, err := s.fetchKnowledgeDataWithShared(ctx, tenantID, knowledgeIDs)
	if err != nil {
		return nil, err
	}

	// Cancellation preserves partial index data for a later retry. Exclude
	// those hits before they can take a result slot or supply enrichment.
	candidates := make([]*types.IndexWithScore, 0, len(chunks))
	chunkIDs := make([]string, 0, len(chunks))
	for _, chunk := range chunks {
		knowledge := knowledgeMap[chunk.KnowledgeID]
		if knowledge == nil || knowledge.ParseStatus == types.ParseStatusCancelled {
			continue
		}
		candidates = append(candidates, chunk)
		chunkIDs = append(chunkIDs, chunk.ChunkID)
	}
	if len(candidates) == 0 {
		return nil, nil
```

</details>

**依据 2 · 源码核查**：[internal/application/service/knowledgebase_search_results.go:80-109](https://github.com/Tencent/WeKnora/blob/975b10c3df8b99c6ec0917fb034e5d4a6dadec71/internal/application/service/knowledgebase_search_results.go#L80-L109)

实际分块可搜索性、去重及预期版本比较排在主槽填满之前。

<details>
<summary>查看原文（30行）</summary>

```text
	// A stale index hit can refer to a removed, disabled, or unsynchronized
	// chunk. Hydrate the bounded candidate pool before spending primary slots.
	candidateMap := make(map[string]*types.Chunk, len(allChunks))
	for _, chunk := range allChunks {
		candidateMap[chunk.ID] = chunk
	}
	selected := make([]*types.IndexWithScore, 0, min(primaryLimit, len(candidates)))
	selectedKnowledge := make(map[string]*types.Knowledge)
	chunkMap := make(map[string]*types.Chunk)
	allChunks = nil
	for _, candidate := range candidates {
		chunk := candidateMap[candidate.ChunkID]
		if !s.isSearchableChunk(chunk) || chunkMap[candidate.ChunkID] != nil {
			continue
		}
		// A rerank score describes the scored revision. A changed chunk must
		// neither consume a primary slot nor seed context enrichment.
		if expected, ok := expectedRevisions[chunk.ID]; ok && expected != chunk.ContentRevision {
			continue
		}
		selected = append(selected, candidate)
		selectedKnowledge[candidate.KnowledgeID] = knowledgeMap[candidate.KnowledgeID]
		chunkMap[chunk.ID] = chunk
		allChunks = append(allChunks, chunk)
		if len(selected) == primaryLimit {
			break
		}
	}
	index := s.buildChunkIndex(selected)

```

</details>

**依据 3 · 源码核查**：[packages/dsh-weknora/src/client.ts:202-219](https://github.com/Tencent/WeKnora/blob/975b10c3df8b99c6ec0917fb034e5d4a6dadec71/packages/dsh-weknora/src/client.ts#L202-L219)

客户端读取服务响应 data，不投影服务端检索元数据。

<details>
<summary>查看原文（18行）</summary>

```text
  async search(
    input: { query: string, knowledgeBaseIds: string[], knowledgeIds: string[] },
    signal: AbortSignal,
  ): Promise<SearchResult[]> {
    const envelope = await this.fetchJson<SearchResult[]>('/knowledge-search', {
      method: 'POST',
      body: {
        query: input.query,
        ...input.knowledgeBaseIds.length > 0 ? { knowledge_base_ids: input.knowledgeBaseIds } : {},
        ...input.knowledgeIds.length > 0 ? { knowledge_ids: input.knowledgeIds } : {},
      },
    }, signal)
    return Array.isArray(envelope.data) ? envelope.data : []
  }

  /**
   * Find documents by title or filename. Unlike `search` this spans every
   * knowledge base the credential can see and needs no scope, so it is what
```

</details>

#### 缺口

- 实际部署版本、索引内容和延迟未知
  **影响**：无法给出召回增益或延迟变化
  **进一步探讨**：对同数据集的两个隔离服务版本比较检索引用与索引更新后的结果

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 什么团队值得限量试用，何时退回手工核对？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

已有 WeKnora、管理员和专用最小权限键的团队可先让同一 DSH 会话检索并补读一份无敏感信息的制度。启动成本主要是宿主、专用 profile、租户键和已入库资料；持续成本在独立服务、索引维护、宿主或服务升级复核，未取得计算费用与人工时间。错误时先区分可见范围、无命中、分页、字符截断与 SSE 未完成。退出可以停用工具并退回原门户，还需按服务政策处理已产生的问答记录。未验证的方案是将检索分页和人工引用检查配成最小验收规则。若在一组带已知答案的合成制度上，使用工具版本漏掉限制条款或补读比网页更慢，则否定其节省综合成本的假设。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-weknora/cordis.patch.yml:4-14](https://github.com/Tencent/WeKnora/blob/975b10c3df8b99c6ec0917fb034e5d4a6dadec71/packages/dsh-weknora/cordis.patch.yml#L4-L14)

Loader 挂载子包并映射服务连接配置。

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

**依据 2 · 源码核查**：[packages/dsh-weknora/src/tools.ts:432-448](https://github.com/Tencent/WeKnora/blob/975b10c3df8b99c6ec0917fb034e5d4a6dadec71/packages/dsh-weknora/src/tools.ts#L432-L448)

补读返回页码和截断，直接支持验收判据。

<details>
<summary>查看原文（17行）</summary>

```text
        const ordered = [...result.chunks].sort(orderByChunkIndex)
        const joined = ordered.map(chunk => typeof chunk.content === 'string' ? chunk.content : '').join('\n\n')
        const clipped = clip(joined, config.maxChunkChars * Math.max(1, Math.min(ordered.length, 10)))
        const title = typeof metadata.title === 'string' && metadata.title.trim() !== ''
          ? metadata.title.trim()
          : typeof metadata.file_name === 'string' ? metadata.file_name.trim() : ''
        return {
          knowledge_id: knowledgeId,
          title,
          summary: clip(typeof metadata.description === 'string' ? metadata.description.trim() : '', config.maxChunkChars).text,
          page: result.page,
          page_size: result.pageSize,
          total_chunks: result.total,
          returned_chunks: ordered.length,
          has_more: result.page * result.pageSize < result.total,
          truncated: clipped.truncated,
          content: clipped.text,
```

</details>

**依据 3 · 源码核查**：[packages/dsh-weknora/src/tools.ts:534-548](https://github.com/Tencent/WeKnora/blob/975b10c3df8b99c6ec0917fb034e5d4a6dadec71/packages/dsh-weknora/src/tools.ts#L534-L548)

问答影响会话数据及服务代价。

<details>
<summary>查看原文（15行）</summary>

```text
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
            chunk_index: typeof reference.chunk_index === 'number' ? reference.chunk_index : -1,
            content: clip(typeof reference.content === 'string' ? reference.content : '', config.maxChunkChars).text,
          })),
```

</details>

#### 缺口

- 宿主兼容、服务开销和管理员恢复工时未知
  **影响**：只支持有条件的小范围试用
  **进一步探讨**：记录同一任务从搜索到可核对原文的时间、引用落点以及错误处理

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
