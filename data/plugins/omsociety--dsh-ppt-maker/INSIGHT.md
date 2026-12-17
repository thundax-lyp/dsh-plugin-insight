# PPT 创客

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[8f44ba4](https://github.com/OMSociety/dsh-ppt-maker/tree/8f44ba4f0e5fe261e7ff12db69920d7f1e642cc2)

<!-- BEGIN META -->
[![GitHub ★ 37](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=37&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/OMSociety/dsh-ppt-maker) [![npm 30d 9,368](https://img.shields.io/static/v1?label=npm+30d&message=9%2C368&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ppt-maker) [![最新发布 2026-12-13](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-13&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ppt-maker)
<!-- END META -->

> **功能**：将演示文稿转为可协作修改的 PPTD 工程，支持导入检查、侧栏改稿、全页质检和 PPTX、PDF 导出。

> **亮点**：把导入损失、编辑冲突和质检覆盖分别记录，方便多人接手和检查成品。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：导出能跳过质检，结构回读也不能证明版式正确。PDF 失败时 PPTX 可能已写入。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 接手旧演示文稿，导入成功就能放心改稿吗？](#detail-section-11)
  - [Q02 · 同事在侧栏改了一页，旧的模型修改和质检还能沿用吗？](#detail-section-12)
  - [Q03 · 同时导出两种格式，失败后要从哪里恢复？](#detail-section-13)
  - [Q04 · 相比直接用 PowerPoint，什么稿件适合这样改？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：团队接手旧稿，需要模型批改并保留人工复核与交付证据。

直接用 PowerPoint 修改可避免工程转换，批量改稿和检查版本要自行协调。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 技能 | 制稿步骤 | 需技能服务 |
| 模型工具 | 工程及导出 | 需可写目录 |
| 界面 | 侧栏改稿 | 需客户端 |
| 宿主路由 | 工作台服务 | 依赖网页服务 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 和工具服务 | 必需 | 编辑工程 | 无模型入口 |
| 办公引擎 | 渲染需要 | 预览与检查 | 需排查环境 |
| Python 3.10+ | SVG 页面需要 | 处理矢量页 | 避免该类页面 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 导入 | 保留原件并查看损失 | 核对关键图形 |
| 改稿 | 按当前版本提交 | 冲突则重读 |
| 质检 | 检查全页 | 修复后再检 |
| 发布 | 分别打开输出 | 核对目标软件显示 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 安装 | 作者称引擎每平台约 183 MB | 检查依赖 | 下载时间未知 |
| 编辑 | 模型及渲染成本未知 | 核对导入和字体 | 随页数变化 |
| 恢复 | 重导成本未知 | 检查已有文件 | 返工量未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 版本 | 可拒绝陈旧修改 | 真实多人体验 |
| 导出 | 回读结构 | 排版与数据正确性 |

> **思考**：导出能跳过质检，结构回读也不能证明版式正确。PDF 失败时 PPTX 可能已写入。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把导入损失、编辑冲突和质检覆盖分别记录，方便多人接手和检查成品。[Q01](#research-q01) [Q02](#research-q02)

编辑用修订号防止覆盖，发布用内容指纹验证质检时效，多格式输出需分别确认。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

导出能跳过质检，结构回读也不能证明版式正确。PDF 失败时 PPTX 可能已写入。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

用旧稿副本试改并检查全页报告。关键对象丢失时回到原软件修订。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对工程和发布流程，未实测导入还原或跨软件排版。

- 已检查：作者 README、包清单、源码路径 src/index.ts、README.md、src/tools/import.ts、src/tools/edit.ts、src/core/project/store.ts、src/tools/export.ts、src/core/release/release.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：关注导入、编辑与导出，未覆盖全部主题和字体。
- 下一步：逐项比较导入报告、成品页、质检状态与两类文件。

**分析版本**

- **仓库**：[OMSociety/dsh-ppt-maker](https://github.com/OMSociety/dsh-ppt-maker)
- **版本号**：2.3.0（[固定提交 8f44ba4](https://github.com/OMSociety/dsh-ppt-maker/tree/8f44ba4f0e5fe261e7ff12db69920d7f1e642cc2)）
- **版本日期**：2026-12-14（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

将导入异常对应到成品页，比较查漏时间与遗漏对象数。[Q04](#research-q04)

逐项比较导入报告、成品页、质检状态与两类文件。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 51 | 7062 | — | — | 132135 |
| .ts | source | 93 | 21124 | 17239 | 2558 | — |
| .tsx | source | 14 | 3469 | 3049 | 259 | — |
| .js | source | 2 | 177495 | 175105 | 2703 | — |
| .mjs | source | 17 | 2063 | 1568 | 342 | — |
| .cjs | test | 1 | 71 | 66 | 2 | — |
| .ts | test | 76 | 12026 | 10400 | 657 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/OMSociety/dsh-ppt-maker/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/OMSociety/dsh-ppt-maker/issues?q=is%3Aissue+created%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/OMSociety/dsh-ppt-maker/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：团队接手旧 PPT 并在 DSH 改稿后，何时可以交付？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 接手旧演示文稿，导入成功就能放心改稿吗？

**研究主题**：场景与需求、功能与机制、依赖、兼容与流程

#### 完整回答

插件注册创建、编辑、渲染等十二种工具，宿主具备技能服务和说明文件时另注册技能。团队可导入旧稿到独立工程，侧栏和模型围绕同一工程修改。导入结果即使为成功，也会分别报告未转换和降级对象。先保留原件，对照报告查复杂图形，避免在缺失的内容上继续加工。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:233-249](https://github.com/OMSociety/dsh-ppt-maker/blob/8f44ba4f0e5fe261e7ff12db69920d7f1e642cc2/src/index.ts#L233-L249)

技能前提与正文

<details>
<summary>查看原文（17行）</summary>

```text
function registerSkill(ctx: ApplyCtx): () => void {
  if (!ctx.skills || !existsSync(SKILL_FILE)) return () => {}
  try {
    const source = readFileSync(SKILL_FILE, 'utf8')
    const frontmatter = readSkillFrontmatter(source)
    const body = source.replace(/^---\r?\n[\s\S]*?\r?\n---\r?\n?/, '')
    const off = ctx.skills.register({
      name: frontmatter.name,
      description: frontmatter.description,
      ...(frontmatter.whenToUse !== undefined ? { whenToUse: frontmatter.whenToUse } : {}),
      content: body.trim(),
      // `register()` fills `provider` but not `source`, and the registry's load
      // path (SkillRegistry.get → validateDefinition) requires both to be
      // strings — without `source` the skill catalogs fine and then throws on
      // first load.
      source: 'bundled',
      resourceBase: { kind: 'directory', path: SKILL_DIR }
```

</details>

**依据 2 · 源码核查**：[src/index.ts:268-280](https://github.com/OMSociety/dsh-ppt-maker/blob/8f44ba4f0e5fe261e7ff12db69920d7f1e642cc2/src/index.ts#L268-L280)

工具和路由

<details>
<summary>查看原文（13行）</summary>

```text
  for (const register of [
    registerCreateTool, registerThemesTool, registerEditTool, registerUndoTool,
    registerRedoTool, registerRenderTool, registerExportTool, registerCheckTool,
    registerSvgTool, registerImportTool, registerOpenTool, registerPatchTool
  ]) register(toolCtx)
  return armLazyTools(ctx, definitions)
}

export function apply(ctx: ApplyCtx): void {
  let cachedBridge: PptMakerHostBridge | undefined
  ctx.effect(() => registerToolSuite(ctx, () => cachedBridge))
  ctx.effect(() => registerSkill(ctx))
  registerRoutes(ctx)
```

</details>

**依据 3 · 作者声明**：[README.md:22-24](https://github.com/OMSociety/dsh-ppt-maker/blob/8f44ba4f0e5fe261e7ff12db69920d7f1e642cc2/README.md#L22-L24)

作者解释工程与侧栏

```text
**PPT 创客**把「做 PPT」拆成模型和人都能接手的一条工作链。模型通过十二个 `ppt_*` 工具建工程、写页面、渲染出真实成品图来自查、跑质检、导出；你在右侧栏的「PPT 工作台」里看到同一份工程，可以随时双击改字、拖页序、换图，改完模型接着做。

页面写在 **PPTD** 里：一种 YAML 格式的工程（`deck.pptd` 加每页一个 `pages/*.page`），人能读、模型能写，完整规格见 [`docs/pptd-spec.md`](docs/pptd-spec.md)。导出时插件用 [@office-kit/pptx](https://www.npmjs.com/package/@office-kit/pptx) 在本地构建最终 .pptx，并嵌入用到的字体，对方电脑没装这些字体也能正常显示。
```

**依据 4 · 源码核查**：[src/tools/import.ts:104-134](https://github.com/OMSociety/dsh-ppt-maker/blob/8f44ba4f0e5fe261e7ff12db69920d7f1e642cc2/src/tools/import.ts#L104-L134)

导入与两类明细

<details>
<summary>查看原文（31行）</summary>

```text
        const sourceAbs = path.resolve(cwd, source)
        try {
          await access(sourceAbs)
        } catch {
          throw new ProjectError('SourceNotFound', `源文件读不到：${sourceAbs}`, { status: 404 })
        }
        const targetDir =
          typeof args.targetDir === 'string' && args.targetDir !== ''
            ? args.targetDir
            : path.basename(source, path.extname(source))
        const open = args.open !== false

        const result = await reverseImport({
          cwd,
          source: sourceAbs,
          targetDir,
          sessionId: sessionIdOf(exec)
        })

        return {
          ok: true,
          ...await presentProject(ctx, exec, cwd, targetDir, { open, focus: open }),
          projectDir: path.relative(cwd, result.projectDir).replace(/\\/g, '/'),
          pageCount: result.pageCount,
          mediaCount: result.mediaCount,
          revision: await manifestRevisionOf(result.projectDir),
          dropped: result.dropped.length,
          degraded: result.degraded.length,
          droppedList: result.dropped,
          degradedList: result.degraded
        }
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 同事在侧栏改了一页，旧的模型修改和质检还能沿用吗？

**研究主题**：工程质量与复用、功能与机制、缺陷与关键质疑

#### 完整回答

编辑工具要求带基线版本，工程存储会对版本不符报错，应重读后再合并修改。导出另检查工程内容指纹。默认缺报告、内容已变、未通过或明确检查页列表漏页都会阻止发布。调用者可选择跳过质检，因此验收时还要读检查状态。

#### 证据与依据

**依据 1 · 源码核查**：[src/tools/edit.ts:60-70](https://github.com/OMSociety/dsh-ppt-maker/blob/8f44ba4f0e5fe261e7ff12db69920d7f1e642cc2/src/tools/edit.ts#L60-L70)

基线修订号

<details>
<summary>查看原文（11行）</summary>

```text
    execute: async (args, exec) => {
      try {
        const cwd = resolveSessionCwd(exec, ctx.sessions)
        const result = await editProject(cwd, {
          dir: args.dir as string,
          ops: args.ops as OpRecord[],
          baseRevision: requireBaseRevision(args, 'ppt_edit '),
          sessionId: sessionIdOf(exec)
        })
        const panel = await presentProject(ctx, exec, cwd, args.dir as string, { focus: false, wait: false })
        return { ok: true, revision: result.revision, appliedOps: result.appliedOps, warnings: result.warnings, merged: result.merged, ...panel }
```

</details>

**依据 2 · 源码核查**：[src/core/project/store.ts:666-675](https://github.com/OMSociety/dsh-ppt-maker/blob/8f44ba4f0e5fe261e7ff12db69920d7f1e642cc2/src/core/project/store.ts#L666-L675)

版本冲突

<details>
<summary>查看原文（10行）</summary>

```text
    const loaded = await loadProject(cwd, options.dir)
    const base = loaded.manifest.revision

    if (options.baseRevision !== undefined && options.baseRevision !== base) {
      throw new ProjectError('RevisionMismatch', `baseRevision 不匹配：期望 ${base}，收到 ${options.baseRevision}`, {
        status: 409,
        detail: { expected: base, actual: options.baseRevision }
      })
    }

```

</details>

**依据 3 · 源码核查**：[src/tools/export.ts:66-75](https://github.com/OMSociety/dsh-ppt-maker/blob/8f44ba4f0e5fe261e7ff12db69920d7f1e642cc2/src/tools/export.ts#L66-L75)

传递导出选项

<details>
<summary>查看原文（10行）</summary>

```text
        const dir = args.dir as string
        const out = args.out as string

        const pdf = typeof args.pdf === 'string' ? args.pdf : undefined
        const rel = await releaseProject(cwd, dir, { out, pdf, skipCheck: args.skipCheck === true })

        return {
          ok: true,
          path: rel.out,
          ...(rel.pdf ? { pdf: rel.pdf } : {}),
```

</details>

**依据 4 · 源码核查**：[src/core/release/release.ts:70-113](https://github.com/OMSociety/dsh-ppt-maker/blob/8f44ba4f0e5fe261e7ff12db69920d7f1e642cc2/src/core/release/release.ts#L70-L113)

指纹和覆盖校验

<details>
<summary>查看原文（44行）</summary>

```text
  let check: ReleaseResult['check']
  if (options.skipCheck === true) {
    check = { skipped: true }
  } else {
    const qa = pipeline.manifest.qaReport as { pass?: boolean; fingerprint?: string; pages?: number[] | null; issues?: Array<Record<string, unknown>> } | undefined
    if (!qa) {
      throw new ProjectError('QaReportMissing', '导出前需要先跑 ppt_check（当前没有质检落账）', {
        status: 409,
        detail: { hint: 'ppt_check(dir) → ppt_export(dir, out)' }
      })
    }
    if (qa.fingerprint !== fingerprint) {
      throw new ProjectError('StaleQaReport', '质检落账已过期：工程在上次 ppt_check 之后又有改动，请重新质检后再导出', {
        status: 409,
        detail: { qaFingerprint: qa.fingerprint ?? null, currentFingerprint: fingerprint }
      })
    }
    if (qa.pass !== true) {
      const blockers = (qa.issues ?? []).filter((issue) => issue.severity === 'blocker')
      throw new ProjectError('QaCheckFailed', `质检未通过：${blockers.length} 个 blocker，请按明细修复后重新 ppt_check`, {
        status: 409,
        detail: {
          blockers,
          report: `${dir.replace(/\\/g, '/').replace(/\/$/, '')}/manifest.json#qaReport`,
          hint: '修完 blocker → 重新 ppt_check(dir) → ppt_export(dir, out)'
        }
      })
    }
    // 证据覆盖：只检过部分页的落账不能放行整份导出——未检页的质量是未知数。
    if (Array.isArray(qa.pages) && qa.pages.length > 0) {
      const total = pipeline.pages.length
      const checked = new Set(qa.pages)
      const uncovered: number[] = []
      for (let p = 1; p <= total; p += 1) if (!checked.has(p)) uncovered.push(p)
      if (uncovered.length > 0) {
        throw new ProjectError(
          'QaCoverageIncomplete',
          `质检证据未覆盖全部页面：第 ${uncovered.join('、')} 页未检（共 ${total} 页）。请不带 pages 参数跑 ppt_check 做全页质检`,
          { status: 409, detail: { total, checkedPages: qa.pages, uncovered } }
        )
      }
    }
    check = { pass: true, fingerprint }
  }
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 同时导出两种格式，失败后要从哪里恢复？

**研究主题**：工程质量与复用、缺陷与关键质疑、功能与机制

#### 完整回答

发布代码重新加载生成的演示文稿字节，检查结构错误和幻灯片数量。即使跳过质检仍会回读，错误会阻止写入。两种输出都指定时先写 PPTX 后转 PDF。因此 PDF 报错要先核对磁盘上的 PPTX，再单独处理转换。结构校验无法确认排版、数据和播放效果，仍要在目标软件中检查。

#### 证据与依据

**依据 1 · 源码核查**：[src/core/release/release.ts:56-65](https://github.com/OMSociety/dsh-ppt-maker/blob/8f44ba4f0e5fe261e7ff12db69920d7f1e642cc2/src/core/release/release.ts#L56-L65)

结构回读

<details>
<summary>查看原文（10行）</summary>

```text
async function postflight(bytes: Uint8Array): Promise<PostflightResult> {
  const pres = await loadPresentation(bytes)
  const errors = validatePresentation(pres)
    .filter((i) => i.severity === 'error')
    .map((i) => `${i.partName ?? 'package'}: ${i.message}`)
  return { ok: errors.length === 0, slides: getSlides(pres).length, errors }
}

export async function releaseProject(cwd: string, dir: string, options: ReleaseOptions = {}): Promise<ReleaseResult> {
  const pipeline: PipelineResult = await buildProjectDeck(cwd, dir)
```

</details>

**依据 2 · 源码核查**：[src/core/release/release.ts:115-140](https://github.com/OMSociety/dsh-ppt-maker/blob/8f44ba4f0e5fe261e7ff12db69920d7f1e642cc2/src/core/release/release.ts#L115-L140)

保存次序及错误

<details>
<summary>查看原文（26行）</summary>

```text
  const saved = await saveProjectPptx(pipeline)
  const pf = await postflight(saved.bytes)
  if (!pf.ok) {
    throw new ProjectError('PostflightFailed', `发布前回读校验失败（${pf.errors.length} 项），已阻止落盘`, {
      status: 500,
      detail: pf.errors
    })
  }
  const sha256 = createHash('sha256').update(saved.bytes).digest('hex')

  const absPdf = typeof options.pdf === 'string' && options.pdf.length > 0 ? insideCwd(cwd, options.pdf) : null
  let outRel: string | null = null
  if (typeof options.out === 'string' && options.out.length > 0) {
    const absOut = insideCwd(cwd, options.out)
    await mkdir(path.dirname(absOut), { recursive: true })
    await writeFile(absOut, saved.bytes)
    outRel = path.relative(cwd, absOut).replace(/\\/g, '/')
  }
  let pdf: ReleaseResult['pdf'] = null
  if (absPdf) {
    try {
      const bytes = await convertPptxToPdf(saved.bytes, absPdf)
      pdf = { path: path.relative(cwd, absPdf).replace(/\\/g, '/'), bytes }
    } catch (err) {
      throw new ProjectError('PdfExportFailed', `PDF 转换失败：${(err as Error).message}`, { status: 500 })
    }
```

</details>

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 相比直接用 PowerPoint，什么稿件适合这样改？

**研究主题**：效果与总成本、贡献与相对优势、采用判断、新假设与验证

#### 完整回答

需要模型批改且多人接手的长稿可复用版本、质检和导入明细。单页微调或复杂对象还原更适合保留原软件。作者说明渲染依赖随包办公引擎，SVG 另需 Python。可将导入异常映射到成品页，比较人工查漏时间与对象丢失数，若复核更慢或漏项增加便保留原流程。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:53-58](https://github.com/OMSociety/dsh-ppt-maker/blob/8f44ba4f0e5fe261e7ff12db69920d7f1e642cc2/README.md#L53-L58)

作者说明预览与依赖

```text
2. 模型新建或导入工程后，右侧栏会自动打开工作台。
3. 模型渲染或导出后，工作台定位到对应工程，在画布上显示成品预览。点击页面上的元素即可选中并编辑；按 Esc 或点击画布外的空白处即可结束编辑。
4. 满意后让模型导出，或在工作台点「导出 .pptx」。导出前会自动跑一遍全页质检，有阻断问题会列出来。
5. 页脚状态条的「打开」用系统关联的应用打开成品，也可以选「显示文件位置」。

> **依赖**：渲染与质检用到的 [@deepseek-ai/libreoffice-kit](https://www.npmjs.com/package/@deepseek-ai/libreoffice-kit) 随插件安装（每个平台约 183MB）。只有用到 SVG 页面时才需要 Python 3.10+：首次使用时运行一次 `node scripts/prepare-vendor-env.mjs`（在插件包根目录），它会建好虚拟环境并装齐依赖；pip 默认用清华源，可用环境变量 `PIP_INDEX` 换源、`PYTHON` 指定解释器。
```

**依据 2 · 源码核查**：[src/tools/import.ts:124-133](https://github.com/OMSociety/dsh-ppt-maker/blob/8f44ba4f0e5fe261e7ff12db69920d7f1e642cc2/src/tools/import.ts#L124-L133)

异常清单

<details>
<summary>查看原文（10行）</summary>

```text
          ok: true,
          ...await presentProject(ctx, exec, cwd, targetDir, { open, focus: open }),
          projectDir: path.relative(cwd, result.projectDir).replace(/\\/g, '/'),
          pageCount: result.pageCount,
          mediaCount: result.mediaCount,
          revision: await manifestRevisionOf(result.projectDir),
          dropped: result.dropped.length,
          degraded: result.degraded.length,
          droppedList: result.dropped,
          degradedList: result.degraded
```

</details>

**依据 3 · 源码核查**：[src/core/release/release.ts:98-113](https://github.com/OMSociety/dsh-ppt-maker/blob/8f44ba4f0e5fe261e7ff12db69920d7f1e642cc2/src/core/release/release.ts#L98-L113)

页面覆盖

<details>
<summary>查看原文（16行）</summary>

```text
    // 证据覆盖：只检过部分页的落账不能放行整份导出——未检页的质量是未知数。
    if (Array.isArray(qa.pages) && qa.pages.length > 0) {
      const total = pipeline.pages.length
      const checked = new Set(qa.pages)
      const uncovered: number[] = []
      for (let p = 1; p <= total; p += 1) if (!checked.has(p)) uncovered.push(p)
      if (uncovered.length > 0) {
        throw new ProjectError(
          'QaCoverageIncomplete',
          `质检证据未覆盖全部页面：第 ${uncovered.join('、')} 页未检（共 ${total} 页）。请不带 pages 参数跑 ppt_check 做全页质检`,
          { status: 409, detail: { total, checkedPages: qa.pages, uncovered } }
        )
      }
    }
    check = { pass: true, fingerprint }
  }
```

</details>

#### 缺口

- 未用真实文件测还原和渲染效果
  **影响**：无法估计返工量
  **进一步探讨**：对含图表和复杂形状的脱敏文稿逐页比对

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)
