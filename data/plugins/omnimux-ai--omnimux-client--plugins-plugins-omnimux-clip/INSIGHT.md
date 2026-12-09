# OmniMux Clip

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[291573a](https://github.com/omnimux-ai/omnimux-client/tree/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-clip)

<!-- BEGIN META -->
[![GitHub ★ 177](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=177&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omnimux-ai/omnimux-client) [![npm 30d 608](https://img.shields.io/static/v1?label=npm+30d&message=608&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/omnimux-clip) [![最新发布 2026-11-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/omnimux-clip)
<!-- END META -->

> **功能**：在 DSH 画布或侧栏剪辑视频，让 Agent 参与时间轴编辑并核对导出。

> **亮点**：同一个工作区可接入 Agent 批次、工程版本及独立的文件和画布回执，减少跨界面反复说明目标。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

> **主要限制**：本地草稿、Host 确认、MP4 落盘和画布回写是不同结果。版本冲突或部分成功都要按各自回执处理。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 编辑工作区与宿主工具如何接上同一工程？](#detail-section-11)
  - [Q02 · 可见编辑与保存工程编辑如何避免状态分叉？](#detail-section-12)
  - [Q03 · 授权素材与画布导出分别怎样验收？](#detail-section-13)
  - [Q04 · 什么时候值得试用并如何衡量成本？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在 OmniMux 画布剪短片，需要交给 Agent 粗编再由人验收的创作者。

用独立编辑器剪辑，再手工把素材、选段、版本和结果交给 Agent。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 剪辑编辑 | 预演和提交整批时间轴动作 | 可见窗口与无头保存有不同条件 |
| 本地草稿与 Host 同步 | 在中断后核对工程进度 | 冲突时先保留草稿 |
| 媒体导入 | 处理工作区或受管素材 | 受会话与媒体服务授权约束 |
| 导出 | 保存成片，按需回写画布 | 需要显式确认并分别检查两种回执 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 与构建后客户端 | 可见编辑需要 | 启动侧栏和画布编辑器 | 退回 Host 能支持的查询 |
| 合法可读素材及服务 | 编辑需要 | 加载受管素材 | 拒绝或提示失败 |
| 可用浏览器编解码器／后处理工具 | 按导出模式 | 生成成片 | 检查运行环境并回独立剪辑器 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 操作者新建测试工程 | 可核对工程身份 |
| 编辑 | Agent 用新鲜修订预演，人核对发布 | 两层保存结果可回读 |
| 导出 | 用户明确同意后核对成片 | 文件可播放且与目标画布一致 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主与浏览器、素材存储 | 确认客户端和素材权限 | 未测成本 |
| 持续 | 预览与编码资源及落盘空间 | 核对版本、选段和成片 | 用量未知 |
| 恢复 | 本地草稿和文件副本 | 处理冲突和画布重试 | 耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 同工程协作 | 有真实命令与修订门控 | 交接效率 |
| 恢复 | 本地与 Host 各有状态 | 冲突实际恢复时间 |
| 成片 | 文件与画布按任务返回 | 成片质量和后处理成本 |

> **思考**：本地草稿、Host 确认、MP4 落盘和画布回写是不同结果。版本冲突或部分成功都要按各自回执处理。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：同一个工作区可接入 Agent 批次、工程版本及独立的文件和画布回执，减少跨界面反复说明目标。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

实时租约把同一工程的窗口和保存路径分开。导出文件和画布回执可单独观察，失败恢复仍需逐层核对。

<a id="detail-section-5"></a>

### 1.4 主要限制

本地草稿、Host 确认、MP4 落盘和画布回写是不同结果。版本冲突或部分成功都要按各自回执处理。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

仅用自有短媒体与独立测试工程。先验证一次预演和保存，再核对实际可播放成片与画布，出现身份不明或冲突未解时回普通剪辑。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认实时与无头路由、两层保存与导出回执。实际编解码、宿主与工作流收益未验证。

- 已检查：作者 README、包清单、源码路径 plugins/plugins/omnimux-clip/package.json、plugins/plugins/omnimux-clip/cordis.patch.yml、plugins/plugins/omnimux-clip/src/index.js、plugins/plugins/omnimux-clip/src/client/index.js、plugins/plugins/omnimux-clip/README.md、plugins/plugins/omnimux-clip/src/tools.js、plugins/plugins/omnimux-clip/src/live/command-broker.js、plugins/plugins/omnimux-clip/src/client/live/native-edit.ts、plugins/plugins/omnimux-clip/src/client/live/editor-session.js、plugins/plugins/omnimux-clip/src/media/authorizeToolMedia.js、plugins/plugins/omnimux-clip/src/export-jobs.js 及固定范围 inventory；组件：plugins/plugins/omnimux-clip。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究所选子包的挂载、代表性编辑、草稿/Host 同步及导出交付。
- 下一步：隔离工程中对照同素材的预演、撤销、保存、播放器和画布指针。

**分析版本**

- **仓库**：[omnimux-ai/omnimux-client](https://github.com/omnimux-ai/omnimux-client)
- **版本号**：0.1.2（[固定提交 291573a](https://github.com/omnimux-ai/omnimux-client/tree/291573a172873940e699ef81eb0438446f51d154)）
- **版本日期**：2026-12-09（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

以同一工程、修订和导出任务标识串接交接检查，可能更快发现交付的是旧成片。用相同素材与独立剪辑器做受控对照。[Q03](#research-q03) [Q04](#research-q04)

隔离工程中对照同素材的预演、撤销、保存、播放器和画布指针。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 5 | 228 | — | — | 6529 |
| .mjs | source | 2 | 438 | 371 | 50 | — |
| .js | test | 77 | 21533 | 19562 | 485 | — |
| .js | source | 96 | 31772 | 29154 | 1221 | — |
| .jsx | source | 7 | 697 | 627 | 23 | — |
| .ts | source | 1087 | 322008 | 281868 | 17004 | — |
| .tsx | source | 356 | 101522 | 93755 | 2516 | — |
| .ts | example | 1 | 2 | 1 | 1 | — |
| .mjs | test | 5 | 1717 | 1607 | 40 | — |
| .tsx | test | 1 | 115 | 113 | 0 | — |
| .ts | test | 1 | 34 | 33 | 0 | — |

</details>

**活跃度**

[![Issue 未关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/omnimux-ai/omnimux-client/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 292](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=292&color=737b86&logo=github)](https://github.com/omnimux-ai/omnimux-client/issues?q=is%3Aissue+created%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z) [![近30天关闭 289](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=289&color=737b86&logo=github)](https://github.com/omnimux-ai/omnimux-client/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z)



统计日期：2026-12-09。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：OmniMux Clip 怎样在宿主、编辑工作区与画布间让同一工程的修改和成片有可核对的状态？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 编辑工作区与宿主工具如何接上同一工程？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

短片制作者用独立剪辑器时通常先定轨道、导入素材，再把进度和选段手工交给 Agent。Clip 把编辑器既登记为独立侧栏也登记为画布层。宿主同时建立工程存储、命令代理和导出任务，给 DSH 注册工具及受保护路由。会话调用可先按工程读取目标，然后在同一视口协调后续剪辑。应用所用的时间轴和浏览器编辑能力继承 OpenReel，接入贡献是受管工程、画布、Agent 工具及回执之间的配合。可查看功能与可用结果要分别验证。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/plugins/omnimux-clip/src/index.js:41-56](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-clip/src/index.js#L41-L56)

开启工程存储、命令代理和导出任务。

<details>
<summary>查看原文（16行）</summary>

```text
export function apply(ctx) {
  const paths = ensureClipDirs(resolveClipPaths())
  const store = createProjectStore({ paths })
  const getHubEvents = () => ctx.get?.('hubEvents')
  const getWorkflowClip = () => ctx.get?.('workflowClip')
  const getMediaResolver = () => ctx.get?.('mediaResolver')
  const getAssetLibrary = () => ctx.get?.('assetLibrary')
  const getProductsLibrary = () => ctx.get?.('productsLibrary')
  const mediaTransfers = createMediaTransferRegistry()
  const broker = createClipCommandBroker({ getHubEvents, getWorkflowClip })
  const exportJobs = createExportJobs({ paths, getWorkflowClip })
  const recipeStore = createDefaultRecipeStore({ getAssetLibrary })
  const recipeBatch = createRecipeBatchService({ paths, store, recipeStore, getProductsLibrary })
  const motionService = createMotionClipService({ paths, getMediaResolver, getAssetLibrary, getWorkflowClip })
  const mediaNotes = createMediaNotesStore({ paths })
  const mediaIndex = createMediaIndexStore({ paths })
```

</details>

**依据 2 · 源码核查**：[plugins/plugins/omnimux-clip/src/index.js:127-148](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-clip/src/index.js#L127-L148)

宿主注册工具和路由。

<details>
<summary>查看原文（22行）</summary>

```text
  registerPromptOn(ctx)

  registerClipTools(ctx, tools)
  registerClipSkills(ctx)

  // Mount routes with the canonical guarded pattern used by omnimux-assets /
  // omnimux-products / omnimux-inspiration: the nested inject callback may hand
  // us an incompletely-proxied context, so resolve webServer defensively and
  // only touch .register when it is a real function. Wrap in effect so the
  // mount is lifecycle-reversible.
  const mountHttp = (httpCtx) => {
    const webServer = httpCtx.webServer ?? httpCtx.get?.('webServer')
    if (!webServer || typeof webServer.register !== 'function') return
    const mount = () => registerClipRoutes(webServer, dispatcher, {
      paths,
      getConnection: () => httpCtx.get?.('connection') ?? httpCtx.connection,
      getHubEvents,
    })
    if (typeof httpCtx.effect === 'function') httpCtx.effect(mount, 'omnimux-clip: http routes')
    else mount()
  }
  if (typeof ctx.inject === 'function') ctx.inject(['webServer', 'connection'], mountHttp)
```

</details>

**依据 3 · 源码核查**：[plugins/plugins/omnimux-clip/src/client/index.js:134-178](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-clip/src/client/index.js#L134-L178)

初始化运行时并登记画布和侧栏入口。

<details>
<summary>查看原文（45行）</summary>

```text
  const stage = createStageStore(() => window.__omnimuxStage)
  const runtime = typeof window !== 'undefined' ? createClipRuntime(window, stage) : undefined
  const stageFace = () => ({ t, stage, runtime, locale: ctx.locale })

  if (typeof ctx.effect === 'function') {
    ctx.effect(() => () => {
      runtime?.dispose()
      stage.dispose?.()
    }, 'omnimux-clip: editor session')
  }

  // Mount Canvas Bridge to connect canvas workflow with stage
  const mountCanvasBridge = () => createAndMountCanvasBridge({ stage, acceptMediaReturn: runtime?.mediaHandoff.acceptCanvasReturn })
  if (typeof ctx.effect === 'function') {
    ctx.effect(mountCanvasBridge, 'omnimux-clip: canvas bridge')
  } else {
    mountCanvasBridge()
  }

  if (ctx.slots && typeof ctx.slots.inject === 'function') {
    ctx.slots.inject('shell.overlay', () => ctx.slots.register({
      name: 'shell.overlay',
      id: 'omnimux-clip-stage',
      order: 35,
      locale: NS,
      inject: stageFace,
    }, ClipStage))
  }

  const registerStudio = (sidebar) => {
    if (!sidebar || typeof sidebar.registerTab !== 'function') return () => {}
    return sidebar.registerTab({
      id: 'omnimux-clip:studio',
      title: () => {
        try {
          const value = t('tab.title')
          if (value && value !== 'tab.title') return value
        } catch { /* fall through */ }
        return '视频剪辑'
      },
      icon: renderClipIcon,
      order: 10,
      hidden: false,
      single: true,
      component: (props) => createElement(OpenReelStudioTab, { ...props, t, runtime, locale: ctx.locale }),
```

</details>

**依据 4 · 作者声明**：[plugins/plugins/omnimux-clip/README.md:1-7](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-clip/README.md#L1-L7)

作者说明上游和可见编辑工作流。

```text
# omnimux-clip

「视频剪辑」使用 OpenReel v1.0.0 三栏工作区和 WebCodecs。独立入口是 `omnimux-clip:studio`。从视频合成节点打开时，剪辑 Portal 留在当前画布，并按工作区、节点、工程三项绑定。Host 保存原生工程，兼容读取已保存的旧时间轴和原生 UUID 工程。[上游引入契约](../../docs/contracts/openreel-vendor-contract.md)

Agent 可用 `clip_list` 查档，`clip_create` 创建独立空工程，`clip_get` 读取当前可见工程或按 ID 读取保存版本，`clip_diagnostics` 检查 Host 保存版本。对可见编辑器用 `clip_edit` 执行整批剪辑并生成一步撤销，用 `clip_view` 控制播放或选段，用 `clip_snapshot` 读取真实合成帧。指定入口用 `clip_open`。`clip_recipes` 读取、列出或校验资产库里的复刻配方，`clip_recipe_save` 新建配方或凭 etag 更新，`clip_recipe_export` 与顶栏「存为配方」可从工程时间轴反向导出配方，`clip_recipe_batch` 与资产库「批量套拍」可按同一配方与多个商品顺序生成独立工程队列，`clip_motion_clip` 可在断网无头沙箱渲染 HTML/GSAP/Three.js 代码动效分镜并通过 `motionClipId` 原地导入或热替换（详见 [Clip Motion Code](skills/clip-motion-code/SKILL.md)），以上资产与渲染接口均不需要可见编辑器，配方格式见 [Clip Recreate](skills/clip-recreate/SKILL.md#复刻配方可复用的-motionspec)。剪辑工具不会自动切页，实时操作在无窗口或目标不可见时报告领域错误。

在独立剪辑或画布 Portal 的顶栏点击「AI 剪辑」，可展开并聚焦主对话。输入框上方显示当前工程、版本、播放头和选段，再次点击更新同一枚芯片。草稿保持原文，由用户手动发送。[顶栏与主对话](../../docs/contracts/clip-live-control.md#阶段-3-顶栏与主对话)
```

#### 缺口

- 没有真实工作区的前后台验证
  **影响**：无法确认各宿主组合都可用
  **进一步探讨**：核对同一个合成工程在画布、侧栏和工具的身份

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 可见编辑与保存工程编辑如何避免状态分叉？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

clip_edit 在有项目 ID、无窗口参数、没有对应实时租约且磁盘工程存在时走 Host 无头处理，其它送实时路径核对版本。命令代理按修订号及代次匹配，旧窗口取得的版本会遇到冲突。实时编辑先在临时工程副本上应用操作；预演不保存，在最终检查后才提交一条撤销步骤。Host 无头编辑和原生视口撤销属于不同边界，不能拿 Host 写盘回执证明视口有撤销。

可见会话先保存本地草稿，再尝试写 Host。遇修订冲突保留本地、读远端并建立冲突状态，Host 写入成功才更新本地同步基线。故持久化和 Host 确认是两个状态，只有前者成立时先保留草稿并核对修订再移交。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/plugins/omnimux-clip/src/tools.js:1343-1378](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-clip/src/tools.js#L1343-L1378)

实时与无头入口选择及实时修订检查。

<details>
<summary>查看原文（36行）</summary>

```text
    tool('clip_edit', 'Apply an atomic OpenReel edit batch or manage a multi-turn shadow draft transaction (draft: { action: stage | inspect | commit | discard, draftId? }). Routes through the visible editor when it holds an active lease; executes headlessly on saved projectId when no live editor holds a lease or retained canvas. All times are seconds. validateOnly checks a batch without saving. Set confirmDestructive only with explicit user intent to delete a populated track or clear the timeline.', 180_000,
      { ...targetArgs, ...revisionArgs, description: required(string(300)), operations: arrayOf(editUnion, 100, 0),
        draft: draftArgs, validateOnly: boolean, confirmDestructive: boolean }, (args, exec) => {
        if (!args.description.trim()) throw ClipDomainError.invalidJson('description is required.')
        const draftOption = validateDraftOption(args.draft, {
          operations: args.operations,
          validateOnly: args.validateOnly === true,
        })
        const normalized = {
          ...args,
          description: args.description.trim(),
          validateOnly: args.validateOnly === true,
          confirmDestructive: args.confirmDestructive === true,
          ...(draftOption ? { draft: draftOption } : {}),
        }
        const session = sessionOf(exec)
        const cwd = session?.header?.cwd
        const canUseHeadless = Boolean(normalized.projectId && !normalized.windowInstanceId)
          && !(broker?.hasLiveLease?.(normalized.projectId, { sessionId: session?.id }))
          && store.exists(assertProjectId(normalized.projectId))
        if (canUseHeadless) {
          return headlessEdit.runHeadlessEdit(normalized, {
            sessionId: session?.id,
            cwd,
            signal: exec?.signal,
          })
        }
        return live('clip_edit', 175_000, normalized, exec, {
          checkRevision: true, validateResult: validateEdit,
          prepareArgs: (input, command, sessionId) => authorizeClipEditOperations(input, {
            command,
            sessionId,
            cwd,
            getMediaResolver,
            getWorkflowClip,
            getAssetLibrary,
```

</details>

**依据 2 · 源码核查**：[plugins/plugins/omnimux-clip/src/live/command-broker.js:440-461](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-clip/src/live/command-broker.js#L440-L461)

执行前比较目标代次和修订。

<details>
<summary>查看原文（22行）</summary>

```text
    const current = select(scope(options.sessionId, options.selector), options.selector, options.savedFallback)
    if (!current) return null
    if (current.binding) resolveWorkflowBinding(getWorkflowClip?.(), current.binding, current.sessionId)
    const baseRevision = options.baseRevision ?? current.revision
    if (options.checkRevision) {
      const planned = options.operation === 'clip_edit' || options.baseRevision !== undefined || options.baseRevisionEpoch !== undefined
      const observedEpoch = observations.get(current.window)?.get(editorKey(current)) ?? 0
      if (current.revision !== baseRevision
        || (planned && (options.baseRevisionEpoch ?? observedEpoch) !== (current.revisionEpoch ?? 0))) {
        throw revisionConflict(current)
      }
    }
    const record = recordFor(options, id, hash, 'notified')
    record.lease = current
    record.window = current.window
    record.checkRevision = options.checkRevision === true
    record.revisionResets = current.revisionResets
    record.prepare = options.prepare
    record.prepareArgs = options.prepareArgs
    record.command = {
      protocolVersion: 1, requestId: id, operation: options.operation, args: options.args, baseRevision,
      ...(current.revisionEpoch !== undefined ? { revisionEpoch: current.revisionEpoch } : {}),
```

</details>

**依据 3 · 源码核查**：[plugins/plugins/omnimux-clip/src/client/live/native-edit.ts:239-261](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-clip/src/client/live/native-edit.ts#L239-L261)

预演、最终状态检查及原生撤销。

<details>
<summary>查看原文（23行）</summary>

```text
    }
    const readOnly = readOnlyReason()
    if (readOnly) throw new ClipDomainError('READ_ONLY', readOnly)
    if (useUIStore.getState().exportState.isExporting || useTimelineStore.getState().playbackLockedReason) invalid('Editing is unavailable while the timeline is locked')
    return state
  }
  const previous = current().getFullProject()
  const hasExplicitRevision = typeof options.revision === 'function'
  const currentRevision = hasExplicitRevision ? options.revision!() : 0
  const currentRevisionEpoch = options.revisionEpoch ?? 0

  if (draftOption === null) {
    const { draft, results } = await applyOperationsToDraft(previous, operations, confirmDestructive, options, current)
    requireClearConfirmation(previous, draft)
    const result = { projectId: previous.id, description, validateOnly, results, durationSec: calculateProjectDuration(draft.project) }
    if (validateOnly) return { ...result, persisted: false, undoStep: false }

    // In the native editor these modules are already warm. Resolve them before
    // the final ownership check so overlay synchronization stays synchronous.
    await loadEngineModules()
    const state = current()
    const commit = commitWithInOutSync(state, previous, draft.project, description)
    return { ...result, undoStep: true, actionId: commit.actionId }
```

</details>

**依据 4 · 源码核查**：[plugins/plugins/omnimux-clip/src/client/live/editor-session.js:171-182](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-clip/src/client/live/editor-session.js#L171-L182)

先写本地并在条件不满足时停止同步。

<details>
<summary>查看原文（12行）</summary>

```text
  async function flush(owner, receipt, canWrite = () => true) {
    if (!owner.record) return { persisted: true, synchronized: true }
    const snapshot = owner.record
    await storage.writeLocal(snapshot, receipt)
    if (owner.conflict) return { persisted: true, synchronized: false, conflict: true }
    if (snapshot.revision <= snapshot.localBaseRevision) return { persisted: true, synchronized: true }
    if (!canWrite()) return { persisted: true, synchronized: false }
    if (snapshot.binding && !inConversation(owner)) {
      owner.status = 'saveFailed'
      owner.retryOnViewport = true
      show(owner)
      return { persisted: true, synchronized: false }
```

</details>

**依据 5 · 源码核查**：[plugins/plugins/omnimux-clip/src/client/live/editor-session.js:261-285](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-clip/src/client/live/editor-session.js#L261-L285)

写 Host、冲突和同步基线。

<details>
<summary>查看原文（25行）</summary>

```text
    let result
    try {
      result = await storage.writeHost(outgoing)
    } catch (error) {
      if (error.code === 'REVISION_CONFLICT' || error.code === 'revision-conflict') {
        try {
          const remote = await storage.readHost(snapshot.project.id)
          owner.conflict = remote ?? { revision: 0 }
          owner.status = undefined
          return { persisted: true, synchronized: false, conflict: true }
        } catch (readError) {
          error = readError
        }
      }
      owner.retryOnViewport = awaitingConnection(error.code)
      owner.status = owner.retryOnViewport ? 'offline' : 'saveFailed'
      return { persisted: true, synchronized: false }
    } finally {
      if (!result) show(owner)
    }
    owner.record = { ...owner.record, localBaseRevision: result.revision }
    await storage.writeLocal(owner.record)
    owner.status = owner.record.revision > result.revision ? undefined : 'saved'
    show(owner)
    return { persisted: true, synchronized: true }
```

</details>

#### 缺口

- 未在真实窗口复现离线回连和并发编辑
  **影响**：可能的冲突恢复成本仍未知
  **进一步探讨**：双窗口用临时工程核对修订代次、撤销与同步状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 授权素材与画布导出分别怎样验收？

**研究主题**：依赖、兼容与流程、功能与机制、缺陷与关键质疑

#### 完整回答

Host 将工具素材选择分成工作区 URL 与受管句柄。句柄类素材由 Host 查目标并提供对应授权传输，工作区路径由当前会话处理；资产库、画布及附加媒体功能需要各自的服务接线。工具导出检查显式确认。输出可在剪辑文件生成后继续请求画布回写，两份回执分别指向文件已落盘与画布已提交。前一份成功不能替代后一份。

Host 只尝试提交仍为最新任务、具备画布绑定且尚未提交的成片。旧任务可标为已被替换，绑定更动和无画布服务可单独失败。失败时用同一个导出任务核对保留文件与画布位置，避免在未知状态反复发起新编码。普通浏览器剪辑依赖构建后客户端，特定后处理还依赖可用的 FFmpeg。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/plugins/omnimux-clip/src/media/authorizeToolMedia.js:319-352](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-clip/src/media/authorizeToolMedia.js#L319-L352)

工作区与句柄化授权数据流。

<details>
<summary>查看原文（34行）</summary>

```text
async function authorizeSourceSelector(selector, {
  command,
  sessionId,
  cwd,
  getMediaResolver,
  getWorkflowClip,
  getAssetLibrary,
  getMotionService,
  mediaTransfers,
  signal,
  label,
}) {
  const target = await resolveSelectorHandle(selector, {
    command,
    sessionId,
    cwd,
    getWorkflowClip,
    getAssetLibrary,
    getMotionService,
    label,
  })
  if (target.kind === 'workspace-url') {
    return { sourceUrl: target.sourceUrl }
  }
  const resolvedMedia = await authorizeHandleSource({
    handle: target.handle,
    fallbackName: target.fallbackName,
    command,
    sessionId,
    getMediaResolver,
    mediaTransfers,
    signal,
  })
  return { resolvedMedia }
```

</details>

**依据 2 · 源码核查**：[plugins/plugins/omnimux-clip/src/tools.js:1448-1466](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-clip/src/tools.js#L1448-L1466)

显式导出确认与部分后处理的工具依赖。

<details>
<summary>查看原文（19行）</summary>

```text
      }, async (args, exec) => {
        if (args.confirm !== true) throw new ClipDomainError('CONFIRMATION_REQUIRED', 'Clip export requires an explicit request from the user.')
        if (!exportJobs) throw ClipDomainError.exportEncodeFailed('The Clip export service is unavailable.')
        const loudness = validateLoudnessOptions({
          loudnessTargetLufs: args.loudnessTargetLufs,
          truePeakLimitDbtp: args.truePeakLimitDbtp,
        })
        const reframe = validateExportReframeOptions({
          aspectShape: args.aspectShape,
          reframe: args.reframe,
        })
        validateExportRangeRequest({
          rangeOnly: args.rangeOnly,
          fromSec: args.fromSec,
          toSec: args.toSec,
        })
        if (reframe || loudness) {
          const usable = mediaFfmpeg?.bin ?? await resolveFfmpegBinAsync({ signal: exec?.signal, runChild: mediaFfmpeg?.runChild })
          if (!usable || usable.missing) {
```

</details>

**依据 3 · 源码核查**：[plugins/plugins/omnimux-clip/src/export-jobs.js:230-239](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-clip/src/export-jobs.js#L230-L239)

文件与画布回执分别投影。

<details>
<summary>查看原文（10行）</summary>

```text
    return {
      exportJobId, requestId, projectId, projectRevision,
      ...(revisionEpoch !== undefined ? { revisionEpoch } : {}),
      ...(binding ? { binding } : {}),
      status,
      fileSaved: Boolean(file),
      canvasCommitted: canvas?.status === 'committed',
      ...(file ? { bytes: file.bytes, output } : {}),
      ...(canvas?.workspaceVersion !== undefined ? { workspaceVersion: canvas.workspaceVersion } : {}),
      ...(failure || canvas?.error ? { error: failure ?? canvas.error } : {}),
```

</details>

**依据 4 · 源码核查**：[plugins/plugins/omnimux-clip/src/export-jobs.js:319-357](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-clip/src/export-jobs.js#L319-L357)

画布提交、最新任务与绑定失败分支。

<details>
<summary>查看原文（39行）</summary>

```text
  async function commitCanvas(job) {
    const current = receipt(job)
    if (!current.fileSaved || !job.binding || current.canvasCommitted || current.status === 'superseded') return current
    const { exportJobId, projectId, projectRevision, revisionEpoch, exportGeneration, binding } = job
    if (latestFor(projectId)?.exportJobId !== exportJobId) {
      writeJson(canvasPath(exportJobId), { status: 'superseded' })
      return receipt(job)
    }
    let outcome
    try {
      const workflow = getWorkflowClip?.()
      if (!workflow?.commitExport) {
        outcome = { status: 'canvas-failed', error: { code: 'canvas-unavailable', message: 'The canvas service is unavailable.' } }
      } else {
        const result = await workflow.commitExport({
          ...binding, exportJobId, projectRevision, output: current.output,
          ...(revisionEpoch !== undefined ? { revisionEpoch, exportGeneration } : {}),
        })
        if (result?.status === 'superseded' && result.canvasCommitted === false) outcome = { status: 'superseded' }
        else if (result?.status === 'committed' && result.canvasCommitted === true) {
          outcome = {
            status: 'committed',
            workspaceVersion: result.workspaceVersion,
            ...(result.artifactCommitted ? { artifactCommitted: true } : {}),
            ...(typeof result.artifactPath === 'string' ? { artifactPath: result.artifactPath } : {}),
            ...(typeof result.relativePath === 'string' ? { relativePath: result.relativePath } : {}),
            ...(typeof result.assetId === 'string' ? { assetId: result.assetId } : {}),
            ...(typeof result.mediaUrl === 'string' ? { mediaUrl: result.mediaUrl } : {}),
            ...(result.mediaHandle ? { mediaHandle: result.mediaHandle } : {}),
          }
        }
      }
    } catch (error) {
      if (error?.code === 'clip-binding-mismatch') {
        outcome = { status: 'canvas-failed', error: { code: 'clip-binding-mismatch', message: 'The clip project no longer matches its original canvas node.' } }
      }
    }
    const persisted = outcome ?? {
      status: 'canvas-failed', error: { code: 'canvas-commit-failed', message: 'The MP4 was saved. Retry the canvas commit using the same export job.' },
```

</details>

**依据 5 · 源码核查**：[plugins/plugins/omnimux-clip/package.json:10-22](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-clip/package.json#L10-L22)

宿主入口和构建后客户端。

<details>
<summary>查看原文（13行）</summary>

```text
  "main": "src/index.js",
  "exports": {
    ".": "./src/index.js",
    "./client": "./lib/client.js",
    "./package.json": "./package.json",
    "./locale/*.json": "./locale/*.json"
  },
  "files": [
    "src",
    "lib/client.js",
    "lib/openreel-templates.js",
    "lib/openreel-headless-edit.js",
    "scripts/build-client.mjs",
```

</details>

#### 缺口

- 未验证真实视频编码和画布失配恢复
  **影响**：无法确认本机编解码器、帧质量与恢复时长
  **进一步探讨**：用自有短媒体比对成片播放、绑定和两个回执

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么时候值得试用并如何衡量成本？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

适合已在 OmniMux 画布制作视频、需要 Agent 粗剪并由人验收的创作者。普通独立工具已经能完成剪辑和导出，局部价值是减少把素材、工程版本和当前选段来回复制给 Agent。第一次需要兼容宿主与客户端，确认 WebCodecs、媒体来源和相应服务。持续需要处理草稿同步、导出磁盘和编码用量；缺乏实际耗时、性能、费用和视频质量资料。

用自己的短片先验证单次非破坏性编辑、撤销和本地/Host 同步，随后经明确同意导出，再核对成片播放与画布状态。以工程和任务身份串起验收可能减少错误成片交接，需比较整段流程以及冲突时的回退消耗。若版本不明、导入失败、同步和实际成片无法核对，停止试用并使用已验证剪辑器。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/plugins/omnimux-clip/src/client/live/native-edit.ts:245-261](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-clip/src/client/live/native-edit.ts#L245-L261)

可预演并核对一次批次的原生可撤销结果。

<details>
<summary>查看原文（17行）</summary>

```text
  const previous = current().getFullProject()
  const hasExplicitRevision = typeof options.revision === 'function'
  const currentRevision = hasExplicitRevision ? options.revision!() : 0
  const currentRevisionEpoch = options.revisionEpoch ?? 0

  if (draftOption === null) {
    const { draft, results } = await applyOperationsToDraft(previous, operations, confirmDestructive, options, current)
    requireClearConfirmation(previous, draft)
    const result = { projectId: previous.id, description, validateOnly, results, durationSec: calculateProjectDuration(draft.project) }
    if (validateOnly) return { ...result, persisted: false, undoStep: false }

    // In the native editor these modules are already warm. Resolve them before
    // the final ownership check so overlay synchronization stays synchronous.
    await loadEngineModules()
    const state = current()
    const commit = commitWithInOutSync(state, previous, draft.project, description)
    return { ...result, undoStep: true, actionId: commit.actionId }
```

</details>

**依据 2 · 源码核查**：[plugins/plugins/omnimux-clip/src/client/live/editor-session.js:261-285](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-clip/src/client/live/editor-session.js#L261-L285)

同步和冲突可独立识别。

<details>
<summary>查看原文（25行）</summary>

```text
    let result
    try {
      result = await storage.writeHost(outgoing)
    } catch (error) {
      if (error.code === 'REVISION_CONFLICT' || error.code === 'revision-conflict') {
        try {
          const remote = await storage.readHost(snapshot.project.id)
          owner.conflict = remote ?? { revision: 0 }
          owner.status = undefined
          return { persisted: true, synchronized: false, conflict: true }
        } catch (readError) {
          error = readError
        }
      }
      owner.retryOnViewport = awaitingConnection(error.code)
      owner.status = owner.retryOnViewport ? 'offline' : 'saveFailed'
      return { persisted: true, synchronized: false }
    } finally {
      if (!result) show(owner)
    }
    owner.record = { ...owner.record, localBaseRevision: result.revision }
    await storage.writeLocal(owner.record)
    owner.status = owner.record.revision > result.revision ? undefined : 'saved'
    show(owner)
    return { persisted: true, synchronized: true }
```

</details>

**依据 3 · 源码核查**：[plugins/plugins/omnimux-clip/src/export-jobs.js:230-239](https://github.com/omnimux-ai/omnimux-client/blob/291573a172873940e699ef81eb0438446f51d154/plugins/plugins/omnimux-clip/src/export-jobs.js#L230-L239)

文件与画布分别回执。

<details>
<summary>查看原文（10行）</summary>

```text
    return {
      exportJobId, requestId, projectId, projectRevision,
      ...(revisionEpoch !== undefined ? { revisionEpoch } : {}),
      ...(binding ? { binding } : {}),
      status,
      fileSaved: Boolean(file),
      canvasCommitted: canvas?.status === 'committed',
      ...(file ? { bytes: file.bytes, output } : {}),
      ...(canvas?.workspaceVersion !== undefined ? { workspaceVersion: canvas.workspaceVersion } : {}),
      ...(failure || canvas?.error ? { error: failure ?? canvas.error } : {}),
```

</details>

#### 缺口

- 没有该版本实际创作流程对照
  **影响**：不能量化交接成本、正确率或导出用量
  **进一步探讨**：相同素材按同一时间轴与成片要求记录工时、恢复和资源

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
