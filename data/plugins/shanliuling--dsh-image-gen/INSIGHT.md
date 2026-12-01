# DSH Image Gen

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[b06e6df](https://github.com/shanliuling/dsh-image-gen/tree/b06e6df9dd9fe197e541d0251b4541799686893e)

<!-- BEGIN META -->
[![GitHub ★ 1,928](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C928&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/shanliuling/dsh-image-gen) [![npm 30d 97,968](https://img.shields.io/static/v1?label=npm+30d&message=97%2C968&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-image-gen) [![最新发布 2026-11-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-image-gen)
<!-- END META -->

> **功能**：在 DeepSeek Harness 中生成、编辑和保存图像，支持多渠道、批量配图和 Web 工作台。

> **亮点**：[Q01](#research-q01) 把批量图像与失败带回宿主，[Q03](#research-q03) 让产物可按格式区分。

> **主要限制**：[Q02](#research-q02) 未返回并不能证明供应商已取消，已返附件也不证明文件已保存。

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
  - [Q01 · 一组不同提示词如何交付成独立配图？](#detail-section-11)
  - [Q02 · 异步生成、保存部分失败与取消后，如何控制重发？](#detail-section-12)
  - [Q03 · SVG、位图和尺寸要求怎样检查最终交付？](#detail-section-13)
  - [Q04 · 工作台发现的模型能否直接用，何时只做小范围试用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在 DSH 写内容时需要一次生成多张可独立验收的文章配图。

供应商网页生成和手动保存已可完成配图，插件增加会话关联和批量进度。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 生成工具 | 生成单张或多张 | 逐项核对 |
| Web 工作台 | 选择渠道和查看编辑 | 目录显示不代表可调用 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 宿主和附件服务 | 必需 | 调用与留存 | 无法保存对应形式 |
| 批准模型和网络 | 按渠道 | 产生图像 | 报告失败 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户核查渠道与内容 | 资产已脱敏 |
| 核对 | 检查返回与保存 | 以真实尺寸和类型为准 |
| 退出 | 未确认时查询状态 | 避免整批重发 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 算力未测 | 核 profile 和费用 | 未运行 |
| 持续 | 每张资源未知 | 逐张核对 | 质量未知 |
| 恢复 | 可能重复请求 | 查任务与附件 | 未确认外部取消 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 多图 | 保留部分成功 | 真实出图质量 |
| 输出 | 位图、SVG 与 GIF 状态 | 各模型支持 |

> **思考**：[Q02](#research-q02) 未返回并不能证明供应商已取消，已返附件也不证明文件已保存。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把批量图像与失败带回宿主，[Q03](#research-q03) 让产物可按格式区分。

生成、附件挂载、项目目录保存及后续版本各有失败状态；分别核对才能决定补做。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 未返回并不能证明供应商已取消，已返附件也不证明文件已保存。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先做两张脱敏配图，检查真实像素和文件。无法核费用则退出。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

核对了源码的宿主工具、部分成功、格式和异步请求，未验证实际宿主及结算。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/client/gif-edit.tsx、src/index.ts、src/openai-compatible.ts、src/studio.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：抽读宿主、批量、SVG 和 GIF、模型目录及异步兼容。未审计全部渠道、网络授权或编辑环境。
- 下一步：之后用已知尺寸和脱敏提示做一个对照。未运行目标。

**分析版本**

- **仓库**：[shanliuling/dsh-image-gen](https://github.com/shanliuling/dsh-image-gen)
- **版本号**：0.12.4（[固定提交 b06e6df](https://github.com/shanliuling/dsh-image-gen/tree/b06e6df9dd9fe197e541d0251b4541799686893e)）
- **版本日期**：2026-11-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q02](#research-q02) 提出把单项收据、异步任务和保存状态关联，等待是否减少重复付费的验证。

之后用已知尺寸和脱敏提示做一个对照。未运行目标。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 8 | 1236 | — | — | 17066 |
| .mjs | source | 4 | 285 | 243 | 26 | — |
| .mjs | example | 1 | 204 | 189 | 18 | — |
| .ts | source | 98 | 19951 | 15773 | 2995 | — |
| .tsx | source | 21 | 11702 | 10101 | 968 | — |
| .ts | test | 91 | 17724 | 15651 | 760 | — |
| .ts | example | 1 | 18 | 13 | 4 | — |

</details>

**活跃度**

[![Issue 未关闭 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=6&color=737b86&logo=github)](https://github.com/shanliuling/dsh-image-gen/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 43](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=43&color=737b86&logo=github)](https://github.com/shanliuling/dsh-image-gen/issues?q=is%3Aissue+created%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z) [![近30天关闭 46](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=46&color=737b86&logo=github)](https://github.com/shanliuling/dsh-image-gen/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：分清配图生成的渠道、格式、取消和保存结果。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 一组不同提示词如何交付成独立配图？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

在 DSH 会话写文章的创作者可直接为准备好的多条提示词生成一组配图。补丁安装根插件，宿主工具顺序处理并为每个提示调用共享生成入口，调用超限拒绝，某张失败写入 failures 后继续；检测到中止时，尚未启动的项标成失败。相对供应商网页逐张下载，插件把图片及结果状态留在当前对话并可尝试保存工作区。合格结果应逐图核对请求、内容、实际尺寸及落地位置。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-5](https://github.com/shanliuling/dsh-image-gen/blob/b06e6df9dd9fe197e541d0251b4541799686893e/cordis.patch.yml#L1-L5)

真实宿主加载。

```text
- insert:
    - id: image-gen
      name: dsh-image-gen
      config:
        provider: google
```

**依据 2 · 源码核查**：[src/index.ts:748-781](https://github.com/shanliuling/dsh-image-gen/blob/b06e6df9dd9fe197e541d0251b4541799686893e/src/index.ts#L748-L781)

按项调用和状态。

<details>
<summary>查看原文（34行）</summary>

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
```

</details>

#### 缺口

- 没有运行特定模型及提示。
  **影响**：无法凭汇总输出判定画面质量。
  **进一步探讨**：以两张脱敏提示检查图像和工作区是否都匹配。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 异步生成、保存部分失败与取消后，如何控制重发？

**研究主题**：功能与机制、缺陷与关键质疑、效果与总成本、工程质量与复用

#### 完整回答

兼容渠道的一类异步路径先提交产生任务标识，再开始等待完成。这比一次请求直接带图多了等待状态，调用失败或超时不能推断服务端取消。传统图像生成结果先合成附件和元信息，再在允许时保存到工作区；保存失败可保留图及 saveError；中止路径与普通保存失败不同。批量工具也保留已成功项。因此补做应先读回具体未完成项与账务，避免整批重发。待验证设计是让每个提示的本地收据对应上游任务与保存状态，检验能否减少补做时重复请求。

#### 证据与依据

**依据 1 · 源码核查**：[src/openai-compatible.ts:384-405](https://github.com/shanliuling/dsh-image-gen/blob/b06e6df9dd9fe197e541d0251b4541799686893e/src/openai-compatible.ts#L384-L405)

异步提交、任务标识及进入等待。

<details>
<summary>查看原文（22行）</summary>

```text
async function runModelScopeAsyncTask(input: ModelScopeAsyncInput): Promise<GeneratedCompatibleImage> {
  // Submit the async task. ModelScope answers `{"task_id": ...}`; a non-2xx
  // or a body without `task_id` (e.g. an endpoint that never heard of async
  // mode) must fail before any polling starts.
  const submitEndpoint = imageEndpoint(input.baseURL, 'generations')
  const submitResponse = await guardedFetch('modelscope image task submission', input.signal, () => fetch(submitEndpoint, {
    method: 'POST', redirect: 'error', signal: input.signal,
    headers: {
      authorization: `Bearer ${input.apiKey}`,
      'content-type': 'application/json',
      [MODELSCOPE_ASYNC_HEADER]: 'true',
    },
    body: JSON.stringify(input.body),
  }), input.apiKey)
  const submitText = await readBoundedText(submitResponse, ERROR_LIMIT)
  if (!submitResponse.ok) throw new Error(`modelscope image task submission failed (${String(submitResponse.status)}): ${redactSecrets(submitText, input.apiKey).slice(0, ERROR_LIMIT)}`)
  let submitted: ModelScopeTaskResponse
  try { submitted = JSON.parse(submitText) as ModelScopeTaskResponse } catch { throw new Error('modelscope image task submission returned invalid JSON') }
  const taskId = typeof submitted.task_id === 'string' ? submitted.task_id : ''
  if (taskId.length === 0) throw new Error(`modelscope image task submission returned no task_id: ${redactSecrets(submitText, input.apiKey).slice(0, ERROR_LIMIT)}`)
  return await pollModelScopeTask({ ...input, taskId })
}
```

</details>

**依据 2 · 源码核查**：[src/index.ts:1134-1172](https://github.com/shanliuling/dsh-image-gen/blob/b06e6df9dd9fe197e541d0251b4541799686893e/src/index.ts#L1134-L1172)

SVG分支与附件/工作区保存。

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

**依据 3 · 源码核查**：[src/index.ts:748-779](https://github.com/shanliuling/dsh-image-gen/blob/b06e6df9dd9fe197e541d0251b4541799686893e/src/index.ts#L748-L779)

批量保留独立结果。

<details>
<summary>查看原文（32行）</summary>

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
```

</details>

#### 缺口

- 未验证真实供应商取消和账单时序。
  **影响**：应分清生成、保存失败、已取消和费用。
  **进一步探讨**：一批使用已知无敏感输入并按实际凭证核可得结果。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · SVG、位图和尺寸要求怎样检查最终交付？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

插件对 SVG 类型走独立大小检查和持久化分支，返回文本和字节数，文件路径以内容摘要确定。普通图像附件有不同保存分支。批量对每个请求转发比例和尺寸参数，但实际兼容渠道输出尚需读文件尺寸；填写目标尺寸不构成最后像素或比例承诺。GIF 改图提交工作台后，还要把返回内容收成版本；收到静态图片也会保存为版本并提示，而非把它视为成功动画。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:759-772](https://github.com/shanliuling/dsh-image-gen/blob/b06e6df9dd9fe197e541d0251b4541799686893e/src/index.ts#L759-L772)

批量转交尺寸及动画参数。

<details>
<summary>查看原文（14行）</summary>

```text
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
```

</details>

**依据 2 · 源码核查**：[src/index.ts:1144-1148](https://github.com/shanliuling/dsh-image-gen/blob/b06e6df9dd9fe197e541d0251b4541799686893e/src/index.ts#L1144-L1148)

按媒体类型分流。

```text
  if (generated.mediaType === 'image/svg+xml') {
    if (generated.data.byteLength > ctx.attachments.imageLimits.maxImageBytes) throw new Error('SVG response exceeds the image byte limit')
    return saveGeneratedSvg({ ...generated, mediaType: 'image/svg+xml' }, provider, model, output, config, exec)
  }
  const raster = { ...generated, mediaType: generated.mediaType as ImageAttachmentRef['mediaType'] }
```

**依据 3 · 源码核查**：[src/index.ts:1180-1204](https://github.com/shanliuling/dsh-image-gen/blob/b06e6df9dd9fe197e541d0251b4541799686893e/src/index.ts#L1180-L1204)

SVG 字节、文本和文件。

<details>
<summary>查看原文（25行）</summary>

```text
async function saveGeneratedSvg(
  generated: { data: Uint8Array; mediaType: 'image/svg+xml'; seed?: number },
  provider: ImageProvider,
  model: string,
  output: string,
  config: Config,
  exec: { agent?: { session: { header: { cwd?: string } } }; signal: AbortSignal },
): Promise<GeneratedValue> {
  const value: GeneratedValue = {
    provider, model, output,
    svg: new TextDecoder().decode(generated.data),
    svgBytes: generated.data.byteLength,
    ...(typeof generated.seed === 'number' ? { seed: generated.seed } : {}),
  }
  if (config.saveToWorkspace === false) return value
  const workspaceRoot = exec.agent?.session.header.cwd
  if (workspaceRoot === undefined) return value
  try {
    // The file name is content-addressed exactly like a raster attachment, so
    // the same drawing always lands on the same .svg path.
    value.savedTo = await saveImageToWorkspace({
      workspaceRoot, folder: config.workspaceFolder,
      attachmentId: `sha256:${createHash('sha256').update(generated.data).digest('hex')}`,
      mediaType: 'image/svg+xml', data: generated.data, signal: exec.signal,
    })
```

</details>

**依据 4 · 源码核查**：[src/client/gif-edit.tsx:278-310](https://github.com/shanliuling/dsh-image-gen/blob/b06e6df9dd9fe197e541d0251b4541799686893e/src/client/gif-edit.tsx#L278-L310)

帧批注请求、响应和成品存档。

<details>
<summary>查看原文（33行）</summary>

```text
        const limit = await readCanvasImageLimit(controller.signal).catch(() => 4_000_000)
        controller.signal.throwIfAborted()
        const encoded = await encodeSheetWithinLimit(sheet.canvas, sheet.plan, limit).catch(() => { throw new Error(t('gifSheetTooLarge')) })
        const data = (await blobToDataUrl(encoded.blob)).replace(/^[^,]*,/, '')
        const model = await fetchGifEditModel(image, controller.signal)
        const request = gifEditRequest({ image, model, comments, sheet: { mediaType: encoded.mediaType, data, plan: encoded.plan }, frame: sheet.frame, speed: player.getSnapshot().speed })
        run.redraw()
        const response = await fetch(STUDIO_ROUTE, {
          method: 'POST',
          credentials: 'same-origin',
          signal: controller.signal,
          headers: { 'content-type': 'application/json' },
          body: JSON.stringify(request),
        })
        const payload = await response.json().catch(() => null) as StudioGenerateResponse | { error?: string } | null
        if (!response.ok || payload === null || !('attachment' in payload)) {
          const reported = payload !== null && 'error' in payload && payload.error ? payload.error : undefined
          throw reported === undefined ? new Error(t('gifEditFailed')) : new StudioReplyError(reported)
        }
        run.finish()
        // The reply is paid for: from here a cancel no longer drops it, and the full bar shows before the new version is filed.
        await new Promise(resolve => { setTimeout(resolve, GIF_EDIT_FINISH_MS) })
        const revision = revisionFromReply(payload, request, image.prompt)
        const savedOk = await addRevision(revision)
        if (controller.signal.aborted) return
        // The channel answered with a still: kept as a version so the result is not lost.
        const still = revision.original?.mediaType !== 'image/gif' && revision.attachment.mediaType !== 'image/gif'
        if (!isPreviewOpen()) {
          onSent(still ? t('gifEditStill') : savedOk ? t('gifEditDone') : t('gifEditSaveFailed'))
          return
        }
        const message = still ? t('gifEditStill') : savedOk ? t('gifEditDoneHere', { seconds: String(status.getSnapshot().seconds) }) : t('gifEditSaveFailed')
        run.succeed({ message, still })
```

</details>

#### 缺口

- 未核真实通道误报媒体类型和近似尺寸频率。
  **影响**：用实际输出检查格式和动画，不能只看参数。
  **进一步探讨**：逐项核对文件头、尺寸及 GIF 版本。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 工作台发现的模型能否直接用，何时只做小范围试用？

**研究主题**：采用判断、新假设与验证、效果与总成本、依赖、兼容与流程

#### 完整回答

工作台先返回现有渠道配置和缓存目录，然后在后台请求补全；签入的订阅行用单独状态。设置出现模型并不能证明调用成功或授权，尤其等待目录刷新时。首次核对宿主和批准渠道，需求中若有外发或收费则先确认许可。持续比较两张已知结果的请求数量、尺寸、时间和实际计量，失败优先回原网页或本机，保留已完成结果。模型和费用不明不可直接推广，尤其不能从无回执推断没有执行。

#### 证据与依据

**依据 1 · 源码核查**：[src/studio.ts:223-246](https://github.com/shanliuling/dsh-image-gen/blob/b06e6df9dd9fe197e541d0251b4541799686893e/src/studio.ts#L223-L246)

可用配置、缓存目录与待刷新。

<details>
<summary>查看原文（24行）</summary>

```text
    ...compatChannels.map(async channel => {
      return [`openai-compat:${channel.id}`, await resolveApiKey(ctx, 'openai-compat', channel.keyRef) !== undefined] as const
    }),
  ])
  const configured = Object.fromEntries(configuredEntries) as Record<string, boolean>
  const cloudRows = CLOUD_IMAGE_PROVIDERS.flatMap(provider => provider === 'openai-compat'
    ? compatChannels.map(channel => studioProfile(effectiveConfig, provider, configured[`openai-compat:${channel.id}`] === true, channel.id))
    : [studioProfile(effectiveConfig, provider, configured[provider] === true)])
  // Return cached models right away and tell the workbench when a probe is pending.
  let modelDiscoveryPending = false
  const cloudProfiles = cloudRows.map(row => {
    if (!row.configured) return row
    const widened = widenProfileModels(row, effectiveConfig)
    if (widened.refresh) {
      modelDiscoveryPending = true
      refreshProfileModels(ctx, effectiveConfig, widened.profile)
    }
    return widened.profile
  })
  // Subscription profiles: configured means "signed in", and the parameter
  // matrix collapses to a single channel-default pair (prompt-only channels).
  const subStatuses = await Promise.all(SUBSCRIPTION_PROVIDERS.map(async provider => {
    return [provider, subscriptions !== undefined && (await subscriptions.loginStatus(vendorOf(provider))).state === 'logged-in'] as const
  }))
```

</details>

**依据 2 · 源码核查**：[src/index.ts:753-779](https://github.com/shanliuling/dsh-image-gen/blob/b06e6df9dd9fe197e541d0251b4541799686893e/src/index.ts#L753-L779)

不同提示的结束状态。

<details>
<summary>查看原文（27行）</summary>

```text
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
```

</details>

**依据 3 · 源码核查**：[src/client/gif-edit.tsx:292-318](https://github.com/shanliuling/dsh-image-gen/blob/b06e6df9dd9fe197e541d0251b4541799686893e/src/client/gif-edit.tsx#L292-L318)

编辑返回、归档及失败。

<details>
<summary>查看原文（27行）</summary>

```text
        const payload = await response.json().catch(() => null) as StudioGenerateResponse | { error?: string } | null
        if (!response.ok || payload === null || !('attachment' in payload)) {
          const reported = payload !== null && 'error' in payload && payload.error ? payload.error : undefined
          throw reported === undefined ? new Error(t('gifEditFailed')) : new StudioReplyError(reported)
        }
        run.finish()
        // The reply is paid for: from here a cancel no longer drops it, and the full bar shows before the new version is filed.
        await new Promise(resolve => { setTimeout(resolve, GIF_EDIT_FINISH_MS) })
        const revision = revisionFromReply(payload, request, image.prompt)
        const savedOk = await addRevision(revision)
        if (controller.signal.aborted) return
        // The channel answered with a still: kept as a version so the result is not lost.
        const still = revision.original?.mediaType !== 'image/gif' && revision.attachment.mediaType !== 'image/gif'
        if (!isPreviewOpen()) {
          onSent(still ? t('gifEditStill') : savedOk ? t('gifEditDone') : t('gifEditSaveFailed'))
          return
        }
        const message = still ? t('gifEditStill') : savedOk ? t('gifEditDoneHere', { seconds: String(status.getSnapshot().seconds) }) : t('gifEditSaveFailed')
        run.succeed({ message, still })
      } catch (cause) {
        if (controller.signal.aborted) return
        const message = (cause instanceof Error ? cause.message : String(cause)).slice(0, 300)
        // Only an answer to the request says something about the channel; a
        // sheet too large to encode or a dropped connection does not.
        const fromChannel = cause instanceof StudioReplyError
        // The edit bar shows it now or when it is opened again; with no editor on screen the card says it too.
        setError({ message, fromChannel })
```

</details>

#### 缺口

- 没有外部授权、真实成本及模型可用率验证。
  **影响**：仅支持明确渠道的脱敏样例验证。
  **进一步探讨**：和一个已批准原客户端对照实际出图、尺寸、成本和失败处理。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
