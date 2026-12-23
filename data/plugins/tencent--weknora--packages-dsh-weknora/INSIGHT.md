# WeKnora for DSH

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[291ca9f](https://github.com/Tencent/WeKnora/tree/291ca9f57b02317636063ce4cb7bcaf701b6af20/packages/dsh-weknora)

<!-- BEGIN META -->
[![GitHub ★ 39,851](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=39%2C851&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Tencent/WeKnora) [![npm 30d 6,807](https://img.shields.io/static/v1?label=npm+30d&message=6%2C807&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@wxg-prc-cpg/dsh-weknora) [![最新发布 2026-08-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@wxg-prc-cpg/dsh-weknora)
<!-- END META -->

> **功能**：在 DSH 检索 WeKnora 组织资料，按文档编号翻阅段落，也可请求带参考资料的问答。

> **亮点**：分开提供标题与正文命中，保留定位信息以及分页和裁剪状态，便于回查。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：末页仍可能被裁剪。未指定会话的问答会创建记录，断流也不保证撤回。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 查内部制度时，返回文件名能支持引用吗？](#detail-section-11)
  - [Q02 · 最后一页是否一定包含全部剩余条款？](#detail-section-12)
  - [Q03 · 只想查阅时，直接问答会留下什么？](#detail-section-13)
  - [Q04 · 已有门户的团队怎样判断是否值得接入？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要在处理任务时逐条核对内部制度的团队，可先找文档再回查例外条款。

在 WeKnora 门户直接查阅原文需要切换页面，也便于完整检查上下文。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型工具 | 按配置注册四类知识工具 | 限可访问资料，问答会创建或使用会话 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 工具服务 | 必需 | 注册工具 | 无调用入口 |
| 可访问的 WeKnora 与授权范围 | 必需 | 检索资料 | 范围为空时暂停 |
| 问答服务 | 可选 | 生成回答 | 仅检索与阅读 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 配置 | 管理员限定服务和工具 | 确认授权范围 |
| 搜索 | 使用者区分标题与正文 | 仅标题时继续阅读 |
| 核对 | 检查页码和裁剪标志 | 缺文时回原件 |
| 问答 | 按需启用并复核引文 | 断流查会话 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 部署 | 知识库基础设施费用未知 | 配置访问权限 | 已有部署可复用 |
| 查询 | 请求与模型成本未知 | 逐段核对 | 页数影响投入 |
| 恢复 | 重复请求成本未知 | 查原件和会话 | 故障耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 检索 | 按名查询失败仍可保留段落 | 索引是否完整 |
| 阅读 | 区分裁剪和下一页 | 原文是否全覆盖 |

> **思考**：末页仍可能被裁剪。未指定会话的问答会创建记录，断流也不保证撤回。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：分开提供标题与正文命中，保留定位信息以及分页和裁剪状态，便于回查。[Q01](#research-q01) [Q02](#research-q02)

标题和元数据失败可保留段落，流式问答缺结束事件会报错，错误处理按结果用途区分。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

末页仍可能被裁剪。未指定会话的问答会创建记录，断流也不保证撤回。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

已有授权知识库的团队先只开搜索和阅读，无法定位原文时回门户核对。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查客户端工具和失败路径，未验证部署后的检索质量。

- 已检查：作者 README、包清单、源码路径 packages/dsh-weknora/README.md、packages/dsh-weknora/src/index.ts、packages/dsh-weknora/src/tools.ts、packages/dsh-weknora/src/client.ts、packages/dsh-weknora/src/config.ts 及固定范围 inventory；组件：packages/dsh-weknora。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：限定 DSH 子包，不评估后端索引和生产租户权限。
- 下一步：选有已知例外条款的资料，对照原件、末页与截断标志。

**分析版本**

- **仓库**：[Tencent/WeKnora](https://github.com/Tencent/WeKnora)
- **版本号**：0.1.0（[固定提交 291ca9f](https://github.com/Tencent/WeKnora/tree/291ca9f57b02317636063ce4cb7bcaf701b6af20)）
- **版本日期**：2026-12-22（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

将文档编号、页码和裁剪提示放到引文旁，检验能否缩短复核时间且不增加漏引。[Q04](#research-q04)

选有已知例外条款的资料，对照原件、末页与截断标志。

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

[![Issue 未关闭 695](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=695&color=737b86&logo=github)](https://github.com/Tencent/WeKnora/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 254](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=254&color=737b86&logo=github)](https://github.com/Tencent/WeKnora/issues?q=is%3Aissue+created%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z) [![近30天关闭 112](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=112&color=737b86&logo=github)](https://github.com/Tencent/WeKnora/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z)



统计日期：2026-12-23。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 查组织资料，怎样判断拿到的是否足以支持一条引用？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 查内部制度时，返回文件名能支持引用吗？

**研究主题**：场景与需求、功能与机制、依赖、兼容与流程

#### 完整回答

DSH 加载配置后按开关注册工具，使用指定的 WeKnora 服务和可访问的资料库。搜索先确定库或文档范围，无目标就报错。正文检索与按名查找并行，后者失败时仍返回段落。标题候选还要筛选范围并排除已经命中的文档。标题只能帮助定位，应按文档编号继续核对段落及原文。

#### 证据与依据

**依据 1 · 作者声明**：[packages/dsh-weknora/README.md:7-12](https://github.com/Tencent/WeKnora/blob/291ca9f57b02317636063ce4cb7bcaf701b6af20/packages/dsh-weknora/README.md#L7-L12)

作者定位为组织资料查询

```text
A [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (`dsh`) plugin that gives the harness agent
first-class access to a [WeKnora](https://github.com/Tencent/WeKnora) knowledge base: hybrid retrieval, full document
reading, and WeKnora's own composed answers with citations.

dsh ships no retrieval, embedding or knowledge-base capability of its own — its search tools (`grep`, `glob`) read the
workspace, and `web_search` reads the internet. This plugin fills that gap with your organization's documents.
```

**依据 2 · 源码核查**：[packages/dsh-weknora/src/index.ts:28-36](https://github.com/Tencent/WeKnora/blob/291ca9f57b02317636063ce4cb7bcaf701b6af20/packages/dsh-weknora/src/index.ts#L28-L36)

按配置注册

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

**依据 3 · 源码核查**：[packages/dsh-weknora/src/tools.ts:121-146](https://github.com/Tencent/WeKnora/blob/291ca9f57b02317636063ce4cb7bcaf701b6af20/packages/dsh-weknora/src/tools.ts#L121-L146)

按范围筛选标题

<details>
<summary>查看原文（26行）</summary>

```text
 * Keep the by-name matches worth showing: inside the scope the caller asked
 * for, and not already represented by a passage hit. WeKnora's by-name search
 * spans the whole tenant, so the scope filter is what stops a narrowed call
 * from reporting documents outside it.
 */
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
```

</details>

**依据 4 · 源码核查**：[packages/dsh-weknora/src/tools.ts:331-358](https://github.com/Tencent/WeKnora/blob/291ca9f57b02317636063ce4cb7bcaf701b6af20/packages/dsh-weknora/src/tools.ts#L331-L358)

并行检索与局部降级

<details>
<summary>查看原文（28行）</summary>

```text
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
        }
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 最后一页是否一定包含全部剩余条款？

**研究主题**：工程质量与复用、缺陷与关键质疑、功能与机制

#### 完整回答

读文档时按分段序号排序，首屏另取元数据，元数据失败也能展示正文。合并的文本有字符预算，预算倍数最多按十段计算。是否还有下一页却只由页码、页大小和总段数决定。因此最后一页依然可能被截短。查看 truncated 后再决定缩小每页段数并重新定位，单段过长时应回原件核实。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-weknora/src/tools.ts:411-424](https://github.com/Tencent/WeKnora/blob/291ca9f57b02317636063ce4cb7bcaf701b6af20/packages/dsh-weknora/src/tools.ts#L411-L424)

分页提示及请求

<details>
<summary>查看原文（14行）</summary>

```text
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
```

</details>

**依据 2 · 源码核查**：[packages/dsh-weknora/src/tools.ts:428-448](https://github.com/Tencent/WeKnora/blob/291ca9f57b02317636063ce4cb7bcaf701b6af20/packages/dsh-weknora/src/tools.ts#L428-L448)

排序、裁剪和两个独立标志

<details>
<summary>查看原文（21行）</summary>

```text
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
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 只想查阅时，直接问答会留下什么？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

普通问答先解析可查范围，指定 Agent 时允许沿用其配置。没有提供会话编号就会创建服务端会话，并以问题开头生成标题。网络搜索需显式传入 true。收到完整结束事件才交付拼接答案和参考资料，提前断流会抛错，但此前的会话可能已经建立。完成事件只能说明流结束，不能证明每条引文可靠。参考条目还会按 maxResults 截取，单条内容受 maxChunkChars 限制。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-weknora/src/tools.ts:524-549](https://github.com/Tencent/WeKnora/blob/291ca9f57b02317636063ce4cb7bcaf701b6af20/packages/dsh-weknora/src/tools.ts#L524-L549)

范围与新会话标题

<details>
<summary>查看原文（26行）</summary>

```text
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
        }
```

</details>

**依据 2 · 源码核查**：[packages/dsh-weknora/src/client.ts:261-271](https://github.com/Tencent/WeKnora/blob/291ca9f57b02317636063ce4cb7bcaf701b6af20/packages/dsh-weknora/src/client.ts#L261-L271)

会话请求

<details>
<summary>查看原文（11行）</summary>

```text
  /** Create a conversation container to hold one or more asked questions. */
  async createSession(title: string, signal: AbortSignal): Promise<string> {
    const envelope = await this.fetchJson<{ id?: string }>('/sessions', {
      method: 'POST',
      body: { title },
    }, signal)
    const id = envelope.data?.id
    if (typeof id !== 'string' || id === '') {
      throw new WeknoraApiError('POST /sessions returned no session id')
    }
    return id
```

</details>

**依据 3 · 源码核查**：[packages/dsh-weknora/src/client.ts:423-432](https://github.com/Tencent/WeKnora/blob/291ca9f57b02317636063ce4cb7bcaf701b6af20/packages/dsh-weknora/src/client.ts#L423-L432)

缺少完成事件时报错

<details>
<summary>查看原文（10行）</summary>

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

</details>

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 已有门户的团队怎样判断是否值得接入？

**研究主题**：采用判断、效果与总成本、贡献与相对优势、新假设与验证

#### 完整回答

反复在 DSH 核对多份材料时，可先只启用检索和阅读，减少来回切换及主动问答的会话记录。仍需维护访问范围，检索会发往指定服务，逐页读取也增加请求与上下文。可将文档编号、页码、裁剪标志并排放在引文旁，与门户对照记录核对时间和漏引例外条款的次数。若漏引增加或耗时不降，仍用门户。四个工具默认都开启。若要完全退出，应移除配置行，全部关掉会触发配置错误。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-weknora/src/config.ts:167-190](https://github.com/Tencent/WeKnora/blob/291ca9f57b02317636063ce4cb7bcaf701b6af20/packages/dsh-weknora/src/config.ts#L167-L190)

范围、超时和工具开关

<details>
<summary>查看原文（24行）</summary>

```text
  const resolved: ResolvedConfig = {
    baseUrl,
    apiKey: optionalString(config.apiKey, 'apiKey', violations),
    tenantId: optionalString(config.tenantId, 'tenantId', violations),
    knowledgeBaseIds: stringList(config.knowledgeBaseIds, 'knowledgeBaseIds', violations) ?? [],
    agentId: optionalString(config.agentId, 'agentId', violations),
    maxResults: positiveInt(config.maxResults, 'maxResults', violations) ?? DEFAULTS.maxResults,
    maxChunkChars: positiveInt(config.maxChunkChars, 'maxChunkChars', violations) ?? DEFAULTS.maxChunkChars,
    requestTimeoutMs: positiveInt(config.requestTimeoutMs, 'requestTimeoutMs', violations) ?? DEFAULTS.requestTimeoutMs,
    chatTimeoutMs: positiveInt(config.chatTimeoutMs, 'chatTimeoutMs', violations) ?? DEFAULTS.chatTimeoutMs,
    resourceUrls: resourceUrls === 'public' ? 'public' : 'handle',
    toolPrefix,
    tools: {
      listKnowledgeBases: toggle(toolToggles.listKnowledgeBases, 'tools.listKnowledgeBases', true, violations),
      search: toggle(toolToggles.search, 'tools.search', true, violations),
      readDocument: toggle(toolToggles.readDocument, 'tools.readDocument', true, violations),
      ask: toggle(toolToggles.ask, 'tools.ask', true, violations),
    },
  }

  if (!Object.values(resolved.tools).some(Boolean)) {
    violations.push('at least one tool must stay enabled; remove the plugin row instead of disabling all of them')
  }
  if (violations.length > 0) throw new ConfigError(violations)
```

</details>

**依据 2 · 源码核查**：[packages/dsh-weknora/src/client.ts:123-141](https://github.com/Tencent/WeKnora/blob/291ca9f57b02317636063ce4cb7bcaf701b6af20/packages/dsh-weknora/src/client.ts#L123-L141)

服务请求配置

<details>
<summary>查看原文（19行）</summary>

```text
    const headers: Record<string, string> = {
      'Content-Type': 'application/json',
      'Accept': 'application/json',
    }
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
```

</details>

**依据 3 · 源码核查**：[packages/dsh-weknora/src/tools.ts:438-448](https://github.com/Tencent/WeKnora/blob/291ca9f57b02317636063ce4cb7bcaf701b6af20/packages/dsh-weknora/src/tools.ts#L438-L448)

可用于复核的字段

<details>
<summary>查看原文（11行）</summary>

```text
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

#### 缺口

- 未测试特定部署的索引和召回
  **影响**：无法量化节省时间或漏引风险
  **进一步探讨**：使用含已知例外条款的授权文档逐条比对

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
