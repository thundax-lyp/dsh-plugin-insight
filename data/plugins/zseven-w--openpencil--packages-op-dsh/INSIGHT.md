# OpenPencil

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[5242fb9](https://github.com/ZSeven-W/openpencil/tree/5242fb93355f3b62bc9b8449b0af6069e1cc3a49/packages/op-dsh)

<!-- BEGIN META -->
[![GitHub ★ 7,629](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=7%2C629&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ZSeven-W/openpencil) [![npm 30d 3,120](https://img.shields.io/static/v1?label=npm+30d&message=3%2C120&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zseven-w/dsh-openpencil) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@zseven-w/dsh-openpencil)
<!-- END META -->

> **功能**：在 DSH 会话预览多帧设计并通过托管编辑器修改源文件。

> **亮点**：卡片把多帧预览与源文件接在一起，编辑时还能按原稿摘要拒绝部分过期保存。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：看到图片可能只说明降级渲染成功。编辑后的文件还要显式保存并重新打开确认。[Q02](#research-q02)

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
  - [Q01 · 卡片等同于精确导出吗？](#detail-section-11)
  - [Q02 · 保存何时真正落盘？](#detail-section-12)
  - [Q03 · 试用要承担什么？](#detail-section-13)
  - [Q04 · 怎样降低错用预览的风险？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：设计评审者需要把会话里讨论的图片和实际源文件对应起来。[Q01](#research-q01)

截图便于单次讨论，多帧改稿需另行核对来源。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 多帧预览 | 核对设计 | 依赖精确导出器 |
| 编辑保存 | 写回文件 | 受源摘要约束 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Node ≥24.11.0 和 DSH 文件、会话、工具及沙箱服务 | 必需 | 加载 | 服务不足无法接线 |
| OpenPencil 导出器 | 精确路径必需 | 多帧输出 | 缺失时尝试 Jian |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 设计者复制双帧源稿 | 保留原件 |
| 加载 | 管理员确认宿主和渲染器 | 卡片可见 |
| 复核 | 逐帧查看后显式保存副本 | 重新打开核对 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 本地程序和空间 | 安装与核对 | 工时未知 |
| 持续使用 | 渲染和会话资源 | 逐帧检查 | 用量未测 |
| 失败恢复 | 恢复记录 | 冲突合并 | 返工量未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 预览 | 区分渲染器 | 字体还原 |
| 保存 | 对照源摘要 | 并发结果 |

> **思考**：看到图片可能只说明降级渲染成功。编辑后的文件还要显式保存并重新打开确认。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：卡片把多帧预览与源文件接在一起，编辑时还能按原稿摘要拒绝部分过期保存。[Q01](#research-q01) [Q02](#research-q02)

宿主比较基线摘要并返回新摘要，未提供跨进程互斥证明。

<a id="detail-section-5"></a>

### 1.4 主要限制

看到图片可能只说明降级渲染成功。编辑后的文件还要显式保存并重新打开确认。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

用副本试用，若降级或冲突就回原编辑器逐帧复核。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对编辑与渲染接线，输出一致性未知。

- 已检查：作者 README、包清单、源码路径 packages/op-dsh/package.json、packages/op-dsh/cordis.patch.yml、packages/op-dsh/src/index.ts、packages/op-dsh/src/tool.ts、packages/op-dsh/src/client/index.tsx、packages/op-dsh/README.zh.md、packages/op-dsh/src/editor-host.ts 及固定范围 inventory；组件：packages/op-dsh。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：未在真实编辑器验证卡片、保存和恢复。
- 下一步：按降级、漏帧、冲突三种情况对照交付错误率。

**分析版本**

- **仓库**：[ZSeven-W/openpencil](https://github.com/ZSeven-W/openpencil)
- **版本号**：0.1.0-rc.16（[固定提交 5242fb9](https://github.com/ZSeven-W/openpencil/tree/5242fb93355f3b62bc9b8449b0af6069e1cc3a49)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可把渲染方式、复核帧数与保存回读合为验收记录，检验是否减少误签。[Q04](#research-q04)

按降级、漏帧、冲突三种情况对照交付错误率。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 23 | 5317 | — | — | 68749 |
| .mjs | source | 22 | 2921 | 2583 | 100 | — |
| .ts | source | 33 | 17060 | 14982 | 1050 | — |
| .tsx | source | 6 | 3789 | 3370 | 197 | — |
| .mjs | test | 18 | 14143 | 13101 | 261 | — |

</details>

**活跃度**

[![Issue 未关闭 12](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=12&color=737b86&logo=github)](https://github.com/ZSeven-W/openpencil/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=9&color=737b86&logo=github)](https://github.com/ZSeven-W/openpencil/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 28](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=28&color=737b86&logo=github)](https://github.com/ZSeven-W/openpencil/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：评估设计复核者能否在 DSH 核对多帧设计并安全交回修改。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 卡片等同于精确导出吗？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

多帧设计评审往往需要从编辑器导出图片、在会话解释修改点，再回到源文件确认是哪一帧。子包把工作目录内的设计文件快照交给导出器，精确路径可返回多帧和警告，宿主会话为渲染工具注册专用视图。相对手贴截图，评审者可在同一结果中核对来源、帧数和渲染方式。图形输出仍依赖外部程序。精确路径拒绝直接指定宽高；没有找到程序或出现指定缺失错误时才尝试 Jian，标记为较低保真预览，其他异常不会一概降级。评审合格应逐帧对照原稿，不能只看首图。

#### 证据与依据

**依据 1 · 源码核查**：[packages/op-dsh/package.json:83-94](https://github.com/ZSeven-W/openpencil/blob/5242fb93355f3b62bc9b8449b0af6069e1cc3a49/packages/op-dsh/package.json#L83-L94)

客户端依赖。

<details>
<summary>查看原文（12行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-ui-renderer",
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-client-ui-tool",
        "@deepseek-ai/dsh-client-ui-theme"
      ],
```

</details>

**依据 2 · 源码核查**：[packages/op-dsh/cordis.patch.yml:5-6](https://github.com/ZSeven-W/openpencil/blob/5242fb93355f3b62bc9b8449b0af6069e1cc3a49/packages/op-dsh/cordis.patch.yml#L5-L6)

宿主入口。

```text
    - id: dsh-openpencil
      name: '@zseven-w/dsh-openpencil'
```

**依据 3 · 源码核查**：[packages/op-dsh/src/index.ts:253-258](https://github.com/ZSeven-W/openpencil/blob/5242fb93355f3b62bc9b8449b0af6069e1cc3a49/packages/op-dsh/src/index.ts#L253-L258)

挂载渲染工具。

```text
  disposers.push(ctx.effect(
    () => hostCtx.tools.register(createDesignRenderTool(controller, viewerAssets, editorHost)),
    `dsh-openpencil: ${OPENPENCIL_RENDER_TOOL_NAME} tool`,
  ))
  disposers.push(ctx.effect(
    () => hostCtx.tools.register(createDesignSelectionTool(editorHost)),
```

**依据 4 · 源码核查**：[packages/op-dsh/src/tool.ts:157-185](https://github.com/ZSeven-W/openpencil/blob/5242fb93355f3b62bc9b8449b0af6069e1cc3a49/packages/op-dsh/src/tool.ts#L157-L185)

输入快照与导出分支。

<details>
<summary>查看原文（29行）</summary>

```text
    async execute(args: DesignRenderArgs, exec): Promise<RenderResult> {
      const input = await resolveInputFile(args.path, sessionWorkspace(exec))
      const document = await createDocumentSnapshot(input)
      const warnings: string[] = []
      let out: string
      let renderer: 'openpencil' | 'jian'
      let rendererBinary: string
      let fidelity: 'exact' | 'runtime-preview'
      let exactFrames: Awaited<ReturnType<typeof runOpenPencilRender>>['frames'] | undefined
      const openPencil = findOpenPencilBinary()
      if (openPencil !== undefined) {
        if (args.width !== undefined || args.height !== undefined) {
          throw new Error(`${OPENPENCIL_RENDER_TOOL_NAME}: width/height are not supported by the exact OpenPencil renderer; omit them and use scale`)
        }
        try {
          const exact = await runOpenPencilRender({
            binary: openPencil,
            input: document.path,
            scale: args.scale,
            signal: exec.signal,
          })
          out = exact.png
          exactFrames = exact.frames
          warnings.push(...exact.warnings)
          renderer = 'openpencil'
          rendererBinary = openPencil
          fidelity = 'exact'
        } catch (error) {
          if (!(error instanceof RendererBinaryMissingError)) throw error
```

</details>

**依据 5 · 源码核查**：[packages/op-dsh/src/tool.ts:192-209](https://github.com/ZSeven-W/openpencil/blob/5242fb93355f3b62bc9b8449b0af6069e1cc3a49/packages/op-dsh/src/tool.ts#L192-L209)

低保真提示。

<details>
<summary>查看原文（18行）</summary>

```text
          out = fallback
          renderer = 'jian'
          rendererBinary = jian
          fidelity = 'runtime-preview'
          warnings.push('OpenPencil exact renderer was unavailable; using lower-fidelity Jian runtime preview.')
        }
      } else {
        const fallback = await createRenderOutput()
        const jian = findJianBinary()
        await runJianRender({
          binary: jian, input: document.path, out: fallback,
          width: args.width, height: args.height, scale: args.scale, signal: exec.signal,
        })
        out = fallback
        renderer = 'jian'
        rendererBinary = jian
        fidelity = 'runtime-preview'
        warnings.push('OpenPencil exact renderer was not found; using lower-fidelity Jian runtime preview.')
```

</details>

**依据 6 · 源码核查**：[packages/op-dsh/src/tool.ts:240-250](https://github.com/ZSeven-W/openpencil/blob/5242fb93355f3b62bc9b8449b0af6069e1cc3a49/packages/op-dsh/src/tool.ts#L240-L250)

结果附带来源、帧和渲染字段。

<details>
<summary>查看原文（11行）</summary>

```text
        sha256: verified.sha256,
        sourcePath: input,
        renderer,
        rendererBinary,
        fidelity,
        warnings,
        ...(frames === undefined ? {} : { frames, frameCount: frames.length }),
        editable: args.editable === true,
        ...(args.editable === true && args.autoOpen === true ? { autoOpenEditor: true } : {}),
        document,
      }
```

</details>

**依据 7 · 源码核查**：[packages/op-dsh/src/client/index.tsx:1122-1133](https://github.com/ZSeven-W/openpencil/blob/5242fb93355f3b62bc9b8449b0af6069e1cc3a49/packages/op-dsh/src/client/index.tsx#L1122-L1133)

按工具名注册视图。

<details>
<summary>查看原文（12行）</summary>

```text
  for (const toolName of [
    OPENPENCIL_RENDER_TOOL_NAME,
    OPENPENCIL_NEW_TOOL_NAME,
    OPENPENCIL_PIPELINE_BEGIN_TOOL_NAME,
    OPENPENCIL_PIPELINE_FINISH_TOOL_NAME,
    LEGACY_DESIGN_RENDER_TOOL_NAME,
  ]) {
    ctx.slots.inject('tool.call.toolview', () => ctx.slots.register(
      { name: 'tool.call.toolview', key: toolName },
      HostSyncedDesignRenderView,
    ))
  }
```

</details>

**依据 8 · 源码核查**：[packages/op-dsh/src/client/index.tsx:1023-1027](https://github.com/ZSeven-W/openpencil/blob/5242fb93355f3b62bc9b8449b0af6069e1cc3a49/packages/op-dsh/src/client/index.tsx#L1023-L1027)

多帧计数展示。

```text
          <div style={styles.meta}>
            {selectedFrame !== undefined ? <span>{selectedFrame.name ?? baseName(selectedFrame.path)}</span> : null}
            {frames.length > 1 ? <span>{frames.length} {copy.frames}</span> : null}
            {grant.renderer !== undefined ? (
              <span title={grant.rendererBinary}>{grant.renderer}{grant.fidelity === undefined ? '' : ` · ${grant.fidelity}`}</span>
```

#### 缺口

- 复杂字体与嵌入资源是否还原未验证。
  **影响**：不能把精确路径标签等同于像素一致。
  **进一步探讨**：准备含替代字体与嵌图的双帧样稿，逐帧比对原编辑器。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 保存何时真正落盘？

**研究主题**：工程质量与复用、缺陷与关键质疑、功能与机制

#### 完整回答

可编辑卡片只提供编辑入口。作者要求显式保存，服务端还要校验会话、文档字段及修订号格式。保存前重新读取文件与基线摘要比较，外部更改会得到冲突，匹配后才写回、尝试移除恢复记录、更新基线并返回摘要。把比较放在宿主侧有助于拦截旧卡片，但读后再写不等于跨进程全程锁定，不能替代版本管理。冲突时先保留两份内容，重新打开最新文件再人工合并。

#### 证据与依据

**依据 1 · 源码核查**：[packages/op-dsh/src/tool.ts:247-249](https://github.com/ZSeven-W/openpencil/blob/5242fb93355f3b62bc9b8449b0af6069e1cc3a49/packages/op-dsh/src/tool.ts#L247-L249)

编辑与自动打开分别控制。

```text
        editable: args.editable === true,
        ...(args.editable === true && args.autoOpen === true ? { autoOpenEditor: true } : {}),
        document,
```

**依据 2 · 源码核查**：[packages/op-dsh/src/index.ts:390-395](https://github.com/ZSeven-W/openpencil/blob/5242fb93355f3b62bc9b8449b0af6069e1cc3a49/packages/op-dsh/src/index.ts#L390-L395)

托管路由。

```text
    const detachEditor = editorHost.attachRoute()
    const disposeEditorRoute = webServer.register({
      kind: 'prefix',
      path: EDITOR_ROUTE_PREFIX,
      handler: (req, res) => editorHost.handle(req, res),
    })
```

**依据 3 · 作者声明**：[packages/op-dsh/README.zh.md:203-203](https://github.com/ZSeven-W/openpencil/blob/5242fb93355f3b62bc9b8449b0af6069e1cc3a49/packages/op-dsh/README.zh.md#L203-L203)

作者要求显式保存。

```text
仅在已有的活动画布上使用 `openpencil_create` 与 `openpencil_edit`。在编辑器执行保存（Save）操作之前，它们的编辑都保持未保存状态。
```

**依据 4 · 源码核查**：[packages/op-dsh/src/editor-host.ts:1218-1232](https://github.com/ZSeven-W/openpencil/blob/5242fb93355f3b62bc9b8449b0af6069e1cc3a49/packages/op-dsh/src/editor-host.ts#L1218-L1232)

检查与更新顺序。

<details>
<summary>查看原文（15行）</summary>

```text
        if (typeof value !== 'object' || value === null || Array.isArray(value)) throw new HttpError(400, 'editor save request is invalid')
        const record = value as Record<string, unknown>
        if (record.sessionId !== id || typeof record.docJson !== 'string') throw new HttpError(400, 'editor save request is incomplete')
        if (
          typeof record.generation !== 'number' || !Number.isSafeInteger(record.generation) || record.generation < 0
          || typeof record.revision !== 'number' || !Number.isSafeInteger(record.revision) || record.revision < 0
        ) throw new HttpError(400, 'editor save revision is invalid')
        const current = await readSourceDocument(session.sourcePath)
        if (sha256(current) !== session.baselineSha256) {
          throw new HttpError(409, 'source changed outside this editor; save was stopped')
        }
        const nextHash = await atomicWriteDocument(session.sourcePath, record.docJson)
        await this.#recoveryStore.discardFor(session.sourcePath).catch(() => false)
        session.baselineSha256 = nextHash
        const now = Date.now()
```

</details>

**依据 5 · 源码核查**：[packages/op-dsh/src/editor-host.ts:1245-1248](https://github.com/ZSeven-W/openpencil/blob/5242fb93355f3b62bc9b8449b0af6069e1cc3a49/packages/op-dsh/src/editor-host.ts#L1245-L1248)

成功返回摘要。

```text
        json(res, 200, {
          ok: true,
          sha256: nextHash,
          ...(successor === undefined ? {} : {
```

#### 缺口

- 并发写入和异常关闭后恢复结果未知。
  **影响**：不宜在唯一原稿操作。
  **进一步探讨**：用副本模拟外部改动，记录冲突前后文件摘要和恢复记录。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 试用要承担什么？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

只对已有 OpenPencil 和兼容宿主的团队建议用副本试验。管理员核对 Node、工具和文件服务、沙箱策略及 UI 插槽，设计者用相同样稿记录导出、逐帧复核和重新打开的时间。缺精确导出器时可做方向讨论，不能做最终交付。单次核对静态稿用截图更简单。停用前先保存并回读，插件反序执行清理并不保证用户资源删除，需另查私有目录。按一次帧完整且回读一致的交接分摊本地渲染资源、会话账单和人工返工。

#### 证据与依据

**依据 1 · 源码核查**：[packages/op-dsh/package.json:21-24](https://github.com/ZSeven-W/openpencil/blob/5242fb93355f3b62bc9b8449b0af6069e1cc3a49/packages/op-dsh/package.json#L21-L24)

运行时要求。

```text
  "engines": {
    "node": ">=24.11.0"
  },
  "main": "lib/index.js",
```

**依据 2 · 源码核查**：[packages/op-dsh/src/index.ts:100-100](https://github.com/ZSeven-W/openpencil/blob/5242fb93355f3b62bc9b8449b0af6069e1cc3a49/packages/op-dsh/src/index.ts#L100-L100)

宿主服务。

```text
export const inject = ['tools', 'sessions', 'fs', 'sandboxPolicy']
```

**依据 3 · 作者声明**：[packages/op-dsh/README.zh.md:223-227](https://github.com/ZSeven-W/openpencil/blob/5242fb93355f3b62bc9b8449b0af6069e1cc3a49/packages/op-dsh/README.zh.md#L223-L227)

作者验证范围和私有目录，未独立复测。

```text
编辑器面板已在官方 DSH 桌面版 `0.2.1-rc.3` 上完成验证：打开画布、修改图层名、保存并回读文件、重新打开编辑器，以及重启 DSH 后打开新卡片。本次实机验证范围为编辑器面板流程。

启动过程使用可安全应对慢速挂载的 listening handshake：只有在随包宿主报告已绑定地址后才开始就绪探测。无需安装桌面版 OpenPencil。

托管编辑器的设置与用户资源保存在 `DSH_HOME` 下的私有目录，并按固定的运行时版本和源码修订隔离；不会读取或改写独立 OpenPencil 应用的设置文件。
```

**依据 4 · 源码核查**：[packages/op-dsh/src/index.ts:406-410](https://github.com/ZSeven-W/openpencil/blob/5242fb93355f3b62bc9b8449b0af6069e1cc3a49/packages/op-dsh/src/index.ts#L406-L410)

卸载清理入口。

```text

  ctx.logger.info(`dsh-openpencil mounted (${OPENPENCIL_TOOL_NAMES.join(' + ')}; viewer assets: ${viewerAssets.available ? 'ready' : 'unavailable'}; editor: ${editorHost.available ? 'ready' : 'unavailable'})`)
  return async () => {
    for (const dispose of disposers.reverse()) await dispose()
    await Promise.all([disposeDesignDraftTools(), disposeEditorHost()])
```

#### 缺口

- 导出器安装与生成耗时无对照。
  **影响**：不能证明低成本。
  **进一步探讨**：采用同一设计和模型对照截图路径，分记资源、账单与人工分钟。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样降低错用预览的风险？

**研究主题**：新假设与验证

#### 完整回答

可把导出方式、已核帧数和保存后回读摘要组成验收记录，专门区分低保真预览、未看完和未保存。已有警告对熟悉工具者可能足够，额外填写反而碍事。

#### 证据与依据

**依据 1 · 源码核查**：[packages/op-dsh/src/tool.ts:242-247](https://github.com/ZSeven-W/openpencil/blob/5242fb93355f3b62bc9b8449b0af6069e1cc3a49/packages/op-dsh/src/tool.ts#L242-L247)

已有保真与帧字段。

```text
        renderer,
        rendererBinary,
        fidelity,
        warnings,
        ...(frames === undefined ? {} : { frames, frameCount: frames.length }),
        editable: args.editable === true,
```

**依据 2 · 源码核查**：[packages/op-dsh/src/editor-host.ts:1245-1248](https://github.com/ZSeven-W/openpencil/blob/5242fb93355f3b62bc9b8449b0af6069e1cc3a49/packages/op-dsh/src/editor-host.ts#L1245-L1248)

保存摘要可供对照。

```text
        json(res, 200, {
          ok: true,
          sha256: nextHash,
          ...(successor === undefined ? {} : {
```

#### 缺口

- 减少误交付的效果未知。
  **影响**：不视为现成功能。
  **进一步探讨**：混排降级预览、漏帧和外部改动，对照原卡片比较错签率与耗时，无改善即舍弃。

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
