# DSH Knowledge

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[47470c6](https://github.com/lemoncat7/dsh-knowledge/tree/47470c6f5805699b4259784575ff39ea34e8092b)

<!-- BEGIN META -->
[![GitHub ★ 30](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=30&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lemoncat7/dsh-knowledge) [![npm 30d 9,424](https://img.shields.io/static/v1?label=npm+30d&message=9%2C424&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@lemoncat7/dsh-knowledge) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@lemoncat7/dsh-knowledge)
<!-- END META -->

> **功能**：为 DSH 提供本地或远程知识库、按会话范围召回、内容回写与 Web 管理。

> **亮点**：[Q01](#research-q01) [Q02](#research-q02) 将当前请求和挂载资料联系起来，并在会话里提供可读取的引用。

> **主要限制**：[Q03](#research-q03) 取消及切换体现队列状态，已写入内容仍需核对目标数据库或服务。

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
  - [Q01 · 需要查指定知识库的 DSH 用户能得到何种自动召回？](#detail-section-11)
  - [Q02 · 按知识库读取怎么约束范围，换来源后哪些状态需要重查？](#detail-section-12)
  - [Q03 · 本地和远程回写、管理和取消分别作用在哪里？](#detail-section-13)
  - [Q04 · 最小只读测试如何判断是否优于手工文档？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：使用 DSH 维护项目资料的开发者需要查当前知识文档并核对来源。

直接阅读项目文件能核对来源与版本，插件多一条会话内检索和提示路径。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 资料召回 | 当前会话查文档 | 需要有效挂载及查询 |
| 异步回写 | 提取并更新已有知识源 | 取消不能撤回已写入内容 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH llm、tools 和本地配置 | 必需 | 知识库和检索 | 回文件 |
| 可读本地或远程资料 | 查询必需 | 获取内容 | 没有搜索匹配 |
| 实际写入授权 | 回写必需 | 提交到固定目标 | 保持只读 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户以隔离配置选已知资料 | 来源可验 |
| 核对 | 查引用并打开原文 | 来源和状态吻合 |
| 退出 | 换来源后重新搜索 | 未知时回原文 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 本地存储或远程部署未知 | 核对权限 | 未测 |
| 持续 | 查询及可选模型未知 | 核对来源 | 未有节时数据 |
| 恢复 | 重试资源未知 | 查持久状态 | 取消不逆转 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 范围内查询 | 按挂载搜索 | 越界实际值 |
| 回写恢复 | 固定目标及任务状态 | 远程恢复完整性 |

> **思考**：[Q03](#research-q03) 取消及切换体现队列状态，已写入内容仍需核对目标数据库或服务。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) [Q02](#research-q02) 将当前请求和挂载资料联系起来，并在会话里提供可读取的引用。

按连接切换绑定写回目标，单独观察任务状态和实际资料。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 取消及切换体现队列状态，已写入内容仍需核对目标数据库或服务。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 从固定公开资料的独立只读测试开始；来源无法确认时回读项目文档。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查本地默认、工具范围与队列恢复分支；没有宿主、远程权限或对照收益结果。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/index.ts、src/recall.ts、src/tools.ts、src/writeback/queue.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根源码的召回、显式工具和管理回写，未审所有日历、笔记和外部身份集成。
- 下一步：计划用已知来源对照搜索与读取，未执行目标。

**分析版本**

- **仓库**：[lemoncat7/dsh-knowledge](https://github.com/lemoncat7/dsh-knowledge)
- **版本号**：2.23.2（[固定提交 47470c6](https://github.com/lemoncat7/dsh-knowledge/tree/47470c6f5805699b4259784575ff39ea34e8092b)）
- **版本日期**：2026-11-26（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提议同时显示挂载及读取版本以减少旧引用误用，仍待试验。

计划用已知来源对照搜索与读取，未执行目标。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 97 | 2566 | — | — | 59422 |
| .mjs | source | 33 | 3809 | 3693 | 105 | — |
| .ts | source | 105 | 19058 | 17510 | 407 | — |
| .tsx | source | 9 | 1719 | 1599 | 33 | — |
| .mjs | test | 102 | 13055 | 12296 | 194 | — |
| .mjs | example | 2 | 118 | 109 | 12 | — |
| .js | source | 60 | 10430 | 9880 | 179 | — |
| .jsx | source | 21 | 1675 | 1630 | 14 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/lemoncat7/dsh-knowledge/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/lemoncat7/dsh-knowledge/issues?q=is%3Aissue+created%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z)

暂未获取：近30天关闭。

统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：确认在 DSH 会话中如何找到当前挂载的知识文档，明确回写、切换及退出边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 需要查指定知识库的 DSH 用户能得到何种自动召回？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

当开发者反复查同一项目的规范、工作日志和交接文档时，可为会话挂载适用的资料。默认 profile 补丁挂载知识库，本地服务默认启用管理而不开放公共 API。宿主在模型步前等待既有决策，清掉历史召回消息，根据当前请求、挂载范围和排序阈值组成一次需引用的候选。禁用、无有效请求、无挂载、无可用内容或搜索异常时可继续无自动召回的会话。与手工复制文件相比自动召回多了按当前请求选资料的一步，仍要核原文。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:3-12](https://github.com/lemoncat7/dsh-knowledge/blob/47470c6f5805699b4259784575ff39ea34e8092b/cordis.patch.yml#L3-L12)

安装和本地默认配置。

<details>
<summary>查看原文（10行）</summary>

```text
- insert:
    - id: knowledge
      name: '@lemoncat7/dsh-knowledge'
      config:
        backend: local
        databasePath: !!js dshHomePath('knowledge/knowledge.sqlite')
        connectionPath: !!js dshHomePath('knowledge/connection.json')
        exposeApi: false
        exposeWeb: true
        extractionEnabled: true
```

</details>

**依据 2 · 源码核查**：[src/index.ts:157-168](https://github.com/lemoncat7/dsh-knowledge/blob/47470c6f5805699b4259784575ff39ea34e8092b/src/index.ts#L157-L168)

实际登记召回、目录和工具。

<details>
<summary>查看原文（12行）</summary>

```text
  registerKnowledgeRecall(runtime, provider, resolved, handleCodec)
  registerKnowledgeCatalog(runtime, provider, resolved)
  registerKnowledgeTools(runtime, provider, handleCodec, noteHandleCodec, (path,query,signal) => {
    if (!journalRuntime) throw connectionError(503, '工作日报读取服务尚未就绪')
    return journalRuntime.read(path,query,signal)
  }, (method,path,data,query,signal) => {
    if (!journalRuntime) throw connectionError(503, '工作日历服务尚未就绪')
    return journalRuntime.calendar(method,path,data,query,signal)
  })
  runtime.provide?.(KNOWLEDGE_TRACKING_SERVICE, createKnowledgeTrackingService(provider))
  runtime.provide?.(KNOWLEDGE_MOUNT_MANAGEMENT_SERVICE, createKnowledgeMountManagement(provider, () => providerRouter.revision))
  runtime.provide?.('dshKnowledgeNoteRecording', createNoteRecording(provider))
```

</details>

**依据 3 · 源码核查**：[src/recall.ts:26-66](https://github.com/lemoncat7/dsh-knowledge/blob/47470c6f5805699b4259784575ff39ea34e8092b/src/recall.ts#L26-L66)

当前请求取数及异常后进入原会话。

<details>
<summary>查看原文（41行）</summary>

```text
export function registerKnowledgeRecall(
  ctx: RuntimeContextLike,
  provider: KnowledgeProvider,
  config: ResolvedConfig,
  codec: KnowledgeHandleCodec,
): () => void {
  return ctx.on('agent/pre-step', async (payload, next): Promise<PreStepDecision> => {
    const decision = await next()
    if (decision.kind !== 'enter') return decision
    const messages = decision.messages.filter(message => !isKnowledgeSurfaceMessage(message))
    const sanitized: PreStepDecision = messages.length === decision.messages.length
      ? decision
      : { kind: 'enter', messages }
    if (config.autoRecallLimit === 0) return sanitized
    const query = automaticRecallQuery(payload, sanitized)
    if (!shouldRecall(query)) return sanitized
    const recordUsage = usageRecorder(provider, payload.agent, payload.turn)
    try {
      const mounts = await resolveRecallMounts(provider, payload.agent, payload.signal)
      if (mounts.length === 0) return sanitized
      const searched = await searchMountedKnowledge(
        provider,
        payload.agent,
        mounts,
        query,
        Math.min(config.autoRecallLimit * 3, 20),
        codec,
        payload.signal,
      )
      const hits = selectAutomaticRecallHits(searched, config.autoRecallLimit, config.autoRecallMinScore)
      const included: string[] = []
      const text = formatAutomaticRecall(hits, config.recallMaxChars, included)
      if (text.length === 0) return sanitized
      recordUsage('auto', included)
      return { kind: 'enter', messages: [...messages, createRecallMessage(text)] }
    } catch (error) {
      if (!payload.signal.aborted) {
        ctx.logger.warn(`dsh-knowledge: automatic recall failed open: ${error instanceof Error ? error.message : String(error)}`)
      }
      return sanitized
    }
```

</details>

#### 缺口

- 未测召回路径正常时的相关度和遗漏率。
  **影响**：只确认触发和退路，不能保证看到了依据。
  **进一步探讨**：用一条已知项目规则比较手工回源与自动召回。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 按知识库读取怎么约束范围，换来源后哪些状态需要重查？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

显式搜索要求提供已挂载的知识库，执行时用实际 agent 和当前挂载选出查询范围，缺少挂载返回空提示。匹配结果提供短句柄，读取接口要求原样持有该引用；源码所示编码器绑定当前知识连接标识。工具说明给出重启或换来源后句柄可能失效，并建议重新搜索，不应猜测句柄。以上能说明用户路径如何使用当前范围和版本，但不等价于共享宿主对角色的完整授权，特别是管理面和会话面需核对不同。

#### 证据与依据

**依据 1 · 源码核查**：[src/tools.ts:211-239](https://github.com/lemoncat7/dsh-knowledge/blob/47470c6f5805699b4259784575ff39ea34e8092b/src/tools.ts#L211-L239)

重新计算当前挂载和实际搜索。

<details>
<summary>查看原文（29行）</summary>

```text
function searchTool(provider: KnowledgeProvider, codec: KnowledgeHandleCodec): ToolDefinitionLike {
  return {
    name: 'knowledge_search',
    description: 'Second-stage knowledge retrieval. Search one exact knowledge base returned by knowledge_base_search. The base must still be mounted for recall in THIS session. Returns ranked snippets and short session-bound references in handle; call knowledge_read with that exact handle. Never invent or reconstruct references. If a reference is unavailable, search again and read before retrying a mutation.',
    parameters: {
      type: 'object',
      additionalProperties: false,
      properties: {
        query: { type: 'string', description: 'What to find. Prefer focused words from the current user request.' },
        base: { type: 'string', description: 'Exact mounted knowledge-base id or name returned by knowledge_base_search.' },
        limit: { type: 'integer', description: 'Maximum ranked results, default 8 and maximum 20.' },
      },
      required: ['query', 'base'],
    },
    output: textOutput,
    isConcurrencySafe: () => true,
    async execute(raw: unknown, exec: ToolRunContextLike): Promise<string> {
      const agent = requireAgent(exec)
      const args = asRecord(raw)
      const query = requireNonEmptyString(args.query, 'query', 6000)
      const base = requireNonEmptyString(args.base, 'base', 200)
      const limit = optionalInteger(args.limit, 'limit', 1, 20) ?? 8
      const recordUsage = usageRecorder(provider, agent)
      const mounts = selectMounts(await resolveRecallMounts(provider, agent, exec.signal), base)
      if (mounts.length === 0) return 'No knowledge bases are mounted for recall in this session.'
      const hits = await searchMountedKnowledge(provider, agent, mounts, query, limit, codec, exec.signal)
      const result = formatSearchResults(query, hits)
      recordUsage('search', hits.map(hit => hit.entry.id))
      return result
```

</details>

**依据 2 · 源码核查**：[src/tools.ts:244-267](https://github.com/lemoncat7/dsh-knowledge/blob/47470c6f5805699b4259784575ff39ea34e8092b/src/tools.ts#L244-L267)

读取契约及版本参数。

<details>
<summary>查看原文（24行）</summary>

```text
function readTool(provider: KnowledgeProvider, codec: KnowledgeHandleCodec): ToolDefinitionLike {
  return {
    name: 'knowledge_read',
    description: 'Read one approved knowledge document using the exact short handle returned by knowledge_search. Handles are session-bound and may expire after restart or a source switch; search again on REFERENCE_UNAVAILABLE, never repeat the stale reference. Long documents are paginated; when a result says it was truncated, call again with the reported offset. Body truncation is separate from reference validity.',
    parameters: {
      type: 'object',
      additionalProperties: false,
      properties: {
        handle: { type: 'string', description: 'Exact opaque handle returned by knowledge_search. Do not reconstruct it.' },
        offset: { type: 'integer', description: 'Character offset for continuing a long section; default 0.' },
        maxChars: { type: 'integer', description: 'Characters to return, default 12000 and maximum 20000.' },
        expectedVersion: { type: 'integer', description: 'Version returned by search; use when reading a passage offset. If changed, search again for its new location.' },
      },
      required: ['handle'],
    },
    output: textOutput,
    isConcurrencySafe: () => true,
    async execute(raw: unknown, exec: ToolRunContextLike): Promise<string> {
      const agent = requireAgent(exec)
      const args = asRecord(raw)
      const handle = requireNonEmptyString(args.handle, 'handle', 4096)
      const offset = optionalInteger(args.offset, 'offset', 0, 1_000_000) ?? 0
      const maxChars = optionalInteger(args.maxChars, 'maxChars', 500, 20_000) ?? 12_000
      const expectedVersion = optionalInteger(args.expectedVersion, 'expectedVersion', 1, Number.MAX_SAFE_INTEGER)
```

</details>

**依据 3 · 源码核查**：[src/index.ts:140-155](https://github.com/lemoncat7/dsh-knowledge/blob/47470c6f5805699b4259784575ff39ea34e8092b/src/index.ts#L140-L155)

连接目标和句柄编码绑定。

<details>
<summary>查看原文（16行）</summary>

```text
  const destination = (): string => activeConnection.backend === 'local' ? `local:${resolved.databasePath}` : `remote:${activeConnection.remoteUrl}`
  const writebackQueue = resolved.extractionEnabled ? new WritebackQueue(resolved.writebackQueuePath!, async (work, checkpoint, signal) => {
    if (connectionChanging) throw new WritebackDeferred('知识库连接正在切换，等待稳定后回写')
    if (work.destination !== destination()) throw new Error('知识库连接已切换，旧回写仍绑定原目标；请恢复原连接后重试')
    const existing = await provider.extractionJob(work.snapshot.sourceKey, signal)
    if (existing?.status === 'completed') return statusFromExtractionJob(existing, false)
    if (existing?.status === 'failed' && existing.attempts >= 3) await provider.resetExtraction(work.snapshot.sourceKey, signal)
    const result = await coordinator.runSnapshot(work.snapshot, signal, checkpoint)
    if (result.status !== 'duplicate') return statusFromExtractionResult(result)
    const job = await provider.extractionJob(work.snapshot.sourceKey, signal)
    if (job?.status === 'completed') return statusFromExtractionJob(job, false)
    if (job?.status === 'running') throw new WritebackDeferred('上一次远端回写租约尚未释放，等待恢复')
    throw new Error(job?.lastError ?? '未能确认远端回写状态，请重试')
  }, message => runtime.logger.warn(message), () => ({everyTurns:clientSettings.extractionEveryTurns??1,idleSeconds:clientSettings.extractionIdleSeconds??180,maxChars:resolved.extractionMaxInputChars})) : undefined
  const handleCodec = new KnowledgeHandleCodec(randomBytes(32), () => createHash('sha256').update(destination()).digest('hex'))
  const noteHandleCodec = new KnowledgeNoteHandleCodec(randomBytes(32))
```

</details>

#### 缺口

- 未实测换来源、重启、更新文档后的同句柄与授权差异。
  **影响**：不宜把已知 reference 跨会话或环境复用。
  **进一步探讨**：用两个测试资料来源分别核对搜索、快照版本和读取退路。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 本地和远程回写、管理和取消分别作用在哪里？

**研究主题**：功能与机制、缺陷与关键质疑、依赖、兼容与流程、工程质量与复用、效果与总成本

#### 完整回答

回写任务固定计划的目的地。连接切换时执行等待，已切到不同目标则将旧任务留在原目标语义，已完成的来源键可直接读回；不明的远程状态改报等待或错误。取消时若正在运行则先登记取消和触发 abort，对完成或已落库内容不做逆向撤销。管理 Web 读面按当前连接选择本地同源 API 或远程代理，公共 API 是单独开关并校验本地模式。首次和持续成本包括部署、索引、可能的模型提取及权限核对。共享使用前须分别验证正式数据、管理接口和真实写入。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:140-153](https://github.com/lemoncat7/dsh-knowledge/blob/47470c6f5805699b4259784575ff39ea34e8092b/src/index.ts#L140-L153)

目标绑定、等待状态和来源键去重。

<details>
<summary>查看原文（14行）</summary>

```text
  const destination = (): string => activeConnection.backend === 'local' ? `local:${resolved.databasePath}` : `remote:${activeConnection.remoteUrl}`
  const writebackQueue = resolved.extractionEnabled ? new WritebackQueue(resolved.writebackQueuePath!, async (work, checkpoint, signal) => {
    if (connectionChanging) throw new WritebackDeferred('知识库连接正在切换，等待稳定后回写')
    if (work.destination !== destination()) throw new Error('知识库连接已切换，旧回写仍绑定原目标；请恢复原连接后重试')
    const existing = await provider.extractionJob(work.snapshot.sourceKey, signal)
    if (existing?.status === 'completed') return statusFromExtractionJob(existing, false)
    if (existing?.status === 'failed' && existing.attempts >= 3) await provider.resetExtraction(work.snapshot.sourceKey, signal)
    const result = await coordinator.runSnapshot(work.snapshot, signal, checkpoint)
    if (result.status !== 'duplicate') return statusFromExtractionResult(result)
    const job = await provider.extractionJob(work.snapshot.sourceKey, signal)
    if (job?.status === 'completed') return statusFromExtractionJob(job, false)
    if (job?.status === 'running') throw new WritebackDeferred('上一次远端回写租约尚未释放，等待恢复')
    throw new Error(job?.lastError ?? '未能确认远端回写状态，请重试')
  }, message => runtime.logger.warn(message), () => ({everyTurns:clientSettings.extractionEveryTurns??1,idleSeconds:clientSettings.extractionIdleSeconds??180,maxChars:resolved.extractionMaxInputChars})) : undefined
```

</details>

**依据 2 · 源码核查**：[src/index.ts:251-265](https://github.com/lemoncat7/dsh-knowledge/blob/47470c6f5805699b4259784575ff39ea34e8092b/src/index.ts#L251-L265)

公共 API 与本地模式约束。

<details>
<summary>查看原文（15行）</summary>

```text
    const applyPublicApiRoute = (enabled: boolean): void => {
      disposePublicApi?.()
      disposePublicApi = undefined
      if (enabled) {
        if (managementProvider === undefined) throw connectionError(409, '当前 DSH 没有可供远程访问的本地知识库。')
        disposePublicApi = registerKnowledgeApi(httpRuntime, managementProvider, resolved.apiPrefix, {
          worklog: journalDispatch,
          shareRequestPolicy: () => ({ trustedPrivateOrigins: trustedShareOrigins }),
        })
      }
    }
    const updateClientSettings = async (patch: { publicApiEnabled?: boolean; writebackProvider?: string | null; writebackModel?: string | null; extractionEveryTurns?:number; extractionIdleSeconds?:number }): Promise<ReturnType<typeof publicApiView>> => {
      const enabled = patch.publicApiEnabled ?? publicApiEnabled
      if (enabled && activeConnection.backend !== 'local') throw connectionError(409, '请先把知识库来源切换为本地，再开启远程 API。')
      if (persistedServicePath === undefined) throw connectionError(409, '当前插件没有配置持久化路径，无法保存远程 API 状态。')
```

</details>

**依据 3 · 源码核查**：[src/index.ts:299-319](https://github.com/lemoncat7/dsh-knowledge/blob/47470c6f5805699b4259784575ff39ea34e8092b/src/index.ts#L299-L319)

Web 管理后端选择。

<details>
<summary>查看原文（21行）</summary>

```text
    const applyManagementApiRoute = (): void => {
      disposeManagementApi?.()
      disposeManagementApi = undefined
      if (!resolved.exposeWeb) return
      if (activeConnection.backend === 'remote') {
        disposeManagementApi = registerRemoteManagementProxy(httpRuntime, LOCAL_MANAGEMENT_API_PREFIX, () => activeConnection, {
          current: publicApiView,
          update: updateClientSettings,
        },()=>({replica:(provider as import('./remote-provider.js').RemoteKnowledgeProvider).noteReplica,vault:(provider as import('./remote-provider.js').RemoteKnowledgeProvider).noteVault}))
      } else if (managementProvider !== undefined) {
        disposeManagementApi = registerKnowledgeApi(httpRuntime, managementProvider, LOCAL_MANAGEMENT_API_PREFIX, {
          authMode: 'same-origin',
          ...(localNoteVault?{noteWorkspace:{vault:localNoteVault}}:{}),
          service: { current: publicApiView, update: updateClientSettings },
          shareRequestPolicy: () => ({ trustedPrivateOrigins: trustedShareOrigins }),
        })
      }
    }
    refreshManagementApi = applyManagementApiRoute
    applyManagementApiRoute()
    httpRuntime.effect(() => () => { disposeManagementApi?.() }, 'dsh-knowledge.management-api')
```

</details>

**依据 4 · 源码核查**：[src/writeback/queue.ts:175-196](https://github.com/lemoncat7/dsh-knowledge/blob/47470c6f5805699b4259784575ff39ea34e8092b/src/writeback/queue.ts#L175-L196)

取消、信号和已落盘不撤销。

<details>
<summary>查看原文（22行）</summary>

```text
  cancel(key: string): WritebackStatus {
    key=this.leader(key)
    if (this.closed) throw new Error('知识库回写队列已关闭')
    this.db.exec('BEGIN IMMEDIATE')
    try {
      const current = this.status(key)
      if (!current) throw Object.assign(new Error('回写任务不存在'), { status: 404 })
      if (current.status === 'running') {
        this.db.prepare('UPDATE queue_jobs SET cancel_requested=1,view=? WHERE source_key=?').run(JSON.stringify({ ...current, cancelRequested: true, summary: '知识库回写 · 正在取消，等待当前写入结束' }), key)
      } else if (current.status !== 'completed' && current.status !== 'cancelled') {
        this.finishCancellation(key)
      }
      this.db.exec('COMMIT')
    } catch (error) { this.db.exec('ROLLBACK'); throw error }
    if (this.activeKey === key) this.controller?.abort(new Error('用户取消回写'))
    this.kick()
    return this.status(key)!
  }

  private finishCancellation(key: string): void {
    const view: WritebackStatus = { status: 'cancelled', summary: '知识库回写 · 已取消；已写入的内容不会撤销', retryable: false }
    this.db.prepare("UPDATE queue_jobs SET status='cancelled',payload=NULL,plan=NULL,view=? WHERE source_key=?").run(JSON.stringify(view), key)
```

</details>

#### 缺口

- 未运行业务模型或远程中断恢复。
  **影响**：不能假设取消等于数据未产生，成本和访问范围仍未知。
  **进一步探讨**：用一次性资料先核回写状态、目标实际数据和取消读回。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 最小只读测试如何判断是否优于手工文档？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

从不含敏感数据且版本明确的项目资料开始，先只观察一个会话能否返回正确的引用与文档；比较同模型、人工作业时间和是否引用旧版本。首用核对宿主及挂载，持续会有远程查询或本机索引，回写另增加模型和对账成本，均未知。可证伪假设是为命中展示当次挂载来源和读取版本，能让用户更快识别资料切换后旧引用；若仍发生来源误认，或人工复核抵消收益，则沿用仓库手查。先保留读记录，未确认边界前不启用业务写回。

#### 证据与依据

**依据 1 · 源码核查**：[src/tools.ts:227-247](https://github.com/lemoncat7/dsh-knowledge/blob/47470c6f5805699b4259784575ff39ea34e8092b/src/tools.ts#L227-L247)

引用和当前挂载作为对照。

<details>
<summary>查看原文（21行）</summary>

```text
    async execute(raw: unknown, exec: ToolRunContextLike): Promise<string> {
      const agent = requireAgent(exec)
      const args = asRecord(raw)
      const query = requireNonEmptyString(args.query, 'query', 6000)
      const base = requireNonEmptyString(args.base, 'base', 200)
      const limit = optionalInteger(args.limit, 'limit', 1, 20) ?? 8
      const recordUsage = usageRecorder(provider, agent)
      const mounts = selectMounts(await resolveRecallMounts(provider, agent, exec.signal), base)
      if (mounts.length === 0) return 'No knowledge bases are mounted for recall in this session.'
      const hits = await searchMountedKnowledge(provider, agent, mounts, query, limit, codec, exec.signal)
      const result = formatSearchResults(query, hits)
      recordUsage('search', hits.map(hit => hit.entry.id))
      return result
    },
  }
}

function readTool(provider: KnowledgeProvider, codec: KnowledgeHandleCodec): ToolDefinitionLike {
  return {
    name: 'knowledge_read',
    description: 'Read one approved knowledge document using the exact short handle returned by knowledge_search. Handles are session-bound and may expire after restart or a source switch; search again on REFERENCE_UNAVAILABLE, never repeat the stale reference. Long documents are paginated; when a result says it was truncated, call again with the reported offset. Body truncation is separate from reference validity.',
```

</details>

**依据 2 · 源码核查**：[src/index.ts:140-152](https://github.com/lemoncat7/dsh-knowledge/blob/47470c6f5805699b4259784575ff39ea34e8092b/src/index.ts#L140-L152)

读写目标选择需要核对。

<details>
<summary>查看原文（13行）</summary>

```text
  const destination = (): string => activeConnection.backend === 'local' ? `local:${resolved.databasePath}` : `remote:${activeConnection.remoteUrl}`
  const writebackQueue = resolved.extractionEnabled ? new WritebackQueue(resolved.writebackQueuePath!, async (work, checkpoint, signal) => {
    if (connectionChanging) throw new WritebackDeferred('知识库连接正在切换，等待稳定后回写')
    if (work.destination !== destination()) throw new Error('知识库连接已切换，旧回写仍绑定原目标；请恢复原连接后重试')
    const existing = await provider.extractionJob(work.snapshot.sourceKey, signal)
    if (existing?.status === 'completed') return statusFromExtractionJob(existing, false)
    if (existing?.status === 'failed' && existing.attempts >= 3) await provider.resetExtraction(work.snapshot.sourceKey, signal)
    const result = await coordinator.runSnapshot(work.snapshot, signal, checkpoint)
    if (result.status !== 'duplicate') return statusFromExtractionResult(result)
    const job = await provider.extractionJob(work.snapshot.sourceKey, signal)
    if (job?.status === 'completed') return statusFromExtractionJob(job, false)
    if (job?.status === 'running') throw new WritebackDeferred('上一次远端回写租约尚未释放，等待恢复')
    throw new Error(job?.lastError ?? '未能确认远端回写状态，请重试')
```

</details>

#### 缺口

- 未进行同任务实测或安全验证。
  **影响**：仅可做隔离只读试用。
  **进一步探讨**：记录同一份任务在手工与插件下的正确引用、耗时和失败处理。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
