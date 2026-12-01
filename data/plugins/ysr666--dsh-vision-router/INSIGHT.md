# DSH Vision Router

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[7136482](https://github.com/ysr666/dsh-vision-router/tree/7136482bf8246a0275bf5569ae2c3874e82ec4a5)

<!-- BEGIN META -->
[![GitHub ★ 1,310](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C310&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ysr666/dsh-vision-router) [![npm 30d 81,252](https://img.shields.io/static/v1?label=npm+30d&message=81%2C252&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-vision-router) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-vision-router)
<!-- END META -->

> **功能**：在 DeepSeek Harness 中处理图片问答、文字识别和像素差分，并生成可回看的视觉报告与产物。

> **亮点**：[Q01](#research-q01) 把视觉问题和像素差分放同一任务，[Q02](#research-q02) 增加本机识别选择。

> **主要限制**：[Q02](#research-q02) OCR 与远端出站仍须分别核验，[Q03](#research-q03) 不能从历史表示推断计费。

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
  - [Q01 · 页面开发者如何从两张截图和文字问题得到可回看的结果？](#detail-section-11)
  - [Q02 · 本地 OCR 如何增加选择，仍有哪些出站和质量边界？](#detail-section-12)
  - [Q03 · 升级怎样区分已存在会话和新会话的图像历史表示？](#detail-section-13)
  - [Q04 · 怎样验证可读报告、出处和会话历史都符合用户预期？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在 DSH 中检查界面截图和设计稿的开发者。

原生图像查看、独立 OCR 和手工对照是更简单办法，插件增量在任务流合并及保留热图。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 视觉候选 | 完成授权问图 | 候选出站另核 |
| OCR | 读取图中文字 | 本机设置和精度需核 |
| 像素差分 | 提供热图及报告 | 限定两输入图 |

**流程与依赖**

| 依赖 | 必要性 | 用途 | 失败时 |
| --- | --- | --- | --- |
| 兼容 DSH 与生命周期 | 需要 | 挂工具 | 回原生 |
| 可信可选 OCR | 按需 | 本机识别 | 回只读人工 |
| 已授权视觉后端 | 按需 | 问图 | 保留安全范围 |

| 步骤 | 用户动作 | 成功判据 |
| --- | --- | --- |
| 准备 | 备份并选公开截图 | 两张同条件 |
| 回读 | 查看热图、OCR 和出站 | 可定位热点及来源 |
| 退出 | 关闭或还原配置 | 原有资料能读 |

**效果与成本**

| 阶段 | 现金与资源 | 人工 | 未知 |
| --- | --- | --- | --- |
| 首次 | 模型和磁盘未知 | 配置并选样 | 耗时未测 |
| 持续 | 推理、报告及可选网络未知 | 人工确认 | 质量与费用 |
| 恢复 | 备份空间未知 | 回读历史 | 跨版本差异 |

| 效果项 | 证据 | 未知 |
| --- | --- | --- |
| 视觉比较 | 输出热图及报告 | 正确性和节时 |
| 本机识别 | 可选配置及运行分支 | 实测出站、精度 |
| 历史 | 按会话见证 | 服务端缓存和费用 |

> **思考**：[Q02](#research-q02) OCR 与远端出站仍须分别核验，[Q03](#research-q03) 不能从历史表示推断计费。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把视觉问题和像素差分放同一任务，[Q02](#research-q02) 增加本机识别选择。

报告产物和候选路由分开，历史模式由见证和缓存控制，可选 OCR 运维与系统安装分开。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) OCR 与远端出站仍须分别核验，[Q03](#research-q03) 不能从历史表示推断计费。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 仅在备份后对公开截图验证，先双重回读视觉材料与实际数据流。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认接线、候选与结果产物。实际业务、回退、费用和模型效果未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/index.js、src/lib/public-entry.js、src/lib/optional-ocr-engines.js、src/lib/session-image-projection-mode.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：源码核查，不运行目标、外部代理或模型。
- 下一步：固定公开截图，比对人工、热图、OCR 和本地出站，再观察升级副本。

**分析版本**

- **仓库**：[ysr666/dsh-vision-router](https://github.com/ysr666/dsh-vision-router)
- **版本号**：3.5.0（[固定提交 7136482](https://github.com/ysr666/dsh-vision-router/tree/7136482bf8246a0275bf5569ae2c3874e82ec4a5)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 分开回读出站、报告和原件，比较是否减少误判。

固定公开截图，比对人工、热图、OCR 和本地出站，再观察升级副本。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 121 | 25706 | — | — | 269062 |
| .js | source | 186 | 59604 | 50375 | 6101 | — |
| .mjs | source | 75 | 14360 | 12810 | 829 | — |
| .ts | source | 40 | 6735 | 5457 | 619 | — |
| .js | test | 267 | 73695 | 67286 | 2019 | — |
| .mjs | example | 5 | 93 | 68 | 22 | — |
| .mjs | test | 4 | 962 | 860 | 27 | — |
| .ts | test | 31 | 975 | 776 | 59 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/ysr666/dsh-vision-router/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 28](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=28&color=737b86&logo=github)](https://github.com/ysr666/dsh-vision-router/issues?q=is%3Aissue+created%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z) [![近30天关闭 28](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=28&color=737b86&logo=github)](https://github.com/ysr666/dsh-vision-router/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核对视觉任务的结果证据、可选本地 OCR、会话表示与出站边界，对照上次完成研究。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 页面开发者如何从两张截图和文字问题得到可回看的结果？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

在同一 DSH 对话中比较设计和实际截图时，插件能经过判断可用适配器与任务期限选择视觉候选。启用仅本地策略时会跳过不符合条件的候选；该约束只描述当前视觉路径。像素差分则生成报告与热图，可由开发者回读局部像素变化。相比独立视觉问答后手找坐标，数据可留在一套任务链。输出仍需原图、截图视口、比例和阈值对应，比例不等价交互正确或页面可采用。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:3794-3824](https://github.com/ysr666/dsh-vision-router/blob/7136482bf8246a0275bf5569ae2c3874e82ec4a5/src/index.js#L3794-L3824)

候选能力过滤、本地限制与任务截止。

<details>
<summary>查看原文（31行）</summary>

```text
      for (const pair of pairs()) {
        if (!pair || pair.provider === HTTP_ROUTE) continue
        if (!adapterAvailable(ctx.llm, pair.provider)) {
          errors.push(`${pair.provider}/${pair.model}: provider adapter is not registered`)
          continue
        }
        const capability = await resolveVisionBackendCapability(pair.provider, pair.model)
        pairCapabilities.set(`${pair.provider}/${pair.model}`, capability)
        if (capability.attemptable === false) {
          errors.push(
            `${pair.provider}/${pair.model}: structurally unavailable (${capability.reason ?? 'unknown reason'})`,
          )
        }
      }
      const recordFailure = (backendKey, classification, message) => {
        visionTurnMemory.record(scope, backendKey, classification.kind)
        attempted.push({ backend: backendKey, kind: classification.kind, error: message })
        errors.push(`${backendKey}: ${message}`)
      }
      for (const pair of usablePairs) {
        throwIfVisionTaskAborted(taskSignal)
        if (localOnlyVisionEnabled(current()) && !isLocalBackendPair(pair)) {
          errors.push(`${pair.provider}/${pair.model}: skipped (local-only vision policy)`)
          continue
        }
        const candidateWeight = primaryWeight
        const weightAtStart = Math.max(candidateWeight, remainingWeight)
        remainingWeight = Math.max(0, remainingWeight - candidateWeight)
        if (deadline.expired()) {
          errors.push('deadline: the vision task budget was exhausted before this backend ran')
          break
```

</details>

**依据 2 · 源码核查**：[src/index.js:4399-4413](https://github.com/ysr666/dsh-vision-router/blob/7136482bf8246a0275bf5569ae2c3874e82ec4a5/src/index.js#L4399-L4413)

输出图片和数据报告，保留位置。

<details>
<summary>查看原文（15行）</summary>

```text
          rebuilt: args.rebuilt,
          threshold,
          width,
          height,
          differingPixels: diff.differing,
          totalPixels: diff.total,
          diffRatio: Number(diff.ratio.toFixed(4)),
          worstRegions: worst,
          ...(heatmapPreview ? { heatmapPreview: true, heatmapWidth, heatmapHeight } : {}),
        }
        const stem = artifactStem(args.original, 'diff')
        const heatmapPath = await saveArtifact(exec, `${stem}-heatmap.png`, heatmapPng)
        const reportPath = await saveArtifact(exec, `${stem}-report.json`, Buffer.from(JSON.stringify(report, null, 2)))
        return JSON.stringify({ ...report, heatmapPath, reportPath })
      },
```

</details>

**依据 3 · 源码核查**：[src/lib/public-entry.js:36-45](https://github.com/ysr666/dsh-vision-router/blob/7136482bf8246a0275bf5569ae2c3874e82ec4a5/src/lib/public-entry.js#L36-L45)

宿主生命周期是实际挂载前提。

<details>
<summary>查看原文（10行）</summary>

```text
export function apply(ctx, config = {}) {
  // Cordis effect() is a required plugin-fiber primitive across the entire
  // supported DSH window, not an optional capability. Refuse malformed/partial
  // Hosts before any DVR route, wrapper, transport, watcher or global mutation
  // can be published without a lifecycle owner.
  let effect
  try { effect = ctx?.effect } catch (error) { throw error }
  if (typeof effect !== 'function') {
    throw new TypeError('vision-router requires a Cordis lifecycle context with effect()')
  }
```

</details>

#### 缺口

- 未取得当前版本的截图对照结果。
  **影响**：无法判断热点是否对应真实布局变化。
  **进一步探讨**：在授权页面用相同尺寸公开截图核对热点及原图。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 本地 OCR 如何增加选择，仍有哪些出站和质量边界？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、效果与总成本

#### 完整回答

新版提供可选 OCR。状态区分已安装、损坏、已有系统版本和允许操作，系统已具所需能力时复用而非安装。代表性自动识别分支可使用本机引擎，并返回不确定标记；未安装或不匹配时不能据此认为全部视觉工具离线。严格本地候选策略与是否安装 OCR 独立，宿主聊天模型和可能使用的代理也要单独核对。基线使用人工读取或单独本地工具即可，不需承担同一宿主的路由和保留条件。首次模型或安装、持续推理和转发金额均未测。

#### 证据与依据

**依据 1 · 源码核查**：[src/lib/optional-ocr-engines.js:94-115](https://github.com/ysr666/dsh-vision-router/blob/7136482bf8246a0275bf5569ae2c3874e82ec4a5/src/lib/optional-ocr-engines.js#L94-L115)

系统、私有和原生包的能力状态。

<details>
<summary>查看原文（22行）</summary>

```text
export async function optionalOcrStatus({
  home = homedir(),
  probeSystem = systemTesseract,
  resolveNativePaths = localNativeOcrInstallPaths,
} = {}) {
  const tess = managedTesseractPaths({ home })
  const pp = resolveNativePaths({ home })
  const [managedTesseract, nativeReady, systemReady, nativeOwned, tessOwned] = await Promise.all([
    verifyManaged(tess.root).catch(() => false),
    pp && await directory(pp.root)
      ? Promise.all([verifyExperimentalNativeOcrBinary(pp.binaryPath), verifyNativeOcrAssets(pp.modelDir)]).then(() => true, () => false)
      : false,
    Promise.resolve().then(() => probeSystem()).catch(() => false),
    pp ? isOwnedNativeOcrDirectory(pp.root) : false,
    ownedManagedTesseract(tess.root),
  ])
  return {
    ok: true,
    busy: mutating,
    tesseract: { managedInstalled: managedTesseract, damaged: tessOwned && !managedTesseract, systemInstalled: !!systemReady, installed: managedTesseract || !!systemReady, canInstall: !mutating && !managedTesseract && !systemReady && !tessOwned, canUninstall: !mutating && tessOwned && activeManagedRuns === 0 },
    ppocrv6: { installed: nativeReady, damaged: nativeOwned && !nativeReady, supported: !!pp, canInstallFromFile: !mutating && !!pp, onlineAvailable: !!pp && !!approvedNativeArchive(), canDownload: !mutating && !nativeReady && !!pp && !!approvedNativeArchive(), canUninstall: !mutating && nativeOwned },
  }
```

</details>

**依据 2 · 源码核查**：[src/lib/optional-ocr-engines.js:160-179](https://github.com/ysr666/dsh-vision-router/blob/7136482bf8246a0275bf5569ae2c3874e82ec4a5/src/lib/optional-ocr-engines.js#L160-L179)

安装前的所有权与系统复用条件。

<details>
<summary>查看原文（20行）</summary>

```text
async function assertOwned(root) {
  if (!await directory(root)) throw Error('the OCR directory is not a real managed directory')
  if (!await regularFile(join(root, 'DVR-MANAGED.json'), 4096)) throw Error('refusing to remove unowned OCR directory')
  const marker = await readJSON(join(root, 'DVR-MANAGED.json'))
  if (marker?.kind !== MANAGED_MARK) throw Error('refusing to remove unowned OCR installation')
}
export async function installTesseract({ home = homedir(), npm = npmCommand, exec = execBounded, probeSystem = systemTesseract } = {}) {
  // A valid system installation already meets this optional capability.
  // Do not download a second Tesseract implementation or touch system files.
  if (await probeSystem()) return { ok: true, installed: false, reusedSystem: true, engine: 'tesseract' }
  const dest = managedTesseractPaths({ home })
  if (await directory(dest.root)) throw Error('Tesseract managed directory already exists; refusing to overwrite')
  const parent = dirname(dest.root)
  await mkdir(parent, { recursive: true, mode: 0o700 })
  const stage = join(parent, '.tesseract-stage-' + randomUUID())
  await mkdir(stage, { mode: 0o700 })
  try {
    const cli = await npm()
    const packages = Object.entries(OPTIONAL_TESSERACT_PACKAGES).map(([name, [version]]) => name + '@' + version)
    await exec(cli.exe, [...cli.prefix, 'install', ...packages, '--prefix', stage,
```

</details>

**依据 3 · 源码核查**：[src/index.js:4519-4553](https://github.com/ysr666/dsh-vision-router/blob/7136482bf8246a0275bf5569ae2c3874e82ec4a5/src/index.js#L4519-L4553)

本机 OCR 与不确定标记。

<details>
<summary>查看原文（35行）</summary>

```text
          : (() => {
            const installed = localNativeOcrInstallPaths()
            return installed && existsSync(installed.binaryPath) ? installed : null
          })()
        if (engine === 'auto' && nativeAssets !== null) {
          try {
            const native = await runExperimentalNativeOcrCanary(bytes, {
              binaryPath: nativeAssets.binaryPath,
              modelDir: nativeAssets.modelDir,
              loadSharp,
              signal: taskSignal,
              timeoutMs: Math.min(21000, Math.max(1, Math.floor(deadline.remaining() * .75))),
            })
            throwIfVisionTaskAborted(taskSignal)
            if (native.text.trim()) {
              if (session) {
                visionTurnMemory.recordLocalOcr(
                  visionScopeOf(session),
                  visionEvidenceSourceKey(imageInput),
                  { uncertain: native.uncertain === true },
                )
              }
              const nativeResult = {
                engine: 'ncnn',
                text: native.text.trim(),
                uncertain: native.uncertain === true,
                ...(native.uncertain
                  ? { review: {
                    documentRefined: native.documentRefined === true,
                    regions: Array.isArray(native.regions) ? native.regions.length : undefined,
                    numericOrFormulaRisks: Array.isArray(native.reviewQueue)
                      ? native.reviewQueue.slice(0, 12) : undefined,
                    reviewTruncated: Array.isArray(native.reviewQueue) && native.reviewQueue.length > 12,
                  } }
                  : {}),
```

</details>

**依据 4 · 源码核查**：[src/index.js:3813-3824](https://github.com/ysr666/dsh-vision-router/blob/7136482bf8246a0275bf5569ae2c3874e82ec4a5/src/index.js#L3813-L3824)

视觉候选另行应用局部限制。

<details>
<summary>查看原文（12行）</summary>

```text
      for (const pair of usablePairs) {
        throwIfVisionTaskAborted(taskSignal)
        if (localOnlyVisionEnabled(current()) && !isLocalBackendPair(pair)) {
          errors.push(`${pair.provider}/${pair.model}: skipped (local-only vision policy)`)
          continue
        }
        const candidateWeight = primaryWeight
        const weightAtStart = Math.max(candidateWeight, remainingWeight)
        remainingWeight = Math.max(0, remainingWeight - candidateWeight)
        if (deadline.expired()) {
          errors.push('deadline: the vision task budget was exhausted before this backend ran')
          break
```

</details>

#### 缺口

- 缺少当前配置实际出站和 OCR 字词对照。
  **影响**：不能根据有本机引擎推断会话、外部费用或识别正确。
  **进一步探讨**：以公开图片核出站、识别结果和人工文字，并记录不同配置。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 升级怎样区分已存在会话和新会话的图像历史表示？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

解析先看会话身份和可读见证，历史拥有不一致证据时保留未知，且清除旧缓存选择；没有历史的新会话存在独立选择分支。该行为有助于统一之后请求的文字表示，但不能由本地选择证明服务端缓存命中。旧会话或回退必须确认读取器理解已有格式，不能直接升级或退回同一存储副本。加载时宿主需要真实生命周期，配置和路由的退出要独立核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/lib/session-image-projection-mode.ts:373-409](https://github.com/ysr666/dsh-vision-router/blob/7136482bf8246a0275bf5569ae2c3874e82ec4a5/src/lib/session-image-projection-mode.ts#L373-L409)

已见证、冲突和新会话分开。

<details>
<summary>查看原文（37行）</summary>

```text
  const resolve = async (session: Session, requested: boolean | 'stable-v2' = true): Promise<ProjectionResolution> => {
    const newMode: 'legacy' | 'stable' | 'stable-v2' = requested === 'stable-v2'
      ? 'stable-v2' : requested === true ? 'stable' : 'legacy'
    const allowNewStable = newMode !== 'legacy'
    const id = typeof session?.id === 'string' && session.id.trim() !== ''
      ? session.id : undefined
    const unknownOrLegacy = (): ProjectionResolution => hasPriorModelHistory(session) ? 'unknown' : 'legacy'
    if (!id) return unknownOrLegacy()
    if (unverifiedDurability.has(id)) return 'unknown'
    // The authoritative Session witness survives a deleted sidecar row,
    // disconnected storage service, cold restart, and a fork with new id.
    const witnessedMode = committedWitnessMode(session)
    if (witnessedMode) {
      // A conflicting witness must invalidate every earlier in-process
      // projection choice. Otherwise the Core's safe-text continuation could
      // accidentally consult a stale stable-v1/v2 cache after 'unknown'.
      if (witnessedMode === 'unknown') cache.delete(id)
      else rememberMode(id, witnessedMode)
      return witnessedMode
    }
    if (cache.has(id)) return cache.get(id) as ProjectionMode
    // A fresh unrequested Session has no old image prefix to migrate. Its
    // first admitted DSH user/message witness is sufficient durability even
    // when the optional sidecar is completely unavailable.
    const firstStableRequest = allowNewStable && !hasPriorModelHistory(session)
    if (pending.has(id)) return pending.get(id) as Promise<ProjectionResolution>
    const task = (async (): Promise<ProjectionResolution> => {
      try {
        const modes = await table()
        if (!modes || closed) {
          if (closed) return 'unknown'
          if (firstStableRequest) {
            rememberMode(id, newMode)
            return newMode
          }
          if (allowNewStable) warn(new Error('storageDomain missing or unavailable for historical Session'))
          return unknownOrLegacy()
```

</details>

**依据 2 · 源码核查**：[src/lib/public-entry.js:36-58](https://github.com/ysr666/dsh-vision-router/blob/7136482bf8246a0275bf5569ae2c3874e82ec4a5/src/lib/public-entry.js#L36-L58)

实际加载前要求宿主 effect。

<details>
<summary>查看原文（23行）</summary>

```text
export function apply(ctx, config = {}) {
  // Cordis effect() is a required plugin-fiber primitive across the entire
  // supported DSH window, not an optional capability. Refuse malformed/partial
  // Hosts before any DVR route, wrapper, transport, watcher or global mutation
  // can be published without a lifecycle owner.
  let effect
  try { effect = ctx?.effect } catch (error) { throw error }
  if (typeof effect !== 'function') {
    throw new TypeError('vision-router requires a Cordis lifecycle context with effect()')
  }

  // DSH 0.1.7 replaces SettingsProvider.register() with profile-owned
  // ConfigEditor writes for ordinary fields. Feature-detect that exact contract
  // and present DVR's mature settings face without changing older Hosts.
  const settingsCtx = installDsh017SettingsCompatibility(ctx, config, {
    namespace: 'vision-router',
    Config: base.Config,
  })
  // The 0.1.7 browser no longer exposes settingsScope. Keep the server route on
  // the application root so ConfigEditor reconciliation cannot dispose an
  // in-flight Settings POST, while each DVR generation supplies the live facade.
  installDsh017RootLocalSettingsTransport(settingsCtx)
  installSettings017ClientCompatibility(settingsCtx)
```

</details>

#### 缺口

- 未执行跨版本、冷启动或分叉回读。
  **影响**：不能给已有会话兼容及计费保证。
  **进一步探讨**：用临时副本比较旧、新、分叉在升级与回退前后的记录。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样验证可读报告、出处和会话历史都符合用户预期？

**研究主题**：新假设与验证、采用判断

#### 完整回答

先在已备份隔离 profile 使用公开截图：人工检查差异报告和 OCR 文字，然后检查本地路由与历史回读。可提出一个联合但分开的待验证报表，分别陈列图片实际去向、输出热图和操作者人工评价，比较是否能降低误发或误差判断。若结果仍不能解释代理去向与现有会话回放，保留原生图像查看和独立 OCR，不把一次成功当普遍可用。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.js:3813-3824](https://github.com/ysr666/dsh-vision-router/blob/7136482bf8246a0275bf5569ae2c3874e82ec4a5/src/index.js#L3813-L3824)

本地政策和预算可作为路线检查输入。

<details>
<summary>查看原文（12行）</summary>

```text
      for (const pair of usablePairs) {
        throwIfVisionTaskAborted(taskSignal)
        if (localOnlyVisionEnabled(current()) && !isLocalBackendPair(pair)) {
          errors.push(`${pair.provider}/${pair.model}: skipped (local-only vision policy)`)
          continue
        }
        const candidateWeight = primaryWeight
        const weightAtStart = Math.max(candidateWeight, remainingWeight)
        remainingWeight = Math.max(0, remainingWeight - candidateWeight)
        if (deadline.expired()) {
          errors.push('deadline: the vision task budget was exhausted before this backend ran')
          break
```

</details>

**依据 2 · 源码核查**：[src/index.js:4399-4413](https://github.com/ysr666/dsh-vision-router/blob/7136482bf8246a0275bf5569ae2c3874e82ec4a5/src/index.js#L4399-L4413)

热图及报告为独立对照。

<details>
<summary>查看原文（15行）</summary>

```text
          rebuilt: args.rebuilt,
          threshold,
          width,
          height,
          differingPixels: diff.differing,
          totalPixels: diff.total,
          diffRatio: Number(diff.ratio.toFixed(4)),
          worstRegions: worst,
          ...(heatmapPreview ? { heatmapPreview: true, heatmapWidth, heatmapHeight } : {}),
        }
        const stem = artifactStem(args.original, 'diff')
        const heatmapPath = await saveArtifact(exec, `${stem}-heatmap.png`, heatmapPng)
        const reportPath = await saveArtifact(exec, `${stem}-report.json`, Buffer.from(JSON.stringify(report, null, 2)))
        return JSON.stringify({ ...report, heatmapPath, reportPath })
      },
```

</details>

**依据 3 · 源码核查**：[src/lib/session-image-projection-mode.ts:382-391](https://github.com/ysr666/dsh-vision-router/blob/7136482bf8246a0275bf5569ae2c3874e82ec4a5/src/lib/session-image-projection-mode.ts#L382-L391)

历史见证是另一类验收对象。

<details>
<summary>查看原文（10行）</summary>

```text
    // The authoritative Session witness survives a deleted sidecar row,
    // disconnected storage service, cold restart, and a fork with new id.
    const witnessedMode = committedWitnessMode(session)
    if (witnessedMode) {
      // A conflicting witness must invalidate every earlier in-process
      // projection choice. Otherwise the Core's safe-text continuation could
      // accidentally consult a stale stable-v1/v2 cache after 'unknown'.
      if (witnessedMode === 'unknown') cache.delete(id)
      else rememberMode(id, witnessedMode)
      return witnessedMode
```

</details>

#### 缺口

- 无真实宿主和定标对照。
  **影响**：未证明新报表可以减少排查或效益。
  **进一步探讨**：在隔离合法环境对照本地报告、出站记录与人工观察。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)
