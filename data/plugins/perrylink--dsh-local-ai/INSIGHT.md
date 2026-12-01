# DSH Local AI

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[bd6dd9c](https://github.com/PerryLink/dsh-local-ai/tree/bd6dd9c3f3f2001ee8d9223681bd62142d691e8c)

<!-- BEGIN META -->
[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PerryLink/dsh-local-ai) [![npm 30d 7,171](https://img.shields.io/static/v1?label=npm+30d&message=7%2C171&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-local-ai) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-local-ai)
<!-- END META -->

> **功能**：把 Ollama 等本机模型接入 DSH，提供模型查看与可选的自动路由。

> **亮点**：[Q01](#research-q01) 将本机服务和宿主会话模型连在一起。

> **主要限制**：[Q02](#research-q02) 本机候选的早期失败可能回原云路径，因此需要验证实际出口。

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
  - [Q01 · 已有本机模型的 DSH 开发者为什么接上这层？](#detail-section-11)
  - [Q02 · 为何使用本机策略后仍要核对请求出口？](#detail-section-12)
  - [Q03 · 如何确认本机路由相对原设置的收益，何时退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要在 DSH 用本机模型处理可公开的简单编码任务。

手动选择独立本机模型已有能力，插件增加宿主会话和可选自动切换。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 本机模型 | 直接使用 Ollama 或兼容后端 | 按实际模型核查 |
| 管理 | 查看模型/运行状态 | 不要混入基础写入测试 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH llm、Ollama 或兼容后端 | 必需 | 接模型 | 停止调用 |
| 已批准的路径 | 必需 | 核对回退 | 不用敏感任务 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户核版本及模型 | 能对照实际路径 |
| 核对 | 比较固定样本 | 结果与成本可查 |
| 退出 | 核不到出口回原路由 | 保留原配置 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 模型与算力未知 | 核模型和配置 | 未执行 |
| 持续 | 资源未测 | 核实际出口 | 云费用未知 |
| 恢复 | 重复请求未知 | 回原路径 | 先核故障状态 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 宿主接入 | 本机模型路由 | 真实支持范围 |
| 回退 | 流分界 | 实际外发 |

> **思考**：[Q02](#research-q02) 本机候选的早期失败可能回原云路径，因此需要验证实际出口。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将本机服务和宿主会话模型连在一起。

按输出提交边界分流，不在中途拼接替代答案。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 本机候选的早期失败可能回原云路径，因此需要验证实际出口。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 先核本机状态，再用公开任务比较真实出口。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持适配、路由和管理，实际性能与出口未测试。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/index.ts、src/route.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：抽读根宿主、路由与状态；未审所有模型、网络和数据路径。
- 下一步：用公开的固定样本分别核正常和故障。未执行。

**分析版本**

- **仓库**：[PerryLink/dsh-local-ai](https://github.com/PerryLink/dsh-local-ai)
- **版本号**：0.2.33（[固定提交 bd6dd9c](https://github.com/PerryLink/dsh-local-ai/tree/bd6dd9c3f3f2001ee8d9223681bd62142d691e8c)）
- **版本日期**：2026-11-26（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 让实际出口和回退原因共同可见，待检验是否减少误判。

用公开的固定样本分别核正常和故障。未执行。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 13 | 2895 | — | — | 29052 |
| .mjs | source | 10 | 707 | 472 | 177 | — |
| .ts | source | 18 | 2954 | 2011 | 735 | — |
| .ts | test | 19 | 2025 | 1609 | 222 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/PerryLink/dsh-local-ai/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/PerryLink/dsh-local-ai/issues?q=is%3Aissue+created%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z) [![近30天关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/PerryLink/dsh-local-ai/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断本机模型怎样接入 DSH，哪些失败可能回原路由。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 已有本机模型的 DSH 开发者为什么接上这层？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

需要反复做简单代码总结的开发者可从当前 DSH 会话调用已具备的本机模型。Cordis 补丁放入宿主模块，宿主登记 Ollama 及独立的兼容后端，之后在 llm 流中按已配置规则选择本机。已显式使用本机 provider 的请求不再被重复路由，普通请求在首个匹配时转入，没有匹配继续原路径。相对另开客户端，增量是在同一会话选择和管理模型；本机服务是否可用、支持工具和满足任务仍需核对。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:5-15](https://github.com/PerryLink/dsh-local-ai/blob/bd6dd9c3f3f2001ee8d9223681bd62142d691e8c/cordis.patch.yml#L5-L15)

根包挂载和默认无自动转发。

<details>
<summary>查看原文（11行）</summary>

```text
# Off by default: the `route` list is empty, so no request is re-routed to a
# local model until you configure at least one rule (or select the `ollama`
# provider explicitly).
- insert:
    - id: dsh-local-ai
      name: dsh-local-ai
      config:
        # Ollama HTTP API base URL; /api/* paths are appended by the plugin.
        baseURL: http://127.0.0.1:11434
        # Per-request HTTP timeout in milliseconds.
        requestTimeoutMs: 30000
```

</details>

**依据 2 · 源码核查**：[src/index.ts:133-162](https://github.com/PerryLink/dsh-local-ai/blob/bd6dd9c3f3f2001ee8d9223681bd62142d691e8c/src/index.ts#L133-L162)

宿主适配器和流拦截。

<details>
<summary>查看原文（30行）</summary>

```text
export function apply(ctx: Context, config: Config = {}): void {
  const resolved = resolveConfig(config)
  const logger = ctx.logger('local-ai')
  // Lazily-bound so tests can stub `globalThis.fetch` before a call.
  const fetchImpl: FetchLike = (input, init) => globalThis.fetch(input, init)

  const adapter = new OllamaAdapter({
    config: () => resolved,
    fetchImpl,
    resolveAttachments: () => ctx.get('attachments'),
  })
  // Service Provider — registers the ollama/openai:* adapter routes, the five management tools, and the /ollama command.
  ctx.llm.registerAdapter([OLLAMA_PROVIDER], adapter)

  // OpenAI-compatible backends (LM Studio / vLLM / llama.cpp) each register as
  // their own provider id (`openai:<name>`), reusing the same adapter class.
  for (const backend of resolved.backends) {
    ctx.llm.registerAdapter([backend.providerId], new OpenAICompatibleAdapter({
      config: () => backend,
      fetchImpl,
    }))
  }

  // Routing waterfall: passthrough by default; a matched rule re-routes to the
  // local model and falls back to `next()` (the cloud) when local fails first.
  ctx.on('llm/stream', (options: GenerateOptions, next: () => AsyncIterable<StreamChunk>): AsyncIterable<StreamChunk> => {
    const decision = decideRoute(options, resolved)
    if (decision === undefined) return next()
    return routeLocal((reRouted: GenerateOptions) => ctx.llm.stream(reRouted), options, decision, next)
  })
```

</details>

**依据 3 · 源码核查**：[src/route.ts:105-118](https://github.com/PerryLink/dsh-local-ai/blob/bd6dd9c3f3f2001ee8d9223681bd62142d691e8c/src/route.ts#L105-L118)

首个匹配与本机不重复。

<details>
<summary>查看原文（14行）</summary>

```text
/**
 * Decide whether a request should route to a local model. A request already
 * addressed to a local provider (explicit selection or a prior re-route) never
 * re-routes.
 * @param options - the request.
 * @param resolved - the resolved config.
 * @returns the local provider + model to use, or `undefined` to stay on the cloud route.
 */
export function decideRoute(options: GenerateOptions<string>, resolved: ResolvedConfig): RouteDecision | undefined {
  if (isLocalProvider(options.provider, resolved)) return undefined
  for (const rule of resolved.route) {
    if (ruleMatches(rule, options)) return { provider: rule.provider, model: rule.model }
  }
  return undefined
```

</details>

#### 缺口

- 没有启动本机模型。
  **影响**：不能称兼容后端均可用。
  **进一步探讨**：只用公开小样本核对具体模型与实际结果。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 为何使用本机策略后仍要核对请求出口？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

自动路由先缓冲本机流，看到由模型产生的内容后开始转交。此之前普通错误可以继续原宿主路径，实际可能走云；之后错误直接传递，避免拼接两个结果。部分附件相关异常有明确保守例外，不自动改出口。这是部分故障下的可用性取舍，不构成全程离线承诺。配置应按任务分别决定是否允许原路由，观察实际请求目标而非界面选中项。

#### 证据与依据

**依据 1 · 源码核查**：[src/route.ts:138-174](https://github.com/PerryLink/dsh-local-ai/blob/bd6dd9c3f3f2001ee8d9223681bd62142d691e8c/src/route.ts#L138-L174)

首次内容前后、例外与候选出口。

<details>
<summary>查看原文（37行）</summary>

```text
export async function* routeLocal(
  streamLocal: (options: GenerateOptions) => AsyncIterable<StreamChunk>,
  options: GenerateOptions,
  decision: RouteDecision,
  next: () => AsyncIterable<StreamChunk>,
): AsyncGenerator<StreamChunk> {
  const localOptions: GenerateOptions = { ...options, provider: decision.provider ?? DEFAULT_PROVIDER, model: decision.model }
  const upstream = streamLocal(localOptions)
  let producedContent = false
  const pending: StreamChunk[] = []
  try {
    for await (const chunk of upstream) {
      if (producedContent) {
        yield chunk
        continue
      }
      if (chunk.type === 'finish') {
        if (chunk.reason.kind === 'error' || chunk.reason.kind === 'aborted') {
          // The image-offload circuit targets THIS route: rethrow so the
          // caller can offload and retry locally instead of leaking the
          // request to the cloud.
          if (isImageOffloadRequired(chunk.reason.failure)) {
            throw LlmError.fromFailure(chunk.reason.failure)
          }
          // Local failed before producing content — fall back to the cloud.
          yield* next()
          return
        }
        yield chunk
        return
      }
      pending.push(chunk)
      if (isTokenDelta(chunk)) {
        producedContent = true
        for (const buffered of pending) yield buffered
        pending.length = 0
      }
```

</details>

**依据 2 · 源码核查**：[src/route.ts:176-188](https://github.com/PerryLink/dsh-local-ai/blob/bd6dd9c3f3f2001ee8d9223681bd62142d691e8c/src/route.ts#L176-L188)

抛错保守分支。

<details>
<summary>查看原文（13行）</summary>

```text
    // Stream ended without a finish chunk — flush whatever was buffered.
    for (const buffered of pending) yield buffered
  } catch (error) {
    if (producedContent) {
      for (const buffered of pending) yield buffered
      throw error
    }
    // Same carve-out on the throwing path: never answer an offload request
    // with a silent cloud call.
    if (isImageOffloadRequired(error as { code?: string } | undefined)) throw error
    yield* next()
    return
  }
```

</details>

**依据 3 · 源码核查**：[src/index.ts:156-162](https://github.com/PerryLink/dsh-local-ai/blob/bd6dd9c3f3f2001ee8d9223681bd62142d691e8c/src/index.ts#L156-L162)

宿主默认透传和回退入口。

```text
  // Routing waterfall: passthrough by default; a matched rule re-routes to the
  // local model and falls back to `next()` (the cloud) when local fails first.
  ctx.on('llm/stream', (options: GenerateOptions, next: () => AsyncIterable<StreamChunk>): AsyncIterable<StreamChunk> => {
    const decision = decideRoute(options, resolved)
    if (decision === undefined) return next()
    return routeLocal((reRouted: GenerateOptions) => ctx.llm.stream(reRouted), options, decision, next)
  })
```

#### 缺口

- 未在真实宿主检查外发日志及故障表现。
  **影响**：不可用它证明敏感输入仅留本机。
  **进一步探讨**：用无敏感数据、允许的出口对照首字节前失败和部分返回后的行为。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何确认本机路由相对原设置的收益，何时退出？

**研究主题**：采用判断、新假设与验证、效果与总成本、依赖、兼容与流程

#### 完整回答

先看模型状态与已配置名称，比较同一公开任务的正确度、实际路由与端到端耗时。首用要准备本机服务、模型和足够资源，持续成本来自上下文及推理耗时，故障回退可能发生另一次调用，均未核计。某些管理动作会真正更改本机模型，不混入基础试用。假设是把已选择路由、实际出网和回退原因放同一摘要会减少把本机作为隐私保证的误会。若具体出口不可核或任务质量差，恢复批准的原路由。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:194-218](https://github.com/PerryLink/dsh-local-ai/blob/bd6dd9c3f3f2001ee8d9223681bd62142d691e8c/src/index.ts#L194-L218)

模型资料查看。

<details>
<summary>查看原文（25行）</summary>

```text
  ctx.tools.register(defineTool({
    name: 'ollama_show',
    description: 'Show details for one local Ollama model: parameter size, quantization, and context length.',
    parameters: {
      name: { type: 'string', required: true, description: 'The Ollama model name to inspect.' },
    },
    output: {
      schema: { type: 'json' },
      render: (_args, value) => [{ type: 'text', text: renderShow(value) }],
    },
    async execute(args, exec): Promise<JsonValue> {
      const name = (args as { name: string }).name
      const show = await showModel(resolved.baseURL, name, fetchImpl, exec.signal)
      const value: ShowValue = {
        name,
        ...show.details?.parameter_size === undefined ? {} : { parameterSize: show.details.parameter_size },
        ...show.details?.quantization_level === undefined ? {} : { quantization: show.details.quantization_level },
        ...show.details?.family === undefined ? {} : { family: show.details.family },
        ...show.details?.format === undefined ? {} : { format: show.details.format },
        ...((): { contextLength?: number } => {
          const contextLength = contextLengthOf(show)
          return contextLength === undefined ? {} : { contextLength }
        })(),
      }
      return value as unknown as JsonValue
```

</details>

**依据 2 · 源码核查**：[src/index.ts:241-271](https://github.com/PerryLink/dsh-local-ai/blob/bd6dd9c3f3f2001ee8d9223681bd62142d691e8c/src/index.ts#L241-L271)

管理写入与检查状态。

<details>
<summary>查看原文（31行）</summary>

```text
  ctx.tools.register(defineTool({
    name: 'ollama_remove',
    description: 'Remove (delete) a model from the local Ollama server.',
    parameters: {
      name: { type: 'string', required: true, description: 'The Ollama model name to remove.' },
    },
    output: {
      schema: { type: 'json' },
      render: (_args, value) => [{ type: 'text', text: renderOperation(value) }],
    },
    async execute(args, exec): Promise<JsonValue> {
      const name = (args as { name: string }).name
      await removeModel(resolved.baseURL, name, fetchImpl, exec.signal)
      // A removed model must not keep answering from the capability cache.
      adapter.invalidateVision(name)
      return { name, removed: true } as unknown as JsonValue
    },
  }))

  ctx.tools.register(defineTool({
    name: 'ollama_health',
    description: 'Check the local Ollama server: whether the process is alive and whether the API responds.',
    parameters: {},
    output: {
      schema: { type: 'json' },
      render: (_args, value) => [{ type: 'text', text: renderHealth(value) }],
    },
    async execute(_args, exec): Promise<JsonValue> {
      const health = await checkHealth(resolved.baseURL, fetchImpl, ctx.subprocess, resolved.requestTimeoutMs, resolved.graceMs)
      void exec
      return health as unknown as JsonValue
```

</details>

**依据 3 · 源码核查**：[src/route.ts:154-172](https://github.com/PerryLink/dsh-local-ai/blob/bd6dd9c3f3f2001ee8d9223681bd62142d691e8c/src/route.ts#L154-L172)

回退条件为可验证分界。

<details>
<summary>查看原文（19行）</summary>

```text
      if (chunk.type === 'finish') {
        if (chunk.reason.kind === 'error' || chunk.reason.kind === 'aborted') {
          // The image-offload circuit targets THIS route: rethrow so the
          // caller can offload and retry locally instead of leaking the
          // request to the cloud.
          if (isImageOffloadRequired(chunk.reason.failure)) {
            throw LlmError.fromFailure(chunk.reason.failure)
          }
          // Local failed before producing content — fall back to the cloud.
          yield* next()
          return
        }
        yield chunk
        return
      }
      pending.push(chunk)
      if (isTokenDelta(chunk)) {
        producedContent = true
        for (const buffered of pending) yield buffered
```

</details>

#### 缺口

- 未测硬件、电耗和已部署模型质量。
  **影响**：仍需逐任务采集合格结果。
  **进一步探讨**：对照同一输出判据，记录准确度、耗时与实际出口。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
