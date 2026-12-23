# dsh-image-gen

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[6cfcfdf](https://github.com/shanliuling/dsh-image-gen/tree/6cfcfdfd358ac53d33577fd040b70f1423e985a5)

<!-- BEGIN META -->
[![GitHub ★ 2,193](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2%2C193&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/shanliuling/dsh-image-gen) [![npm 30d 111,304](https://img.shields.io/static/v1?label=npm+30d&message=111%2C304&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-image-gen) [![最新发布 2026-12-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-image-gen)
<!-- END META -->

> **功能**：在 DSH 中生成、编辑图片，提交视频任务并查看结果。

> **亮点**：[Q01](#research-q01) 本地合成按遮罩保留原像素，编辑者能把修改限制在实际参与混合的区域。

> **主要限制**：[Q02](#research-q02) 聊天里有图，为什么交接目录仍然可能为空？附件保存、文件写入和会话登记各有条件。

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
  - [Q01 · 局部修改怎样保留选区外内容？](#detail-section-11)
  - [Q02 · 看到图片是否等于文件已登记？](#detail-section-12)
  - [Q03 · 生成视频时该等待还是重做？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：内容编辑既要保住选区外像素，也要交付能重新打开的媒体文件。

直接替换服务商返回图，手工从服务商页面下载并登记。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

|能力|主要用途|使用条件与边界|
|---|---|---|
|画布擦除|局部修图|遮罩孔洞可能填补|
|生成图像|保存附件|另查文件|
|视频任务|追踪结果|需要后台服务|

#### 启动与依赖

|依赖或条件|是否必需|用途|缺失或不满足时|
|---|---|---|---|
|工具、附件、凭据服务|是|注册图像功能|缺失影响挂载|
|工作目录和写入权限|交付文件需要|保存图像|可能只有附件|
|jobs 和视频渠道|视频需要|跟踪生成|入口或任务不可用|

#### 启动步骤

|步骤|执行者与动作|成功判据或失败处理|
|---|---|---|
|准备|用户留存授权原图|确认渠道和预算|
|加载|核实所需工具|缺少视频入口先检查 jobs|
|执行|编辑副本|比对边缘|
|验收|打开交付文件|未找到先查任务|

#### 成本

|阶段|现金与资源成本|人工与时间投入|已知条件与未知项|
|---|---|---|---|
|首次使用|渠道计费未知|配置授权|时间未测|
|持续使用|生成与存储费用未知|逐项质检|受素材影响|
|失败恢复|重复提交可能再收费|核对任务与文件|退款未知|

#### 效果

|效果项|当前证据支持|尚不能确定|
|---|---|---|
|局部编辑|零权重保留原像素|实际边缘观感|
|视频跟踪|可保存恢复信息|重启后找回率|

> **思考**：[Q02](#research-q02) 聊天里有图，为什么交接目录仍然可能为空？附件保存、文件写入和会话登记各有条件。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 本地合成按遮罩保留原像素，编辑者能把修改限制在实际参与混合的区域。

先保留附件再尝试写盘，登记失败仍可追查警告，不能用单个成功标记替代完整验收。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 聊天里有图，为什么交接目录仍然可能为空？附件保存、文件写入和会话登记各有条件。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q02](#research-q02) 先用授权样图在副本上验证落盘，超时暂停重做，回到渠道核对原任务。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查图像合成和视频任务恢复分支，未确认服务商实际扣费。

- 已检查：作者 README、包清单、源码路径 src/client/tl/canvas-erase.tsx、src/client/mask-composite.ts、package.json、cordis.patch.yml、tsconfig.json、tsdown.config.ts、src/index.ts、src/deliverables.ts、src/generation-timeout.ts、src/video-tools.ts、src/client/index.tsx 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查栅格图、画布擦除和视频受理跟踪，未执行模型或验证发布产物。
- 下一步：按同一批样图核对边缘、文件路径与会话登记，并用模拟任务检查恢复。

**分析版本**

- **仓库**：[shanliuling/dsh-image-gen](https://github.com/shanliuling/dsh-image-gen)
- **版本号**：0.14.1（[固定提交 6cfcfdf](https://github.com/shanliuling/dsh-image-gen/tree/6cfcfdfd358ac53d33577fd040b70f1423e985a5)）
- **版本日期**：2026-12-23（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 建议把服务商编号、跟踪记录和文件位置并排显示，检验能否减少超时后的重复提交。

按同一批样图核对边缘、文件路径与会话登记，并用模拟任务检查恢复。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 11 | 1547 | — | — | 24705 |
| .mjs | source | 5 | 303 | 259 | 26 | — |
| .mjs | example | 2 | 402 | 377 | 32 | — |
| .ts | source | 139 | 27670 | 22415 | 3591 | — |
| .tsx | source | 27 | 16968 | 15029 | 1109 | — |
| .ts | test | 120 | 25339 | 22621 | 998 | — |
| .ts | example | 2 | 36 | 27 | 7 | — |

</details>

**活跃度**

[![Issue 未关闭 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=7&color=737b86&logo=github)](https://github.com/shanliuling/dsh-image-gen/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-23。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：创作者如何确认局部编辑和视频任务真正形成可交付文件？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 局部修改怎样保留选区外内容？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

内容编辑想擦去局部又保留背景时，画布先填补遮罩中的孔洞，再根据边缘距离修正色差并合成 PNG。混合权重为零的像素逐通道复制原图，其他区域按权重混合，相比直接替换整张返回图可控制变化范围。不过填孔会改变手绘边界，包围的小空白未必保留，上传失败也不会得到可共享资产。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/tl/canvas-erase.tsx:749-749](https://github.com/shanliuling/dsh-image-gen/blob/6cfcfdfd358ac53d33577fd040b70f1423e985a5/src/client/tl/canvas-erase.tsx#L749-L749)

填补遮罩孔洞。

```text
        const mask = fillMaskHoles(maskFromAlpha(maskPixels))
```

**依据 2 · 源码核查**：[src/client/tl/canvas-erase.tsx:793-805](https://github.com/shanliuling/dsh-image-gen/blob/6cfcfdfd358ac53d33577fd040b70f1423e985a5/src/client/tl/canvas-erase.tsx#L793-L805)

颜色修正、合成和上传。

<details>
<summary>查看原文（13行）</summary>

```text
        const distance = maskDistance(mask)
        const radii = defaultBlendRadii(width, height)
        const corrected = matchBoundaryColor(original, result, distance, radii)
        const composited = await rgbaToPngBlob({ width, height, data: compositeMasked(original, corrected, blendAlpha(mask, radii)) })
        const uploaded = await fetch(CANVAS_ASSET_ROUTE, {
          method: 'POST',
          credentials: 'same-origin',
          signal,
          headers: { 'content-type': 'image/png' },
          body: composited,
        })
        if (!uploaded.ok) {
          throw new Error(uploaded.status === 413 ? copy.resultTooLarge : `${copy.requestFailed} (${uploaded.status})`)
```

</details>

**依据 3 · 源码核查**：[src/client/mask-composite.ts:150-162](https://github.com/shanliuling/dsh-image-gen/blob/6cfcfdfd358ac53d33577fd040b70f1423e985a5/src/client/mask-composite.ts#L150-L162)

计算覆盖权重。

<details>
<summary>查看原文（13行）</summary>

```text
/** alpha = 0 outside the mask; inside it ramps from 0 at the boundary to 1 after feather pixels, multiplied by the mask coverage byte. */
export function blendAlpha(mask: MaskPlane, radii: BlendRadii): Float32Array {
  const inverted = new Uint8Array(mask.data.length)
  for (let i = 0; i < inverted.length; i += 1) inverted[i] = mask.data[i] === 0 ? 255 : 0
  const insideDistance = maskDistance({ width: mask.width, height: mask.height, data: inverted })
  const alpha = new Float32Array(mask.data.length)
  for (let i = 0; i < mask.data.length; i += 1) {
    const coverage = mask.data[i]! / 255
    if (coverage === 0) continue
    const edge = radii.feather === 0 ? 1 : Math.min(1, insideDistance[i]! / radii.feather)
    alpha[i] = coverage * edge
  }
  return alpha
```

</details>

**依据 4 · 源码核查**：[src/client/mask-composite.ts:294-307](https://github.com/shanliuling/dsh-image-gen/blob/6cfcfdfd358ac53d33577fd040b70f1423e985a5/src/client/mask-composite.ts#L294-L307)

零权重复用原像素。

<details>
<summary>查看原文（14行）</summary>

```text
  const output = new Uint8ClampedArray(pixels * 4)
  for (let byte = 0; byte < output.length; byte += 4) {
    const a = alpha[byte / 4]!
    if (a === 0) {
      output[byte] = original.data[byte]!
      output[byte + 1] = original.data[byte + 1]!
      output[byte + 2] = original.data[byte + 2]!
      output[byte + 3] = original.data[byte + 3]!
    } else {
      for (let channel = 0; channel < 4; channel += 1) {
        const index = byte + channel
        output[index] = Math.round(a * result.data[index]! + (1 - a) * original.data[index]!)
      }
    }
```

</details>

#### 缺口

- 边缘观感与细小空洞保留效果未知。
  **影响**：精细图案仍可能返工。
  **进一步探讨**：用授权样图比较边缘及遮罩外像素。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 看到图片是否等于文件已登记？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

不一定。清单和补丁指向双端插件，宿主依赖工具、附件与凭据服务。生成的栅格图先存附件，未启用保存或没有工作目录时即可返回；写盘失败可能附带错误，登记还需成功的工具结果，追加事件异常只写警告。画布上传另走资产路由，不能据任一缩略图认定交付路径。云端请求的本机计时器只触发中止信号，不能据此推断远端退款。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:16-25](https://github.com/shanliuling/dsh-image-gen/blob/6cfcfdfd358ac53d33577fd040b70f1423e985a5/package.json#L16-L25)

入口导出。

<details>
<summary>查看原文（10行）</summary>

```text
  "main": "lib/index.js",
  "types": "lib/types/index.d.ts",
  "exports": {
    ".": {
      "types": "./lib/types/index.d.ts",
      "default": "./lib/index.js"
    },
    "./client": {
      "types": "./lib/types/client/index.d.ts",
      "default": "./lib/client.js"
```

</details>

**依据 2 · 源码核查**：[package.json:42-48](https://github.com/shanliuling/dsh-image-gen/blob/6cfcfdfd358ac53d33577fd040b70f1423e985a5/package.json#L42-L48)

补丁和客户端。

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-connection",
```

**依据 3 · 源码核查**：[cordis.patch.yml:1-5](https://github.com/shanliuling/dsh-image-gen/blob/6cfcfdfd358ac53d33577fd040b70f1423e985a5/cordis.patch.yml#L1-L5)

挂载图像插件。

```text
- insert:
    - id: image-gen
      name: dsh-image-gen
      config:
        provider: google
```

**依据 4 · 源码核查**：[tsconfig.json:15-16](https://github.com/shanliuling/dsh-image-gen/blob/6cfcfdfd358ac53d33577fd040b70f1423e985a5/tsconfig.json#L15-L16)

编译目录。

```text
    "rootDir": "src",
    "outDir": "lib/types",
```

**依据 5 · 源码核查**：[tsdown.config.ts:20-25](https://github.com/shanliuling/dsh-image-gen/blob/6cfcfdfd358ac53d33577fd040b70f1423e985a5/tsdown.config.ts#L20-L25)

宿主打包。

```text
const host: UserConfig = {
  name: 'dsh-image-gen',
  entry: ['lib/types/index.js'],
  outDir: 'lib',
  format: ['esm'],
  platform: 'node',
```

**依据 6 · 源码核查**：[src/index.ts:71-71](https://github.com/shanliuling/dsh-image-gen/blob/6cfcfdfd358ac53d33577fd040b70f1423e985a5/src/index.ts#L71-L71)

宿主服务。

```text
export const inject = ['tools', 'attachments', 'credentials']
```

**依据 7 · 源码核查**：[src/index.ts:762-764](https://github.com/shanliuling/dsh-image-gen/blob/6cfcfdfd358ac53d33577fd040b70f1423e985a5/src/index.ts#L762-L764)

图像工具。

```text
  ctx.tools.register(defineTool({
    name: 'generate_image',
    description: 'Generate a new image with the configured provider. Use when the user asks to create or draw a new image; use edit_image instead when they want to change an existing image. Give a complete visual prompt including subject, composition, style, lighting, and any exact text that should appear. The optional provider/model arguments switch provider or model for this call only when the user asks for a specific one. A successful image is attached directly to the conversation and may also be saved under the session workspace. Do not call read, glob, or other tools to locate or verify the image.',
```

**依据 8 · 源码核查**：[src/index.ts:1261-1284](https://github.com/shanliuling/dsh-image-gen/blob/6cfcfdfd358ac53d33577fd040b70f1423e985a5/src/index.ts#L1261-L1284)

附件、保存与回报。

<details>
<summary>查看原文（24行）</summary>

```text
  const attachment = await ctx.attachments.saveImage({ data: raster.data, mediaType: raster.mediaType, name: 'generated-image' })
  const animation = animationOf(raster)
  // Kept before the workspace step so a result without a file (or a disabled
  // workspace) still carries animation or explicitly requested original bytes.
  const original = await keepGeneratedOriginal(vaultConfigOf(config), raster, attachment, requestedMediaType, message => { ctx.logger.warn(message) })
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
    value.savedTo = await saveImageToWorkspace({ workspaceRoot, folder: mediaFolder(config.workspaceFolder, 'images'), attachmentId: attachment.attachmentId, mediaType: raster.mediaType, data: raster.data, signal: exec.signal })
  } catch (error) {
    exec.signal.throwIfAborted()
    ctx.logger.warn(`dsh-image-gen: failed to save image to workspace: ${error instanceof Error ? error.message : String(error)}`)
    value.saveError = error instanceof Error ? error.message : String(error)
  }
  deliverableNote?.(exec, [value], [prompt])
  return value
```

</details>

**依据 9 · 源码核查**：[src/deliverables.ts:74-85](https://github.com/shanliuling/dsh-image-gen/blob/6cfcfdfd358ac53d33577fd040b70f1423e985a5/src/deliverables.ts#L74-L85)

登记失败记录警告。

<details>
<summary>查看原文（12行）</summary>

```text
  if (typeof ctx.on !== 'function') return { note }

  ctx.on('tools/result', (exec, result) => {
    const delivery = pending.get(exec as DeliverableExecution)
    pending.delete(exec as DeliverableExecution)
    if (delivery === undefined || result.isError) return
    try {
      delivery.session.append('deliverables/presented', { turn: delivery.turn, callId: delivery.callId, files: delivery.files })
    } catch (error) {
      logger.warn(`dsh-image-gen: failed to register image deliverables: ${error instanceof Error ? error.message : String(error)}`)
    }
  })
```

</details>

**依据 10 · 源码核查**：[src/index.ts:648-650](https://github.com/shanliuling/dsh-image-gen/blob/6cfcfdfd358ac53d33577fd040b70f1423e985a5/src/index.ts#L648-L650)

生成请求计时。

```text
    const runCloud = <T>(operation: (signal: AbortSignal) => Promise<T>, gif = false): Promise<T> =>
      withGenerationTimeout(cloudTimeoutFor(current().cloudTimeoutMs, gif), exec.signal, operation)
    const credential = await requireApiKey(ctx, active.provider, 'generate_image', active.provider === 'openai-compat' ? resolveOpenAICompatChannel(requestConfig, args.channel).keyRef : undefined)
```

**依据 11 · 源码核查**：[src/generation-timeout.ts:17-25](https://github.com/shanliuling/dsh-image-gen/blob/6cfcfdfd358ac53d33577fd040b70f1423e985a5/src/generation-timeout.ts#L17-L25)

本地中止。

```text
  const timeout = setTimeout(() => { watchdog.abort() }, timeoutMs)
  timeout.unref?.()
  try {
    return await operation(combinedSignal)
  } catch (error) {
    if (watchdog.signal.aborted && !signal.aborted) throw new GenerationTimeoutError(timeoutMs)
    throw error
  } finally {
    clearTimeout(timeout)
```

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 生成视频时该等待还是重做？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

视频任务先查原编号，避免把停止跟踪误判为生成失败。有 jobs 服务才注册视频工具。非临时任务受理后写恢复记录，写入失败会告警并继续本进程跟踪，重启后可能找不回来。结果工具核对所有者并尝试恢复，未知编号会报错。可将远端编号、恢复记录和落盘位置并列，用模拟丢回执对比重复提交和找回时间；若仍误重派就交由服务商界面核对。按一次可打开的片段分别记生成账单、下载资源和核对时间。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:530-532](https://github.com/shanliuling/dsh-image-gen/blob/6cfcfdfd358ac53d33577fd040b70f1423e985a5/src/index.ts#L530-L532)

可选 jobs 接线。

```text
  ctx.inject(['jobs'], owner => {
    registerVideoTools(owner, current, () => hasVideoPlanner)
    owner.inject(['systemPrompt'], scope => {
```

**依据 2 · 源码核查**：[src/video-tools.ts:608-610](https://github.com/shanliuling/dsh-image-gen/blob/6cfcfdfd358ac53d33577fd040b70f1423e985a5/src/video-tools.ts#L608-L610)

提交工具。

```text
  ctx.tools.register(defineTool({
    name: 'generate_video',
    description: 'Generate one video on explicit request. Prefer a single clip when the duration fits. For a story or a video longer than one clip use plan_video when available. Only on clients without plan_video use ordered shots here. Each shot is a separate paid generation. Call video_result once to wait and deliver.',
```

**依据 3 · 源码核查**：[src/video-tools.ts:247-264](https://github.com/shanliuling/dsh-image-gen/blob/6cfcfdfd358ac53d33577fd040b70f1423e985a5/src/video-tools.ts#L247-L264)

保存受理记录可能失败。

<details>
<summary>查看原文（18行）</summary>

```text
  signal: AbortSignal, cancel: AbortSignal, progress: (line: string) => void, root?: string, path?: string): Promise<void> {
  const target = videoTarget(config, task.id, root, path)
  const submitted = await submit(api, request, signal, progress)
  if (!submitted.ephemeral) {
    await savePending({
      kind: 'clip', id: task.id, owner: task.owner, remoteId: submitted.id, provider: task.provider!, model: task.model,
      endpoint: task.sourceEndpoint ?? '', prompt: request.prompt, createdAt: task.createdAt,
      ...(task.channel ? { channel: task.channel } : {}), ...(task.sourceKeyRef ? { keyRef: task.sourceKeyRef } : {}),
      ...(request.size ? { size: request.size } : {}), ...(request.seconds ? { seconds: request.seconds } : {}),
      ...(task.reference ? { reference: task.reference } : {}), ...(task.workspaceId ? { workspaceId: task.workspaceId } : {}),
      ...(task.firstFrame ? { firstFrame: task.firstFrame } : {}), ...(task.lastFrame ? { lastFrame: task.lastFrame } : {}),
      ...(task.shot ? { shot: task.shot } : {}), ...(target ? { target } : {}), ...(task.planId ? { planId: task.planId } : {}),
    }).catch(() => {
      // The paid task is already running upstream. Keep tracking it in this process.
      task.warnings.push('Could not save the recovery record. This task cannot be tracked again after DSH restarts.')
    })
  }
  await track(ctx, config, api, task, submitted.id, submitted, request, signal, cancel, progress, target)
```

</details>

**依据 4 · 源码核查**：[src/video-tools.ts:655-658](https://github.com/shanliuling/dsh-image-gen/blob/6cfcfdfd358ac53d33577fd040b70f1423e985a5/src/video-tools.ts#L655-L658)

结果入口。

```text
  ctx.tools.register(defineTool({
    name: 'video_result',
    description: 'Wait for completion and deliver the film or clips in one player and Gallery. Call once with task_ids from generate_video. No polling, merging or shell commands needed for a story.',
    parameters: {
```

**依据 5 · 源码核查**：[src/video-tools.ts:671-690](https://github.com/shanliuling/dsh-image-gen/blob/6cfcfdfd358ac53d33577fd040b70f1423e985a5/src/video-tools.ts#L671-L690)

按所有者恢复。

<details>
<summary>查看原文（20行）</summary>

```text
      for (const id of ids) {
        const known = tasks.get(id)
        const task = known?.owner === owner ? known : undefined
        if (task && !(task.finishedAt && task.resumable)) { live.push(task); continue }
        const record = task ? undefined : await readVideo(id)
        if (record?.owner === owner) { stored.set(id, record); continue }
        // A task that stopped being tracked, here or before a restart, is
        // followed again. This only polls and downloads the accepted task.
        let resumed: Awaited<ReturnType<typeof resumeVideo>>
        try {
          resumed = await resumeVideo(ctx, current(), owner, id)
        } catch (cause) {
          if (!task) throw cause
          const reason = 'Tracking was not resumed: ' + redactSecrets((cause as Error).message).slice(0, 300)
          if (!task.warnings.includes(reason)) task.warnings.push(reason)
        }
        if (!resumed) {
          if (!task) throw new Error(`Unknown video task in this session: ${id}`)
          live.push(task)
          continue
```

</details>

**依据 6 · 源码核查**：[src/client/index.tsx:399-401](https://github.com/shanliuling/dsh-image-gen/blob/6cfcfdfd358ac53d33577fd040b70f1423e985a5/src/client/index.tsx#L399-L401)

注册视频展示。

```text
      owner.effect(() => uiConversation.events.register(videoDefinition), 'dsh-image-gen: video result node')
      owner.effect(() => uiConversation.events.register(videoPlanDefinition), 'dsh-image-gen: video plan node')
      ;(owner.slots.inject as SlotInject)('conversation.chat.node', () => ownerRegister({
```

#### 缺口

- 缺少超时与重启前后对账数据。
  **影响**：不能承诺不重复计费。
  **进一步探讨**：比较任务编号、账单和最终文件。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
