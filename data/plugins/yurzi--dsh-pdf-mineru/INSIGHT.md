# DSH PDF MinerU

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[98247e0](https://github.com/Yurzi/dsh-pdf-mineru/tree/98247e0b23966db971ef6968026d52691129f4e9)

<!-- BEGIN META -->
[![GitHub ★ 29](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=29&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Yurzi/dsh-pdf-mineru) [![npm 30d 18,614](https://img.shields.io/static/v1?label=npm+30d&message=18%2C614&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-pdf-mineru) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-pdf-mineru)
<!-- END META -->

> **功能**：在 DeepSeek Harness 中读取 PDF 证据、后台解析文档，并检查对应原始页。

> **亮点**：[Q01](#research-q01) [Q02](#research-q02) 连接了会话读面、后台任务和原页复核。

> **主要限制**：[Q03](#research-q03) 文本选择完成不证明 OCR 及表格正确。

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
  - [Q01 · 需要从长 PDF 核验证据的人可在 DSH 得到什么？](#detail-section-11)
  - [Q02 · 后台解析完成与结果可用要怎样分别确认？](#detail-section-12)
  - [Q03 · 为什么要保留来源和游标，完成后还要核对哪些原始材料？](#detail-section-13)
  - [Q04 · 怎样比较人工原文检查和插件，何时应退出？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：研究者需要定位长 PDF 中可回查的原始依据。

手工 PDF 阅读可直接看到原文，插件增加按选段返回和后台任务。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 原页复核 | 查看本机 PDF | 需图像服务 |
| 后台解析 | 解析后读回 | 取消不代表上游结束 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH tools 与 jobs | 必需 | 模型读取及后台解析 | 回手工 |
| 批准解析来源 | 文本解析所需 | 创建索引 | 改原始阅读 |
| 图像模型与附件 | 原页视图需要 | 输出原页 | 使用外部阅读器 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户选公开 PDF 并核配置 | 知道目标原页 |
| 核对 | 用块和页定位 | 与原 PDF 一致 |
| 退出 | 渠道或引用不明回原文 | 不重发未知任务 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 服务未测 | 核宿主和来源 | 未实装 |
| 持续 | 解析与附件未测 | 人工核公式 | 效率未知 |
| 恢复 | 重试量未知 | 查状态回原 PDF | 不按超时推断 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 定位文档 | 读取有界片段 | 提取精度 |
| 后台 | 状态和取消 | 真实服务取消 |

> **思考**：[Q03](#research-q03) 文本选择完成不证明 OCR 及表格正确。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) [Q02](#research-q02) 连接了会话读面、后台任务和原页复核。

区分文本范围完成和单页原件。异步请求完成、取消和上游费用需分别验证。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 文本选择完成不证明 OCR 及表格正确。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 试一份公开 PDF、回核原页，渠道不明时回原阅读器。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持宿主接线、任务和有界阅读。实际 OCR 质量、外部授权及费用未核。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/index.ts、src/tools/async-parse-pdf.ts、src/tools/index.ts、src/tools/read-pdf.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根接线、模型工具和后台任务，未审所有供应商和格式。
- 下一步：计划比较公开样本原页与解析，未运行。

**分析版本**

- **仓库**：[Yurzi/dsh-pdf-mineru](https://github.com/Yurzi/dsh-pdf-mineru)
- **版本号**：0.2.6（[固定提交 98247e0](https://github.com/Yurzi/dsh-pdf-mineru/tree/98247e0b23966db971ef6968026d52691129f4e9)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 将解析与原页并列后可检验是否减少误引，尚未验证。

计划比较公开样本原页与解析，未运行。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 7 | 1429 | — | — | 23028 |
| .ts | source | 97 | 15226 | 13219 | 763 | — |
| .mjs | source | 4 | 830 | 740 | 40 | — |
| .tsx | source | 18 | 1046 | 964 | 34 | — |
| .ts | test | 54 | 11021 | 9817 | 329 | — |
| .ts | example | 1 | 25 | 23 | 2 | — |
| .mjs | test | 2 | 64 | 62 | 1 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Yurzi/dsh-pdf-mineru/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=2&color=737b86&logo=github)](https://github.com/Yurzi/dsh-pdf-mineru/issues?q=is%3Aissue+created%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z) [![近30天关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/Yurzi/dsh-pdf-mineru/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查按物理页阅读、后台解析与来源验证。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 需要从长 PDF 核验证据的人可在 DSH 得到什么？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

研究者通常只希望定位一小段材料并核验原页。固定补丁注册宿主，入口要求工具、任务、设置和工作目录，模型可用同步读和后台解析两个工具。读工具区分解析内容和原始页检查，后者需要模型支持图片、附件及配置允许。相对人工逐页读取，增量是可续读的范围和可回到物理页；工具返回的段落仍要与原 PDF 对照。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-12](https://github.com/Yurzi/dsh-pdf-mineru/blob/98247e0b23966db971ef6968026d52691129f4e9/cordis.patch.yml#L1-L12)

安装和默认 provider。

<details>
<summary>查看原文（12行）</summary>

```text
# dsh-pdf-mineru bundle layer. Values below are first-boot composition defaults;
# later edits persist through the DSH settings service.
- insert:
    - id: dsh-pdf-mineru
      name: 'dsh-pdf-mineru'
      config:
        schemaVersion: 3
        activeProvider: mp_self_hosted
        providers:
          - id: mp_self_hosted
            type: self-hosted-legacy-v2
            baseURL: 'http://localhost:18000'
```

</details>

**依据 2 · 源码核查**：[src/index.ts:1-8](https://github.com/Yurzi/dsh-pdf-mineru/blob/98247e0b23966db971ef6968026d52691129f4e9/src/index.ts#L1-L8)

宿主入口和服务。

```text
export const name = 'dsh-pdf-mineru'
export const inject = ['tools', 'jobs', 'settings', 'workingDirectory']
export { Config } from './config/schema.js'
export { apply } from './plugin/lifecycle.js'

// Smoke seams: explicit offline entry points used by scripts/smoke-*.mjs.
export { defaultMinerUConfig, parseConfig } from './config/parse.js'
export { MINERU_RESULT_MANIFEST_SCHEMA_VERSION } from './domain/result.js'
```

**依据 3 · 源码核查**：[src/tools/index.ts:23-39](https://github.com/Yurzi/dsh-pdf-mineru/blob/98247e0b23966db971ef6968026d52691129f4e9/src/tools/index.ts#L23-L39)

两个模型工具。

<details>
<summary>查看原文（17行）</summary>

```text
/** Register both model tools; the disposer cancels and awaits background parses this plugin started. */
export function registerTools(ctx: Context, deps: ToolDependencies): () => Promise<void> {
  const invocations = new Set<BackgroundInvocation>()
  const disposers = [
    ctx.tools.register(asyncParsePdfTool(ctx, deps, invocations)) as () => void,
    ctx.tools.register(readPdfTool(ctx, deps)) as () => void,
  ]
  return async () => {
    for (const dispose of disposers) dispose()
    const active = [...invocations]
    for (const invocation of active) {
      if (!invocation.controller.signal.aborted) {
        invocation.controller.abort(new MinerUError(failure('CANCELLED', 'MinerU plugin disposed', true)))
      }
    }
    await Promise.allSettled(active.map(invocation => invocation.done))
  }
```

</details>

**依据 4 · 源码核查**：[src/tools/read-pdf.ts:131-145](https://github.com/Yurzi/dsh-pdf-mineru/blob/98247e0b23966db971ef6968026d52691129f4e9/src/tools/read-pdf.ts#L131-L145)

文本与本地页分支。

<details>
<summary>查看原文（15行）</summary>

```text
    execute: async (args: unknown, exec: ToolRunContext) => {
      const agent = requireAgent(exec)
      const { source, query } = parseReadArguments(args)
      exec.signal.throwIfAborted()
      const attachments = deps.attachments()
      const sourcePath = await resolveSourcePath(source, agent, exec, ctx, attachments)
      const config = deps.config()
      const images: ImageSink | undefined = await modelSupportsImages(exec, ctx) && attachments !== undefined
        ? image => attachments.saveImage(image)
        : undefined
      if (query.kind !== 'page') return await deps.reader.readContent(sourcePath, query, config, images, exec.signal) as MutableJsonView<ResultView>
      if (config.output.maxInlineImages === 0) throw new MinerUError(failure('UNSUPPORTED_OPTION', 'Original page view requires output.maxInlineImages greater than zero'))
      if (images === undefined) throw new MinerUError(failure('UNSUPPORTED_OPTION', 'Original page view requires an image-capable model and attachment support'))
      return await deps.reader.viewPage(sourcePath, query, config, images, exec.signal) as MutableJsonView<ResultView>
    },
```

</details>

#### 缺口

- 未跑样本或核验模型附件。
  **影响**：不能把结果句子当 OCR 真值。
  **进一步探讨**：用无敏感小 PDF 对照实际页、字幕和公式。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 后台解析完成与结果可用要怎样分别确认？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

提交时解析当前来源并截取配置，若无任务服务则拒绝。宿主任务使用会话作为 owner，收到的 jobId 先报告运行中。真实解析完成后才记录完成和摘要；失败、取消有自己的结果状态。插件卸载会取消并等自己的任务结束；这一动作只证明本地通知并等待，不能据此认定出网服务已撤销。再次提交前先查原任务状态。

#### 证据与依据

**依据 1 · 源码核查**：[src/tools/async-parse-pdf.ts:40-76](https://github.com/Yurzi/dsh-pdf-mineru/blob/98247e0b23966db971ef6968026d52691129f4e9/src/tools/async-parse-pdf.ts#L40-L76)

解析开始、所有者、状态和取消。

<details>
<summary>查看原文（37行）</summary>

```text
    execute: async (args: unknown, exec: ToolRunContext) => {
      const agent = requireAgent(exec)
      exec.signal.throwIfAborted()
      const source = parseAsyncArguments(args)
      // Resolve the source and take the config snapshot at submission, before the job outlives this call.
      const sourcePath = await resolveSourcePath(source, agent, exec, ctx, deps.attachments())
      exec.signal.throwIfAborted()
      const jobs = ctx.get('jobs') as JobRegistry | undefined
      if (jobs === undefined) {
        throw new MinerUError(failure('PROVIDER_UNAVAILABLE', 'Native DSH background jobs are unavailable; load the jobs registry and job tools'))
      }
      const config = deps.config()
      const controller = new AbortController()
      const jobId = jobs.start({
        kind: 'mineru', label: 'Parse ' + basename(sourcePath) + ' with MinerU', owner: agent.session.id,
        toolCall: { callId: exec.callId, rootCallId: exec.rootCallId },
        outputLimitBytes: 48_000,
        run: job => {
          const done = deps.reader.summarize(sourcePath, config, controller.signal, phase => job.updateProgress(phase))
            .then((value): JobOutcome => ({ status: 'completed', detail: 'completed', result: formatSingleSummaryProse(value) }))
            .catch((error): JobOutcome => {
              if (controller.signal.aborted) return { status: 'killed', detail: 'cancelled' }
              const normalized = toMinerUFailure(error)
              return { status: 'failed', detail: normalized.code, result: '[' + normalized.code + '] ' + normalized.message }
            })
          const invocation = { controller, done }
          invocations.add(invocation)
          void done.finally(() => invocations.delete(invocation))
          return {
            cancel: reason => {
              if (!controller.signal.aborted) controller.abort(new MinerUError(failure('CANCELLED', reason?.trim() || 'MinerU background parse cancelled', true)))
            },
            done,
          }
        },
      })
      return { job_id: jobId, state: 'running' as const }
```

</details>

**依据 2 · 源码核查**：[src/tools/index.ts:24-39](https://github.com/Yurzi/dsh-pdf-mineru/blob/98247e0b23966db971ef6968026d52691129f4e9/src/tools/index.ts#L24-L39)

模块负责卸载清理。

<details>
<summary>查看原文（16行）</summary>

```text
export function registerTools(ctx: Context, deps: ToolDependencies): () => Promise<void> {
  const invocations = new Set<BackgroundInvocation>()
  const disposers = [
    ctx.tools.register(asyncParsePdfTool(ctx, deps, invocations)) as () => void,
    ctx.tools.register(readPdfTool(ctx, deps)) as () => void,
  ]
  return async () => {
    for (const dispose of disposers) dispose()
    const active = [...invocations]
    for (const invocation of active) {
      if (!invocation.controller.signal.aborted) {
        invocation.controller.abort(new MinerUError(failure('CANCELLED', 'MinerU plugin disposed', true)))
      }
    }
    await Promise.allSettled(active.map(invocation => invocation.done))
  }
```

</details>

#### 缺口

- 未测主机重启、外部任务状态与收费。
  **影响**：状态不明时仍需查外部使用记录。
  **进一步探讨**：用批准 PDF 分别核提交、失败和取消。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 为什么要保留来源和游标，完成后还要核对哪些原始材料？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

文本阅读契约通过有界片段、物理页和块 ID 返回资料，partial 时按相同来源和不变游标继续。complete 表示所选文本范围已读完，不能证明 OCR、公式或视觉完整。原始页检查是另一路，可以用当地 PDF 的页视图复查，并要求图像能力；不同模型服务的生成质量不能由工具状态推导。与原文页面产生差异时应以可检查源码页为准。

#### 证据与依据

**依据 1 · 源码核查**：[src/tools/read-pdf.ts:121-124](https://github.com/Yurzi/dsh-pdf-mineru/blob/98247e0b23966db971ef6968026d52691129f4e9/src/tools/read-pdf.ts#L121-L124)

游标、诊断及显示契约。

```text
  return defineTool({
    name: 'read_pdf',
    description: 'Read PDF evidence in bounded chunks with physical pages and stable block IDs. Start with focus: toc or a short query; use block_id to read a search hit. markdown_content contains selected parsed text; partial requires continuing with the unchanged cursor and same source (file_path or attachment_id) only (no pages/focus/block_id/query). The cursor is null when complete or not_requested. Continue only when partial; stop rather than passing null back. Complete ends that text selection, not a guarantee of OCR fidelity or visual coverage; check diagnostics and visuals. Diagnostics are scoped to delivered blocks; document/selection notices appear initially. verification_hints recommend original-page checks for formulas, not automatic corrections. provenance separates parsing configuration from index/reader versions; upstream_version null means unknown. Omitted inline_images inherits the cursor intent; an explicit boolean overrides it. metadata_shortened identifies budget-limited metadata. Use view: page with one page number to inspect the original PDF locally without Provider upload, optionally checking source_sha256 via expected_sha256. Use focus: artifacts only for exported cache paths. Output in run_code should preserve markdown_content and cursor, rather than dumping large/debug objects.',
    parameters: readPdfParameters,
```

**依据 2 · 源码核查**：[src/tools/read-pdf.ts:132-144](https://github.com/Yurzi/dsh-pdf-mineru/blob/98247e0b23966db971ef6968026d52691129f4e9/src/tools/read-pdf.ts#L132-L144)

固定分支及能力检查。

<details>
<summary>查看原文（13行）</summary>

```text
      const agent = requireAgent(exec)
      const { source, query } = parseReadArguments(args)
      exec.signal.throwIfAborted()
      const attachments = deps.attachments()
      const sourcePath = await resolveSourcePath(source, agent, exec, ctx, attachments)
      const config = deps.config()
      const images: ImageSink | undefined = await modelSupportsImages(exec, ctx) && attachments !== undefined
        ? image => attachments.saveImage(image)
        : undefined
      if (query.kind !== 'page') return await deps.reader.readContent(sourcePath, query, config, images, exec.signal) as MutableJsonView<ResultView>
      if (config.output.maxInlineImages === 0) throw new MinerUError(failure('UNSUPPORTED_OPTION', 'Original page view requires output.maxInlineImages greater than zero'))
      if (images === undefined) throw new MinerUError(failure('UNSUPPORTED_OPTION', 'Original page view requires an image-capable model and attachment support'))
      return await deps.reader.viewPage(sourcePath, query, config, images, exec.signal) as MutableJsonView<ResultView>
```

</details>

#### 缺口

- 未测跨页表格和图像解释错误。
  **影响**：引用需要保留页码、原文和验证记录。
  **进一步探讨**：同一 PDF 的表格及文字行分别核解析和物理页。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样比较人工原文检查和插件，何时应退出？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

先用公开 PDF、指定已获批准的本机解析服务检查同一已知段落与物理页。首次需配置宿主和可用 provider；持续增加解析、索引、模型和图像；费用与耗时尚未知。可证伪假设是让解析结果和原页为同一结论并列，能减少对公式与表格的误引。若失败仍不可定位来源，或必须外发不允许的文件，就回本地阅读器。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:6-23](https://github.com/Yurzi/dsh-pdf-mineru/blob/98247e0b23966db971ef6968026d52691129f4e9/cordis.patch.yml#L6-L23)

可选提供方与默认。

<details>
<summary>查看原文（18行）</summary>

```text
      config:
        schemaVersion: 3
        activeProvider: mp_self_hosted
        providers:
          - id: mp_self_hosted
            type: self-hosted-legacy-v2
            baseURL: 'http://localhost:18000'
            apiKeyEnv: MINERU_API_KEY
            allowInsecureHttp: true
            modelMap:
              pipeline: pipeline
              vlm: vlm-engine
          - id: mp_official
            type: official-v4
            baseURL: 'https://mineru.net/api/v4'
            apiKeyEnv: MINERU_API_KEY
            models:
              - pipeline
```

</details>

**依据 2 · 源码核查**：[src/tools/read-pdf.ts:131-145](https://github.com/Yurzi/dsh-pdf-mineru/blob/98247e0b23966db971ef6968026d52691129f4e9/src/tools/read-pdf.ts#L131-L145)

原页读取与附件分支。

<details>
<summary>查看原文（15行）</summary>

```text
    execute: async (args: unknown, exec: ToolRunContext) => {
      const agent = requireAgent(exec)
      const { source, query } = parseReadArguments(args)
      exec.signal.throwIfAborted()
      const attachments = deps.attachments()
      const sourcePath = await resolveSourcePath(source, agent, exec, ctx, attachments)
      const config = deps.config()
      const images: ImageSink | undefined = await modelSupportsImages(exec, ctx) && attachments !== undefined
        ? image => attachments.saveImage(image)
        : undefined
      if (query.kind !== 'page') return await deps.reader.readContent(sourcePath, query, config, images, exec.signal) as MutableJsonView<ResultView>
      if (config.output.maxInlineImages === 0) throw new MinerUError(failure('UNSUPPORTED_OPTION', 'Original page view requires output.maxInlineImages greater than zero'))
      if (images === undefined) throw new MinerUError(failure('UNSUPPORTED_OPTION', 'Original page view requires an image-capable model and attachment support'))
      return await deps.reader.viewPage(sourcePath, query, config, images, exec.signal) as MutableJsonView<ResultView>
    },
```

</details>

**依据 3 · 源码核查**：[src/tools/async-parse-pdf.ts:47-76](https://github.com/Yurzi/dsh-pdf-mineru/blob/98247e0b23966db971ef6968026d52691129f4e9/src/tools/async-parse-pdf.ts#L47-L76)

任务和实际状态。

<details>
<summary>查看原文（30行）</summary>

```text
      const jobs = ctx.get('jobs') as JobRegistry | undefined
      if (jobs === undefined) {
        throw new MinerUError(failure('PROVIDER_UNAVAILABLE', 'Native DSH background jobs are unavailable; load the jobs registry and job tools'))
      }
      const config = deps.config()
      const controller = new AbortController()
      const jobId = jobs.start({
        kind: 'mineru', label: 'Parse ' + basename(sourcePath) + ' with MinerU', owner: agent.session.id,
        toolCall: { callId: exec.callId, rootCallId: exec.rootCallId },
        outputLimitBytes: 48_000,
        run: job => {
          const done = deps.reader.summarize(sourcePath, config, controller.signal, phase => job.updateProgress(phase))
            .then((value): JobOutcome => ({ status: 'completed', detail: 'completed', result: formatSingleSummaryProse(value) }))
            .catch((error): JobOutcome => {
              if (controller.signal.aborted) return { status: 'killed', detail: 'cancelled' }
              const normalized = toMinerUFailure(error)
              return { status: 'failed', detail: normalized.code, result: '[' + normalized.code + '] ' + normalized.message }
            })
          const invocation = { controller, done }
          invocations.add(invocation)
          void done.finally(() => invocations.delete(invocation))
          return {
            cancel: reason => {
              if (!controller.signal.aborted) controller.abort(new MinerUError(failure('CANCELLED', reason?.trim() || 'MinerU background parse cancelled', true)))
            },
            done,
          }
        },
      })
      return { job_id: jobId, state: 'running' as const }
```

</details>

#### 缺口

- 缺少同任务来源正确率、支出及部署效果。
  **影响**：只建议已批准样本。
  **进一步探讨**：比较引文文本、页码和人工总耗时。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)
