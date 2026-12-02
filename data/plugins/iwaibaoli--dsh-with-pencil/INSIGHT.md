# DSH with Pencil

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[4a8f42f](https://github.com/IWAIBAOLI/dsh-with-pencil/tree/4a8f42f8a15d7caa298239d334871e02a4ec153b)

<!-- BEGIN META -->
[![GitHub ★ 24](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=24&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/IWAIBAOLI/dsh-with-pencil) [![npm 30d 940](https://img.shields.io/static/v1?label=npm+30d&message=940&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-with-pencil) [![最新发布 2026-11-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-with-pencil)
<!-- END META -->

> **功能**：在 DSH 会话连接本地 Pencil 工作区画布和模型工具。

> **亮点**：活动画布选区可随同会话传到提示，文件仍可在宿主上核查，见 [Q01](#research-q01)。

> **主要限制**：文件归属与保存冲突有检查，实际账户授权、引擎隔离与截图的模型去向仍须核实，见 [Q02](#research-q02)、[Q03](#research-q03)。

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
  - [Q01 · 同一会话如何少重复解释选中区域？](#detail-section-11)
  - [Q02 · 工作区与画布切换怎样保护已有文件？](#detail-section-12)
  - [Q03 · 截图回执依赖哪些服务，如何传给模型？](#detail-section-13)
  - [Q04 · 试用、交接和退出怎样衡量？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护一个现有 .pen 原型，需要把当前选区和设计修改与设计说明放在同一会话。

在 Pencil 手工编辑并用截图和路径把选区反馈给 DSH。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 编辑 | 维护 .pen 原稿 | 需实际引擎与权限 | 
 | 截图 | 模型辅助核对设计 | 依赖图片能力与附件 | 
 | 交接 | 浏览器与会话互操作 | 保存冲突需人工核对 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 匹配 DSH 与 subprocess、sandboxPolicy、Web 服务 | 必需 | 运行工具和画布 | 部分功能不挂载 | 
 | 本地 Pencil 引擎及编辑器资源 | 必需 | 打开 .pen 与渲染 | 打开失败 | 
 | 声明支持图片的模型和附件服务 | 截图 | 向会话交付视觉内容 | 截图能力受限 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 准备 | 打开一个无敏感副本 | 已知画布文件和选区 | 
 | 修改 | 在受控会话核对一个样式 | 回读并由人工确认 | 
 | 退出 | 解除会话并保留源文件 | 另核历史附件与其他存档 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 本地引擎与 Web 组合 | 核对版本匹配 | 真实环境兼容未知 | 
 | 持续 | 图片与模型上下文 | 检查跨画布交接与输出 | 额外耗时未知 | 
 | 退出 | 独立备份 | 人工确认冲突与文件 | 历史附件另行管理 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 协作 | 会话选区和 Pencil 文件共同定位 | 是否少做手工定位 | 
 | 冲突 | 保存时有本地文件变化拒绝 | 跨进程同步实际效果 | 
 | 截图 | 通过宿主附件交付 | 外部模型留存 |

> **思考**：文件归属与保存冲突有检查，实际账户授权、引擎隔离与截图的模型去向仍须核实，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：活动画布选区可随同会话传到提示，文件仍可在宿主上核查，见 [Q01](#research-q01)。

将浏览器编辑绑定到真实会话，分别处理头部无浏览器引擎与交接保存。

<a id="detail-section-5"></a>

### 1.4 主要限制

文件归属与保存冲突有检查，实际账户授权、引擎隔离与截图的模型去向仍须核实，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

只在可回退的测试 .pen 文件试少量样式。[Q04](#research-q04) 如果不能明确当前活动文件或截图范围，则回独立 Pencil。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认宿主与引擎、选区和截图路径，未测试实际引擎、账户与界面。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、lib/canvas-host.js、lib/headless-runtime.js、lib/index.js、lib/model-tools.js、lib/workspace-path.js、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只研究固定安装、编辑保护、会话选区、截图和退出，不运行代码。
- 下一步：用非敏感副本在获授权宿主测试画布交接、冲突拒绝和附件去向。

**分析版本**

- **仓库**：[IWAIBAOLI/dsh-with-pencil](https://github.com/IWAIBAOLI/dsh-with-pencil)
- **版本号**：0.8.0（[固定提交 4a8f42f](https://github.com/IWAIBAOLI/dsh-with-pencil/tree/4a8f42f8a15d7caa298239d334871e02a4ec153b)）
- **版本日期**：2026-11-04（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

比较同一原型的选区定位成功率、保存形态和视觉核对工时，见 [Q04](#research-q04)。

用非敏感副本在获授权宿主测试画布交接、冲突拒绝和附件去向。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 7 | 1097 | — | — | 12078 |
| .js | source | 17 | 4334 | 3959 | 227 | — |
| .cjs | source | 6 | 707 | 628 | 26 | — |
| .cjs | test | 1 | 30 | 27 | 0 | — |
| .mjs | test | 10 | 1492 | 1369 | 25 | — |
| .mjs | example | 2 | 18 | 16 | 1 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/IWAIBAOLI/dsh-with-pencil/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：设计维护者能否在同一会话对可编辑画布进行有限迭代，并保留可检查的交接？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 同一会话如何少重复解释选中区域？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

负责原型的人先在工作区的副本选定节点。实际选区投影只有同会话、文件相符且编辑器最近在线时才请求，解析成功后保留相对文件和不多于 30 个区内节点，用于组装下一条模型提示。相比反复截图与解释选择，这更利于定位；选区失效时应显式核对文件。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:75-87](https://github.com/IWAIBAOLI/dsh-with-pencil/blob/4a8f42f8a15d7caa298239d334871e02a4ec153b/lib/index.js#L75-L87)

选区纳入组装。

<details>
<summary>查看原文（13行）</summary>

```text
    const headless = createHeadlessRuntime({ ctx, sub, penBin, mcpBin, baseEnv, workspaceForExec })
    const sessionImages = createSessionImages()
    const toolCount = registerModelTools({ ctx, attachments, llm, sessionImages, headless, workspaceForExec, vision })
    const canvasHost = registerCanvasHost({ ctx, sub, mcpBin, headless })
    if (canvasHost && typeof ctx.on === 'function') {
      ctx.on('system-prompt/assemble', async (assembly, context, next) => {
        const selection = await canvasHost.selectionContext(context && context.agent, context && context.signal)
        if (selection) {
          if (!Array.isArray(assembly.contexts)) assembly.contexts = []
          assembly.contexts.push({ name: 'pen-dev:selection', text: selection, interpolate: false })
        }
        return next()
      })
```

</details>

**依据 2 · 源码核查**：[lib/canvas-host.js:1026-1049](https://github.com/IWAIBAOLI/dsh-with-pencil/blob/4a8f42f8a15d7caa298239d334871e02a4ec153b/lib/canvas-host.js#L1026-L1049)

绑定状态、时效与项目路径。

<details>
<summary>查看原文（24行）</summary>

```text
  async function selectionContext(agent, signal) {
    const sessionId = String(agent && agent.session && agent.session.id || '')
    const key = bindingsBySession.get(sessionId)
    const binding = key ? bindings.get(key) : undefined
    if (!binding || !binding.initialized || binding.loadedFile !== binding.currentFile || Date.now() - binding.lastSeen > 30000) return ''
    const selectedFile = binding.currentFile
    try {
      const response = await transport.request(binding, 'get-editor-state', { include_schema: false }, 3000, signal)
      if (binding.currentFile !== selectedFile || binding.loadedFile !== selectedFile || response && response.success === false) return ''
      const result = response && Object.prototype.hasOwnProperty.call(response, 'result') ? response.result : response
      const message = String(result && result.message || '')
      const selected = /## Selected Elements:\s*\n([\s\S]*?)(?:\n\n#{1,6}\s|$)/.exec(message)
      if (!selected || !selected[1].trim()) return ''
      const lines = selected[1].split('\n').filter((line) => /^- `[^`]+`/.test(line.trim())).slice(0, 30)
      if (!lines.length) return ''
      const relativeFile = path.relative(binding.workspace, selectedFile).split(path.sep).join('/')
      return [
        'Current pen.dev canvas selection for this Harness conversation:',
        '- Active file: `' + relativeFile + '`',
        ...lines,
        'When the user refers to “this”, “这些” or the current selection, use these node IDs unless they explicitly name another target.',
      ].join('\n')
    } catch (error) {
      return ''
```

</details>

#### 缺口

- 真实编辑回合定位准确率未知
  **影响**：无法证明足以替代人工解释
  **进一步探讨**：比对人工标注和宿主选区

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 工作区与画布切换怎样保护已有文件？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

浏览器绑定以宿主活会话的工作目录为准，会话缺失或目录不符会拒绝。写入前检查编辑器和当前文档版本，已知磁盘冲突时停止。路径还按工作区做词法和已存在前缀的真实路径核对；这是插件路径检查，宿主权限和并发都需要实际验收。引擎交接先释放当前会话无头引擎，失败时浏览器端不会正常绑定。

#### 证据与依据

**依据 1 · 源码核查**：[lib/canvas-host.js:82-98](https://github.com/IWAIBAOLI/dsh-with-pencil/blob/4a8f42f8a15d7caa298239d334871e02a4ec153b/lib/canvas-host.js#L82-L98)

保存就绪、冲突及原子写。

<details>
<summary>查看原文（17行）</summary>

```text
  async function saveCanvas(binding, options = {}) {
    if (!binding.initialized || binding.loadedFile !== binding.currentFile || binding.editorRevision !== getSessionDocument(binding.sessionId)?.revision) {
      throw new Error('canvas document is not ready to save')
    }
    if (binding.conflict) throw new Error('the .pen file changed on disk; resolve the canvas conflict before saving')
    const target = options.target || binding.currentFile
    if (target !== binding.currentFile) {
      // Ask the official serializer to rebase every resource (images, fonts,
      // libraries, scripts, shaders) for the destination. Copying JSON written
      // relative to the old file breaks those URLs when the editor reopens it.
      try {
        const content = await transport.request(binding, 'save', { uri: pathToFileURL(target).toString() }, 20000)
        validateDocument(content)
        if (options.exclusive) await writeFileAtomicNew(target, content)
        else await writeFileAtomic(target, content)
        binding.saveError = null
        return inspectCanvasFile(target)
```

</details>

**依据 2 · 源码核查**：[lib/canvas-host.js:283-316](https://github.com/IWAIBAOLI/dsh-with-pencil/blob/4a8f42f8a15d7caa298239d334871e02a4ec153b/lib/canvas-host.js#L283-L316)

会话绑定、目录及交接。

<details>
<summary>查看原文（34行）</summary>

```text
  async function handleBind(req, res) {
    let body
    try { body = await readBody(req) }
    catch (err) { res.writeHead(400); res.end('bad json'); return }
    const sessionId = String(body.sessionId || '')
    if (!sessionId) { res.writeHead(400); res.end('sessionId is required'); return }
    const live = ctx.sessions && typeof ctx.sessions.get === 'function' ? ctx.sessions.get(sessionId) : undefined
    const liveCwd = live && live.header && live.header.cwd ? path.resolve(String(live.header.cwd)) : undefined
    const requestedCwd = body.workspace ? path.resolve(String(body.workspace)) : undefined
    if (!liveCwd) {
      res.writeHead(404); res.end('conversation is not available'); return
    }
    if (requestedCwd && liveCwd !== requestedCwd) {
      res.writeHead(409); res.end('workspace does not match the conversation'); return
    }
    try { await editorAssets.preflight() }
    catch (error) {
      res.writeHead(503)
      res.end('pen.dev editor is unavailable: ' + (error && error.message ? error.message : String(error)))
      return
    }
    const workspace = liveCwd
    try { await headless.releaseSession(sessionId) }
    catch (err) { res.writeHead(409); res.end('failed to hand off headless document: ' + err.message); return }
    const existingKey = bindingsBySession.get(sessionId)
    const existing = existingKey ? bindings.get(existingKey) : undefined
    if (existing) {
      res.writeHead(200, { 'Content-Type': 'application/json' })
      res.end(JSON.stringify({ binding: existing.key, workspace: existing.workspace, file: existing.currentFile }))
      return
    }
    const key = randomUUID()
    let currentFile
    try { currentFile = resolveWorkspacePath(workspace, getSessionFile(sessionId) || defaultFile(workspace), { extension: '.pen' }) }
```

</details>

**依据 3 · 源码核查**：[lib/workspace-path.js:27-50](https://github.com/IWAIBAOLI/dsh-with-pencil/blob/4a8f42f8a15d7caa298239d334871e02a4ec153b/lib/workspace-path.js#L27-L50)

词法与真实路径检查。

<details>
<summary>查看原文（24行）</summary>

```text
export function resolveWorkspacePath(workspace, input, options = {}) {
  const workspaceText = String(workspace || '').trim()
  if (!workspaceText || !path.isAbsolute(workspaceText)) throw new Error('conversation workspace must be an absolute path')
  const root = path.resolve(workspaceText)

  const raw = String(input || '')
  if (!raw) throw new Error(options.label ? options.label + ' is required' : 'path is required')
  const target = path.resolve(root, raw)
  if (!isInside(root, target)) throw new Error('path escapes the bound session workspace')

  let realRoot
  let realAncestor
  try {
    realRoot = fs.realpathSync.native(root)
    realAncestor = fs.realpathSync.native(nearestExistingAncestor(target))
  } catch (error) {
    throw new Error('workspace path cannot be resolved: ' + (error && error.message ? error.message : String(error)))
  }
  if (!isInside(realRoot, realAncestor)) throw new Error('path escapes the bound session workspace through a symlink')

  if (options.extension && path.extname(target).toLowerCase() !== String(options.extension).toLowerCase()) {
    throw new Error((options.label || 'path') + ' must end in ' + options.extension)
  }
  return target
```

</details>

#### 缺口

- 并发与真实宿主权限未验
  **影响**：保留独立源文件
  **进一步探讨**：在隔离会话试保存冲突和交接

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 截图回执依赖哪些服务，如何传给模型？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

截图路径先解析当前模型路由并确认有图片输入能力，文本转换策略仍要求该能力。图像数据被保存到宿主附件，转换策略可增加视觉检视指令。没有附件服务时保留其它结果字段。是否送外部、历史附件保留和宿主账户可见性取决于部署。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:43-70](https://github.com/IWAIBAOLI/dsh-with-pencil/blob/4a8f42f8a15d7caa298239d334871e02a4ec153b/package.json#L43-L70)

Node、Web、Pencil CLI 和宿主版本范围。

<details>
<summary>查看原文（28行）</summary>

```text
  "engines": {
    "node": "^22.19.0 || >=24.0.0"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-client-ui-sidebar-right",
        "@deepseek-ai/dsh-client-ui-plugin-manager"
      ]
    }
  },
  "dependencies": {
    "@pen.dev/cli": "0.3.0",
    "@deepseek-ai/schemastery": "~3.18.4"
  },
  "peerDependencies": {
    "@deepseek-ai/dsh-client-locale": "0.2.1-rc.5",
    "@deepseek-ai/dsh-client-ui-conversation": "0.2.1-rc.5",
    "@deepseek-ai/dsh-client-ui-sidebar-right": "0.2.1-rc.5",
    "@deepseek-ai/dsh-client-ui-plugin-manager": "0.2.1-rc.5",
    "@deepseek-ai/dsh-tools": "0.2.1-rc.5",
    "react": "^18.2.0"
```

</details>

**依据 2 · 源码核查**：[lib/model-tools.js:31-61](https://github.com/IWAIBAOLI/dsh-with-pencil/blob/4a8f42f8a15d7caa298239d334871e02a4ec153b/lib/model-tools.js#L31-L61)

模型检查和附件物化。

<details>
<summary>查看原文（31行）</summary>

```text
  async function resolveScreenshotMode(exec) {
    const routed = exec.agent?.session?.requestHeader?.()?.config
    const provider = routed?.provider ?? exec.agent?.options?.provider
    const model = routed?.model ?? exec.agent?.options?.model
    if (!provider || !model || typeof llm?.resolveModelInfo !== 'function') {
      throw new Error('Pencil screenshot cannot resolve the active model route; configure the Harness LLM service and select a model')
    }
    const active = await llm.resolveModelInfo(provider, model, exec.signal)
    if (!active.inputModalities?.includes('image')) {
      throw new Error(`Pencil screenshot requires image input, but model "${model}" does not declare it; select an image-capable model or a vision-translation wrapper route`)
    }
    return vision.mode
  }

  async function materializeToolResult(value, toolName, screenshotMode) {
    if (!value || !value.imageData) return value
    const { imageData, imageMediaType, ...rest } = value
    if (!attachments || typeof attachments.saveImage !== 'function') return rest
    const mediaType = String(imageMediaType || 'image/png')
    const extension = mediaType === 'image/jpeg' ? 'jpg' : mediaType === 'image/webp' ? 'webp' : 'png'
    const image = await attachments.saveImage({
      data: Buffer.from(String(imageData), 'base64'),
      mediaType,
      name: toolName + '.' + extension,
    })
    // Translation wrappers need the visual-fidelity hint; native vision models
    // see the screenshot directly. Use the mode resolved for this tool call.
    const withInstruction = toolName === 'pencil_mcp_get_screenshot' && screenshotMode === 'text'
      ? { ...image, instruction: VISUAL_FIDELITY_INSTRUCTION }
      : image
    return { ...rest, image: withInstruction }
```

</details>

**依据 3 · 源码核查**：[lib/index.js:56-62](https://github.com/IWAIBAOLI/dsh-with-pencil/blob/4a8f42f8a15d7caa298239d334871e02a4ec153b/lib/index.js#L56-L62)

宿主服务缺失行为。

```text
    const sub = ctx.get('subprocess')
    const policy = ctx.get('sandboxPolicy')
    const attachments = ctx.get('attachments')
    const llm = ctx.get('llm')
    if (sub === undefined) {
      console.warn('[dsh-with-pencil] subprocess service unavailable; Pencil integration disabled')
      return
```

#### 缺口

- 实际附件的访问与留存未知
  **影响**：不应带敏感设计进行初次验证
  **进一步探讨**：用无敏感文件核对谁看得到附件

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 试用、交接和退出怎样衡量？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

用能回退的自有 .pen 文件，从当前选区做一个可人工核对的改动，随后关闭并重新打开；同传统 Pencil 流程对照定位时间、原稿保存与一致性。session disposed 清会话选区关联和引擎状态，已发送图像不能推定随之删除。若文档切换或渲染边界失效回人工。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:107-115](https://github.com/IWAIBAOLI/dsh-with-pencil/blob/4a8f42f8a15d7caa298239d334871e02a4ec153b/lib/index.js#L107-L115)

会话释放与文件状态清理。

```text
      ctx.on('session/disposed', async (session) => {
        sessionImages.clear(session)
        const sessionId = session && session.id
        try {
          canvasHost?.releaseSession(sessionId)
          await headless.releaseSession(sessionId)
        } finally {
          clearSessionFile(sessionId)
        }
```

**依据 2 · 源码核查**：[lib/headless-runtime.js:376-393](https://github.com/IWAIBAOLI/dsh-with-pencil/blob/4a8f42f8a15d7caa298239d334871e02a4ec153b/lib/headless-runtime.js#L376-L393)

串行等待释放及插件清理。

<details>
<summary>查看原文（18行）</summary>

```text
  async function releaseSessionNow(sessionId) {
    const engine = engines.get(String(sessionId || ''))
    // Releasing an engine is a renderer handoff, not a document switch.
    // The conversation's current file must survive opening/closing its canvas.
    if (!engine) return
    await stopEngine(engine)
    engines.delete(engine.key)
  }
  function releaseSession(sessionId) {
    // Binding a browser canvas hands the document off from headless mode.
    // Wait for an in-flight MCP edit/save before terminating that engine.
    return serializeHeadless(() => releaseSessionNow(sessionId))
  }

  ctx.effect(() => () => {
    for (const engine of engines.values()) void stopEngine(engine)
    engines.clear()
  })
```

</details>

**依据 3 · 源码核查**：[lib/canvas-host.js:82-98](https://github.com/IWAIBAOLI/dsh-with-pencil/blob/4a8f42f8a15d7caa298239d334871e02a4ec153b/lib/canvas-host.js#L82-L98)

保存与冲突。

<details>
<summary>查看原文（17行）</summary>

```text
  async function saveCanvas(binding, options = {}) {
    if (!binding.initialized || binding.loadedFile !== binding.currentFile || binding.editorRevision !== getSessionDocument(binding.sessionId)?.revision) {
      throw new Error('canvas document is not ready to save')
    }
    if (binding.conflict) throw new Error('the .pen file changed on disk; resolve the canvas conflict before saving')
    const target = options.target || binding.currentFile
    if (target !== binding.currentFile) {
      // Ask the official serializer to rebase every resource (images, fonts,
      // libraries, scripts, shaders) for the destination. Copying JSON written
      // relative to the old file breaks those URLs when the editor reopens it.
      try {
        const content = await transport.request(binding, 'save', { uri: pathToFileURL(target).toString() }, 20000)
        validateDocument(content)
        if (options.exclusive) await writeFileAtomicNew(target, content)
        else await writeFileAtomic(target, content)
        binding.saveError = null
        return inspectCanvasFile(target)
```

</details>

#### 缺口

- 真实切换、资源量和退出未执行
  **影响**：只支持有限试用
  **进一步探讨**：给两个测试副本加可区分标记核对文件

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
