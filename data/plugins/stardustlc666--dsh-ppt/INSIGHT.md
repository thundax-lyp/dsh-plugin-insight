# dsh-ppt

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[9e1197b](https://github.com/STARDUSTLC666/dsh-ppt/tree/9e1197b209058fe0c9d25b397b373b3b41a65a81)

<!-- BEGIN META -->
[![GitHub ★ 76](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=76&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/STARDUSTLC666/dsh-ppt) [![npm 30d 50,314](https://img.shields.io/static/v1?label=npm+30d&message=50%2C314&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ppt) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ppt)
<!-- END META -->

> **功能**：在 DSH 中从大纲与本地文档生成可放映 HTML、可编辑 PPTX 和工程，并支持模板母版、数据图表与修订。

> **亮点**：同一工程生成两套交付物，新版可在模板角色可解析时为 PPTX 保留原生母版部件，同时支持分别检查导入素材和输出。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：母版会按条件降级，HTML 与 Office 仍需分别验页。工作台修订不能合并外部编辑，分享包也可能含绑定摘录。[Q01](#research-q01) [Q03](#research-q03)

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
  - [Q01 · 同一工程在新版怎样使用公司母版，HTML 和 PowerPoint 能共享到哪一步？](#detail-section-11)
  - [Q02 · 本地材料导入和工作台视觉检查接到了哪些能实际验证的产物？](#detail-section-12)
  - [Q03 · 修订冲突、Office 外部编辑和下载材料的边界是什么？](#detail-section-13)
  - [Q04 · 哪些交付任务值得试用，怎样判断更细的分享预览有没有用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适合在 DSH 内持续维护周报、方案或答辩文稿，并交付网页放映与 Office 编辑两种成品的团队。

分别在 PowerPoint 和网页工具完成演示，人工同步数据、标题和附注，模板由各端单独验收。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 同源构建 | 同时生成 HTML、PPTX 和 JSON | 母版可降级，实际格式需另外验收 |
| 结构化材料导入 | 读取本地 TeX、表格等生成演示 | 依赖解析范围和人工复核 |
| 修订和渲染 | 维护项目并查看页图 | 渲染后端可选，冲突先回读 |
| 分享下载 | 导出当前修订的演示及讲稿 | 部分原始摘录仍可能随产物一起输出 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 清单声明的 DSH ≥0.2.2-rc.3 与 Node | 启动 | 加载宿主工具和客户端 | 先对照版本再加载 |
| 可解析的企业模板与本地素材 | 具体操作需要 | 母版及数据、材料导入 | 保留原件，查降级和警告 |
| LibreOffice 渲染器、宿主模型与附件 | 按操作需要 | 页图和可选模型检查 | 使用目标 Office 人工验收 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 1 | 用户提供空目录、合成源文件和测试母版 | 确定无覆盖 |
| 2 | 工具建档，用户逐页审核两个格式及备注 | 证据值、母版和版式符合要求 |
| 3 | 用户核实成品包成员与截取内容 | 达标才交付，异常则保留独立文件 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 本地构建、浏览器和渲染依赖 | 准备字体、母版和输入文件 | 耗时未核 |
| 持续 | 可选模型、渲染、介质和 ZIP | 核查源值、图表、备注与修订 | 用量及费用未知 |
| 恢复 | 另存、备份和人工编辑 | 重查外部修改及失败后产物 | 硬中断风险未执行 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 同源双端 | 共用工程与原生部件条件 | 公司母版保真和净节时 |
| 素材整合 | 实际导入、检查、渲染接口 | 条件变化下的解析正确率 |
| 分享控制 | 下载按白名单和修订构建 | 已有摘录是否适合外发 |

> **思考**：母版会按条件降级，HTML 与 Office 仍需分别验页。工作台修订不能合并外部编辑，分享包也可能含绑定摘录。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：同一工程生成两套交付物，新版可在模板角色可解析时为 PPTX 保留原生母版部件，同时支持分别检查导入素材和输出。[Q01](#research-q01) [Q02](#research-q02)

工作台用修订及源产物签名控制缓存和并发，渲染失败保留手工验收路径，分享包按明确成员读取。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

母版会按条件降级，HTML 与 Office 仍需分别验页。工作台修订不能合并外部编辑，分享包也可能含绑定摘录。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

合成四页分别比较 HTML、PowerPoint 母版视图和备注，用另存替代覆盖，解包核对摘录后再分享。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对固定源码的导入、模板、修订与分享链；没有宿主运行、目标客户端保真或数据对照效果。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/index.ts、src/workbench.ts、src/execution.ts、skills/dsh-ppt/scripts/deck-core.mjs、skills/dsh-ppt/scripts/deck-template-master.mjs、skills/dsh-ppt/scripts/deck-advanced.mjs、skills/dsh-ppt/scripts/deck-data.mjs、scripts/build-client.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码核查代表性的母版、导入、渲染、修订与分享链；未度量所有图表、字体、Office 版本及模板类型。
- 下一步：使用合成数据和公开模板，比较降级、冲突、异常中断与摘录的实际表现。[Q04](#research-q04)

**分析版本**

- **仓库**：[STARDUSTLC666/dsh-ppt](https://github.com/STARDUSTLC666/dsh-ppt)
- **版本号**：1.1.4（[固定提交 9e1197b](https://github.com/STARDUSTLC666/dsh-ppt/tree/9e1197b209058fe0c9d25b397b373b3b41a65a81)）
- **版本日期**：2026-11-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

将模板实际模式、渲染来源与各分享成员的摘录位置一起预览，可能减少错版与误发。[Q04](#research-q04)

使用合成数据和公开模板，比较降级、冲突、异常中断与摘录的实际表现。[Q04](#research-q04)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 45 | 50693 | 46270 | 1791 | — |
| .mjs | test | 55 | 19045 | 17181 | 623 | — |
| .md | source | 36 | 3583 | — | — | 92562 |
| .js | source | 22 | 26911 | 25308 | 635 | — |
| .ts | source | 15 | 7088 | 6764 | 114 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/STARDUSTLC666/dsh-ppt/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=5&color=737b86&logo=github)](https://github.com/STARDUSTLC666/dsh-ppt/issues?q=is%3Aissue+created%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z) [![近30天关闭 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=5&color=737b86&logo=github)](https://github.com/STARDUSTLC666/dsh-ppt/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z)



统计日期：2026-12-03。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：同时提供可编辑演示、离线网页及源材料溯源时，企业模板与新版导入链改变哪些复核工作？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 同一工程在新版怎样使用公司母版，HTML 和 PowerPoint 能共享到哪一步？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

经常同时交付离线网页与可编辑企业演示的人员，可以从一个工程持续生成两套成品，免于每次人工同步标题、数值和备注。新版将模板母版作为可选能力。根据页面版式选封面、章节、正文或结束角色，缺对应角色可退正文；角色安全边距或默认边距参与计算，角色有页脚、页码等对应内容时避开重复叠加。PPTX 构建期只有启用、模式为原生且内部确有 masters 和 layouts 才会生成相应部件，并写入演示引用关系，支持内容与母版分开看。若缺原生包，归一阶段会切换 overlay，版式仍能展现背景，但模板原本的母版可编辑性不能从这一分支推断。

HTML 采用模板提取的视觉角色和安全区表达，源内容共用不意味着浏览器与 Office 布局引擎输出一致。不同页面比例、浏览器字体、线条与图表渲染仍需按页验。和直接在 PowerPoint 内使用企业主题相比，优势在同一工程下的双格式再生成；重视最高模板保真且只交 Office 的任务可保留人工原生编辑，尤其在模板部件不能满足引擎解析条件时。

#### 证据与依据

**依据 1 · 源码核查**：[skills/dsh-ppt/scripts/deck-template-master.mjs:2986-3002](https://github.com/STARDUSTLC666/dsh-ppt/blob/9e1197b209058fe0c9d25b397b373b3b41a65a81/skills/dsh-ppt/scripts/deck-template-master.mjs#L2986-L3002)

缺原生包降级，保留源尺寸、适配和安全区。

<details>
<summary>查看原文（17行）</summary>

```text
  return {
    enabled,
    mode: mode === 'native-master' && !nativePackage ? 'overlay' : mode,
    sourceFile,
    ...(raw.sourceSlideSize && typeof raw.sourceSlideSize === 'object' ? {
      sourceSlideSize: {
        widthIn: Number(raw.sourceSlideSize.widthIn) || 13.33,
        heightIn: Number(raw.sourceSlideSize.heightIn) || 7.5,
        aspectRatio: Number(raw.sourceSlideSize.aspectRatio) || 1.778,
      },
    } : {}),
    adaptedAspect: Boolean(raw.adaptedAspect),
    safeInsets,
    yieldChrome: raw.yieldChrome !== false,
    yieldLogo: Boolean(raw.yieldLogo),
    yieldFooter: Boolean(raw.yieldFooter),
    yieldSlideNumber: Boolean(raw.yieldSlideNumber),
```

</details>

**依据 2 · 源码核查**：[skills/dsh-ppt/scripts/deck-template-master.mjs:3049-3066](https://github.com/STARDUSTLC666/dsh-ppt/blob/9e1197b209058fe0c9d25b397b373b3b41a65a81/skills/dsh-ppt/scripts/deck-template-master.mjs#L3049-L3066)

按角色选择母版行为与边距。

<details>
<summary>查看原文（18行）</summary>

```text
  const tm = manifest?.brand?.templateMaster
  if (!tm || tm.enabled !== true) return null
  const role = mapSlideLayoutToMasterRole(slide?.layout)
  const roleSpec = tm.roles?.[role] || tm.roles?.content || null
  if (!roleSpec) return null
  const isNative = tm.mode === 'native-master' && Boolean(tm.nativePackage?.layouts?.length)
  return {
    enabled: true,
    mode: isNative ? 'native-master' : 'overlay',
    isNative,
    role,
    roleSpec,
    safeInsets: roleSpec.safeInsets || tm.safeInsets || DEFAULT_MARGINS_IN,
    yieldChrome: tm.yieldChrome !== false,
    yieldLogo: Boolean(tm.yieldLogo || roleSpec.hasLogo),
    yieldFooter: Boolean(tm.yieldFooter || roleSpec.hasFooter),
    yieldSlideNumber: Boolean(isNative && roleSpec.hasSlideNumber),
  }
```

</details>

**依据 3 · 源码核查**：[skills/dsh-ppt/scripts/deck-template-master.mjs:3471-3485](https://github.com/STARDUSTLC666/dsh-ppt/blob/9e1197b209058fe0c9d25b397b373b3b41a65a81/skills/dsh-ppt/scripts/deck-template-master.mjs#L3471-L3485)

实际原生分支判据。

<details>
<summary>查看原文（15行）</summary>

```text
export function buildNativeMasterPptxSupport(templateMaster, assets = {}) {
  const np = templateMaster?.nativePackage
  if (!templateMaster?.enabled || templateMaster.mode !== 'native-master' || !np?.masters?.length || !np?.layouts?.length) {
    return null
  }

  const extraEntries = []
  const mediaExts = new Set()
  const masterOverrides = []
  const layoutOverrides = []
  const themeOverrides = []

  // Media parts (deduplicated once in ppt/media/corp_m_*)
  for (const m of np.media || []) {
    let bytes = null
```

</details>

**依据 4 · 源码核查**：[skills/dsh-ppt/scripts/deck-core.mjs:2907-2927](https://github.com/STARDUSTLC666/dsh-ppt/blob/9e1197b209058fe0c9d25b397b373b3b41a65a81/skills/dsh-ppt/scripts/deck-core.mjs#L2907-L2927)

写入包内容类型与原生母版引用。

<details>
<summary>查看原文（21行）</summary>

```text
  const hasNotesMaster = noteIndexes.length > 0
  const tm = manifest.brand?.templateMaster
  const nativeSupport = buildNativeMasterPptxSupport(tm, manifest.assets)
  const overlaySupport = !nativeSupport ? buildOverlayMasterPptxSupport(tm, manifest.assets) : null

  const entries = [
    {
      name: '[Content_Types].xml',
      data: contentTypesXml(slides.length, noteIndexes, nativeSupport
        ? { defaultExtXml: nativeSupport.defaultExtXml, overridesXml: nativeSupport.overridesXml }
        : (overlaySupport ? { defaultExtXml: overlaySupport.defaultExtXml } : null)),
    },
    { name: '_rels/.rels', data: rootRelXml() },
    { name: 'docProps/app.xml', data: appXml(slides.length, noteIndexes.length) },
    { name: 'docProps/core.xml', data: coreXml(manifest.title) },
    { name: 'ppt/presentation.xml', data: presentationXml(slides.length, hasNotesMaster, nativeSupport?.masterList || null) },
    { name: 'ppt/_rels/presentation.xml.rels', data: presentationRelXml(slides.length, hasNotesMaster, nativeSupport?.masterList || null) },
  ]

  if (nativeSupport) {
    entries.push(...nativeSupport.extraEntries)
```

</details>

#### 缺口

- 缺同一公司母版在 PowerPoint、WPS 与浏览器的逐页结果
  **影响**：不能将描述的保真或可编辑性扩展到任意文件
  **进一步探讨**：用脱敏母版比较各端输出和母版编辑视图，并故意移除一种布局看是否降级

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 本地材料导入和工作台视觉检查接到了哪些能实际验证的产物？

**研究主题**：依赖、兼容与流程、效果与总成本、功能与机制

#### 完整回答

宿主 tools/skills 注册后可以调用实际导入。TeX 需要主路径，限制页面额度，按检测键选页，经转换后传给异步构建引擎；只看检查结果时提前返回，不写演示文件。非 TeX 工作走 office 引擎，传入规范化的本地输入列表、产出路径、可选数据绑定和来源附录，缺对应导入实现直接报错。来源绑定和公式升级不保证任意格式正确，用户要对照原始表格或文档复核数值。

实际 PNG 预览由渲染引擎处理，成功后工作台把修订、PPTX 源哈希、页图哈希与缓存捆绑，过期或页图被换就要求渲染当前版本；缺可选渲染后端时返回安装提示，仍可用目标软件直接查看 PPTX。宿主注入 llm 后才登记教练模型，同时有 attachments 才登记图像模型，未核这些服务实际环境和请求价格。相较手工逐页搬运，用户会把时间转到输入清洗、复核定位、字体及版式验收，真实收益取决于来源质量和目标软件。

#### 证据与依据

**依据 1 · 源码核查**：[src/execution.ts:300-339](https://github.com/STARDUSTLC666/dsh-ppt/blob/9e1197b209058fe0c9d25b397b373b3b41a65a81/src/execution.ts#L300-L339)

TeX 分支处理检查及构建，office 引擎缺失报错。

<details>
<summary>查看原文（40行）</summary>

```text
    async fromOffice(rawArgs: unknown, exec?: PptExecution): Promise<PptCreateResult | LatexInspection> {
      exec?.signal?.throwIfAborted()
      const args = asRecord(rawArgs)
      const rawFilePath = typeof args.filePath === 'string' ? args.filePath.trim() : ''
      const rawFilePaths = Array.isArray(args.filePaths)
        ? args.filePaths.map((p) => String(p ?? '').trim()).filter(Boolean)
        : []
      if (!rawFilePath && rawFilePaths.length === 0) {
        throw new Error('dsh-ppt：filePath 不能为空')
      }
      if (/\.tex$/i.test(rawFilePath)) {
        const cwd = exec?.agent?.session.header.cwd ?? process.cwd()
        const filePath = resolve(cwd, rawFilePath)
        const plan = asRecord(args.latexPlan)
        const maxSlides = args.maxSlides ?? config.maxSlides
        if (typeof maxSlides !== 'number' || !Number.isInteger(maxSlides) || maxSlides < 1 || maxSlides > 120) {
          throw new Error('TeX 页数预算须为 1–120 / Set maxSlides between 1 and 120')
        }
        if (rawFilePaths.some(f => resolve(cwd, f) !== filePath)) throw new Error('请传入主 .tex 文件，分章与配图会随引用读取 / Pass the main .tex file; referenced assets load from its project')
        const lang = typeof args.lang === 'string' && args.lang.trim() ? args.lang.trim() : config.defaultLang || 'zh'
        const parsed = await runLatexImport({
          filePath, inlineSource: plan.source, maxSlides, lang, instructions: args.instructions, inspectOnly: args.inspectOnly === true,
          plan: { key: plan.key, pages: plan.pages, offset: plan.offset, limit: plan.limit },
        }, exec?.signal)
        if (parsed.kind === 'latex-inspection') return parsed
        const engine = await loadEngine()
        exec?.signal?.throwIfAborted()
        const result = await (engine.buildDeckAsync ?? engine.buildDeck)({
          title: parsed.title, slides: parsed.slides, lang, maxSlides, cwd,
          outputDir: resolve(cwd, typeof args.outputDir === 'string' && args.outputDir.trim() ? args.outputDir : config.outputDir || '.'),
          fileName: args.fileName, theme: args.theme || config.defaultTheme || 'auto', persona: args.persona, chromeStyle: args.chromeStyle,
          targetMinutes: args.targetMinutes, overwrite: args.overwrite === true, autoUpgrade: false, smartLayout: false, signal: exec?.signal,
        })
        return Object.assign(result, { latex: { mode: parsed.mode, warningCount: parsed.warningCount, warnings: parsed.warnings } })
      }
      if (args.latexPlan !== undefined || rawFilePaths.some(p => /\.tex$/i.test(p))) throw new Error('LaTeX 导入需要主 .tex 文件路径 / Set filePath to the main .tex file')
      const engine = await loadEngine()
      exec?.signal?.throwIfAborted()
      if (typeof engine.importOfficeDeck !== 'function') {
        throw new Error('dsh-ppt：当前引擎版本暂不支持导入 Excel / Word / PDF 文档')
```

</details>

**依据 2 · 源码核查**：[src/execution.ts:341-371](https://github.com/STARDUSTLC666/dsh-ppt/blob/9e1197b209058fe0c9d25b397b373b3b41a65a81/src/execution.ts#L341-L371)

本地材料列表和数据绑定等参数实际传给引擎。

<details>
<summary>查看原文（31行）</summary>

```text
      const cwd = exec?.agent?.session.header.cwd ?? process.cwd()
      const rawOut = typeof args.outputDir === 'string' && args.outputDir.trim() !== '' ? args.outputDir.trim() : config.outputDir
      const resolvedOut = resolve(cwd, rawOut || '.')
      const mergedPaths = rawFilePaths.length > 0
        ? [...new Set([rawFilePath, ...rawFilePaths].filter(Boolean))]
        : undefined
      return engine.importOfficeDeck({
        filePath: rawFilePath,
        ...(mergedPaths ? { filePaths: mergedPaths } : {}),
        ...(args.inspectOnly === true ? { inspectOnly: true } : {}),
        ...(typeof args.instructions === 'string' && args.instructions.trim() !== '' ? { instructions: args.instructions.trim() } : {}),
        ...(typeof args.maxSlides === 'number' && Number.isInteger(args.maxSlides) ? { maxSlides: args.maxSlides } : {}),
        ...(Array.isArray(args.includeSheets) ? { includeSheets: args.includeSheets } : {}),
        ...(args.photoRoles && typeof args.photoRoles === 'object' && !Array.isArray(args.photoRoles) ? { photoRoles: args.photoRoles } : {}),
        ...(args.bindDataModel === true ? { bindDataModel: true } : {}),
        ...(Array.isArray(args.evidence) ? { evidence: args.evidence } : {}),
        ...(args.evidenceAppendix === true ? { evidenceAppendix: true } : {}),
        ...(Array.isArray(args.exports) && args.exports.length > 0 ? { exports: args.exports } : {}),
        ...(typeof args.motionProfile === 'string' && args.motionProfile.trim() ? { motionProfile: args.motionProfile.trim() } : {}),
        cwd,
        outDir: resolvedOut,
        outputDir: resolvedOut,
        ...(typeof args.fileName === 'string' && args.fileName.trim() !== '' ? { fileName: args.fileName.trim() } : {}),
        theme: typeof args.theme === 'string' && args.theme.trim() !== '' ? args.theme.trim() : (config.defaultTheme || 'auto'),
        persona: typeof args.persona === 'string' && args.persona.trim() !== '' ? args.persona.trim() : 'auto',
        ...(typeof args.chromeStyle === 'string' && args.chromeStyle.trim() !== '' ? { chromeStyle: args.chromeStyle.trim() } : {}),
        ...(typeof args.targetMinutes === 'number' && Number.isFinite(args.targetMinutes) ? { targetMinutes: args.targetMinutes } : {}),
        lang: typeof args.lang === 'string' && args.lang.trim() !== '' ? args.lang.trim() : (config.defaultLang || undefined),
        overwrite: args.overwrite === true,
        signal: exec?.signal,
      })
```

</details>

**依据 3 · 源码核查**：[src/index.ts:49-68](https://github.com/STARDUSTLC666/dsh-ppt/blob/9e1197b209058fe0c9d25b397b373b3b41a65a81/src/index.ts#L49-L68)

可选工作台 ML 与附件注入、技能失败路径。

<details>
<summary>查看原文（20行）</summary>

```text
  const workbench = typeof ctx.inject === 'function' ? new PptWorkbench() : undefined
  if (workbench) {
    installPptWorkbench(ctx, workbench)
    ctx.inject?.(['llm'], host => {
      workbench.coaching.setModel(nativeCoachingModel(host.llm))
      host.effect?.(() => () => workbench.coaching.setModel())
    })
    ctx.inject?.(['llm', 'attachments'], host => {
      workbench.visual.setModel(nativeVisualModel(host.llm, host.attachments))
      host.effect?.(() => () => workbench.visual.setModel())
    })
    disposers.push(() => { workbench.coaching.dispose(); workbench.visual.dispose() })
  }

  // 技能注册：单个技能文件缺失只告警，不弄崩宿主启动。
  try {
    disposers.push(registerPptSkill(ctx))
  } catch (error) {
    warn('[dsh-ppt] 技能加载失败：' + (error instanceof Error ? error.message : String(error)))
  }
```

</details>

**依据 4 · 源码核查**：[src/workbench.ts:1795-1801](https://github.com/STARDUSTLC666/dsh-ppt/blob/9e1197b209058fe0c9d25b397b373b3b41a65a81/src/workbench.ts#L1795-L1801)

从渲染源与输出哈希核对页。

```text
    if (body.operation === 'page') {
      const render = this.renders.get(entry.id)
      if (!render || render.revision !== manifest.revision || digest(ordinaryFile(files.pptx)) !== render.sourceSha256) throw new Error('请先渲染当前版本的 PPTX')
      if (!Number.isSafeInteger(body.page) || Number(body.page) < 1 || Number(body.page) > render.pngPaths.length) throw new Error('页码无效')
      const bytes = ordinaryFile(render.pngPaths[Number(body.page) - 1])
      if (digest(bytes) !== render.pngHashes[Number(body.page) - 1]) throw new Error('渲染图片已变化，请重新渲染当前 PPTX')
      return { ok: true, data: 'data:image/png;base64,' + bytes.toString('base64') }
```

**依据 5 · 源码核查**：[src/workbench.ts:1838-1846](https://github.com/STARDUSTLC666/dsh-ppt/blob/9e1197b209058fe0c9d25b397b373b3b41a65a81/src/workbench.ts#L1838-L1846)

实际渲染及可选后端提示。

```text
    if (body.operation === 'render') {
      const result = await engine.renderDeck({ pptxPath: files.pptx, format: 'png', signal })
      if (result.ok) this.renders.set(entry.id, { revision: manifest.revision, pngPaths: result.pngPaths ?? [], pngHashes: (result.pngPaths ?? []).map(path => digest(ordinaryFile(path))), missingFonts: result.missingFonts, sourceSha256: result.sourceSha256! })
      const view = await this.view(entry.id)
      if (result.ok && !view.project.render) throw new Error('项目已被修改，请重新渲染')
      return { ...result, ...(result.ok ? {} : {
        messageEn: englishWorkbenchMessage(result.message || 'PPTX rendering failed.'),
        installationHintEn: 'Optional renderer: @deepseek-ai/libreoffice-kit@0.2.3 (bundled by DSH 0.2.2+), or 0.1.5. Install it in this DSH profile and restart DSH.',
      }), project: view.project }
```

#### 缺口

- 没有同输入材料的图表、公式和附件运行证据
  **影响**：不能估算成品合格率或成本
  **进一步探讨**：对小型 CSV、含公式 TeX 和图片的合成样本按源值、页图及工具耗时验收

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 修订冲突、Office 外部编辑和下载材料的边界是什么？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

工作台从 UI 的 expectedRevision 防止陈旧输入直接覆盖，实际保存时还要核对旧产物状态，设置新修订或另存成新 ID。准备数据后进入锁，再核对工程指纹及相同路径的产物，避免覆盖此前的独立修改；另存允许保留原件。外部编辑的 PowerPoint 没有在保存路径反向合并进同一工程，不能看到新修订就断言修改同步。输出提交先保存所有旧字节和临时文件，逐个 rename，出错走尽力恢复。硬中断或补偿写本身失败时，程序不能保证产物集合一起回到一致状态。

项目包与分享包按清单选择文件；分享包收 HTML、PPTX 和逐页讲稿，去除工程 JSON，仍按当前 JSON 计算讲稿。README 明列格式和摘录情况。数据定位与证据摘录本来就可能进入 HTML 视图或 PPTX 备注。下载之前与结束时均检查修订，只能降低混版风险，不能作为对外脱敏证明。输出纳入讲稿意味着核对表面演示页之外，还需审阅备注和导出成员。

#### 证据与依据

**依据 1 · 源码核查**：[src/workbench.ts:855-856](https://github.com/STARDUSTLC666/dsh-ppt/blob/9e1197b209058fe0c9d25b397b373b3b41a65a81/src/workbench.ts#L855-L856)

界面入口要求当前 revision。

```text
  private revision(body: Record<string, unknown>, manifest: any) {
    if (!Number.isSafeInteger(body.expectedRevision) || body.expectedRevision !== manifest.revision) throw new Error('项目已被修改，请重新打开后再编辑；当前输入保留')
```

**依据 2 · 源码核查**：[skills/dsh-ppt/scripts/deck-advanced.mjs:1434-1454](https://github.com/STARDUSTLC666/dsh-ppt/blob/9e1197b209058fe0c9d25b397b373b3b41a65a81/skills/dsh-ppt/scripts/deck-advanced.mjs#L1434-L1454)

工程指纹、外部产物重查、锁和另存。

<details>
<summary>查看原文（21行）</summary>

```text
function expected(manifest, revision) {
  if (revision !== undefined && (!Number.isInteger(revision) || revision !== manifest.revision)) fail(`修订号冲突：当前 revision=${manifest.revision}，请重新读取工程后修改`)
}
async function saveRevision(state, next, signal, saveAs = false, preserveUndo = false, saveAsSuffix = '-dsh', expOpts = {}) {
  if (!saveAs) { const problem = artifactProblem(state.manifest, pathsFor(state.path)); if (problem) fail(problem) }
  next.version = DECK_VERSION; next.schemaVersion = 1; next.revision = state.manifest.revision + 1
  if (saveAs) { next.deckId = randomUUID(); next.revision = 0; next.history = preserveUndo ? [snapshot(state.manifest)] : [] }
  const data = await generate(next, signal)
  let paths = pathsFor(state.path)
  withLock(state.path, () => {
    abort(signal)
    if (hash(readFileSync(state.path)) !== state.fingerprint) fail('工程已被其他操作修改，请重新读取后重试')
    if (saveAs) {
      const file = resolveDeckFileName(dirname(state.path), basename(state.path, '.json') + saveAsSuffix, false)
      paths = pathsFor(resolve(dirname(state.path), file + '.json'))
    } else {
      const problem = artifactProblem(state.manifest, paths); if (problem) fail(problem)
    }
    commit(paths, data, expOpts.writeHandout === true, expOpts.writeOnePager === true, expOpts)
  })
  return result(next, paths, expOpts.writeHandout === true, expOpts.writeOnePager === true, expOpts)
```

</details>

**依据 3 · 源码核查**：[skills/dsh-ppt/scripts/deck-core.mjs:1345-1391](https://github.com/STARDUSTLC666/dsh-ppt/blob/9e1197b209058fe0c9d25b397b373b3b41a65a81/skills/dsh-ppt/scripts/deck-core.mjs#L1345-L1391)

临时文件准备与尽力补偿。

<details>
<summary>查看原文（47行）</summary>

```text
export function commitDeckArtifacts(artifacts) {
  const stamp = process.pid.toString(36) + '-' + Date.now().toString(36) + '-' + Math.random().toString(36).slice(2, 8)
  const items = artifacts.map((item, index) => ({ ...item, tempPath: item.path + '.' + stamp + '-' + index + '.tmp' }))
  const removeTemp = (item) => {
    try {
      rmSync(item.tempPath, { force: true })
    } catch {}
  }

  const previous = new Map()
  for (const item of items) {
    if (!existsSync(item.path)) continue
    try {
      previous.set(item.path, readFileSync(item.path))
    } catch (error) {
      throw new Error('dsh-ppt：三件套写入失败（' + item.path + ' 已存在但无法读取），原文件未改动：' + error.message)
    }
  }

  let written = 0
  try {
    for (const item of items) {
      writeFileSync(item.tempPath, item.data, item.encoding)
      written += 1
    }
  } catch (error) {
    for (const item of items.slice(0, written + 1)) removeTemp(item)
    throw new Error('dsh-ppt：写入临时文件失败（' + items[written].path + '），原三件套未改动：' + error.message)
  }

  const committed = []
  try {
    for (const item of items) {
      renameSync(item.tempPath, item.path)
      committed.push(item)
    }
  } catch (error) {
    const failedPath = items[committed.length].path
    for (const item of items) removeTemp(item)
    for (const item of committed) {
      try {
        const previousData = previous.get(item.path)
        if (previousData === undefined) rmSync(item.path, { force: true })
        else writeFileSync(item.path, previousData)
      } catch {}
    }
    throw new Error('dsh-ppt：提交三件套失败（' + failedPath + '），已回滚为原文件：' + error.message)
```

</details>

**依据 4 · 源码核查**：[src/workbench.ts:2047-2075](https://github.com/STARDUSTLC666/dsh-ppt/blob/9e1197b209058fe0c9d25b397b373b3b41a65a81/src/workbench.ts#L2047-L2075)

归档成员、摘录、大小上限及末尾修订校验。

<details>
<summary>查看原文（29行）</summary>

```text
      } else if (kind === 'bundle' || kind === 'share') {
        const entries: Record<string, Uint8Array> = {}
        let total = 0
        const selected = kind === 'share' ? [files.html, files.pptx] : Object.values(files)
        const add = (name: string, content: Uint8Array) => { total += total >= 0 ? content.byteLength : 0; if (total > BUNDLE_LIMIT) return false; entries[name] = content; return true }
        for (const path of selected) {
          if (!existsSync(path)) return fail(400, '成品文件不完整，请先保存一次再下载成品包')
          const content = ordinaryFile(path), exported = path === files.html ? packageZipHtml(content, kind === 'share') : content
          if (!add(basename(path), exported)) return fail(413, '成品包超过 128 MiB，请分别下载文件')
        }
        // An allowlist of registered sibling files; never walk project directories.
        if (kind === 'share') {
          const notes = speakerNotes({...manifest,slides:manifest.slides.map((slide:any)=>({...slide,notes:engine.dataNotes(manifest,slide)}))})
          if (!add(basename(entry.path, '.json') + '-speaker-notes.md', strToU8(notes))) return fail(413, '成品包超过 128 MiB，请分别下载文件')
        }
        const details = kind === 'share'
          ? '演示文稿分享包 / Presentation share bundle\n\nPPTX: 在 PowerPoint / WPS 中打开。 / Open in PowerPoint or WPS.\nHTML: 解压后用浏览器离线放映。 / Extract and open in a browser for offline playback.\nMarkdown: 当前修订的逐页讲稿。 / Speaker notes for this revision.\n\n此包不含 JSON 工程或完整导入材料。HTML、PPTX 备注和讲稿保留已绑定的来源摘录及用户填写内容。\nThe project JSON and complete imported materials are not included. HTML, PPTX notes and speaker notes retain bound source excerpts and authored content.\n'
          : '演示文稿工程包 / Presentation project bundle\n\nPPTX: 在 PowerPoint / WPS 中编辑。 / Edit in PowerPoint or WPS.\nHTML: 解压后用浏览器打开，支持离线放映。 / Extract and open in a browser for offline playback.\nJSON: 保留以便继续在 DSH 中编辑；其中可能包含完整导入材料。 / Keep for future DSH edits; this project may contain complete imported materials.\n'
        if (!add('README.txt', strToU8(details + '\n修订 / Revision: ' + manifest.revision + '\n'))) return fail(413, '成品包超过 128 MiB，请分别下载文件')
        // PPTX and embedded images are already compressed; store to avoid a large
        // synchronous recompression on the host's event loop.
        bytes = zipSync(entries, { level: 0 })
        name = basename(entry.path, '.json') + (kind === 'share' ? '-share.zip' : '-delivery.zip')
      } else {
        const path = files[kind as keyof typeof files]
        bytes = ordinaryFile(path); name = basename(path)
      }
      request.signal.throwIfAborted()
      if ((await this.project(entry.id)).manifest.revision !== manifest.revision) return fail(409, '项目已被修改，请重新打开后下载')
```

</details>

**依据 5 · 源码核查**：[skills/dsh-ppt/scripts/deck-data.mjs:62-80](https://github.com/STARDUSTLC666/dsh-ppt/blob/9e1197b209058fe0c9d25b397b373b3b41a65a81/skills/dsh-ppt/scripts/deck-data.mjs#L62-L80)

来源摘录进入数据证据字段。

<details>
<summary>查看原文（19行）</summary>

```text
  let value, locator, excerpt, reference
  if (source.kind === 'table') {
    const cell = /^([A-Z])([1-9]\d{0,2})$/.exec(String(ref.cell || '').toUpperCase())
    if (!cell) fail('单元格需使用 A1–Z500 地址', 'Use a cell address from A1 to Z500')
    const row = Number(cell[2]) - 1, col = cell[1].charCodeAt(0) - 65
    if (!source.rows[row] || col >= source.rows[row].length) fail('引用单元格超出数据源', 'Cell is outside the source table')
    value = numeric(source.rows[row][col]); locator = cell[1] + cell[2]
    excerpt = source.rows[row].map((c, i) => String.fromCharCode(65 + i) + ': ' + String(c)).join(' | ').slice(0,1000)
    reference = { sourceId: source.id, cell: locator }
  } else {
    if (!Number.isInteger(ref.line) || ref.line < 1 || ref.line > 10000 || !Number.isInteger(ref.numberIndex ?? 0) || (ref.numberIndex ?? 0) < 0 || (ref.numberIndex ?? 0) > 100) fail('请指定材料行号与该行数值序号（从 0 开始）', 'Specify a line and zero-based numberIndex')
    const line = source.text.split(/\r?\n/)[ref.line - 1]
    if (line === undefined || line.length > 8000) fail('材料行不存在或超过 8000 字符', 'Source line missing or longer than 8000 characters')
    const numbers = [...line.matchAll(numericPattern)], match = numbers[ref.numberIndex ?? 0]
    if (!match) fail('该材料行没有指定的数值', 'Requested number not found on the source line')
    value = numeric(match[0]); locator = 'L' + ref.line + ' #' + (Number(ref.numberIndex ?? 0) + 1); excerpt = line
    reference = { sourceId: source.id, line: ref.line, numberIndex: ref.numberIndex ?? 0 }
  }
  return { value, reference, evidence: { sourceId: source.id, name: source.name, locator, excerpt, sha256: source.sha256 } }
```

</details>

#### 缺口

- 未通过硬中断和目标软件另存验证恢复行为
  **影响**：不能承诺异常后自动恢复所有成品
  **进一步探讨**：从同一工程故意外部改稿、模拟中断，再逐文件比较哈希及手工恢复结果

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 哪些交付任务值得试用，怎样判断更细的分享预览有没有用？

**研究主题**：采用判断、新假设与验证

#### 完整回答

有周期性汇报且需要网页放映和 Office 可编辑的团队，可以选小套合成材料、指定企业模板和可检查的数字，先验页面、备注、源链接、母版树与项目修订，再试分享包。企业模板的母版角色、不同格式上的布置、实际备注和可否编辑分别检验。若原生部件降级、字体和比例不满足验收、必须在 Office 改稿且无法回写、或导出内容无法检查，就保留独立原件和显式分享流程。

现有两级打包已收窄选择，但按文件类型提示无法定位每份材料在备注或网页中的出现位置。可以假设在下载之前按输出成员、页码和定位逐项列出摘录，并显示模板模式和渲染来源，同时允许只对分享副本取消个别摘录。用带人工标注的合成词条比较审阅者是否更容易发现误发与低保真。如果遗漏率无改善或增加的核对工时超过直接查包，应弃用该界面设计。

#### 证据与依据

**依据 1 · 源码核查**：[src/workbench.ts:2050-2065](https://github.com/STARDUSTLC666/dsh-ppt/blob/9e1197b209058fe0c9d25b397b373b3b41a65a81/src/workbench.ts#L2050-L2065)

分享模式与工程模式的字段差异可作为对照基线。

<details>
<summary>查看原文（16行）</summary>

```text
        const selected = kind === 'share' ? [files.html, files.pptx] : Object.values(files)
        const add = (name: string, content: Uint8Array) => { total += total >= 0 ? content.byteLength : 0; if (total > BUNDLE_LIMIT) return false; entries[name] = content; return true }
        for (const path of selected) {
          if (!existsSync(path)) return fail(400, '成品文件不完整，请先保存一次再下载成品包')
          const content = ordinaryFile(path), exported = path === files.html ? packageZipHtml(content, kind === 'share') : content
          if (!add(basename(path), exported)) return fail(413, '成品包超过 128 MiB，请分别下载文件')
        }
        // An allowlist of registered sibling files; never walk project directories.
        if (kind === 'share') {
          const notes = speakerNotes({...manifest,slides:manifest.slides.map((slide:any)=>({...slide,notes:engine.dataNotes(manifest,slide)}))})
          if (!add(basename(entry.path, '.json') + '-speaker-notes.md', strToU8(notes))) return fail(413, '成品包超过 128 MiB，请分别下载文件')
        }
        const details = kind === 'share'
          ? '演示文稿分享包 / Presentation share bundle\n\nPPTX: 在 PowerPoint / WPS 中打开。 / Open in PowerPoint or WPS.\nHTML: 解压后用浏览器离线放映。 / Extract and open in a browser for offline playback.\nMarkdown: 当前修订的逐页讲稿。 / Speaker notes for this revision.\n\n此包不含 JSON 工程或完整导入材料。HTML、PPTX 备注和讲稿保留已绑定的来源摘录及用户填写内容。\nThe project JSON and complete imported materials are not included. HTML, PPTX notes and speaker notes retain bound source excerpts and authored content.\n'
          : '演示文稿工程包 / Presentation project bundle\n\nPPTX: 在 PowerPoint / WPS 中编辑。 / Edit in PowerPoint or WPS.\nHTML: 解压后用浏览器打开，支持离线放映。 / Extract and open in a browser for offline playback.\nJSON: 保留以便继续在 DSH 中编辑；其中可能包含完整导入材料。 / Keep for future DSH edits; this project may contain complete imported materials.\n'
        if (!add('README.txt', strToU8(details + '\n修订 / Revision: ' + manifest.revision + '\n'))) return fail(413, '成品包超过 128 MiB，请分别下载文件')
```

</details>

**依据 2 · 源码核查**：[skills/dsh-ppt/scripts/deck-template-master.mjs:2986-2995](https://github.com/STARDUSTLC666/dsh-ppt/blob/9e1197b209058fe0c9d25b397b373b3b41a65a81/skills/dsh-ppt/scripts/deck-template-master.mjs#L2986-L2995)

明确的导出模式字段可供后续提示。

<details>
<summary>查看原文（10行）</summary>

```text
  return {
    enabled,
    mode: mode === 'native-master' && !nativePackage ? 'overlay' : mode,
    sourceFile,
    ...(raw.sourceSlideSize && typeof raw.sourceSlideSize === 'object' ? {
      sourceSlideSize: {
        widthIn: Number(raw.sourceSlideSize.widthIn) || 13.33,
        heightIn: Number(raw.sourceSlideSize.heightIn) || 7.5,
        aspectRatio: Number(raw.sourceSlideSize.aspectRatio) || 1.778,
      },
```

</details>

**依据 3 · 源码核查**：[src/workbench.ts:1838-1846](https://github.com/STARDUSTLC666/dsh-ppt/blob/9e1197b209058fe0c9d25b397b373b3b41a65a81/src/workbench.ts#L1838-L1846)

已有修订绑定渲染元数据可供以后验证。

```text
    if (body.operation === 'render') {
      const result = await engine.renderDeck({ pptxPath: files.pptx, format: 'png', signal })
      if (result.ok) this.renders.set(entry.id, { revision: manifest.revision, pngPaths: result.pngPaths ?? [], pngHashes: (result.pngPaths ?? []).map(path => digest(ordinaryFile(path))), missingFonts: result.missingFonts, sourceSha256: result.sourceSha256! })
      const view = await this.view(entry.id)
      if (result.ok && !view.project.render) throw new Error('项目已被修改，请重新渲染')
      return { ...result, ...(result.ok ? {} : {
        messageEn: englishWorkbenchMessage(result.message || 'PPTX rendering failed.'),
        installationHintEn: 'Optional renderer: @deepseek-ai/libreoffice-kit@0.2.3 (bundled by DSH 0.2.2+), or 0.1.5. Install it in this DSH profile and restart DSH.',
      }), project: view.project }
```

#### 缺口

- 未验证逐成员分享预览的收益
  **影响**：当前只能依靠实际检查产物
  **进一步探讨**：让审阅者对同一套合成项目做盲测，记录遗漏与用时

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
