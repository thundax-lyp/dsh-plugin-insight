# dsh-plugin-chatgpt

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[7552df7](https://github.com/ckanner/dsh-plugin-chatgpt/tree/7552df76c165a82ea2148e2ebde696064b86a8ed)

<!-- BEGIN META -->
[![GitHub ★ 31](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=31&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ckanner/dsh-plugin-chatgpt) [![npm 30d 10,322](https://img.shields.io/static/v1?label=npm+30d&message=10%2C322&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-chatgpt) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-chatgpt)
<!-- END META -->

> **功能**：为 DSH 注册 ChatGPT 模型适配器和 Web 设置，通过宿主消息实现请求与历史回放。

> **亮点**：对有状态的上下文做作用域校验并保留可回退的可见历史，提供有界的图像引用转换。[Q02](#research-q02) [Q03](#research-q03)

> **主要限制**：账号授权、宿主附件能力和真实 upstream 模型行为均是运行前置。[Q03](#research-q03) [Q04](#research-q04)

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
  - [Q01 · 宿主与 provider 的职责怎么分？](#detail-section-11)
  - [Q02 · 历史回放在什么情况下被复用？](#detail-section-12)
  - [Q03 · 哪些图像内容会进入实际请求？](#detail-section-13)
  - [Q04 · 本机状态与退出要核对什么？](#detail-section-14)
  - [Q05 · 如何比较插件接入和正常独立入口？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有授权且主要在 DSH 使用工具的人可从当前宿主选择模型。[Q01](#research-q01)

从原有客户端人工复制文本和工具结果到当前流程。[Q05](#research-q05)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 模型适配器 | 在宿主选择已有授权模型 | 以账号与模型为准 |
| 历史回放 | 复用匹配作用域的 native 历史 | 指纹失配回可见历史 |
| 附件 | 读取已验证图像引用 | 需要模态与宿主服务 |

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 匹配 DSH | 必需 | 提供宿主会话和模型接口 | 无法装配 |
| 已授权账号和模型 | 必需 | 选择可用范围 | 模型调用可能失败 |
| 宿主附件服务与图像模型 | 图像需要 | 读取并核对持久引用 | 只验证文本 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 初接 | 用户核对所选授权模型 | 文本能回复 |
| 检查 | 用户修改历史并对照可见轨迹 | 结果无错序、可解释回退 |
| 退出 | 用户检查本机和账号侧状态 | 授权和本机范围可核对 |

| 阶段 | 现金与资源成本 | 人工与时间投入 | 条件与未知 |
| --- | --- | --- | --- |
| 首次 | 取决于已有访问权限 | 核对 Host 与模型 | 版本兼容未跑 |
| 持续 | 按账号实际规则 | 核对命中或失败 | 成本未实测 |
| 退出 | 照原渠道恢复 | 回读授权与消息 | 状态清除边界待验 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 宿主模型入口 | 适配器和目录明确 | 所选模型实际可调用 |
| 回放 | 可见块和作用域检查 | 实际命中率 |
| 附件 | 模态和引用校验 | 运行服务可用性 |

> **思考**：账号授权、宿主附件能力和真实 upstream 模型行为均是运行前置。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：对有状态的上下文做作用域校验并保留可回退的可见历史，提供有界的图像引用转换。[Q02](#research-q02) [Q03](#research-q03)

分别验证历史作用域、附件模态和断开结果。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-5"></a>

### 1.4 主要限制

账号授权、宿主附件能力和真实 upstream 模型行为均是运行前置。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

限实际拥有的授权范围在本地验证正常文本及失败恢复。[Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

核查固定宿主入口、回放、附件与本机设置。未执行账号和 DSH 调用。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、docs/cache-replay.md、docs/multimodal-content.md、package.json、src/auth/store.ts、src/client/index.tsx、src/convert/images.ts、src/convert/replay.ts、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包的 DSH 模型入口、历史还原、附件转换和本机设置。
- 下一步：固定源静态核查，未运行、未读取用户凭据或请求外部模型。

**分析版本**

- **仓库**：[ckanner/dsh-plugin-chatgpt](https://github.com/ckanner/dsh-plugin-chatgpt)
- **版本号**：0.1.24（[固定提交 7552df7](https://github.com/ckanner/dsh-plugin-chatgpt/tree/7552df76c165a82ea2148e2ebde696064b86a8ed)）
- **版本日期**：2026-11-23（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

假设保守回放能在迁移同一工作流时减少重新整理历史的时间，错序、回退频繁或结果不可复查时否决。[Q05](#research-q05)

固定源静态核查，未运行、未读取用户凭据或请求外部模型。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 5 | 1077 | — | — | 12616 |
| .mjs | source | 8 | 996 | 731 | 215 | — |
| .ts | source | 29 | 4870 | 2957 | 1615 | — |
| .tsx | source | 1 | 401 | 270 | 103 | — |
| .ts | test | 22 | 4900 | 4091 | 272 | — |
| .ts | example | 1 | 136 | 132 | 1 | — |

</details>

**活跃度**

[![Issue 未关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/ckanner/dsh-plugin-chatgpt/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=4&color=737b86&logo=github)](https://github.com/ckanner/dsh-plugin-chatgpt/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/ckanner/dsh-plugin-chatgpt/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核实已有授权用户在 DSH 调用 ChatGPT 模型时，宿主消息在复用与失败情况下能否保持原顺序和作用域。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 宿主与 provider 的职责怎么分？

**研究主题**：场景与需求、贡献与相对优势、依赖、兼容与流程

#### 完整回答

已有相应访问授权的用户可在 DSH 选择模型，保留原宿主会话与工具流程。Cordis 装配 adapter 和模型目录，Web 绑定设置卡。Agent 循环、持久消息、工具和压缩由 DSH 持有，适配器负责账号授权、模型发现、序列化和回放状态。比外部窗口切换后复制文字多一条可跟踪的宿主调用。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:16-28](https://github.com/ckanner/dsh-plugin-chatgpt/blob/7552df76c165a82ea2148e2ebde696064b86a8ed/cordis.patch.yml#L16-L28)

实际挂载和允许用户选择模型

<details>
<summary>查看原文（13行）</summary>

```text
- insert:
    - id: chatgpt
      name: 'dsh-plugin-chatgpt'
      config:
        provider: chatgpt
        displayName: ChatGPT
        stateDir: !!js (process.env.DSH_HOME ?? process.env.HOME + '/.dsh') + '/chatgpt-subscription'
        proxyUrl: !!js process.env.DSH_CHATGPT_PROXY_URL ?? ''

# No default model is set here. A model id is account-specific — the entitlement
# differs per plan and account — so a hard-coded default would silently be wrong
# for most installs. Pick one from the account's own list after signing in, using
# the Models page or `GET /v1/models`.
```

</details>

**依据 2 · 源码核查**：[src/index.ts:221-238](https://github.com/ckanner/dsh-plugin-chatgpt/blob/7552df76c165a82ea2148e2ebde696064b86a8ed/src/index.ts#L221-L238)

注册适配器和目录

<details>
<summary>查看原文（18行）</summary>

```text
    resolveAttachments: () => ctx.get('attachments'),
    ...baseUrl.length === 0 ? {} : { baseUrl },
  })

  const adapter = new HarnessAdapter(inner, route)
  const handle: AdapterRegistrationHandle = ctx.llm.registerAdapter([route], adapter)
  ctx.effect(() => () => { handle() })

  // The row the Models page renders. A route with no directory entry exists for
  // the agent loop but is invisible to every configuration surface, which is why
  // this is registered even though the roster comes from the account.
  const directory: DirectoryRegistrationHandle = ctx.llm.registerConfigurableProviders([{
    provider: route,
    displayName,
    settingsNs: SETTINGS_NS,
    settingsPath: [],
  }])
  ctx.effect(() => () => { directory() })
```

</details>

**依据 3 · 源码核查**：[src/client/index.tsx:144-154](https://github.com/ckanner/dsh-plugin-chatgpt/blob/7552df76c165a82ea2148e2ebde696064b86a8ed/src/client/index.tsx#L144-L154)

设置卡插槽

<details>
<summary>查看原文（11行）</summary>

```text
    () => undefined,
    (error: unknown) => (error instanceof Error ? error.message : String(error)),
  )

  ctx.slots.inject('settings.models.provider-card', () => ctx.slots.register(
    { name: 'settings.models.provider-card', key: SETTINGS_NS },
    () => <ChatGptCard ctx={ctx} mounting={mounting} />,
  ))
}

/**
```

</details>

**依据 4 · 作者声明**：[docs/cache-replay.md:1-5](https://github.com/ckanner/dsh-plugin-chatgpt/blob/7552df76c165a82ea2148e2ebde696064b86a8ed/docs/cache-replay.md#L1-L5)

作者描述职责

```text
# SIWC history and cache repair

This provider stays inside DSH: the host owns the agent loop, durable messages,
tools, compaction, and usage projections. The plugin owns OAuth, account model
discovery, Responses serialization, and its opaque replay envelope.
```

#### 缺口

- 未验证固定版本的账号授权与目标模型。
  **影响**：目录存在无法确认所选模型可调用。
  **进一步探讨**：获授权用户用无敏感文本检查一轮宿主调用。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 历史回放在什么情况下被复用？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

适配器需要本机回放 envelope 和可见块对应。源码比较 provider、model、scope 和每块指纹，还检查推理原生项完整性。条件失配时退出原生回放，可见历史作为退路。会话缓存键带范围与会话标识，避免把内容更改或其他来源历史当作同一原生项。接受测试要检查修改、删除和账号切换后的输出，缓存命中与词元变化留给实际数据。

#### 证据与依据

**依据 1 · 源码核查**：[src/convert/replay.ts:99-142](https://github.com/ckanner/dsh-plugin-chatgpt/blob/7552df76c165a82ea2148e2ebde696064b86a8ed/src/convert/replay.ts#L99-L142)

指纹完整性和回放拒绝分支

<details>
<summary>查看原文（44行）</summary>

```text
function fingerprint(block: { type: string, [key: string]: unknown }): string {
  const content = block.type === 'tool-call'
    ? [block.type, block['id'], block['name'], block['arguments']]
    : [block.type, block['text']]
  return createHash('sha256').update(JSON.stringify(content)).digest('hex')
}

/** With store:false, partial reasoning cannot accompany native items linked to its ID. */
function hasCompleteReasoning(output: readonly OutputItem[]): boolean {
  return output.every(item => item.type !== 'reasoning'
    || typeof item['id'] === 'string' && item['id'].length > 0
      && typeof item['encrypted_content'] === 'string' && item['encrypted_content'].length > 0)
}

export function createReplay(context: ReplayContext, output: OutputItem[], blocks: ReplayBlock[]): ReplayEnvelope | undefined {
  if (output.length !== blocks.length || !hasCompleteReasoning(output)) return undefined
  // Terminal snapshots may add encryption, but cannot silently change finalized
  // text or executable arguments in the host's transcript.
  if (output.some((item, index) => !outputMatchesBlock(item, blocks[index]!))) return undefined
  return {
    response: { kind: 'chatgpt-responses', version: 1, ...context, blockCount: blocks.length, output: structuredClone(output) },
    blocks: blocks.map(block => ({ fingerprint: fingerprint(block) })),
  }
}

export function replayOutput(
  value: unknown,
  blocks: readonly { type: string, [key: string]: unknown }[],
  context: ReplayContext | undefined,
): OutputItem[] | undefined {
  if (context === undefined) return undefined
  const envelope = record(value)
  const response = record(envelope?.['response'])
  const metadata = envelope?.['blocks']
  if (response?.['kind'] !== 'chatgpt-responses' || response['version'] !== 1
    || response['provider'] !== context.provider || response['model'] !== context.model
    || response['scope'] !== context.scope || response['blockCount'] !== blocks.length
    || !Array.isArray(metadata) || metadata.length !== blocks.length) return undefined
  if (blocks.some((block, index) => record(metadata[index])?.['fingerprint'] !== fingerprint(block))) return undefined
  const output = outputItems(response['output'])
  if (output === undefined || output.length !== blocks.length || !hasCompleteReasoning(output)) return undefined
  if (output.some((item, index) => !outputMatchesBlock(item, blocks[index]!))) return undefined
  return output
}
```

</details>

**依据 2 · 源码核查**：[src/convert/replay.ts:145-160](https://github.com/ckanner/dsh-plugin-chatgpt/blob/7552df76c165a82ea2148e2ebde696064b86a8ed/src/convert/replay.ts#L145-L160)

账号范围和会话键

<details>
<summary>查看原文（16行）</summary>

```text
export function accountScope(
  endpoint: string,
  credential: Pick<ChatGptCredential, 'clientId' | 'replayNamespace'>,
): string | undefined {
  if (!isReplayNamespace(credential.replayNamespace)
    || typeof credential.clientId !== 'string' || credential.clientId.trim().length === 0) return undefined
  return createHash('sha256').update(JSON.stringify([
    'authorization-v1', endpoint.replace(/\/+$/, ''), credential.clientId, credential.replayNamespace,
  ])).digest('hex')
}

/** Sessionless calls use implicit caching without a global shared key. */
export function sessionCacheKey(scope: string, provider: string, sessionId?: string, purpose?: string): string | undefined {
  if (!sessionId) return undefined
  return createHash('sha256').update(JSON.stringify([scope, provider, sessionId, purpose ?? 'agent'])).digest('hex')
}
```

</details>

**依据 3 · 作者声明**：[docs/cache-replay.md:9-34](https://github.com/ckanner/dsh-plugin-chatgpt/blob/7552df76c165a82ea2148e2ebde696064b86a8ed/docs/cache-replay.md#L9-L34)

作者说明时序与回放设计

<details>
<summary>查看原文（26行）</summary>

```text
1. The old converter split messages and tool traffic, then appended all tools
   after all prose. Appending commentary therefore inserted content before
   previously sent tool results. One ordered message/block traversal now emits
   developer instructions, assistant text, calls, and results in place.
2. Stream parsing discarded output-item boundaries, IDs, phases, and encrypted
   reasoning. Native item IDs identify blocks; output indexes determine order
   when supplied. Missing indexes never become zero. Indexed gaps are buffered
   so an earlier item can still precede them in DSH's first-seen block order.
   Item-done events supply native replay data. Partial/reordered terminal arrays
   backfill metadata by ID; positions are used for new display items only after
   agreement with all observed positions and content. Unmatched/conflicting
   snapshots cannot overwrite a different block or throw away a completed turn.
   SIWC's `output: []` never erases previously received complete items.
   Structurally complete done-only messages lacking both index and ID retain
   their text in arrival order; no identity is invented. Malformed message items
   missing `role: "assistant"` or a supported `content` array are ignored, while
   any text already received through deltas remains visible. Tests cover both
   paths through the decoder and real DSH assembler.
3. DSH stores that data through the standard `finish.replayState` envelope.
   Each visible block has a fingerprint. Changed content, removed blocks, unknown
   envelope versions, different accounts/endpoints/providers/models, and foreign
   adapters fall back to visible history. Partial/failed responses do not claim
   reusable native state. Missing reasoning summaries are accepted, with
   `content` or streamed previews used for display. Requests supply the required
   empty summary array when absent. Unavailable ciphertext or reasoning IDs
   disable the entire native replay, including linked native call item IDs.
```

</details>

#### 缺口

- 缓存命中率和失败后的可见内容未测。
  **影响**：只能解释重放判断，无法量化成本改善。
  **进一步探讨**：用固定文本和工具回执找重复与变更后的行为。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 哪些图像内容会进入实际请求？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

适配器接收来自用户或工具的持久化引用。已 offload 项保留说明而不再读字节，未 offload 项需要模型具备图像模态及宿主 readImage。读取时会核对参考对象，作者文档还说明同请求内去重，并保留工具结果的调用 ID。适用性由实际账号模型、附件服务以及使用者的数据授权共同决定。

#### 证据与依据

**依据 1 · 源码核查**：[src/convert/images.ts:54-66](https://github.com/ckanner/dsh-plugin-chatgpt/blob/7552df76c165a82ea2148e2ebde696064b86a8ed/src/convert/images.ts#L54-L66)

offload 降级

<details>
<summary>查看原文（13行）</summary>

```text
  assertNotAborted(request.signal)
  // A persisted offload is a host decision about this exact occurrence. Never
  // resurrect its bytes during model/provider switching or session replay.
  request = { ...request, messages: request.messages.map(message => ({
    ...message,
    content: message.content.map((block): HarnessBlock => {
      if (block.type !== 'image' || block['offloaded'] !== true) return block
      const ref = imageRef(block['attachment'])
      return { type: 'text', text: `[Image ${JSON.stringify(ref.attachmentId)} was offloaded by the harness to fit request image limits; its bytes are not included in this request.]` }
    }),
  })) }
  const refs = new Map<string, ImageAttachmentRef>()
  for (const message of request.messages) {
```

</details>

**依据 2 · 源码核查**：[src/convert/images.ts:77-110](https://github.com/ckanner/dsh-plugin-chatgpt/blob/7552df76c165a82ea2148e2ebde696064b86a8ed/src/convert/images.ts#L77-L110)

图像模态、附件服务与读取核对

<details>
<summary>查看原文（34行）</summary>

```text
      const prior = refs.get(ref.attachmentId)
      if (prior !== undefined && identity(prior) !== identity(ref)) {
        throw failure('Conflicting image references share an attachment id', 'chatgpt_attachment_read_failed')
      }
      refs.set(ref.attachmentId, ref)
    }
  }
  if (refs.size === 0) return request
  const model = await abortable(options.resolveModel(), request.signal)
  assertNotAborted(request.signal)
  if (model.inputModalities?.includes('image') !== true) {
    throw failure(`ChatGPT model "${request.model}" does not support image input`)
  }
  const attachments = options.resolveAttachments?.()
  if (!record(attachments) || typeof attachments['readImage'] !== 'function') {
    throw failure('ChatGPT image input requires the durable attachment service')
  }
  const reader = attachments as unknown as ImageAttachmentReader
  const urls = new Map<string, string>()
  for (const ref of refs.values()) {
    assertNotAborted(request.signal)
    try {
      const stored = await abortable(reader.readImage(ref, request.signal), request.signal)
      assertNotAborted(request.signal)
      if (!stored || !(stored.data instanceof Uint8Array) || stored.data.byteLength !== ref.bytes
        || identity(imageRef(stored.ref)) !== identity(ref)) {
        throw failure('The attachment service returned bytes or metadata that do not match the image reference', 'chatgpt_attachment_read_failed')
      }
      urls.set(ref.attachmentId, `data:${ref.mediaType};base64,${Buffer.from(stored.data).toString('base64')}`)
    } catch (error) {
      assertNotAborted(request.signal)
      if (error instanceof Error && 'code' in error && error.code === 'chatgpt_attachment_read_failed') throw error
      throw failure('The durable image attachment could not be read or verified', 'chatgpt_attachment_read_failed')
    }
```

</details>

**依据 3 · 作者声明**：[docs/multimodal-content.md:8-28](https://github.com/ckanner/dsh-plugin-chatgpt/blob/7552df76c165a82ea2148e2ebde696064b86a8ed/docs/multimodal-content.md#L8-L28)

作者描述请求和工具输出的图像路径

<details>
<summary>查看原文（21行）</summary>

```text
## Request path

1. `requestOf` preserves the durable image reference and its `offloaded` marker.
2. `ChatGptAdapter.stream` validates roles and the model's existing account/catalog
   `inputModalities`, then resolves the optional `attachments` host service.
3. `readImage(ref, signal)` returns `{ ref, data }`. The store owns decoding and
   digest validation; this adapter additionally checks reference identity,
   media type, encoded length and dimensions against the request. It never
   interprets an attachment ID as a filesystem path or URL.
4. The image becomes a base64 data URL only in the request-local copy. Repeated
   identical references are read once per request; conflicting metadata under
   one ID fails. Durable history is not mutated and does not gain base64 bytes.
5. User images become `input_image` message content. Image-bearing tool results
   use `function_call_output.output` as an ordered `input_text`/`input_image`
   array, retaining the original `call_id`. Text-only tool results remain
   strings; JSON text is not parsed or reformatted. An error result keeps an
   explicit `Error: ` text marker as well as its images.

The official Responses [create schema](https://developers.openai.com/api/reference/resources/responses/methods/create)
allows function outputs as text or content arrays. This describes wire support,
not a live assertion about a particular SIWC account/model. Model entitlement,
```

</details>

#### 缺口

- 图像通路在具体模型下可能被拒绝。
  **影响**：界面有附件不能代替推理端实测。
  **进一步探讨**：授权环境下按文本、无敏感小图与回退路径分别试。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 本机状态与退出要核对什么？

**研究主题**：效果与总成本、工程质量与复用、缺陷与关键质疑

#### 完整回答

包用单独状态目录保存本安装的授权相关状态，写入设计为临时文件再 rename 并设定按所有者读写的模式。宿主显示模型设置和断开界面。账号权限及上游计量由账号侧确认，必须核对真正终止授权及既有 durable 消息保留范围。费用与消息缓存的有效性还需和账号侧记录对照。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:12-23](https://github.com/ckanner/dsh-plugin-chatgpt/blob/7552df76c165a82ea2148e2ebde696064b86a8ed/cordis.patch.yml#L12-L23)

安装级状态目录

<details>
<summary>查看原文（12行）</summary>

```text
# `stateDir` is where this installation's grant and host id live. It is a
# directory rather than a file so the two stay together; the plugin creates it
# owner-only on first sign-in.

- insert:
    - id: chatgpt
      name: 'dsh-plugin-chatgpt'
      config:
        provider: chatgpt
        displayName: ChatGPT
        stateDir: !!js (process.env.DSH_HOME ?? process.env.HOME + '/.dsh') + '/chatgpt-subscription'
        proxyUrl: !!js process.env.DSH_CHATGPT_PROXY_URL ?? ''
```

</details>

**依据 2 · 源码核查**：[src/auth/store.ts:121-138](https://github.com/ckanner/dsh-plugin-chatgpt/blob/7552df76c165a82ea2148e2ebde696064b86a8ed/src/auth/store.ts#L121-L138)

原子写入及本地主机文件权限

<details>
<summary>查看原文（18行）</summary>

```text
 * Write one document atomically and owner-only.
 *
 * The rename is what makes it atomic: a reader either sees the previous file or
 * the complete new one, never a half-written grant.
 *
 * @param file - the target path.
 * @param document - the complete document to store.
 */
export function writeDocument(file: string, document: ChatGptStoreDocument): void {
  mkdirSync(dirname(file), { recursive: true, mode: 0o700 })
  const temporary = `${file}.${randomUUID()}.tmp`
  writeFileSync(temporary, `${JSON.stringify(document, null, 2)}\n`, { encoding: 'utf8', mode: 0o600 })
  try {
    renameSync(temporary, file)
  } catch (error) {
    rmSync(temporary, { force: true })
    throw error
  }
```

</details>

**依据 3 · 源码核查**：[src/client/index.tsx:294-313](https://github.com/ckanner/dsh-plugin-chatgpt/blob/7552df76c165a82ea2148e2ebde696064b86a8ed/src/client/index.tsx#L294-L313)

断开反馈和账号侧提示

<details>
<summary>查看原文（20行）</summary>

```text
          <div style={{ display: 'flex', gap: '0.5rem', marginTop: '0.25rem' }}>
            <Button
              variant="outline"
              size="sm"
              disabled={busy}
              onClick={() => {
                void act(async (remote) => {
                  const result = await remote.signOut(activeSubject)
                  if (!result.ok) return result
                  const outcome = result.value
                  // Signing out here is not the same as ending the grant at the
                  // server, and only one of those happened if this is set.
                  setRevocationNote(outcome.revocationConfirmed
                    ? undefined
                    : 'Signed out on this machine, but the server did not confirm the revocation'
                      + `${outcome.revocationError === undefined ? '' : ` (${outcome.revocationError})`}.`
                      + ' Disconnect the app in ChatGPT settings to be sure.')
                  return { ok: true as const, value: outcome.status }
                })
              }}
```

</details>

#### 缺口

- 退出后上游是否已确认撤销，多个宿主是否有残留。
  **影响**：共享安装不宜靠单个界面状态判定退出。
  **进一步探讨**：按账号侧设置回读授权并核对本机项目状态。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 如何比较插件接入和正常独立入口？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

对同一个合规的文本任务，先走已有客户端，再从 DSH 调用同意提供的模型，比较消息顺序、可追踪工具结果与失败恢复。只在首轮通过后增加一次正常附件和历史修改测试。假设内嵌模型能降低拷贝和恢复成本；若引用错序、账号作用域不稳或历史经常重建，就停止扩大试点。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:221-238](https://github.com/ckanner/dsh-plugin-chatgpt/blob/7552df76c165a82ea2148e2ebde696064b86a8ed/src/index.ts#L221-L238)

可定位宿主接入

<details>
<summary>查看原文（18行）</summary>

```text
    resolveAttachments: () => ctx.get('attachments'),
    ...baseUrl.length === 0 ? {} : { baseUrl },
  })

  const adapter = new HarnessAdapter(inner, route)
  const handle: AdapterRegistrationHandle = ctx.llm.registerAdapter([route], adapter)
  ctx.effect(() => () => { handle() })

  // The row the Models page renders. A route with no directory entry exists for
  // the agent loop but is invisible to every configuration surface, which is why
  // this is registered even though the roster comes from the account.
  const directory: DirectoryRegistrationHandle = ctx.llm.registerConfigurableProviders([{
    provider: route,
    displayName,
    settingsNs: SETTINGS_NS,
    settingsPath: [],
  }])
  ctx.effect(() => () => { directory() })
```

</details>

**依据 2 · 源码核查**：[src/convert/replay.ts:124-142](https://github.com/ckanner/dsh-plugin-chatgpt/blob/7552df76c165a82ea2148e2ebde696064b86a8ed/src/convert/replay.ts#L124-L142)

可用作回放边界对照

<details>
<summary>查看原文（19行）</summary>

```text
export function replayOutput(
  value: unknown,
  blocks: readonly { type: string, [key: string]: unknown }[],
  context: ReplayContext | undefined,
): OutputItem[] | undefined {
  if (context === undefined) return undefined
  const envelope = record(value)
  const response = record(envelope?.['response'])
  const metadata = envelope?.['blocks']
  if (response?.['kind'] !== 'chatgpt-responses' || response['version'] !== 1
    || response['provider'] !== context.provider || response['model'] !== context.model
    || response['scope'] !== context.scope || response['blockCount'] !== blocks.length
    || !Array.isArray(metadata) || metadata.length !== blocks.length) return undefined
  if (blocks.some((block, index) => record(metadata[index])?.['fingerprint'] !== fingerprint(block))) return undefined
  const output = outputItems(response['output'])
  if (output === undefined || output.length !== blocks.length || !hasCompleteReasoning(output)) return undefined
  if (output.some((item, index) => !outputMatchesBlock(item, blocks[index]!))) return undefined
  return output
}
```

</details>

**依据 3 · 源码核查**：[src/convert/images.ts:77-110](https://github.com/ckanner/dsh-plugin-chatgpt/blob/7552df76c165a82ea2148e2ebde696064b86a8ed/src/convert/images.ts#L77-L110)

图像失败分支

<details>
<summary>查看原文（34行）</summary>

```text
      const prior = refs.get(ref.attachmentId)
      if (prior !== undefined && identity(prior) !== identity(ref)) {
        throw failure('Conflicting image references share an attachment id', 'chatgpt_attachment_read_failed')
      }
      refs.set(ref.attachmentId, ref)
    }
  }
  if (refs.size === 0) return request
  const model = await abortable(options.resolveModel(), request.signal)
  assertNotAborted(request.signal)
  if (model.inputModalities?.includes('image') !== true) {
    throw failure(`ChatGPT model "${request.model}" does not support image input`)
  }
  const attachments = options.resolveAttachments?.()
  if (!record(attachments) || typeof attachments['readImage'] !== 'function') {
    throw failure('ChatGPT image input requires the durable attachment service')
  }
  const reader = attachments as unknown as ImageAttachmentReader
  const urls = new Map<string, string>()
  for (const ref of refs.values()) {
    assertNotAborted(request.signal)
    try {
      const stored = await abortable(reader.readImage(ref, request.signal), request.signal)
      assertNotAborted(request.signal)
      if (!stored || !(stored.data instanceof Uint8Array) || stored.data.byteLength !== ref.bytes
        || identity(imageRef(stored.ref)) !== identity(ref)) {
        throw failure('The attachment service returned bytes or metadata that do not match the image reference', 'chatgpt_attachment_read_failed')
      }
      urls.set(ref.attachmentId, `data:${ref.mediaType};base64,${Buffer.from(stored.data).toString('base64')}`)
    } catch (error) {
      assertNotAborted(request.signal)
      if (error instanceof Error && 'code' in error && error.code === 'chatgpt_attachment_read_failed') throw error
      throw failure('The durable image attachment could not be read or verified', 'chatgpt_attachment_read_failed')
    }
```

</details>

#### 缺口

- 未见同版运行与费用记录。
  **影响**：采用只能按明确账号条件做小试。
  **进一步探讨**：记录授权文本会话变化，不用真实敏感附件。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
