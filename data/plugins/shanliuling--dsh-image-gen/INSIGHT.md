# DSH Image Gen

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[1386e95](https://github.com/shanliuling/dsh-image-gen/tree/1386e951c4b3a3cbb2aad7950470bea9107cfc4f)

<!-- BEGIN META -->
[![GitHub ★ 2,149](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2%2C149&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/shanliuling/dsh-image-gen) [![npm 30d 92,723](https://img.shields.io/static/v1?label=npm+30d&message=92%2C723&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-image-gen) [![最新发布 2026-12-14](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-14&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-image-gen)
<!-- END META -->

> **功能**：在 DSH 会话生成配图，借助画布局部重绘，并将已保存的文件登记到宿主交付列表。

> **亮点**：将选区合成与会话内文件登记接在一起，便于复查修改范围和交付位置。[Q02](#research-q02) [Q03](#research-q03)

> **主要限制**：附件可见不保证写盘和登记完成，本机超时也不能证明远端取消。[Q03](#research-q03) [Q04](#research-q04)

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
  - [Q01 · 要改已有配图的一小块，应从哪里开始？](#detail-section-11)
  - [Q02 · 画布外圈不变靠模型听指令吗？](#detail-section-12)
  - [Q03 · 会话里有图，为什么交付列表仍可能为空？](#detail-section-13)
  - [Q04 · 比直接使用服务商界面多了什么，超时后如何处理？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：内容编辑需要只改配图局部，保留周边细节并把结果交给下游。

服务商页面可以直接生图，局部合成与文件转存可能需单独处理。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型工具 | 生成与编辑 | 取决于渠道 |
| 界面 | 画布圈选 | 依赖客户端 |
| 事件监听 | 写入交付列表 | 需保存路径 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 及附件服务 | 必需 | 保存对话图片 | 交付中断 |
| 支持编辑的渠道 | 重绘需要 | 生成修改结果 | 换渠道或人工修改 |
| 画布许可 | 部分 HTTPS 部署 | 渲染画布 | 先核实授权 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 选图 | 编辑确认来源 | 锁定原图 |
| 重绘 | 画出修改区域 | 核对外圈差异 |
| 交付 | 检查路径和事件 | 缺失时查附件 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 准备 | 许可成本未知 | 配置渠道 | 耗时未测 |
| 生成 | 按服务计费金额未知 | 复查画质 | 响应时间不定 |
| 异常 | 可能已计费 | 先核账再补发 | 处理耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 合成 | 零权重保留原像素 | 实际画质 |
| 交付 | 可按路径登记 | 宿主兼容程度 |

> **思考**：附件可见不保证写盘和登记完成，本机超时也不能证明远端取消。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将选区合成与会话内文件登记接在一起，便于复查修改范围和交付位置。[Q02](#research-q02) [Q03](#research-q03)

遮罩混合对尺寸有硬条件，交付记录还依赖宿主轮次事件。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

附件可见不保证写盘和登记完成，本机超时也不能证明远端取消。[Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

先拿授权样图核对范围与路径，遇到超时先核账，必要时退回服务商界面。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对合成和登记源码，未调用模型或比较实际图片。

- 已检查：作者 README、包清单、源码路径 src/index.ts、src/client/index.tsx、README.md、src/client/tl/canvas-erase.tsx、src/client/mask-composite.ts、src/deliverables.ts、src/generation-timeout.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：关注局部编辑和光栅交付，未覆盖各供应商协议。
- 下一步：比对输出尺寸、遮罩外像素、附件编号与工作区文件。

**分析版本**

- **仓库**：[shanliuling/dsh-image-gen](https://github.com/shanliuling/dsh-image-gen)
- **版本号**：0.13.0（[固定提交 1386e95](https://github.com/shanliuling/dsh-image-gen/tree/1386e951c4b3a3cbb2aad7950470bea9107cfc4f)）
- **版本日期**：2026-12-15（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

并列远端任务、附件和保存状态，观察重复计费与遗漏文件次数。[Q04](#research-q04)

比对输出尺寸、遮罩外像素、附件编号与工作区文件。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 8 | 1262 | — | — | 18521 |
| .mjs | source | 4 | 285 | 243 | 26 | — |
| .mjs | example | 2 | 351 | 328 | 27 | — |
| .ts | source | 105 | 22087 | 17511 | 3233 | — |
| .tsx | source | 22 | 13426 | 11694 | 1017 | — |
| .ts | test | 102 | 20824 | 18452 | 847 | — |
| .ts | example | 1 | 18 | 13 | 4 | — |

</details>

**活跃度**

[![Issue 未关闭 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=9&color=737b86&logo=github)](https://github.com/shanliuling/dsh-image-gen/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 36](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=36&color=737b86&logo=github)](https://github.com/shanliuling/dsh-image-gen/issues?q=is%3Aissue+created%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z) [![近30天关闭 35](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=35&color=737b86&logo=github)](https://github.com/shanliuling/dsh-image-gen/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：用 DSH 局部修改配图后，怎样确认范围、文件与费用？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 要改已有配图的一小块，应从哪里开始？

**研究主题**：场景与需求、依赖、兼容与流程、功能与机制

#### 完整回答

插件分别注册生成和编辑工具，后者允许选会话附件、工作区文件或画布选区。先锁定原图和选区，再确认渠道支持图片编辑，避免把新图生成当作局部修改。会话面板依赖宿主插槽，作者另提醒非本机 HTTPS 部署要检查画布许可。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:695-699](https://github.com/shanliuling/dsh-image-gen/blob/1386e951c4b3a3cbb2aad7950470bea9107cfc4f/src/index.ts#L695-L699)

生成工具定义

```text
  ctx.tools.register(defineTool({
    name: 'generate_image',
    description: 'Generate a new image with the configured provider. Use when the user asks to create or draw a new image; use edit_image instead when they want to change an existing image. Give a complete visual prompt including subject, composition, style, lighting, and any exact text that should appear. The optional provider/model arguments switch provider or model for this call only when the user asks for a specific one. A successful image is attached directly to the conversation and may also be saved under the session workspace. Do not call read, glob, or other tools to locate or verify the image.',
    parameters: {
      prompt: { type: 'string', required: true, description: 'Complete description of the image to generate.' },
```

**依据 2 · 源码核查**：[src/index.ts:808-813](https://github.com/shanliuling/dsh-image-gen/blob/1386e951c4b3a3cbb2aad7950470bea9107cfc4f/src/index.ts#L808-L813)

编辑来源约定

```text
  ctx.tools.register(defineTool({
    name: 'edit_image',
    description: 'Edit, combine, or restyle existing images with the configured provider. Images attached inline to the latest human message are already readable DSH attachments even when no workspace file exists. In that case, call edit_image immediately with prompt only (plus output options such as output_format=gif when the user wants an animation); NEVER call read_image, glob, or shell to locate them, and NEVER invent @ paths. All inline images will be used in upload order. For specific older conversation images use source_attachment_id or source_attachment_ids; both canonical sha256: IDs and full bare SHA-256 digests are accepted. For files the user explicitly names in the workspace use source_path or source_paths. For what the user selected or drew on the image-gen workbench canvas (for example a hand-drawn sketch) use source=canvas_selection; canvas_state can verify a selection exists first. Provide exactly one selector field. Without a selector, images from the latest human message take priority; only when that message has no images does editing fall back to the newest conversation image. When the user wants a person, character, or object from the reference images kept as the same identity, write short hard identity-preservation instructions (use the same subject from the references; do not redesign it or synthesize a similar-looking replacement; change only scene, clothing, pose, lighting, style, or composition) instead of long generic appearance descriptions, which make the model replace the subject with a synthesized lookalike.',
    parameters: {
      prompt: { type: 'string', required: true, description: 'Describe the changes to make while preserving everything else that should remain.' },
      provider: { type: 'string', enum: ['google', 'openai', 'openai-compat', 'seedream', 'dashscope', 'xai', 'zhipu', 'comfyui', 'chatgpt-sub', 'grok-sub', 'google-sub'], description: 'OMIT unless the user explicitly requests a specific image provider. Omission uses the saved default; never guess a channel or fill this with an empty string. Subscription providers edit through their logged-in accounts.' },
```

**依据 3 · 源码核查**：[src/client/index.tsx:507-533](https://github.com/shanliuling/dsh-image-gen/blob/1386e951c4b3a3cbb2aad7950470bea9107cfc4f/src/client/index.tsx#L507-L533)

会话画布注册

<details>
<summary>查看原文（27行）</summary>

```text
  // tldraw infinite canvas + generate form + recent list - docks beside it in
  // the old image-details seat. Two-stage registration, exactly as
  // ui-sidebar-documentpreview does it: the type into `sidebarRightTabs`, the
  // body into the keyed seat under the definition's id. Deferred injection
  // keeps pre-0.1.5 hosts booting: without the service the seat simply never
  // appears and the conversation-view gallery tab remains the only surface.
  ;(ctx.inject as unknown as (services: string[], callback: (owner: Context) => void) => void)(
    ['sidebarRightTabs'],
    (owner) => {
      const sidebarTabs = owner.get('sidebarRightTabs') as SidebarRightTabsFace
      const sidebarTitle = (): string => {
        const active = locale?.getSnapshot?.()?.active
        return active?.startsWith('en') ? 'Image Studio' : '图像工作台'
      }
      // Stage one - the page type. The guide entry is the only one registered
      // (the shipped guide declares none), so `defaultSeed` lands every new
      // sidebar straight onto the studio tab.
      owner.effect(() => sidebarTabs.register({
        id: SIDEBAR_STUDIO_TAB_ID,
        kind: SIDEBAR_STUDIO_TAB_KIND,
        priority: 'extension',
        title: () => sidebarTitle(),
        guide: [{ order: 100, title: () => sidebarTitle() }],
      }), 'dsh-image-gen: sidebar studio tab type')
      // Stage two - the body, keyed by the definition id.
      const ownerRegister = owner.slots.register.bind(owner.slots) as unknown as (options: object, component: unknown) => () => void
      ;(owner.slots.inject as (key: string, factory: () => () => void) => void)('sidebar.right.pane.tab', () => ownerRegister({
```

</details>

**依据 4 · 作者声明**：[README.md:212-220](https://github.com/shanliuling/dsh-image-gen/blob/1386e951c4b3a3cbb2aad7950470bea9107cfc4f/README.md#L212-L220)

作者列出渠道和部署条件

```text
在无限画布上画草图、摆参考图、圈出要改的地方，然后直接用对话告诉 AI 你想要什么。**Agent 能看到画布上的内容和你当前的选区**，不需要你截图、上传或者描述位置。

- **草图 → 成图**：随手画个轮廓，选中它说「画成卡通角色」。
- **圈哪改哪**：在已有图片上用画笔圈出局部，说「把这里换成斧头」，Agent 会按圈出的位置修改。模型会重新生成整张图，圈外通常保持一致，但不做保证。
- **擦除 / 局部重绘**：选中画布上的图片，点「擦除」或「局部重绘」，用红色画笔涂出要改的地方（画一个闭合的圈会自动填满内部）。擦除直接执行；局部重绘再写一句要改成什么。**涂抹范围以外的像素与原图逐字节一致**，结果原位替换，Ctrl+Z 一步回到原图，同时存入图库。需要工作台当前渠道支持图片编辑。
- **组合参考**：把「最近生成」或图库里的图拖进画布，或点击缩略图上的「发送到画布」，多张一起选中作为参考。同一张历史图片重复导入会自动去重。
- 每一步结果都留在画布上，随时可以从任意一版继续往下迭代。

> **HTTPS 部署提示**：tldraw 5 在 HTTPS 域名（非 localhost）下按生产环境处理，必须配置有效的 tldraw License Key 才能渲染无限画布。请在插件设置页的「无限画布」区域填写自己的密钥（配置文件字段为 `tldrawLicenseKey`）；未配置时无限画布会在约 5 秒后停止渲染，控制台提示 `No tldraw license key provided!`，其他生图功能不受影响。许可证可在 [tldraw.dev](https://tldraw.dev/get-a-license/trial) 申请（提供 100 天试用）。
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 画布外圈不变靠模型听指令吗？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

画布编辑路径会将处理后的结果和原图按遮罩混合，再编码为 PNG。遮罩外权重为零时逐通道拷贝原像素，内部按权重混合。尺寸不一致时合成函数报错。该约束仅覆盖此合成路径和解码后的像素，不能推到所有对话编辑或文件字节。交付前应比对实际宽高和遮罩外差异。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/tl/canvas-erase.tsx:790-800](https://github.com/shanliuling/dsh-image-gen/blob/1386e951c4b3a3cbb2aad7950470bea9107cfc4f/src/client/tl/canvas-erase.tsx#L790-L800)

合成并重新编码

<details>
<summary>查看原文（11行）</summary>

```text
        const result = await imageDataFromBlob(resultBlob, width, height)
        signal.throwIfAborted()

        const distance = maskDistance(mask)
        const radii = defaultBlendRadii(width, height)
        const corrected = matchBoundaryColor(original, result, distance, radii)
        const composited = await rgbaToPngBlob({ width, height, data: compositeMasked(original, corrected, blendAlpha(mask, radii)) })
        const uploaded = await fetch(CANVAS_ASSET_ROUTE, {
          method: 'POST',
          credentials: 'same-origin',
          signal,
```

</details>

**依据 2 · 源码核查**：[src/client/mask-composite.ts:150-161](https://github.com/shanliuling/dsh-image-gen/blob/1386e951c4b3a3cbb2aad7950470bea9107cfc4f/src/client/mask-composite.ts#L150-L161)

混合权重

<details>
<summary>查看原文（12行）</summary>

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
```

</details>

**依据 3 · 源码核查**：[src/client/mask-composite.ts:285-307](https://github.com/shanliuling/dsh-image-gen/blob/1386e951c4b3a3cbb2aad7950470bea9107cfc4f/src/client/mask-composite.ts#L285-L307)

尺寸检查与逐像素处理

<details>
<summary>查看原文（23行）</summary>

```text
/** Returns new RGBA bytes. Where alpha === 0 the 4 original bytes are copied verbatim; elsewhere each of the 4 channels (RGB and A alike) = Math.round(a * result + (1 - a) * original). */
export function compositeMasked(original: RgbaImage, result: RgbaImage, alpha: Float32Array): Uint8ClampedArray {
  if (original.width !== result.width || original.height !== result.height) {
    throw new Error('compositeMasked image dimensions differ')
  }
  const pixels = original.width * original.height
  if (alpha.length !== pixels) {
    throw new Error('compositeMasked alpha length does not match image dimensions')
  }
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

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 会话里有图，为什么交付列表仍可能为空？

**研究主题**：工程质量与复用、功能与机制、缺陷与关键质疑

#### 完整回答

光栅图先按宿主支持的媒体类型保存附件。禁用工作区保存或没有工作目录时直接返回，普通写盘失败会保留错误。交付模块只收集有保存路径的结果，还要求宿主提供轮次边界，并在工具成功后追加记录。事件写入失败仅记录警告。应分别查附件、路径和交付列表。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:1192-1217](https://github.com/shanliuling/dsh-image-gen/blob/1386e951c4b3a3cbb2aad7950470bea9107cfc4f/src/index.ts#L1192-L1217)

先保存附件再尝试写盘

<details>
<summary>查看原文（26行）</summary>

```text
  const raster = { ...generated, mediaType: generated.mediaType as ImageAttachmentRef['mediaType'] }
  if (!ctx.attachments.imageLimits.mediaTypes.includes(raster.mediaType)) throw new Error(`This DSH deployment does not accept ${raster.mediaType} generated images`)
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
    value.savedTo = await saveImageToWorkspace({ workspaceRoot, folder: config.workspaceFolder, attachmentId: attachment.attachmentId, mediaType: raster.mediaType, data: raster.data, signal: exec.signal })
  } catch (error) {
    exec.signal.throwIfAborted()
    ctx.logger.warn(`dsh-image-gen: failed to save image to workspace: ${error instanceof Error ? error.message : String(error)}`)
    value.saveError = error instanceof Error ? error.message : String(error)
  }
  deliverableNote?.(exec, [value], [prompt])
  return value
```

</details>

**依据 2 · 源码核查**：[src/deliverables.ts:52-70](https://github.com/shanliuling/dsh-image-gen/blob/1386e951c4b3a3cbb2aad7950470bea9107cfc4f/src/deliverables.ts#L52-L70)

按轮次收集路径

<details>
<summary>查看原文（19行）</summary>

```text
    const files = values.flatMap((value, index) => {
      if (typeof value.savedTo !== 'string' || value.savedTo.length === 0) return []
      const description = deliveryText(prompts[index])
      return [{ path: value.savedTo, ...(description === undefined ? {} : { description }) }]
    })
    if (files.length === 0 || exec.agent === undefined || typeof ctx.get !== 'function') return
    const agents = ctx.get('agents') as AgentsFace | undefined
    if (typeof agents?.turnBoundaryOf !== 'function') return
    if (typeof (exec.agent.session as { append?: unknown }).append !== 'function') return
    const session = exec.agent.session as DeliverableSession
    const boundary = agents.turnBoundaryOf(session)
    if (boundary === undefined || boundary.openTurnStartSeq === null) return
    const current = pending.get(exec)
    if (current === undefined) {
      pending.set(exec, { session, turn: boundary.lastTurn, callId: exec.callId, files })
      return
    }
    for (const file of files) {
      if (!current.files.some(existing => existing.path === file.path)) current.files.push(file)
```

</details>

**依据 3 · 源码核查**：[src/deliverables.ts:74-85](https://github.com/shanliuling/dsh-image-gen/blob/1386e951c4b3a3cbb2aad7950470bea9107cfc4f/src/deliverables.ts#L74-L85)

成功事件与异常处理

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

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 比直接使用服务商界面多了什么，超时后如何处理？

**研究主题**：效果与总成本、采用判断、贡献与相对优势、新假设与验证

#### 完整回答

可在会话旁完成选区修改并追踪落盘，少做一次手工转存。云端处理可能产生费用，素材须允许传给所选渠道。本机计时结束只会触发取消信号，供应商仍可能在处理。先查账单和任务，再决定是否补发。可以把供应商状态、附件和落盘结果并列，比较重复计费和找不到文件的次数，若无改善沿用人工核账。

#### 证据与依据

**依据 1 · 源码核查**：[src/generation-timeout.ts:1-25](https://github.com/shanliuling/dsh-image-gen/blob/1386e951c4b3a3cbb2aad7950470bea9107cfc4f/src/generation-timeout.ts#L1-L25)

上游扣费提示与本机计时

<details>
<summary>查看原文（25行）</summary>

```text
export const UPSTREAM_TIMEOUT_HINT = '上游可能已扣费或仍在生成，请到服务商后台确认'

export class GenerationTimeoutError extends Error {
  constructor(timeoutMs: number) {
    super(`生图超时（${String(timeoutMs / 1000)} 秒未返回），请检查网络或代理后重试；${UPSTREAM_TIMEOUT_HINT}`)
    this.name = 'GenerationTimeoutError'
  }
}

export async function withGenerationTimeout<T>(
  timeoutMs: number,
  signal: AbortSignal,
  operation: (signal: AbortSignal) => Promise<T>,
): Promise<T> {
  const watchdog = new AbortController()
  const combinedSignal = AbortSignal.any([signal, watchdog.signal])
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

</details>

**依据 2 · 源码核查**：[src/index.ts:933-940](https://github.com/shanliuling/dsh-image-gen/blob/1386e951c4b3a3cbb2aad7950470bea9107cfc4f/src/index.ts#L933-L940)

部分异步编辑使用云端计时

```text
        // ModelScope edits poll for minutes, so the configured cloud timeout
        // must bound them exactly like generation (#143 review). Other edit
        // formats are single synchronous requests and stay unchanged.
        const generated = active.provider === 'openai-compat' && active.editFormat === 'modelscopeAsync'
          ? await withGenerationTimeout(cloudTimeoutFor(current().cloudTimeoutMs, true), exec.signal, signal => editOpenAICompatibleImage({ ...editRequest, signal }))
          : await editOpenAICompatibleImage(editRequest)
        const output = editSize ?? 'auto'
        const value = await saveGenerated(ctx, generated, active.provider, active.model, active.provider === 'xai' ? (xaiExtraBody?.aspect_ratio ?? 'auto') : quality === undefined ? output : `${output}, quality=${quality}`, current(), exec, knownWorkspaceRoots, undefined, args.prompt, deliverables.note)
```

**依据 3 · 源码核查**：[src/deliverables.ts:76-84](https://github.com/shanliuling/dsh-image-gen/blob/1386e951c4b3a3cbb2aad7950470bea9107cfc4f/src/deliverables.ts#L76-L84)

本地登记时机

```text
  ctx.on('tools/result', (exec, result) => {
    const delivery = pending.get(exec as DeliverableExecution)
    pending.delete(exec as DeliverableExecution)
    if (delivery === undefined || result.isError) return
    try {
      delivery.session.append('deliverables/presented', { turn: delivery.turn, callId: delivery.callId, files: delivery.files })
    } catch (error) {
      logger.warn(`dsh-image-gen: failed to register image deliverables: ${error instanceof Error ? error.message : String(error)}`)
    }
```

#### 缺口

- 未实测画布、账单和实际输出
  **影响**：无法承诺成本或画质
  **进一步探讨**：用授权测试图检查像素和服务记录

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
