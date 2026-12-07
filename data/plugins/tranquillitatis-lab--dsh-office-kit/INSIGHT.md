# DSH Office Kit

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[2502288](https://github.com/Tranquillitatis-Lab/dsh-office-kit/tree/250228894576168007a1279a6c8a3a69955a969a)

<!-- BEGIN META -->
[![GitHub ★ 34](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=34&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Tranquillitatis-Lab/dsh-office-kit) [![npm 30d 10,895](https://img.shields.io/static/v1?label=npm+30d&message=10%2C895&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-office-kit) [![最新发布 2026-11-07](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-07&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-office-kit)
<!-- END META -->

> **功能**：在 DSH 预览中批注文档、把位置和修改要求带回会话，并通过文件技能处理输出副本。

> **亮点**：[Q01](#research-q01) 在文档预览、用户消息与文件工具之间保留可追回的批注引用。

> **主要限制**：[Q02](#research-q02) 需查看批注是否送出、模型改了哪一版及副本最终渲染。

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
  - [Q01 · 预览批注怎样携带文档位置和要求？](#detail-section-11)
  - [Q02 · 截图处理失败或会话提交失败后留下什么？](#detail-section-12)
  - [Q03 · 文档修改和渲染所需依赖如何确定？](#detail-section-13)
  - [Q04 · 怎样衡量批改比页码加文字更准确？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：编辑和校对本地 PDF 与办公文档的使用者。

在办公软件或 DSH 会话手工记录页码、选区说明与修改要求。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 预览批注 | 选区与修改要求 | 注意截图与版本 |
| 运行状态 | 检查依赖和渲染器 | 状态不等于编辑成功 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 兼容 DSH 文档预览 | 批注必要 | 定位与会话传入 | 手工写页码 |
| Python 与运行依赖 | 处理文件必要 | 执行文档脚本 | 只保留批注或手工编辑 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 标注 | 用户记录选区和修改目标 | 草稿确认后回查历史 |
| 验收 | 核对副本与预览 | 有误按页码人工处理 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 初次 | 本地 Python 和渲染环境 | 核对技能和文件副本 | 耗时未知 |
| 持续 | 文档和截图空间 | 确认授权与输出版式 | 各平台差异未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 交接 | 保留结构化批注和截图草稿 | 改稿正确率 |
| 产物 | 按格式组织文件技能 | 渲染保真 |

> **思考**：[Q02](#research-q02) 需查看批注是否送出、模型改了哪一版及副本最终渲染。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 在文档预览、用户消息与文件工具之间保留可追回的批注引用。

[Q02](#research-q02) 附件草稿加入失败时释放临时文件；提交失败后复查会话实际状态。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 需查看批注是否送出、模型改了哪一版及副本最终渲染。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 以公开短稿对照手工页码，验收所改位置和输出副本。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持标注输入和运行状态核查，修改准确率和跨平台渲染未测。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、package.json、src/client/annotation.ts、src/client/document-annotation.tsx、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包 v0.4.8 的标注、会话草稿、Office 运行环境及副本验收。未执行任何 Python 脚本或 DSH 浏览器操作。
- 下一步：用单份 PDF 或 DOCX 样稿验证会话历史、截图和修改结果。

**分析版本**

- **仓库**：[Tranquillitatis-Lab/dsh-office-kit](https://github.com/Tranquillitatis-Lab/dsh-office-kit)
- **版本号**：0.4.8（[固定提交 2502288](https://github.com/Tranquillitatis-Lab/dsh-office-kit/tree/250228894576168007a1279a6c8a3a69955a969a)）
- **版本日期**：2026-11-23（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 验证批注和输出位置对照是否减少漏改。

用单份 PDF 或 DOCX 样稿验证会话历史、截图和修改结果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 115 | 7112 | — | — | 58401 |
| .md | example | 1 | 86 | — | — | 430 |
| .js | source | 1 | 9 | 7 | 1 | — |
| .mjs | source | 1 | 453 | 379 | 43 | — |
| .tsx | source | 4 | 721 | 667 | 15 | — |
| .ts | source | 13 | 2078 | 1772 | 165 | — |
| .js | test | 2 | 15 | 3 | 13 | — |
| .ts | test | 9 | 1764 | 1580 | 52 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/Tranquillitatis-Lab/dsh-office-kit/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/Tranquillitatis-Lab/dsh-office-kit/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/Tranquillitatis-Lab/dsh-office-kit/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：怎样在 DSH 预览中准确批注文档，把选区和修改要求传回会话，并确保输出副本确实改好了？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 预览批注怎样携带文档位置和要求？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

编辑者选取有问题的原文或区域并写入要求。插件把校验后的批注序列化为普通用户消息中的结构片段，在历史中识别该片段。如果发送时输入框已有文字或附件，先合入草稿由用户继续编辑或确认；空草稿由这次主动点击发送。对比手工写页码，标注将要求与文档位置共同携带，仍需模型重新确认当前文件版本。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/annotation.ts:188-217](https://github.com/Tranquillitatis-Lab/dsh-office-kit/blob/250228894576168007a1279a6c8a3a69955a969a/src/client/annotation.ts#L188-L217)

以常规用户消息保存并解析批注。

<details>
<summary>查看原文（30行）</summary>

```text
/** Plain text in the normal user message is the durable source of truth; no new Session event. */
export function serializeAnnotations(items: readonly OfficeAnnotation[]): string {
  if (!items.length || items.length > ANNOTATION_MAX_ITEMS || !items.every(isAnnotation))
    throw new Error('annotation.invalid')
  const payload = JSON.stringify(items).replace(/</gu, '\\u003c')
  if (payload.length > ANNOTATION_MAX_PAYLOAD)
    throw new Error('annotation.tooLarge')
  return `${ANNOTATION_OPEN}\n${payload}\n${ANNOTATION_CLOSE}`
}

export const annotationRule: UserTextRule<'officeAnnotation'> = {
  id: ANNOTATION_NODE,
  order: 10,
  match(text, from) {
    for (let start = text.indexOf(ANNOTATION_OPEN, from); start >= 0; start = text.indexOf(ANNOTATION_OPEN, start + ANNOTATION_OPEN.length)) {
      const end = text.indexOf(ANNOTATION_CLOSE, start + ANNOTATION_OPEN.length)
      if (end < 0)
        return undefined
      const payload = text.slice(start + ANNOTATION_OPEN.length, end).trim()
      if (payload.length > ANNOTATION_MAX_PAYLOAD)
        continue
      try {
        const items: unknown = JSON.parse(payload)
        if (Array.isArray(items) && items.length > 0 && items.length <= ANNOTATION_MAX_ITEMS && items.every(isAnnotation))
          return { id: ANNOTATION_NODE, start, end: end + ANNOTATION_CLOSE.length, data: { items } }
      }
      catch { /* Invalid/foreign markers remain visible as ordinary text. */ }
    }
    return undefined
  },
```

</details>

**依据 2 · 源码核查**：[src/client/document-annotation.tsx:303-324](https://github.com/Tranquillitatis-Lab/dsh-office-kit/blob/250228894576168007a1279a6c8a3a69955a969a/src/client/document-annotation.tsx#L303-L324)

既有输入触发草稿保留，失败不清空批注。

<details>
<summary>查看原文（22行）</summary>

```text
  function send(): void {
    if (disabled)
      return
    try {
      const result = sendAnnotations({
        items,
        inputActions,
        intake,
        limits,
        existingImages: intake?.images(input.attachmentIds) ?? [],
        deferSubmit: !!input.draft.trim() || input.attachmentIds.length > 0,
      })
      setItems([])
      setSummaryDismissed(false)
      setActive(false)
      dismiss()
      setError(result === 'draft' ? t('annotation.draftReady') : '')
    }
    catch (error) {
      const key = error instanceof Error ? error.message : 'annotation.sendFailed'
      setError(t(key.startsWith('annotation.') ? key : 'annotation.sendFailed'))
    }
```

</details>

#### 缺口

- 未跑不同格式、页和表格选区。
  **影响**：不能从固定源码断言定位准确。
  **进一步探讨**：用公开 PDF 与 DOCX 分别核对引用位置。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 截图处理失败或会话提交失败后留下什么？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

添加前先检查宿主附件入口及格式、单张、总量限额。创建的截图草稿如果添加附件或插入文本失败，会释放相应临时附件；批注界面失败后保留待修提示。使用者应区分暂存批注、已经合入输入框和已发送消息。截图可能向会话暴露更多选区内容，应在确认发送前核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/annotation.ts:220-249](https://github.com/Tranquillitatis-Lab/dsh-office-kit/blob/250228894576168007a1279a6c8a3a69955a969a/src/client/annotation.ts#L220-L249)

附件验证、插入失败清理及草稿留存。

<details>
<summary>查看原文（30行）</summary>

```text
/** Prepare one synchronous input transaction; admitted or restored drafts belong to the composer. */
export function sendAnnotations({ items, inputActions, intake, limits, existingImages, deferSubmit }: AnnotationSendInput): 'sent' | 'draft' {
  const text = serializeAnnotations(items.map(item => item.annotation))
  const files = items.flatMap(item => item.file ? [item.file] : [])
  if (files.length && !intake)
    throw new Error('annotation.intakeUnavailable')
  if (files.length && limits) {
    if (files.some(file => !limits.mediaTypes.includes(file.type) || file.size > limits.maxImageBytes)
      || existingImages.length + files.length > limits.maxImagesPerMessage
      || [...existingImages, ...files].reduce((sum, file) => sum + file.size, 0) > limits.maxMessageImageBytes) {
      throw new Error('annotation.imageLimit')
    }
  }
  const span = inputActions.captureInsertion()
  const drafts = files.length ? intake!.create(files) : []
  if (drafts.length && !inputActions.addAttachments(drafts.map(item => item.id))) {
    intake!.release(drafts)
    throw new Error('annotation.sendFailed')
  }
  if (!inputActions.insertText(`\n${text}\n`, { ...span, start: span.end })) {
    for (const draft of drafts)
      inputActions.removeAttachment(draft.id)
    intake?.release(drafts)
    throw new Error('annotation.sendFailed')
  }
  try {
    inputActions.persistDraft()
    if (deferSubmit)
      return 'draft'
    inputActions.submit()
```

</details>

**依据 2 · 源码核查**：[src/client/document-annotation.tsx:303-324](https://github.com/Tranquillitatis-Lab/dsh-office-kit/blob/250228894576168007a1279a6c8a3a69955a969a/src/client/document-annotation.tsx#L303-L324)

区分送出、草稿和错误提示。

<details>
<summary>查看原文（22行）</summary>

```text
  function send(): void {
    if (disabled)
      return
    try {
      const result = sendAnnotations({
        items,
        inputActions,
        intake,
        limits,
        existingImages: intake?.images(input.attachmentIds) ?? [],
        deferSubmit: !!input.draft.trim() || input.attachmentIds.length > 0,
      })
      setItems([])
      setSummaryDismissed(false)
      setActive(false)
      dismiss()
      setError(result === 'draft' ? t('annotation.draftReady') : '')
    }
    catch (error) {
      const key = error instanceof Error ? error.message : 'annotation.sendFailed'
      setError(t(key.startsWith('annotation.') ? key : 'annotation.sendFailed'))
    }
```

</details>

#### 缺口

- 未验证发送中断后附件草稿和预览刷新。
  **影响**：不能声称恢复跨刷新有效。
  **进一步探讨**：用离线样稿触发超限及已有草稿路径，逐项检查实际历史。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 文档修改和渲染所需依赖如何确定？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

宿主注册存在的技能，读取技能时核对 Python 与依赖路径。环境不完整时在技能正文说明状态，并由状态工具主动复查，避免误用已消失的缓存运行环境。预览里的批注成功只表示消息输入处理；模型修改还取决于对应脚本、读取权限和渲染结果。作者说明 LibreOffice Kit 用于渲染校验，套件不等价于网络版文档。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:146-179](https://github.com/Tranquillitatis-Lab/dsh-office-kit/blob/250228894576168007a1279a6c8a3a69955a969a/src/index.ts#L146-L179)

动态确认 Python，状态检查不复用失效缓存。

<details>
<summary>查看原文（34行）</summary>

```text
        raw = await readFile(path, { encoding: 'utf8', signal: options.signal })
      }
      catch {
        return undefined
      }
      const parsed = parseSkill(raw, path)
      const runtime = await ensureRuntime(paths.configFile)
      const kitCli = resolveKitCli()
      const pythonLine = runtime.state === 'ok' && runtime.python != null
        ? `\n\n## Office runtime\n\nVerified absolute paths. Use them for every helper command; quote paths that contain spaces.\n\n- \`python\` runs all helper scripts, \`cli\` is the Office helper CLI.\n- \`skill\` is this skill's directory: its scripts live under \`<skill>/scripts/\`.\n- \`shared\` holds the cross-format notes and shared scripts.\n- \`renderer\` is the DSH LibreOffice kit; the helper finds it itself, so never pass it.\n\n\`\`\`json\n${JSON.stringify({ python: runtime.python.path, cli: paths.cli, skill: dirname(path).split('\\').join('/'), shared: join(paths.skillsDir, 'shared').split('\\').join('/'), version: runtime.python.version, ...(kitCli == null ? {} : { renderer: { kind: 'libreoffice-kit', cli: kitCli } }) }, null, 2)}\n\`\`\``
        : `\n\n## Office runtime\n\nNo working Python runtime is available: ${runtimeReason(runtime)}. Do not run helper commands or claim success. Tell the user to run \`${runtime.remedy}\`, then call \`office_status\` again.`
      const { rank: _rank, locator: _locator, ...summary } = candidate
      return {
        ...summary,
        description: parsed.description,
        content: parsed.content + pythonLine,
      }
    },
  }

  ctx.effect(() => ctx.skills.registerProvider(() => provider), 'office-suite: skills')

  ctx.effect(() => ctx.tools.register(defineTool({
    name: 'office_status',
    description: 'Report the Office runtime state: compatible Python, installed Python packages, helper CLI path, and document renderers (the DSH LibreOffice kit). Call this before Office file work.',
    parameters: {},
    output: {
      schema: { type: 'string' },
      render: (_args, value) => [{ type: 'text', text: value }],
    },
    timeoutMs: 600_000,
    async execute() {
      // An explicit status check must never report a cached runtime that has since disappeared.
      const runtime = await ensureRuntime(paths.configFile, true)
```

</details>

**依据 2 · 作者声明**：[README.md:34-40](https://github.com/Tranquillitatis-Lab/dsh-office-kit/blob/250228894576168007a1279a6c8a3a69955a969a/README.md#L34-L40)

作者声明各格式技能及渲染环境。

```text
- 📝 **Word**：`/documents` 创建、读取和编辑 DOCX，支持表格、图片、公式与页眉页脚。
- 📄 **PDF**：`/pdf` 创建、读取和编辑 PDF，支持合并、旋转、删页与元数据。
- 📽️ **演示文稿**：`/presentations` 创建、读取和编辑 PPTX，支持项目符号、表格、图表与图片。
- 📊 **电子表格**：`/spreadsheets` 创建、读取和编辑 XLSX，支持公式、样式、图表、冻结窗格与重算。
- 🖍️ **侧边栏标注**：在 PDF、DOC/DOCX、PPTX、XLSX 预览中吸附段落或框选区域，批量提交修改要求。
- 🔗 **会话引用**：通过 Chip 调用文档技能；注释链接可悬停查看文件名与要求，PDF 标注附选区截图。
- 🖼️ **渲染校验**：DOCX/PPTX/XLSX 经 DSH 自带的 LibreOffice Kit（Windows/macOS 原生引擎，Linux 走 WASM）
```

**依据 3 · 作者声明**：[README.md:75-80](https://github.com/Tranquillitatis-Lab/dsh-office-kit/blob/250228894576168007a1279a6c8a3a69955a969a/README.md#L75-L80)

作者限定本地和标注能力。

```text
## 📚 配置与限制

- **Python**：`DSH_OFFICE_PYTHON` 可指定解释器。
- **标注范围**：仅 PDF、DOC/DOCX；扫描 PDF 可框选截图，不提供 OCR。
- **本地文件**：不支持 Google Docs / Slides / Sheets 或远程编辑。
- **完整清单**：[能力与未支持项](<CAPABILITY.md>)。
```

#### 缺口

- 未验证各平台渲染和手工修复安装耗时。
  **影响**：不能推断版式保真。
  **进一步探讨**：在目标宿主检查运行时和输出副本。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样衡量批改比页码加文字更准确？

**研究主题**：采用判断、新假设与验证

#### 完整回答

用同一份公开短稿安排三处有明确答案的修改，分别用手填页码和预览标注。要求保留原档，保存副本后逐项核对原文锚点、修改内容、格式和回读渲染。建议把每条批注对应的输出位置与未解决原因并排展示，用对照检验能否减少人工追踪。若会话定位与当前文件不一致，就退回手填引用。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/annotation.ts:188-217](https://github.com/Tranquillitatis-Lab/dsh-office-kit/blob/250228894576168007a1279a6c8a3a69955a969a/src/client/annotation.ts#L188-L217)

批注可从已发送消息追回核对。

<details>
<summary>查看原文（30行）</summary>

```text
/** Plain text in the normal user message is the durable source of truth; no new Session event. */
export function serializeAnnotations(items: readonly OfficeAnnotation[]): string {
  if (!items.length || items.length > ANNOTATION_MAX_ITEMS || !items.every(isAnnotation))
    throw new Error('annotation.invalid')
  const payload = JSON.stringify(items).replace(/</gu, '\\u003c')
  if (payload.length > ANNOTATION_MAX_PAYLOAD)
    throw new Error('annotation.tooLarge')
  return `${ANNOTATION_OPEN}\n${payload}\n${ANNOTATION_CLOSE}`
}

export const annotationRule: UserTextRule<'officeAnnotation'> = {
  id: ANNOTATION_NODE,
  order: 10,
  match(text, from) {
    for (let start = text.indexOf(ANNOTATION_OPEN, from); start >= 0; start = text.indexOf(ANNOTATION_OPEN, start + ANNOTATION_OPEN.length)) {
      const end = text.indexOf(ANNOTATION_CLOSE, start + ANNOTATION_OPEN.length)
      if (end < 0)
        return undefined
      const payload = text.slice(start + ANNOTATION_OPEN.length, end).trim()
      if (payload.length > ANNOTATION_MAX_PAYLOAD)
        continue
      try {
        const items: unknown = JSON.parse(payload)
        if (Array.isArray(items) && items.length > 0 && items.length <= ANNOTATION_MAX_ITEMS && items.every(isAnnotation))
          return { id: ANNOTATION_NODE, start, end: end + ANNOTATION_CLOSE.length, data: { items } }
      }
      catch { /* Invalid/foreign markers remain visible as ordinary text. */ }
    }
    return undefined
  },
```

</details>

**依据 2 · 源码核查**：[src/index.ts:166-179](https://github.com/Tranquillitatis-Lab/dsh-office-kit/blob/250228894576168007a1279a6c8a3a69955a969a/src/index.ts#L166-L179)

检查运行环境，适用于先验审查。

<details>
<summary>查看原文（14行）</summary>

```text
  ctx.effect(() => ctx.skills.registerProvider(() => provider), 'office-suite: skills')

  ctx.effect(() => ctx.tools.register(defineTool({
    name: 'office_status',
    description: 'Report the Office runtime state: compatible Python, installed Python packages, helper CLI path, and document renderers (the DSH LibreOffice kit). Call this before Office file work.',
    parameters: {},
    output: {
      schema: { type: 'string' },
      render: (_args, value) => [{ type: 'text', text: value }],
    },
    timeoutMs: 600_000,
    async execute() {
      // An explicit status check must never report a cached runtime that has since disappeared.
      const runtime = await ensureRuntime(paths.configFile, true)
```

</details>

#### 缺口

- 没有编辑完成率、定位错误和渲染对照。
  **影响**：建议限于局部低风险任务。
  **进一步探讨**：同稿、同模型、同评审要求测耗时及遗漏。

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)
