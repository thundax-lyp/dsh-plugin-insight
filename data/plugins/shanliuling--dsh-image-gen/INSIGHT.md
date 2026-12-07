# dsh-image-gen

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[9477ad9](https://github.com/shanliuling/dsh-image-gen/tree/9477ad91c17036e33c696ee736f97fabdc05d056)

<!-- BEGIN META -->
[![GitHub ★ 2,033](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2%2C033&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/shanliuling/dsh-image-gen) [![npm 30d 92,424](https://img.shields.io/static/v1?label=npm+30d&message=92%2C424&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-image-gen) [![最新发布 2026-12-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-image-gen)
<!-- END META -->

> **功能**：在 DSH 会话中调用图像生成和编辑渠道，生成附件、管理输出并可将文件保存到工作区。

> **亮点**：[Q01](#research-q01) 将逐项图片和结果送到原会话，[Q02](#research-q02) 提供供应商级传输选择。

> **主要限制**：[Q02](#research-q02) 的本机超时无法证明供应商取消。[Q03](#research-q03) 的尺寸参数需按文件核对。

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
  - [Q01 · 同一会话的多条提示怎样交付成可查证的独立图片？](#detail-section-11)
  - [Q02 · 按供应商设置传输后，失败与异步任务应怎样归因？](#detail-section-12)
  - [Q03 · 比例、SVG 与分层产物各应该验证什么？](#detail-section-13)
  - [Q04 · 怎样判断多渠道是否比原服务页面更值得？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适合已经有允许渠道、需要在 DSH 会话内补充配图并核对交付的创作者。

直接在供应商网页下载有熟悉的原始回执；会话内工具减少交接操作，但要复核具体渠道。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 单项与批量生图 | 保存每项配图与结果 | 实际渠道与尺寸需核对 |
| 供应商级传输 | 区分各渠道网络条件 | 严格下载有独立限制 |
| 附件与保存 | 回查会话与本地文件 | 保存错误不代表未生成 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 兼容 DSH 宿主和工具服务 | 必需 | 注册并呈现结果 | 退回原服务 |
| 已授权的生成渠道 | 按模型 | 取得附件与输出 | 保持未使用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 选渠道 | 用户核对授权与传输 | 能确认数据流向 |
| 核结果 | 检查附件与原文件 | 不确定时先查任务和账单 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次 | 已批准账号或本机模型 | 复核渠道与凭据 | 用时未知 |
| 持续与恢复 | 生成费用及保存空间 | 核对失败、附件与账单 | 单件成本未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 会话交付 | 附件与保存独立可查 | 实际成功率 |
| 传输设置 | 各供应商可独立选择 | 网络兼容与实际收费 |

> **思考**：[Q02](#research-q02) 的本机超时无法证明供应商取消。[Q03](#research-q03) 的尺寸参数需按文件核对。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将逐项图片和结果送到原会话，[Q02](#research-q02) 提供供应商级传输选择。

[Q02](#research-q02) 传输作用域局限于单供应商，[Q03](#research-q03) 区分实际输出与输入参数。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的本机超时无法证明供应商取消。[Q03](#research-q03) 的尺寸参数需按文件核对。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 用少量非敏感提示验证，不从目录显示推定模型已获授权。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查固定源码，运行质量、实际结算、代理兼容和恢复结果未执行。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、package.json、src/channel-model-discovery.ts、src/client/index.tsx、src/index.ts、src/provider-transport.ts、src/seedream-layers.ts、tsdown.config.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：检查固定根包生图、供应商传输、结果保存和部分模型目录。未运行生成。
- 下一步：用经批准渠道比较公开素材，独立核对像素、附件及账单。

**分析版本**

- **仓库**：[shanliuling/dsh-image-gen](https://github.com/shanliuling/dsh-image-gen)
- **版本号**：0.12.6（[固定提交 9477ad9](https://github.com/shanliuling/dsh-image-gen/tree/9477ad91c17036e33c696ee736f97fabdc05d056)）
- **版本日期**：2026-12-04（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提出按提示、远端任务和本机文件分别留回执，验证能否减少重复提交。

用经批准渠道比较公开素材，独立核对像素、附件及账单。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 8 | 1244 | — | — | 17583 |
| .mjs | source | 4 | 285 | 243 | 26 | — |
| .mjs | example | 2 | 351 | 328 | 27 | — |
| .ts | source | 100 | 20165 | 15944 | 3024 | — |
| .tsx | source | 21 | 11864 | 10244 | 980 | — |
| .ts | test | 93 | 18039 | 15938 | 793 | — |
| .ts | example | 1 | 18 | 13 | 4 | — |

</details>

**活跃度**

[![Issue 未关闭 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=7&color=737b86&logo=github)](https://github.com/shanliuling/dsh-image-gen/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 37](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=37&color=737b86&logo=github)](https://github.com/shanliuling/dsh-image-gen/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 44](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=44&color=737b86&logo=github)](https://github.com/shanliuling/dsh-image-gen/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 内容创作者如何验证每组配图的渠道、尺寸、保存状态及失败恢复？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 同一会话的多条提示怎样交付成可查证的独立图片？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

在 DSH 写文章或准备讲义的用户可把多条已授权提示交给生图工具，并在同会话获得附件或保存位置。宿主按输入顺序逐条生成，某项失败可记录而不抹掉其余成功项；取消时应对照哪些条目还未开始。合格结果是每张图能对回提示、实际格式和必要的文件位置。相较逐项打开供应商网页，聚合交付减少切换，但需核对本轮实际供应商及其可用模型。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:688-716](https://github.com/shanliuling/dsh-image-gen/blob/9477ad91c17036e33c696ee736f97fabdc05d056/src/index.ts#L688-L716)

宿主注册单项与批量工具，批量语义明确。

<details>
<summary>查看原文（29行）</summary>

```text
  ctx.tools.register(defineTool({
    name: 'generate_image',
    description: 'Generate a new image with the configured provider. Use when the user asks to create or draw a new image; use edit_image instead when they want to change an existing image. Give a complete visual prompt including subject, composition, style, lighting, and any exact text that should appear. The optional provider/model arguments switch provider or model for this call only when the user asks for a specific one. A successful image is attached directly to the conversation and may also be saved under the session workspace. Do not call read, glob, or other tools to locate or verify the image.',
    parameters: {
      prompt: { type: 'string', required: true, description: 'Complete description of the image to generate.' },
      provider: { type: 'string', enum: ['google', 'openai', 'openai-compat', 'seedream', 'dashscope', 'xai', 'zhipu', 'comfyui', 'chatgpt-sub', 'grok-sub', 'google-sub'], description: 'OMIT unless the user explicitly requests a specific image provider. Omission uses the saved default; never guess a channel or fill this with an empty string. chatgpt-sub, grok-sub, and google-sub use logged-in subscription accounts instead of API keys.' },
      model: { type: 'string', description: 'OMIT unless the user explicitly requests a specific model; omission uses the configured model. Optional override for this call only. Not used by ComfyUI (use workflow instead) nor by the subscription providers (model fixed by the subscription).' },
      channel: { type: 'string', description: 'Optional configured OpenAI-compatible channel id for this call only. Only meaningful with provider=openai-compat; omit to use the active channel.' },
      aspect_ratio: { type: 'string', enum: ['1:1', '3:2', '2:3', '4:3', '3:4', '4:5', '5:4', '16:9', '9:16', '21:9'], description: aspectRatioDescription },
      image_size: { type: 'string', enum: ['1K', '2K', '4K'], description: 'Optional output resolution for Google Gemini, xAI Grok, Grok subscription (1K/2K), or Google subscription (1K/4K). NEVER send this for chatgpt-sub; omit unused fields entirely.' },
      size: { type: 'string', description: 'Optional dimensions or size tier for OpenAI, Seedream, or DashScope; WIDTHxHEIGHT maps to aspect_ratio for xAI Grok and sets the frame of ComfyUI workflows with {{width}}/{{height}} placeholders. Do not combine with aspect_ratio; omit instead of using an empty string.' },
      quality: { type: 'string', description: 'Optional generation quality for OpenAI or compatible APIs, independent of pixel size (e.g. auto, low, medium, high). Omit to use the configured default.' },
      background: { type: 'string', enum: ['auto', 'opaque', 'transparent'], description: 'Optional output background for provider=openai or openai-compat. Use "transparent" only when the user explicitly asks for a transparent PNG / transparent background; omit otherwise. When transparency is requested, pass it instead of generating on a solid background and removing the background yourself.' },
      workflow: { type: 'string', description: 'Optional name of the ComfyUI workflow to run; omit to use the active workflow from settings. Only meaningful when the ComfyUI provider is selected.' },
      ...gifToolParameters,
    },
    output: imageOutput('Generated'),
    async execute(args, exec): Promise<GeneratedValue> {
      return generateSingle(args, exec)
    },
    presentResult: (_args, result) => imagePresentation(result),
  }))

  ctx.tools.register(defineTool({
    name: 'generate_images',
    description: 'Generate several images in one call, one per prompt, in order. Use for batches, variations, or illustration sets; prefer generate_image for a single image. Every successful image is attached to the conversation and may be saved under the session workspace. Items generate sequentially; a failed item is reported in the failures list and does not abort the rest. The optional provider/model/size arguments apply to every item.',
    parameters: {
      prompts: { type: 'array', items: { type: 'string' }, required: true, description: 'Ordered complete prompts; one image is generated per entry (1-10).' },
      provider: { type: 'string', enum: ['google', 'openai', 'openai-compat', 'seedream', 'dashscope', 'xai', 'zhipu', 'comfyui', 'chatgpt-sub', 'grok-sub', 'google-sub'], description: 'OMIT unless the user explicitly requests a specific image provider. Uses the saved default for all items; never guess a channel or fill unused fields with empty strings.' },
```

</details>

**依据 2 · 源码核查**：[src/index.ts:765-799](https://github.com/shanliuling/dsh-image-gen/blob/9477ad91c17036e33c696ee736f97fabdc05d056/src/index.ts#L765-L799)

逐条处理、保留错误和成功结果。

<details>
<summary>查看原文（35行）</summary>

```text
    async execute(args, exec): Promise<BatchGeneratedValue> {
      if (args.prompts.length === 0) throw new Error('generate_images requires at least one prompt')
      if (args.prompts.length > 10) throw new Error(`generate_images accepts at most 10 prompts per call (got ${String(args.prompts.length)}); split larger batches into several calls`)
      const images: BatchGeneratedValue['images'] = []
      const failures: BatchGeneratedValue['failures'] = []
      for (const [index, prompt] of args.prompts.entries()) {
        if (exec.signal.aborted) {
          failures.push({ index, prompt, error: 'aborted before this image started' })
          continue
        }
        try {
          const value = await generateSingle({
            prompt,
            ...(args.provider !== undefined ? { provider: args.provider } : {}),
            ...(args.model !== undefined ? { model: args.model } : {}),
            ...(args.channel !== undefined ? { channel: args.channel } : {}),
            ...(args.aspect_ratio !== undefined ? { aspect_ratio: args.aspect_ratio } : {}),
            ...(args.image_size !== undefined ? { image_size: args.image_size } : {}),
            ...(args.size !== undefined ? { size: args.size } : {}),
            ...(args.quality !== undefined ? { quality: args.quality } : {}),
            ...(args.background !== undefined ? { background: args.background } : {}),
            ...(args.workflow !== undefined ? { workflow: args.workflow } : {}),
            ...(args.output_format !== undefined ? { output_format: args.output_format } : {}),
            ...(args.frame_count !== undefined ? { frame_count: args.frame_count } : {}),
            ...(args.frame_duration_ms !== undefined ? { frame_duration_ms: args.frame_duration_ms } : {}),
          }, exec)
          images.push({ ...value, prompt })
        } catch (error) {
          failures.push({ index, prompt, error: error instanceof Error ? error.message : String(error) })
        }
      }
      return { images, failures }
    },
    presentResult: (_args, result) => imagePresentation(result),
  }))
```

</details>

**依据 3 · 源码核查**：[src/index.ts:1153-1191](https://github.com/shanliuling/dsh-image-gen/blob/9477ad91c17036e33c696ee736f97fabdc05d056/src/index.ts#L1153-L1191)

持久化回执独立表达保存失败。

<details>
<summary>查看原文（39行）</summary>

```text
async function saveGenerated(
  ctx: Context,
  generated: { data: Uint8Array; mediaType: ImageAttachmentRef['mediaType'] | 'image/svg+xml'; seed?: number },
  provider: ImageProvider,
  model: string,
  output: string,
  config: Config,
  exec: { agent?: { session: { header: { cwd?: string } } }; signal: AbortSignal },
  knownRoots?: Set<string>,
): Promise<GeneratedValue> {
  if (generated.mediaType === 'image/svg+xml') {
    if (generated.data.byteLength > ctx.attachments.imageLimits.maxImageBytes) throw new Error('SVG response exceeds the image byte limit')
    return saveGeneratedSvg({ ...generated, mediaType: 'image/svg+xml' }, provider, model, output, config, exec)
  }
  const raster = { ...generated, mediaType: generated.mediaType as ImageAttachmentRef['mediaType'] }
  if (!ctx.attachments.imageLimits.mediaTypes.includes(raster.mediaType)) throw new Error(`This DSH deployment does not accept ${raster.mediaType} generated images`)
  const attachment = await ctx.attachments.saveImage({ data: raster.data, mediaType: raster.mediaType, name: 'generated-image' })
  const animation = animationOf(raster)
  // Kept before the workspace step so a result without a file (or a disabled
  // workspace) still carries the animation the card plays.
  const original = await keepGifOriginal(vaultConfigOf(config), raster, attachment, message => { ctx.logger.warn(message) })
  const value: GeneratedValue = {
    attachment, provider, model, output,
    ...(typeof generated.seed === 'number' ? { seed: generated.seed } : {}),
    ...(animation === undefined ? {} : { animation }),
    ...(original === undefined ? {} : { original }),
  }
  if (config.saveToWorkspace === false) return value
  const workspaceRoot = exec.agent?.session.header.cwd
  if (workspaceRoot === undefined) return value
  knownRoots?.add(workspaceRoot)
  try {
    value.savedTo = await saveImageToWorkspace({ workspaceRoot, folder: config.workspaceFolder, attachmentId: attachment.attachmentId, mediaType: raster.mediaType, data: raster.data, signal: exec.signal })
  } catch (error) {
    exec.signal.throwIfAborted()
    ctx.logger.warn(`dsh-image-gen: failed to save image to workspace: ${error instanceof Error ? error.message : String(error)}`)
    value.saveError = error instanceof Error ? error.message : String(error)
  }
  return value
```

</details>

#### 缺口

- 没有实际批量生成和 DSH 附件回读结果。
  **影响**：不能确认交付耗时和相同条件下成功率。
  **进一步探讨**：使用批准渠道的两份非敏感样例逐张回查。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 按供应商设置传输后，失败与异步任务应怎样归因？

**研究主题**：功能与机制、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

新版为供应商选择继承、直连或独立代理，通过请求专用传输实施，不改写全局默认。模型发现和部分生成链路共用相应规则，已配置不意味连接可达。严格下载校验要求按自身约束验证目的地，与供应商代理不兼容时直接报错，不应为绕过错误降低保护。兼容渠道接受异步任务后仍有状态查询和取回结果；本机不再等待、用户取消或连接错误不能证明供应商未执行或未收费。只缺保存路径时应优先找已生成附件。

#### 证据与依据

**依据 1 · 源码核查**：[src/provider-transport.ts:57-74](https://github.com/shanliuling/dsh-image-gen/blob/9477ad91c17036e33c696ee736f97fabdc05d056/src/provider-transport.ts#L57-L74)

各供应商传输方式互相独立，严格下载明确拒绝不兼容组合。

<details>
<summary>查看原文（18行）</summary>

```text
export function providerTransport(settings: ProviderProxySettings | undefined, provider: ImageProvider): ProviderTransport | undefined {
  const rule = settings?.[provider]
  if (rule === undefined || rule.mode === 'inherit') return undefined
  if (rule.mode !== 'direct' && rule.mode !== 'proxy') throw new Error('Invalid image provider proxy mode')
  const url = rule.mode === 'proxy' ? parseProxyEndpoint(rule.url ?? '') : undefined
  return {
    proxied: url !== undefined,
    fetch: (resource, init) => {
      // Node's fetch accepts the Undici extension but DOM RequestInit omits it.
      const options: RequestInit & { dispatcher: Dispatcher } = { ...init, dispatcher: url === undefined ? direct : proxyAgent(url) }
      return globalThis.fetch(resource, options)
    },
  }
}

/** Strict downloads pin a validated destination using node:https, which cannot use these dispatchers. */
export function assertStrictDownloadTransport(transport: ProviderTransport | undefined): void {
  if (transport?.proxied) throw new Error('Strict image downloads cannot use a provider proxy. Select Direct (or Inherit) for this provider, or use an inline image response if supported.')
```

</details>

**依据 2 · 源码核查**：[src/index.ts:535-554](https://github.com/shanliuling/dsh-image-gen/blob/9477ad91c17036e33c696ee736f97fabdc05d056/src/index.ts#L535-L554)

生成入口读取当前供应商及专用传输。

<details>
<summary>查看原文（20行）</summary>

```text
  const generateSingle = async (rawArgs: SingleGenerationArgs, exec: { agent?: { session: { header: { cwd?: string } } }; signal: AbortSignal }): Promise<GeneratedValue> => {
    const cleaned = cleanImageToolArgs(rawArgs)
    const requestConfig = configForToolCall(current(), providerOverrideOf(cleaned.provider), cleaned.channel)
    const active = resolveProvider(withProviderOverrides(requestConfig, providerOverrideOf(cleaned.provider), cleaned.model))
    const transport = providerTransport(requestConfig.providerProxies, active.provider)
    const args = dropForeignOutputFields(cleaned, active.provider)
    assertGifProvider(args, active.provider)
    if (args.background !== undefined) {
      if (args.background !== 'auto' && args.background !== 'opaque' && args.background !== 'transparent') throw new Error('background must be "auto", "opaque" or "transparent"')
      if (active.provider !== 'openai' && active.provider !== 'openai-compat') throw new Error('background is only supported with provider=openai or openai-compat')
    }
    if (active.provider === 'comfyui') {
      const workflow = selectComfyUIWorkflow(active, args.workflow)
      const slots = comfyUIWorkflowSlots(workflow.json)
      assertImageCount(slots.images, 0)
      const frame = comfyUIFrame(workflow.name, slots, args)
      const generated = await generateComfyUIImage({
        baseURL: active.baseURL,
        transport, workflowJson: workflow.json,
        prompt: mergeComfyUIPrompt(workflow.presetPrompt, args.prompt),
```

</details>

**依据 3 · 源码核查**：[src/index.ts:655-674](https://github.com/shanliuling/dsh-image-gen/blob/9477ad91c17036e33c696ee736f97fabdc05d056/src/index.ts#L655-L674)

特定异步格式进入长等待的任务路径。

<details>
<summary>查看原文（20行）</summary>

```text
    const asyncTask = active.provider === 'openai-compat' && active.editFormat === 'modelscopeAsync'
    const generated = await runCloud(signal => generateOpenAICompatibleImage({
      transport,
      strictImageDownloads: requestConfig.strictImageDownloads === true,
      provider: active.provider,
      apiKey: credential,
      baseURL: active.baseURL,
      model: active.model,
      prompt: args.prompt,
      maxBytes: ctx.attachments.imageLimits.maxImageBytes,
      signal,
      ...(size === undefined ? {} : { size }),
      ...(quality === undefined ? {} : { quality }),
      ...(extraBody === undefined ? {} : { extraBody }),
      ...(arkOptions === undefined ? {} : { arkOptions }),
      // The ModelScope async format also switches generation to the task flow (#140).
      ...(asyncTask ? { asyncImages: true } : {}),
      // A polled task can run for minutes, so it gets the long default timeout like a GIF.
    }), gifRequested || asyncTask)
    // Report what the provider actually delivered: a relay that ignores
```

</details>

**依据 4 · 源码核查**：[src/client/index.tsx:1970-1993](https://github.com/shanliuling/dsh-image-gen/blob/9477ad91c17036e33c696ee736f97fabdc05d056/src/client/index.tsx#L1970-L1993)

设置按供应商保存与显示实际模式。

<details>
<summary>查看原文（24行）</summary>

```text
                const draft = proxyDraft(provider)
                const saved = snapshot.value?.providerProxies?.[provider]
                const dirty = draft.mode !== (saved?.mode ?? 'inherit') || (draft.mode === 'proxy' && draft.url.trim() !== (saved?.url ?? ''))
                const message = providerProxyMessages[provider]
                const label = providerLabels[provider]
                const change = (patch: Partial<typeof draft>) => {
                  setProviderProxyDrafts(current => ({ ...current, [provider]: { ...draft, ...patch } }))
                  setProviderProxyMessages(current => ({ ...current, [provider]: { text: '', error: false } }))
                }
                return <form className="dsh-ig-proxy-row" key={provider} data-provider-proxy={provider} noValidate onSubmit={event => { event.preventDefault(); if (!disabled && dirty) void saveProviderProxy(provider) }}>
                  <div className="dsh-ig-proxy-label">
                    <span className="dsh-ig-label">{label}</span>
                    {proxyFilter === 'all' ? <span className={`dsh-ig-badge ${readiness === 'configured' ? 'dsh-ig-badge-ok' : 'dsh-ig-badge-neutral'}`}>{readiness === 'unknown' ? t('badgeUnknown') : proxyFilterLabels[readiness]}</span> : null}
                  </div>
                  <div className="dsh-ig-proxy-controls">
                    <select className="dsh-ig-input dsh-ig-proxy-mode" aria-label={`${label} — ${t('providerProxyMode')}`} value={draft.mode} onChange={event => change({ mode: event.target.value as ProviderProxyMode })} disabled={disabled}>
                      <option value="inherit">{t('proxyInherit')}</option>
                      <option value="direct">{t('proxyDirect')}</option>
                      <option value="proxy">{t('proxyMode')}</option>
                    </select>
                    {draft.mode === 'proxy' ? <input className="dsh-ig-input dsh-ig-proxy-url" type="url" aria-label={`${label} — ${t('proxyURL')}`} placeholder="http://127.0.0.1:7890" value={draft.url} onChange={event => change({ url: event.target.value })} disabled={disabled} required /> : null}
                    <button className="dsh-ig-btn-secondary" type="submit" disabled={disabled || !dirty}>{providerProxyBusy === provider ? t('saving') : t('save')}</button>
                  </div>
                  {message?.text ? <p className={`dsh-ig-status dsh-ig-proxy-status${message.error ? ' dsh-ig-status-error' : ''}`} role="status">{message.text}</p> : null}
```

</details>

#### 缺口

- 没有同环境代理连接、严格下载与远端取消结果。
  **影响**：不能据 UI 状态推断供应商已取消。
  **进一步探讨**：仅经批准用低风险样例比较供应商正式结果和客户端回执。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 比例、SVG 与分层产物各应该验证什么？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

固定版新增 DashScope 的比例处理，显式像素尺寸优先，比例不在能力集合则返回错误，其他路由仍要按各自支持范围。填写尺寸目标不等于最终文件达到目标像素。SVG 不按位图尺寸请求，仍按独立格式和大小分支保存。分层提取将成功部分和缺失项写入清单，真实可用要求逐层检查内容和缺席项；母图出现也不意味着完整交付。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:107-120](https://github.com/shanliuling/dsh-image-gen/blob/9477ad91c17036e33c696ee736f97fabdc05d056/src/index.ts#L107-L120)

DashScope 映射比例及显式尺寸优先原则。

<details>
<summary>查看原文（14行）</summary>

```text
const dashScopeRatios = CLOUD_CAPABILITIES.dashscope.ratioOptions.map(option => option.value)
const aspectRatioDescription = `Optional output aspect ratio for Google Gemini, xAI Grok, subscription channels, and ComfyUI workflows with {{width}}/{{height}} placeholders (about one megapixel). For DashScope, ratios (${dashScopeRatios.join(', ')}) map to 1K-tier pixel dimensions; use size instead for explicit dimensions.`

function dashScopeChatSize(args: { size?: string; aspect_ratio?: string }, fallbackSize: string): string {
  if (args.size !== undefined) return args.size
  const ratio = args.aspect_ratio
  if (ratio === undefined) return fallbackSize
  if (!dashScopeRatios.includes(ratio)) {
    throw new Error(`DashScope does not support aspect_ratio "${ratio}". Supported ratios: ${dashScopeRatios.join(', ')}. Use size for explicit pixel dimensions.`)
  }
  return CLOUD_CAPABILITIES.dashscope.sizeFor?.(ratio, '1K') ?? fallbackSize
}

/** Capped prompt hits for the find_inspiration tool; `total` counts all matches. */
```

</details>

**依据 2 · 源码核查**：[src/index.ts:630-645](https://github.com/shanliuling/dsh-image-gen/blob/9477ad91c17036e33c696ee736f97fabdc05d056/src/index.ts#L630-L645)

SVG 和帧参数有独立处理条件。

<details>
<summary>查看原文（16行）</summary>

```text
      if (gifRequested) validateGifFrameSize(size)
      else validateOfficialSize(active.model, size)
    }
    // A vector document has no pixel dimensions, so an explicit size is not
    // forwarded; say so instead of letting the relay ignore it silently.
    const sizeNotice = svgRequested && (args.size !== undefined || args.aspect_ratio !== undefined || args.image_size !== undefined)
      ? `Note for the user: size/aspect_ratio/image_size do not apply to an SVG result, so the requested ${args.size ?? args.aspect_ratio ?? args.image_size ?? ''} was not sent.`
      : undefined
    const frameNotice = svgFramesDropped
      ? 'Note for the user: frame_count/frame_duration_ms only apply to a GIF, so they were not sent with this SVG request.'
      : undefined
    const quality = active.provider === 'openai-compat' ? compatRequestQuality(requestConfig, args.quality) : active.provider === 'openai' ? args.quality : undefined
    if (active.provider === 'openai' && quality !== undefined && !officialQualityOptions(active.model).some(option => option.value === quality)) throw new Error('该 OpenAI 模型不支持所选生成质量')
    // A GIF channel's frame controls and a configured pixel size do not apply
    // to a vector document, so an SVG request leaves them out.
    const channelExtras = svgRequested && channelExtraBody !== undefined
```

</details>

**依据 3 · 源码核查**：[src/seedream-layers.ts:148-175](https://github.com/shanliuling/dsh-image-gen/blob/9477ad91c17036e33c696ee736f97fabdc05d056/src/seedream-layers.ts#L148-L175)

图层保存、缺失和取消不同阶段。

<details>
<summary>查看原文（28行）</summary>

```text
      signal.throwIfAborted()
      try {
        if (remaining <= 0) throw new Error('Seedream layer files exceeded 512 MiB')
        const data = await downloadLayer(url, input, Math.min(input.maxBytes, remaining))
        if (detectImageMediaType(data) !== 'image/png') throw new Error(`Seedream layer ${z_index} is not PNG`)
        remaining -= data.length
        const file = z_index === 0 ? 'base.png' : `layer-${z_index}.png`
        // A failed write may leave a truncated file that would pass for a whole layer.
        await writeFile(join(staging, file), data, { signal, flag: 'wx' })
          .catch(async (error: unknown) => { await rm(join(staging, file), { force: true }); throw error })
        files.push({ file, z_index, name, description, bounding_box, size })
      } catch (error) {
        // A cancel stops the whole run; any other failure costs only this layer.
        if (signal.aborted) throw error
        missing.push({ z_index, ...(name === undefined ? {} : { name }), url, error: error instanceof Error ? error.message : String(error) })
      }
    }
    if (!files.length) throw new Error(`Seedream layers could not be downloaded: ${missing[0]?.error ?? 'unknown'}`)
    missing.sort((a, b) => (a.z_index ?? Infinity) - (b.z_index ?? Infinity))
    await writeFile(join(staging, 'manifest.json'), JSON.stringify({ model, layers: files, ...(missing.length ? { missing } : {}) }, null, 2), { signal })
    signal.throwIfAborted()
    await rename(staging, directory)
    if (signal.aborted) {
      await rm(directory, { recursive: true, force: true })
      signal.throwIfAborted()
    }
  } finally {
    await rm(staging, { recursive: true, force: true })
```

</details>

#### 缺口

- 没有实测各供应商的实际像素、SVG 渲染及图层准确性。
  **影响**：只能读出请求语义与回执格式。
  **进一步探讨**：逐件核对 MIME、像素或图层清单。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样判断多渠道是否比原服务页面更值得？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

已获许可的 DSH 创作者可以选择独立 profile 与一个批准供应商，对相同输入比较原页面与会话工具。初始核对路径、凭据和数据外发，持续包含每个请求、保存和人工验收，失败补做需先核对生成或任务是否发生。工作台可展示配置和缓存目录再刷新，目录出现不等于授权及供应商受理。待验证设计是把提示词、远端任务、附件与本机落地分段回查。若重试次数不降或整体工作量上升，保留原服务或本机工作流。

#### 证据与依据

**依据 1 · 源码核查**：[src/channel-model-discovery.ts:368-391](https://github.com/shanliuling/dsh-image-gen/blob/9477ad91c17036e33c696ee736f97fabdc05d056/src/channel-model-discovery.ts#L368-L391)

缓存模型视图与后台刷新不同。

<details>
<summary>查看原文（24行）</summary>

```text
export function widenProfileModels(
  profile: StudioProviderProfile,
  config: Config,
  now: number = Date.now(),
): { profile: StudioProviderProfile; refresh: boolean } {
  const key = profileCacheKey(profile, config)
  if (key === undefined) return { profile, refresh: false }
  const known = agedModels(key)
  if (known === undefined) return { profile, refresh: true }
  const current = studioModelOptionsForMode(profile, 'generate').map(option => option.value)
  const widened = mergedModels(current, known)
  if (widened.length === 0) return { profile, refresh: !isFresh(key, now) }
  return { profile: withModelOptions(profile, widened), refresh: !isFresh(key, now) }
}

/** Start the probe a reply asked for; a rendering caller cannot act on a rejection. */
export function refreshProfileModels(ctx: Context, config: Config, profile: StudioProviderProfile): void {
  if (profile.provider === 'openai-compat') {
    const channel = resolveOpenAICompatChannel(config, profile.channel)
    void primeChannelModels(ctx, config, channel).catch(() => undefined)
    return
  }
  const provider = profile.provider as CloudImageProvider
  if (isDiscoverableOfficial(provider)) {
```

</details>

**依据 2 · 源码核查**：[src/index.ts:1182-1190](https://github.com/shanliuling/dsh-image-gen/blob/9477ad91c17036e33c696ee736f97fabdc05d056/src/index.ts#L1182-L1190)

保存失败与成功附件区分。

```text
  if (workspaceRoot === undefined) return value
  knownRoots?.add(workspaceRoot)
  try {
    value.savedTo = await saveImageToWorkspace({ workspaceRoot, folder: config.workspaceFolder, attachmentId: attachment.attachmentId, mediaType: raster.mediaType, data: raster.data, signal: exec.signal })
  } catch (error) {
    exec.signal.throwIfAborted()
    ctx.logger.warn(`dsh-image-gen: failed to save image to workspace: ${error instanceof Error ? error.message : String(error)}`)
    value.saveError = error instanceof Error ? error.message : String(error)
  }
```

#### 缺口

- 没有同条件的费用、出图质量和节时实测。
  **影响**：目前只支持受控的有限试用。
  **进一步探讨**：比较两条非敏感任务的实际请求数、输出尺寸、账单和恢复。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
