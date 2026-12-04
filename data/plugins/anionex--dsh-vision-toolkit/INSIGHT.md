# DSH Vision Toolkit

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[1490743](https://github.com/Anionex/dsh-vision-toolkit/tree/1490743f3b394589257b4568d2c4753f2c088d03)

<!-- BEGIN META -->
[![GitHub ★ 962](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=962&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Anionex/dsh-vision-toolkit) [![npm 30d 12,465](https://img.shields.io/static/v1?label=npm+30d&message=12%2C465&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@anionex/dsh-vision-toolkit) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@anionex/dsh-vision-toolkit)
<!-- END META -->

> **功能**：为文本模型按需开放截图解读、像素定位和本地视觉产物处理。

> **亮点**：文本模型用户需要在一组公开截图中找文字或目标时，可以查看定位结果和标注产物，再自己确认。 Skill 和激活工具注册可先于运行时准备完成。视觉调用按需等待就绪，定位返回检查图片尺寸，Windows 受限工作区可使用独立并检查权限的产物目录。 见 [Q01](#research-q01) 与 [Q02](#research-q02)。

> **主要限制**：远端定位仍依赖配置服务，裁剪等本地调用则不要求视觉服务凭据。Windows 新增存储策略需要实际 ACL 和读回验证，坐标有效范围仅能约束格式。 见 [Q03](#research-q03)。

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
  - [Q01 · 谁需要在截图上用可见标注核对候选位置？](#detail-section-11)
  - [Q02 · 工具被发现之后，视觉运行时怎样准备和处理失败？](#detail-section-12)
  - [Q03 · Windows 目录与外部服务有哪些独立前提？](#detail-section-13)
  - [Q04 · 对照当前图像身份能否阻止误用旧框？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：文本模型用户需要在一组公开截图中找文字或目标时，可以查看定位结果和标注产物，再自己确认。 见 [Q01](#research-q01)。

人工看截图、单独的本地裁剪工具及可选视觉服务。之前 41e5f3d59fce0d122908864552513f5828024c6c 已有按 Agent 开放与延后准备，包含坐标、标注和宿主认证边界。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| Skill | 视觉任务入口指南 | 未核对当前宿主实装 |
| 模型工具 | 查看、定位和处理截图 | 按需开放、远端功能需配置 |
| 界面 | 设置和可查看产物 | 依赖实际存储和宿主能力 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 相容的 DSH 与 Python 环境 | 是 | 工具运行时 | 设置保留可修复 |
| 配置的视觉服务 | 部分调用 | 解读与目标定位 | 只验证本地模式 |
| 有权限的工作区或回退位置 | 是 | 保存与访问产物 | 核对存储后再用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 固定非敏感样图与人工框 | 已知尺寸与目标位置 |
| 试用 | 先查看本地裁剪、再谨慎比较远端标注 | 结果人工确认 |
| 退出 | 停用调用、清理试用目录 | 核对残留公开产物 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 初次 | 下载与本地准备 | 准备测试图片并核对服务 | 未测冷启动 |
| 持续 | 远端调用计费或本地处理 | 核对坐标准确和出站目的地 | 实际费用未知 |
| 退出 | 已有的产物文件 | 核对 Windows 落盘目录 | 实际清理未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 截图定位 | 固定源码解析范围和图框 | 真实正确率 |
| Windows 落盘 | 明确的受控回退和读写检查 | 系统策略适配及退出 |

> **思考**：远端定位仍依赖配置服务，裁剪等本地调用则不要求视觉服务凭据。Windows 新增存储策略需要实际 ACL 和读回验证，坐标有效范围仅能约束格式。 见 [Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：文本模型用户需要在一组公开截图中找文字或目标时，可以查看定位结果和标注产物，再自己确认。 Skill 和激活工具注册可先于运行时准备完成。视觉调用按需等待就绪，定位返回检查图片尺寸，Windows 受限工作区可使用独立并检查权限的产物目录。 见 [Q01](#research-q01) 与 [Q02](#research-q02)。

Skill 和激活工具注册可先于运行时准备完成。视觉调用按需等待就绪，定位返回检查图片尺寸，Windows 受限工作区可使用独立并检查权限的产物目录。 见 [Q02](#research-q02)。

<a id="detail-section-5"></a>

### 1.4 主要限制

远端定位仍依赖配置服务，裁剪等本地调用则不要求视觉服务凭据。Windows 新增存储策略需要实际 ACL 和读回验证，坐标有效范围仅能约束格式。 见 [Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

经常用 DSH 文本模型核对公开界面截图的人，可以先用单张定尺样图检查标注与选中目标。相对切到另一工具并手工记录像素坐标，这个插件在会话内交付候选定位和预览，但试用前要确认远端服务、文件保存位置和费用。若目标标错、网络目的地无法确认或 Windows 产物读回不符合预期，就停用视觉调用并回到原图和本地手工检查。 见 [Q03](#research-q03)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持以下组件机制和可控试用条件，实际宿主功能及效果未执行。

- 已检查：作者 README、包清单、源码路径 package.json、src/tools.ts、src/runtime.ts、src/index.ts、src/paths.ts、src/windows-fallback-storage.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：以固定源码的所列分支作为分析边界，未执行目标或其测试。
- 下一步：先标记人工已知同一目标的截图版本，比较只查看像素框与消费前额外核对图像内容标识的两条路径。记录使用过期框、正确定位和额外操作时间；若旧框继续被同样采用，或者仅增加核对成本且正确率无增益，则拒绝假设。

**分析版本**

- **仓库**：[Anionex/dsh-vision-toolkit](https://github.com/Anionex/dsh-vision-toolkit)
- **版本号**：0.1.54（[固定提交 1490743](https://github.com/Anionex/dsh-vision-toolkit/tree/1490743f3b394589257b4568d2c4753f2c088d03)）
- **版本日期**：2026-11-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

为消费定位结果增加原图与当前图片的版本一致性核对，测用错截图的比例。若正确率未改善或旧结果仍被同样采用，则否证方案。 见 [Q04](#research-q04)。

先标记人工已知同一目标的截图版本，比较只查看像素框与消费前额外核对图像内容标识的两条路径。记录使用过期框、正确定位和额外操作时间；若旧框继续被同样采用，或者仅增加核对成本且正确率无增益，则拒绝假设。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 28 | 3785 | — | — | 42272 |
| .md | example | 2 | 140 | — | — | 1215 |
| .js | source | 26 | 12356 | 11241 | 1130 | — |
| .mjs | source | 12 | 1024 | 915 | 23 | — |
| .ts | source | 35 | 14403 | 12401 | 1168 | — |
| .tsx | source | 2 | 2461 | 2161 | 151 | — |
| .ts | test | 38 | 13690 | 12403 | 266 | — |
| .tsx | test | 1 | 17 | 12 | 2 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/Anionex/dsh-vision-toolkit/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：新版 Vision Toolkit 对本地公开截图的按需解读保留了哪些就绪和正确性边界，Windows 产物落点的变化如何影响试用？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 谁需要在截图上用可见标注核对候选位置？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

需要在 DSH 文本模型处理中从公开截图定位目标的人可以读取候选框和预览，检查模型输出是否对应所指元素。相对人工工具切换，把文字请求、框和预览纳入同一上下文。上一版已有该增量，新版本的 Windows 路径变化主要影响产物能否保存，坐标语义的任务标准未变。坐标格式与真实定位正确是分开的。

#### 证据与依据

**依据 1 · 源码核查**：[src/tools.ts:244-262](https://github.com/Anionex/dsh-vision-toolkit/blob/1490743f3b394589257b4568d2c4753f2c088d03/src/tools.ts#L244-L262)

定位输入与预期像素结果。

<details>
<summary>查看原文（19行）</summary>

```text
      description: 'Locate one named target and return pixel boxes in the analyzed image coordinates. '
        + 'Oversized images are auto-compressed to the configured limits; the returned image.width/image.height describe the analyzed copy. '
        + 'Set preview=true to deliver a labeled PNG. '
        + `Feed returned boxes directly to vision_crop or automation tools. ${UNTRUSTED_EVIDENCE_NOTE} ` + WORKSPACE_NOTE,
      parameters: {
        image: { type: 'string', required: true, description: 'Image path.' },
        target: { type: 'string', required: true, description: 'One particular thing to locate, e.g. "the send button".' },
        region: { type: 'string', description: `${REGION_NOTE} Search only this area.` },
        preview: { type: 'boolean', description: 'Generate a labeled bounding-box PNG artifact.' },
        previewOutput: { type: 'string', description: 'Optional preview filename inside the managed artifact directory; .png only.' },
        timeoutMs: { type: 'integer', description: TIMEOUT_NOTE },
      },
      output: {
        schema: {
          type: 'object', additionalProperties: false, properties: {
            target: { type: 'string', required: true },
            image: requiredImageInfoSchema,
            imageWidth: { type: 'integer', required: true },
            imageHeight: { type: 'integer', required: true },
```

</details>

**依据 2 · 源码核查**：[src/runtime.ts:1367-1406](https://github.com/Anionex/dsh-vision-toolkit/blob/1490743f3b394589257b4568d2c4753f2c088d03/src/runtime.ts#L1367-L1406)

验证图框范围和可选标注产物。

<details>
<summary>查看原文（40行）</summary>

```text
        || y2 <= y1
        || x2 > width
        || y2 > height
      ) {
        throw new VisionToolkitError('output', `upstream returned an out-of-range box for ${width}x${height}`)
      }
    }
  }

  private async locate(
    request: LocateRequest,
    options: ToolCallOptions,
    operation: OperationContext,
    tool: 'ground' | 'detect',
  ): Promise<{ image: ImageInfo; elements: LocatedElement[] }> {
    if (request.target.trim().length === 0) throw new VisionToolkitError('input', 'target must not be empty')
    if (request.region !== undefined) parseRegion(request.region)
    const policy = await this.pathPolicy(options.workspace)
    const image = await this.validateImage(request.image, policy, operation)
    this.accountImage(image, operation)
    const env = await this.resolveVisionEnv()
    const result = await this.runUpstream(tool, [
      image.path,
      request.target,
      ...(request.region !== undefined ? ['--region', request.region] : []),
    ], operation, env)
    const elements = parseLocationOutput(result.stdout)
    this.validateLocations(elements, image.width, image.height)
    return { image, elements }
  }

  /** ground: locate one named target and return pixel boxes. */
  async ground(request: LocatePreviewRequest, options: ToolCallOptions): Promise<GroundResult> {
    return this.runOperation('vision_ground', options, async (operation) => {
      const { image, elements } = await this.locate(request, options, operation, 'ground')
      const labeled = elements.map(element => ({ label: element.label ?? request.target, box: element.box }))
      const preview = request.preview === true
        ? await this.annotateLocations('vision_ground', image, labeled, request.previewOutput, await this.pathPolicy(options.workspace), operation)
        : undefined
      return {
```

</details>

#### 缺口

- 没有人工标注对照样本
  **影响**：无法估计准确率
  **进一步探讨**：用公开界面样图和人工框对照

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 工具被发现之后，视觉运行时怎样准备和处理失败？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

固定源码先校验打包上游，再启动可取消的后台准备，并注册 Skill 与激活工具。后者生成实际工具时得到等待运行时的回调。因此看得到激活入口并不证明 Python 或服务已经可用。准备失败写诊断并保持设置；重新配置失败保持之前的运行时。在旧稿的前后台分离上，新版也对存储配置读回和持久历史作独立更新。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:78-124](https://github.com/Anionex/dsh-vision-toolkit/blob/1490743f3b394589257b4568d2c4753f2c088d03/src/index.ts#L78-L124)

激活、挂载、后台准备与失败。

<details>
<summary>查看原文（47行）</summary>

```text
  const ensureOperational = (): void => {
    if (lifecycle.signal.aborted || operationalDisposers !== undefined) return
    const exposure = new VisionToolExposure(ctx, () => createVisionTools(
      signal => manager.whenReady(signal),
      value => artifacts.presentationMeta(value),
      lifecycle.signal,
    ))
    let activationTool: (() => void) | undefined
    let exposureDisposer: (() => void) | undefined
    let skill: (() => void) | undefined
    try {
      activationTool = ctx.tools.register(exposure.activationTool)
      skill = ctx.skills.register(VISION_SKILLS_SKILL)
      exposureDisposer = exposure.install()
      operationalDisposers = { activationTool, exposure: exposureDisposer, skill }
    } catch (error) {
      exposureDisposer?.()
      if (skill !== undefined) skill()
      activationTool?.()
      throw error
    }
  }

  const initialConfig = await storageHistory.restore(settings.get())
  // Verify the shipped Skill/tool implementation before discovery. Interpreter
  // probing, downloads and installation are cancellable background work.
  await verifyBundledUpstream()
  const preparation = manager.start(initialConfig, candidate => persistStorageHistory(candidate.config, false))
  ensureOperational()
  void preparation.then(() => {
    if (lifecycle.signal.aborted) return
    ensureOperational()
    variants.reconcile()
  }).catch(async error => {
    if (lifecycle.signal.aborted || manager.ready) return
    const resolvedInitial = resolveConfig(initialConfig)
    if (resolvedInitial.storageDir === undefined
      || manager.validatedStorageGeneration()?.storageDir === resolvedInitial.storageDir) {
      await persistStorageHistory(initialConfig, false)
    }
    const message = error instanceof Error ? error.message : String(error)
    ctx.logger.error(
      'dsh-vision-toolkit %s: runtime preparation failed; visual calls report this failure. Settings remain available for repair. %s',
      PLUGIN_VERSION,
      message,
    )
  })
```

</details>

**依据 2 · 源码核查**：[src/index.ts:161-184](https://github.com/Anionex/dsh-vision-toolkit/blob/1490743f3b394589257b4568d2c4753f2c088d03/src/index.ts#L161-L184)

重新配置保留旧运行时以及退出生命周期。

<details>
<summary>查看原文（24行）</summary>

```text
        const message = prepared.persistenceError instanceof Error
          ? prepared.persistenceError.message
          : String(prepared.persistenceError)
        ctx.logger.warn('dsh-vision-toolkit: activating Settings without persisting internal storage history. %s', message)
      }
      if (prepared.config === undefined) return
      const candidate = await storageHistory.restore(prepared.config)
      await manager.reconfigure(
        candidate,
        generation => persistStorageHistory(
          generation.config,
          prepared.requiresDurableStorageHistory === true,
        ),
      )
      ensureOperational()
      variants.reconcile()
    } catch (error) {
      const message = error instanceof Error ? error.message : String(error)
      ctx.logger.error('dsh-vision-toolkit: keeping the previous runtime after a refused Settings generation. %s', message)
    }
  }))

  return () => {
    lifecycle.abort()
```

</details>

#### 缺口

- 未跑目标环境首次准备流程
  **影响**：无法决定冷启动时间或各种缺包故障
  **进一步探讨**：隔离环境只看准备和失败的明确回执

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · Windows 目录与外部服务有哪些独立前提？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

新版路径策略可以在 Windows 的受限工作区使用单独的私有回退位置，权限检查失败、目录解析变化或该位置不可用都能拒绝继续。图像数据的去向仍取决于具体操作，视觉服务凭据在远端动作边界解析，本地裁剪可独立试验。上一版讨论的宿主 Web 认证、网络和坐准确仍须在采用真实数据前复核；抽查素材状态不预设真实兼容或空费用。

#### 证据与依据

**依据 1 · 源码核查**：[src/paths.ts:280-307](https://github.com/Anionex/dsh-vision-toolkit/blob/1490743f3b394589257b4568d2c4753f2c088d03/src/paths.ts#L280-L307)

回退前提与拒绝。

<details>
<summary>查看原文（28行）</summary>

```text
  let workspace: string
  try {
    workspace = await realpath(visibleWorkspace)
  } catch (error) {
    throw new VisionToolkitError('path', `workspace is not accessible: ${workspaceRaw}`, { cause: error })
  }

  if (storageDirRaw === undefined || storageDirRaw.trim().length === 0) {
    const visibleRoot = join(visibleWorkspace, '.dsh-vision-toolkit')
    try {
      const root = await managedDirectory(workspace, visibleRoot, 'plugin storage directory')
      if (windowsFallbackEnabled(options)) await probeWorkspaceStorage(root)
      return { workspace, root, visibleRoot }
    } catch (error) {
      if (workspacePermissionError(error)) {
        if (windowsFallbackEnabled(options)) {
          const fallback = await findWindowsFallbackStorage(fallbackWorkspaceId(workspace), true)
          if (fallback === undefined) throw new VisionToolkitError('path', 'Private Windows fallback storage is unavailable')
          const root = await realpath(fallback)
          if (relative(fallback, root) !== '') {
            throw new VisionToolkitError('path', `Windows fallback storage changed after permission validation: ${fallback}`)
          }
          return { workspace, root, visibleRoot: fallback }
        }
        const guidance = process.platform === 'win32'
          ? ' On Windows, leave storageDir blank. Enable Windows workspace fallback in Settings to keep using this workspace.'
          : ''
        throw new VisionToolkitError(
```

</details>

**依据 2 · 源码核查**：[src/windows-fallback-storage.ts:173-214](https://github.com/Anionex/dsh-vision-toolkit/blob/1490743f3b394589257b4568d2c4753f2c088d03/src/windows-fallback-storage.ts#L173-L214)

明确校验结果和后续文件、目录检查。

<details>
<summary>查看原文（42行）</summary>

```text
      timeout: 10_000,
      windowsHide: true,
    })
    const root = stdout.trim()
    if (root === '' && !create) return undefined
    if (!win32.isAbsolute(root) || !isWindowsFallbackStorageRoot(root) || basename(dirname(root)).toLowerCase() !== workspaceId) {
      throw new Error('Windows ACL check did not return the expected private path')
    }
    return root
  } catch (cause) {
    // execFile's error message includes the entire encoded script. Retain the
    // verifier diagnostics (or process exit status) without that command text.
    const failure = cause instanceof Error && 'cmd' in cause
      ? new Error(
          ('stderr' in cause && typeof cause.stderr === 'string' && cause.stderr.trim().slice(0, 2_000))
          || `Windows PowerShell failed (${String('code' in cause ? cause.code : 'unknown exit status')})`,
        )
      : cause
    throw new VisionToolkitError('path', 'Could not verify private Windows fallback storage. Choose a writable session workspace and retry.', { cause: failure })
  }
}

/** Resolve the private per-workspace root, or only look it up for historical inputs. */
export function findWindowsFallbackStorage(workspaceId: string, create: boolean): Promise<string | undefined> {
  return verifyStorage(workspaceId, create)
}

async function assertEntry(root: string, path: string, directory: boolean): Promise<void> {
  const verified = await verifyStorage(basename(dirname(root)).toLowerCase(), false, { path, directory })
  if (verified === undefined || win32.relative(verified, root) !== '') {
    throw new VisionToolkitError('path', 'Entry is outside verified Windows fallback storage')
  }
}

/** Revalidate already written fallback files before allowing tool or browser access. */
export function assertWindowsFallbackFile(root: string, file: string): Promise<void> {
  return assertEntry(root, file, false)
}

/** Revalidate a reused directory below the Windows fallback root before use. */
export function assertWindowsFallbackDirectory(root: string, directory: string): Promise<void> {
  return assertEntry(root, directory, true)
```

</details>

**依据 3 · 源码核查**：[src/runtime.ts:885-897](https://github.com/Anionex/dsh-vision-toolkit/blob/1490743f3b394589257b4568d2c4753f2c088d03/src/runtime.ts#L885-L897)

远端服务凭据的解析边界。

<details>
<summary>查看原文（13行）</summary>

```text
  /** Resolve the configured credential at the remote-operation boundary. */
  async resolveVisionEnv(): Promise<UpstreamEnvironment> {
    const resolved: ResolvedCredential | undefined = isBuiltInFreeVisionProvider(this.config.provider)
      ? { value: BUILT_IN_FREE_VISION_KEY, source: 'built-in' }
      : await resolveVisionCredential(this.ctx, this.config.provider.credential)
    if (resolved === undefined) {
      throw new VisionToolkitError(
        'config',
        `credential ${this.config.provider.credential} is not configured; set it through DSH credentials`,
      )
    }
    return this.visionEnv(resolved)
  }
```

</details>

**依据 4 · 源码核查**：[src/runtime.ts:1439-1451](https://github.com/Anionex/dsh-vision-toolkit/blob/1490743f3b394589257b4568d2c4753f2c088d03/src/runtime.ts#L1439-L1451)

本地裁剪入口。

<details>
<summary>查看原文（13行）</summary>

```text

  /** crop: cut a pixel box into its own image file without requiring a credential. */
  async crop(request: CropRequest, options: ToolCallOptions): Promise<CropResult> {
    return this.runOperation('vision_crop', options, async (operation) => {
      const region = parseRegion(request.region)
      if (request.scale !== undefined && (!Number.isInteger(request.scale) || request.scale < 1 || request.scale > 8)) {
        throw new VisionToolkitError('input', 'crop: scale must be an integer between 1 and 8')
      }
      const policy = await this.pathPolicy(options.workspace)
      const image = await this.validateImage(request.image, policy, operation)
      this.accountImage(image, operation)
      const sourceExtension = extname(image.originalPath).toLowerCase()
      const stem = basename(image.originalPath, sourceExtension)
```

</details>

#### 缺口

- 未在 Windows、Desktop 代理或真实模型服务运行
  **影响**：无法核实本机权限、真正出站和现金成本
  **进一步探讨**：用无敏感样图分别验证目录权限、本地及远端角色

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 对照当前图像身份能否阻止误用旧框？

**研究主题**：新假设与验证

#### 完整回答

先标记人工已知同一目标的截图版本，比较只查看像素框与消费前额外核对图像内容标识的两条路径。记录使用过期框、正确定位和额外操作时间；若旧框继续被同样采用，或者仅增加核对成本且正确率无增益，则拒绝假设。

#### 证据与依据

**依据 1 · 源码核查**：[src/runtime.ts:1367-1406](https://github.com/Anionex/dsh-vision-toolkit/blob/1490743f3b394589257b4568d2c4753f2c088d03/src/runtime.ts#L1367-L1406)

现有边界验证对应输入尺寸和输出标注。

<details>
<summary>查看原文（40行）</summary>

```text
        || y2 <= y1
        || x2 > width
        || y2 > height
      ) {
        throw new VisionToolkitError('output', `upstream returned an out-of-range box for ${width}x${height}`)
      }
    }
  }

  private async locate(
    request: LocateRequest,
    options: ToolCallOptions,
    operation: OperationContext,
    tool: 'ground' | 'detect',
  ): Promise<{ image: ImageInfo; elements: LocatedElement[] }> {
    if (request.target.trim().length === 0) throw new VisionToolkitError('input', 'target must not be empty')
    if (request.region !== undefined) parseRegion(request.region)
    const policy = await this.pathPolicy(options.workspace)
    const image = await this.validateImage(request.image, policy, operation)
    this.accountImage(image, operation)
    const env = await this.resolveVisionEnv()
    const result = await this.runUpstream(tool, [
      image.path,
      request.target,
      ...(request.region !== undefined ? ['--region', request.region] : []),
    ], operation, env)
    const elements = parseLocationOutput(result.stdout)
    this.validateLocations(elements, image.width, image.height)
    return { image, elements }
  }

  /** ground: locate one named target and return pixel boxes. */
  async ground(request: LocatePreviewRequest, options: ToolCallOptions): Promise<GroundResult> {
    return this.runOperation('vision_ground', options, async (operation) => {
      const { image, elements } = await this.locate(request, options, operation, 'ground')
      const labeled = elements.map(element => ({ label: element.label ?? request.target, box: element.box }))
      const preview = request.preview === true
        ? await this.annotateLocations('vision_ground', image, labeled, request.previewOutput, await this.pathPolicy(options.workspace), operation)
        : undefined
      return {
```

</details>

#### 缺口

- 图像身份与消费检查未实现或未验
  **影响**：不能主张任务正确率已改善
  **进一步探讨**：同一公开界面的相邻版本用人工框作对照

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
